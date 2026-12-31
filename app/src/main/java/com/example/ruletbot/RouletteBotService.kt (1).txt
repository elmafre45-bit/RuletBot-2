package com.example.ruletbot

import android.accessibilityservice.AccessibilityService
import android.accessibilityservice.GestureDescription
import android.content.Context
import android.content.SharedPreferences
import android.graphics.Bitmap
import android.graphics.Color
import android.graphics.Path
import android.graphics.PixelFormat
import android.graphics.Rect
import android.graphics.drawable.GradientDrawable
import android.os.Build
import android.os.Handler
import android.os.Looper
import android.util.DisplayMetrics
import android.view.Display
import android.view.Gravity
import android.view.MotionEvent
import android.view.View
import android.view.WindowManager
import android.view.accessibility.AccessibilityEvent
import android.view.accessibility.AccessibilityNodeInfo
import android.widget.Button
import android.widget.CheckBox
import android.widget.EditText
import android.widget.LinearLayout
import android.widget.ScrollView
import android.widget.TextView
import com.google.mlkit.vision.common.InputImage
import com.google.mlkit.vision.text.TextRecognition
import com.google.mlkit.vision.text.latin.TextRecognizerOptions
import java.util.concurrent.Executors
import kotlin.math.pow

/**
 * RuletBot v7.0 - Akilli Avci (Hunter) Sistemi
 * - Android 14 / HyperOS cokme korumali (TYPE_ACCESSIBILITY_OVERLAY + tam try/catch)
 * - 36 tekil sayi haric tum dis bahisler: Kirmizi/Siyah, Tek/Cift (Impar/Par),
 *   1-18/19-36, 1./2./3. Duzine, 1./2./3. Kolon
 * - Lobi asagi-yukari tarama, odaya giriste reklam gecme, sure bekleme,
 *   seri bozulmadiysa tersine bahis + 2x katlama, cikista "Parasește jocul" akilli tiklama
 */
class RouletteBotService : AccessibilityService() {

    companion object {
        @Volatile
        var instance: RouletteBotService? = null

        const val PREFS_NAME = "ruletbot_v7_prefs"

        // Avrupa ruleti kirmizi sayilari
        val RED_NUMBERS = setOf(
            1, 3, 5, 7, 9, 12, 14, 16, 18,
            19, 21, 23, 25, 27, 30, 32, 34, 36
        )

        val COL1_NUMBERS = (1..34 step 3).toSet() // 1,4,7,...,34
        val COL2_NUMBERS = (2..35 step 3).toSet() // 2,5,8,...,35
        val COL3_NUMBERS = (3..36 step 3).toSet() // 3,6,9,...,36
    }

    enum class BotState {
        IDLE,
        LOBBY_SCAN,
        ENTERING_ROOM,
        WAIT_BETTING_OPEN,
        VERIFY_IN_ROOM_STREAK,
        PLACING_BET,
        WAIT_SPIN_RESULT,
        EXITING_ROOM
    }

    enum class BetTarget(val labelTr: String, val multiplier: Int) {
        RED("Kırmızı", 2),
        BLACK("Siyah", 2),
        ODD("Tek (IMPAR)", 2),
        EVEN("Çift (PAR)", 2),
        LOW_1_18("1-18", 2),
        HIGH_19_36("19-36", 2),
        DOZEN_1("1. Düzine (1-12)", 3),
        DOZEN_2("2. Düzine (13-24)", 3),
        DOZEN_3("3. Düzine (25-36)", 3),
        COL_1("1. Kolon (2:1)", 3),
        COL_2("2. Kolon (2:1)", 3),
        COL_3("3. Kolon (2:1)", 3)
    }

    data class DetectedOpportunity(
        val target: BetTarget,
        val missCount: Int,
        val cardCenterX: Float,
        val cardCenterY: Float
    )

    private lateinit var prefs: SharedPreferences
    private var windowManager: WindowManager? = null
    private var floatingView: View? = null
    private var settingsDialogView: View? = null

    private var statusTextView: TextView? = null
    private var startStopBtn: Button? = null
    private var infoTextView: TextView? = null

    private val mainHandler = Handler(Looper.getMainLooper())
    private val bgExecutor = Executors.newSingleThreadExecutor()
    private val textRecognizer by lazy {
        TextRecognition.getClient(TextRecognizerOptions.DEFAULT_OPTIONS)
    }

    // Ekran boyutlari
    private var screenW = 1080
    private var screenH = 2400

    // Bot durum degiskenleri
    @Volatile
    private var isRunning = false
    private var state = BotState.IDLE
    private var scrollDownDirection = true
    private var scrollStepCount = 0
    private val maxScrollStepsBeforeReverse = 4

