
package com.example.ruletbot

import android.Manifest
import android.annotation.SuppressLint
import android.app.Notification
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.Service
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.content.pm.ServiceInfo
import android.graphics.Color
import android.graphics.PixelFormat
import android.hardware.display.DisplayManager
import android.hardware.display.VirtualDisplay
import android.media.AudioAttributes
import android.media.AudioFormat
import android.media.AudioPlaybackCaptureConfiguration
import android.media.AudioRecord
import android.media.ImageReader
import android.media.projection.MediaProjection
import android.media.projection.MediaProjectionManager
import android.os.Build
import android.os.Handler
import android.os.HandlerThread
import android.os.IBinder
import androidx.core.content.ContextCompat
import kotlin.math.cos
import kotlin.math.sin

class PhysicsCaptureService : Service() {

    companion object {
        private const val CHANNEL_ID = "rulet_physics_v5"
        private const val NOTIF_ID = 5050
        const val ACTION_START = "com.example.ruletbot.START_PHYSICS"
        const val ACTION_STOP = "com.example.ruletbot.STOP_PHYSICS"
    }

    private var mediaProjection: MediaProjection? = null
    private var virtualDisplay: VirtualDisplay? = null
    private var imageReader: ImageReader? = null
    private var workerThread: HandlerThread? = null
    private var workerHandler: Handler? = null

    private var audioRecord: AudioRecord? = null
    @Volatile private var audioLoopRunning = false
    private var audioThread: Thread? = null

    // Sıfır-GC tamponlar
    private val n = PhysicsHub.RING_SAMPLES
    private val innerLuma = DoubleArray(n)
    private val innerGreen = DoubleArray(n)
    private val outerLuma = DoubleArray(n)
    private val cosTable = DoubleArray(n) { cos(it * 2.0 * Math.PI / n) }
    private val sinTable = DoubleArray(n) { sin(it * 2.0 * Math.PI / n) }
    private val hsvTmp = FloatArray(3)
    private var lastProcessedNs = 0L

    override fun onBind(intent: Intent?): IBinder? = null

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        if (intent?.action == ACTION_STOP) {
            stopEverything()
            stopSelf()
            return START_NOT_STICKY
        }

        startForegroundSafely()

        val code = PhysicsHub.pendingResultCode
        val data = PhysicsHub.pendingResultData
        if (code == 0 || data == null) {
            stopSelf()
            return START_NOT_STICKY
        }

