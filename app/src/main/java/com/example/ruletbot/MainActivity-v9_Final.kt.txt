package com.example.ruletbot

import android.app.Activity
import android.content.Intent
import android.graphics.Color
import android.graphics.Typeface
import android.graphics.drawable.GradientDrawable
import android.net.Uri
import android.os.Build
import android.os.Bundle
import android.provider.Settings
import android.view.Gravity
import android.widget.Button
import android.widget.LinearLayout
import android.widget.ScrollView
import android.widget.TextView
import android.widget.Toast

/**
 * RuletBot v9.0 Birlesik (v6.0 Tam Sistem + Akilli Avci)
 * - Erisim Izni Ver, Ustte Goster, BASLAT, DURDUR ve Strateji/Avci Menusu uygulama icinde
 */
class MainActivity : Activity() {

    private lateinit var statusTv: TextView
    private lateinit var activeModeTv: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val scroll = ScrollView(this).apply {
            setBackgroundColor(Color.parseColor("#0F1218"))
        }

        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER_HORIZONTAL
            setPadding(40, 64, 40, 64)
        }

        fun makeBtn(label: String, colorHex: String, onClick: () -> Unit): Button {
            return Button(this).apply {
                text = label
                setTextColor(Color.WHITE)
                textSize = 14f
                setTypeface(null, Typeface.BOLD)
                background = GradientDrawable().apply {
                    setColor(Color.parseColor(colorHex))
                    cornerRadius = 22f
                }
                setPadding(24, 24, 24, 24)
                layoutParams = LinearLayout.LayoutParams(
                    LinearLayout.LayoutParams.MATCH_PARENT,
                    LinearLayout.LayoutParams.WRAP_CONTENT
                ).apply { setMargins(0, 12, 0, 12) }
                setOnClickListener { onClick() }
            }
        }

        root.addView(TextView(this).apply {
            text = "RuletBot v9.0 (v6 + Avcı)"
            setTextColor(Color.WHITE)
            textSize = 22f
            setTypeface(null, Typeface.BOLD)
            setPadding(0, 0, 0, 10)
        })

        statusTv = TextView(this).apply {
            text = "Servis kontrol ediliyor..."
            setTextColor(Color.parseColor("#FFD166"))
            textSize = 13f
            gravity = Gravity.CENTER_HORIZONTAL
            setPadding(0, 0, 0, 6)
        }
        root.addView(statusTv)

        activeModeTv = TextView(this).apply {
            text = "Aktif Mod: -"
            setTextColor(Color.parseColor("#56CCF2"))
            textSize = 13f
            gravity = Gravity.CENTER_HORIZONTAL
            setPadding(0, 0, 0, 26)
        }
        root.addView(activeModeTv)

        root.addView(makeBtn("1. Erişim İzni Ver (Erişilebilirlik)", "#2980B9") {
            startActivity(Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS))
        })

        root.addView(makeBtn("2. Üstte Gösterme İzni Ver", "#7D3C98") {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
                startActivity(
                    Intent(
                        Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                        Uri.parse("package:$packageName")
                    )
                )
            }
        })

        root.addView(makeBtn("▶ BAŞLAT", "#27AE60") {
            val svc = RouletteBotService.instance
            if (svc != null) {
                svc.startBotFromApp()
                Toast.makeText(this, "Bot başlatıldı! Casino uygulamasına geçin.", Toast.LENGTH_LONG).show()
                refreshStatus()
            } else {
                Toast.makeText(this, "Önce 'Erişim İzni Ver' ile servisi açın!", Toast.LENGTH_LONG).show()
                startActivity(Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS))
            }
        })

        root.addView(makeBtn("■ DURDUR", "#C0392B") {
            RouletteBotService.instance?.stopBotFromApp()
            Toast.makeText(this, "Bot durduruldu.", Toast.LENGTH_SHORT).show()
            refreshStatus()
        })

        root.addView(makeBtn("⚙ Strateji, Avcı & Kara Kutu Menüsü", "#D97706") {
            val svc = RouletteBotService.instance
            if (svc != null) {
                svc.openStrategyMenuFromApp()
            } else {
                Toast.makeText(this, "Önce Erişilebilirlik servisini açın.", Toast.LENGTH_SHORT).show()
            }
        })

        scroll.addView(root)
        setContentView(scroll)
    }

    override fun onResume() {
        super.onResume()
        refreshStatus()
    }

    private fun refreshStatus() {
        val svc = RouletteBotService.instance
        val cfg = StrategyPrefs.load(this)
        activeModeTv.text = "Aktif Mod: ${cfg.activeTheory.title}"
        statusTv.text = when {
            svc == null -> "Erişilebilirlik: KAPALI — Önce izin verin"
            svc.isBotRunning() -> "Durum: ÇALIŞIYOR"
            else -> "Erişilebilirlik: AKTİF — BAŞLAT'a basabilirsiniz"
        }
    }
}