    // Aktif av hedefi
    private var activeTarget: BetTarget? = null
    private var currentMartingaleStep = 0
    private var lastKnownTopNumber: Int? = null
    private var totalLossSteps = 0
    private var enterRoomAttempts = 0
    private var waitSpinTicks = 0
    private var exitAttempts = 0

    // Kullanici ayarlari
    private var roomStreakThreshold = 9        // Masa ici kesin giris esigi (or. 9)
    private var lobbyPreScanThreshold = 5      // Lobide max 6 sayi gorundugu icin on-eleme esigi (or. 5-6)
    private var martingaleMultiplier = 2       // Kaybedince katlama (or. 2x)
    private var maxMartingaleSteps = 5         // Guvenlik: max katlama adimi
    private var maxDailyLossUnits = 50         // Guvenlik: max birim kayip limiti

    // Aktif dis bahis gruplari
    private var enableColor = true
    private var enableParity = true
    private var enableHighLow = true
    private var enableDozens = true
    private var enableColumns = true

    override fun onServiceConnected() {
        super.onServiceConnected()
        instance = this
        try {
            prefs = getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
            loadSettings()
            updateScreenMetrics()
            createFloatingPanel()
            updateUi("Hazır. Başlat'a basın.")
        } catch (e: Throwable) {
            // Android 14 / HyperOS cokmesini engelle
            e.printStackTrace()
        }
    }

    override fun onAccessibilityEvent(event: AccessibilityEvent?) {
        // Akilli popup/cikis kontrolu: Cikista "Parasește jocul" cikarsa yakala
        if (!isRunning) return
        if (state == BotState.EXITING_ROOM) {
            tryClickNodeByText(listOf("Părăsește jocul", "Parasește jocul", "Leave game", "Çık"))
        }
    }

    override fun onInterrupt() {
        stopBot("Servis kesildi.")
    }

    override fun onDestroy() {
        super.onDestroy()
        stopBot("Servis kapatıldı.")
        removeFloatingPanel()
        removeSettingsPanel()
        instance = null
    }

    private fun updateScreenMetrics() {
        try {
            windowManager = getSystemService(WINDOW_SERVICE) as WindowManager
            val dm = DisplayMetrics()
            @Suppress("DEPRECATION")
            windowManager?.defaultDisplay?.getRealMetrics(dm)
            if (dm.widthPixels > 0 && dm.heightPixels > 0) {
                screenW = dm.widthPixels
                screenH = dm.heightPixels
            }
        } catch (_: Throwable) {
        }
    }

    private fun loadSettings() {
        roomStreakThreshold = prefs.getInt("room_threshold", 9).coerceIn(3, 25)
        lobbyPreScanThreshold = prefs.getInt("lobby_threshold", 5).coerceIn(3, 6)
        martingaleMultiplier = prefs.getInt("martingale_mult", 2).coerceIn(2, 4)
        maxMartingaleSteps = prefs.getInt("max_steps", 5).coerceIn(1, 10)
        maxDailyLossUnits = prefs.getInt("max_loss", 50).coerceIn(5, 1000)

        enableColor = prefs.getBoolean("en_color", true)
        enableParity = prefs.getBoolean("en_parity", true)
        enableHighLow = prefs.getBoolean("en_highlow", true)
        enableDozens = prefs.getBoolean("en_dozens", true)
        enableColumns = prefs.getBoolean("en_columns", true)
    }

    private fun saveSettings() {
        prefs.edit()
            .putInt("room_threshold", roomStreakThreshold)
            .putInt("lobby_threshold", lobbyPreScanThreshold)
            .putInt("martingale_mult", martingaleMultiplier)
            .putInt("max_steps", maxMartingaleSteps)
            .putInt("max_loss", maxDailyLossUnits)
            .putBoolean("en_color", enableColor)
            .putBoolean("en_parity", enableParity)
            .putBoolean("en_highlow", enableHighLow)
            .putBoolean("en_dozens", enableDozens)
            .putBoolean("en_columns", enableColumns)
            .apply()
    }

    // ==================== YUZEN PANEL (BASLAT / DURDUR / AYARLAR) ====================

    private fun createFloatingPanel() {
        removeFloatingPanel()
        val wm = windowManager ?: return

        val container = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(24, 18, 24, 18)
            background = GradientDrawable().apply {
                setColor(Color.parseColor("#E61A1D24"))
                cornerRadius = 28f
                setStroke(3, Color.parseColor("#FF2ECC71"))
            }
        }

        val title = TextView(this).apply {
            text = "RuletBot v7 Avcı"
            setTextColor(Color.WHITE)
            textSize = 13f
            setPadding(0, 0, 0, 6)
        }

        statusTextView = TextView(this).apply {
            text = "Durum: Beklemede"
            setTextColor(Color.parseColor("#FFD166"))
            textSize = 11f
        }

