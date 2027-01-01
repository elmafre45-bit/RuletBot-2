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
import android.widget.ImageView
import android.widget.LinearLayout
import android.widget.ScrollView
import android.widget.TextView
import android.widget.Toast

/**
 * RuletBot v9_Final_9 Birleşik (Rulet + Baccarat + Akıllı Avcı + İzleyen Kâr Kilidi)
 */
class MainActivity : Activity() {

    private lateinit var statusTv: TextView
    private lateinit var activeModeTv: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val scroll = ScrollView(this).apply {
            setBackgroundColor(Color.parseColor("#0E1117"))
        }

        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER_HORIZONTAL
            setPadding(40, 52, 40, 56)
        }

        fun makeBtn(label: String, colorHex: String, onClick: () -> Unit): Button {
            return Button(this).apply {
                text = label
                isAllCaps = false
                setTextColor(Color.WHITE)
                textSize = 13.5f
                setTypeface(null, Typeface.BOLD)
                background = GradientDrawable().apply {
                    setColor(Color.parseColor(colorHex))
                    cornerRadius = 22f
                }
                setPadding(24, 22, 24, 22)
                layoutParams = LinearLayout.LayoutParams(
                    LinearLayout.LayoutParams.MATCH_PARENT,
                    LinearLayout.LayoutParams.WRAP_CONTENT
                ).apply { setMargins(0, 10, 0, 10) }
                setOnClickListener { onClick() }
            }
        }

        fun quickSelect(theory: PlayTheory) {
            val cur = StrategyPrefs.load(this)
            StrategyPrefs.save(this, cur.copy(activeTheory = theory))
            RouletteBotService.instance?.selectTheoryFromApp(theory)
            Toast.makeText(this, "Seçildi: ${theory.title}", Toast.LENGTH_SHORT).show()
            refreshStatus()
        }

        // Uygulama logosu (res/drawable/ic_ruletbot_logo.png eklendiyse otomatik gösterir)
        val logoResId = resources.getIdentifier("ic_ruletbot_logo", "drawable", packageName)
        if (logoResId != 0) {
            root.addView(ImageView(this).apply {
                setImageResource(logoResId)
                layoutParams = LinearLayout.LayoutParams(210, 210).apply {
                    setMargins(0, 0, 0, 18)
                }
            })
        }

        root.addView(TextView(this).apply {
            text = "RuletBot v9_Final_9"
            setTextColor(Color.parseColor("#E5C07B"))
            textSize = 23f
            setTypeface(null, Typeface.BOLD)
            setPadding(0, 0, 0, 4)
        })

        root.addView(TextView(this).apply {
            text = "Rulet + Baccarat (BANCĂ • Tie Korumalı)"
            setTextColor(Color.parseColor("#94A3B8"))
            textSize = 12f
            setPadding(0, 0, 0, 14)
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
            setPadding(0, 0, 0, 22)
        }
        root.addView(activeModeTv)

        root.addView(makeBtn("1. Erişim İzni Ver (Erişilebilirlik)", "#2563EB") {
            startActivity(Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS))
        })

        root.addView(makeBtn("2. Üstte Gösterme İzni Ver", "#7C3AED") {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
                startActivity(
                    Intent(
                        Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                        Uri.parse("package:$packageName")
                    )
                )
            }
        })

        root.addView(makeBtn("▶ BAŞLAT", "#16A34A") {
            val svc = RouletteBotService.instance
            if (svc != null) {
                svc.startBotFromApp()
                Toast.makeText(this, "Bot başlatıldı! Masaya geçebilirsiniz.", Toast.LENGTH_LONG).show()
                refreshStatus()
            } else {
                Toast.makeText(this, "Önce 'Erişim İzni Ver' ile servisi açın!", Toast.LENGTH_LONG).show()
                startActivity(Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS))
            }
        })

        root.addView(makeBtn("■ DURDUR", "#DC2626") {
            RouletteBotService.instance?.stopBotFromApp()
            Toast.makeText(this, "Bot durduruldu.", Toast.LENGTH_SHORT).show()
            refreshStatus()
        })

        // Hızlı Mod Geçişi
        root.addView(TextView(this).apply {
            text = "HIZLI MOD SEÇİMİ"
            setTextColor(Color.parseColor("#E5C07B"))
            textSize = 11.5f
            setTypeface(null, Typeface.BOLD)
            setPadding(0, 18, 0, 6)
        })

        root.addView(makeBtn("🎯 Baccarat (BANCĂ • +15/-40 Vur-Kaç)", "#991B1B") {
            quickSelect(PlayTheory.BACCARAT_BANKER)
        })

        val rowQuick = LinearLayout(this).apply {
            orientation = LinearLayout.HORIZONTAL
            layoutParams = LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.MATCH_PARENT,
                LinearLayout.LayoutParams.WRAP_CONTENT
            )
        }
        fun miniModeBtn(lbl: String, hex: String, theory: PlayTheory): Button = Button(this).apply {
            text = lbl
            isAllCaps = false
            setTextColor(Color.WHITE)
            textSize = 11.5f
            setTypeface(null, Typeface.BOLD)
            background = GradientDrawable().apply {
                setColor(Color.parseColor(hex))
                cornerRadius = 18f
            }
            setPadding(10, 20, 10, 20)
            layoutParams = LinearLayout.LayoutParams(0, LinearLayout.LayoutParams.WRAP_CONTENT, 1f).apply {
                setMargins(5, 8, 5, 8)
            }
            setOnClickListener { quickSelect(theory) }
        }
        rowQuick.addView(miniModeBtn("1-3-2-4", "#047857", PlayTheory.SEQ_1324_RB))
        rowQuick.addView(miniModeBtn("Oscar's", "#0369A1", PlayTheory.OSCARS_GRIND_RB))
        rowQuick.addView(miniModeBtn("Avcı 5dk", "#B45309", PlayTheory.SMART_HUNTER))
        root.addView(rowQuick)

        root.addView(makeBtn("⚙ Strateji, Baccarat, Avcı & Kara Kutu Menüsü", "#D97706") {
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
        val extra = if (cfg.activeTheory == PlayTheory.BACCARAT_BANKER) " • ${cfg.baccaratStrategy.shortTag}" else ""
        activeModeTv.text = "Aktif Mod: ${cfg.activeTheory.title}$extra"
        statusTv.text = when {
            svc == null -> "Erişilebilirlik: KAPALI — Önce izin verin"
            svc.isBotRunning() -> "Durum: ÇALIŞIYOR"
            else -> "Erişilebilirlik: AKTİF — BAŞLAT'a basabilirsiniz"
        }
    }
}