        startProjection(code, data)
        return START_STICKY
    }

    private fun startForegroundSafely() {
        val nm = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val ch = NotificationChannel(
                CHANNEL_ID,
                "RuletBot v5 Fizik Motoru",
                NotificationManager.IMPORTANCE_LOW
            )
            nm.createNotificationChannel(ch)
        }
        val notif = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            Notification.Builder(this, CHANNEL_ID)
                .setContentTitle("RuletBot v5.0 — Canlı Çark Fiziği Aktif")
                .setContentText("FFT + EKF + 44.1 kHz Ses Analizi çalışıyor")
                .setSmallIcon(android.R.drawable.ic_menu_compass)
                .build()
        } else {
            @Suppress("DEPRECATION")
            Notification.Builder(this)
                .setContentTitle("RuletBot v5.0 Fizik Aktif")
                .setSmallIcon(android.R.drawable.ic_menu_compass)
                .build()
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            startForeground(NOTIF_ID, notif, ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PROJECTION)
        } else {
            startForeground(NOTIF_ID, notif)
        }
    }

    private fun startProjection(resultCode: Int, data: Intent) {
        stopProjectionOnly()
        val mpm = getSystemService(Context.MEDIA_PROJECTION_SERVICE) as MediaProjectionManager
        val mp = mpm.getMediaProjection(resultCode, data) ?: return
        mediaProjection = mp

        mp.registerCallback(object : MediaProjection.Callback() {
            override fun onStop() {
                stopEverything()
                stopSelf()
            }
        }, null)

        val dm = resources.displayMetrics
        // Yarı çözünürlükte yakala: 60 FPS'te minimum RAM ve sıfır ısınma
        val capW = (dm.widthPixels / 2).coerceAtLeast(360)
        val capH = (dm.heightPixels / 2).coerceAtLeast(640)

        workerThread = HandlerThread("WheelPhysicsThread").apply { start() }
        workerHandler = Handler(workerThread!!.looper)

        imageReader = ImageReader.newInstance(capW, capH, PixelFormat.RGBA_8888, 2).apply {
            setOnImageAvailableListener({ reader ->
                val img = reader.acquireLatestImage() ?: return@setOnImageAvailableListener
                try {
                    val nowNs = System.nanoTime()
                    // Maks 60 FPS (~16 ms aralık)
                    if (nowNs - lastProcessedNs >= 15_500_000L) {
                        lastProcessedNs = nowNs
                        sampleEllipseRings(img, capW, capH, nowNs / 1_000_000_000.0)
                    }
                } catch (_: Exception) {
                } finally {
                    img.close()
                }
            }, workerHandler)
        }

        virtualDisplay = mp.createVirtualDisplay(
            "RuletPhysicsV5",
            capW,
            capH,
            dm.densityDpi,
            DisplayManager.VIRTUAL_DISPLAY_FLAG_AUTO_MIRROR,
            imageReader!!.surface,
            null,
            workerHandler
        )

        PhysicsHub.isCaptureRunning = true

        // 44.1 kHz Dahili Ses Fiziği (Android 10+ ve RECORD_AUDIO izni varsa)
        if (PhysicsPrefs.load(this).audioPhysicsEnabled) {
            startInternalAudioPhysics(mp)
        }
    }

    private fun sampleEllipseRings(image: android.media.Image, w: Int, h: Int, timeSec: Double) {
        val plane = image.planes[0]
        val buf = plane.buffer
        val pixelStride = plane.pixelStride
        val rowStride = plane.rowStride
        val limit = buf.limit()

        val cfg = PhysicsPrefs.load(this)
        val cx = cfg.cxNorm * w
        val cy = cfg.cyNorm * h
        val rxOut = cfg.rxNorm * w
        val ryOut = cfg.ryNorm * h
        val rxIn = rxOut * cfg.innerRatio
        val ryIn = ryOut * cfg.innerRatio
        val tiltRad = Math.toRadians(cfg.tiltDeg.toDouble())
        val cosT = cos(tiltRad)
        val sinT = sin(tiltRad)

        for (i in 0 until n) {
            val ct = cosTable[i]
            val st = sinTable[i]

            // Dış halka (Top rayı)
            val oxLocal = rxOut * ct
            val oyLocal = ryOut * st
            val ox = (cx + oxLocal * cosT - oyLocal * sinT).toInt().coerceIn(0, w - 1)
            val oy = (cy + oxLocal * sinT + oyLocal * cosT).toInt().coerceIn(0, h - 1)
            val oOff = oy * rowStride + ox * pixelStride
            if (oOff + 2 < limit) {
                val r = buf.get(oOff).toInt() and 0xFF
                val g = buf.get(oOff + 1).toInt() and 0xFF
                val b = buf.get(oOff + 2).toInt() and 0xFF
                outerLuma[i] = 0.299 * r + 0.587 * g + 0.114 * b
            }

            // İç halka (Cepler + Yeşil 0 referansı)
            val ixLocal = rxIn * ct
            val iyLocal = ryIn * st
            val ix = (cx + ixLocal * cosT - iyLocal * sinT).toInt().coerceIn(0, w - 1)
            val iy = (cy + ixLocal * sinT + iyLocal * cosT).toInt().coerceIn(0, h - 1)
            val iOff = iy * rowStride + ix * pixelStride
            if (iOff + 2 < limit) {
                val r = buf.get(iOff).toInt() and 0xFF
                val g = buf.get(iOff + 1).toInt() and 0xFF
                val b = buf.get(iOff + 2).toInt() and 0xFF
                innerLuma[i] = 0.299 * r + 0.587 * g + 0.114 * b

                Color.RGBToHSV(r, g, b, hsvTmp)
                val isGreen = hsvTmp[0] in 82f..162f && hsvTmp[1] >= 0.38f && hsvTmp[2] >= 0.22f
                innerGreen[i] = if (isGreen) (hsvTmp[1] * hsvTmp[2]).toDouble() else 0.0
            }
        }

        PhysicsHub.processRingFrame(innerLuma, innerGreen, outerLuma, timeSec, cfg)
    }

    @SuppressLint("MissingPermission")
    private fun startInternalAudioPhysics(mp: MediaProjection) {
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.Q) return
        val granted = ContextCompat.checkSelfPermission(this, Manifest.permission.RECORD_AUDIO) ==
                PackageManager.PERMISSION_GRANTED
        if (!granted) return

        try {
            val captureCfg = AudioPlaybackCaptureConfiguration.Builder(mp)
                .addMatchingUsage(AudioAttributes.USAGE_MEDIA)
                .addMatchingUsage(AudioAttributes.USAGE_GAME)
                .addMatchingUsage(AudioAttributes.USAGE_UNKNOWN)
                .build()

            val sampleRate = 44100
            val format = AudioFormat.Builder()
                .setEncoding(AudioFormat.ENCODING_PCM_16BIT)
                .setSampleRate(sampleRate)
                .setChannelMask(AudioFormat.CHANNEL_IN_MONO)
                .build()

            val minBuf = AudioRecord.getMinBufferSize(
                sampleRate,
                AudioFormat.CHANNEL_IN_MONO,
                AudioFormat.ENCODING_PCM_16BIT
            ).coerceAtLeast(4096)

            val ar = AudioRecord.Builder()
                .setAudioFormat(format)
                .setBufferSizeInBytes(minBuf * 2)
                .setAudioPlaybackCaptureConfig(captureCfg)
                .build()

            audioRecord = ar
            audioLoopRunning = true
            ar.startRecording()

            audioThread = Thread {
                val frame = ShortArray(1024)
                while (audioLoopRunning) {
                    val read = runCatching { ar.read(frame, 0, frame.size) }.getOrDefault(0)
                    if (read > 64) {
                        PhysicsHub.audioAnalyzer.processPcmFrame(frame, read, System.currentTimeMillis())
                    }
                }
            }.apply { start() }
        } catch (_: Exception) {
            audioLoopRunning = false
        }
    }

    private fun stopProjectionOnly() {
        audioLoopRunning = false
        runCatching { audioThread?.interrupt() }
        audioThread = null
        runCatching { audioRecord?.stop(); audioRecord?.release() }
        audioRecord = null

        runCatching { virtualDisplay?.release() }
        virtualDisplay = null
        runCatching { imageReader?.close() }
        imageReader = null
        runCatching { mediaProjection?.stop() }
        mediaProjection = null
        runCatching { workerThread?.quitSafely() }
        workerThread = null
        workerHandler = null
        PhysicsHub.isCaptureRunning = false
    }

    private fun stopEverything() {
        stopProjectionOnly()
    }

    override fun onDestroy() {
        super.onDestroy()
        stopEverything()
    }
}