        infoTextView = TextView(this).apply {
            text = "Eşik: $roomStreakThreshold | Kat: ${martingaleMultiplier}x"
            setTextColor(Color.parseColor("#B0BEC5"))
            textSize = 10f
            setPadding(0, 2, 0, 10)
        }

        val btnRow = LinearLayout(this).apply {
            orientation = LinearLayout.HORIZONTAL
        }

        startStopBtn = Button(this).apply {
            text = "BAŞLAT"
            textSize = 11f
            setTextColor(Color.WHITE)
            setBackgroundColor(Color.parseColor("#27AE60"))
            setPadding(20, 8, 20, 8)
            setOnClickListener {
                if (isRunning) stopBot("Kullanıcı durdurdu.") else startBot()
            }
        }

        val settingsBtn = Button(this).apply {
            text = "AYAR"
            textSize = 11f
            setTextColor(Color.WHITE)
            setBackgroundColor(Color.parseColor("#2980B9"))
            setPadding(16, 8, 16, 8)
            setOnClickListener { showSettingsPanel() }
        }

        btnRow.addView(startStopBtn)
        val spacer = View(this).apply { layoutParams = LinearLayout.LayoutParams(12, 1) }
        btnRow.addView(spacer)
        btnRow.addView(settingsBtn)

        container.addView(title)
        container.addView(statusTextView)
        container.addView(infoTextView)
        container.addView(btnRow)

        val layoutType = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            WindowManager.LayoutParams.TYPE_ACCESSIBILITY_OVERLAY
        } else {
            @Suppress("DEPRECATION")
            WindowManager.LayoutParams.TYPE_PHONE
        }

        val params = WindowManager.LayoutParams(
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.WRAP_CONTENT,
            layoutType,
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE or WindowManager.LayoutParams.FLAG_LAYOUT_IN_SCREEN,
            PixelFormat.TRANSLUCENT
        ).apply {
            gravity = Gravity.TOP or Gravity.START
            x = 24
            y = 220
        }

        // Suruklenebilir panel
        var initX = 0
        var initY = 0
        var touchX = 0f
        var touchY = 0f
        title.setOnTouchListener { _, event ->
            when (event.action) {
                MotionEvent.ACTION_DOWN -> {
                    initX = params.x
                    initY = params.y
                    touchX = event.rawX
                    touchY = event.rawY
                    true
                }
                MotionEvent.ACTION_MOVE -> {
                    params.x = initX + (event.rawX - touchX).toInt()
                    params.y = initY + (event.rawY - touchY).toInt()
                    try { wm.updateViewLayout(container, params) } catch (_: Throwable) {}
                    true
                }
                else -> false
            }
        }

        try {
            wm.addView(container, params)
            floatingView = container
        } catch (e: Throwable) {
            e.printStackTrace()
        }
    }

    private fun removeFloatingPanel() {
        try {
            floatingView?.let { windowManager?.removeView(it) }
        } catch (_: Throwable) {
        } finally {
            floatingView = null
        }
    }

    // ==================== AYARLAR EKRANI ====================

    private fun showSettingsPanel() {
        removeSettingsPanel()
        val wm = windowManager ?: return

        val scroll = ScrollView(this).apply {
            background = GradientDrawable().apply {
                setColor(Color.parseColor("#F214171F"))
                cornerRadius = 28f
                setStroke(3, Color.parseColor("#3498DB"))
            }
            setPadding(32, 28, 32, 28)
        }

        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
        }

        fun addLabel(txt: String) {
            root.addView(TextView(this).apply {
                text = txt
                setTextColor(Color.WHITE)
                textSize = 12f
                setPadding(0, 12, 0, 4)
            })
        }

        fun addNumberInput(initial: Int): EditText {
            return EditText(this).apply {
                setText(initial.toString())
                setTextColor(Color.WHITE)
                setBackgroundColor(Color.parseColor("#2A2F3D"))
                setPadding(16, 10, 16, 10)
                inputType = android.text.InputType.TYPE_CLASS_NUMBER
                root.addView(this)
            }
        }

        fun addCheck(label: String, checked: Boolean): CheckBox {
            return CheckBox(this).apply {
                text = label
                isChecked = checked
                setTextColor(Color.WHITE)
                textSize = 12f
                root.addView(this)
            }
        }

        addLabel("AVCI AYARLARI (v7.0)")
        addLabel("Masa İçi Seri Eşiği (ör. 9 gelmeme):")
        val etRoomThresh = addNumberInput(roomStreakThreshold)

        addLabel("Lobi Ön-Eleme Eşiği (3-6 arası, lobide 6 sayı görünür):")
        val etLobbyThresh = addNumberInput(lobbyPreScanThreshold)

        addLabel("Kayıp Katlama Çarpanı (ör. 2 = 2x):")
        val etMult = addNumberInput(martingaleMultiplier)

        addLabel("Maksimum Katlama Adımı (Güvenlik):")
        val etMaxSteps = addNumberInput(maxMartingaleSteps)

        addLabel("Maksimum Birim Kayıp Limiti (Durdurma):")
        val etMaxLoss = addNumberInput(maxDailyLossUnits)

        addLabel("Taranacak Dış Bahis Grupları (36 sayı hariç):")
        val cbColor = addCheck("Kırmızı / Siyah", enableColor)
        val cbParity = addCheck("Tek (IMPAR) / Çift (PAR)", enableParity)
        val cbHighLow = addCheck("1-18 / 19-36", enableHighLow)
        val cbDozens = addCheck("1. / 2. / 3. Düzine (1-12, 13-24, 25-36)", enableDozens)
        val cbColumns = addCheck("1. / 2. / 3. Kolon (2:1)", enableColumns)

        val btnBar = LinearLayout(this).apply {
            orientation = LinearLayout.HORIZONTAL
            setPadding(0, 20, 0, 0)
        }

        val saveBtn = Button(this).apply {
            text = "KAYDET"
            setTextColor(Color.WHITE)
            setBackgroundColor(Color.parseColor("#27AE60"))
            setOnClickListener {
                roomStreakThreshold = etRoomThresh.text.toString().toIntOrNull()?.coerceIn(3, 25) ?: 9
                lobbyPreScanThreshold = etLobbyThresh.text.toString().toIntOrNull()?.coerceIn(3, 6) ?: 5
                martingaleMultiplier = etMult.text.toString().toIntOrNull()?.coerceIn(2, 4) ?: 2
                maxMartingaleSteps = etMaxSteps.text.toString().toIntOrNull()?.coerceIn(1, 10) ?: 5
                maxDailyLossUnits = etMaxLoss.text.toString().toIntOrNull()?.coerceIn(5, 1000) ?: 50

                enableColor = cbColor.isChecked
                enableParity = cbParity.isChecked
                enableHighLow = cbHighLow.isChecked
                enableDozens = cbDozens.isChecked
                enableColumns = cbColumns.isChecked

                saveSettings()
                removeSettingsPanel()
                updateUi("Ayarlar kaydedildi.")
            }
        }

        val cancelBtn = Button(this).apply {
            text = "KAPAT"
            setTextColor(Color.WHITE)
            setBackgroundColor(Color.parseColor("#C0392B"))
            setOnClickListener { removeSettingsPanel() }
        }

        btnBar.addView(saveBtn)
        btnBar.addView(View(this).apply { layoutParams = LinearLayout.LayoutParams(16, 1) })
        btnBar.addView(cancelBtn)
        root.addView(btnBar)
        scroll.addView(root)

        val layoutType = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            WindowManager.LayoutParams.TYPE_ACCESSIBILITY_OVERLAY
        } else {
            @Suppress("DEPRECATION")
            WindowManager.LayoutParams.TYPE_PHONE
        }

        val params = WindowManager.LayoutParams(
            (screenW * 0.88).toInt(),
            (screenH * 0.72).toInt(),
            layoutType,
            WindowManager.LayoutParams.FLAG_LAYOUT_IN_SCREEN,
            PixelFormat.TRANSLUCENT
        ).apply {
            gravity = Gravity.CENTER
        }

        try {
            wm.addView(scroll, params)
            settingsDialogView = scroll
        } catch (e: Throwable) {
            e.printStackTrace()
        }
    }

    private fun removeSettingsPanel() {
        try {
            settingsDialogView?.let { windowManager?.removeView(it) }
        } catch (_: Throwable) {
        } finally {
            settingsDialogView = null
        }
    }

    // ==================== BASLAT / DURDUR KONTROLU ====================

    fun startBot() {
        if (isRunning) return
        loadSettings()
        isRunning = true
        state = BotState.LOBBY_SCAN
        scrollDownDirection = true
        scrollStepCount = 0
        activeTarget = null
        currentMartingaleStep = 0
        totalLossSteps = 0
        updateUi("Avcı başladı: Lobi taranıyor...")
        scheduleNextTick(800)
    }

    fun stopBot(reason: String) {
        isRunning = false
        state = BotState.IDLE
        mainHandler.removeCallbacksAndMessages(null)
        updateUi("Durduruldu: $reason")
    }

    private fun updateUi(msg: String) {
        mainHandler.post {
            statusTextView?.text = msg
            infoTextView?.text = "Eşik: $roomStreakThreshold (Lobi:$lobbyPreScanThreshold) | ${martingaleMultiplier}x | Kayıp:$totalLossSteps/$maxDailyLossUnits"
            startStopBtn?.text = if (isRunning) "DURDUR" else "BAŞLAT"
            startStopBtn?.setBackgroundColor(
                Color.parseColor(if (isRunning) "#C0392B" else "#27AE60")
            )
        }
    }

    private fun scheduleNextTick(delayMs: Long) {
        if (!isRunning) return
        mainHandler.postDelayed({ runStateMachine() }, delayMs)
    }

    // ==================== AKILLI AVCI DURUM MAKINESI ====================

    private fun runStateMachine() {
        if (!isRunning) return

        // Guvenlik: Gunluk kayip limiti kontrolu
        if (totalLossSteps >= maxDailyLossUnits) {
            stopBot("Kayıp limiti ($maxDailyLossUnits) doldu!")
            return
        }

        when (state) {
            BotState.IDLE -> return

            BotState.LOBBY_SCAN -> {
                updateUi("Lobi taranıyor (${if (scrollDownDirection) "Aşağı" else "Yukarı"})...")
                captureAndAnalyzeScreen { ocrText, blocks ->
                    val opp = findLobbyOpportunity(blocks)
                    if (opp != null) {
                        activeTarget = opp.target
                        enterRoomAttempts = 0
                        updateUi("Fırsat: ${opp.target.labelTr} (${opp.missCount}x)! Odaya giriliyor...")
                        performTap(opp.cardCenterX, opp.cardCenterY)
                        state = BotState.ENTERING_ROOM
                        scheduleNextTick(3500)
                    } else {
                        performLobbyScroll()
                        scheduleNextTick(2200)
                    }
                }
            }

            BotState.ENTERING_ROOM -> {
                enterRoomAttempts++
                updateUi("Oda yükleniyor / reklam geçiliyor ($enterRoomAttempts)...")
                captureAndAnalyzeScreen { fullText, _ ->
                    val upper = fullText.uppercase()
                    // Masa ici belirtecleri (PRIMUL 12, PAR, IMPAR, SOLD, 1-18)
                    val inTable = upper.contains("PRIMUL") || upper.contains("IMPAR") ||
                        upper.contains("1-18") || upper.contains("SOLD") || upper.contains("2:1")

                    if (inTable) {
                        state = BotState.WAIT_BETTING_OPEN
                        scheduleNextTick(1200)
                    } else if (enterRoomAttempts >= 6) {
                        // Oda acilmadiysa cikis dene
                        state = BotState.EXITING_ROOM
                        exitAttempts = 0
                        scheduleNextTick(1000)
                    } else {
                        // Reklam / giris ekrani varsa ekranin ortasina basip gec
                        performTap(screenW * 0.50f, screenH * 0.50f)
                        scheduleNextTick(2500)
                    }
                }
            }

            BotState.WAIT_BETTING_OPEN -> {
                updateUi("Bahis süresi kontrol ediliyor...")
                captureAndAnalyzeScreen { fullText, blocks ->
                    val timerVal = detectCountdownTimer(blocks)
                    if (timerVal != null && timerVal >= 5) {
                        updateUi("Süre açık (${timerVal}sn). Seri doğrulanıyor...")
                        state = BotState.VERIFY_IN_ROOM_STREAK
                        scheduleNextTick(700)
                    } else {
                        updateUi("Süre bekleniyor...")
                        scheduleNextTick(2000)
                    }
                }
            }

            BotState.VERIFY_IN_ROOM_STREAK -> {
                captureAndAnalyzeScreen { _, blocks ->
                    val history = extractInRoomHistory(blocks)
                    val verified = findBestOpportunityFromHistory(history, roomStreakThreshold)

                    if (verified != null) {
                        activeTarget = verified.first
                        lastKnownTopNumber = history.firstOrNull()
                        currentMartingaleStep = 0
                        updateUi("DOĞRULANDI: ${verified.first.labelTr} (${verified.second}x gelmedi)!")
                        state = BotState.PLACING_BET
                        scheduleNextTick(800)
                    } else {
                        updateUi("Seri bozulmuş / ${roomStreakThreshold} değil (${history.size} sayı). Çıkılıyor...")
                        state = BotState.EXITING_ROOM
                        exitAttempts = 0
                        scheduleNextTick(1000)
                    }
                }
            }

            BotState.PLACING_BET -> {
                val target = activeTarget
                if (target == null) {
                    state = BotState.EXITING_ROOM
                    scheduleNextTick(1000)
                    return
                }
                if (currentMartingaleStep >= maxMartingaleSteps) {
                    updateUi("Max katlama ($maxMartingaleSteps) bitti. Odadan çıkılıyor...")
                    state = BotState.EXITING_ROOM
                    exitAttempts = 0
                    scheduleNextTick(1500)
                    return
                }

                val units = martingaleMultiplier.toDouble().pow(currentMartingaleStep.toDouble()).toInt()
                updateUi("Bahis: ${target.labelTr} | Adım ${currentMartingaleStep + 1} (${units}x)")

                // Hedef bolgeye tikla (birim sayisi kadar)
                val (tx, ty) = getBetCoordinates(target)
                tapMultipleTimes(tx, ty, units) {
                    waitSpinTicks = 0
                    state = BotState.WAIT_SPIN_RESULT
                    scheduleNextTick(6000)
                }
            }

            BotState.WAIT_SPIN_RESULT -> {
                waitSpinTicks++
                updateUi("Çark sonucu bekleniyor ($waitSpinTicks)...")
                captureAndAnalyzeScreen { _, blocks ->
                    val history = extractInRoomHistory(blocks)
                    val newest = history.firstOrNull()

                    if (newest != null && newest != lastKnownTopNumber) {
                        lastKnownTopNumber = newest
                        val target = activeTarget!!
                        if (isWinningNumber(newest, target)) {
                            updateUi("KAZANDI ($newest -> ${target.labelTr})! Lobiye dönülüyor...")
                            currentMartingaleStep = 0
                            state = BotState.EXITING_ROOM
                            exitAttempts = 0
                            scheduleNextTick(1500)
                        } else {
                            val lostUnits = martingaleMultiplier.toDouble().pow(currentMartingaleStep.toDouble()).toInt()
                            totalLossSteps += lostUnits
                            currentMartingaleStep++
                            updateUi("Kaybetti ($newest). ${martingaleMultiplier}x katlanıyor...")
                            state = BotState.WAIT_BETTING_OPEN
                            scheduleNextTick(2000)
                        }
                    } else if (waitSpinTicks > 20) {
                        updateUi("Sonuç zaman aşımı. Odadan çıkılıyor...")
                        state = BotState.EXITING_ROOM
                        exitAttempts = 0
                        scheduleNextTick(1000)
                    } else {
                        scheduleNextTick(3000)
                    }
                }
            }

            BotState.EXITING_ROOM -> {
                exitAttempts++
                updateUi("Odadan çıkılıyor ($exitAttempts)...")
                // 1) Once "Parasește jocul" cikis pop-up'i var mi kontrol et
                val clickedPopup = tryClickNodeByText(
                    listOf("Părăsește jocul", "Parasește jocul", "Paraseste jocul", "Leave game")
                )
                if (clickedPopup) {
                    updateUi("Çıkış onaylandı (Părăsește jocul). Lobiye dönüldü.")
                    state = BotState.LOBBY_SCAN
                    scheduleNextTick(2500)
                    return
                }

                // 2) Ekrani kontrol et: Lobide miyiz yoksa hala odada miyiz?
                captureAndAnalyzeScreen { fullText, blocks ->
                    val upper = fullText.uppercase()
                    if (upper.contains("RULETA") && (upper.contains("JOCURI") || upper.contains("PRAGMATIC"))) {
                        updateUi("Lobiye dönüldü. Tarama sürüyor...")
                        state = BotState.LOBBY_SCAN
                        scheduleNextTick(1500)
                    } else if (upper.contains("PĂRĂSEȘTE") || upper.contains("PARASESTE") || upper.contains("AȘTEAPTĂ")) {
                        // OCR ile "Parasește jocul" butonunu bulup tikla (ekranin alt kismi)
                        val exitBtn = blocks.firstOrNull {
                            it.text.uppercase().contains("PĂRĂSE") || it.text.uppercase().contains("PARASE")
                        }
                        if (exitBtn != null) {
                            performTap(exitBtn.box.exactCenterX(), exitBtn.box.exactCenterY())
                        } else {
                            // 32red ekranindaki beyaz "Parasește jocul" butonunun yaklasik konumu
                            performTap(screenW * 0.50f, screenH * 0.89f)
                        }
                        scheduleNextTick(2000)
                    } else {
                        // Sag ustteki X butonuna bas
                        performTap(screenW * 0.925f, screenH * 0.075f)
                        scheduleNextTick(2000)
                    }
                }
            }
        }
    }

    // ==================== STRATEJI VE SERI ANALIZI ====================

    private fun isWinningNumber(num: Int, target: BetTarget): Boolean {
        if (num == 0) return false
        return when (target) {
            BetTarget.RED -> num in RED_NUMBERS
            BetTarget.BLACK -> num !in RED_NUMBERS
            BetTarget.ODD -> num % 2 == 1
            BetTarget.EVEN -> num % 2 == 0
            BetTarget.LOW_1_18 -> num in 1..18
            BetTarget.HIGH_19_36 -> num in 19..36
            BetTarget.DOZEN_1 -> num in 1..12
            BetTarget.DOZEN_2 -> num in 13..24
            BetTarget.DOZEN_3 -> num in 25..36
            BetTarget.COL_1 -> num in COL1_NUMBERS
            BetTarget.COL_2 -> num in COL2_NUMBERS
            BetTarget.COL_3 -> num in COL3_NUMBERS
        }
    }

    private fun getEnabledTargets(): List<BetTarget> {
        val list = mutableListOf<BetTarget>()
        if (enableColor) { list.add(BetTarget.RED); list.add(BetTarget.BLACK) }
        if (enableParity) { list.add(BetTarget.ODD); list.add(BetTarget.EVEN) }
        if (enableHighLow) { list.add(BetTarget.LOW_1_18); list.add(BetTarget.HIGH_19_36) }
        if (enableDozens) { list.add(BetTarget.DOZEN_1); list.add(BetTarget.DOZEN_2); list.add(BetTarget.DOZEN_3) }
        if (enableColumns) { list.add(BetTarget.COL_1); list.add(BetTarget.COL_2); list.add(BetTarget.COL_3) }
        return list
    }

    /**
     * Verilen sayi gecmisinde (soldan saga en yeniden eskiye),
     * bir hedefin ust uste kac kez GELMEDIGINI hesaplar.
     * Ornek: Son 9 sayi Kirmizi ise, Siyah 9 kez gelmemistir -> Hedef: BLACK (9).
     */
    private fun findBestOpportunityFromHistory(history: List<Int>, threshold: Int): Pair<BetTarget, Int>? {
        if (history.size < threshold) return null
        var best: Pair<BetTarget, Int>? = null
        for (target in getEnabledTargets()) {
            var misses = 0
            for (n in history) {
                if (!isWinningNumber(n, target)) misses++ else break
            }
            if (misses >= threshold) {
                if (best == null || misses > best.second) {
                    best = target to misses
                }
            }
        }
        return best
    }

    // ==================== OCR VE EKRAN OKUMA ====================

    data class OcrBlock(val text: String, val box: Rect)

    private fun captureAndAnalyzeScreen(callback: (String, List<OcrBlock>) -> Unit) {
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.R) {
            callback("", emptyList())
            return
        }
        try {
            takeScreenshot(
                Display.DEFAULT_DISPLAY,
                bgExecutor,
                object : TakeScreenshotCallback {
                    override fun onSuccess(screenshot: ScreenshotResult) {
                        try {
                            val hwBitmap = Bitmap.wrapHardwareBuffer(
                                screenshot.hardwareBuffer,
                                screenshot.colorSpace
                            )
                            val bitmap = hwBitmap?.copy(Bitmap.Config.ARGB_8888, false)
                            screenshot.hardwareBuffer.close()
                            if (bitmap == null) {
                                mainHandler.post { callback("", emptyList()) }
                                return
                            }
                            val image = InputImage.fromBitmap(bitmap, 0)
                            textRecognizer.process(image)
                                .addOnSuccessListener { visionText ->
                                    val blocks = mutableListOf<OcrBlock>()
                                    for (b in visionText.textBlocks) {
                                        for (line in b.lines) {
                                            val box = line.boundingBox ?: continue
                                            blocks.add(OcrBlock(line.text, box))
                                        }
                                    }
                                    bitmap.recycle()
                                    mainHandler.post { callback(visionText.text, blocks) }
                                }
                                .addOnFailureListener {
                                    bitmap.recycle()
                                    mainHandler.post { callback("", emptyList()) }
                                }
                        } catch (_: Throwable) {
                            mainHandler.post { callback("", emptyList()) }
                        }
                    }

                    override fun onFailure(errorCode: Int) {
                        mainHandler.post { callback("", emptyList()) }
                    }
                }
            )
        } catch (_: Throwable) {
            callback("", emptyList())
        }
    }

    /**
     * Lobi kartlarindaki 6'li sayi seritlerini tarar.
     */
    private fun findLobbyOpportunity(blocks: List<OcrBlock>): DetectedOpportunity? {
        val numRegex = Regex("\\b([0-9]|[12][0-9]|3[0-6])\\b")
        for (block in blocks) {
            // Ust durum cubugunu yoksay
            if (block.box.top < screenH * 0.12) continue
            val nums = numRegex.findAll(block.text)
                .mapNotNull { it.value.toIntOrNull() }
                .filter { it in 0..36 }
                .toList()

            if (nums.size >= 5) {
                val opp = findBestOpportunityFromHistory(nums, lobbyPreScanThreshold)
                if (opp != null) {
                    // Kartin merkezine (sayi seridinin biraz ustune) tikla
                    val clickX = block.box.exactCenterX()
                    val clickY = (block.box.top - screenH * 0.05f).coerceAtLeast(screenH * 0.15f)
                    return DetectedOpportunity(opp.first, opp.second, clickX, clickY)
                }
            }
        }
        return null
    }

    /**
     * Masa icindeki alt veya ust gecmis seridinden sayilari okur.
     */
    private fun extractInRoomHistory(blocks: List<OcrBlock>): List<Int> {
        val numRegex = Regex("\\b([0-9]|[12][0-9]|3[0-6])\\b")
        // Alt gecmis seridi (y ~ %74-%82) veya ust gecmis seridi (y ~ %10-%16)
        val candidates = blocks.filter { b ->
            val yRatio = b.box.exactCenterY() / screenH.toFloat()
            (yRatio in 0.72f..0.83f) || (yRatio in 0.10f..0.17f)
        }.sortedBy { it.box.left }

        val numbers = mutableListOf<Int>()
        for (b in candidates) {
            val found = numRegex.findAll(b.text).mapNotNull { it.value.toIntOrNull() }.toList()
            numbers.addAll(found)
        }
        return numbers
    }

    /**
     * Sol ustteki geri sayim sayacini (or. "20") tespit eder.
     */
    private fun detectCountdownTimer(blocks: List<OcrBlock>): Int? {
        for (b in blocks) {
            val xRatio = b.box.exactCenterX() / screenW.toFloat()
            val yRatio = b.box.exactCenterY() / screenH.toFloat()
            if (xRatio < 0.25f && yRatio in 0.11f..0.24f) {
                val n = b.text.trim().toIntOrNull()
                if (n != null && n in 1..30) return n
            }
        }
        return null
    }

    // ==================== 32RED / PRAGMATIC MASA KOORDINATLARI ====================

    private fun getBetCoordinates(target: BetTarget): Pair<Float, Float> {
        // 32red dikey Pragmatic Play masa duzenine gore oransal koordinatlar
        return when (target) {
            BetTarget.LOW_1_18 -> screenW * 0.15f to screenH * 0.27f
            BetTarget.EVEN     -> screenW * 0.15f to screenH * 0.35f
            BetTarget.RED      -> screenW * 0.15f to screenH * 0.43f
            BetTarget.BLACK    -> screenW * 0.15f to screenH * 0.51f
            BetTarget.ODD      -> screenW * 0.15f to screenH * 0.59f
            BetTarget.HIGH_19_36 -> screenW * 0.15f to screenH * 0.67f

            BetTarget.DOZEN_1  -> screenW * 0.24f to screenH * 0.31f
            BetTarget.DOZEN_2  -> screenW * 0.24f to screenH * 0.47f
            BetTarget.DOZEN_3  -> screenW * 0.24f to screenH * 0.63f

            BetTarget.COL_1    -> screenW * 0.37f to screenH * 0.72f
            BetTarget.COL_2    -> screenW * 0.53f to screenH * 0.72f
            BetTarget.COL_3    -> screenW * 0.69f to screenH * 0.72f
        }
    }

    // ==================== DOKUNMA, KAYDIRMA VE AKILLI TIKLAMA ====================

    private fun performTap(x: Float, y: Float) {
        try {
            val path = Path().apply { moveTo(x, y) }
            val gesture = GestureDescription.Builder()
                .addStroke(GestureDescription.StrokeDescription(path, 0, 70))
                .build()
            dispatchGesture(gesture, null, null)
        } catch (_: Throwable) {
        }
    }

    private fun tapMultipleTimes(x: Float, y: Float, count: Int, onDone: () -> Unit) {
        val safeCount = count.coerceIn(1, 32)
        var done = 0
        fun next() {
            if (!isRunning) return
            if (done >= safeCount) {
                onDone()
                return
            }
            performTap(x, y)
            done++
            mainHandler.postDelayed({ next() }, 240)
        }
        next()
    }

    private fun performLobbyScroll() {
        val startY = if (scrollDownDirection) screenH * 0.76f else screenH * 0.28f
        val endY = if (scrollDownDirection) screenH * 0.28f else screenH * 0.76f
        val x = screenW * 0.50f
        try {
            val path = Path().apply {
                moveTo(x, startY)
                lineTo(x, endY)
            }
            val gesture = GestureDescription.Builder()
                .addStroke(GestureDescription.StrokeDescription(path, 0, 480))
                .build()
            dispatchGesture(gesture, null, null)
        } catch (_: Throwable) {
        }

        scrollStepCount++
        if (scrollStepCount >= maxScrollStepsBeforeReverse) {
            scrollStepCount = 0
            scrollDownDirection = !scrollDownDirection
        }
    }

    private fun tryClickNodeByText(keywords: List<String>): Boolean {
        val root = rootInActiveWindow ?: return false
        for (kw in keywords) {
            val nodes = root.findAccessibilityNodeInfosByText(kw)
            if (!nodes.isNullOrEmpty()) {
                for (node in nodes) {
                    if (clickNodeOrParent(node)) return true
                }
            }
        }
        return false
    }

    private fun clickNodeOrParent(node: AccessibilityNodeInfo?): Boolean {
        var cur = node
        var depth = 0
        while (cur != null && depth < 5) {
            if (cur.isClickable) {
                return cur.performAction(AccessibilityNodeInfo.ACTION_CLICK)
            }
            cur = cur.parent
            depth++
        }
        return false
    }
}
