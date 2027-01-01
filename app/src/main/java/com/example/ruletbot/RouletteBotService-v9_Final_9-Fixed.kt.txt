package com.example.ruletbot

import android.accessibilityservice.AccessibilityService
import android.accessibilityservice.GestureDescription
import android.content.ClipData
import android.content.ClipboardManager
import android.content.Context
import android.graphics.*
import android.os.Build
import android.os.VibrationEffect
import android.os.Vibrator
import android.view.*
import android.view.accessibility.AccessibilityEvent
import android.widget.Button
import android.widget.LinearLayout
import android.widget.ScrollView
import android.widget.TextView
import android.widget.Toast
import com.google.mlkit.vision.common.InputImage
import com.google.mlkit.vision.text.Text
import com.google.mlkit.vision.text.TextRecognition
import com.google.mlkit.vision.text.TextRecognizer
import com.google.mlkit.vision.text.latin.TextRecognizerOptions
import kotlinx.coroutines.*
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale
import kotlin.coroutines.resume
import kotlin.math.*
import kotlin.random.Random

enum class BetBoxState { UNKNOWN, ACTIVE_BET, LAST_WIN }
data class BetBoxRead(val state: BetBoxState, val amount: Double? = null)

// =============================================================================
// v9_Final_9 BACCARAT TANIMLARI (Pragmatic Speed / 32Rosu Baccarat)
// =============================================================================
enum class BaccaratStrategy(val title: String, val shortTag: String, val isBanker: Boolean) {
    BANKER_OSCAR("BANCĂ + Oscar's Grind (Önerilen)", "B-OSC", true),
    BANKER_1324("BANCĂ + 1-3-2-4 Güvenli", "B-1324", true),
    BANKER_FLAT("BANCĂ + Sabit Bahis", "B-SBT", true),
    PLAYER_OSCAR("JUCĂTOR + Oscar's Grind", "P-OSC", false),
    PLAYER_FLAT("JUCĂTOR + Sabit Bahis", "P-SBT", false)
}

data class BaccaratStats(
    val handNo: Int? = null,
    val playerCount: Int? = null,
    val bankerCount: Int? = null,
    val tieCount: Int? = null
)

// =============================================================================
// v6.0 STRATEJİ & KURAL TANIMLARI (Her biri tek başına veya karışık seçilebilir)
// =============================================================================
enum class PlayTheory(
    val title: String,
    val shortTag: String,
    val desc: String,
    val isTwoDozen: Boolean = false,
    val isSingleTarget: Boolean = false,
    val canBeInMixed: Boolean = true
) {
    DOZEN_9_3X(
        title = "9-Tur Düzine + 3x Katlama",
        shortTag = "DÜZ-3x",
        desc = "1→3→9→27x (orijinal sistem, her kazançta +taban net)",
        isTwoDozen = true
    ),
    DOZEN_9_BREAKEVEN(
        title = "9-Tur Düzine + Başabaş Kurtarma",
        shortTag = "DÜZ-BŞB",
        desc = "1→2→6→18x (kayıp sonrası başabaş 0,00 çıkar; 4. adım riski 27 lei)",
        isTwoDozen = true
    ),
    DOZEN_9_CAP3(
        title = "9-Tur Düzine + 3 Adım Kesmeli",
        shortTag = "DÜZ-K3",
        desc = "1→3→9x, 3. kayıptan sonra 1x'e sıfırlar (maks seri riski 13 lei)",
        isTwoDozen = true
    ),
    DOZEN_9_DALEMBERT(
        title = "9-Tur Düzine + Yumuşak (D'Alembert)",
        shortTag = "DÜZ-DLM",
        desc = "Kayıpta +1, kazançta -1 (1..5x arası yumuşak geçiş)",
        isTwoDozen = true
    ),
    DOZEN_9_FLAT(
        title = "9-Tur Düzine + Sabit (Katlama Yok)",
        shortTag = "DÜZ-SBT",
        desc = "Hep 1x (en düşük çevrim kaybı ve büyük düşüş koruması)",
        isTwoDozen = true
    ),
    RB_MARTINGALE_2X(
        title = "Kırmızı/Siyah + 2x Martingale",
        shortTag = "KS-2x",
        desc = "1→2→4→8→16→32→64x (76 lei kasaya 7 adım sığar)",
        isSingleTarget = true
    ),
    PAROLI_1D_2STEP(
        title = "Paroli (Ters) — 1 Düzine 2'li",
        shortTag = "PRL-1D",
        desc = "1x→3x (kayıp hep -1 taban; 2 ardışık kazançta +8 taban)",
        isSingleTarget = true
    ),
    PAROLI_RB_3STEP(
        title = "Paroli (Ters) — K/S 3'lü",
        shortTag = "PRL-KS",
        desc = "1x→2x→4x (kayıp hep -1 taban; 3 ardışık kazançta +7 taban)",
        isSingleTarget = true
    ),
    BOLD_PLAY_RB(
        title = "Bold Play (Cesur Oyun — K/S)",
        shortTag = "BOLD",
        desc = "Dubins–Savage: Kâr Al hedefine en az çevrimle tek/iki hamlede gider",
        isSingleTarget = true,
        canBeInMixed = false
    ),
    MIXED_SMART(
        title = "Karışık Akıllı Sistem",
        shortTag = "KARIŞIK",
        desc = "Seçili havuzdaki stratejileri döndürür + risk artınca güvenli moda iner",
        canBeInMixed = false
    ),
    OBSERVER_LAB(
        title = "Saf Gözlem & Sapma Ölçer (Bahis Yok)",
        shortTag = "GÖZLEM",
        desc = "Para basmadan geçmiş sayıları kaydeder; χ² ve Rayleigh R/p ölçer",
        canBeInMixed = false
    ),
    SMART_HUNTER(
        title = "Akıllı Avcı (Lobi Tarama + 9 Seri)",
        shortTag = "AVCI",
        desc = "Lobiyi aşağı-yukarı tarar, 36 sayı hariç dış bahislerde seri yakalayıp odaya girer",
        canBeInMixed = false
    ),
    OSCARS_GRIND_RB(
        title = "Oscar's Grind (K/S — 1:1)",
        shortTag = "OSC-KS",
        desc = "Kayıpta sabit kal, kazançta +1 (döngü +1 olunca 1x sıfırla; kısa oturumda güçlü)",
        isSingleTarget = true
    ),
    SEQ_1324_RB(
        title = "1-3-2-4 Güvenli Seri (K/S)",
        shortTag = "1324-KS",
        desc = "Kayıpta başa dön, kazançta 1→3→2→4x ilerle (kasayı en iyi koruyan)",
        isSingleTarget = true
    ),
    BACCARAT_BANKER(
        title = "Baccarat (BANCĂ Vur-Kaç + Tie)",
        shortTag = "BAC-B",
        desc = "Speed/32Rosu Baccarat • %1,06 avantaj + +15/-40 Vur-Kaç + Tie iade koruması",
        canBeInMixed = false
    ),
    NORMAL_V5(
        title = "Normal v5 (Orijinal Fizik + Beyin)",
        shortTag = "v5-OTO",
        desc = "Özel kurallar kapalı; eski StrategyEngine + PhysicsHub akışı",
        canBeInMixed = false
    )
}

enum class DozenPattern(val label: String) {
    CYCLE_9("9-Tur Döngü"),
    FIXED_12("Sabit 1+2"),
    FIXED_13("Sabit 1+3"),
    FIXED_23("Sabit 2+3")
}

enum class RbColorMode(val label: String) {
    RED("Kırmızı"),
    BLACK("Siyah"),
    ALTERNATING("Değişken")
}

enum class ParoliDozenTarget(val label: String) {
    D1("1. Düz"),
    D2("2. Düz"),
    D3("3. Düz"),
    LAST_HIT("Son Gelen")
}

data class StrategyConfig(
    val activeTheory: PlayTheory = PlayTheory.DOZEN_9_3X,
    val mixedPool: Set<PlayTheory> = setOf(
        PlayTheory.DOZEN_9_BREAKEVEN,
        PlayTheory.DOZEN_9_CAP3,
        PlayTheory.DOZEN_9_DALEMBERT,
        PlayTheory.RB_MARTINGALE_2X,
        PlayTheory.PAROLI_1D_2STEP
    ),
    val stopWinLei: Double = 0.0,       // 0 = kapalı
    val stopLossLei: Double = 0.0,      // 0 = kapalı
    val maxStepCap: Int = 0,            // 0 = kasaya göre otomatik
    val dozenPattern: DozenPattern = DozenPattern.CYCLE_9,
    val rbColorMode: RbColorMode = RbColorMode.RED,
    val paroliDozenTarget: ParoliDozenTarget = ParoliDozenTarget.D1,
    val unitChipOverride: Double = 0.0, // 0 = BotPrefs baseChipValue
    val tapChipInCustomMode: Boolean = false,
    val useMultiChip: Boolean = false,
    val smartGuardEnabled: Boolean = true,
    val confirmHeaderStop: Boolean = true,
    val hunterRoomThreshold: Int = 9,
    val hunterLobbyThreshold: Int = 6,
    val hunterMultiplier: Int = 2,
    val hunterMaxSteps: Int = 5,
    val hunterLowLimitOnly: Boolean = true,
    val hunterAmbushMode: Boolean = true,
    val hunterGhostMode: Boolean = true,
    // v9_Final_9 Güvenlik, İzleyen Kâr Kilidi & Avcı Kara Liste
    val trailingActivateLei: Double = 10.0,
    val trailingLockLei: Double = 5.0,
    val overbetBrakeEnabled: Boolean = true,
    val maxBetBrakeLei: Double = 0.0,
    val hunterBlacklistSec: Int = 300,
    val hunterForcedScrollAfterExit: Boolean = true,
    // v9_Final_9 Baccarat Ayarları (Varsayılan: BANCĂ + Oscar's Grind + Vur-Kaç +15/-40)
    val baccaratStrategy: BaccaratStrategy = BaccaratStrategy.BANKER_OSCAR,
    val baccaratStopWinLei: Double = 15.0,
    val baccaratStopLossLei: Double = 40.0,
    val baccaratUnitLei: Double = 1.0,
    val baccaratMaxUnitCap: Int = 6,
    val baccaratAutoContinueAfterTarget: Boolean = false
) {
    fun effectiveUnit(settings: BotSettings): Double =
        if (unitChipOverride > 0.01) unitChipOverride else settings.baseChipValue.coerceAtLeast(0.10)
}

object StrategyPrefs {
    private const val PREF = "v6_strategy_prefs"

    fun load(context: Context): StrategyConfig {
        val sp = context.getSharedPreferences(PREF, Context.MODE_PRIVATE)
        val activeName = sp.getString("active_theory", null)
        val legacyDozen = context.getSharedPreferences("dozen_cycle_prefs", Context.MODE_PRIVATE)
        val active = runCatching { activeName?.let { PlayTheory.valueOf(it) } }.getOrNull()
            ?: if (legacyDozen.getBoolean("enabled", false)) PlayTheory.DOZEN_9_3X else PlayTheory.DOZEN_9_3X

        val rawPool = sp.getString("mixed_pool", null)
        val pool = if (rawPool.isNullOrBlank()) {
            setOf(
                PlayTheory.DOZEN_9_BREAKEVEN,
                PlayTheory.DOZEN_9_CAP3,
                PlayTheory.DOZEN_9_DALEMBERT,
                PlayTheory.RB_MARTINGALE_2X,
                PlayTheory.PAROLI_1D_2STEP
            )
        } else {
            rawPool.split(',').mapNotNull { name ->
                runCatching { PlayTheory.valueOf(name) }.getOrNull()
            }.filter { it.canBeInMixed }.toSet().ifEmpty {
                setOf(PlayTheory.DOZEN_9_BREAKEVEN, PlayTheory.DOZEN_9_FLAT)
            }
        }

        val tapChipDefault = legacyDozen.getBoolean("tap_chip", false)
        return StrategyConfig(
            activeTheory = active,
            mixedPool = pool,
            stopWinLei = sp.getFloat("stop_win", 0f).toDouble(),
            stopLossLei = sp.getFloat("stop_loss", 0f).toDouble(),
            maxStepCap = sp.getInt("max_step_cap", 0),
            dozenPattern = runCatching {
                DozenPattern.valueOf(sp.getString("dozen_pattern", DozenPattern.CYCLE_9.name) ?: DozenPattern.CYCLE_9.name)
            }.getOrDefault(DozenPattern.CYCLE_9),
            rbColorMode = runCatching {
                RbColorMode.valueOf(sp.getString("rb_color", RbColorMode.RED.name) ?: RbColorMode.RED.name)
            }.getOrDefault(RbColorMode.RED),
            paroliDozenTarget = runCatching {
                ParoliDozenTarget.valueOf(sp.getString("paroli_doz", ParoliDozenTarget.D1.name) ?: ParoliDozenTarget.D1.name)
            }.getOrDefault(ParoliDozenTarget.D1),
            unitChipOverride = sp.getFloat("unit_override", 0f).toDouble(),
            tapChipInCustomMode = sp.getBoolean("tap_chip", tapChipDefault),
            useMultiChip = sp.getBoolean("use_multi_chip", false),
            smartGuardEnabled = sp.getBoolean("smart_guard", true),
            confirmHeaderStop = sp.getBoolean("confirm_hdr_stop", true),
            hunterRoomThreshold = sp.getInt("hunter_room_th", 9).coerceIn(3, 25),
            hunterLobbyThreshold = sp.getInt("hunter_lobby_th", 6).coerceIn(3, 6),
            hunterMultiplier = sp.getInt("hunter_mult", 2).coerceIn(2, 4),
            hunterMaxSteps = sp.getInt("hunter_max_steps", 5).coerceIn(1, 10),
            hunterLowLimitOnly = sp.getBoolean("hunter_low_limit", true),
            hunterAmbushMode = sp.getBoolean("hunter_ambush", true),
            hunterGhostMode = sp.getBoolean("hunter_ghost", true),
            trailingActivateLei = sp.getFloat("trailing_act", 10f).toDouble(),
            trailingLockLei = sp.getFloat("trailing_lock", 5f).toDouble(),
            overbetBrakeEnabled = sp.getBoolean("overbet_brake", true),
            maxBetBrakeLei = sp.getFloat("max_bet_brake", 0f).toDouble(),
            hunterBlacklistSec = sp.getInt("hunter_blacklist_sec", 300).coerceIn(60, 1800),
            hunterForcedScrollAfterExit = sp.getBoolean("hunter_forced_scroll", true),
            baccaratStrategy = runCatching {
                BaccaratStrategy.valueOf(sp.getString("bac_strategy", BaccaratStrategy.BANKER_OSCAR.name) ?: BaccaratStrategy.BANKER_OSCAR.name)
            }.getOrDefault(BaccaratStrategy.BANKER_OSCAR),
            baccaratStopWinLei = sp.getFloat("bac_stop_win", 15f).toDouble().coerceAtLeast(0.0),
            baccaratStopLossLei = sp.getFloat("bac_stop_loss", 40f).toDouble().coerceAtLeast(0.0),
            baccaratUnitLei = sp.getFloat("bac_unit", 1.0f).toDouble().coerceAtLeast(0.5),
            baccaratMaxUnitCap = sp.getInt("bac_max_cap", 6).coerceIn(2, 12),
            baccaratAutoContinueAfterTarget = sp.getBoolean("bac_auto_continue", false)
        )
    }

    fun save(context: Context, cfg: StrategyConfig) {
        context.getSharedPreferences(PREF, Context.MODE_PRIVATE).edit()
            .putString("active_theory", cfg.activeTheory.name)
            .putString("mixed_pool", cfg.mixedPool.joinToString(",") { it.name })
            .putFloat("stop_win", cfg.stopWinLei.toFloat())
            .putFloat("stop_loss", cfg.stopLossLei.toFloat())
            .putInt("max_step_cap", cfg.maxStepCap)
            .putString("dozen_pattern", cfg.dozenPattern.name)
            .putString("rb_color", cfg.rbColorMode.name)
            .putString("paroli_doz", cfg.paroliDozenTarget.name)
            .putFloat("unit_override", cfg.unitChipOverride.toFloat())
            .putBoolean("tap_chip", cfg.tapChipInCustomMode)
            .putBoolean("use_multi_chip", cfg.useMultiChip)
            .putBoolean("smart_guard", cfg.smartGuardEnabled)
            .putBoolean("confirm_hdr_stop", cfg.confirmHeaderStop)
            .putInt("hunter_room_th", cfg.hunterRoomThreshold)
            .putInt("hunter_lobby_th", cfg.hunterLobbyThreshold)
            .putInt("hunter_mult", cfg.hunterMultiplier)
            .putInt("hunter_max_steps", cfg.hunterMaxSteps)
            .putBoolean("hunter_low_limit", cfg.hunterLowLimitOnly)
            .putBoolean("hunter_ambush", cfg.hunterAmbushMode)
            .putBoolean("hunter_ghost", cfg.hunterGhostMode)
            .putFloat("trailing_act", cfg.trailingActivateLei.toFloat())
            .putFloat("trailing_lock", cfg.trailingLockLei.toFloat())
            .putBoolean("overbet_brake", cfg.overbetBrakeEnabled)
            .putFloat("max_bet_brake", cfg.maxBetBrakeLei.toFloat())
            .putInt("hunter_blacklist_sec", cfg.hunterBlacklistSec)
            .putBoolean("hunter_forced_scroll", cfg.hunterForcedScrollAfterExit)
            .putString("bac_strategy", cfg.baccaratStrategy.name)
            .putFloat("bac_stop_win", cfg.baccaratStopWinLei.toFloat())
            .putFloat("bac_stop_loss", cfg.baccaratStopLossLei.toFloat())
            .putFloat("bac_unit", cfg.baccaratUnitLei.toFloat())
            .putInt("bac_max_cap", cfg.baccaratMaxUnitCap)
            .putBoolean("bac_auto_continue", cfg.baccaratAutoContinueAfterTarget)
            .apply()
    }
}

// =============================================================================
// AKILLI HESAP MOTORU (Kesin Olasılık, Seri Riski, EV ve Çip Dağıtımı)
// =============================================================================
object SmartMath {

    data class RiskSnapshot(
        val stepsFit: Int,
        val fullCycleRiskLei: Double,
        val singleBustPct: Double,
        val fiftySeriesBustPct: Double,
        val expectedCycleWagerLei: Double,
        val expectedCycleEvLei: Double,
        val summaryLine: String
    )

    // Tek seferlik 2-Düzine başabaş çarpan dizisi (1 -> 2 -> 6 -> 18 -> 54 -> 162)
    val BREAKEVEN_2D_MULTS = listOf(1, 2, 6, 18, 54, 162)
    val THREE_X_MULTS = listOf(1, 3, 9, 27, 81, 243)
    val TWO_X_MULTS = listOf(1, 2, 4, 8, 16, 32, 64, 128, 256)
    val SEQ_1324_MULTS = listOf(1, 3, 2, 4)
    fun calcBaccaratEv(wagered: Double, isBanker: Boolean): Double = -wagered * (if (isBanker) 0.0106 else 0.0124)

    fun dozenUnitsPerSide(theory: PlayTheory, stepIdx: Int, cumLossUnits: Int): Int {
        return when (theory) {
            PlayTheory.DOZEN_9_3X -> THREE_X_MULTS.getOrElse(stepIdx) { 243 }
            PlayTheory.DOZEN_9_BREAKEVEN -> if (stepIdx == 0 || cumLossUnits <= 0) 1 else cumLossUnits.coerceAtMost(243)
            PlayTheory.DOZEN_9_CAP3 -> THREE_X_MULTS[stepIdx % 3]
            PlayTheory.DOZEN_9_DALEMBERT -> (stepIdx + 1).coerceIn(1, 5)
            PlayTheory.DOZEN_9_FLAT -> 1
            else -> 1
        }
    }

    fun singleTargetUnits(theory: PlayTheory, stepIdx: Int, paroliStreak: Int, bal: Double, unit: Double, targetLei: Double, oscarUnits: Int = 1): Int {
        return when (theory) {
            PlayTheory.RB_MARTINGALE_2X -> TWO_X_MULTS.getOrElse(stepIdx) { 256 }
            PlayTheory.PAROLI_1D_2STEP -> if (paroliStreak == 0) 1 else 3
            PlayTheory.PAROLI_RB_3STEP -> when (paroliStreak) {
                0 -> 1
                1 -> 2
                else -> 4
            }
            PlayTheory.SEQ_1324_RB -> SEQ_1324_MULTS[paroliStreak.coerceIn(0, SEQ_1324_MULTS.lastIndex)]
            PlayTheory.OSCARS_GRIND_RB -> oscarUnits.coerceIn(1, 10)
            PlayTheory.BOLD_PLAY_RB -> {
                val safeUnit = unit.coerceAtLeast(0.10)
                val maxAffordable = floor(bal / safeUnit + 1e-9).toInt().coerceAtLeast(0)
                val need = (targetLei - bal).coerceAtLeast(safeUnit)
                val exactNeedUnits = ceil(need / safeUnit - 1e-9).toInt().coerceAtLeast(1)
                min(maxAffordable, exactNeedUnits)
            }
            else -> 1
        }
    }

    fun calcRiskSnapshot(
        theory: PlayTheory,
        balance: Double,
        unit: Double,
        maxStepCap: Int,
        stopWinLei: Double
    ): RiskSnapshot {
        val safeBal = balance.coerceAtLeast(0.0)
        val safeUnit = unit.coerceAtLeast(0.10)
        val pLoss2D = 13.0 / 37.0
        val pLossRB = 19.0 / 37.0

        return when (theory) {
            PlayTheory.DOZEN_9_3X, PlayTheory.DOZEN_9_CAP3 -> {
                val cap = if (theory == PlayTheory.DOZEN_9_CAP3) 3
                else if (maxStepCap > 0) min(maxStepCap, THREE_X_MULTS.size) else THREE_X_MULTS.size
                var cum = 0.0
                var fit = 0
                var ew = 0.0
                for (i in 0 until cap) {
                    val tot = 2.0 * safeUnit * THREE_X_MULTS[i]
                    if (cum + tot <= safeBal + 1e-6 || fit == 0) {
                        if (cum + tot <= safeBal + 1e-6) {
                            ew += pLoss2D.pow(i) * tot
                            cum += tot
                            fit++
                        } else break
                    }
                }
                val pBust = if (fit > 0) pLoss2D.pow(fit) else 1.0
                val p50 = 1.0 - (1.0 - pBust).pow(50.0)
                val ev = -ew / 37.0
                RiskSnapshot(
                    fit, cum, pBust * 100.0, p50 * 100.0, ew, ev,
                    "Adım:%d | Risk:%.2f | Seri Bust:%%%.2f | 50 Seri:%%%.1f | EV/seri:%.2f".format(
                        fit, cum, pBust * 100.0, p50 * 100.0, ev
                    )
                )
            }
            PlayTheory.DOZEN_9_BREAKEVEN -> {
                val cap = if (maxStepCap > 0) min(maxStepCap, BREAKEVEN_2D_MULTS.size) else BREAKEVEN_2D_MULTS.size
                var cum = 0.0
                var fit = 0
                var ew = 0.0
                for (i in 0 until cap) {
                    val tot = 2.0 * safeUnit * BREAKEVEN_2D_MULTS[i]
                    if (cum + tot <= safeBal + 1e-6) {
                        ew += pLoss2D.pow(i) * tot
                        cum += tot
                        fit++
                    } else break
                }
                val pBust = if (fit > 0) pLoss2D.pow(fit) else 1.0
                val p50 = 1.0 - (1.0 - pBust).pow(50.0)
                val ev = -ew / 37.0
                RiskSnapshot(
                    fit, cum, pBust * 100.0, p50 * 100.0, ew, ev,
                    "Adım:%d | Risk:%.2f (3x'ten az) | Bust:%%%.2f | EV/seri:%.2f".format(
                        fit, cum, pBust * 100.0, ev
                    )
                )
            }
            PlayTheory.DOZEN_9_DALEMBERT -> {
                val ew = 2.0 * safeUnit * 2.2
                RiskSnapshot(
                    5, 2.0 * safeUnit * 15.0, 0.0, 0.0, ew, -ew / 37.0,
                    "Yumuşak 1..5x | Maks el:%.2f | 100 el EV:~%.2f".format(
                        2.0 * safeUnit * 5.0, -100.0 * (2.0 * safeUnit * 2.2) / 37.0
                    )
                )
            }
            PlayTheory.DOZEN_9_FLAT -> {
                val bet = 2.0 * safeUnit
                RiskSnapshot(
                    1, bet, 0.0, 0.0, bet, -bet / 37.0,
                    "Sabit %.2f/el | Katlama yok | 100 el EV:%.2f".format(bet, -100.0 * bet / 37.0)
                )
            }
            PlayTheory.RB_MARTINGALE_2X -> {
                val cap = if (maxStepCap > 0) min(maxStepCap, TWO_X_MULTS.size) else TWO_X_MULTS.size
                var cum = 0.0
                var fit = 0
                var ew = 0.0
                for (i in 0 until cap) {
                    val tot = safeUnit * TWO_X_MULTS[i]
                    if (cum + tot <= safeBal + 1e-6) {
                        ew += pLossRB.pow(i) * tot
                        cum += tot
                        fit++
                    } else break
                }
                val pBust = if (fit > 0) pLossRB.pow(fit) else 1.0
                val p50 = 1.0 - (1.0 - pBust).pow(50.0)
                val ev = -ew / 37.0
                RiskSnapshot(
                    fit, cum, pBust * 100.0, p50 * 100.0, ew, ev,
                    "Adım:%d | Risk:%.2f | Seri Bust:%%%.2f | 50 Seri:%%%.1f | EV/seri:%.2f".format(
                        fit, cum, pBust * 100.0, p50 * 100.0, ev
                    )
                )
            }
            PlayTheory.PAROLI_1D_2STEP -> {
                val p2 = (12.0 / 37.0).pow(2) * 100.0
                val ew = safeUnit + (12.0 / 37.0) * (3.0 * safeUnit)
                RiskSnapshot(
                    2, safeUnit, 0.0, 0.0, ew, -ew / 37.0,
                    "Sabit Risk:%.2f | 2'li isabet:%%%.1f (+%.2f) | EV/seri:%.3f".format(
                        safeUnit, p2, 8.0 * safeUnit, -ew / 37.0
                    )
                )
            }
            PlayTheory.PAROLI_RB_3STEP -> {
                val p3 = (18.0 / 37.0).pow(3) * 100.0
                val p1 = 18.0 / 37.0
                val ew = safeUnit + p1 * (2.0 * safeUnit) + p1 * p1 * (4.0 * safeUnit)
                RiskSnapshot(
                    3, safeUnit, 0.0, 0.0, ew, -ew / 37.0,
                    "Sabit Risk:%.2f | 3'lü isabet:%%%.1f (+%.2f) | EV/seri:%.3f".format(
                        safeUnit, p3, 7.0 * safeUnit, -ew / 37.0
                    )
                )
            }
            PlayTheory.BOLD_PLAY_RB -> {
                val gain = if (stopWinLei > 0.0) stopWinLei else 25.0
                val target = safeBal + gain
                val pExact = boldPlaySuccessProb(safeBal, target, safeUnit)
                val ev = pExact * target - safeBal
                RiskSnapshot(
                    2, safeBal, (1.0 - pExact) * 100.0, 0.0, gain, ev,
                    "Hedef:+%.0f -> Ulaşma:%%%.1f | Beklenen EV:%.2f (en az çevrim)".format(
                        gain, pExact * 100.0, ev
                    )
                )
            }
            PlayTheory.MIXED_SMART -> RiskSnapshot(
                0, safeBal * 0.35, 0.0, 0.0, 0.0, 0.0,
                "Karışık mod: havuzdaki taktikler sırayla döner + koruma aktif"
            )
            PlayTheory.OBSERVER_LAB -> RiskSnapshot(
                0, 0.0, 0.0, 0.0, 0.0, 0.0,
                "Bahis yok (0 risk): yalnızca χ² & Rayleigh sapma verisi toplanır"
            )
            PlayTheory.OSCARS_GRIND_RB -> RiskSnapshot(
                8, safeUnit * 10.0, 0.0, 0.0, safeUnit * 1.8, -safeUnit * 1.8 / 37.0,
                "Oscar's Grind (K/S): Kısa oturumda ~%67 kârda bitirme • İzleyen Kâr Kilidi önerilir"
            )
            PlayTheory.SEQ_1324_RB -> RiskSnapshot(
                4, safeUnit, 0.0, 0.0, safeUnit * 2.1, -safeUnit * 2.1 / 37.0,
                "1-3-2-4 (K/S): Sabit risk:%.2f • 4'lü tam seri:+%.2f • 1000 elde %%0 iflas".format(safeUnit, safeUnit * 10.0)
            )
            PlayTheory.BACCARAT_BANKER -> RiskSnapshot(
                6, 40.0, 0.0, 0.0, 1.0, -0.0106,
                "Baccarat BANCĂ: %1,06 avantaj (Ruletin ~%60 altı!) • Vur-Kaç +15/-40 & Tie iade koruması"
            )
            PlayTheory.SMART_HUNTER -> RiskSnapshot(
                5, safeUnit * 31.0, 0.0, 0.0, 0.0, 0.0,
                "Akıllı Avcı: 5 adım (0,50 lei önerilir) + 5 dk kara liste + zorunlu çıkış kaydırma"
            )
            PlayTheory.NORMAL_V5 -> RiskSnapshot(
                0, 0.0, 0.0, 0.0, 0.0, 0.0,
                "Eski v5.0 StrategyEngine + PhysicsHub devrede"
            )
        }
    }

    // Dubins-Savage Bold Play yaklaşık/kesin olasılık hesabı (0,50/unit adımlı DP)
    fun boldPlaySuccessProb(startLei: Double, targetLei: Double, unit: Double): Double {
        if (targetLei <= startLei) return 1.0
        if (startLei <= 0.0) return 0.0
        val u = unit.coerceAtLeast(0.50)
        val t = (targetLei / u).roundToInt().coerceIn(2, 400)
        val s = (startLei / u).roundToInt().coerceIn(1, t - 1)
        val p = 18.0 / 37.0
        val q = 1.0 - p
        val v = DoubleArray(t + 1) { it.toDouble() / t.toDouble() }
        repeat(220) {
            var maxDiff = 0.0
            for (i in 1 until t) {
                val b = min(i, t - i)
                val nv = p * v[i + b] + q * v[i - b]
                val d = abs(nv - v[i])
                if (d > maxDiff) maxDiff = d
                v[i] = nv
            }
            if (maxDiff < 1e-8) return v[s]
        }
        return v[s]
    }

    // Normal CDF (Abramowitz-Stegun) -> Chi-square p-value (Wilson-Hilferty)
    private fun erfApprox(x: Double): Double {
        val sign = if (x < 0.0) -1.0 else 1.0
        val ax = abs(x)
        val t = 1.0 / (1.0 + 0.3275911 * ax)
        val y = 1.0 - (((((1.061405429 * t - 1.453152027) * t) + 1.421413741) * t - 0.284496736) * t + 0.254829592) * t * exp(-ax * ax)
        return sign * y
    }

    fun chi2PValue(chi2: Double, df: Int): Double {
        if (chi2 <= 0.0 || df <= 0) return 1.0
        if (df == 2) return exp(-chi2 / 2.0)
        val k = df.toDouble()
        val z = ((chi2 / k).pow(1.0 / 3.0) - (1.0 - 2.0 / (9.0 * k))) / sqrt(2.0 / (9.0 * k))
        val cdf = 0.5 * (1.0 + erfApprox(z / sqrt(2.0)))
        return (1.0 - cdf).coerceIn(0.0, 1.0)
    }

    // Alt geçmiş şeridi sola yeni sayı ekler (Pragmatic Play): [yeni, eski1, eski2, ...]
    fun detectNewHistoryNumbers(prev: List<Int>, cur: List<Int>): List<Int> {
        if (cur.isEmpty()) return emptyList()
        if (prev.isEmpty()) return emptyList()
        if (cur == prev) return emptyList()
        val maxShift = min(4, cur.size)
        for (shift in 1..maxShift) {
            val checkLen = min(prev.size, min(3, cur.size - shift))
            if (checkLen >= 2 && cur.subList(shift, shift + checkLen) == prev.take(checkLen)) {
                return cur.take(shift)
            }
        }
        return if (cur.size >= 4 && prev.size >= 4 && cur[0] != prev[0] && cur[1] == prev[0]) {
            listOf(cur[0])
        } else emptyList()
    }
}

// =============================================================================
// KALICI SAPMA & İNSAN/FİZİK HATASI LABI (χ² + Rayleigh R/p)
// =============================================================================
object BiasLabStats {
    private const val PREF = "bias_lab_prefs"
    private const val MAX_STORED = 1000
    private val history = ArrayDeque<Int>()
    private var loaded = false

    data class Report(
        val n: Int,
        val zeroCount: Int,
        val d1Count: Int,
        val d2Count: Int,
        val d3Count: Int,
        val redCount: Int,
        val blackCount: Int,
        val chi2Dozen: Double,
        val pDozen: Double,
        val chi2Color: Double,
        val pColor: Double,
        val chi2Pocket: Double,
        val pPocket: Double,
        val rayleighAllR: Double,
        val rayleighAllP: Double,
        val rayleighAltAR: Double,
        val rayleighAltAP: Double,
        val rayleighAltBR: Double,
        val rayleighAltBP: Double,
        val hotPocketText: String,
        val last20Text: String,
        val verdict: String
    )

    private fun ensureLoaded(context: Context) {
        if (loaded) return
        loaded = true
        val raw = context.getSharedPreferences(PREF, Context.MODE_PRIVATE).getString("spins_csv", "") ?: ""
        if (raw.isNotBlank()) {
            history.clear()
            raw.split(',').mapNotNull { it.toIntOrNull() }.filter { it in 0..36 }.takeLast(MAX_STORED).forEach {
                history.addLast(it)
            }
        }
    }

    private fun persist(context: Context) {
        val csv = history.joinToString(",")
        context.getSharedPreferences(PREF, Context.MODE_PRIVATE).edit().putString("spins_csv", csv).apply()
    }

    fun recordSpin(context: Context, num: Int) {
        if (num !in 0..36) return
        ensureLoaded(context)
        history.addLast(num)
        while (history.size > MAX_STORED) history.removeFirst()
        persist(context)
    }

    fun seedIfEmpty(context: Context, stripNewestFirst: List<Int>) {
        ensureLoaded(context)
        if (history.isNotEmpty() || stripNewestFirst.isEmpty()) return
        stripNewestFirst.asReversed().filter { it in 0..36 }.forEach { history.addLast(it) }
        persist(context)
    }

    fun count(context: Context): Int {
        ensureLoaded(context)
        return history.size
    }

    fun lastDozenHit(context: Context): String? {
        ensureLoaded(context)
        val lastNonZero = history.lastOrNull { it in 1..36 } ?: return null
        return when (lastNonZero) {
            in 1..12 -> "DOZEN"
            in 13..24 -> "DOZEN_2"
            else -> "DOZEN_3"
        }
    }

    fun reset(context: Context) {
        loaded = true
        history.clear()
        context.getSharedPreferences(PREF, Context.MODE_PRIVATE).edit().remove("spins_csv").apply()
    }

    private fun wheelIndex(num: Int): Int {
        val idx = EuroWheelMap.ORDER.indexOf(num)
        return if (idx >= 0) idx else 0
    }

    private fun computeRayleigh(angles: List<Double>): Pair<Double, Double> {
        if (angles.size < 3) return Pair(0.0, 1.0)
        var cx = 0.0
        var cy = 0.0
        for (a in angles) {
            cx += cos(a)
            cy += sin(a)
        }
        val n = angles.size.toDouble()
        val r = hypot(cx, cy) / n
        val p = exp(-n * r * r).coerceIn(0.0, 1.0)
        return Pair(r, p)
    }

    fun buildReport(context: Context): Report {
        ensureLoaded(context)
        val list = history.toList()
        val n = list.size
        val pocketCounts = IntArray(37)
        var z = 0; var d1 = 0; var d2 = 0; var d3 = 0; var red = 0; var blk = 0
        for (num in list) {
            pocketCounts[num]++
            when {
                num == 0 -> z++
                num in 1..12 -> d1++
                num in 13..24 -> d2++
                else -> d3++
            }
            if (num != 0) {
                if (RouletteMath.isRed(num)) red++ else blk++
            }
        }

        val nd = n.toDouble().coerceAtLeast(1.0)
        val chi2Doz = if (n > 0) {
            val eDoz = nd * (12.0 / 37.0)
            val eZ = nd * (1.0 / 37.0)
            (d1 - eDoz).pow(2) / eDoz + (d2 - eDoz).pow(2) / eDoz + (d3 - eDoz).pow(2) / eDoz + (z - eZ).pow(2) / eZ
        } else 0.0
        val pDoz = SmartMath.chi2PValue(chi2Doz, 3)

        val chi2Col = if (n > 0) {
            val eCol = nd * (18.0 / 37.0)
            val eZ = nd * (1.0 / 37.0)
            (red - eCol).pow(2) / eCol + (blk - eCol).pow(2) / eCol + (z - eZ).pow(2) / eZ
        } else 0.0
        val pCol = SmartMath.chi2PValue(chi2Col, 2)

        val chi2Pock = if (n > 0) {
            val eP = nd / 37.0
            pocketCounts.sumOf { (it - eP).pow(2) / eP }
        } else 0.0
        val pPock = SmartMath.chi2PValue(chi2Pock, 36)

        val allAngles = mutableListOf<Double>()
        val altAAngles = mutableListOf<Double>()
        val altBAngles = mutableListOf<Double>()
        for (i in 1 until list.size) {
            val step = (wheelIndex(list[i]) - wheelIndex(list[i - 1]) + 37) % 37
            val ang = step * (2.0 * PI / 37.0)
            allAngles.add(ang)
            if (i % 2 == 0) altAAngles.add(ang) else altBAngles.add(ang)
        }
        val (rAll, pAll) = computeRayleigh(allAngles)
        val (rA, pA) = computeRayleigh(altAAngles)
        val (rB, pB) = computeRayleigh(altBAngles)

        val top3 = pocketCounts.withIndex()
            .sortedByDescending { it.value }
            .take(3)
            .filter { it.value > 0 }
            .joinToString(", ") { "#${it.index}(${it.value})" }
            .ifEmpty { "-" }

        val last20 = list.takeLast(20).asReversed().joinToString(" ").ifEmpty { "-" }

        val verdict = when {
            n < 50 -> "Gürültü bölgesi (${n}/50 spin) — karar için en az 50-100 spin topla"
            (pDoz < 0.01 || pCol < 0.01 || (n >= 185 && pPock < 0.01) || pAll < 0.01 || pA < 0.01 || pB < 0.01) ->
                "DİKKAT: Anlamlı sapma sinyali (p<0.01) — yeni bir seansla doğrula!"
            (pDoz < 0.05 || pCol < 0.05 || pAll < 0.05 || pA < 0.05 || pB < 0.05) ->
                "Hafif dalgalanma (p<0.05) — genelde rastgele olabilir, izlemeye devam"
            else -> "Anlamlı sapma yok (dağılım adil görünüyor)"
        }

        return Report(
            n, z, d1, d2, d3, red, blk,
            chi2Doz, pDoz, chi2Col, pCol, chi2Pock, pPock,
            rAll, pAll, rA, pA, rB, pB, top3, last20, verdict
        )
    }

    fun formatReportText(context: Context): String {
        val r = buildReport(context)
        val nd = r.n.toDouble().coerceAtLeast(1.0)
        val pt = PhysicsHub.telemetry
        return buildString {
            append("Toplam Spin (N): ${r.n}\n")
            append("Sonuç: ${r.verdict}\n\n")
            append("Düzineler (Adil: %32,4 | 0: %2,7)\n")
            append("• 1.Düz: ${r.d1Count} (%%%.1f) | 2.Düz: ${r.d2Count} (%%%.1f)\n".format(r.d1Count * 100 / nd, r.d2Count * 100 / nd))
            append("• 3.Düz: ${r.d3Count} (%%%.1f) | 0: ${r.zeroCount} (%%%.1f)\n".format(r.d3Count * 100 / nd, r.zeroCount * 100 / nd))
            append("• Düzine χ²=%.2f (p=%.3f)\n\n".format(r.chi2Dozen, r.pDozen))
            append("Renkler (Adil: %48,6)\n")
            append("• Kırmızı: ${r.redCount} (%%%.1f) | Siyah: ${r.blackCount} (%%%.1f)\n".format(r.redCount * 100 / nd, r.blackCount * 100 / nd))
            append("• Renk χ²=%.2f (p=%.3f)\n\n".format(r.chi2Color, r.pColor))
            append("37 Cep Dağılımı\n")
            append("• Cep χ²=%.2f (p=%.3f) | Sık: ${r.hotPocketText}\n\n".format(r.chi2Pocket, r.pPocket))
            append("Dairesel Cep Mesafesi (Rayleigh)\n")
            append("• Genel R=%.3f (p=%.3f)\n".format(r.rayleighAllR, r.rayleighAllP))
            append("• Alt-A R=%.3f (p=%.3f) | Alt-B R=%.3f (p=%.3f)\n".format(r.rayleighAltAR, r.rayleighAltAP, r.rayleighAltBR, r.rayleighAltBP))
            append("• PhysicsHub(${pt.signature.activeDirection}): R=%.2f (p=%.2f) | İkiz:${pt.twin.verdict}\n\n".format(pt.signature.rayleighR, pt.signature.pValue))
            append("Son 20 Sayı (en yeni solda):\n${r.last20Text}")
        }
    }
}

class RouletteBotService : AccessibilityService() {

    companion object {
        @Volatile
        var instance: RouletteBotService? = null
    }

    private fun overlayWindowType(): Int =
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            WindowManager.LayoutParams.TYPE_ACCESSIBILITY_OVERLAY
        } else {
            @Suppress("DEPRECATION")
            WindowManager.LayoutParams.TYPE_PHONE
        }

    fun isBotRunning(): Boolean = isRunning

    fun startBotFromApp() {
        stratCfg = StrategyPrefs.load(this)
        updateStrategyUi()
        if (!isRunning) startBot()
    }

    fun stopBotFromApp() {
        if (isRunning) stopBot("Uygulamadan durduruldu")
    }

    fun openStrategyMenuFromApp() {
        stratCfg = StrategyPrefs.load(this)
        showStrategyMenuDialog()
    }

    fun selectTheoryFromApp(theory: PlayTheory) {
        stratCfg = StrategyPrefs.load(this)
        selectSingleTheory(theory)
    }

    private val scope = CoroutineScope(Dispatchers.Main + SupervisorJob())
    private var botJob: Job? = null
    private var radarRefreshJob: Job? = null

    private var isRunning = false
    private var isCollapsed = false
    private var isCurtainOn = false
    private var isRadarVisible = false

    // =========================================================================
    // v6.0 STRATEJİ & OTURUM DURUMU
    // =========================================================================
    private var stratCfg: StrategyConfig = StrategyConfig()
    private var runningSubTheory: PlayTheory = PlayTheory.DOZEN_9_3X
    private var mixedPoolIndex = 0
    private var mixedRoundsOnCurrent = 0
    private var rbAlternatingToggle = false

    private var dozenStep = 0
    private var progStep = 0
    private var cumLossUnits = 0
    private var paroliStreak = 0
    private var currentMultiplier = 1
    private var lastBetTargetLabel = ""

    private var sessionStartBalance = 0.0
    private var sessionPeakBalance = 0.0
    private var sessionMaxDrawdown = 0.0
    private var sessionTotalWagered = 0.0
    private var sessionSpins = 0
    private var sessionWins = 0
    private var sessionLosses = 0

    private var sawBettingCloseSinceBet = false
    private var betPlacedAtMs = 0L
    private var sawActiveBetOnTable = false
    private var lastPlacedTotalBet = 0.0
    private var consecutiveMissedBets = 0
    private var isExternalPendingBet = false
    private var consecutiveRejectedBets = 0
    private var pendingSuspiciousBal: Double? = null
    private var lastAcceptedBalance: Double = 0.0
    private var lastStopConfirmArmedAt = 0L
    private var hunterRoomChipPicked = false
    private var lastHunterRoomSignature = ""
    private var hunterRoomChipValue = 0.5
    private var hunterStepIdx = 0
    private var hunterLastTarget: HunterBetTarget? = null
    private var hunterExitAttempts = 0
    private var hunterLastExitMs = 0L
    private var lastHunterCardKey = ""
    private var lastHunterStripKey = ""
    private val stripCooldownMap = mutableMapOf<String, Long>()
    private var hunterMustScrollAfterExit = false

    // v9_Final_9 Oscar's Grind (Rulet) sayaçları
    private var oscarUnits = 1
    private var oscarCycleProfitLei = 0.0

    // v9_Final_9 Baccarat sayaçları
    private var bacTieCount = 0
    private var bacLastStats = BaccaratStats()
    private var bacStepIdx = 0
    private var bacOscarUnits = 1
    private var bacOscarCycleNetLei = 0.0
    private var bacAutoCalibTried = false




    private val dozenCyclePairs = listOf(
        Pair("DOZEN", "DOZEN_2"),   // Tur 1: 1. + 2. Düzine
        Pair("DOZEN", "DOZEN_3"),   // Tur 2: 1. + 3. Düzine
        Pair("DOZEN", "DOZEN_2"),   // Tur 3: 1. + 2. Düzine
        Pair("DOZEN_2", "DOZEN"),   // Tur 4: 2. + 1. Düzine
        Pair("DOZEN_2", "DOZEN_3"), // Tur 5: 2. + 3. Düzine
        Pair("DOZEN_2", "DOZEN"),   // Tur 6: 2. + 1. Düzine
        Pair("DOZEN_3", "DOZEN"),   // Tur 7: 3. + 1. Düzine
        Pair("DOZEN_3", "DOZEN_2"), // Tur 8: 3. + 2. Düzine
        Pair("DOZEN_3", "DOZEN")    // Tur 9: 3. + 1. Düzine
    )

    private var windowManager: WindowManager? = null
    private var overlayView: View? = null
    private var overlayParams: WindowManager.LayoutParams? = null
    private var calibView: View? = null
    private var previewView: View? = null
    private var curtainView: View? = null
    private var blackBoxView: View? = null
    private var strategyDialogView: View? = null
    private var biasLabView: View? = null
    private var radarOverlayView: View? = null
    private var radarParams: WindowManager.LayoutParams? = null
    private var radarCanvasView: WheelRadarView? = null
    private var radarInfoText: TextView? = null
    private var ellipseCalibView: View? = null

    private lateinit var headerTitle: TextView
    private lateinit var modeSwitchChip: TextView
    private lateinit var strategyMenuBtn: Button
    private lateinit var miniToggleBtn: TextView
    private lateinit var curtainBtn: TextView
    private lateinit var collapseBtn: TextView
    private lateinit var statusText: TextView
    private lateinit var statsText: TextView
    private lateinit var logText: TextView
    private lateinit var toggleBtn: Button
    private lateinit var bodyContainer: LinearLayout

    private val recognizer: TextRecognizer =
        TextRecognition.getClient(TextRecognizerOptions.DEFAULT_OPTIONS)

    private var lastScreenshotAt = 0L
    private var virtualBalance = 500.0
    private var lastKnownBalance = 0.0
    private var hasPendingBet = false
    private var balanceBeforeBet = 0.0
    private var chipSelectedOnCurrentTable = false
    private var lastRecordedStripHead: List<Int> = emptyList()
    private var lastHistoryReadAtMs = 0L

    private val recentLogs = ArrayDeque<String>()
    private val blackBoxLogs = ArrayDeque<String>()
    private val tableCooldownMap = mutableMapOf<String, Long>()
    private val timeFmt = SimpleDateFormat("HH:mm:ss", Locale.getDefault())

    private val fullManualSteps = listOf(
        "chip05" to "Taban fişine dokun (örn. 0.50)",
        "BAL_CENTER" to "Bakiye sayısının tam ortasına dokun",
        "RED" to "Kırmızı (Red) kutusuna dokun",
        "BLACK" to "Siyah (Black) kutusuna dokun",
        "LOW_1_18" to "1-18 kutusuna dokun",
        "HIGH_19_36" to "19-36 kutusuna dokun",
        "EVEN_NUM" to "EVEN / PAR (Çift) kutusuna dokun",
        "ODD_NUM" to "ODD / IMPAR (Tek) kutusuna dokun",
        "DOZEN" to "1. Düzine (PRIMUL 12 / 1st 12) ortasına dokun",
        "DOZEN_2" to "2. Düzine (AL 2-LEA 12 / 2nd 12) ortasına dokun",
        "DOZEN_3" to "3. Düzine (AL 3-LEA 12 / 3rd 12) ortasına dokun",
        "ZERO" to "0 (Sıfır) kutusuna dokun",
        "STRAIGHT" to "Tek Sayı (örn. 17) ortasına dokun",
        "SIX_LINE" to "Altılı (13-18) dış köşesine dokun"
    )
    private var activeManualSteps: List<Pair<String, String>> = fullManualSteps
    private var calibIndex = 0
    private var chipCalibMode = false
    private val multiChipDenoms = listOf(0.5, 1.0, 5.0, 25.0)

    override fun onServiceConnected() {
        super.onServiceConnected()
        instance = this
        try {
            stratCfg = StrategyPrefs.load(this)
            runningSubTheory = initialSubTheoryFor(stratCfg)
            showOverlay()
        } catch (e: Throwable) {
            e.printStackTrace()
        }
    }

    private fun isCustomStrategyMode(): Boolean = stratCfg.activeTheory != PlayTheory.NORMAL_V5

    private fun initialSubTheoryFor(cfg: StrategyConfig): PlayTheory {
        return if (cfg.activeTheory == PlayTheory.MIXED_SMART) {
            cfg.mixedPool.firstOrNull { it.canBeInMixed } ?: PlayTheory.DOZEN_9_BREAKEVEN
        } else cfg.activeTheory
    }

    private fun resetProgressionState() {
        progStep = 0
        cumLossUnits = 0
        paroliStreak = 0
        oscarUnits = 1
        oscarCycleProfitLei = 0.0
        bacStepIdx = 0
        bacOscarUnits = 1
        bacOscarCycleNetLei = 0.0
        bacTieCount = 0
        bacLastStats = BaccaratStats()
        currentMultiplier = 1
        lastBetTargetLabel = ""
        mixedRoundsOnCurrent = 0
    }

    private fun resetSessionStats(startBal: Double) {
        sessionStartBalance = startBal
        sessionPeakBalance = startBal
        sessionMaxDrawdown = 0.0
        sessionTotalWagered = 0.0
        sessionSpins = 0
        sessionWins = 0
        sessionLosses = 0
    }

    private fun updateDrawdown(bal: Double) {
        if (sessionStartBalance <= 0.0) resetSessionStats(bal)
        if (bal > sessionPeakBalance) sessionPeakBalance = bal
        val dd = sessionPeakBalance - bal
        if (dd > sessionMaxDrawdown) sessionMaxDrawdown = dd
    }

    private fun closeWheelRadarIfOpen() {
        if (!isRadarVisible) return
        isRadarVisible = false
        radarRefreshJob?.cancel()
        radarOverlayView?.let { runCatching { windowManager?.removeView(it) } }
        radarOverlayView = null
        radarCanvasView = null
    }

    private fun closeAllModals() {
        blackBoxView?.let { runCatching { windowManager?.removeView(it) } }; blackBoxView = null
        strategyDialogView?.let { runCatching { windowManager?.removeView(it) } }; strategyDialogView = null
        biasLabView?.let { runCatching { windowManager?.removeView(it) } }; biasLabView = null
    }

    private fun setPanelCollapsed(collapsed: Boolean) {
        isCollapsed = collapsed
        if (::bodyContainer.isInitialized) {
            bodyContainer.visibility = if (collapsed) View.GONE else View.VISIBLE
        }
        if (::collapseBtn.isInitialized) {
            collapseBtn.text = if (collapsed) " + " else " − "
        }
        updateHeaderSummary()
    }

    private fun dockOverlayToSafeTop() {
        val p = overlayParams ?: return
        val ov = overlayView ?: return
        val sh = resources.displayMetrics.heightPixels
        val safeY = (sh * 0.088f).toInt().coerceAtLeast(16)
        if (p.y > (sh * 0.14f).toInt()) {
            p.x = 12
            p.y = safeY
            runCatching { windowManager?.updateViewLayout(ov, p) }
            BotPrefs.savePanelPos(this, p.x, p.y)
        }
    }

    private fun pointOverlapsOverlay(x: Float, y: Float): Boolean {
        val ov = overlayView ?: return false
        if (ov.visibility != View.VISIBLE || ov.width <= 0 || ov.height <= 0) return false
        val loc = IntArray(2)
        ov.getLocationOnScreen(loc)
        val pad = 18
        return x >= (loc[0] - pad) && x <= (loc[0] + ov.width + pad) &&
                y >= (loc[1] - pad) && y <= (loc[1] + ov.height + pad)
    }

    private fun dozenLabel(key: String): String = when (key) {
        "DOZEN" -> "1.Düz"
        "DOZEN_2" -> "2.Düz"
        "DOZEN_3" -> "3.Düz"
        else -> key
    }

    private fun targetLabel(key: String): String = when (key) {
        "DOZEN" -> "1.Düz"
        "DOZEN_2" -> "2.Düz"
        "DOZEN_3" -> "3.Düz"
        "RED" -> "Kırmızı"
        "BLACK" -> "Siyah"
        else -> displayPointLabel(key)
    }

    private fun displayPointLabel(key: String): String = when (key) {
        "BAL_CENTER" -> "BAKİYE"
        "chip05" -> "FİŞ"
        "DOZEN" -> "1.DÜZ"
        "DOZEN_2" -> "2.DÜZ"
        "DOZEN_3" -> "3.DÜZ"
        "LOW_1_18" -> "1-18"
        "HIGH_19_36" -> "19-36"
        "EVEN_NUM" -> "ÇİFT"
        "ODD_NUM" -> "TEK"
        "RED" -> "KIRM"
        "BLACK" -> "SİY"
        "ZERO" -> "0"
        "PARIU_CENTER" -> "BAHİS"
        "BAC_BANKER" -> "BANCĂ"
        "BAC_PLAYER" -> "JUCĂTOR"
        "BAC_CHIP" -> "B-FİŞ"
        else -> key
    }

    private fun isNumberInDozen(num: Int, key: String): Boolean = when (key) {
        "DOZEN" -> num in 1..12
        "DOZEN_2" -> num in 13..24
        "DOZEN_3" -> num in 25..36
        else -> false
    }

    private fun isNumberInTarget(num: Int, key: String): Boolean = when (key) {
        "DOZEN", "DOZEN_2", "DOZEN_3" -> isNumberInDozen(num, key)
        "RED" -> num != 0 && RouletteMath.isRed(num)
        "BLACK" -> num != 0 && !RouletteMath.isRed(num)
        else -> false
    }

    private fun currentDozenPair(): Pair<String, String> = when (stratCfg.dozenPattern) {
        DozenPattern.CYCLE_9 -> dozenCyclePairs[dozenStep]
        DozenPattern.FIXED_12 -> Pair("DOZEN", "DOZEN_2")
        DozenPattern.FIXED_13 -> Pair("DOZEN", "DOZEN_3")
        DozenPattern.FIXED_23 -> Pair("DOZEN_2", "DOZEN_3")
    }

    private fun pickRbTarget(): String = when (stratCfg.rbColorMode) {
        RbColorMode.RED -> "RED"
        RbColorMode.BLACK -> "BLACK"
        RbColorMode.ALTERNATING -> {
            rbAlternatingToggle = !rbAlternatingToggle
            if (rbAlternatingToggle) "RED" else "BLACK"
        }
    }

    private fun pickParoliDozen(): String = when (stratCfg.paroliDozenTarget) {
        ParoliDozenTarget.D1 -> "DOZEN"
        ParoliDozenTarget.D2 -> "DOZEN_2"
        ParoliDozenTarget.D3 -> "DOZEN_3"
        ParoliDozenTarget.LAST_HIT -> BiasLabStats.lastDozenHit(this) ?: "DOZEN"
    }

    private fun activeEffectiveTheory(): PlayTheory =
        if (stratCfg.activeTheory == PlayTheory.MIXED_SMART) runningSubTheory else stratCfg.activeTheory

    private fun advanceMixedTheoryIfNeeded(reason: String, safeBal: Double, unit: Double) {
        if (stratCfg.activeTheory != PlayTheory.MIXED_SMART) return
        val pool = stratCfg.mixedPool.filter { it.canBeInMixed }.ifEmpty {
            listOf(PlayTheory.DOZEN_9_BREAKEVEN, PlayTheory.DOZEN_9_FLAT)
        }
        val net = if (sessionStartBalance > 0.0) safeBal - sessionStartBalance else 0.0
        val lowSafe = stratCfg.smartGuardEnabled && (
            (stratCfg.stopLossLei > 0.0 && net <= -stratCfg.stopLossLei * 0.55) ||
                safeBal < unit * 16.0
            )
        if (lowSafe) {
            val safeChoice = listOf(PlayTheory.PAROLI_1D_2STEP, PlayTheory.DOZEN_9_FLAT, PlayTheory.DOZEN_9_DALEMBERT)
                .firstOrNull { it in pool } ?: PlayTheory.DOZEN_9_FLAT
            if (runningSubTheory != safeChoice) {
                runningSubTheory = safeChoice
                resetProgressionState()
                appendLog("Koruma: Risk arttı -> ${safeChoice.shortTag}")
            }
            return
        }
        mixedPoolIndex = (mixedPoolIndex + 1) % pool.size
        runningSubTheory = pool[mixedPoolIndex]
        resetProgressionState()
        appendLog("Karışık ($reason) -> ${runningSubTheory.shortTag}")
    }

    private fun selectSingleTheory(theory: PlayTheory) {
        stratCfg = stratCfg.copy(activeTheory = theory)
        StrategyPrefs.save(this, stratCfg)
        runningSubTheory = initialSubTheoryFor(stratCfg)
        dozenStep = 0
        resetProgressionState()
        if (theory != PlayTheory.NORMAL_V5) {
            closeWheelRadarIfOpen()
        }
        appendLog("Mod seçildi: ${theory.title}")
        updateStrategyUi()
    }

    private fun updateStrategyUi() {
        if (::strategyMenuBtn.isInitialized) {
            val active = stratCfg.activeTheory
            val extra = if (active == PlayTheory.MIXED_SMART) " → ${runningSubTheory.shortTag}" else ""
            strategyMenuBtn.text = "⚙ ${active.shortTag}$extra | Strateji & Hesap"
            val bg = when (active) {
                PlayTheory.BACCARAT_BANKER -> "#991B1B"
                PlayTheory.SEQ_1324_RB -> "#047857"
                PlayTheory.OSCARS_GRIND_RB -> "#0369A1"
                PlayTheory.OBSERVER_LAB -> "#0F766E"
                PlayTheory.MIXED_SMART -> "#7C3AED"
                PlayTheory.BOLD_PLAY_RB -> "#B91C1C"
                PlayTheory.PAROLI_1D_2STEP, PlayTheory.PAROLI_RB_3STEP -> "#047857"
                PlayTheory.NORMAL_V5 -> "#334155"
                else -> "#D97706"
            }
            strategyMenuBtn.setBackgroundColor(Color.parseColor(bg))
            strategyMenuBtn.setTextColor(Color.WHITE)
        }
        if (::modeSwitchChip.isInitialized) {
            modeSwitchChip.visibility = if (stratCfg.activeTheory == PlayTheory.NORMAL_V5) View.VISIBLE else View.GONE
        }
        updateHeaderSummary()
    }

    private fun currentSettings(): BotSettings = BotPrefs.loadSettings(this)
    private fun currentPhysicsCfg(): WheelEllipseConfig = PhysicsPrefs.load(this)

    private fun appendLog(msg: String) {
        val stamped = "[${timeFmt.format(Date())}] $msg"
        if (blackBoxLogs.size >= 120) blackBoxLogs.removeFirst()
        blackBoxLogs.addLast(stamped)
        if (recentLogs.size >= 3) recentLogs.removeFirst()
        recentLogs.addLast("• $msg")
        if (::logText.isInitialized) logText.text = recentLogs.joinToString("\n")
    }

    private fun copyTextToClipboard(label: String, text: String) {
        runCatching {
            val cm = getSystemService(Context.CLIPBOARD_SERVICE) as? ClipboardManager ?: return
            cm.setPrimaryClip(ClipData.newPlainText(label, text))
            Toast.makeText(this, "$label panoya kopyalandı", Toast.LENGTH_SHORT).show()
        }
    }

    private fun vibrateShort(ms: Long = 160L) {
        if (!currentSettings().vibrateOnAlert) return
        runCatching {
            @Suppress("DEPRECATION")
            val v = getSystemService(Context.VIBRATOR_SERVICE) as? Vibrator ?: return
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
                v.vibrate(VibrationEffect.createOneShot(ms, VibrationEffect.DEFAULT_AMPLITUDE))
            } else {
                @Suppress("DEPRECATION")
                v.vibrate(ms)
            }
        }
    }

    private fun updateKeepScreenOn(enable: Boolean) {
        val p = overlayParams ?: return
        val want = enable && currentSettings().keepScreenOn
        val newFlags = if (want) p.flags or WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON
        else p.flags and WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON.inv()
        if (newFlags != p.flags) {
            p.flags = newFlags
            runCatching { windowManager?.updateViewLayout(overlayView, p) }
        }
    }

    private fun fullScreenOverlayParams(touchable: Boolean): WindowManager.LayoutParams {
        val base = WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE or
                WindowManager.LayoutParams.FLAG_LAYOUT_IN_SCREEN or
                WindowManager.LayoutParams.FLAG_LAYOUT_NO_LIMITS
        val flags = if (touchable) base else (base or WindowManager.LayoutParams.FLAG_NOT_TOUCHABLE)
        return WindowManager.LayoutParams(
            WindowManager.LayoutParams.MATCH_PARENT,
            WindowManager.LayoutParams.MATCH_PARENT,
            overlayWindowType(),
            flags,
            PixelFormat.TRANSLUCENT
        ).apply {
            gravity = Gravity.TOP or Gravity.START
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
                layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES
            }
        }
    }

    private fun handleHeaderToggleClick() {
        if (!isRunning) {
            startBot()
            return
        }
        if (!stratCfg.confirmHeaderStop) {
            stopBot("Üst ■ tuşuna basıldı")
            return
        }
        val now = System.currentTimeMillis()
        if (now - lastStopConfirmArmedAt <= 2500L) {
            lastStopConfirmArmedAt = 0L
            stopBot("Üst ■ (çift dokun)")
        } else {
            lastStopConfirmArmedAt = now
            miniToggleBtn.text = " ! "
            miniToggleBtn.setBackgroundColor(Color.parseColor("#D97706"))
            statusText.text = "Durdurmak için üst tuşa tekrar bas (2.5sn)"
            scope.launch {
                delay(2550L)
                if (isRunning && System.currentTimeMillis() - lastStopConfirmArmedAt >= 2450L) {
                    lastStopConfirmArmedAt = 0L
                    updateHeaderSummary()
                }
            }
        }
    }

    // =========================================================================
    // AKILLI BAKİYE DOĞRULAMA (Tek karelik OCR sıçramasını filtreler)
    // =========================================================================
    private fun acceptSanityCheckedBalance(rawBal: Double?, expectedStake: Double): Double? {
        if (rawBal == null) return null
        if (rawBal < 0.0 || rawBal > 1_000_000.0) return null
        val prev = lastAcceptedBalance
        if (prev <= 0.0) {
            lastAcceptedBalance = rawBal
            pendingSuspiciousBal = null
            return rawBal
        }
        val maxReasonableJump = max(55.0, expectedStake * 12.0)
        val delta = abs(rawBal - prev)
        val looksExtreme = delta > maxReasonableJump || (prev >= 5.0 && rawBal > prev * 10.0)
        if (!looksExtreme) {
            lastAcceptedBalance = rawBal
            pendingSuspiciousBal = null
            return rawBal
        }
        val pending = pendingSuspiciousBal
        if (pending != null && abs(pending - rawBal) <= max(1.0, pending * 0.02)) {
            lastAcceptedBalance = rawBal
            pendingSuspiciousBal = null
            return rawBal
        }
        pendingSuspiciousBal = rawBal
        appendLog("Şüpheli OCR atlandı: %.2f (beklenen ~%.2f)".format(rawBal, prev))
        return null
    }

    // =========================================================================
    // v6.0 STRATEJİ & HESAP MENÜSÜ (Tek başına modlar + Karışık Havuz + Risk)
    // =========================================================================
    private fun showStrategyMenuDialog() {
        closeAllModals()
        val s = currentSettings()
        val unit = stratCfg.effectiveUnit(s)
        val previewBal = if (lastKnownBalance > 0.0) lastKnownBalance else 76.15

        val box = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setBackgroundColor(Color.parseColor("#F50F172A"))
            setPadding(24, 24, 24, 24)
        }

        box.addView(TextView(this).apply {
            text = "⚙ v9.9 Strateji, Baccarat, Avcı & Hesap Merkezi"
            setTextColor(Color.parseColor("#38BDF8"))
            textSize = 14.5f
            setTypeface(null, Typeface.BOLD)
            setPadding(0, 0, 0, 6)
        })

        // Canlı Hesap & Risk Kartı
        val riskTv = TextView(this).apply {
            setBackgroundColor(Color.parseColor("#1E293B"))
            setTextColor(Color.parseColor("#E2E8F0"))
            textSize = 10.5f
            setPadding(12, 10, 12, 10)
        }
        fun refreshRiskCard() {
            val u = stratCfg.effectiveUnit(currentSettings())
            val b = if (lastKnownBalance > 0.0) lastKnownBalance else previewBal
            val snap = SmartMath.calcRiskSnapshot(stratCfg.activeTheory, b, u, stratCfg.maxStepCap, stratCfg.stopWinLei)
            val actualNet = if (sessionStartBalance > 0.0) b - sessionStartBalance else 0.0
            val isBac = stratCfg.activeTheory == PlayTheory.BACCARAT_BANKER
            val theoryEv = if (isBac) SmartMath.calcBaccaratEv(sessionTotalWagered, stratCfg.baccaratStrategy.isBanker)
                else -sessionTotalWagered / 37.0
            val luck = actualNet - theoryEv
            val extraTie = if (isBac) " | Tie:$bacTieCount" else ""
            val effU = if (isBac) stratCfg.baccaratUnitLei else u
            riskTv.text = "Aktif: ${stratCfg.activeTheory.title}\n" +
                "Kasa: %.2f lei | Taban: %.2f lei | Çevrim: %.2f lei$extraTie\n".format(b, effU, sessionTotalWagered) +
                "${snap.summaryLine}\n" +
                "Oturum EV: %.2f | Gerçek K/Z: %+.2f | Şans Farkı: %+.2f | Maks Düşüş: -%.2f".format(
                    theoryEv, actualNet, luck, sessionMaxDrawdown
                )
        }
        refreshRiskCard()
        box.addView(riskTv)

        val scrollH = (resources.displayMetrics.heightPixels * 0.56f).toInt().coerceIn(500, 1250)
        val scroll = ScrollView(this).apply {
            layoutParams = LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, scrollH).apply {
                setMargins(0, 10, 0, 10)
            }
        }
        val listWrap = LinearLayout(this).apply { orientation = LinearLayout.VERTICAL }

        listWrap.addView(TextView(this).apply {
            text = "TEK BAŞINA MOD SEÇ (Tıkladığın sadece kendisi çalışır)"
            setTextColor(Color.parseColor("#FBBF24"))
            textSize = 10.5f
            setTypeface(null, Typeface.BOLD)
            setPadding(0, 4, 0, 6)
        })

        val theoryBtns = mutableMapOf<PlayTheory, Button>()
        fun styleTheoryBtns() {
            for ((th, btn) in theoryBtns) {
                val active = stratCfg.activeTheory == th
                btn.setBackgroundColor(Color.parseColor(if (active) "#D97706" else "#1E293B"))
                btn.setTextColor(Color.parseColor(if (active) "#FFFFFF" else "#CBD5E1"))
                btn.text = "${if (active) "★ " else "  "}${th.title}\n    ${th.desc}"
            }
        }

        for (th in PlayTheory.values()) {
            val btn = Button(this).apply {
                isAllCaps = false
                gravity = Gravity.START or Gravity.CENTER_VERTICAL
                textSize = 10.5f
                minHeight = 0
                minimumHeight = 82
                setPadding(14, 8, 12, 8)
                layoutParams = LinearLayout.LayoutParams(
                    LinearLayout.LayoutParams.MATCH_PARENT,
                    LinearLayout.LayoutParams.WRAP_CONTENT
                ).apply { setMargins(0, 0, 0, 6) }
                setOnClickListener {
                    selectSingleTheory(th)
                    styleTheoryBtns()
                    refreshRiskCard()
                }
            }
            theoryBtns[th] = btn
            listWrap.addView(btn)
        }
        styleTheoryBtns()

        // Karışık Mod Havuz Ayarı
        listWrap.addView(TextView(this).apply {
            text = "KARIŞIK SİSTEM HAVUZU (Karışık modda hangileri dönsün?)"
            setTextColor(Color.parseColor("#A78BFA"))
            textSize = 10.5f
            setTypeface(null, Typeface.BOLD)
            setPadding(0, 12, 0, 6)
        })
        val poolRowWrap = LinearLayout(this).apply { orientation = LinearLayout.VERTICAL }
        val poolChoices = PlayTheory.values().filter { it.canBeInMixed }
        poolChoices.chunked(2).forEach { pair ->
            val r = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
            for (th in pair) {
                val b = Button(this).apply {
                    isAllCaps = false
                    textSize = 9.5f
                    minHeight = 0
                    minimumHeight = 68
                    layoutParams = LinearLayout.LayoutParams(0, LinearLayout.LayoutParams.WRAP_CONTENT, 1f).apply {
                        setMargins(3, 2, 3, 2)
                    }
                    fun sync() {
                        val on = th in stratCfg.mixedPool
                        text = "${if (on) "✓ " else "✕ "}${th.shortTag}"
                        setBackgroundColor(Color.parseColor(if (on) "#6D28D9" else "#334155"))
                        setTextColor(Color.WHITE)
                    }
                    sync()
                    setOnClickListener {
                        val cur = stratCfg.mixedPool.toMutableSet()
                        if (th in cur && cur.size > 1) cur.remove(th) else cur.add(th)
                        stratCfg = stratCfg.copy(mixedPool = cur)
                        StrategyPrefs.save(this@RouletteBotService, stratCfg)
                        sync()
                    }
                }
                r.addView(b)
            }
            if (pair.size == 1) r.addView(View(this).apply { layoutParams = LinearLayout.LayoutParams(0, 1, 1f) })
            poolRowWrap.addView(r)
        }
        listWrap.addView(poolRowWrap)

        // Ayarlar & Risk Limitleri
        listWrap.addView(TextView(this).apply {
            text = "RİSK & OYUN AYARLARI"
            setTextColor(Color.parseColor("#4ADE80"))
            textSize = 10.5f
            setTypeface(null, Typeface.BOLD)
            setPadding(0, 14, 0, 6)
        })

        fun addCycleRow(label: String, getVal: () -> String, onCycle: () -> Unit) {
            val row = LinearLayout(this).apply {
                orientation = LinearLayout.HORIZONTAL
                gravity = Gravity.CENTER_VERTICAL
                setPadding(0, 3, 0, 3)
            }
            row.addView(TextView(this).apply {
                text = label
                setTextColor(Color.parseColor("#E2E8F0"))
                textSize = 10.5f
                layoutParams = LinearLayout.LayoutParams(0, LinearLayout.LayoutParams.WRAP_CONTENT, 1.1f)
            })
            val b = Button(this).apply {
                isAllCaps = false
                textSize = 10f
                minHeight = 0
                minimumHeight = 64
                text = getVal()
                setBackgroundColor(Color.parseColor("#334155"))
                setTextColor(Color.WHITE)
                layoutParams = LinearLayout.LayoutParams(0, LinearLayout.LayoutParams.WRAP_CONTENT, 1.2f)
                setOnClickListener {
                    onCycle()
                    text = getVal()
                    StrategyPrefs.save(this@RouletteBotService, stratCfg)
                    updateStrategyUi()
                    refreshRiskCard()
                }
            }
            row.addView(b)
            listWrap.addView(row)
        }

        val stopWinOpts = listOf(0.0, 5.0, 10.0, 15.0, 25.0, 50.0, 75.0, 100.0)
        addCycleRow("Kâr Al (Stop-Win / Bold):", {
            if (stratCfg.stopWinLei <= 0.0) "Kapalı" else "+%.0f lei".format(stratCfg.stopWinLei)
        }) {
            val idx = stopWinOpts.indexOfFirst { abs(it - stratCfg.stopWinLei) < 0.1 }
            stratCfg = stratCfg.copy(stopWinLei = stopWinOpts[(idx + 1) % stopWinOpts.size])
        }

        val stopLossOpts = listOf(0.0, 10.0, 15.0, 27.0, 40.0, 50.0, 65.0)
        addCycleRow("Zarar Durdur (Stop-Loss):", {
            if (stratCfg.stopLossLei <= 0.0) "Kapalı" else "-%.0f lei".format(stratCfg.stopLossLei)
        }) {
            val idx = stopLossOpts.indexOfFirst { abs(it - stratCfg.stopLossLei) < 0.1 }
            stratCfg = stratCfg.copy(stopLossLei = stopLossOpts[(idx + 1) % stopLossOpts.size])
        }

        val stepCapOpts = listOf(0, 2, 3, 4, 5, 6, 7)
        addCycleRow("Maks Adım Sınırı:", {
            if (stratCfg.maxStepCap <= 0) "Oto (Kasaya göre)" else "${stratCfg.maxStepCap} adım"
        }) {
            val idx = stepCapOpts.indexOf(stratCfg.maxStepCap)
            stratCfg = stratCfg.copy(maxStepCap = stepCapOpts[(idx + 1) % stepCapOpts.size])
        }

        addCycleRow("Düzine Düzeni:", { stratCfg.dozenPattern.label }) {
            val vals = DozenPattern.values()
            stratCfg = stratCfg.copy(dozenPattern = vals[(stratCfg.dozenPattern.ordinal + 1) % vals.size])
        }

        addCycleRow("Renk (K/S Modları):", { stratCfg.rbColorMode.label }) {
            val vals = RbColorMode.values()
            stratCfg = stratCfg.copy(rbColorMode = vals[(stratCfg.rbColorMode.ordinal + 1) % vals.size])
        }

        addCycleRow("Paroli Düzine Hedefi:", { stratCfg.paroliDozenTarget.label }) {
            val vals = ParoliDozenTarget.values()
            stratCfg = stratCfg.copy(paroliDozenTarget = vals[(stratCfg.paroliDozenTarget.ordinal + 1) % vals.size])
        }

        val unitOpts = listOf(0.0, 0.5, 1.0, 2.0, 2.5, 5.0)
        addCycleRow("Taban Fiş (Hesap):", {
            if (stratCfg.unitChipOverride <= 0.01) "Ayar (%.2f)".format(currentSettings().baseChipValue)
            else "%.2f lei".format(stratCfg.unitChipOverride)
        }) {
            val idx = unitOpts.indexOfFirst { abs(it - stratCfg.unitChipOverride) < 0.05 }
            stratCfg = stratCfg.copy(unitChipOverride = unitOpts[(idx + 1) % unitOpts.size])
        }

        addCycleRow("Fiş Tıkla:", {
            if (stratCfg.tapChipInCustomMode) "AÇIK (Her el seç)" else "KAPALI (Önerilen)"
        }) {
            stratCfg = stratCfg.copy(tapChipInCustomMode = !stratCfg.tapChipInCustomMode)
        }

        addCycleRow("Çoklu Fiş (Büyük Bahis):", {
            val cnt = BotPrefs.getSavedChipDenoms(this, currentSettings().profileId).size
            if (stratCfg.useMultiChip) "AÇIK ($cnt fiş)" else "KAPALI ($cnt fiş)"
        }) {
            stratCfg = stratCfg.copy(useMultiChip = !stratCfg.useMultiChip)
        }

        addCycleRow("Akıllı Koruma (Mixed):", {
            if (stratCfg.smartGuardEnabled) "AÇIK" else "KAPALI"
        }) {
            stratCfg = stratCfg.copy(smartGuardEnabled = !stratCfg.smartGuardEnabled)
        }

        addCycleRow("Üst ■ Çift Dokun Stop:", {
            if (stratCfg.confirmHeaderStop) "AÇIK (Güvenli)" else "KAPALI (Tek tık)"
        }) {
            stratCfg = stratCfg.copy(confirmHeaderStop = !stratCfg.confirmHeaderStop)
        }

        val hRoomOpts = listOf(5, 6, 7, 8, 9, 10, 11, 12)
        addCycleRow("Avcı Masa Seri Eşiği:", { "${stratCfg.hunterRoomThreshold} gelmeme" }) {
            val idx = hRoomOpts.indexOf(stratCfg.hunterRoomThreshold)
            stratCfg = stratCfg.copy(hunterRoomThreshold = hRoomOpts[(idx + 1) % hRoomOpts.size])
        }

        val hLobbyOpts = listOf(4, 5, 6)
        addCycleRow("Avcı Lobi Ön-Eleme:", { "${stratCfg.hunterLobbyThreshold} / 6 sayı" }) {
            val idx = hLobbyOpts.indexOf(stratCfg.hunterLobbyThreshold)
            stratCfg = stratCfg.copy(hunterLobbyThreshold = hLobbyOpts[(idx + 1) % hLobbyOpts.size])
        }

        addCycleRow("Avcı Sadece 0,50 RON:", { if (stratCfg.hunterLowLimitOnly) "AÇIK (VIP Atla)" else "KAPALI" }) {
            stratCfg = stratCfg.copy(hunterLowLimitOnly = !stratCfg.hunterLowLimitOnly)
        }

        addCycleRow("Avcı Masa İçi Pusu:", { if (stratCfg.hunterAmbushMode) "AÇIK (7-8'de bekle)" else "KAPALI" }) {
            stratCfg = stratCfg.copy(hunterAmbushMode = !stratCfg.hunterAmbushMode)
        }

        val hBlacklistOpts = listOf(120, 180, 300, 480, 600)
        addCycleRow("Avcı Kara Liste Süresi:", { "${stratCfg.hunterBlacklistSec / 60} dk (${stratCfg.hunterBlacklistSec} sn)" }) {
            val idx = hBlacklistOpts.indexOf(stratCfg.hunterBlacklistSec)
            stratCfg = stratCfg.copy(hunterBlacklistSec = hBlacklistOpts[(idx + 1) % hBlacklistOpts.size])
        }

        addCycleRow("Avcı Çıkış Sonrası Kaydır:", { if (stratCfg.hunterForcedScrollAfterExit) "AÇIK (Aynı odaya dönmez)" else "KAPALI" }) {
            stratCfg = stratCfg.copy(hunterForcedScrollAfterExit = !stratCfg.hunterForcedScrollAfterExit)
        }

        // v9_Final_9 İzleyen Kâr Kilidi & Fazla Bahis Freni
        listWrap.addView(TextView(this).apply {
            text = "İZLEYEN KÂR KİLİDİ & ACİL FREN (v9_Final_9)"
            setTextColor(Color.parseColor("#38BDF8"))
            textSize = 10.5f
            setTypeface(null, Typeface.BOLD)
            setPadding(0, 14, 0, 6)
        })

        val trActOpts = listOf(0.0, 5.0, 10.0, 15.0, 20.0, 30.0, 50.0)
        addCycleRow("İzleyen Kâr Kilidi Aktif:", {
            if (stratCfg.trailingActivateLei <= 0.0) "Kapalı" else "+%.0f lei görünce".format(stratCfg.trailingActivateLei)
        }) {
            val idx = trActOpts.indexOfFirst { abs(it - stratCfg.trailingActivateLei) < 0.1 }
            val nextAct = trActOpts[(idx + 1) % trActOpts.size]
            val nextLock = if (nextAct <= 0.0) 0.0 else (nextAct * 0.5).coerceAtLeast(2.0)
            stratCfg = stratCfg.copy(trailingActivateLei = nextAct, trailingLockLei = nextLock)
        }

        val trLockOpts = listOf(1.0, 2.5, 5.0, 7.5, 10.0, 15.0, 25.0)
        addCycleRow("İzleyen Kilit Tabanı:", {
            if (stratCfg.trailingActivateLei <= 0.0) "Kapalı" else "+%.1f lei'de dur".format(stratCfg.trailingLockLei)
        }) {
            val idx = trLockOpts.indexOfFirst { abs(it - stratCfg.trailingLockLei) < 0.1 }
            stratCfg = stratCfg.copy(trailingLockLei = trLockOpts[(idx + 1) % trLockOpts.size])
        }

        addCycleRow("Fazla Bahis Acil Freni:", {
            if (stratCfg.overbetBrakeEnabled) "AÇIK (Kasa %45 sınırı)" else "KAPALI"
        }) {
            stratCfg = stratCfg.copy(overbetBrakeEnabled = !stratCfg.overbetBrakeEnabled)
        }

        val brakeOpts = listOf(0.0, 10.0, 16.0, 25.0, 32.0, 50.0, 100.0)
        addCycleRow("Maks Tek El Bahis Tavanı:", {
            if (stratCfg.maxBetBrakeLei <= 0.0) "Oto (%45 kasa)" else "%.0f lei".format(stratCfg.maxBetBrakeLei)
        }) {
            val idx = brakeOpts.indexOfFirst { abs(it - stratCfg.maxBetBrakeLei) < 0.1 }
            stratCfg = stratCfg.copy(maxBetBrakeLei = brakeOpts[(idx + 1) % brakeOpts.size])
        }

        // v9_Final_9 Baccarat Ayarları
        listWrap.addView(TextView(this).apply {
            text = "BACCARAT MODU (Speed / 32Rosu Baccarat)"
            setTextColor(Color.parseColor("#F87171"))
            textSize = 10.5f
            setTypeface(null, Typeface.BOLD)
            setPadding(0, 14, 0, 6)
        })

        addCycleRow("Baccarat Stratejisi:", { stratCfg.baccaratStrategy.shortTag + " • " + if (stratCfg.baccaratStrategy.isBanker) "BANCĂ" else "JUCĂTOR" }) {
            val vals = BaccaratStrategy.values()
            stratCfg = stratCfg.copy(baccaratStrategy = vals[(stratCfg.baccaratStrategy.ordinal + 1) % vals.size])
        }

        val bacSwOpts = listOf(0.0, 5.0, 10.0, 15.0, 20.0, 25.0, 40.0, 50.0)
        addCycleRow("Baccarat Kâr Al:", {
            if (stratCfg.baccaratStopWinLei <= 0.0) "Kapalı" else "+%.0f lei".format(stratCfg.baccaratStopWinLei)
        }) {
            val idx = bacSwOpts.indexOfFirst { abs(it - stratCfg.baccaratStopWinLei) < 0.1 }
            stratCfg = stratCfg.copy(baccaratStopWinLei = bacSwOpts[(idx + 1) % bacSwOpts.size])
        }

        val bacSlOpts = listOf(0.0, 15.0, 25.0, 30.0, 40.0, 50.0, 75.0)
        addCycleRow("Baccarat Zarar Durdur:", {
            if (stratCfg.baccaratStopLossLei <= 0.0) "Kapalı" else "-%.0f lei".format(stratCfg.baccaratStopLossLei)
        }) {
            val idx = bacSlOpts.indexOfFirst { abs(it - stratCfg.baccaratStopLossLei) < 0.1 }
            stratCfg = stratCfg.copy(baccaratStopLossLei = bacSlOpts[(idx + 1) % bacSlOpts.size])
        }

        val bacUnitOpts = listOf(0.5, 1.0, 2.0, 5.0)
        addCycleRow("Baccarat Taban Fiş:", { "%.2f lei".format(stratCfg.baccaratUnitLei) }) {
            val idx = bacUnitOpts.indexOfFirst { abs(it - stratCfg.baccaratUnitLei) < 0.05 }
            stratCfg = stratCfg.copy(baccaratUnitLei = bacUnitOpts[(idx + 1) % bacUnitOpts.size])
        }

        val bacCapOpts = listOf(3, 4, 5, 6, 8, 10)
        addCycleRow("Baccarat Maks Çarpan:", { "${stratCfg.baccaratMaxUnitCap}x" }) {
            val idx = bacCapOpts.indexOf(stratCfg.baccaratMaxUnitCap)
            stratCfg = stratCfg.copy(baccaratMaxUnitCap = bacCapOpts[(idx + 1) % bacCapOpts.size])
        }

        addCycleRow("Baccarat Hedef Sonrası:", {
            if (stratCfg.baccaratAutoContinueAfterTarget) "60sn Mola + Devam" else "Dur ve Kârı Kilitle"
        }) {
            stratCfg = stratCfg.copy(baccaratAutoContinueAfterTarget = !stratCfg.baccaratAutoContinueAfterTarget)
        }

        listWrap.addView(Button(this).apply {
            isAllCaps = false
            text = "🎯 Baccarat Kutu Kalibrasyonu (BANCĂ / JUCĂTOR / Fiş)"
            textSize = 10.5f
            setBackgroundColor(Color.parseColor("#991B1B"))
            setTextColor(Color.WHITE)
            layoutParams = LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, LinearLayout.LayoutParams.WRAP_CONTENT).apply {
                setMargins(0, 6, 0, 6)
            }
            setOnClickListener {
                closeAllModals()
                stopBot("Baccarat kalibre")
                startManualSteps(
                    listOf(
                        "BAC_BANKER" to "BANCĂ (Kırmızı - sağ) kutusunun ortasına dokun",
                        "BAC_PLAYER" to "JUCĂTOR (Mavi - sol) kutusunun ortasına dokun",
                        "BAC_CHIP" to "Baccarat taban fişine (örn. 1) dokun",
                        "BAL_CENTER" to "Sol alttaki SOLD (Bakiye) sayısının ortasına dokun"
                    )
                )
            }
        })

        scroll.addView(listWrap)
        box.addView(scroll)

        val footRow = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        footRow.addView(smallBtn("Hesabı Kopyala") {
            copyTextToClipboard("Hesap Raporu", riskTv.text.toString())
        })
        footRow.addView(smallBtn("Oturum Sıfırla") {
            resetProgressionState()
            dozenStep = 0
            resetSessionStats(if (lastKnownBalance > 0.0) lastKnownBalance else 0.0)
            refreshRiskCard()
            appendLog("Strateji & EV sayacı sıfırlandı")
        })
        footRow.addView(smallBtn("Kapat") {
            strategyDialogView?.let { runCatching { windowManager?.removeView(it) } }
            strategyDialogView = null
        })
        box.addView(footRow)

        val params = WindowManager.LayoutParams(
            (resources.displayMetrics.widthPixels * 0.94f).toInt(),
            WindowManager.LayoutParams.WRAP_CONTENT,
            overlayWindowType(),
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
            PixelFormat.TRANSLUCENT
        ).apply { gravity = Gravity.CENTER }
        strategyDialogView = box
        runCatching { windowManager?.addView(box, params) }
    }

    // =========================================================================
    // v6.0 SAPMA & İNSAN/FİZİK HATASI LABI PENCERESİ (χ² + Rayleigh)
    // =========================================================================
    private fun showBiasLabDialog() {
        closeAllModals()
        val box = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setBackgroundColor(Color.parseColor("#F50F172A"))
            setPadding(28, 28, 28, 28)
        }
        box.addView(TextView(this).apply {
            text = "📊 Sapma & İnsan/Fizik Hatası Labı (v6.0)"
            setTextColor(Color.parseColor("#2DD4BF"))
            textSize = 14.5f
            setTypeface(null, Typeface.BOLD)
            setPadding(0, 0, 0, 8)
        })

        val reportText = BiasLabStats.formatReportText(this)
        val bodyTv = TextView(this).apply {
            text = reportText
            setTextColor(Color.parseColor("#E2E8F0"))
            textSize = 11f
        }
        val scroll = ScrollView(this).apply {
            layoutParams = LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, 660)
        }
        scroll.addView(bodyTv)
        box.addView(scroll)

        val btnRow = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        btnRow.addView(smallBtn("Gözlem Aç") {
            closeAllModals()
            selectSingleTheory(PlayTheory.OBSERVER_LAB)
            statusText.text = "Gözlem modu seçildi — bahis basmadan veri toplamak için Başlat"
        })
        btnRow.addView(smallBtn("Kopyala") {
            copyTextToClipboard("Sapma Labı", bodyTv.text.toString())
        })
        btnRow.addView(smallBtn("Sıfırla") {
            BiasLabStats.reset(this)
            bodyTv.text = BiasLabStats.formatReportText(this)
            appendLog("Sapma Labı verileri sıfırlandı")
        })
        btnRow.addView(smallBtn("Kapat") {
            biasLabView?.let { runCatching { windowManager?.removeView(it) } }
            biasLabView = null
        })
        box.addView(btnRow)

        val params = WindowManager.LayoutParams(
            (resources.displayMetrics.widthPixels * 0.92f).toInt(),
            WindowManager.LayoutParams.WRAP_CONTENT,
            overlayWindowType(),
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
            PixelFormat.TRANSLUCENT
        ).apply { gravity = Gravity.CENTER }
        biasLabView = box
        runCatching { windowManager?.addView(box, params) }
    }

    // =========================================================================
    // v5.0 CANLI ÇARK RADARI HUD + 2-DOKUNUŞ BALİSTİK KRONOMETRE
    // =========================================================================
    private fun toggleWheelRadar() {
        isRadarVisible = !isRadarVisible
        if (!isRadarVisible) {
            radarRefreshJob?.cancel()
            radarOverlayView?.let { runCatching { windowManager?.removeView(it) } }
            radarOverlayView = null
            radarCanvasView = null
            return
        }

        val card = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setBackgroundColor(Color.parseColor("#E80B1220"))
            setPadding(14, 10, 14, 10)
        }

        val titleBar = LinearLayout(this).apply {
            orientation = LinearLayout.HORIZONTAL
            gravity = Gravity.CENTER_VERTICAL
        }
        val titleTv = TextView(this).apply {
            text = "◎ v6.0 ÇARK RADARI (FFT+EKF)"
            setTextColor(Color.parseColor("#38BDF8"))
            textSize = 11f
            setTypeface(null, Typeface.BOLD)
            layoutParams = LinearLayout.LayoutParams(0, LinearLayout.LayoutParams.WRAP_CONTENT, 1f)
        }
        val closeTv = TextView(this).apply {
            text = " ✕ "
            setTextColor(Color.WHITE)
            setBackgroundColor(Color.parseColor("#991B1B"))
            textSize = 12f
            setPadding(8, 2, 8, 2)
            setOnClickListener { toggleWheelRadar() }
        }
        titleBar.addView(titleTv)
        titleBar.addView(closeTv)

        val radarView = WheelRadarView(this).apply {
            layoutParams = LinearLayout.LayoutParams(340, 340).apply {
                gravity = Gravity.CENTER_HORIZONTAL
                setMargins(0, 6, 0, 6)
            }
        }
        radarCanvasView = radarView

        val infoTv = TextView(this).apply {
            text = "Fizik bekleniyor..."
            setTextColor(Color.parseColor("#E2E8F0"))
            textSize = 10.5f
        }
        radarInfoText = infoTv

        val tapRow = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        tapRow.addView(smallBtn("0 Geçti") { PhysicsHub.onManualZeroTap() })
        tapRow.addView(smallBtn("TOP Geçti") { PhysicsHub.onManualBallTap(currentPhysicsCfg().dropOmegaRadPerSec) })
        tapRow.addView(smallBtn("İkiz Sıfırla") {
            PhysicsHub.resetAll()
            appendLog("Fizik + Dijital İkiz sıfırlandı")
        })

        card.addView(titleBar)
        card.addView(radarView)
        card.addView(infoTv)
        card.addView(tapRow)

        val rp = WindowManager.LayoutParams(
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.WRAP_CONTENT,
            overlayWindowType(),
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
            PixelFormat.TRANSLUCENT
        ).apply {
            gravity = Gravity.TOP or Gravity.END
            x = 18
            y = 190
        }

        var ix = 0
        var iy = 0
        var tx = 0f
        var ty = 0f
        titleBar.setOnTouchListener { _, ev ->
            when (ev.action) {
                MotionEvent.ACTION_DOWN -> { ix = rp.x; iy = rp.y; tx = ev.rawX; ty = ev.rawY; true }
                MotionEvent.ACTION_MOVE -> {
                    rp.x = (ix - (ev.rawX - tx).toInt()).coerceAtLeast(0)
                    rp.y = (iy + (ev.rawY - ty).toInt()).coerceAtLeast(0)
                    runCatching { windowManager?.updateViewLayout(card, rp) }
                    true
                }
                else -> false
            }
        }

        radarParams = rp
        radarOverlayView = card
        runCatching { windowManager?.addView(card, rp) }

        radarRefreshJob?.cancel()
        radarRefreshJob = scope.launch {
            while (isActive && isRadarVisible) {
                val t = PhysicsHub.telemetry
                radarCanvasView?.update(t)
                val targetStr = if (t.ballisticCenterNumber != null) {
                    val badge = if (t.doubleLockConfluence) "★ ÇİFT KİLİT" else if (t.isLocked) "● KİLİT" else "○"
                    "$badge #${t.ballisticCenterNumber} (±3: ${t.ballisticArcNumbers.joinToString(",")})"
                } else if (t.signature.predictedCenterNumber != null) {
                    "İmza (${t.signature.activeDirection}): #${t.signature.predictedCenterNumber}"
                } else {
                    "Hedef bekleniyor"
                }

                radarInfoText?.text =
                    "FPS:${t.fps} | Çark:%.1f RPM | Ses:${if (t.audioImpactFlash) "DARBE!" else "%.0f".format(t.audioEnergy)}\n".format(t.rotorRpm) +
                    "$targetStr\n" +
                    "İmza(${t.signature.activeDirection}): R=%.2f (p=%.2f)%s\n".format(
                        t.signature.rayleighR, t.signature.pValue,
                        if (t.signature.dealerChangedWarning) " [KRUPİYE DEĞİŞTİ!]" else ""
                    ) +
                    "İkiz: ${t.twin.verdict} | Sekme:${t.twin.learnedScatterOffset} | Lab N:${BiasLabStats.count(this@RouletteBotService)}"
                delay(120L)
            }
        }
    }

    // =========================================================================
    // v5.0 PERSPEKTİF ELİPS KALİBRATÖRÜ (SÜRÜKLE + YARIÇAP + AÇI)
    // =========================================================================
    private fun openEllipseCalibrator() {
        ellipseCalibView?.let { runCatching { windowManager?.removeView(it) } }
        var cfg = currentPhysicsCfg()

        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setBackgroundColor(Color.parseColor("#22000000"))
        }

        val drawLayer = object : View(this) {
            private val outerPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
                style = Paint.Style.STROKE; strokeWidth = 5f; color = Color.parseColor("#38BDF8")
            }
            private val innerPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
                style = Paint.Style.STROKE; strokeWidth = 4f; color = Color.parseColor("#4ADE80")
            }
            private val centerPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
                style = Paint.Style.FILL; color = Color.parseColor("#F59E0B")
            }
            private val loc = IntArray(2)

            override fun onDraw(canvas: Canvas) {
                super.onDraw(canvas)
                getLocationOnScreen(loc)
                val sw = resources.displayMetrics.widthPixels.toFloat()
                val sh = resources.displayMetrics.heightPixels.toFloat()
                val cx = cfg.cxNorm * sw - loc[0]
                val cy = cfg.cyNorm * sh - loc[1]
                val rx = cfg.rxNorm * sw
                val ry = cfg.ryNorm * sh

                canvas.save()
                canvas.rotate(cfg.tiltDeg, cx, cy)
                canvas.drawOval(cx - rx, cy - ry, cx + rx, cy + ry, outerPaint)
                canvas.drawOval(
                    cx - rx * cfg.innerRatio, cy - ry * cfg.innerRatio,
                    cx + rx * cfg.innerRatio, cy + ry * cfg.innerRatio, innerPaint
                )
                canvas.drawCircle(cx, cy, 10f, centerPaint)
                canvas.restore()
            }
        }.apply {
            layoutParams = LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, 0, 1f)
            setOnTouchListener { v, ev ->
                if (ev.action == MotionEvent.ACTION_DOWN || ev.action == MotionEvent.ACTION_MOVE) {
                    val sw = resources.displayMetrics.widthPixels.toFloat()
                    val sh = resources.displayMetrics.heightPixels.toFloat()
                    cfg = cfg.copy(
                        cxNorm = (ev.rawX / sw).coerceIn(0.10f, 0.90f),
                        cyNorm = (ev.rawY / sh).coerceIn(0.08f, 0.85f)
                    )
                    v.invalidate()
                    true
                } else false
            }
        }

        val bar = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setBackgroundColor(Color.parseColor("#EE0F172A"))
            setPadding(16, 12, 16, 28)
        }
        bar.addView(TextView(this).apply {
            text = "MAVİ = Top Rayı | YEŞİL = Cep Halkası (Ekrana dokunup merkezi kaydır)"
            setTextColor(Color.WHITE)
            textSize = 11.5f
            setPadding(0, 0, 0, 8)
        })

        val row1 = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        row1.addView(smallBtn("Geniş -") { cfg = cfg.copy(rxNorm = (cfg.rxNorm - 0.015f).coerceAtLeast(0.08f)); drawLayer.invalidate() })
        row1.addView(smallBtn("Geniş +") { cfg = cfg.copy(rxNorm = (cfg.rxNorm + 0.015f).coerceAtMost(0.48f)); drawLayer.invalidate() })
        row1.addView(smallBtn("Yüks -") { cfg = cfg.copy(ryNorm = (cfg.ryNorm - 0.012f).coerceAtLeast(0.04f)); drawLayer.invalidate() })
        row1.addView(smallBtn("Yüks +") { cfg = cfg.copy(ryNorm = (cfg.ryNorm + 0.012f).coerceAtMost(0.35f)); drawLayer.invalidate() })

        val row2 = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        row2.addView(smallBtn("İç -") { cfg = cfg.copy(innerRatio = (cfg.innerRatio - 0.03f).coerceAtLeast(0.35f)); drawLayer.invalidate() })
        row2.addView(smallBtn("İç +") { cfg = cfg.copy(innerRatio = (cfg.innerRatio + 0.03f).coerceAtMost(0.88f)); drawLayer.invalidate() })
        row2.addView(smallBtn("Açı ↺") { cfg = cfg.copy(tiltDeg = (cfg.tiltDeg - 3f).coerceAtLeast(-45f)); drawLayer.invalidate() })
        row2.addView(smallBtn("Açı ↻") { cfg = cfg.copy(tiltDeg = (cfg.tiltDeg + 3f).coerceAtMost(45f)); drawLayer.invalidate() })

        val row3 = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        row3.addView(smallBtn("KAYDET") {
            PhysicsPrefs.save(this, cfg)
            ellipseCalibView?.let { runCatching { windowManager?.removeView(it) } }
            ellipseCalibView = null
            appendLog("Çark elipsi kaydedildi")
            statusText.text = "Çark elipsi kaydedildi — Radar'ı açabilirsin"
        })
        row3.addView(smallBtn("İPTAL") {
            ellipseCalibView?.let { runCatching { windowManager?.removeView(it) } }
            ellipseCalibView = null
        })

        bar.addView(row1); bar.addView(row2); bar.addView(row3)
        root.addView(drawLayer); root.addView(bar)

        ellipseCalibView = root
        runCatching { windowManager?.addView(root, fullScreenOverlayParams(touchable = true)) }
    }

    private fun toggleStealthCurtain() {
        isCurtainOn = !isCurtainOn
        if (isCurtainOn) {
            val cv = View(this).apply { setBackgroundColor(Color.parseColor("#E6000000")) }
            curtainView?.let { runCatching { windowManager?.removeView(it) } }
            curtainView = cv
            runCatching { windowManager?.addView(cv, fullScreenOverlayParams(touchable = false)) }
            overlayView?.let { ov ->
                overlayParams?.let { op ->
                    runCatching { windowManager?.removeView(ov); windowManager?.addView(ov, op) }
                }
            }
            curtainBtn.setBackgroundColor(Color.parseColor("#0284C7"))
        } else {
            curtainView?.let { runCatching { windowManager?.removeView(it) } }
            curtainView = null
            curtainBtn.setBackgroundColor(Color.parseColor("#334155"))
        }
    }

    private fun showBlackBoxDialog() {
        closeAllModals()
        val box = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setBackgroundColor(Color.parseColor("#F20F172A"))
            setPadding(28, 30, 28, 28)
        }
        val t = PhysicsHub.telemetry
        val band = UniversalTableScanner.getCachedBandLabel()
        val labN = BiasLabStats.count(this)
        val ev = if (stratCfg.activeTheory == PlayTheory.BACCARAT_BANKER)
            SmartMath.calcBaccaratEv(sessionTotalWagered, stratCfg.baccaratStrategy.isBanker)
        else -sessionTotalWagered / 37.0
        box.addView(TextView(this).apply {
            text = "Kara Kutu & Hesap Raporu (v9_Final_9)"
            setTextColor(Color.parseColor("#38BDF8"))
            textSize = 14.5f
            setTypeface(null, Typeface.BOLD)
            setPadding(0, 0, 0, 8)
        })
        box.addView(TextView(this).apply {
            text = "Mod: ${stratCfg.activeTheory.shortTag} | Şerit: $band | Lab N:$labN | Çevrim: %.2f | EV: %.2f\n".format(
                sessionTotalWagered, ev
            ) + "İkiz: ${t.twin.verdict} | İmza CW:${t.signature.cwCount}/CCW:${t.signature.ccwCount} | R=%.2f".format(t.signature.rayleighR)
            setTextColor(Color.parseColor("#4ADE80"))
            textSize = 10.5f
            setPadding(0, 0, 0, 10)
        })
        val scroll = ScrollView(this).apply {
            layoutParams = LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, 580)
        }
        val logBody = if (blackBoxLogs.isEmpty()) "Henüz kayıt yok." else blackBoxLogs.joinToString("\n")
        scroll.addView(TextView(this).apply {
            text = logBody
            setTextColor(Color.parseColor("#E2E8F0"))
            textSize = 10.5f
        })
        box.addView(scroll)
        // En yeni satırların hemen görünmesi için otomatik en alta kaydır
        scroll.post { scroll.fullScroll(View.FOCUS_DOWN) }

        val row = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        val headerInfo = "Mod: ${stratCfg.activeTheory.shortTag} | Şerit: $band | Lab N:$labN | Çevrim: %.2f | EV: %.2f".format(sessionTotalWagered, ev)
        row.addView(smallBtn("Kopyala") {
            copyTextToClipboard("Kara Kutu v9_Final_9", "$headerInfo\n$logBody")
        })
        row.addView(smallBtn("Temizle") {
            blackBoxLogs.clear()
            recentLogs.clear()
            if (::logText.isInitialized) logText.text = "• Kayıtlar temizlendi"
            closeAllModals()
        })
        row.addView(smallBtn("Kapat") {
            blackBoxView?.let { runCatching { windowManager?.removeView(it) } }
            blackBoxView = null
        })
        box.addView(row)

        val params = WindowManager.LayoutParams(
            (resources.displayMetrics.widthPixels * 0.92f).toInt(),
            WindowManager.LayoutParams.WRAP_CONTENT,
            overlayWindowType(),
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
            PixelFormat.TRANSLUCENT
        ).apply { gravity = Gravity.CENTER }
        blackBoxView = box
        runCatching { windowManager?.addView(box, params) }
    }

    private fun showOverlay() {
        windowManager = getSystemService(WINDOW_SERVICE) as WindowManager

        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setBackgroundColor(Color.parseColor("#E60F172A"))
            setPadding(14, 10, 14, 12)
        }

        val headerRow = LinearLayout(this).apply {
            orientation = LinearLayout.HORIZONTAL
            gravity = Gravity.CENTER_VERTICAL
            setBackgroundColor(Color.parseColor("#FF1E293B"))
            setPadding(8, 8, 8, 8)
        }

        // ■ / ▶ butonunu ☾ ve −/+ tuşlarından uzaklaştırarak yanlışlıkla durdurmayı önle
        miniToggleBtn = TextView(this).apply {
            text = " ▶ "
            setTextColor(Color.WHITE)
            textSize = 13f
            setTypeface(null, Typeface.BOLD)
            setBackgroundColor(Color.parseColor("#16A34A"))
            setPadding(12, 4, 12, 4)
            setOnClickListener { handleHeaderToggleClick() }
        }

        headerTitle = TextView(this).apply {
            text = "≡ v9.9"
            setTextColor(Color.parseColor("#38BDF8"))
            textSize = 11.5f
            setTypeface(null, Typeface.BOLD)
            setPadding(10, 0, 6, 0)
            layoutParams = LinearLayout.LayoutParams(0, LinearLayout.LayoutParams.WRAP_CONTENT, 1f)
        }

        modeSwitchChip = TextView(this).apply {
            val sigOnly = currentPhysicsCfg().signalOnlyMode
            text = if (sigOnly) " SİNYAL " else " OTO "
            setTextColor(Color.WHITE)
            textSize = 10f
            setTypeface(null, Typeface.BOLD)
            setBackgroundColor(Color.parseColor(if (sigOnly) "#7C3AED" else "#0284C7"))
            setPadding(8, 5, 8, 5)
            setOnClickListener {
                val cur = currentPhysicsCfg()
                val next = !cur.signalOnlyMode
                PhysicsPrefs.save(this@RouletteBotService, cur.copy(signalOnlyMode = next))
                text = if (next) " SİNYAL " else " OTO "
                setBackgroundColor(Color.parseColor(if (next) "#7C3AED" else "#0284C7"))
                appendLog(if (next) "SİNYAL Modu (tıklama kapalı)" else "OTO Modu (otomatik bahis)")
            }
            visibility = if (stratCfg.activeTheory == PlayTheory.NORMAL_V5) View.VISIBLE else View.GONE
        }

        curtainBtn = TextView(this).apply {
            text = " ☾ "
            setTextColor(Color.WHITE)
            textSize = 13f
            setBackgroundColor(Color.parseColor("#334155"))
            setPadding(8, 4, 8, 4)
            setOnClickListener { toggleStealthCurtain() }
        }

        collapseBtn = TextView(this).apply {
            text = " − "
            setTextColor(Color.WHITE)
            textSize = 13f
            setTypeface(null, Typeface.BOLD)
            setBackgroundColor(Color.parseColor("#334155"))
            setPadding(10, 4, 10, 4)
            setOnClickListener { setPanelCollapsed(!isCollapsed) }
        }

        headerRow.addView(miniToggleBtn)
        headerRow.addView(headerTitle)
        headerRow.addView(modeSwitchChip)
        headerRow.addView(View(this).apply { layoutParams = LinearLayout.LayoutParams(16, 1) })
        headerRow.addView(curtainBtn)
        headerRow.addView(View(this).apply { layoutParams = LinearLayout.LayoutParams(8, 1) })
        headerRow.addView(collapseBtn)

        var initX = 0; var initY = 0; var touchX = 0f; var touchY = 0f
        headerRow.setOnTouchListener { _, event ->
            val p = overlayParams ?: return@setOnTouchListener false
            when (event.action) {
                MotionEvent.ACTION_DOWN -> { initX = p.x; initY = p.y; touchX = event.rawX; touchY = event.rawY; true }
                MotionEvent.ACTION_MOVE -> {
                    p.x = (initX + (event.rawX - touchX).toInt()).coerceAtLeast(0)
                    p.y = (initY + (event.rawY - touchY).toInt()).coerceAtLeast(0)
                    runCatching { windowManager?.updateViewLayout(overlayView, p) }
                    true
                }
                MotionEvent.ACTION_UP -> { BotPrefs.savePanelPos(this, p.x, p.y); true }
                else -> false
            }
        }

        bodyContainer = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(0, 8, 0, 0)
        }

        statusText = TextView(this).apply {
            text = "v9_Final_9 Hazır — Rulet / Baccarat / Avcı"
            setTextColor(Color.WHITE)
            textSize = 11.5f
        }
        statsText = TextView(this).apply {
            text = "Bal: - | K/Z: 0.00 | EV: 0.00"
            setTextColor(Color.parseColor("#CBD5E1"))
            textSize = 10.5f
            setPadding(0, 3, 0, 4)
        }
        logText = TextView(this).apply {
            text = "• Rulet + Baccarat (Tie korumalı) + Avcı (5dk kara liste) + İzleyen Kilit"
            setTextColor(Color.parseColor("#94A3B8"))
            textSize = 10f
            setPadding(0, 2, 0, 6)
        }

        strategyMenuBtn = Button(this).apply {
            isAllCaps = false
            textSize = 11f
            minHeight = 0
            minimumHeight = 76
            setPadding(8, 6, 8, 6)
            setOnClickListener { showStrategyMenuDialog() }
        }
        updateStrategyUi()

        toggleBtn = Button(this).apply {
            text = "Başlat"
            textSize = 12f
            setOnClickListener { if (isRunning) stopBot("Durdur butonuna basıldı") else startBot() }
        }

        val physicsRow = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        physicsRow.addView(smallBtn("◎ Radar") { toggleWheelRadar() })
        physicsRow.addView(smallBtn("◯ Elips") { stopBot("Elips ayarı"); openEllipseCalibrator() })
        physicsRow.addView(smallBtn("📊 Sapma") { showBiasLabDialog() })
        physicsRow.addView(smallBtn("Kara Kutu") { showBlackBoxDialog() })

        val scanRow = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        scanRow.addView(smallBtn("Oto Kalibre") { stopBot("Oto kalibre"); runAutoCalibration() })
        scanRow.addView(smallBtn("2 Nokta 1-36") { stopBot("2 Nokta kalibre"); startTwoPointCalibration() })
        scanRow.addView(smallBtn("Noktalar") { showCalibrationPreview() })

        val quickRow = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        quickRow.addView(smallBtn("Bakiye") { stopBot("Bakiye kalibre"); startManualSteps(listOf("BAL_CENTER" to "Bakiye sayısının ortasına dokun")) })
        quickRow.addView(smallBtn("Çoklu Fiş") {
            stopBot("Çoklu fiş kalibre")
            startMultiChipCalibration()
        })
        quickRow.addView(smallBtn("Düzine Seç") {
            stopBot("Düzine kalibre")
            startManualSteps(
                listOf(
                    "DOZEN" to "1. Düzine (PRIMUL 12 / 1st 12) ortasına dokun",
                    "DOZEN_2" to "2. Düzine (AL 2-LEA 12 / 2nd 12) ortasına dokun",
                    "DOZEN_3" to "3. Düzine (AL 3-LEA 12 / 3rd 12) ortasına dokun"
                )
            )
        })
        quickRow.addView(smallBtn("Sıfırla") {
            stopBot("Oturum sıfırlandı")
            StrategyEngine.resetSession(0.0)
            PhysicsHub.resetAll()
            dozenStep = 0
            resetProgressionState()
            resetSessionStats(0.0)
            sawBettingCloseSinceBet = false
            sawActiveBetOnTable = false
            lastPlacedTotalBet = 0.0
            consecutiveMissedBets = 0
            isExternalPendingBet = false
            consecutiveRejectedBets = 0
            pendingSuspiciousBal = null
            lastAcceptedBalance = 0.0
            virtualBalance = 500.0; lastKnownBalance = 0.0
            hasPendingBet = false; chipSelectedOnCurrentTable = false
            tableCooldownMap.clear(); recentLogs.clear()
            statsText.text = "Bal: - | K/Z: 0.00 | EV: 0.00"
            statusText.text = "Oturum, seri ve EV sayaçları sıfırlandı"
            updateHeaderSummary()
        })

        bodyContainer.addView(statusText)
        bodyContainer.addView(statsText)
        bodyContainer.addView(logText)
        bodyContainer.addView(strategyMenuBtn)
        bodyContainer.addView(toggleBtn)
        bodyContainer.addView(physicsRow)
        bodyContainer.addView(scanRow)
        bodyContainer.addView(quickRow)

        root.addView(headerRow)
        root.addView(bodyContainer)
        overlayView = root

        val savedPos = BotPrefs.getPanelPos(this)
        overlayParams = WindowManager.LayoutParams(
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.WRAP_CONTENT,
            overlayWindowType(),
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
            PixelFormat.TRANSLUCENT
        ).apply {
            gravity = Gravity.TOP or Gravity.START
            x = savedPos.first; y = savedPos.second
        }
        windowManager?.addView(overlayView, overlayParams)
        updateHeaderSummary()
    }

    private fun smallBtn(label: String, onClick: () -> Unit): Button = Button(this).apply {
        isAllCaps = false
        text = label
        textSize = 9.5f
        setPadding(4, 4, 4, 4)
        minHeight = 0
        minimumHeight = 70
        layoutParams = LinearLayout.LayoutParams(0, LinearLayout.LayoutParams.WRAP_CONTENT, 1f)
        setOnClickListener { onClick() }
    }

    private fun updateHeaderSummary() {
        val eff = activeEffectiveTheory()
        val tag = when {
            stratCfg.activeTheory == PlayTheory.OBSERVER_LAB -> "GÖZLEM N:${BiasLabStats.count(this)}"
            stratCfg.activeTheory == PlayTheory.MIXED_SMART -> "KRŞ→${eff.shortTag} ${currentMultiplier}x"
            isCustomStrategyMode() && eff.isTwoDozen -> "${eff.shortTag} T${dozenStep + 1}/9 ${currentMultiplier}x"
            stratCfg.activeTheory == PlayTheory.BACCARAT_BANKER -> "${stratCfg.baccaratStrategy.shortTag} ${currentMultiplier}x T:$bacTieCount"
            isCustomStrategyMode() -> "${eff.shortTag} ${currentMultiplier}x"
            PhysicsHub.isCaptureRunning -> "60FPS"
            else -> "v9.9"
        }
        headerTitle.text = if (isCollapsed) {
            val balStr = if (lastKnownBalance > 0.0) "%.2f".format(lastKnownBalance) else "-"
            "≡ $tag | $balStr"
        } else {
            "≡ $tag • ${currentSettings().profileId}"
        }
        if (::miniToggleBtn.isInitialized) {
            if (isRunning && lastStopConfirmArmedAt > 0L && System.currentTimeMillis() - lastStopConfirmArmedAt <= 2500L) {
                miniToggleBtn.text = " ! "
                miniToggleBtn.setBackgroundColor(Color.parseColor("#D97706"))
            } else {
                miniToggleBtn.text = if (isRunning) " ■ " else " ▶ "
                miniToggleBtn.setBackgroundColor(Color.parseColor(if (isRunning) "#DC2626" else "#16A34A"))
            }
        }
    }

    private fun updateStatsUi(currentBal: Double) {
        lastKnownBalance = currentBal
        if (currentBal > 0.0) updateDrawdown(currentBal)
        val net = if (sessionStartBalance > 0.0) currentBal - sessionStartBalance else 0.0
        val sign = if (net >= 0.0) "+" else ""
        val isBac = stratCfg.activeTheory == PlayTheory.BACCARAT_BANKER
        val ev = if (isBac) SmartMath.calcBaccaratEv(sessionTotalWagered, stratCfg.baccaratStrategy.isBanker)
            else -sessionTotalWagered / 37.0
        val eff = activeEffectiveTheory()

        statsText.text = when {
            isBac ->
                "Bal:%.2f | K/Z:%s%.2f | EV:%.2f | %s %dx (T:%d)".format(
                    currentBal, sign, net, ev, stratCfg.baccaratStrategy.shortTag, currentMultiplier, bacTieCount
                )
            stratCfg.activeTheory == PlayTheory.OBSERVER_LAB ->
                "Gözlem N:%d | Bal:%.2f | %s".format(BiasLabStats.count(this), currentBal, BiasLabStats.buildReport(this).hotPocketText)
            isCustomStrategyMode() && eff.isTwoDozen -> {
                val pair = currentDozenPair()
                "Bal:%.2f | K/Z:%s%.2f | EV:%.2f | %s %dx (%s+%s)".format(
                    currentBal, sign, net, ev, eff.shortTag, currentMultiplier, dozenLabel(pair.first), dozenLabel(pair.second)
                )
            }
            isCustomStrategyMode() ->
                "Bal:%.2f | K/Z:%s%.2f | EV:%.2f | %s %dx (Seri:%d)".format(
                    currentBal, sign, net, ev, eff.shortTag, currentMultiplier, sessionSpins
                )
            else -> {
                val t = PhysicsHub.telemetry
                "Bal:%.2f | K/Z:%s%.2f | R:%.2f | %s".format(
                    currentBal, sign, net, t.signature.rayleighR, StrategyEngine.liveState.activeBrainTag
                )
            }
        }
        statsText.setTextColor(
            when {
                net > 0.001 -> Color.parseColor("#4ADE80")
                net < -0.001 -> Color.parseColor("#F87171")
                else -> Color.parseColor("#CBD5E1")
            }
        )
        updateHeaderSummary()
    }

    private fun showCalibrationPreview() {
        val s = currentSettings()
        val pts = BotPrefs.getAllSavedPoints(this, s.profileId).toMutableMap()
        for (bk in listOf("BAC_BANKER", "BAC_PLAYER", "BAC_CHIP")) {
            if (BotPrefs.hasPoint(this, s.profileId, bk)) {
                pts[bk] = BotPrefs.getPoint(this, s.profileId, bk, 0f, 0f)
            }
        }
        UniversalTableScanner.getSavedPariuPoint(this, s.profileId)?.let { pts["PARIU_CENTER"] = it }
        if (pts.isEmpty()) {
            statusText.text = "Kayıtlı nokta yok — Oto Kalibre veya Düzine Seç yap"
            return
        }
        previewView?.let { runCatching { windowManager?.removeView(it) } }

        val markerView = object : View(this) {
            private val dotPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply { style = Paint.Style.FILL }
            private val ringPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply { style = Paint.Style.STROKE; strokeWidth = 4f; color = Color.WHITE }
            private val txtPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply { color = Color.WHITE; textSize = 22f; typeface = Typeface.DEFAULT_BOLD }
            private val bgPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply { color = Color.parseColor("#CC0F172A") }
            private val loc = IntArray(2)

            override fun onDraw(canvas: Canvas) {
                super.onDraw(canvas)
                getLocationOnScreen(loc)
                for ((key, pt) in pts) {
                    if (key == "EVEN") continue
                    val dx = pt.x - loc[0]; val dy = pt.y - loc[1]
                    dotPaint.color = when (key) {
                        "BAL_CENTER" -> Color.parseColor("#22C55E")
                        "PARIU_CENTER" -> Color.parseColor("#10B981")
                        "chip05" -> Color.parseColor("#F59E0B")
                        "DOZEN", "DOZEN_2", "DOZEN_3" -> Color.parseColor("#A855F7")
                        "RED" -> Color.parseColor("#EF4444")
                        "BLACK" -> Color.parseColor("#64748B")
                        "ZERO" -> Color.parseColor("#16A34A")
                        "BAC_BANKER" -> Color.parseColor("#DC2626")
                        "BAC_PLAYER" -> Color.parseColor("#2563EB")
                        "BAC_CHIP" -> Color.parseColor("#F59E0B")
                        else -> Color.parseColor("#38BDF8")
                    }
                    canvas.drawCircle(dx, dy, 13f, dotPaint)
                    canvas.drawCircle(dx, dy, 13f, ringPaint)
                    val label = displayPointLabel(key)
                    val tw = txtPaint.measureText(label)
                    val rx = (dx - tw / 2f - 6f).coerceAtLeast(4f)
                    val ry = (dy - 22f).coerceAtLeast(28f)
                    canvas.drawRoundRect(rx, ry - 22f, rx + tw + 12f, ry + 6f, 6f, 6f, bgPaint)
                    canvas.drawText(label, rx + 6f, ry, txtPaint)
                }
            }
        }
        previewView = markerView
        runCatching { windowManager?.addView(markerView, fullScreenOverlayParams(touchable = false)) }
        scope.launch {
            delay(3800L)
            previewView?.let { runCatching { windowManager?.removeView(it) } }
            previewView = null
        }
    }

    private fun startTwoPointCalibration() {
        val s = currentSettings()
        var pt1: PointF? = null
        statusText.text = "1/2: '1' kutusunun ortasına dokun"
        val container = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.BOTTOM or Gravity.CENTER_HORIZONTAL
            setBackgroundColor(Color.parseColor("#2400E5FF"))
            setPadding(0, 0, 0, 110)
        }
        val hintTxt = TextView(this).apply {
            text = "1/2: '1' KUTUSUNUN ORTASINA DOKUN"
            setTextColor(Color.WHITE); setBackgroundColor(Color.parseColor("#EE0F172A"))
            textSize = 14f; setTypeface(null, Typeface.BOLD); setPadding(28, 18, 28, 18)
        }
        container.addView(hintTxt)
        container.addView(Button(this).apply {
            text = "İptal"; setOnClickListener {
                calibView?.let { runCatching { windowManager?.removeView(it) } }; calibView = null
            }
        })
        container.setOnTouchListener { _, ev ->
            if (ev.action == MotionEvent.ACTION_DOWN) {
                if (pt1 == null) {
                    pt1 = PointF(ev.rawX, ev.rawY)
                    hintTxt.text = "2/2: '36' KUTUSUNUN ORTASINA DOKUN"
                } else {
                    BotPrefs.saveTwoPointGrid(this, s.profileId, pt1!!, PointF(ev.rawX, ev.rawY), resources.displayMetrics.widthPixels.toFloat())
                    val cw = (ev.rawX - pt1!!.x) / 2f
                    val ch = (ev.rawY - pt1!!.y) / 11f
                    if (cw > 20f && ch > 20f) {
                        val gridLeft = pt1!!.x - 0.5f * cw
                        val dozenX = gridLeft - 0.40f * cw
                        BotPrefs.savePoint(this, s.profileId, "DOZEN", dozenX, pt1!!.y + 1.5f * ch)
                        BotPrefs.savePoint(this, s.profileId, "DOZEN_2", dozenX, pt1!!.y + 5.5f * ch)
                        BotPrefs.savePoint(this, s.profileId, "DOZEN_3", dozenX, pt1!!.y + 9.5f * ch)
                    }
                    calibView?.let { runCatching { windowManager?.removeView(it) } }; calibView = null
                    appendLog("2 Nokta 1-36 + dikey düzineler kaydedildi")
                    showCalibrationPreview()
                }
                true
            } else false
        }
        calibView?.let { runCatching { windowManager?.removeView(it) } }
        calibView = container
        windowManager?.addView(container, fullScreenOverlayParams(touchable = true))
    }

    private fun startMultiChipCalibration() {
        chipCalibMode = true
        val steps = multiChipDenoms.map { d ->
            "CHIP_$d" to "Fiş değerine dokun: %.2f lei (yoksa Atla)".format(d)
        }
        startManualSteps(steps, allowSkip = true)
    }

    private suspend fun performSilentAutoCalibrate(s: BotSettings, showMarkers: Boolean = true): UniversalTableScanner.ScanReport? {
        val bmp = captureFullScreen(hidePanel = true) ?: return null
        return try {
            val isBac = stratCfg.activeTheory == PlayTheory.BACCARAT_BANKER ||
                UniversalTableScanner.looksLikeBaccaratScreen(bmp, recognizer)
            val report = if (isBac) {
                UniversalTableScanner.scanBaccaratAndSave(this@RouletteBotService, bmp, recognizer, s)
            } else {
                UniversalTableScanner.scanAndSave(this@RouletteBotService, bmp, recognizer, s)
            }
            statusText.text = report.summary
            appendLog(report.summary)
            report.detectedBalance?.let {
                lastAcceptedBalance = it
                pendingSuspiciousBal = null
                updateStatsUi(it)
            }
            if (showMarkers && report.foundCount > 0) showCalibrationPreview()
            report
        } finally {
            if (!bmp.isRecycled) bmp.recycle()
        }
    }

    private fun runAutoCalibration() {
        val s = currentSettings()
        statusText.text = "Akıllı masa taraması yapılıyor..."
        scope.launch { performSilentAutoCalibrate(s, showMarkers = true) }
    }

    private fun requiredKeysForActiveMode(s: BotSettings): List<String> {
        if (stratCfg.activeTheory == PlayTheory.OBSERVER_LAB || stratCfg.activeTheory == PlayTheory.BACCARAT_BANKER) return emptyList()
        val modes = if (stratCfg.activeTheory == PlayTheory.MIXED_SMART) stratCfg.mixedPool else setOf(stratCfg.activeTheory)
        val req = mutableSetOf("BAL_CENTER")
        for (m in modes) {
            if (m.isTwoDozen || m == PlayTheory.PAROLI_1D_2STEP) {
                req.addAll(listOf("DOZEN", "DOZEN_2", "DOZEN_3"))
            }
            if (m == PlayTheory.RB_MARTINGALE_2X || m == PlayTheory.PAROLI_RB_3STEP || m == PlayTheory.BOLD_PLAY_RB ||
                m == PlayTheory.OSCARS_GRIND_RB || m == PlayTheory.SEQ_1324_RB) {
                req.addAll(listOf("RED", "BLACK"))
            }
        }
        if (stratCfg.tapChipInCustomMode) req.add("chip05")
        return req.filter { !BotPrefs.hasPoint(this, s.profileId, it) }
    }

    private fun startManualSteps(steps: List<Pair<String, String>>, allowSkip: Boolean = false) {
        val s = currentSettings()
        activeManualSteps = steps; calibIndex = 0
        val container = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.BOTTOM or Gravity.CENTER_HORIZONTAL
            setBackgroundColor(Color.parseColor("#2600E5FF"))
            setPadding(0, 0, 0, 110)
        }
        val hintTxt = TextView(this).apply {
            text = steps[0].second; setTextColor(Color.WHITE)
            setBackgroundColor(Color.parseColor("#EE0F172A"))
            textSize = 14f; setTypeface(null, Typeface.BOLD); setPadding(28, 18, 28, 18)
        }
        container.addView(hintTxt)
        val btnBar = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        if (allowSkip) {
            btnBar.addView(Button(this).apply {
                text = "Atla"
                setOnClickListener {
                    calibIndex++
                    if (calibIndex >= activeManualSteps.size) {
                        calibView?.let { runCatching { windowManager?.removeView(it) } }; calibView = null
                        chipCalibMode = false
                        val c = BotPrefs.getSavedChipDenoms(this@RouletteBotService, s.profileId).size
                        appendLog("Çoklu fiş kalibrasyonu tamamlandı ($c fiş)")
                    } else {
                        hintTxt.text = activeManualSteps[calibIndex].second
                    }
                }
            })
        }
        btnBar.addView(Button(this).apply {
            text = "İptal"; setOnClickListener {
                calibView?.let { runCatching { windowManager?.removeView(it) } }; calibView = null
                chipCalibMode = false
            }
        })
        container.addView(btnBar)
        container.setOnTouchListener { _, ev ->
            if (ev.action == MotionEvent.ACTION_DOWN) {
                val key = activeManualSteps[calibIndex].first
                if (chipCalibMode && key.startsWith("CHIP_")) {
                    val denom = key.removePrefix("CHIP_").toDoubleOrNull() ?: s.baseChipValue
                    BotPrefs.saveChipDenom(this, s.profileId, denom, ev.rawX, ev.rawY)
                    if (abs(denom - stratCfg.effectiveUnit(s)) < 0.05 || denom == 0.5) {
                        BotPrefs.savePoint(this, s.profileId, "chip05", ev.rawX, ev.rawY)
                    }
                } else {
                    BotPrefs.savePoint(this, s.profileId, key, ev.rawX, ev.rawY)
                    if (key == "RED") BotPrefs.savePoint(this, s.profileId, "EVEN", ev.rawX, ev.rawY)
                    if (key == "chip05") BotPrefs.saveChipDenom(this, s.profileId, stratCfg.effectiveUnit(s), ev.rawX, ev.rawY)
                }
                calibIndex++
                if (calibIndex >= activeManualSteps.size) {
                    calibView?.let { runCatching { windowManager?.removeView(it) } }; calibView = null
                    val msg = if (chipCalibMode) "Çoklu fiş kaydedildi (${BotPrefs.getSavedChipDenoms(this, s.profileId).size} adet)"
                    else "Manuel nokta kaydedildi: ${displayPointLabel(key)}"
                    chipCalibMode = false
                    appendLog(msg)
                    showCalibrationPreview()
                } else {
                    hintTxt.text = activeManualSteps[calibIndex].second
                }
                true
            } else false
        }
        calibView?.let { runCatching { windowManager?.removeView(it) } }
        calibView = container
        windowManager?.addView(container, fullScreenOverlayParams(touchable = true))
    }

    private fun startBot() {
        val s = currentSettings()
        closeAllModals()
        if (isCustomStrategyMode()) {
            closeWheelRadarIfOpen()
            setPanelCollapsed(true)
            dockOverlayToSafeTop()
            runningSubTheory = initialSubTheoryFor(stratCfg)
            mixedPoolIndex = 0
            resetProgressionState()
        }
        isRunning = true
        lastStopConfirmArmedAt = 0L
        toggleBtn.text = "Durdur"
        hasPendingBet = false
        isExternalPendingBet = false
        sawBettingCloseSinceBet = false
        sawActiveBetOnTable = false
        lastPlacedTotalBet = 0.0
        consecutiveMissedBets = 0
        consecutiveRejectedBets = 0
        pendingSuspiciousBal = null
        lastAcceptedBalance = 0.0
        betPlacedAtMs = 0L
        chipSelectedOnCurrentTable = false
        updateKeepScreenOn(true)
        updateHeaderSummary()
        val modeLabel = when {
            stratCfg.activeTheory == PlayTheory.NORMAL_V5 -> if (currentPhysicsCfg().signalOnlyMode) "v5 SİNYAL" else "v5 OTO"
            stratCfg.activeTheory == PlayTheory.MIXED_SMART -> "KARIŞIK (${runningSubTheory.shortTag})"
            else -> stratCfg.activeTheory.title
        }
        appendLog("Başladı ($modeLabel)")

        bacAutoCalibTried = false
        botJob = scope.launch {
            when {
                stratCfg.activeTheory == PlayTheory.BACCARAT_BANKER -> runBaccaratLoop()
                stratCfg.activeTheory == PlayTheory.SMART_HUNTER -> runSmartHunterLoop()
                s.dryRunMode -> runDryRunLoop()
                else -> runTablePhysicsAndBrainLoop()
            }
        }
    }

    private fun stopBot(reason: String? = null) {
        val wasRunning = isRunning
        isRunning = false
        lastStopConfirmArmedAt = 0L
        botJob?.cancel()
        updateKeepScreenOn(false)
        if (::toggleBtn.isInitialized) toggleBtn.text = "Başlat"
        if (reason != null && ::statusText.isInitialized) {
            statusText.text = "Durdu: $reason"
            appendLog("Durdu: $reason")
            val isManual = reason.contains("Durdur butonuna") || reason.contains("Üst ■") || reason.contains("kalibre") || reason.contains("ayarı") || reason.contains("sıfırlandı")
            if (wasRunning && !isManual) vibrateShort(260L)
        }
        updateHeaderSummary()
    }

    private fun checkStopWinLoss(safeBal: Double): String? {
        if (sessionStartBalance <= 0.0) return null
        val net = safeBal - sessionStartBalance
        val peakNet = sessionPeakBalance - sessionStartBalance
        val effectiveStopWin = if (stratCfg.stopWinLei > 0.0) stratCfg.stopWinLei
        else if (activeEffectiveTheory() == PlayTheory.BOLD_PLAY_RB) 25.0
        else 0.0
        if (effectiveStopWin > 0.0 && net + 0.001 >= effectiveStopWin) {
            return "Kâr Al hedefine ulaşıldı (+%.2f lei)".format(net)
        }
        if (stratCfg.stopLossLei > 0.0 && net <= -stratCfg.stopLossLei + 0.001) {
            return "Zarar Durdur sınırına ulaşıldı (%.2f lei)".format(net)
        }
        // İzleyen Kâr Kilidi (Trailing Stop-Win)
        if (stratCfg.trailingActivateLei > 0.0 &&
            stratCfg.trailingLockLei >= 0.0 &&
            stratCfg.trailingLockLei < stratCfg.trailingActivateLei &&
            peakNet + 0.001 >= stratCfg.trailingActivateLei &&
            net <= stratCfg.trailingLockLei + 0.001
        ) {
            return "İzleyen Kâr Kilidi (+%.2f lei | Zirve: +%.2f)".format(net, peakNet)
        }
        return null
    }

    private fun checkBaccaratStopWinLoss(safeBal: Double): String? {
        if (sessionStartBalance <= 0.0) return null
        val net = safeBal - sessionStartBalance
        val peakNet = sessionPeakBalance - sessionStartBalance
        if (stratCfg.baccaratStopWinLei > 0.0 && net + 0.001 >= stratCfg.baccaratStopWinLei) {
            return "Baccarat Kâr Hedefi (+%.2f lei)".format(net)
        }
        if (stratCfg.baccaratStopLossLei > 0.0 && net <= -stratCfg.baccaratStopLossLei + 0.001) {
            return "Baccarat Zarar Durdur (%.2f lei)".format(net)
        }
        val bacTrailCeiling = if (stratCfg.baccaratStopWinLei > 0.0) stratCfg.baccaratStopWinLei else 999.0
        if (stratCfg.trailingActivateLei > 0.0 &&
            stratCfg.trailingActivateLei < bacTrailCeiling &&
            stratCfg.trailingLockLei >= 0.0 &&
            stratCfg.trailingLockLei < stratCfg.trailingActivateLei &&
            peakNet + 0.001 >= stratCfg.trailingActivateLei &&
            net <= stratCfg.trailingLockLei + 0.001
        ) {
            return "Baccarat İzleyen Kâr Kilidi (+%.2f lei | Zirve: +%.2f)".format(net, peakNet)
        }
        return null
    }

    private fun checkOverbetBrake(plannedStake: Double, safeBal: Double, eff: PlayTheory): String? {
        if (!stratCfg.overbetBrakeEnabled || eff == PlayTheory.BOLD_PLAY_RB) return null
        if (stratCfg.maxBetBrakeLei > 0.0 && plannedStake > stratCfg.maxBetBrakeLei + 0.001) {
            return "Acil Fren: Bahis (%.2f) tavanı (%.2f) aştı".format(plannedStake, stratCfg.maxBetBrakeLei)
        }
        val ratio = if (eff == PlayTheory.BACCARAT_BANKER) 0.50 else 0.45
        if (safeBal > 0.0 && plannedStake > safeBal * ratio + 0.001) {
            return "Acil Fren: Bahis (%.2f) kasa sınırını (%%%.0f) aştı".format(plannedStake, ratio * 100.0)
        }
        return null
    }

    // =========================================================================
    // DRY-RUN SİMÜLASYONU (Tüm 12 mod desteklenir!)
    // =========================================================================

    // =========================================================================
    // v9.0 AKILLI AVCI (HUNTER) MOTORU (Lobi Tarama + Oda Doğrulama + Çıkış)
    // =========================================================================
    private data class LobbyNumElem(val value: Int, val cx: Float, val cy: Float, val top: Int, val bottom: Int)

    private enum class HunterBetTarget(val label: String) {
        RED("Kırmızı"), BLACK("Siyah"),
        ODD("Tek (IMPAR)"), EVEN("Çift (PAR)"),
        LOW_1_18("1-18"), HIGH_19_36("19-36")
    }

    private fun hunterTwoXUnits(stepIdx: Int, maxSteps: Int): Int {
        val cappedIdx = stepIdx.coerceIn(0, (maxSteps - 1).coerceAtLeast(0))
        return 1 shl cappedIdx.coerceAtMost(8)
    }

    private fun hunterRequiredBankroll(unit: Double, steps: Int): Double {
        val safeSteps = steps.coerceIn(1, 9)
        var sum = 0.0
        for (i in 0 until safeSteps) sum += unit * (1 shl i)
        return sum
    }

    private fun isHunterWin(num: Int, t: HunterBetTarget): Boolean {
        if (num == 0) return false
        return when (t) {
            HunterBetTarget.RED -> RouletteMath.isRed(num)
            HunterBetTarget.BLACK -> !RouletteMath.isRed(num)
            HunterBetTarget.ODD -> num % 2 == 1
            HunterBetTarget.EVEN -> num % 2 == 0
            HunterBetTarget.LOW_1_18 -> num in 1..18
            HunterBetTarget.HIGH_19_36 -> num in 19..36
        }
    }

    private fun findBestHunterStreak(nums: List<Int>, threshold: Int): Pair<HunterBetTarget, Int>? {
        if (nums.size < threshold) return null
        var best: Pair<HunterBetTarget, Int>? = null
        for (t in HunterBetTarget.values()) {
            var miss = 0
            for (n in nums) {
                if (!isHunterWin(n, t)) miss++ else break
            }
            if (miss >= threshold && (best == null || miss > best.second)) {
                best = t to miss
            }
        }
        return best
    }

    private fun hunterBetCoords(t: HunterBetTarget, sw: Float, sh: Float): PointF = when (t) {
        HunterBetTarget.LOW_1_18 -> PointF(sw * 0.15f, sh * 0.27f)
        HunterBetTarget.EVEN -> PointF(sw * 0.15f, sh * 0.35f)
        HunterBetTarget.RED -> PointF(sw * 0.15f, sh * 0.43f)
        HunterBetTarget.BLACK -> PointF(sw * 0.15f, sh * 0.51f)
        HunterBetTarget.ODD -> PointF(sw * 0.15f, sh * 0.59f)
        HunterBetTarget.HIGH_19_36 -> PointF(sw * 0.15f, sh * 0.67f)
    }

    private suspend fun performHunterSwipe(down: Boolean, sw: Float, sh: Float) {
        val x = sw * 0.50f + if (stratCfg.hunterGhostMode) Random.nextInt(-25, 26) else 0
        val sy = if (down) sh * 0.76f else sh * 0.28f
        val ey = if (down) sh * 0.28f else sh * 0.76f
        val path = Path().apply { moveTo(x, sy); lineTo(x, ey) }
        val gesture = GestureDescription.Builder()
            .addStroke(GestureDescription.StrokeDescription(path, 0, 480L))
            .build()
        dispatchGesture(gesture, null, null)
        delay(1200L)
    }

    private fun normalizeHunterRoomKey(raw: String): String {
        val up = UniversalTableScanner.normalizeAsciiUpper(raw)
        val beforeDot = up.substringBefore("•").substringBefore(" - ").substringBefore(" LEI").substringBefore(" RON")
        val cleaned = beforeDot.replace(Regex("[^A-Z0-9 ]"), " ").replace(Regex("\\s+"), " ").trim()
        return cleaned.take(22)
    }

    private fun hunterBlacklistMs(): Long = (stratCfg.hunterBlacklistSec.coerceIn(60, 1800)) * 1000L

    private fun isHunterOnCooldown(cardKey: String, nowMs: Long, stripKey: String = ""): Boolean {
        val ttlMs = hunterBlacklistMs()
        if (stripKey.length >= 5) {
            val sTs = stripCooldownMap[stripKey]
            if (sTs != null && nowMs - sTs < ttlMs) return true
        }
        if (cardKey.isBlank()) return false
        val exact = tableCooldownMap[cardKey]
        if (exact != null && nowMs - exact < ttlMs) return true
        // Kısmi eşleşme (örn. lobide "32ROSU SPEED" vs oda başlığında "32ROSU SPEED ROULETTE")
        if (cardKey.length >= 6) {
            for ((k, ts) in tableCooldownMap) {
                if (nowMs - ts >= ttlMs || k.length < 6) continue
                if (k.contains(cardKey) || cardKey.contains(k)) return true
            }
        }
        return false
    }

    private fun findLobbyCardName(
        vt: Text,
        colMinX: Float,
        colMaxX: Float,
        stripBottom: Float,
        sh: Float
    ): String {
        val ignoreWords = setOf("LIVE", "EXCLUSIV", "NOU", "HOT", "TOP", "VIP", "NEW")
        val candidates = mutableListOf<Pair<Float, String>>()
        for (b in vt.textBlocks) for (l in b.lines) {
            val box = l.boundingBox ?: continue
            val cx = box.exactCenterX()
            if (cx < colMinX || cx > colMaxX) continue
            val dy = box.top - stripBottom
            if (dy < -sh * 0.01f || dy > sh * 0.13f) continue
            val up = UniversalTableScanner.normalizeAsciiUpper(l.text).trim()
            if (up.isEmpty()) continue
            if (up in ignoreWords) continue
            if (up.contains("RON") || up.contains("LEI") || up.matches(Regex("""^[0-9.,\s-]+$"""))) continue
            val key = normalizeHunterRoomKey(up)
            if (key.length >= 4) {
                candidates.add(abs(dy) to key)
            }
        }
        return candidates.minByOrNull { it.first }?.second ?: ""
    }

    private suspend fun performHunterRoomExit(sw: Float, sh: Float, reason: String) {
        val now = System.currentTimeMillis()
        if (now - hunterLastExitMs < 900L) {
            delay(900L)
        }
        hunterLastExitMs = System.currentTimeMillis()
        hunterExitAttempts++
        appendLog("Avcı çıkış ($hunterExitAttempts): $reason")

        // Adım 1: Sağ üst X / çıkış ikonuna dokun (BACK basma, yoksa açılan pop-up'ı kapatır!)
        val topX = sw * 0.925f
        val topY = sh * 0.078f
        performSafeTap(topX, topY, stratCfg.hunterGhostMode, holdMs = 110L)
        delay(1450L)

        // Adım 2: "Așteaptă puțin!" / "Părăsește jocul" açıldıysa doğrudan alt butona bas
        var popupHandled = false
        val bmp = captureFullScreen(hidePanel = false)
        if (bmp != null) {
            val vt = try { recognizeText(bmp) } finally { if (!bmp.isRecycled) bmp.recycle() }
            if (vt != null) {
                val up = UniversalTableScanner.normalizeAsciiUpper(vt.text)
                if (up.contains("PARASESTE") || up.contains("ASTEAPTA") || up.contains("CONTINUA") || up.contains("LEAVE")) {
                    val btnBox = vt.textBlocks.flatMap { it.lines }.firstOrNull { line ->
                        val u = UniversalTableScanner.normalizeAsciiUpper(line.text)
                        val b = line.boundingBox
                        b != null && b.top > sh * 0.75f && (u.contains("PARASESTE") || u.contains("JOCUL") || u.contains("LEAVE"))
                    }?.boundingBox
                    val bx = btnBox?.exactCenterX() ?: (sw * 0.50f)
                    val by = btnBox?.exactCenterY() ?: (sh * 0.895f)
                    performSafeTap(bx, by, stratCfg.hunterGhostMode, holdMs = 120L)
                    popupHandled = true
                    delay(1800L)
                }
            }
        }

        // Adım 3: Pop-up hiç açılmadıysa o zaman BACK dene
        if (!popupHandled) {
            performGlobalAction(GLOBAL_ACTION_BACK)
            delay(1100L)
        }

        val exitNow = System.currentTimeMillis()
        if (lastHunterCardKey.isNotEmpty()) {
            tableCooldownMap[lastHunterCardKey] = exitNow
        }
        val roomNorm = normalizeHunterRoomKey(lastHunterRoomSignature)
        if (roomNorm.length >= 4 && roomNorm != "ROOM") {
            tableCooldownMap[roomNorm] = exitNow
        }
        if (lastHunterStripKey.length >= 5) {
            stripCooldownMap[lastHunterStripKey] = exitNow
        }
        hunterMustScrollAfterExit = stratCfg.hunterForcedScrollAfterExit
        hunterRoomChipPicked = false
        chipSelectedOnCurrentTable = false
        lastHunterRoomSignature = ""
        lastHunterStripKey = ""
    }

    private suspend fun selectLowestChipOnRoomEntry(sw: Float, sh: Float, s: BotSettings): Pair<Boolean, Double?> {
        val bmp = captureFullScreen(hidePanel = true) ?: return false to null
        return try {
            val balRead = readBalanceAndState(s)
            val lowest = UniversalTableScanner.findLowestChipButton(
                fullBmp = bmp,
                recognizer = recognizer,
                w = sw,
                h = sh,
                maxBalance = balRead.balance
            )
            if (lowest != null) {
                hunterRoomChipValue = lowest.value
                BotPrefs.savePoint(this, s.profileId, "chip05", lowest.pt.x, lowest.pt.y)
                BotPrefs.saveChipDenom(this, s.profileId, lowest.value, lowest.pt.x, lowest.pt.y)
                val ok = performSafeTap(lowest.pt.x, lowest.pt.y, stratCfg.hunterGhostMode, holdMs = 95L)
                if (ok) {
                    chipSelectedOnCurrentTable = true
                    appendLog("Avcı: Oda min fişi -> %.2f lei".format(lowest.value))
                    delay(350L)
                    return true to balRead.balance
                }
            }
            if (BotPrefs.hasPoint(this, s.profileId, "chip05")) {
                val pt = BotPrefs.getPoint(this, s.profileId, "chip05", sw * 0.90f, sh * 0.50f)
                performSafeTap(pt.x, pt.y, stratCfg.hunterGhostMode, holdMs = 95L)
                chipSelectedOnCurrentTable = true
                delay(350L)
                return true to balRead.balance
            }
            false to balRead.balance
        } finally {
            if (!bmp.isRecycled) bmp.recycle()
        }
    }

    private suspend fun runSmartHunterLoop() {
        val sw = resources.displayMetrics.widthPixels.toFloat()
        val sh = resources.displayMetrics.heightPixels.toFloat()
        val numRegex = Regex("""\b([0-9]|[12][0-9]|3[0-6])\b""")
        var scrollDown = true
        var scrollCount = 0
        var loadingWaitCount = 0

        appendLog("Akıllı Avcı (Seçenek A: 2x Dış, Eşik:${stratCfg.hunterRoomThreshold}, Tavan:${stratCfg.hunterMaxSteps})")
        while (scope.isActive && isRunning) {
            val s = currentSettings()
            val bmp = captureFullScreen(hidePanel = false)
            if (bmp == null) { delay(1800L); continue }
            val vt = try { recognizeText(bmp) } finally { if (!bmp.isRecycled) bmp.recycle() }
            if (vt == null) { delay(1500L); continue }

            val fullUp = UniversalTableScanner.normalizeAsciiUpper(vt.text)

            // 1) ÖNCE Çıkış pop-up'ı ("Așteaptă puțin!" / "Părăsește jocul") kontrol et!
            if (fullUp.contains("PARASESTE") || fullUp.contains("ASTEAPTA PUTIN") || fullUp.contains("CONTINUA SA JOCI") || fullUp.contains("LEAVE")) {
                loadingWaitCount = 0
                appendLog("Avcı: Çıkış pop-up'ı -> Părăsește jocul basılıyor")
                val btnBox = vt.textBlocks.flatMap { it.lines }.firstOrNull { line ->
                    val u = UniversalTableScanner.normalizeAsciiUpper(line.text)
                    val b = line.boundingBox
                    b != null && b.top > sh * 0.75f && (u.contains("PARASESTE") || u.contains("JOCUL") || u.contains("LEAVE"))
                }?.boundingBox
                val tx = btnBox?.exactCenterX() ?: (sw * 0.50f)
                val ty = btnBox?.exactCenterY() ?: (sh * 0.895f)
                performSafeTap(tx, ty, stratCfg.hunterGhostMode, holdMs = 120L)
                delay(1800L)
                val nowExit = System.currentTimeMillis()
                if (lastHunterCardKey.isNotEmpty()) tableCooldownMap[lastHunterCardKey] = nowExit
                if (lastHunterStripKey.length >= 5) stripCooldownMap[lastHunterStripKey] = nowExit
                hunterMustScrollAfterExit = stratCfg.hunterForcedScrollAfterExit
                hunterExitAttempts = 0
                hunterRoomChipPicked = false
                chipSelectedOnCurrentTable = false
                lastHunterRoomSignature = ""
                lastHunterStripKey = ""
                continue
            }

            // 2) Pop-up yoksa üstteki "Închide" turnuva/reklam şeridini kapat
            val inchideBlock = vt.textBlocks.flatMap { it.lines }.firstOrNull { line ->
                val u = UniversalTableScanner.normalizeAsciiUpper(line.text)
                val b = line.boundingBox
                b != null && b.top < sh * 0.25f && (u.contains("INCHIDE") || u.contains("CLOSE"))
            }
            if (inchideBlock?.boundingBox != null) {
                val ib = inchideBlock.boundingBox!!
                performSafeTap(ib.exactCenterX(), ib.exactCenterY(), stratCfg.hunterGhostMode)
                delay(450L)
            }

            // 3) Masa içindeysek: limit/bakiye kontrolü, en düşük fiş, 2x seri ve güvenli çıkış
            val inTable = fullUp.contains("PRIMUL") || fullUp.contains("IMPAR") ||
                fullUp.contains("1-18") || fullUp.contains("2:1") || fullUp.contains("ROSU") || fullUp.contains("NEGRU")
            if (inTable) {
                loadingWaitCount = 0
                val roomSig = fullUp.lines().firstOrNull { it.contains("ROULETTE") || it.contains("LEI") || it.contains("RON") } ?: "ROOM"
                if (roomSig != lastHunterRoomSignature) {
                    lastHunterRoomSignature = roomSig
                    hunterRoomChipPicked = false
                    chipSelectedOnCurrentTable = false
                    hunterExitAttempts = 0
                    hunterStepIdx = 0
                    hunterLastTarget = null
                }

                if (!hunterRoomChipPicked) {
                    val (picked, balOpt) = selectLowestChipOnRoomEntry(sw, sh, s)
                    hunterRoomChipPicked = picked

                    // Sadece 0.50 RON filtresi (2.5 / 5 lei masaları atla)
                    if (stratCfg.hunterLowLimitOnly && hunterRoomChipValue > 0.55) {
                        performHunterRoomExit(sw, sh, "Min fiş ${hunterRoomChipValue} lei (>0.50)")
                        continue
                    }

                    // Kasa yeterlilik + Stop-Win/Loss/Trailing Stop kontrolü
                    val safeBal = balOpt ?: lastKnownBalance
                    if (safeBal > 0.0) {
                        if (sessionStartBalance <= 0.0) resetSessionStats(safeBal)
                        updateStatsUi(safeBal)
                        checkStopWinLoss(safeBal)?.let { stopMsg ->
                            stopBot(stopMsg)
                            return
                        }
                    }
                    val reqBank = hunterRequiredBankroll(hunterRoomChipValue, stratCfg.hunterMaxSteps.coerceAtMost(5))
                    if (safeBal > 0.0 && safeBal < reqBank) {
                        performHunterRoomExit(sw, sh, "Bakiye %.2f < %.2f (min fiş %.2f)".format(safeBal, reqBank, hunterRoomChipValue))
                        continue
                    }
                }

                var hist = readCurrentTableHistory().numbers
                // Masa yeni açıldıysa geçmiş şeridinin çizilmesi için 1 kez kısa bekle
                if (hist.isEmpty()) {
                    delay(1800L)
                    hist = readCurrentTableHistory().numbers
                }
                if (hist.isNotEmpty()) {
                    val curStripKey = hist.take(5).joinToString("_")
                    if (curStripKey.length >= 5 && curStripKey != lastHunterStripKey && isHunterOnCooldown("", System.currentTimeMillis(), curStripKey)) {
                        appendLog("Avcı: Şerit kara listede ($curStripKey) -> Çıkılıyor")
                        performHunterRoomExit(sw, sh, "Aynı sayı şeridi (kara liste)")
                        continue
                    }
                    lastHunterStripKey = curStripKey
                    BiasLabStats.seedIfEmpty(this, hist)
                    hist.firstOrNull()?.let { BiasLabStats.recordSpin(this, it) }
                }

                val needed = stratCfg.hunterRoomThreshold
                val best = findBestHunterStreak(hist, needed)
                if (best != null) {
                    val (target, missCnt) = best
                    if (hunterLastTarget != target) {
                        hunterStepIdx = 0
                        hunterLastTarget = target
                    }
                    val mult = hunterTwoXUnits(hunterStepIdx, stratCfg.hunterMaxSteps)
                    val stake = hunterRoomChipValue * mult
                    checkOverbetBrake(stake, lastKnownBalance, PlayTheory.SMART_HUNTER)?.let { brakeMsg ->
                        stopBot(brakeMsg)
                        return
                    }
                    appendLog("Avcı ONAY: ${target.label} (${missCnt}x) | Adım ${hunterStepIdx + 1}/${stratCfg.hunterMaxSteps} (${mult}x = %.2f lei)".format(stake))
                    statusText.text = "AVCI: ${target.label} ${mult}x (%.2f)".format(stake)

                    if (!s.dryRunMode) {
                        val pt = hunterBetCoords(target, sw, sh)
                        val taps = mult.coerceAtMost(16)
                        repeat(taps) {
                            performSafeTap(pt.x, pt.y, stratCfg.hunterGhostMode, holdMs = 80L)
                            delay(160L)
                        }
                        sessionSpins++
                        sessionTotalWagered += stake
                    }

                    // Gerçek yeni sonuç gelene kadar bekle (eski sayıyı okuyup yanlış 2x katlama bug'ını önler!)
                    delay(9000L)
                    var resolvedNum: Int? = null
                    for (pollIdx in 0 until 12) {
                        if (!isRunning) break
                        val afterList = readCurrentTableHistory().numbers
                        if (afterList.isNotEmpty() && afterList != hist) {
                            val newNums = SmartMath.detectNewHistoryNumbers(hist, afterList)
                            if (newNums.isNotEmpty()) {
                                resolvedNum = newNums.first()
                                break
                            } else if (afterList.first() != hist.firstOrNull()) {
                                resolvedNum = afterList.first()
                                break
                            }
                        }
                        delay(2400L)
                    }

                    if (resolvedNum != null) {
                        BiasLabStats.recordSpin(this, resolvedNum)
                        val postBal = readBalanceAndState(s).balance
                        if (postBal != null && postBal > 0.0) {
                            updateStatsUi(postBal)
                            checkStopWinLoss(postBal)?.let { stopMsg ->
                                stopBot(stopMsg)
                                return
                            }
                        }
                        if (isHunterWin(resolvedNum, target)) {
                            sessionWins++
                            hunterStepIdx = 0
                            hunterLastTarget = null
                            appendLog("Avcı KAZANÇ (#$resolvedNum) -> Çıkılıyor")
                            hunterExitAttempts = 0
                            performHunterRoomExit(sw, sh, "Kazanç sonrası")
                            continue
                        } else {
                            sessionLosses++
                            hunterStepIdx++
                            appendLog("Avcı KAYIP (#$resolvedNum) -> Adım ${hunterStepIdx + 1}/${stratCfg.hunterMaxSteps}")
                            if (hunterStepIdx >= stratCfg.hunterMaxSteps) {
                                appendLog("Avcı tavan (${stratCfg.hunterMaxSteps} adım) doldu -> Çıkılıyor")
                                hunterStepIdx = 0
                                hunterLastTarget = null
                                hunterExitAttempts = 0
                                performHunterRoomExit(sw, sh, "Adım tavanı")
                                continue
                            }
                        }
                    } else {
                        appendLog("Avcı: Yeni sonuç doğrulanamadı — adım korunuyor")
                    }
                } else if (stratCfg.hunterAmbushMode && hist.size >= needed - 2 &&
                    findBestHunterStreak(hist, (needed - 2).coerceAtLeast(3)) != null
                ) {
                    statusText.text = "AVCI Pusu: Seri ${needed}'e yaklaştı..."
                    delay(3200L)
                } else {
                    performHunterRoomExit(sw, sh, "Seri $needed değil (${hist.size} sayı)")
                    delay(1200L)
                }
                continue
            }

            // 4) Yükleme ekranı koruması: Oyun açılırken (Pragmatic/Evolution/Loading) veya
            //    ne lobi ne masa görünmüyorken tıklama/çıkış yapmadan bekle
            val isExplicitLoading = fullUp.contains("PRAGMATIC PLAY") || fullUp.contains("EVOLUTION") ||
                fullUp.contains("LOADING") || fullUp.contains("SE INCARCA") || fullUp.contains("CONECTARE")
            val inLobby = fullUp.contains("RULETA") || fullUp.contains("CAZINOU") || fullUp.contains("RON") ||
                fullUp.contains("AFISEAZA") || fullUp.contains("PENTRU TINE") || fullUp.contains("JOCURI") ||
                fullUp.contains("METODE DE PLATA") || fullUp.contains("COPYRIGHT") || fullUp.contains("SECURIZEAZA")

            if (isExplicitLoading || !inLobby) {
                loadingWaitCount++
                if (loadingWaitCount <= 8) {
                    statusText.text = "AVCI: Oyun yükleniyor ($loadingWaitCount/8)..."
                    delay(2000L)
                    continue
                } else {
                    loadingWaitCount = 0
                    performHunterRoomExit(sw, sh, "Yükleme ekranı zaman aşımı")
                    delay(1200L)
                    continue
                }
            }
            loadingWaitCount = 0

            // 5) Lobi ekranı yardımcıları:
            // 5a) "Securizează-ți contul" kartı varsa "Mai târziu" ile kapat
            if (fullUp.contains("SECURIZEAZA") || fullUp.contains("MAI TARZIU")) {
                val laterBox = vt.textBlocks.flatMap { it.lines }.firstOrNull { line ->
                    UniversalTableScanner.normalizeAsciiUpper(line.text).contains("MAI TARZIU")
                }?.boundingBox
                if (laterBox != null) {
                    appendLog("Avcı: 'Mai târziu' kapatılıyor")
                    performSafeTap(laterBox.exactCenterX(), laterBox.exactCenterY(), stratCfg.hunterGhostMode)
                    delay(900L)
                    continue
                }
            }

            // 5b) Ana "Ruleta / 16 jocuri" özet sayfasındaysak "Afișează mai mult" ile tam listeye gir
            if (fullUp.contains("AFISEAZA MAI MULT") || fullUp.contains("16 JOCURI")) {
                val moreBox = vt.textBlocks.flatMap { it.lines }.firstOrNull { line ->
                    UniversalTableScanner.normalizeAsciiUpper(line.text).contains("AFISEAZA MAI MULT")
                }?.boundingBox
                if (moreBox != null) {
                    appendLog("Avcı: 'Afișează mai mult' açılıyor")
                    performSafeTap(moreBox.exactCenterX(), moreBox.exactCenterY(), stratCfg.hunterGhostMode)
                    delay(1600L)
                    scrollDown = true
                    scrollCount = 0
                    continue
                }
            }

            // 5c) Sayfa sonuna ("Metode de plată" / "Copyright") ulaşıldıysa boşuna aşağı kaydırma, hemen yukarı dön
            if (fullUp.contains("METODE DE PLATA") || fullUp.contains("COPYRIGHT") || fullUp.contains("UNIBET GERMANY")) {
                scrollDown = false
                scrollCount = 0
                statusText.text = "AVCI: Sayfa sonu -> Yukarı dönülüyor..."
                performHunterSwipe(false, sw, sh)
                continue
            }

            // 5d) Çıkış sonrası zorunlu kaydırma (aynı odaya tekrar girip çıkma bug'ını kesin çözer!)
            if (hunterMustScrollAfterExit) {
                hunterMustScrollAfterExit = false
                statusText.text = "AVCI: Oda çıkışı -> Farklı masalara kaydırılıyor..."
                appendLog("Avcı: Zorunlu kaydırma (${if (scrollDown) "Aşağı" else "Yukarı"})")
                performHunterSwipe(scrollDown, sw, sh)
                scrollCount++
                if (scrollCount >= 4) { scrollCount = 0; scrollDown = !scrollDown }
                continue
            }

            // 5e) Lobi ekranı: Sol (x < 0.50) ve Sağ (x >= 0.50) kartları ayrı ayrı tara + 5 dk kara liste
            hunterExitAttempts = 0
            val nowMs = System.currentTimeMillis()
            val ttlMs = hunterBlacklistMs()
            tableCooldownMap.entries.removeIf { nowMs - it.value > ttlMs }
            stripCooldownMap.entries.removeIf { nowMs - it.value > ttlMs }

            val colTokens = arrayOf(mutableListOf<LobbyNumElem>(), mutableListOf<LobbyNumElem>())
            for (b in vt.textBlocks) for (l in b.lines) {
                val lineUp = UniversalTableScanner.normalizeAsciiUpper(l.text)
                if (lineUp.contains("RON") || lineUp.contains("LEI") || lineUp.contains("JOCURI")) continue
                for (el in l.elements) {
                    val eb = el.boundingBox ?: continue
                    if (eb.top < sh * 0.14f || eb.bottom > sh * 0.86f) continue
                    val rawEl = el.text.trim()
                    if (rawEl.contains('.') || rawEl.contains(',') || rawEl.contains(':') || rawEl.contains('x', ignoreCase = true)) continue
                    val colIdx = if (eb.exactCenterX() < sw * 0.50f) 0 else 1
                    val matches = numRegex.findAll(rawEl).mapNotNull { it.value.toIntOrNull() }.filter { it in 0..36 }.toList()
                    for (m in matches) {
                        colTokens[colIdx].add(LobbyNumElem(m, eb.exactCenterX(), eb.exactCenterY(), eb.top, eb.bottom))
                    }
                }
            }

            var entered = false
            val rowTol = sh * 0.024f
            for (colIdx in 0..1) {
                if (entered) break
                val sortedByY = colTokens[colIdx].sortedBy { it.cy }
                val rows = mutableListOf<MutableList<LobbyNumElem>>()
                for (tok in sortedByY) {
                    val existing = rows.firstOrNull { row -> abs(row.first().cy - tok.cy) <= rowTol }
                    if (existing != null) existing.add(tok) else rows.add(mutableListOf(tok))
                }
                val colMinX = if (colIdx == 0) 0f else sw * 0.50f
                val colMaxX = if (colIdx == 0) sw * 0.50f else sw

                for (row in rows) {
                    val ordered = row.sortedBy { it.cx }
                    val nums = ordered.map { it.value }
                    if (nums.size !in 5..8) continue

                    val stripTop = ordered.minOf { it.top }.toFloat()
                    val stripBottom = ordered.maxOf { it.bottom }.toFloat()
                    val stripCenterX = (ordered.first().cx + ordered.last().cx) * 0.5f

                    val cardName = findLobbyCardName(vt, colMinX, colMaxX, stripBottom, sh)
                    val cardKey = if (cardName.isNotEmpty()) cardName else "COL${colIdx}_R${(stripBottom / (sh * 0.12f)).toInt()}"

                    val lobbyStripKey = nums.take(5).joinToString("_")
                    if (isHunterOnCooldown(cardKey, nowMs, lobbyStripKey)) {
                        continue
                    }

                    val opp = findBestHunterStreak(nums, stratCfg.hunterLobbyThreshold)
                    if (opp != null) {
                        val cx = stripCenterX.coerceIn(colMinX + sw * 0.08f, colMaxX - sw * 0.08f)
                        val cy = (stripTop - sh * 0.05f).coerceAtLeast(sh * 0.16f)
                        lastHunterCardKey = cardKey
                        lastHunterStripKey = lobbyStripKey
                        tableCooldownMap[cardKey] = nowMs
                        if (lobbyStripKey.length >= 5) stripCooldownMap[lobbyStripKey] = nowMs
                        hunterRoomChipPicked = false
                        chipSelectedOnCurrentTable = false
                        hunterStepIdx = 0
                        hunterLastTarget = null
                        appendLog("Avcı Lobi Fırsatı [$cardKey]: ${opp.first.label} (${opp.second}x | ${nums.joinToString(",")}) -> Giriş")
                        statusText.text = "AVCI: ${opp.first.label} (${opp.second}x) -> Giriş"
                        performSafeTap(cx, cy, stratCfg.hunterGhostMode)
                        delay(4200L)
                        entered = true
                        break
                    }
                }
            }

            if (!entered) {
                statusText.text = "AVCI: Lobi taranıyor (${if (scrollDown) "Aşağı" else "Yukarı"})..."
                performHunterSwipe(scrollDown, sw, sh)
                scrollCount++
                if (scrollCount >= 3) { scrollCount = 0; scrollDown = !scrollDown }
            }
        }
    }

    // =========================================================================
    // v9_Final_9 BACCARAT MOTORU (Sadece BANCĂ/JUCĂTOR • Tie İade • 0,95:1)
    // =========================================================================
    private fun nextBaccaratUnits(cfg: StrategyConfig): Int = when (cfg.baccaratStrategy) {
        BaccaratStrategy.BANKER_OSCAR, BaccaratStrategy.PLAYER_OSCAR -> bacOscarUnits.coerceIn(1, cfg.baccaratMaxUnitCap)
        BaccaratStrategy.BANKER_1324 -> SmartMath.SEQ_1324_MULTS[bacStepIdx.coerceIn(0, SmartMath.SEQ_1324_MULTS.lastIndex)].coerceIn(1, cfg.baccaratMaxUnitCap)
        BaccaratStrategy.BANKER_FLAT, BaccaratStrategy.PLAYER_FLAT -> 1
    }

    private fun recordBaccaratOutcome(
        won: Boolean,
        isTie: Boolean,
        deltaLei: Double,
        unit: Double,
        cfg: StrategyConfig
    ) {
        if (isTie) {
            bacTieCount++
            appendLog("Baccarat BERABERLİK (T/iade) — adım korunuyor (T:$bacTieCount)")
            return
        }
        sessionSpins++
        if (won) {
            sessionWins++
            when (cfg.baccaratStrategy) {
                BaccaratStrategy.BANKER_OSCAR, BaccaratStrategy.PLAYER_OSCAR -> {
                    bacOscarCycleNetLei += deltaLei
                    if (bacOscarCycleNetLei >= unit * 0.90) {
                        bacOscarCycleNetLei = 0.0
                        bacOscarUnits = 1
                        appendLog("Baccarat Oscar döngüsü +1 tamamlandı -> 1x")
                    } else {
                        val neededUnits = ceil((unit - bacOscarCycleNetLei) / unit).toInt().coerceAtLeast(1)
                        bacOscarUnits = min(bacOscarUnits + 1, min(neededUnits, cfg.baccaratMaxUnitCap))
                    }
                }
                BaccaratStrategy.BANKER_1324 -> {
                    bacStepIdx = if (bacStepIdx >= 3) 0 else bacStepIdx + 1
                }
                BaccaratStrategy.BANKER_FLAT, BaccaratStrategy.PLAYER_FLAT -> Unit
            }
        } else {
            sessionLosses++
            when (cfg.baccaratStrategy) {
                BaccaratStrategy.BANKER_OSCAR, BaccaratStrategy.PLAYER_OSCAR -> {
                    bacOscarCycleNetLei -= abs(deltaLei)
                    // Oscar kuralı: kayıpta aynı bahis birimiyle devam
                }
                BaccaratStrategy.BANKER_1324 -> bacStepIdx = 0
                BaccaratStrategy.BANKER_FLAT, BaccaratStrategy.PLAYER_FLAT -> Unit
            }
        }
    }

    private suspend fun runBaccaratLoop() {
        val s = currentSettings()
        val unit = stratCfg.baccaratUnitLei.coerceAtLeast(0.5)
        val isBanker = stratCfg.baccaratStrategy.isBanker
        val sideName = if (isBanker) "BANCĂ" else "JUCĂTOR"
        appendLog("Baccarat başladı: ${stratCfg.baccaratStrategy.title} | Hedef: +%.0f / -%.0f lei".format(stratCfg.baccaratStopWinLei, stratCfg.baccaratStopLossLei))

        // Dry-Run modu: Gerçek 8 desteli Baccarat olasılıkları (%45,86 / %44,62 / %9,52)
        if (s.dryRunMode) {
            virtualBalance = 500.0
            resetSessionStats(virtualBalance)
            while (scope.isActive && isRunning) {
                val cfg = stratCfg
                val u = cfg.baccaratUnitLei.coerceAtLeast(0.5)
                val units = nextBaccaratUnits(cfg)
                val stake = units * u
                checkOverbetBrake(stake, virtualBalance, PlayTheory.BACCARAT_BANKER)?.let {
                    stopBot("[TEST] $it"); return
                }
                if (virtualBalance + 0.001 < stake) {
                    stopBot("[TEST] Baccarat yetersiz bakiye (%.2f)".format(stake)); return
                }
                currentMultiplier = units
                val roll = Random.nextDouble()
                val pB = 0.458597
                val pP = 0.446247
                val outcome = when {
                    roll < pB -> 0 // Banker
                    roll < pB + pP -> 1 // Player
                    else -> 2 // Tie
                }
                val isTie = outcome == 2
                val won = (cfg.baccaratStrategy.isBanker && outcome == 0) || (!cfg.baccaratStrategy.isBanker && outcome == 1)
                val delta = when {
                    isTie -> 0.0
                    won -> if (cfg.baccaratStrategy.isBanker) stake * 0.95 else stake
                    else -> -stake
                }
                if (!isTie) sessionTotalWagered += stake
                virtualBalance = (virtualBalance + delta).coerceAtLeast(0.0)
                recordBaccaratOutcome(won, isTie, delta, u, cfg)
                updateStatsUi(virtualBalance)
                val resTag = if (isTie) "TIE (iade)" else if (won) "KAZ +%.2f".format(delta) else "KAY -%.2f".format(stake)
                val drySideName = if (cfg.baccaratStrategy.isBanker) "BANCĂ" else "JUCĂTOR"
                statusText.text = "[TEST ${cfg.baccaratStrategy.shortTag}] $drySideName ${units}x -> $resTag"

                val stopMsg = checkBaccaratStopWinLoss(virtualBalance)
                if (stopMsg != null) {
                    if (cfg.baccaratAutoContinueAfterTarget) {
                        appendLog("[TEST] $stopMsg -> 5sn mola & yeni döngü")
                        resetProgressionState(); resetSessionStats(virtualBalance)
                        delay(5000L)
                    } else {
                        stopBot("[TEST] $stopMsg")
                        return
                    }
                }
                delay(1400L)
            }
            return
        }

        // Canlı mod: ilk eksik kalibrasyonları otomatik bul
        val needCalib = !BotPrefs.hasPoint(this, s.profileId, if (isBanker) "BAC_BANKER" else "BAC_PLAYER") ||
            !BotPrefs.hasPoint(this, s.profileId, "BAL_CENTER")
        if (needCalib && !bacAutoCalibTried) {
            bacAutoCalibTried = true
            statusText.text = "Baccarat masası otomatik kalibre ediliyor..."
            performSilentAutoCalibrate(s, showMarkers = true)
        }

        var bacPending = false
        var bacSawClosed = false
        var bacSawBetActive = false
        var bacBetAtMs = 0L
        var bacPlacedStake = 0.0
        var bacBalBefore = 0.0
        var bacMissedCount = 0
        var bacRejectedCount = 0

        while (scope.isActive && isRunning) {
            val cfg = stratCfg
            val curBanker = cfg.baccaratStrategy.isBanker
            val curSideKey = if (curBanker) "BAC_BANKER" else "BAC_PLAYER"
            val curSideName = if (curBanker) "BANCĂ" else "JUCĂTOR"
            val curUnit = cfg.baccaratUnitLei.coerceAtLeast(0.5)

            val fullBmp = captureFullScreen(hidePanel = false)
            if (fullBmp == null) {
                delay(1500L)
                continue
            }

            val balCenter = BotPrefs.getPoint(this, s.profileId, "BAL_CENTER", fullBmp.width * 0.12f, fullBmp.height * 0.855f)
            val pariuCenter = UniversalTableScanner.getSavedPariuPoint(this, s.profileId)
                ?: PointF(fullBmp.width * 0.88f, fullBmp.height * 0.855f)

            val rawBal: Double?
            val betBox: BetBoxRead
            val isClosed: Boolean
            val statsNow: BaccaratStats
            try {
                rawBal = readMoneyAtPoint(fullBmp, balCenter, preferBal = true)
                betBox = readBetAreaWithLabel(fullBmp, pariuCenter)
                isClosed = UniversalTableScanner.isBaccaratClosed(fullBmp, recognizer)
                statsNow = UniversalTableScanner.readBaccaratStatsBar(fullBmp, recognizer)
            } finally {
                if (!fullBmp.isRecycled) fullBmp.recycle()
            }

            val safeBal = acceptSanityCheckedBalance(rawBal, max(bacPlacedStake, curUnit * 4.0))
            if (isClosed) {
                if (bacPending) bacSawClosed = true
                statusText.text = "${cfg.baccaratStrategy.shortTag}: El oynanıyor... (T:$bacTieCount)"
                delay(1700L)
                continue
            }

            if (safeBal == null) {
                statusText.text = "Baccarat: Bakiye okunuyor..."
                delay(1500L)
                continue
            }

            if (sessionStartBalance <= 0.0) resetSessionStats(safeBal)

            // Bekleyen el sonucu kontrolü (0,95:1 komisyon + Tie iade korumalı!)
            if (bacPending) {
                val elapsedSec = (System.currentTimeMillis() - bacBetAtMs) / 1000L
                val activeAmt = if (betBox.state == BetBoxState.ACTIVE_BET) betBox.amount else null
                if (activeAmt != null && activeAmt >= 0.09) bacSawBetActive = true

                val betCleared = elapsedSec >= 6L && (bacSawBetActive || bacSawClosed) &&
                    (betBox.state == BetBoxState.LAST_WIN ||
                        (betBox.state == BetBoxState.ACTIVE_BET && (betBox.amount ?: 0.0) <= 0.01))
                val prevHand = bacLastStats.handNo
                val prevTie = bacLastStats.tieCount
                val curHand = statsNow.handNo
                val curTie = statsNow.tieCount
                val handAdvanced = curHand != null && prevHand != null && curHand > prevHand
                val tieIncreased = curTie != null && prevTie != null && curTie > prevTie
                val wonEarly = elapsedSec >= 6L && safeBal > bacBalBefore + 0.05 &&
                    (betBox.state != BetBoxState.ACTIVE_BET || (betBox.amount ?: 0.0) <= 0.01)
                val closedThenOpened = bacSawClosed && elapsedSec >= 5L

                val finished = closedThenOpened || betCleared || handAdvanced || tieIncreased || wonEarly || elapsedSec >= 38L
                if (!finished) {
                    statusText.text = "${cfg.baccaratStrategy.shortTag}: Sonuç bekleniyor (${elapsedSec}sn)"
                    delay(1400L)
                    continue
                }

                if (!wonEarly) delay(1200L)
                val verifyBmp = captureFullScreen(hidePanel = false)
                var freshBal = safeBal
                var finalStats = statsNow
                if (verifyBmp != null) {
                    try {
                        val b2 = readMoneyAtPoint(verifyBmp, balCenter, preferBal = true)
                        val checkedB2 = acceptSanityCheckedBalance(b2, max(bacPlacedStake, curUnit * 4.0))
                        if (checkedB2 != null) freshBal = checkedB2
                        val s2 = UniversalTableScanner.readBaccaratStatsBar(verifyBmp, recognizer)
                        if (s2.handNo != null || s2.tieCount != null) finalStats = s2
                    } finally {
                        if (!verifyBmp.isRecycled) verifyBmp.recycle()
                    }
                }

                val diff = freshBal - bacBalBefore
                val fHand = finalStats.handNo
                val fTie = finalStats.tieCount
                val finalTieInc = fTie != null && prevTie != null && fTie > prevTie
                val finalHandInc = fHand != null && prevHand != null && fHand > prevHand
                val samePB = finalStats.playerCount == bacLastStats.playerCount &&
                    finalStats.bankerCount == bacLastStats.bankerCount

                when {
                    diff > 0.02 -> {
                        appendLog("Baccarat $curSideName KAZANÇ +%.2f lei (%dx)".format(diff, currentMultiplier))
                        recordBaccaratOutcome(won = true, isTie = false, deltaLei = diff, unit = curUnit, cfg = cfg)
                        bacRejectedCount = 0; bacMissedCount = 0
                    }
                    diff < -0.02 -> {
                        appendLog("Baccarat $curSideName KAYIP %.2f lei (%dx)".format(diff, currentMultiplier))
                        recordBaccaratOutcome(won = false, isTie = false, deltaLei = diff, unit = curUnit, cfg = cfg)
                        bacRejectedCount = 0; bacMissedCount = 0
                    }
                    finalTieInc || (finalHandInc && samePB) || (bacSawBetActive && (closedThenOpened || betCleared)) -> {
                        // GERÇEK BERABERLİK (TIE / EGALITATE) — İADE! Yeniden kalibrasyona girme, seriyi bozma!
                        recordBaccaratOutcome(won = false, isTie = true, deltaLei = 0.0, unit = curUnit, cfg = cfg)
                        bacRejectedCount = 0; bacMissedCount = 0
                    }
                    else -> {
                        bacRejectedCount++
                        appendLog("Baccarat bakiye değişmedi ($bacRejectedCount/2) — bahis kontrol ediliyor")
                        if (bacRejectedCount >= 2) {
                            bacRejectedCount = 0
                            performSilentAutoCalibrate(s, showMarkers = true)
                        }
                    }
                }

                bacPending = false
                bacSawClosed = false
                bacSawBetActive = false
                bacPlacedStake = 0.0
                if (finalStats.handNo != null || finalStats.tieCount != null) bacLastStats = finalStats
                updateStatsUi(freshBal)

                val stopMsg = checkBaccaratStopWinLoss(freshBal)
                if (stopMsg != null) {
                    if (cfg.baccaratAutoContinueAfterTarget) {
                        appendLog("$stopMsg -> 60sn mola veriliyor...")
                        statusText.text = "$stopMsg | 60sn mola"
                        vibrateShort(220L)
                        resetProgressionState()
                        resetSessionStats(freshBal)
                        delay(60_000L)
                    } else {
                        stopBot(stopMsg)
                        return
                    }
                }
                delay(900L)
                continue
            }

            // Aktif dış bahis varsa bekle
            val activeBetAmt = if (betBox.state == BetBoxState.ACTIVE_BET) betBox.amount else null
            if (activeBetAmt != null && activeBetAmt >= 0.09) {
                statusText.text = "Baccarat: Aktif bahis (%.2f) bekleniyor...".format(activeBetAmt)
                delay(1500L)
                continue
            }

            updateStatsUi(safeBal)
            checkBaccaratStopWinLoss(safeBal)?.let { stopMsg ->
                stopBot(stopMsg)
                return
            }

            val units = nextBaccaratUnits(cfg)
            val stake = units * curUnit
            checkOverbetBrake(stake, safeBal, PlayTheory.BACCARAT_BANKER)?.let { brakeMsg ->
                stopBot(brakeMsg)
                return
            }
            if (safeBal + 0.001 < stake) {
                stopBot("Baccarat yetersiz bakiye (Gerekli: %.2f, Mevcut: %.2f)".format(stake, safeBal))
                return
            }

            // Bahis öncesi istatistik snapshot'ı (Tie kontrolü için)
            if (statsNow.handNo != null || statsNow.tieCount != null) bacLastStats = statsNow
            currentMultiplier = units

            val sw = resources.displayMetrics.widthPixels.toFloat()
            val sh = resources.displayMetrics.heightPixels.toFloat()
            val defaultX = if (curBanker) sw * 0.820f else sw * 0.179f
            val targetPt = BotPrefs.getPoint(this, s.profileId, curSideKey, defaultX, sh * 0.615f)
            val chipPt = if (BotPrefs.hasPoint(this, s.profileId, "BAC_CHIP")) {
                BotPrefs.getPoint(this, s.profileId, "BAC_CHIP", sw * 0.495f, sh * 0.755f)
            } else PointF(sw * 0.495f, sh * 0.755f)

            val needHide = (pointOverlapsOverlay(targetPt.x, targetPt.y) || pointOverlapsOverlay(chipPt.x, chipPt.y)) &&
                overlayView?.visibility == View.VISIBLE
            if (needHide) {
                overlayView?.visibility = View.INVISIBLE
                delay(100L)
            }
            try {
                if (cfg.tapChipInCustomMode) {
                    performSafeTap(chipPt.x, chipPt.y, natural = false, holdMs = 85L)
                    delay(260L)
                }
                repeat(units) { idx ->
                    if (!isRunning) return
                    performSafeTap(targetPt.x, targetPt.y, natural = false, holdMs = 80L)
                    if (idx < units - 1) delay(190L)
                }
            } finally {
                if (needHide) overlayView?.visibility = View.VISIBLE
            }

            delay(1300L)
            val chkRead = readBalanceAndState(s)
            val chkBetAmt = if (chkRead.betBox.state == BetBoxState.ACTIVE_BET) (chkRead.betBox.amount ?: 0.0) else 0.0
            val balDrop = if (chkRead.balance != null && chkRead.balance <= safeBal) (safeBal - chkRead.balance) else 0.0
            val confirmed = max(chkBetAmt, balDrop)

            if (confirmed >= 0.05 || chkRead.bettingClosed) {
                bacPending = true
                bacSawClosed = chkRead.bettingClosed
                bacSawBetActive = confirmed >= 0.05
                bacBetAtMs = System.currentTimeMillis()
                bacBalBefore = safeBal
                bacPlacedStake = if (confirmed >= 0.05) confirmed else stake
                sessionTotalWagered += bacPlacedStake
                bacMissedCount = 0
                statusText.text = "Baccarat $curSideName ${units}x (%.2f) basıldı".format(bacPlacedStake)
                appendLog("Baccarat $curSideName ${units}x (%.2f) -> onaylandı".format(bacPlacedStake))
            } else {
                bacMissedCount++
                appendLog("Baccarat dokunuş doğrulanamadı ($bacMissedCount/3)")
                if (bacMissedCount >= 3) {
                    bacMissedCount = 0
                    performSilentAutoCalibrate(s, showMarkers = true)
                }
            }
            delay(900L)
        }
    }

    private suspend fun runDryRunLoop() {
        val simHist = ArrayDeque<Int>()
        repeat(10) { simHist.addFirst(Random.nextInt(0, 37)) }
        while (scope.isActive && isRunning) {
            val s = currentSettings()
            val unit = stratCfg.effectiveUnit(s)
            if (sessionStartBalance <= 0.0) {
                virtualBalance = 76.15
                resetSessionStats(virtualBalance)
            }
            val rolled = Random.nextInt(0, 37)
            simHist.addFirst(rolled); if (simHist.size > 20) simHist.removeLast()
            PhysicsHub.onNewSpinResult(rolled)
            BiasLabStats.recordSpin(this, rolled)

            if (stratCfg.activeTheory == PlayTheory.OBSERVER_LAB) {
                updateStatsUi(virtualBalance)
                statusText.text = "[TEST GÖZLEM] #$rolled | N:${BiasLabStats.count(this)}"
                delay(1200L)
                continue
            }

            if (isCustomStrategyMode()) {
                val eff = activeEffectiveTheory()
                val stopMsg = checkStopWinLoss(virtualBalance)
                if (stopMsg != null) { stopBot("[TEST] $stopMsg"); return }

                if (eff.isTwoDozen) {
                    val pair = currentDozenPair()
                    val unitsPer = SmartMath.dozenUnitsPerSide(eff, progStep, cumLossUnits)
                    val totBet = 2.0 * unitsPer * unit
                    if (virtualBalance + 0.001 < totBet) {
                        stopBot("[TEST] Yetersiz bakiye (Gerekli: %.2f)".format(totBet)); return
                    }
                    val hit = isNumberInDozen(rolled, pair.first) || isNumberInDozen(rolled, pair.second)
                    sessionTotalWagered += totBet
                    sessionSpins++
                    val delta = if (hit) unitsPer * unit else -totBet
                    virtualBalance = (virtualBalance + delta).coerceAtLeast(0.0)
                    currentMultiplier = unitsPer
                    if (hit) { sessionWins++; onCustomWin(eff, virtualBalance, unit) }
                    else { sessionLosses++; onCustomLoss(eff, 2 * unitsPer, virtualBalance, unit) }
                    if (stratCfg.dozenPattern == DozenPattern.CYCLE_9) dozenStep = (dozenStep + 1) % dozenCyclePairs.size
                    updateStatsUi(virtualBalance)
                    statusText.text = "[TEST ${eff.shortTag}] #$rolled | ${dozenLabel(pair.first)}+${dozenLabel(pair.second)} (${unitsPer}x) -> ${if (hit) "KAZ" else "KAY"}"
                } else {
                    val targetKey = if (eff == PlayTheory.PAROLI_1D_2STEP) pickParoliDozen() else pickRbTarget()
                    val targetGoal = sessionStartBalance + (if (stratCfg.stopWinLei > 0.0) stratCfg.stopWinLei else 25.0)
                    val units = SmartMath.singleTargetUnits(eff, progStep, paroliStreak, virtualBalance, unit, targetGoal, oscarUnits)
                    val totBet = units * unit
                    if (units <= 0 || virtualBalance + 0.001 < totBet) {
                        stopBot("[TEST] Yetersiz bakiye (Gerekli: %.2f)".format(totBet)); return
                    }
                    val hit = isNumberInTarget(rolled, targetKey)
                    sessionTotalWagered += totBet
                    sessionSpins++
                    val delta = if (hit) (if (targetKey.startsWith("DOZEN")) 2.0 * totBet else totBet) else -totBet
                    virtualBalance = (virtualBalance + delta).coerceAtLeast(0.0)
                    currentMultiplier = units
                    if (hit) { sessionWins++; onCustomWin(eff, virtualBalance, unit) }
                    else { sessionLosses++; onCustomLoss(eff, units, virtualBalance, unit) }
                    updateStatsUi(virtualBalance)
                    statusText.text = "[TEST ${eff.shortTag}] #$rolled | ${targetLabel(targetKey)} (${units}x) -> ${if (hit) "KAZ" else "KAY"}"
                }
                delay(1800L)
                continue
            }

            val nums = simHist.toList()
            val decision = StrategyEngine.nextAutonomousMove(virtualBalance, s, nums, nums.map { RouletteMath.colorChar(it) })
            if (decision.shouldStop) { stopBot("[TEST] ${decision.reason}"); return }
            if (!decision.skipRound && !decision.isVirtual) {
                val net = StrategyEngine.evaluateDryRun(decision.orders, rolled)
                virtualBalance = (virtualBalance + net * s.baseChipValue).coerceAtLeast(0.0)
                StrategyEngine.recordOutcome(won = net > 0, netProfitUnits = net, settings = s)
            }
            updateStatsUi(virtualBalance)
            statusText.text = "[TEST] #$rolled | ${decision.summaryLabel()}"
            delay(2200L)
        }
    }

    private fun onCustomWin(eff: PlayTheory, freshBal: Double, unit: Double) {
        when (eff) {
            PlayTheory.DOZEN_9_3X, PlayTheory.DOZEN_9_BREAKEVEN, PlayTheory.DOZEN_9_CAP3 -> {
                resetProgressionState()
                advanceMixedTheoryIfNeeded("Kazanç", freshBal, unit)
            }
            PlayTheory.DOZEN_9_DALEMBERT -> {
                progStep = (progStep - 1).coerceAtLeast(0)
                mixedRoundsOnCurrent++
                if (progStep == 0 || mixedRoundsOnCurrent >= 4) advanceMixedTheoryIfNeeded("D'Alembert tur", freshBal, unit)
            }
            PlayTheory.DOZEN_9_FLAT -> {
                mixedRoundsOnCurrent++
                if (mixedRoundsOnCurrent >= 3) advanceMixedTheoryIfNeeded("Sabit tur", freshBal, unit)
            }
            PlayTheory.RB_MARTINGALE_2X -> {
                resetProgressionState()
                advanceMixedTheoryIfNeeded("K/S kazanç", freshBal, unit)
            }
            PlayTheory.PAROLI_1D_2STEP -> {
                paroliStreak++
                if (paroliStreak >= 2) {
                    appendLog("PAROLI 1-Düzine 2'li tamamlandı!")
                    paroliStreak = 0
                    advanceMixedTheoryIfNeeded("Paroli 2'li", freshBal, unit)
                }
            }
            PlayTheory.PAROLI_RB_3STEP -> {
                paroliStreak++
                if (paroliStreak >= 3) {
                    appendLog("PAROLI K/S 3'lü tamamlandı!")
                    paroliStreak = 0
                    advanceMixedTheoryIfNeeded("Paroli 3'lü", freshBal, unit)
                }
            }
            PlayTheory.SEQ_1324_RB -> {
                paroliStreak++
                if (paroliStreak >= 4) {
                    appendLog("1-3-2-4 tam seri (+10 taban) tamamlandı!")
                    paroliStreak = 0
                    advanceMixedTheoryIfNeeded("1-3-2-4 seri", freshBal, unit)
                }
            }
            PlayTheory.OSCARS_GRIND_RB -> {
                oscarCycleProfitLei += currentMultiplier * unit
                val capOscar = if (stratCfg.maxStepCap > 0) stratCfg.maxStepCap else 8
                if (oscarCycleProfitLei >= unit * 0.90) {
                    appendLog("Oscar's Grind +1 döngü tamamlandı -> 1x")
                    oscarCycleProfitLei = 0.0
                    oscarUnits = 1
                    advanceMixedTheoryIfNeeded("Oscar döngü", freshBal, unit)
                } else {
                    val need = ceil((unit - oscarCycleProfitLei) / unit).toInt().coerceAtLeast(1)
                    oscarUnits = min(oscarUnits + 1, min(need, capOscar))
                }
            }
            PlayTheory.BOLD_PLAY_RB -> {
                val targetGoal = sessionStartBalance + (if (stratCfg.stopWinLei > 0.0) stratCfg.stopWinLei else 25.0)
                if (freshBal + 0.001 >= targetGoal) {
                    appendLog("Bold Play hedefine ulaşıldı!")
                }
            }
            else -> {}
        }
    }

    private fun onCustomLoss(eff: PlayTheory, lostUnits: Int, freshBal: Double, unit: Double) {
        val cap = stratCfg.maxStepCap
        when (eff) {
            PlayTheory.DOZEN_9_3X -> {
                progStep++
                if (cap > 0 && progStep >= cap) {
                    appendLog("Maks adım ($cap) kesildi -> 1x")
                    resetProgressionState()
                    advanceMixedTheoryIfNeeded("Kesme", freshBal, unit)
                } else if (progStep >= SmartMath.THREE_X_MULTS.size) {
                    progStep = SmartMath.THREE_X_MULTS.lastIndex
                }
            }
            PlayTheory.DOZEN_9_BREAKEVEN -> {
                cumLossUnits += lostUnits
                progStep++
                if (cap > 0 && progStep >= cap) {
                    appendLog("Başabaş maks adım ($cap) kesildi -> 1x")
                    resetProgressionState()
                    advanceMixedTheoryIfNeeded("Kesme", freshBal, unit)
                }
            }
            PlayTheory.DOZEN_9_CAP3 -> {
                progStep++
                if (progStep >= 3) {
                    appendLog("3 adım kesme tetiklendi -> 1x")
                    resetProgressionState()
                    advanceMixedTheoryIfNeeded("Kesme", freshBal, unit)
                }
            }
            PlayTheory.DOZEN_9_DALEMBERT -> {
                progStep = (progStep + 1).coerceAtMost(4)
                mixedRoundsOnCurrent++
            }
            PlayTheory.DOZEN_9_FLAT -> {
                mixedRoundsOnCurrent++
                if (mixedRoundsOnCurrent >= 3) advanceMixedTheoryIfNeeded("Sabit tur", freshBal, unit)
            }
            PlayTheory.RB_MARTINGALE_2X -> {
                progStep++
                val maxAllowed = if (cap > 0) cap else SmartMath.TWO_X_MULTS.size
                if (progStep >= maxAllowed) {
                    appendLog("K/S maks adım ($maxAllowed) kesildi -> 1x")
                    resetProgressionState()
                    advanceMixedTheoryIfNeeded("Kesme", freshBal, unit)
                }
            }
            PlayTheory.PAROLI_1D_2STEP, PlayTheory.PAROLI_RB_3STEP, PlayTheory.SEQ_1324_RB -> {
                paroliStreak = 0
                mixedRoundsOnCurrent++
                if (mixedRoundsOnCurrent >= 3) advanceMixedTheoryIfNeeded("Seri tur", freshBal, unit)
            }
            PlayTheory.OSCARS_GRIND_RB -> {
                oscarCycleProfitLei -= lostUnits * unit
                mixedRoundsOnCurrent++
            }
            else -> {}
        }
    }

    private suspend fun pollPassiveHistory(force: Boolean = false) {
        val now = System.currentTimeMillis()
        if (!force && now - lastHistoryReadAtMs < 4200L) return
        lastHistoryReadAtMs = now
        val history = readCurrentTableHistory()
        if (history.numbers.isEmpty()) return
        if (lastRecordedStripHead.isEmpty()) {
            BiasLabStats.seedIfEmpty(this, history.numbers)
            lastRecordedStripHead = history.numbers.take(6)
            return
        }
        val newNums = SmartMath.detectNewHistoryNumbers(lastRecordedStripHead, history.numbers)
        if (newNums.isNotEmpty()) {
            newNums.asReversed().forEach { num ->
                BiasLabStats.recordSpin(this, num)
                PhysicsHub.onNewSpinResult(num)
            }
            lastRecordedStripHead = history.numbers.take(6)
            val added = newNums.joinToString(",")
            appendLog("Şerit +$added (Lab N:${BiasLabStats.count(this)})")
        }
    }

    private suspend fun runTablePhysicsAndBrainLoop() {
        var readFailures = 0
        var pendingWaitCount = 0
        var wasBettingClosed = false

        val initSettings = currentSettings()
        if (isCustomStrategyMode() && stratCfg.activeTheory != PlayTheory.OBSERVER_LAB) {
            val missingBefore = requiredKeysForActiveMode(initSettings)
            if (missingBefore.isNotEmpty()) {
                statusText.text = "Eksik noktalar bulundu, masa otomatik kalibre ediliyor..."
                appendLog("Oto ilk kalibrasyon: ${missingBefore.joinToString(",") { displayPointLabel(it) }}")
                performSilentAutoCalibrate(initSettings, showMarkers = true)
                val missingAfter = requiredKeysForActiveMode(initSettings)
                if (missingAfter.isNotEmpty()) {
                    stopBot("Kalibrasyon eksik: ${missingAfter.joinToString(", ") { displayPointLabel(it) }}")
                    return
                }
            }
        }

        while (scope.isActive && isRunning) {
            val s = currentSettings()
            val unit = stratCfg.effectiveUnit(s)
            val eff = activeEffectiveTheory()
            val pCfg = currentPhysicsCfg()

            // SAF GÖZLEM & SAPMA ÖLÇER (Tek kuruş bahis basmaz!)
            if (stratCfg.activeTheory == PlayTheory.OBSERVER_LAB) {
                pollPassiveHistory(force = true)
                val r = BiasLabStats.buildReport(this)
                statusText.text = "GÖZLEM N:${r.n} | Düz p=%.2f | R=%.2f (p=%.2f)".format(r.pDozen, r.rayleighAllR, r.rayleighAllP)
                if (lastKnownBalance > 0.0) updateStatsUi(lastKnownBalance)
                else updateHeaderSummary()
                delay(3200L)
                continue
            }

            val estStake = if (lastPlacedTotalBet > 0.0) lastPlacedTotalBet else (2.0 * currentMultiplier * unit)
            val screenData = readBalanceAndState(s)

            if (screenData.connectionError) {
                stopBot("Bağlantı/Oturum uyarısı")
                return
            }

            if (screenData.bettingClosed) {
                if (!wasBettingClosed) {
                    PhysicsHub.onBettingClosedObserved()
                    wasBettingClosed = true
                    pollPassiveHistory(force = true)
                }
                if (hasPendingBet) sawBettingCloseSinceBet = true
                statusText.text = if (isCustomStrategyMode()) {
                    "Çark dönüyor... | ${eff.shortTag} (${currentMultiplier}x) | Lab N:${BiasLabStats.count(this)}"
                } else {
                    "Bahisler kapalı | ${PhysicsHub.telemetry.statusNote}"
                }
                delay(2000L)
                continue
            }
            if (wasBettingClosed) {
                wasBettingClosed = false
                pollPassiveHistory(force = true)
            }

            // =================================================================
            // ÖZEL STRATEJİ MOTORU (v6.0: Tekli Modlar + Karışık Sistem)
            // =================================================================
            if (isCustomStrategyMode()) {
                val safeBal = acceptSanityCheckedBalance(screenData.balance, estStake)
                if (safeBal == null) {
                    readFailures++
                    statusText.text = "${eff.shortTag}: Bakiye doğrulanıyor ($readFailures)..."
                    delay(1600L)
                    continue
                }
                readFailures = 0
                if (sessionStartBalance <= 0.0 && !isExternalPendingBet) {
                    resetSessionStats(safeBal)
                    StrategyEngine.resetSession(safeBal)
                }

                val betBox = screenData.betBox
                val confirmedActiveBet = if (betBox.state == BetBoxState.ACTIVE_BET) betBox.amount else null

                if (hasPendingBet) {
                    val elapsedSec = (System.currentTimeMillis() - betPlacedAtMs) / 1000L
                    if (confirmedActiveBet != null && confirmedActiveBet >= 0.09) sawActiveBetOnTable = true

                    val betCleared = elapsedSec >= 7L &&
                        (sawActiveBetOnTable || sawBettingCloseSinceBet) &&
                        (betBox.state == BetBoxState.LAST_WIN ||
                            (betBox.state == BetBoxState.ACTIVE_BET && (betBox.amount ?: 0.0) <= 0.01))
                    val wonEarly = elapsedSec >= 7L &&
                        (betBox.state != BetBoxState.ACTIVE_BET || (betBox.amount ?: 0.0) <= 0.01) &&
                        !isExternalPendingBet &&
                        safeBal > balanceBeforeBet + 0.05
                    val closedThenOpened = sawBettingCloseSinceBet && elapsedSec >= 5L
                    val maxWaitSec = if (confirmedActiveBet != null && confirmedActiveBet >= 0.09) 65L else 42L
                    val spinFinished = closedThenOpened || betCleared || wonEarly || elapsedSec >= maxWaitSec

                    if (!spinFinished) {
                        pollPassiveHistory(force = false)
                        val tag = if (isExternalPendingBet) "Dış bahis" else "Bahis"
                        val bInfo = if (lastPlacedTotalBet > 0.0) " | $tag: %.2f".format(lastPlacedTotalBet) else ""
                        statusText.text = "${eff.shortTag}: Tur bekleniyor (${elapsedSec}sn)$bInfo"
                        delay(1800L)
                        continue
                    }

                    if (isExternalPendingBet) {
                        delay(1200L)
                        val afterExt = readBalanceAndState(s)
                        if (afterExt.bettingClosed ||
                            (afterExt.betBox.state == BetBoxState.ACTIVE_BET && (afterExt.betBox.amount ?: 0.0) >= 0.09)
                        ) {
                            sawBettingCloseSinceBet = afterExt.bettingClosed
                            delay(1500L)
                            continue
                        }
                        val extBal = acceptSanityCheckedBalance(afterExt.balance, estStake) ?: safeBal
                        appendLog("Dış bahis bitti -> ${eff.shortTag} devam ediyor")
                        hasPendingBet = false
                        isExternalPendingBet = false
                        sawBettingCloseSinceBet = false
                        sawActiveBetOnTable = false
                        lastPlacedTotalBet = 0.0
                        updateStatsUi(extBal)
                        delay(800L)
                        continue
                    }

                    if (!wonEarly) delay(1800L)
                    var secondRead = readBalanceAndState(s)
                    if (secondRead.bettingClosed) {
                        sawBettingCloseSinceBet = true
                        delay(1500L)
                        continue
                    }
                    var freshBal = acceptSanityCheckedBalance(secondRead.balance, estStake) ?: safeBal
                    var diff = freshBal - balanceBeforeBet

                    if (diff < -0.001 && secondRead.betBox.state == BetBoxState.LAST_WIN && elapsedSec < 32L) {
                        delay(1600L)
                        val confirmRead = readBalanceAndState(s)
                        if (!confirmRead.bettingClosed) {
                            secondRead = confirmRead
                            freshBal = acceptSanityCheckedBalance(confirmRead.balance, estStake) ?: freshBal
                            diff = freshBal - balanceBeforeBet
                        }
                    }

                    pollPassiveHistory(force = true)

                    when {
                        diff > 0.001 -> {
                            val tag = if (eff.isTwoDozen) "T${dozenStep + 1}/9" else lastBetTargetLabel
                            sessionSpins++; sessionWins++
                            if (eff.isTwoDozen) {
                                val nextUnits = currentMultiplier
                                appendLog("$tag KAZANÇ +%.2f (%s %dx)".format(diff, eff.shortTag, nextUnits))
                                if (stratCfg.dozenPattern == DozenPattern.CYCLE_9) dozenStep = (dozenStep + 1) % dozenCyclePairs.size
                            } else {
                                appendLog("$tag KAZANÇ +%.2f (%s %dx)".format(diff, eff.shortTag, currentMultiplier))
                            }
                            onCustomWin(eff, freshBal, unit)
                            consecutiveRejectedBets = 0
                            consecutiveMissedBets = 0
                        }
                        diff < -0.001 -> {
                            val lostUnits = max(1, (abs(diff) / unit).roundToInt())
                            val tag = if (eff.isTwoDozen) "T${dozenStep + 1}/9" else lastBetTargetLabel
                            sessionSpins++; sessionLosses++
                            if (stratCfg.dozenPattern == DozenPattern.CYCLE_9 && eff.isTwoDozen) {
                                dozenStep = (dozenStep + 1) % dozenCyclePairs.size
                            }
                            onCustomLoss(eff, lostUnits, freshBal, unit)
                            val nextTag = if (activeEffectiveTheory().isTwoDozen) {
                                "${SmartMath.dozenUnitsPerSide(activeEffectiveTheory(), progStep, cumLossUnits)}x"
                            } else {
                                val g = sessionStartBalance + (if (stratCfg.stopWinLei > 0.0) stratCfg.stopWinLei else 25.0)
                                "${SmartMath.singleTargetUnits(activeEffectiveTheory(), progStep, paroliStreak, freshBal, unit, g, oscarUnits)}x"
                            }
                            appendLog("$tag KAYIP %.2f -> sonraki $nextTag".format(diff))
                            consecutiveRejectedBets = 0
                            consecutiveMissedBets = 0
                        }
                        else -> {
                            consecutiveRejectedBets++
                            chipSelectedOnCurrentTable = false
                            appendLog("Bakiye değişmedi ($consecutiveRejectedBets/2), tekrar deneniyor")
                            if (consecutiveRejectedBets >= 2) {
                                consecutiveRejectedBets = 0
                                appendLog("Oto yeniden kalibrasyon yapılıyor...")
                                statusText.text = "Masa yeniden kalibre ediliyor..."
                                performSilentAutoCalibrate(s, showMarkers = true)
                            }
                        }
                    }

                    hasPendingBet = false
                    isExternalPendingBet = false
                    sawBettingCloseSinceBet = false
                    sawActiveBetOnTable = false
                    lastPlacedTotalBet = 0.0
                    updateStatsUi(freshBal)

                    // Kâr Al / Zarar Durdur kontrolü
                    val stopMsg = checkStopWinLoss(freshBal)
                    if (stopMsg != null) {
                        stopBot(stopMsg)
                        return
                    }
                    delay(900L)
                    continue
                }

                // Aktif 'PARIU TOTAL' varsa dokunma, bitmesini bekle
                if (betBox.state == BetBoxState.ACTIVE_BET &&
                    confirmedActiveBet != null &&
                    confirmedActiveBet in 0.09..(safeBal * 5.0 + 100.0)
                ) {
                    appendLog("Aktif PARIU TOTAL (%.2f) bekleniyor (döngü korunacak)".format(confirmedActiveBet))
                    isExternalPendingBet = true
                    lastPlacedTotalBet = confirmedActiveBet
                    hasPendingBet = true
                    sawActiveBetOnTable = true
                    sawBettingCloseSinceBet = false
                    betPlacedAtMs = System.currentTimeMillis()
                    statusText.text = "${eff.shortTag}: Dış bahis (%.2f) bekleniyor...".format(confirmedActiveBet)
                    delay(1800L)
                    continue
                }

                updateStatsUi(safeBal)

                val preStop = checkStopWinLoss(safeBal)
                if (preStop != null) {
                    stopBot(preStop)
                    return
                }

                val betStartForVerify = if (betBox.state == BetBoxState.ACTIVE_BET) {
                    (betBox.amount ?: 0.0).coerceAtLeast(0.0)
                } else 0.0

                // Bahis yerleşimi (Çift Düzine vs Tek Kutu)
                val placement: PlacementResult
                if (eff.isTwoDozen) {
                    val unitsPer = SmartMath.dozenUnitsPerSide(eff, progStep, cumLossUnits)
                    val neededBalance = 2.0 * unitsPer * unit
                    checkOverbetBrake(neededBalance, safeBal, eff)?.let { brakeMsg ->
                        stopBot(brakeMsg)
                        return
                    }
                    if (safeBal + 0.001 < neededBalance) {
                        if (stratCfg.activeTheory == PlayTheory.MIXED_SMART && stratCfg.smartGuardEnabled && safeBal >= 2.0 * unit) {
                            advanceMixedTheoryIfNeeded("Bakiye koruma", safeBal, unit)
                            delay(400L)
                            continue
                        }
                        stopBot("Yetersiz bakiye (Gerekli: %.2f, Mevcut: %.2f)".format(neededBalance, safeBal))
                        return
                    }
                    val pair = currentDozenPair()
                    currentMultiplier = unitsPer
                    lastBetTargetLabel = "${dozenLabel(pair.first)}+${dozenLabel(pair.second)}"
                    val msg = "${eff.shortTag} T${dozenStep + 1}/9: $lastBetTargetLabel (${unitsPer}x = %.2f)".format(neededBalance)
                    statusText.text = "Basılıyor -> $msg"
                    appendLog("Başlıyor $msg")

                    placement = placeDozenPairVerified(
                        d1Key = pair.first,
                        d2Key = pair.second,
                        chipTaps = unitsPer,
                        unit = unit,
                        s = s,
                        balStart = safeBal,
                        betStart = betStartForVerify
                    )
                } else {
                    val targetKey = if (eff == PlayTheory.PAROLI_1D_2STEP) pickParoliDozen() else pickRbTarget()
                    val targetGoal = sessionStartBalance + (if (stratCfg.stopWinLei > 0.0) stratCfg.stopWinLei else 25.0)
                    val units = SmartMath.singleTargetUnits(eff, progStep, paroliStreak, safeBal, unit, targetGoal, oscarUnits)
                    val neededBalance = units * unit
                    checkOverbetBrake(neededBalance, safeBal, eff)?.let { brakeMsg ->
                        stopBot(brakeMsg)
                        return
                    }
                    if (units <= 0 || safeBal + 0.001 < neededBalance) {
                        stopBot("Yetersiz bakiye (Gerekli: %.2f, Mevcut: %.2f)".format(neededBalance, safeBal))
                        return
                    }
                    if (units > 15 && !stratCfg.useMultiChip) {
                        appendLog("Uyarı: $units tık gerekiyor! Hızlı basım için 'Çoklu Fiş' aç")
                    }
                    currentMultiplier = units
                    lastBetTargetLabel = targetLabel(targetKey)
                    val msg = "${eff.shortTag}: $lastBetTargetLabel (${units}x = %.2f)".format(neededBalance)
                    statusText.text = "Basılıyor -> $msg"
                    appendLog("Başlıyor $msg")

                    placement = placeSingleTargetVerified(
                        targetKey = targetKey,
                        chipTaps = units,
                        unit = unit,
                        s = s,
                        balStart = safeBal,
                        betStart = betStartForVerify
                    )
                }

                if (placement.totalPlaced > 0.001 || placement.bettingClosed) {
                    sessionTotalWagered += placement.totalPlaced
                    balanceBeforeBet = safeBal
                    lastPlacedTotalBet = placement.totalPlaced
                    isExternalPendingBet = false
                    hasPendingBet = true
                    sawActiveBetOnTable = placement.totalPlaced >= 0.09
                    sawBettingCloseSinceBet = placement.bettingClosed
                    betPlacedAtMs = System.currentTimeMillis()
                    consecutiveMissedBets = 0
                    val statusTag = when {
                        eff.isTwoDozen && placement.d1Ok && placement.d2Ok -> "2 DÜZİNE TAMAM (%.2f)".format(placement.totalPlaced)
                        eff.isTwoDozen && placement.d1Ok && !placement.d2Ok -> "SADECE 1. KUTU BASILDI (%.2f)".format(placement.totalPlaced)
                        !eff.isTwoDozen && placement.d1Ok -> "$lastBetTargetLabel TAMAM (%.2f)".format(placement.totalPlaced)
                        else -> "Bahisler kapandı (%.2f)".format(placement.totalPlaced)
                    }
                    statusText.text = "${eff.shortTag}: $statusTag"
                    appendLog(statusTag)
                } else {
                    consecutiveMissedBets++
                    appendLog("Bahis masaya düşmedi ($consecutiveMissedBets/3)")
                    statusText.text = "Dokunuş algılanmadı, tekrar deneniyor..."
                    if (consecutiveMissedBets >= 3) {
                        consecutiveMissedBets = 0
                        appendLog("3 deneme başarısız -> Oto yeniden kalibre")
                        performSilentAutoCalibrate(s, showMarkers = true)
                    }
                }
                delay(1200L)
                continue
            }

            // =================================================================
            // NORMAL v5 FİZİK & OTONOM BEYİN DÖNGÜSÜ
            // =================================================================
            val history = readCurrentTableHistory()
            val head4 = history.numbers.take(4)
            if (head4.isNotEmpty() && head4 != lastRecordedStripHead) {
                if (lastRecordedStripHead.isNotEmpty()) {
                    val newNums = SmartMath.detectNewHistoryNumbers(lastRecordedStripHead, history.numbers)
                    newNums.asReversed().forEach {
                        PhysicsHub.onNewSpinResult(it)
                        BiasLabStats.recordSpin(this, it)
                    }
                    if (newNums.isNotEmpty()) {
                        appendLog("Sonuç #${newNums.first()} -> İkiz (${PhysicsHub.telemetry.twin.recordedSpins} tur)")
                    }
                }
                lastRecordedStripHead = head4
            }

            if (pCfg.signalOnlyMode) {
                val t = PhysicsHub.telemetry
                val bal = screenData.balance ?: lastKnownBalance
                if (bal > 0.0) updateStatsUi(bal)
                statusText.text = when {
                    t.doubleLockConfluence -> {
                        vibrateShort(140L)
                        "★ ÇİFT KİLİT: #${t.ballisticCenterNumber} ±3 komşu!"
                    }
                    t.isLocked && t.ballisticCenterNumber != null ->
                        "SİNYAL [Balistik]: #${t.ballisticCenterNumber} (±${"%.1f".format(t.uncertaintyPockets)} cep)"
                    t.signature.predictedCenterNumber != null ->
                        "SİNYAL [İmza ${t.signature.activeDirection}]: #${t.signature.predictedCenterNumber} (R=${"%.2f".format(t.signature.rayleighR)})"
                    else -> "SİNYAL İZLEME | ${t.twin.verdict}"
                }
                delay(1800L)
                continue
            }

            val balance = acceptSanityCheckedBalance(screenData.balance, s.baseChipValue * 2.0)
            if (balance == null) {
                readFailures++
                statusText.text = "Bakiye okunamadı ($readFailures/3)..."
                delay(2600L)
                continue
            }
            readFailures = 0

            if (StrategyEngine.startBalance <= 0.0) StrategyEngine.resetSession(balance)

            if (hasPendingBet) {
                val diff = balance - balanceBeforeBet
                if (abs(diff) > 0.001) {
                    val netUnits = (diff / s.baseChipValue).roundToInt()
                    StrategyEngine.recordOutcome(won = diff > 0.0, netProfitUnits = netUnits, settings = s)
                    appendLog(if (diff > 0) "Kazanç: +%.2f".format(diff) else "Kayıp: %.2f".format(diff))
                    hasPendingBet = false; pendingWaitCount = 0
                } else {
                    pendingWaitCount++
                    if (pendingWaitCount >= 4) { hasPendingBet = false; pendingWaitCount = 0 }
                    else { statusText.text = "Sonuç bekleniyor ($pendingWaitCount/4)..."; delay(2600L); continue }
                }
            }

            updateStatsUi(balance)

            val decision = if (s.botMode == BotMode.AUTONOMOUS_BRAIN || s.botMode == BotMode.HYBRID_FIND_AND_STAY) {
                StrategyEngine.nextAutonomousMove(balance, s, history.numbers, history.colors)
            } else {
                StrategyEngine.nextMove(balance, s, history.numbers.firstOrNull())
            }

            if (decision.shouldStop) { stopBot(decision.reason); return }
            if (decision.skipRound) {
                statusText.text = decision.reason
                delay(s.roundDelaySec * 1000L)
                continue
            }

            statusText.text = decision.reason.ifEmpty { decision.summaryLabel() }
            appendLog("${StrategyEngine.liveState.activeBrainTag}: ${decision.summaryLabel()}")
            balanceBeforeBet = balance
            placeOrdersOnTable(decision.orders, s)
            hasPendingBet = true; pendingWaitCount = 0
            delay(jitterDelay(s.roundDelaySec * 1000L, s.naturalTapEnabled))
        }
    }

    private data class PlacementResult(
        val d1Ok: Boolean,
        val d2Ok: Boolean,
        val totalPlaced: Double,
        val bettingClosed: Boolean
    )

    private suspend fun tapAmountOnTarget(
        targetPt: PointF,
        chipTaps: Int,
        unit: Double,
        s: BotSettings,
        selectChipFirst: Boolean
    ) {
        val baseChipPt = BotPrefs.getPoint(this, s.profileId, "chip05", 980f, 1180f)
        val savedDenoms = if (stratCfg.useMultiChip) BotPrefs.getSavedChipDenoms(this, s.profileId) else emptyList()
        val useDecomp = stratCfg.useMultiChip && savedDenoms.size >= 2 && chipTaps >= 3
        val plan: List<Pair<PointF, Int>> = if (useDecomp) {
            StrategyEngine.decomposeAmountToChips(chipTaps * unit, savedDenoms, baseChipPt, unit)
        } else emptyList()

        val chipHits = if (useDecomp && plan.isNotEmpty()) plan.map { it.first }
        else if (selectChipFirst && stratCfg.tapChipInCustomMode && BotPrefs.hasPoint(this, s.profileId, "chip05")) listOf(baseChipPt)
        else emptyList()

        val needHide = (pointOverlapsOverlay(targetPt.x, targetPt.y) ||
            chipHits.any { pointOverlapsOverlay(it.x, it.y) }) &&
            overlayView?.visibility == View.VISIBLE

        if (needHide) {
            overlayView?.visibility = View.INVISIBLE
            delay(110L)
        }
        try {
            if (useDecomp && plan.isNotEmpty()) {
                for ((cPt, cnt) in plan) {
                    if (!isRunning) return
                    performSafeTap(cPt.x, cPt.y, natural = false, holdMs = 85L)
                    delay(260L)
                    val gapMs = if (cnt >= 5) 170L else 230L
                    repeat(cnt) { idx ->
                        if (!isRunning) return
                        val ok = performSafeTap(targetPt.x, targetPt.y, natural = false, holdMs = 80L)
                        if (!ok && isRunning) {
                            delay(150L)
                            performSafeTap(targetPt.x, targetPt.y, natural = false, holdMs = 95L)
                        }
                        if (idx < cnt - 1) delay(gapMs)
                    }
                    delay(140L)
                }
            } else {
                if (selectChipFirst && stratCfg.tapChipInCustomMode && BotPrefs.hasPoint(this, s.profileId, "chip05")) {
                    performSafeTap(baseChipPt.x, baseChipPt.y, natural = false, holdMs = 90L)
                    delay(350L)
                }
                val gapMs = when {
                    chipTaps >= 16 -> 145L
                    chipTaps >= 5 -> 195L
                    else -> 260L
                }
                repeat(chipTaps) { idx ->
                    if (!isRunning) return
                    val ok = performSafeTap(targetPt.x, targetPt.y, natural = false, holdMs = 80L)
                    if (!ok && isRunning) {
                        delay(150L)
                        performSafeTap(targetPt.x, targetPt.y, natural = false, holdMs = 95L)
                    }
                    if (idx < chipTaps - 1) delay(gapMs)
                }
            }
        } finally {
            if (needHide) overlayView?.visibility = View.VISIBLE
        }
    }

    private fun retryLogSuffix(didSelectChip: Boolean): String =
        if (didSelectChip) "fişle 1 kez tekrar" else "tekrar deneniyor"

    private suspend fun placeSingleTargetVerified(
        targetKey: String,
        chipTaps: Int,
        unit: Double,
        s: BotSettings,
        balStart: Double,
        betStart: Double
    ): PlacementResult {
        val pt = BotPrefs.getPoint(this, s.profileId, targetKey, 280f, 920f)
        val expected = chipTaps * unit
        val maxReasonableDelta = max(expected * 12.0, 250.0)
        fun deltaPlaced(read: ScreenReadResult, refBet: Double, refBal: Double): Double {
            val activeAmt = if (read.betBox.state == BetBoxState.ACTIVE_BET) read.betBox.amount else null
            val rawBetDiff = if (activeAmt != null) (activeAmt - refBet).coerceAtLeast(0.0) else 0.0
            val byBet = if (rawBetDiff <= maxReasonableDelta) rawBetDiff else 0.0
            val rawBalDiff = if (read.balance != null && read.balance <= refBal + 0.001) (refBal - read.balance).coerceAtLeast(0.0) else 0.0
            val byBal = if (rawBalDiff <= maxReasonableDelta) rawBalDiff else 0.0
            return max(byBet, byBal)
        }

        tapAmountOnTarget(pt, chipTaps, unit, s, selectChipFirst = true)
        delay(1450L)
        var r = readBalanceAndState(s)
        var placed = deltaPlaced(r, betStart, balStart)
        if (r.bettingClosed) return PlacementResult(placed >= 0.05, true, placed, true)

        if (placed < 0.05 && isRunning) {
            appendLog("${targetLabel(targetKey)} algılanmadı -> ${retryLogSuffix(stratCfg.tapChipInCustomMode)}")
            delay(250L)
            tapAmountOnTarget(pt, chipTaps, unit, s, selectChipFirst = true)
            delay(1450L)
            r = readBalanceAndState(s)
            placed = deltaPlaced(r, betStart, balStart)
            if (r.bettingClosed) return PlacementResult(placed >= 0.05, true, placed, true)
        }

        if (chipTaps >= 2 && unit > 0.0 && placed >= 0.05 && placed < expected * 0.80 && isRunning) {
            val missing = ((expected - placed) / unit).roundToInt().coerceIn(1, chipTaps - 1)
            appendLog("${targetLabel(targetKey)} tamamlanıyor (+$missing fiş)")
            tapAmountOnTarget(pt, missing, unit, s, selectChipFirst = false)
            delay(850L)
            r = readBalanceAndState(s)
            placed = deltaPlaced(r, betStart, balStart)
        }
        return PlacementResult(placed >= 0.05, true, placed, r.bettingClosed)
    }

    private suspend fun placeDozenPairVerified(
        d1Key: String,
        d2Key: String,
        chipTaps: Int,
        unit: Double,
        s: BotSettings,
        balStart: Double,
        betStart: Double
    ): PlacementResult {
        val pt1 = BotPrefs.getPoint(this, s.profileId, d1Key, 280f, 920f)
        val pt2 = BotPrefs.getPoint(this, s.profileId, d2Key, 280f, 1180f)
        val expectedPerDozen = chipTaps * unit

        val maxReasonableDelta = max(expectedPerDozen * 12.0, 250.0)
        fun deltaPlaced(read: ScreenReadResult, refBet: Double, refBal: Double): Double {
            val activeAmt = if (read.betBox.state == BetBoxState.ACTIVE_BET) read.betBox.amount else null
            val rawBetDiff = if (activeAmt != null) (activeAmt - refBet).coerceAtLeast(0.0) else 0.0
            val byBet = if (rawBetDiff <= maxReasonableDelta) rawBetDiff else 0.0
            val rawBalDiff = if (read.balance != null && read.balance <= refBal + 0.001) (refBal - read.balance).coerceAtLeast(0.0) else 0.0
            val byBal = if (rawBalDiff <= maxReasonableDelta) rawBalDiff else 0.0
            return max(byBet, byBal)
        }

        // 1. ADIM: İlk düzine (950ms ilk doğrulama gecikmesi erken 'algılanmadı' tekrarını önler)
        tapAmountOnTarget(pt1, chipTaps, unit, s, selectChipFirst = true)
        delay(1450L)
        var r1 = readBalanceAndState(s)
        var d1Placed = deltaPlaced(r1, betStart, balStart)
        if (r1.bettingClosed) return PlacementResult(d1Placed >= 0.05, false, d1Placed, true)

        if (d1Placed < 0.05 && isRunning) {
            appendLog("${dozenLabel(d1Key)} algılanmadı -> ${retryLogSuffix(stratCfg.tapChipInCustomMode)}")
            delay(250L)
            tapAmountOnTarget(pt1, chipTaps, unit, s, selectChipFirst = true)
            delay(900L)
            r1 = readBalanceAndState(s)
            d1Placed = deltaPlaced(r1, betStart, balStart)
            if (r1.bettingClosed) return PlacementResult(d1Placed >= 0.05, false, d1Placed, true)
        }
        if (d1Placed < 0.05) return PlacementResult(false, false, 0.0, false)

        if (chipTaps >= 2 && unit > 0.0 && d1Placed < expectedPerDozen * 0.80 && isRunning) {
            val missing = ((expectedPerDozen - d1Placed) / unit).roundToInt().coerceIn(1, chipTaps - 1)
            appendLog("${dozenLabel(d1Key)} tamamlanıyor (+$missing fiş)")
            tapAmountOnTarget(pt1, missing, unit, s, selectChipFirst = false)
            delay(850L)
            r1 = readBalanceAndState(s)
            d1Placed = deltaPlaced(r1, betStart, balStart)
            if (r1.bettingClosed) return PlacementResult(true, false, d1Placed, true)
        }

        val r1ActiveBet = if (r1.betBox.state == BetBoxState.ACTIVE_BET) (r1.betBox.amount ?: 0.0) else 0.0
        val betAfterD1 = max(betStart + d1Placed, r1ActiveBet)
        val balAfterD1 = r1.balance?.takeIf { abs(it - balStart) <= maxReasonableDelta } ?: (balStart - d1Placed).coerceAtLeast(0.0)

        // 2. ADIM: İkinci düzine
        delay(360L)
        if (!isRunning) return PlacementResult(true, false, d1Placed, false)
        tapAmountOnTarget(pt2, chipTaps, unit, s, selectChipFirst = false)
        delay(1450L)
        var r2 = readBalanceAndState(s)
        var d2Placed = deltaPlaced(r2, betAfterD1, balAfterD1)
        if (r2.bettingClosed) return PlacementResult(true, d2Placed >= 0.05, d1Placed + d2Placed, true)

        if (d2Placed < 0.05 && isRunning) {
            appendLog("${dozenLabel(d2Key)} algılanmadı -> ${retryLogSuffix(stratCfg.tapChipInCustomMode)}")
            delay(250L)
            tapAmountOnTarget(pt2, chipTaps, unit, s, selectChipFirst = true)
            delay(900L)
            r2 = readBalanceAndState(s)
            d2Placed = deltaPlaced(r2, betAfterD1, balAfterD1)
            if (r2.bettingClosed) return PlacementResult(true, d2Placed >= 0.05, d1Placed + d2Placed, true)
        }
        if (chipTaps >= 2 && unit > 0.0 && d2Placed >= 0.05 && d2Placed < expectedPerDozen * 0.80 && isRunning) {
            val missing = ((expectedPerDozen - d2Placed) / unit).roundToInt().coerceIn(1, chipTaps - 1)
            appendLog("${dozenLabel(d2Key)} tamamlanıyor (+$missing fiş)")
            tapAmountOnTarget(pt2, missing, unit, s, selectChipFirst = false)
            delay(850L)
            r2 = readBalanceAndState(s)
            d2Placed = deltaPlaced(r2, betAfterD1, balAfterD1)
        }

        val totalPlaced = max(deltaPlaced(r2, betStart, balStart), d1Placed + d2Placed)
        if (s.autoSpinEnabled && BotPrefs.hasPoint(this, s.profileId, "SPIN_BTN") && isRunning) {
            delay(320L)
            val sp = BotPrefs.getPoint(this, s.profileId, "SPIN_BTN", 940f, 1750f)
            performSafeTap(sp.x, sp.y, natural = false, holdMs = 90L)
        }
        return PlacementResult(true, d2Placed >= 0.05, totalPlaced, r2.bettingClosed)
    }

    private suspend fun placeOrdersOnTable(orders: List<BetOrder>, s: BotSettings) {
        val baseChipPt = BotPrefs.getPoint(this, s.profileId, "chip05", 980f, 1180f)
        val savedDenoms = if (s.autoMultiChip) BotPrefs.getSavedChipDenoms(this, s.profileId) else emptyList()

        for (order in orders) {
            val targetPt = BotPrefs.getPoint(this, s.profileId, order.betType.name, 540f, 920f)
            if (s.autoMultiChip && savedDenoms.size >= 2 && order.chipTaps >= 3) {
                val plan = StrategyEngine.decomposeAmountToChips(order.chipTaps * s.baseChipValue, savedDenoms, baseChipPt, s.baseChipValue)
                for ((chipPt, tapCount) in plan) {
                    if (!isRunning) return
                    performSafeTap(chipPt.x, chipPt.y, s.naturalTapEnabled)
                    delay(jitterDelay(200L, s.naturalTapEnabled))
                    repeat(tapCount) {
                        if (!isRunning) return
                        performSafeTap(targetPt.x, targetPt.y, s.naturalTapEnabled)
                        delay(jitterDelay(150L, s.naturalTapEnabled))
                    }
                }
            } else {
                if (s.tapChipEveryRound || !chipSelectedOnCurrentTable) {
                    if (BotPrefs.hasPoint(this, s.profileId, "chip05")) {
                        performSafeTap(baseChipPt.x, baseChipPt.y, s.naturalTapEnabled)
                        chipSelectedOnCurrentTable = true
                        delay(jitterDelay(210L, s.naturalTapEnabled))
                    }
                }
                repeat(order.chipTaps) {
                    if (!isRunning) return
                    performSafeTap(targetPt.x, targetPt.y, s.naturalTapEnabled)
                    delay(jitterDelay(150L, s.naturalTapEnabled))
                }
            }
        }
        if (s.autoSpinEnabled && BotPrefs.hasPoint(this, s.profileId, "SPIN_BTN")) {
            delay(jitterDelay(300L, s.naturalTapEnabled))
            val sp = BotPrefs.getPoint(this, s.profileId, "SPIN_BTN", 940f, 1750f)
            performSafeTap(sp.x, sp.y, s.naturalTapEnabled)
        }
    }

    private suspend fun readCurrentTableHistory(): UniversalTableScanner.HistoryRead {
        val fullBmp = captureFullScreen(hidePanel = false)
            ?: return UniversalTableScanner.HistoryRead(emptyList(), emptyList())
        return try {
            UniversalTableScanner.readTableHistoryStrip(fullBmp, recognizer)
        } finally {
            if (!fullBmp.isRecycled) fullBmp.recycle()
        }
    }

    private fun jitterDelay(baseMs: Long, enabled: Boolean): Long {
        if (!enabled) return baseMs
        val d = (baseMs * 0.14).toLong().coerceIn(25L, 500L)
        return (baseMs + Random.nextLong(-d, d + 1)).coerceAtLeast(80L)
    }

    private suspend fun performSafeTap(x: Float, y: Float, natural: Boolean, holdMs: Long = 75L): Boolean {
        val fx = if (natural) (x + Random.nextInt(-4, 5)).coerceAtLeast(2f) else x
        val fy = if (natural) (y + Random.nextInt(-4, 5)).coerceAtLeast(2f) else y
        val dur = if (natural) Random.nextLong(55L, 95L) else holdMs
        val path = Path().apply { moveTo(fx, fy) }
        val gesture = GestureDescription.Builder()
            .addStroke(GestureDescription.StrokeDescription(path, 0, dur))
            .build()
        val ok = withTimeoutOrNull(dur + 650L) {
            suspendCancellableCoroutine<Boolean> { cont ->
                val dispatched = dispatchGesture(gesture, object : GestureResultCallback() {
                    override fun onCompleted(gestureDescription: GestureDescription?) {
                        if (cont.isActive) cont.resume(true)
                    }
                    override fun onCancelled(gestureDescription: GestureDescription?) {
                        if (cont.isActive) cont.resume(false)
                    }
                }, null)
                if (!dispatched && cont.isActive) cont.resume(false)
            }
        } ?: false
        delay(65L)
        return ok
    }

    private data class ScreenReadResult(
        val balance: Double?,
        val betTotal: Double? = null,
        val betBox: BetBoxRead = BetBoxRead(BetBoxState.UNKNOWN, null),
        val bettingClosed: Boolean = false,
        val connectionError: Boolean = false
    )

    private suspend fun readBalanceAndState(settings: BotSettings): ScreenReadResult {
        val fullBmp = captureFullScreen(hidePanel = false) ?: return ScreenReadResult(null)
        try {
            val balCenter = BotPrefs.getPoint(this, settings.profileId, "BAL_CENTER", fullBmp.width * 0.10f, fullBmp.height * 0.84f)
            val parsedBal = readMoneyAtPoint(fullBmp, balCenter, preferBal = true)

            val pariuCenter = UniversalTableScanner.getSavedPariuPoint(this, settings.profileId)
                ?: PointF(fullBmp.width * 0.90f, fullBmp.height * 0.845f)
            val betBoxRead = readBetAreaWithLabel(fullBmp, pariuCenter)
            val parsedBetTotal = when (betBoxRead.state) {
                BetBoxState.ACTIVE_BET -> betBoxRead.amount
                BetBoxState.LAST_WIN -> 0.0
                BetBoxState.UNKNOWN -> null
            }

            val midTop = (fullBmp.height * 0.16f).toInt().coerceIn(0, fullBmp.height - 1)
            val midH = (fullBmp.height * 0.50f).toInt().coerceAtMost(fullBmp.height - midTop).coerceAtLeast(1)
            val midCrop = Bitmap.createBitmap(fullBmp, 0, midTop, fullBmp.width, midH)
            val midTxt = UniversalTableScanner.normalizeAsciiUpper(recognizeText(midCrop)?.text ?: "")
            midCrop.recycle()

            val connErr = midTxt.contains("DISCONNECT") ||
                    midTxt.contains("CONNECTION LOST") ||
                    midTxt.contains("BAGLANTI") ||
                    midTxt.contains("DECONECTAT")

            val isExplicitOpen = midTxt.contains("PLASATI") ||
                    midTxt.contains("PLACE YOUR BET") ||
                    midTxt.contains("BAHIS YAP")

            val isExplicitClosed = midTxt.contains("NO MORE BET") ||
                    midTxt.contains("BAHISLER KAP") ||
                    midTxt.contains("PARIURI INCHIS") ||
                    midTxt.contains("PARIURILE INCHIS") ||
                    midTxt.contains("NU MAI SUNT PARIURI") ||
                    midTxt.contains("BETS CLOSED") ||
                    midTxt.contains("ASTEPTATI URMATORUL") ||
                    midTxt.contains("WAIT FOR NEXT")

            val closed = isExplicitClosed && !isExplicitOpen
            return ScreenReadResult(parsedBal, parsedBetTotal, betBoxRead, closed, connErr)
        } catch (_: Exception) {
            return ScreenReadResult(null)
        } finally {
            if (!fullBmp.isRecycled) fullBmp.recycle()
        }
    }

    private suspend fun readMoneyAtPoint(fullBmp: Bitmap, center: PointF, preferBal: Boolean): Double? {
        val left = (center.x.toInt() - 185).coerceIn(0, fullBmp.width - 1)
        val top = (center.y.toInt() - 46).coerceIn(0, fullBmp.height - 1)
        val width = 370.coerceAtMost(fullBmp.width - left).coerceAtLeast(1)
        val height = 92.coerceAtMost(fullBmp.height - top).coerceAtLeast(1)
        val rawCrop = Bitmap.createBitmap(fullBmp, left, top, width, height)
        val scaled = Bitmap.createScaledBitmap(rawCrop, width * 2, height * 2, true)
        rawCrop.recycle()
        val enhanced = UniversalTableScanner.enhanceContrastPublic(scaled)
        scaled.recycle()
        val vt = try {
            recognizeText(enhanced)
        } finally {
            if (!enhanced.isRecycled) enhanced.recycle()
        }
        return extractClosestAmount(vt, (center.x - left) * 2f, (center.y - top) * 2f, preferBal)
    }

    private suspend fun classifyBetBox(
        bmp: Bitmap,
        targetX: Float,
        targetY: Float
    ): BetBoxRead {
        val vt = recognizeText(bmp) ?: return BetBoxRead(BetBoxState.UNKNOWN, null)
        val scaledH = bmp.height.toFloat()

        val labelBuf = StringBuilder()
        val amountCandidates = mutableListOf<Pair<Float, Double>>()

        for (b in vt.textBlocks) for (l in b.lines) {
            val box = l.boundingBox ?: continue
            val norm = UniversalTableScanner.normalizeAsciiUpper(l.text)
            if (norm.contains("AU CASTIG") || norm.contains("CASTIGAT") || norm.contains("MUST WIN")) continue

            val cy = box.exactCenterY()
            if (cy < scaledH * 0.49f) {
                labelBuf.append(' ').append(norm)
            } else {
                val v = UniversalTableScanner.parseRawAmount(l.text)
                if (v != null) {
                    val dist = hypot(box.exactCenterX() - targetX, cy - targetY)
                    amountCandidates.add(Pair(dist, v))
                }
            }
        }

        val labelTxt = labelBuf.toString()
        val isLastWin = labelTxt.contains("ULTIMUL") ||
                labelTxt.contains("CASTIG") ||
                labelTxt.contains("GASTIG") ||
                labelTxt.contains("LAST WIN") ||
                labelTxt.contains("LAST") ||
                labelTxt.contains("WIN") ||
                labelTxt.contains("KAZAN")
        if (isLastWin) {
            return BetBoxRead(BetBoxState.LAST_WIN, 0.0)
        }

        val isActiveBetLabel = labelTxt.contains("PARIU") ||
                labelTxt.contains("TOTAL") ||
                labelTxt.contains("TOTAI") ||
                labelTxt.contains("BET") ||
                labelTxt.contains("BAHIS")
        if (isActiveBetLabel) {
            val bestAmt = amountCandidates.minByOrNull { it.first }?.second
            return BetBoxRead(BetBoxState.ACTIVE_BET, bestAmt)
        }

        return BetBoxRead(BetBoxState.UNKNOWN, null)
    }

    private suspend fun readBetAreaWithLabel(fullBmp: Bitmap, center: PointF): BetBoxRead {
        val w = fullBmp.width
        val h = fullBmp.height
        val left = (w * 0.56f).toInt().coerceIn(0, w - 40)
        val width = (w - left).coerceAtLeast(40)

        val isStandardBottomBar = center.y in (h * 0.80f)..(h * 0.87f)
        val top = if (isStandardBottomBar) {
            max((h * 0.810f).toInt(), center.y.toInt() - (h * 0.042f).toInt())
        } else {
            (center.y.toInt() - (h * 0.042f).toInt())
        }.coerceIn(0, h - 40)
        val bottom = if (isStandardBottomBar) {
            min((h * 0.862f).toInt(), center.y.toInt() + (h * 0.022f).toInt())
        } else {
            (center.y.toInt() + (h * 0.024f).toInt())
        }.coerceIn(top + 40, h)
        val height = (bottom - top).coerceAtLeast(40)

        val rawCrop = Bitmap.createBitmap(fullBmp, left, top, width, height)
        val scaled = Bitmap.createScaledBitmap(rawCrop, width * 2, height * 2, true)
        rawCrop.recycle()

        val targetX = (center.x - left) * 2f
        val targetY = (center.y - top) * 2f

        val enhanced = UniversalTableScanner.enhanceContrastPublic(scaled)
        val firstTry = try {
            classifyBetBox(enhanced, targetX, targetY)
        } finally {
            if (!enhanced.isRecycled) enhanced.recycle()
        }
        val finalRead = if (firstTry.state != BetBoxState.UNKNOWN) {
            firstTry
        } else {
            classifyBetBox(scaled, targetX, targetY)
        }
        if (!scaled.isRecycled) scaled.recycle()
        return finalRead
    }

    private fun extractClosestAmount(visionText: Text?, targetX: Float, targetY: Float, preferBal: Boolean): Double? {
        if (visionText == null) return null
        val list = mutableListOf<Pair<Float, Double>>()
        for (b in visionText.textBlocks) for (l in b.lines) {
            val v = if (preferBal) UniversalTableScanner.parseSingleLineBalance(l.text)
            else UniversalTableScanner.parseRawAmount(l.text)
            if (v == null) continue
            val box = l.boundingBox
            val dist = if (box != null) hypot(box.exactCenterX() - targetX, box.exactCenterY() - targetY) else 9999f
            list.add(Pair(dist, v))
        }
        return list.minByOrNull { it.first }?.second
    }

    private suspend fun captureFullScreen(hidePanel: Boolean): Bitmap? {
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.R) return null
        val elapsed = System.currentTimeMillis() - lastScreenshotAt
        if (elapsed < 1120L) delay(1120L - elapsed)
        val hadCurtain = curtainView?.visibility == View.VISIBLE
        if (hadCurtain) curtainView?.visibility = View.INVISIBLE
        if (hidePanel) overlayView?.visibility = View.INVISIBLE
        if (hadCurtain || hidePanel) delay(220L)

        val result = suspendCancellableCoroutine<Bitmap?> { cont ->
            lastScreenshotAt = System.currentTimeMillis()
            takeScreenshot(Display.DEFAULT_DISPLAY, mainExecutor, object : TakeScreenshotCallback {
                override fun onSuccess(s: ScreenshotResult) {
                    var sw: Bitmap? = null
                    try {
                        val hw = Bitmap.wrapHardwareBuffer(s.hardwareBuffer, s.colorSpace)
                        sw = hw?.copy(Bitmap.Config.ARGB_8888, false)
                        hw?.recycle()
                    } catch (_: Exception) { sw = null }
                    finally { runCatching { s.hardwareBuffer.close() } }
                    if (cont.isActive) cont.resume(sw)
                }
                override fun onFailure(errorCode: Int) { if (cont.isActive) cont.resume(null) }
            })
        }
        if (hidePanel) overlayView?.visibility = View.VISIBLE
        if (hadCurtain) curtainView?.visibility = View.VISIBLE
        return result
    }

    private suspend fun recognizeText(bitmap: Bitmap): Text? =
        suspendCancellableCoroutine { cont ->
            recognizer.process(InputImage.fromBitmap(bitmap, 0))
                .addOnSuccessListener { if (cont.isActive) cont.resume(it) }
                .addOnFailureListener { if (cont.isActive) cont.resume(null) }
        }

    override fun onAccessibilityEvent(event: AccessibilityEvent?) {}
    override fun onInterrupt() { stopBot("Servis kesildi") }

    override fun onDestroy() {
        instance = null
        super.onDestroy()
        stopBot()
        radarRefreshJob?.cancel()
        scope.cancel()
        listOf(
            overlayView, calibView, previewView, curtainView,
            blackBoxView, strategyDialogView, biasLabView, radarOverlayView, ellipseCalibView
        ).forEach { v -> v?.let { runCatching { windowManager?.removeView(it) } } }
    }
}

// =============================================================================
// 37 CEPLİ CANLI AVRUPA ÇARKI RADARI (CANVAS HUD)
// =============================================================================
class WheelRadarView(context: Context) : View(context) {
    private var telemetry: PhysicsTelemetry = PhysicsTelemetry()

    private val bgPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply { color = Color.parseColor("#FF0F172A") }
    private val ringPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply { style = Paint.Style.STROKE; strokeWidth = 3f; color = Color.parseColor("#334155") }
    private val pocketPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply { style = Paint.Style.FILL }
    private val highlightPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply { style = Paint.Style.STROKE; strokeWidth = 10f; color = Color.parseColor("#FACC15") }
    private val sigPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply { style = Paint.Style.STROKE; strokeWidth = 6f; color = Color.parseColor("#38BDF8") }
    private val ballPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply { style = Paint.Style.FILL; color = Color.WHITE }
    private val txtPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
        color = Color.WHITE; textSize = 16f; textAlign = Paint.Align.CENTER; typeface = Typeface.DEFAULT_BOLD
    }
    private val centerTxt = Paint(Paint.ANTI_ALIAS_FLAG).apply {
        color = Color.parseColor("#4ADE80"); textSize = 26f; textAlign = Paint.Align.CENTER; typeface = Typeface.DEFAULT_BOLD
    }

    fun update(t: PhysicsTelemetry) {
        telemetry = t
        invalidate()
    }

    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)
        val cx = width / 2f
        val cy = height / 2f
        val outerR = min(cx, cy) - 14f
        val pocketR = outerR * 0.78f

        canvas.drawCircle(cx, cy, outerR, bgPaint)
        canvas.drawCircle(cx, cy, outerR, ringPaint)

        val arcSet = telemetry.ballisticArcNumbers.toSet()
        val sigCenter = telemetry.signature.predictedCenterNumber
        val sigSet = sigCenter?.let { EuroWheelMap.neighbors(it, 2).toSet() } ?: emptySet()

        val sweep = 360f / 37f
        for (i in 0 until 37) {
            val num = EuroWheelMap.ORDER[i]
            val angDeg = i * sweep - 90f
            val angRad = Math.toRadians(angDeg.toDouble())
            val px = cx + (pocketR * cos(angRad)).toFloat()
            val py = cy + (pocketR * sin(angRad)).toFloat()

            pocketPaint.color = when {
                num == 0 -> Color.parseColor("#16A34A")
                RouletteMath.isRed(num) -> Color.parseColor("#DC2626")
                else -> Color.parseColor("#1E293B")
            }
            canvas.drawCircle(px, py, 11f, pocketPaint)

            if (num in arcSet) {
                highlightPaint.color = if (telemetry.doubleLockConfluence) Color.parseColor("#22C55E") else Color.parseColor("#FACC15")
                canvas.drawArc(cx - outerR + 6, cy - outerR + 6, cx + outerR - 6, cy + outerR - 6, angDeg - sweep / 2f, sweep, false, highlightPaint)
            }
            if (num in sigSet) {
                canvas.drawArc(cx - pocketR + 18, cy - pocketR + 18, cx + pocketR - 18, cy + pocketR - 18, angDeg - sweep / 2f, sweep, false, sigPaint)
            }
            if (i % 3 == 0 || num == 0 || num == telemetry.ballisticCenterNumber) {
                canvas.drawText(num.toString(), px, py + 5f, txtPaint)
            }
        }

        telemetry.ballAngleRad?.let { bAng ->
            val bx = cx + ((outerR - 6f) * cos(bAng)).toFloat()
            val by = cy + ((outerR - 6f) * sin(bAng)).toFloat()
            canvas.drawCircle(bx, by, 7f, ballPaint)
        }

        val mainNum = telemetry.ballisticCenterNumber ?: telemetry.signature.predictedCenterNumber
        centerTxt.color = when {
            telemetry.doubleLockConfluence -> Color.parseColor("#4ADE80")
            telemetry.isLocked -> Color.parseColor("#FACC15")
            else -> Color.parseColor("#94A3B8")
        }
        canvas.drawText(mainNum?.let { "#$it" } ?: "—", cx, cy + 6f, centerTxt)

        val subPaint = Paint(txtPaint).apply { textSize = 15f; color = if (telemetry.audioImpactFlash) Color.parseColor("#F87171") else Color.parseColor("#CBD5E1") }
        val sub = if (telemetry.isLocked) "±${"%.1f".format(telemetry.uncertaintyPockets)} cep"
        else if (telemetry.audioImpactFlash) "SES DARBE!"
        else "${telemetry.twin.recordedSpins}/20 tur"
        canvas.drawText(sub, cx, cy + 28f, subPaint)
    }
}

// =============================================================================
// AKILLI EVRENSEL MASA TARAYICISI (v5.1)
// - RANSAC kümelemeli 1..36 ızgara kilidi
// - Dikey sol sütun için -90°/+90° döndürülmüş OCR (PRIMUL 12 / AL 2-LEA / PAR...)
// - Renk tabanlı 0 (yeşil) & Kırmızı/Siyah elmas tespiti
// - Etiket kilitli SOLD / PARIU TOTAL (alt promosyon banner'ını yok sayar)
// - Sağ dikey şeritte akıllı Fiş (0,5) bulucu + kontrast artırmalı 2. geçiş
// - Çift bantlı (üst + alt) geçmiş sayı şeridi okuyucu
// =============================================================================
object UniversalTableScanner {

    data class ScanReport(
        val foundCount: Int,
        val detectedBalance: Double?,
        val detectedBetTotal: Double?,
        val summary: String
    )
    data class HistoryRead(val numbers: List<Int>, val colors: List<Char>)
    private data class DetectedToken(val raw: String, val centerX: Float, val centerY: Float, val box: Rect)
    private data class GridNumberToken(val num: Int, val cx: Float, val cy: Float, val h: Float)
    private data class GridFit(val ox: Float, val oy: Float, val cw: Float, val ch: Float, val inliers: Int)

    private enum class HistoryBand { UNKNOWN, TOP, BOTTOM }
    private var cachedHistoryBand: HistoryBand = HistoryBand.UNKNOWN

    private val timeRegex = Regex("""\b\d{1,2}:\d{2}(?::\d{2})?\b""")
    private val longIdRegex = Regex("""\b\d{9,}\b""")
    private val multiplierRegex = Regex("""\d+\s*[xX]\b""")
    private val moneyRegex = Regex("""\d{1,3}(?:[ .,]\d{3})+[.,]\d{1,2}|\d+[.,]\d{1,2}|\d{1,3}(?:[ .,]\d{3})+|\d+""")

    fun getCachedBandLabel(): String = when (cachedHistoryBand) {
        HistoryBand.TOP -> "ÜST"
        HistoryBand.BOTTOM -> "ALT"
        HistoryBand.UNKNOWN -> "OTO"
    }

    fun normalizeAsciiUpper(raw: String): String = raw.uppercase(Locale.ROOT)
        .replace('Î', 'I').replace('İ', 'I').replace('Ă', 'A').replace('Â', 'A')
        .replace('Ş', 'S').replace('Ș', 'S').replace('Ţ', 'T').replace('Ț', 'T')
        .replace('Ğ', 'G').replace('Ü', 'U').replace('Ö', 'O').replace('Ç', 'C')

    private fun savePariuPoint(context: Context, profileId: String, x: Float, y: Float) {
        context.getSharedPreferences("smart_calib_prefs", Context.MODE_PRIVATE).edit()
            .putFloat("pariu_x_$profileId", x)
            .putFloat("pariu_y_$profileId", y)
            .apply()
    }

    fun getSavedPariuPoint(context: Context, profileId: String): PointF? {
        val sp = context.getSharedPreferences("smart_calib_prefs", Context.MODE_PRIVATE)
        if (!sp.contains("pariu_x_$profileId")) return null
        return PointF(sp.getFloat("pariu_x_$profileId", 0f), sp.getFloat("pariu_y_$profileId", 0f))
    }

    private fun rotateBitmap(src: Bitmap, degrees: Float): Bitmap {
        val m = Matrix().apply { postRotate(degrees) }
        return Bitmap.createBitmap(src, 0, 0, src.width, src.height, m, true)
    }

    fun enhanceContrastPublic(src: Bitmap): Bitmap = enhanceContrast(src)

    private fun enhanceContrast(src: Bitmap): Bitmap {
        val out = Bitmap.createBitmap(src.width, src.height, Bitmap.Config.ARGB_8888)
        val c = Canvas(out)
        val contrast = 1.65f
        val translate = (-0.5f * contrast + 0.5f) * 255f
        val cm = ColorMatrix(
            floatArrayOf(
                contrast, 0f, 0f, 0f, translate,
                0f, contrast, 0f, 0f, translate,
                0f, 0f, contrast, 0f, translate,
                0f, 0f, 0f, 1f, 0f
            )
        )
        val p = Paint().apply { colorFilter = ColorMatrixColorFilter(cm) }
        c.drawBitmap(src, 0f, 0f, p)
        return out
    }

    // =========================================================================
    // ÇİFT BANTLI (ÜST + ALT) GEÇMİŞ ŞERİT OKUYUCU
    // =========================================================================
    suspend fun readTableHistoryStrip(fullBmp: Bitmap, recognizer: TextRecognizer): HistoryRead {
        if (cachedHistoryBand == HistoryBand.BOTTOM) {
            val res = readHistoryBand(fullBmp, recognizer, 0.70f, 0.12f)
            if (res.numbers.size >= 3) return res
        } else if (cachedHistoryBand == HistoryBand.TOP) {
            val res = readHistoryBand(fullBmp, recognizer, 0.025f, 0.15f)
            if (res.numbers.size >= 3) return res
        }

        val topRes = readHistoryBand(fullBmp, recognizer, 0.025f, 0.15f)
        val botRes = readHistoryBand(fullBmp, recognizer, 0.70f, 0.12f)
        return when {
            botRes.numbers.size >= topRes.numbers.size && botRes.numbers.size >= 3 -> {
                cachedHistoryBand = HistoryBand.BOTTOM; botRes
            }
            topRes.numbers.size >= 3 -> {
                cachedHistoryBand = HistoryBand.TOP; topRes
            }
            botRes.numbers.size >= topRes.numbers.size -> botRes
            else -> topRes
        }
    }

    private suspend fun readHistoryBand(
        fullBmp: Bitmap, recognizer: TextRecognizer, startFrac: Float, heightFrac: Float
    ): HistoryRead {
        val h = fullBmp.height; val w = fullBmp.width
        val top = (h * startFrac).toInt().coerceIn(0, h - 20)
        val stripH = (h * heightFrac).toInt().coerceAtMost(h - top).coerceAtLeast(20)
        val crop = Bitmap.createBitmap(fullBmp, 0, top, w, stripH)
        try {
            val v = runOcr(recognizer, crop)
            val rows = mutableMapOf<Int, MutableList<Pair<Float, Int>>>()
            if (v != null) {
                for (b in v.textBlocks) for (l in b.lines) {
                    val lineNorm = normalizeAsciiUpper(l.text)
                    if (lineNorm.contains("SOLD") || lineNorm.contains("LEI") ||
                        lineNorm.contains("RON") || lineNorm.contains("PARIU") ||
                        lineNorm.contains("BALANCE") || lineNorm.contains("TOTAL")
                    ) continue
                    val lb = l.boundingBox ?: continue
                    val bucket = (lb.exactCenterY() / 36f).toInt()
                    for (el in l.elements) {
                        val rawEl = el.text.trim()
                        if (rawEl.contains('x', ignoreCase = true) || rawEl.contains(':')) continue
                        val eb = el.boundingBox ?: continue
                        val d = rawEl.replace(Regex("[^0-9]"), "")
                        val num = if (d.length in 1..2) d.toIntOrNull() else null
                        if (num != null && num in 0..36) {
                            rows.getOrPut(bucket) { mutableListOf() }.add(Pair(eb.exactCenterX(), num))
                        }
                    }
                }
            }
            val bestRow = rows.entries.maxByOrNull { it.value.size }
            val nums = bestRow?.value?.sortedBy { it.first }?.map { it.second } ?: emptyList()
            return HistoryRead(nums, nums.map { RouletteMath.colorChar(it) })
        } finally {
            if (!crop.isRecycled) crop.recycle()
        }
    }

    // =========================================================================
    // ANA AKILLI KALİBRASYON (MASA + DÜZİNELER + 0 + FİŞ + BAKİYE + PARIU)
    // =========================================================================
    suspend fun scanAndSave(
        context: Context, bitmap: Bitmap, recognizer: TextRecognizer, settings: BotSettings
    ): ScanReport {
        val w = bitmap.width.toFloat(); val h = bitmap.height.toFloat()
        val profile = settings.profileId
        val fullVision = runOcr(recognizer, bitmap) ?: return ScanReport(0, null, null, "OCR başarısız")

        val elements = mutableListOf<DetectedToken>()
        val lines = mutableListOf<DetectedToken>()
        val fullUpperBuf = StringBuilder()
        for (b in fullVision.textBlocks) for (l in b.lines) {
            val lt = l.text.trim()
            fullUpperBuf.append(' ').append(normalizeAsciiUpper(lt))
            l.boundingBox?.let { lines.add(DetectedToken(lt, it.exactCenterX(), it.exactCenterY(), it)) }
            for (el in l.elements) {
                el.boundingBox?.let { elements.add(DetectedToken(el.text.trim(), it.exactCenterX(), it.exactCenterY(), it)) }
            }
        }
        val fullTxtNorm = fullUpperBuf.toString()

        // 1) 1..36 Izgara Kilidi (RANSAC kümeleme)
        val gridTokens = mutableListOf<GridNumberToken>()
        for (el in elements) {
            if (el.centerY < h * 0.14f || el.centerY > h * 0.78f) continue
            if (el.raw.contains('x', ignoreCase = true) || el.raw.contains(':') || el.raw.contains('/')) continue
            val digits = el.raw.replace(Regex("[^0-9]"), "")
            if (digits.length !in 1..2) continue
            val num = digits.toIntOrNull() ?: continue
            if (num in 1..36) {
                gridTokens.add(GridNumberToken(num, el.centerX, el.centerY, el.box.height().toFloat()))
            }
        }

        val gridFit = fitPortraitGrid(gridTokens, w, h)
        var foundCount = 0
        val foundTags = mutableListOf<String>()

        if (gridFit == null) {
            val looksClosed = fullTxtNorm.contains("PARIURI INCHIS") ||
                    fullTxtNorm.contains("NU MAI SUNT PARIURI") ||
                    fullTxtNorm.contains("NO MORE BET") ||
                    fullTxtNorm.contains("BAHISLER KAP")
            if (looksClosed) {
                return ScanReport(0, null, null, "Bahisler kapalı — masa açıkken Oto Kalibre bas")
            }
        } else {
            val ox = gridFit.ox; val oy = gridFit.oy
            val cw = gridFit.cw; val ch = gridFit.ch
            BotPrefs.saveTwoPointGrid(
                context, profile,
                PointF(ox, oy),
                PointF(ox + 2f * cw, oy + 11f * ch),
                w
            )
            foundCount += 3
            val gridLeft = ox - 0.5f * cw
            val gridRight = ox + 2.5f * cw
            val gridTop = oy - 0.5f * ch
            val gridBottom = oy + 11.5f * ch

            // 2) Sol Dikey Sütunlar (Döndürülmüş OCR: -90° ve gerekirse +90°)
            val leftPoints = scanVerticalSideStrip(bitmap, recognizer, gridLeft, gridTop, gridBottom, ox, oy, cw, ch)
            for ((k, pt) in leftPoints) {
                BotPrefs.savePoint(context, profile, k, pt.x, pt.y)
                if (k == "RED") BotPrefs.savePoint(context, profile, "EVEN", pt.x, pt.y)
                foundCount++
            }
            foundTags.add("3 Düzine")

            // 3) 0 (ZERO) Yeşil Kutu Tespiti
            val zeroPt = detectZeroPoint(bitmap, gridLeft, gridRight, gridTop, ch, elements)
                ?: PointF(ox + cw, (gridTop - 0.48f * ch).coerceAtLeast(h * 0.08f))
            BotPrefs.savePoint(context, profile, "ZERO", zeroPt.x, zeroPt.y)
            foundCount++
            foundTags.add("0")
        }

        // 4) Etiket Kilitli Bakiye (SOLD / BALANCE / BAKİYE) & PARIU TOTAL
        val balCand = findLabeledMoney(lines, w, h, leftSide = true)
        if (balCand != null) {
            BotPrefs.savePoint(context, profile, "BAL_CENTER", balCand.first.x, balCand.first.y)
            foundCount++
            foundTags.add("Bal")
        }

        val pariuCand = findLabeledMoney(lines, w, h, leftSide = false)
        if (pariuCand != null) {
            savePariuPoint(context, profile, pariuCand.first.x, pariuCand.first.y)
            foundCount++
            foundTags.add("Bahis")
        }

        // 5) Akıllı Fiş Bulucu (Sağ dikey araç çubuğu + kontrastlı 2. geçiş + alt şerit)
        val chipHit = findBaseChipButton(bitmap, recognizer, lines, elements, settings.baseChipValue, w, h)
        var chipNote = ""
        if (chipHit != null) {
            BotPrefs.savePoint(context, profile, "chip05", chipHit.pt.x, chipHit.pt.y)
            BotPrefs.saveChipDenom(context, profile, chipHit.value, chipHit.pt.x, chipHit.pt.y)
            foundCount++
            foundTags.add("Fiş")
            if (abs(chipHit.value - settings.baseChipValue) > 0.05) {
                chipNote = " [Fiş=${chipHit.value}!]"
            }
        }

        // 6) Geçmiş Şeridini Isıt
        readTableHistoryStrip(bitmap, recognizer)

        val okText = if (foundTags.isEmpty()) "Hiçbir öğe bulunamadı" else foundTags.joinToString("+")
        val balStr = balCand?.second?.let { "%.2f".format(it) } ?: "-"
        val summary = "Oto: $okText | Bal: $balStr$chipNote"
        return ScanReport(foundCount, balCand?.second, pariuCand?.second, summary)
    }

    private fun dominantClusterMedian(values: List<Float>, tolRatio: Float): Float? {
        if (values.isEmpty()) return null
        val sorted = values.sorted()
        var bestCluster = emptyList<Float>()
        for (v in sorted) {
            val tol = max(4f, abs(v) * tolRatio)
            val cl = sorted.filter { abs(it - v) <= tol }
            if (cl.size > bestCluster.size) bestCluster = cl
        }
        return if (bestCluster.isEmpty()) null else median(bestCluster)
    }

    private fun fitPortraitGrid(tokens: List<GridNumberToken>, w: Float, h: Float): GridFit? {
        if (tokens.size < 6) return null
        val dxList = mutableListOf<Float>()
        val dyList = mutableListOf<Float>()
        val minCw = w * 0.06f; val maxCw = w * 0.30f
        val minCh = h * 0.020f; val maxCh = h * 0.095f

        for (i in tokens.indices) {
            val p1 = tokens[i]
            val r1 = (p1.num - 1) / 3; val c1 = (p1.num - 1) % 3
            for (j in i + 1 until tokens.size) {
                val p2 = tokens[j]
                if (p1.num == p2.num) continue
                val r2 = (p2.num - 1) / 3; val c2 = (p2.num - 1) % 3
                if (r1 == r2 && c1 != c2 && abs(p2.cy - p1.cy) < max(22f, h * 0.02f)) {
                    val step = (p2.cx - p1.cx) / (c2 - c1)
                    if (step in minCw..maxCw) dxList.add(step)
                }
                if (c1 == c2 && r1 != r2 && abs(p2.cx - p1.cx) < max(24f, w * 0.025f)) {
                    val step = (p2.cy - p1.cy) / (r2 - r1)
                    if (step in minCh..maxCh) dyList.add(step)
                }
            }
        }

        val cw = dominantClusterMedian(dxList, 0.12f) ?: return null
        val ch = dominantClusterMedian(dyList, 0.12f) ?: return null

        val oxCandidates = tokens.map { it.cx - ((it.num - 1) % 3) * cw }
        val oyCandidates = tokens.map { it.cy - ((it.num - 1) / 3) * ch }

        var bestInliers = emptyList<GridNumberToken>()
        for (i in tokens.indices) {
            val testOx = oxCandidates[i]
            val testOy = oyCandidates[i]
            val matched = tokens.filter { t ->
                val ex = testOx + ((t.num - 1) % 3) * cw
                val ey = testOy + ((t.num - 1) / 3) * ch
                abs(t.cx - ex) <= cw * 0.28f && abs(t.cy - ey) <= ch * 0.28f
            }.distinctBy { it.num }
            if (matched.size > bestInliers.size) bestInliers = matched
        }

        if (bestInliers.size < 6) return null
        val ox = median(bestInliers.map { it.cx - ((it.num - 1) % 3) * cw })
        val oy = median(bestInliers.map { it.cy - ((it.num - 1) / 3) * ch })
        return GridFit(ox, oy, cw, ch, bestInliers.size)
    }

    private suspend fun scanVerticalSideStrip(
        fullBmp: Bitmap,
        recognizer: TextRecognizer,
        gridLeft: Float,
        gridTop: Float,
        gridBottom: Float,
        ox: Float,
        oy: Float,
        cw: Float,
        ch: Float
    ): Map<String, PointF> {
        val result = mutableMapOf<String, PointF>()
        val stripLeft = (gridLeft - 1.95f * cw).toInt().coerceIn(0, fullBmp.width - 10)
        val stripRight = gridLeft.toInt().coerceIn(stripLeft + 10, fullBmp.width)
        val stripTop = gridTop.toInt().coerceIn(0, fullBmp.height - 10)
        val stripBot = gridBottom.toInt().coerceIn(stripTop + 10, fullBmp.height)
        val stripW = stripRight - stripLeft
        val stripH = stripBot - stripTop

        val foundLabels = mutableMapOf<String, PointF>()
        val dozenXVotes = mutableListOf<Float>()
        val outerXVotes = mutableListOf<Float>()

        val crop = Bitmap.createBitmap(fullBmp, stripLeft, stripTop, stripW, stripH)
        try {
            // İlk önce -90° (Pragmatic Play yukarıdan aşağıya okunan dikey metin), gerekirse +90°
            for (angle in listOf(-90f, 90f)) {
                val rot = rotateBitmap(crop, angle)
                val v = try {
                    runOcr(recognizer, rot)
                } finally {
                    if (!rot.isRecycled) rot.recycle()
                }
                if (v == null) continue

                for (b in v.textBlocks) for (l in b.lines) {
                    val lb = l.boundingBox ?: continue
                    val rx = lb.exactCenterX()
                    val ry = lb.exactCenterY()
                    val origX: Float
                    val origY: Float
                    if (angle < 0f) {
                        origX = stripLeft + (stripW - 1f - ry)
                        origY = stripTop + rx
                    } else {
                        origX = stripLeft + ry
                        origY = stripTop + (stripH - 1f - rx)
                    }
                    val txt = normalizeAsciiUpper(l.text)
                    val rowIdx = (origY - oy) / ch

                    val matchedKey: String? = when {
                        txt.contains("PRIMUL") || txt.contains("1ST") || txt.contains("1-12") ||
                                txt.contains("1 12") || txt.contains("FIRST") -> "DOZEN"
                        txt.contains("2-LEA") || txt.contains("2LEA") || txt.contains("2ND") ||
                                txt.contains("13-24") || txt.contains("13 24") || txt.contains("SECOND") ||
                                txt.contains("AL 2") -> "DOZEN_2"
                        txt.contains("3-LEA") || txt.contains("3LEA") || txt.contains("3RD") ||
                                txt.contains("25-36") || txt.contains("25 36") || txt.contains("THIRD") ||
                                txt.contains("AL 3") -> "DOZEN_3"
                        txt.contains("12") -> when {
                            rowIdx in -0.5f..3.8f -> "DOZEN"
                            rowIdx in 3.8f..7.8f -> "DOZEN_2"
                            rowIdx in 7.8f..12.2f -> "DOZEN_3"
                            else -> null
                        }
                        txt.contains("1-18") || txt.contains("1 18") -> "LOW_1_18"
                        txt.contains("19-36") || txt.contains("19 36") -> "HIGH_19_36"
                        txt.contains("IMPAR") || txt.contains("ODD") || txt.contains("TEK") -> "ODD_NUM"
                        txt.contains("PAR") || txt.contains("EVEN") || txt.contains("CIFT") -> "EVEN_NUM"
                        else -> null
                    }
                    if (matchedKey != null) {
                        foundLabels.putIfAbsent(matchedKey, PointF(origX, origY))
                        if (matchedKey.startsWith("DOZEN")) dozenXVotes.add(origX)
                        else outerXVotes.add(origX)
                    }
                }
                if (dozenXVotes.isNotEmpty() || outerXVotes.isNotEmpty()) break
            }
        } finally {
            if (!crop.isRecycled) crop.recycle()
        }

        // Kırmızı elmas centroid'i (dış sütun X merkezini bulmak için çok güvenilir)
        val redPt = detectRedDiamondInLeftStrip(fullBmp, stripLeft, gridLeft.toInt(), oy, ch, cw)

        val dozenX = when {
            dozenXVotes.isNotEmpty() -> median(dozenXVotes)
            redPt != null -> (redPt.x + gridLeft) * 0.52f
            else -> gridLeft - 0.40f * cw
        }.coerceIn(stripLeft + 8f, gridLeft - 8f)

        val outerX = when {
            outerXVotes.isNotEmpty() -> median(outerXVotes)
            redPt != null -> redPt.x
            else -> gridLeft - 1.05f * cw
        }.coerceIn(stripLeft + 8f, dozenX - 10f)

        // Düzineler: OCR X/Y bulunduysa onu kullan, yoksa ızgaraya göre tam merkezle
        result["DOZEN"] = foundLabels["DOZEN"]?.let { PointF(dozenX, (it.y + (oy + 1.5f * ch)) * 0.5f) }
            ?: PointF(dozenX, oy + 1.5f * ch)
        result["DOZEN_2"] = foundLabels["DOZEN_2"]?.let { PointF(dozenX, (it.y + (oy + 5.5f * ch)) * 0.5f) }
            ?: PointF(dozenX, oy + 5.5f * ch)
        result["DOZEN_3"] = foundLabels["DOZEN_3"]?.let { PointF(dozenX, (it.y + (oy + 9.5f * ch)) * 0.5f) }
            ?: PointF(dozenX, oy + 9.5f * ch)

        // Dış bahisler
        result["LOW_1_18"] = foundLabels["LOW_1_18"]?.let { PointF(outerX, it.y) }
            ?: PointF(outerX, oy + 0.5f * ch)
        result["EVEN_NUM"] = foundLabels["EVEN_NUM"]?.let { PointF(outerX, it.y) }
            ?: PointF(outerX, oy + 2.5f * ch)
        result["RED"] = redPt?.let { PointF(outerX, it.y) }
            ?: PointF(outerX, oy + 4.5f * ch)
        result["BLACK"] = PointF(outerX, oy + 6.5f * ch)
        result["ODD_NUM"] = foundLabels["ODD_NUM"]?.let { PointF(outerX, it.y) }
            ?: PointF(outerX, oy + 8.5f * ch)
        result["HIGH_19_36"] = foundLabels["HIGH_19_36"]?.let { PointF(outerX, it.y) }
            ?: PointF(outerX, oy + 10.5f * ch)

        return result
    }

    private fun detectRedDiamondInLeftStrip(
        bmp: Bitmap, stripLeft: Int, gridLeft: Int, oy: Float, ch: Float, cw: Float
    ): PointF? {
        val xStart = stripLeft.coerceIn(0, bmp.width - 1)
        val xEnd = (gridLeft - (0.70f * cw).toInt()).coerceIn(xStart + 1, bmp.width)
        val yStart = (oy + 3.7f * ch).toInt().coerceIn(0, bmp.height - 1)
        val yEnd = (oy + 5.4f * ch).toInt().coerceIn(yStart + 1, bmp.height)
        val xs = mutableListOf<Float>()
        val ys = mutableListOf<Float>()
        var y = yStart
        while (y < yEnd) {
            var x = xStart
            while (x < xEnd) {
                val p = bmp.getPixel(x, y)
                val r = Color.red(p); val g = Color.green(p); val b = Color.blue(p)
                if (r > 155 && r - g > 60 && r - b > 60) {
                    xs.add(x.toFloat()); ys.add(y.toFloat())
                }
                x += 3
            }
            y += 3
        }
        if (xs.size < 25) return null
        return PointF(median(xs), median(ys))
    }

    private fun detectZeroPoint(
        bmp: Bitmap,
        gridLeft: Float,
        gridRight: Float,
        gridTop: Float,
        ch: Float,
        elements: List<DetectedToken>
    ): PointF? {
        val xStart = gridLeft.toInt().coerceIn(0, bmp.width - 1)
        val xEnd = gridRight.toInt().coerceIn(xStart + 1, bmp.width)
        val yStart = (gridTop - 1.6f * ch).toInt().coerceIn(0, bmp.height - 1)
        val yEnd = gridTop.toInt().coerceIn(yStart + 1, bmp.height)
        var sumX = 0.0; var sumY = 0.0; var count = 0
        var y = yStart
        while (y < yEnd) {
            var x = xStart
            while (x < xEnd) {
                val p = bmp.getPixel(x, y)
                val r = Color.red(p); val g = Color.green(p); val b = Color.blue(p)
                if (g > 115 && g - r > 45 && g - b > 25) {
                    sumX += x; sumY += y; count++
                }
                x += 4
            }
            y += 4
        }
        if (count >= 80) return PointF((sumX / count).toFloat(), (sumY / count).toFloat())

        return elements.firstOrNull { el ->
            el.raw.trim() == "0" &&
                    el.centerX in gridLeft..gridRight &&
                    el.centerY in (gridTop - 1.6f * ch)..gridTop
        }?.let { PointF(it.centerX, it.centerY) }
    }

    // =========================================================================
    // ETİKET KİLİTLİ BAKİYE (SOLD) VE PARIU TOTAL BULUCU (Promo banner korumalı)
    // =========================================================================
    private fun findLabeledMoney(
        lines: List<DetectedToken>, w: Float, h: Float, leftSide: Boolean
    ): Pair<PointF, Double>? {
        val isLastWinLabel: (String) -> Boolean = { u ->
            u.contains("ULTIMUL") || u.contains("CASTIG") || u.contains("LAST WIN") || u.contains("SON KAZAN")
        }
        val labelMatch: (String) -> Boolean = if (leftSide) {
            { u -> u == "SOLD" || u.contains("SOLD") || u.contains("BALANCE") || u.contains("BAKIYE") || u.contains("CREDIT") || u.contains("CASH") }
        } else {
            { u ->
                !u.contains("AU CASTIG") && (
                        u.contains("PARIU TOTAL") || u.contains("TOTAL BET") || u.contains("TOPLAM BAHIS") ||
                                u == "PARIU" || isLastWinLabel(u)
                        )
            }
        }
        val sideOk: (Float) -> Boolean = if (leftSide) { { x -> x < w * 0.55f } } else { { x -> x > w * 0.45f } }

        val labels = lines.filter { l ->
            l.centerY > h * 0.68f && sideOk(l.centerX) && labelMatch(normalizeAsciiUpper(l.raw))
        }

        for (lbl in labels) {
            val lblNorm = normalizeAsciiUpper(lbl.raw)
            val lblIsLastWin = !leftSide && isLastWinLabel(lblNorm)
            // Aynı satırda sayı varsa onu al
            val sameLineVal = if (leftSide) parseSingleLineBalance(lbl.raw) else parseRawAmount(lbl.raw)
            if (sameLineVal != null) {
                return Pair(PointF(lbl.centerX, lbl.centerY), if (lblIsLastWin) 0.0 else sameLineVal)
            }
            // Etiketin hemen altında sayı ara (Pragmatic Play düzeni: üstte SOLD, altta 75,15 lei)
            val below = lines.filter { l ->
                val dy = l.centerY - lbl.centerY
                val dx = abs(l.centerX - lbl.centerX)
                dy in 10f..145f && dx < w * 0.28f && !isPromoBannerLine(l.raw)
            }.sortedBy { abs(it.centerY - lbl.centerY) }
            for (cand in below) {
                val valNum = if (leftSide) parseSingleLineBalance(cand.raw) else parseRawAmount(cand.raw)
                if (valNum != null) {
                    // Sağ alt kutu ULTIMUL CASTIG gösteriyorsa koordinatı kaydet ama aktif bahsi 0.0 say
                    return Pair(PointF(cand.centerX, cand.centerY), if (lblIsLastWin) 0.0 else valNum)
                }
            }
        }

        // Yedek: Etiket bulunamadıysa promo banner hariç lei içeren alt-sol satırı al
        if (leftSide) {
            return lines.filter { l ->
                l.centerY in (h * 0.78f)..(h * 0.875f) && l.centerX < w * 0.45f && !isPromoBannerLine(l.raw)
            }.firstNotNullOfOrNull { l ->
                parseSingleLineBalance(l.raw)?.let { Pair(PointF(l.centerX, l.centerY), it) }
            }
        }
        return null
    }

    private fun isPromoBannerLine(raw: String): Boolean {
        val u = normalizeAsciiUpper(raw)
        return u.contains("MUST WIN") || u.contains("JACKPOT") || u.contains("PANA LA") ||
                u.contains("TURNEU") || u.contains("BONUS") || u.contains("MEGA") || u.contains("JOACA")
    }

    // =========================================================================
    // AKILLI FİŞ BULUCU (0,5 / 0.5 / 1 / 2 / 5 / 10 ...)
    // =========================================================================
    data class ChipHit(val value: Double, val pt: PointF)

    suspend fun findLowestChipButton(
        fullBmp: Bitmap,
        recognizer: TextRecognizer,
        w: Float,
        h: Float,
        maxBalance: Double? = null
    ): ChipHit? {
        val fullVision = runOcr(recognizer, fullBmp)
        val candidates = mutableListOf<ChipHit>()

        fun collect(tokens: List<DetectedToken>, offX: Float, offY: Float, inRail: Boolean) {
            for (t in tokens) {
                val cx = t.centerX + offX
                val cy = t.centerY + offY
                val railOk = inRail || (cx > w * 0.78f && cy in (h * 0.22f)..(h * 0.78f))
                if (!railOk) continue
                val chipVal = parseChipValue(t.raw) ?: continue
                if (maxBalance != null && maxBalance > 0.0 && chipVal > maxBalance + 0.05) continue
                candidates.add(ChipHit(chipVal, PointF(cx, cy)))
            }
        }

        if (fullVision != null) {
            val tokens = mutableListOf<DetectedToken>()
            for (b in fullVision.textBlocks) for (l in b.lines) {
                l.boundingBox?.let { tokens.add(DetectedToken(l.text.trim(), it.exactCenterX(), it.exactCenterY(), it)) }
                for (el in l.elements) el.boundingBox?.let { tokens.add(DetectedToken(el.text.trim(), it.exactCenterX(), it.exactCenterY(), it)) }
            }
            collect(tokens, 0f, 0f, false)
        }

        val rx = (w * 0.80f).toInt().coerceIn(0, fullBmp.width - 20)
        val ry = (h * 0.25f).toInt().coerceIn(0, fullBmp.height - 20)
        val rw = (fullBmp.width - rx).coerceAtLeast(20)
        val rh = (h * 0.46f).toInt().coerceAtMost(fullBmp.height - ry).coerceAtLeast(20)
        val rawCrop = Bitmap.createBitmap(fullBmp, rx, ry, rw, rh)
        val enhCrop = enhanceContrast(rawCrop)
        rawCrop.recycle()
        try {
            val v = runOcr(recognizer, enhCrop)
            if (v != null) {
                val railTokens = mutableListOf<DetectedToken>()
                for (b in v.textBlocks) for (l in b.lines) {
                    l.boundingBox?.let { railTokens.add(DetectedToken(l.text.trim(), it.exactCenterX(), it.exactCenterY(), it)) }
                    for (el in l.elements) el.boundingBox?.let { railTokens.add(DetectedToken(el.text.trim(), it.exactCenterX(), it.exactCenterY(), it)) }
                }
                collect(railTokens, rx.toFloat(), ry.toFloat(), true)
            }
        } finally {
            if (!enhCrop.isRecycled) enhCrop.recycle()
        }

        if (candidates.isEmpty()) return null
        return candidates.minByOrNull { it.value }
    }


    private suspend fun findBaseChipButton(
        fullBmp: Bitmap,
        recognizer: TextRecognizer,
        fullLines: List<DetectedToken>,
        fullElements: List<DetectedToken>,
        targetChip: Double,
        w: Float,
        h: Float
    ): ChipHit? {
        val candidates = mutableListOf<ChipHit>()

        fun collect(tokens: List<DetectedToken>, offX: Float, offY: Float, inRail: Boolean) {
            for (t in tokens) {
                val cx = t.centerX + offX
                val cy = t.centerY + offY
                val railOk = inRail || (cx > w * 0.80f && cy in (h * 0.24f)..(h * 0.76f))
                if (!railOk) continue
                val chipVal = parseChipValue(t.raw) ?: continue
                candidates.add(ChipHit(chipVal, PointF(cx, cy)))
            }
        }

        collect(fullLines, 0f, 0f, false)
        collect(fullElements, 0f, 0f, false)

        val exact = candidates.firstOrNull { abs(it.value - targetChip) <= 0.05 }
        if (exact != null) return exact

        // 2. geçiş: sağ dikey araç çubuğunu kırpıp kontrast artırarak tekrar oku
        val rx = (w * 0.82f).toInt().coerceIn(0, fullBmp.width - 20)
        val ry = (h * 0.28f).toInt().coerceIn(0, fullBmp.height - 20)
        val rw = (fullBmp.width - rx).coerceAtLeast(20)
        val rh = (h * 0.40f).toInt().coerceAtMost(fullBmp.height - ry).coerceAtLeast(20)
        val rawCrop = Bitmap.createBitmap(fullBmp, rx, ry, rw, rh)
        val enhCrop = enhanceContrast(rawCrop)
        rawCrop.recycle()
        try {
            val v = runOcr(recognizer, enhCrop)
            if (v != null) {
                val railTokens = mutableListOf<DetectedToken>()
                for (b in v.textBlocks) for (l in b.lines) {
                    l.boundingBox?.let { railTokens.add(DetectedToken(l.text.trim(), it.exactCenterX(), it.exactCenterY(), it)) }
                    for (el in l.elements) el.boundingBox?.let { railTokens.add(DetectedToken(el.text.trim(), it.exactCenterX(), it.exactCenterY(), it)) }
                }
                collect(railTokens, rx.toFloat(), ry.toFloat(), true)
            }
        } finally {
            if (!enhCrop.isRecycled) enhCrop.recycle()
        }

        val exact2 = candidates.firstOrNull { abs(it.value - targetChip) <= 0.05 }
        if (exact2 != null) return exact2

        // Yedek: hedef değere en yakın geçerli fiş adayı
        return candidates.minByOrNull { abs(it.value - targetChip) }
    }

    private fun parseChipValue(raw: String): Double? {
        if (raw.isBlank()) return null
        val u = normalizeAsciiUpper(raw).trim()
        if (u.contains("LEI") || u.contains("RON") || u.contains("EUR") || u.contains("USD") ||
            u.contains("TRY") || u.contains("X") || u.contains(":") || u.contains("/") || u.contains("ID")
        ) return null
        var cleaned = u.replace('O', '0').replace(" ", "")
        var mult = 1.0
        if (cleaned.endsWith("K")) {
            mult = 1000.0
            cleaned = cleaned.dropLast(1)
        }
        cleaned = cleaned.replace(',', '.')
        if (!cleaned.matches(Regex("""^\d+(?:\.\d{1,2})?$"""))) return null
        val v = (cleaned.toDoubleOrNull() ?: return null) * mult
        val standardChips = listOf(0.1, 0.2, 0.25, 0.5, 1.0, 2.0, 2.5, 5.0, 10.0, 20.0, 25.0, 50.0, 100.0, 200.0, 250.0, 500.0, 1000.0, 2000.0, 5000.0)
        return standardChips.firstOrNull { abs(it - v) <= 0.02 }
    }

    fun parseSingleLineBalance(rawLine: String): Double? {
        if (rawLine.isBlank()) return null
        if (isPromoBannerLine(rawLine)) return null
        val t = rawLine.trim(); val u = normalizeAsciiUpper(t)
        if (t.contains("/") || timeRegex.containsMatchIn(t)) return null
        val hasOther = u.contains("WIN") || u.contains("BET") || u.contains("BAHIS") || u.contains("PARIU TOTAL")
        val hasBal = u.contains("BALANCE") || u.contains("BAKIYE") || u.contains("SOLD")
        if (hasOther && !hasBal) return null
        if (u.contains("RON") && !hasBal) return null
        return parseRawAmount(t)
    }

    fun parseRawAmount(rawLine: String): Double? {
        if (rawLine.isBlank()) return null
        val t = rawLine.trim()
        if (t.contains("/") || timeRegex.containsMatchIn(t)) return null
        val cleaned = t.replace(longIdRegex, " ")
            .replace(multiplierRegex, " ")
            .replace(Regex("(?i)(FUN|LEI|RON|EUR|USD|TRY|TL|BALANCE|BAKİYE|BAKIYE|SOLD|PARIU|TOTAL|CREDIT|CASH|WIN|BET|€|₺|\\$|£)"), " ")
        val best = moneyRegex.findAll(cleaned).map { it.value.trim() }.maxByOrNull {
            (if (it.contains('.') || it.contains(',')) 100 else 0) + it.count { c -> c.isDigit() }
        } ?: return null

        val ns = best.replace(" ", "")
        val ld = ns.lastIndexOf('.'); val lc = ns.lastIndexOf(',')
        val norm = when {
            ld != -1 && lc != -1 -> if (ld > lc) ns.replace(",", "") else ns.replace(".", "").replace(",", ".")
            lc != -1 -> if (ns.length - lc - 1 in 1..2 && ns.count { it == ',' } == 1) ns.replace(",", ".") else ns.replace(",", "")
            ld != -1 -> if (ns.length - ld - 1 == 3 && ns.length > 4) ns.replace(".", "") else ns
            else -> ns
        }
        return norm.toDoubleOrNull()
    }

    private fun median(v: List<Float>): Float {
        val s = v.sorted(); val m = s.size / 2
        return if (s.size % 2 == 1) s[m] else (s[m - 1] + s[m]) / 2f
    }

    // =========================================================================
    // v9_Final_9 BACCARAT TARAYICI, İSTATİSTİK (#31 P 14 B 11 T 6) & KAPALI DURUM
    // =========================================================================
    suspend fun looksLikeBaccaratScreen(fullBmp: Bitmap, recognizer: TextRecognizer): Boolean {
        val midTop = (fullBmp.height * 0.45f).toInt().coerceIn(0, fullBmp.height - 20)
        val midH = (fullBmp.height * 0.25f).toInt().coerceAtMost(fullBmp.height - midTop).coerceAtLeast(20)
        val crop = Bitmap.createBitmap(fullBmp, 0, midTop, fullBmp.width, midH)
        val txt = try {
            normalizeAsciiUpper(runOcr(recognizer, crop)?.text ?: "")
        } finally {
            if (!crop.isRecycled) crop.recycle()
        }
        val hits = listOf("JUCATOR", "BANCA", "EGALITATE", "PLAYER", "BANKER", "BACCARAT").count { txt.contains(it) }
        return hits >= 2
    }

    suspend fun isBaccaratClosed(fullBmp: Bitmap, recognizer: TextRecognizer): Boolean {
        val w = fullBmp.width
        val h = fullBmp.height
        // Alt durum çubuğu (Speed Baccarat 11: "AȘTEPTAȚI URMĂT..." y ≈ 0.72..0.80)
        val botTop = (h * 0.715f).toInt().coerceIn(0, h - 20)
        val botH = (h * 0.085f).toInt().coerceAtMost(h - botTop).coerceAtLeast(20)
        val botCrop = Bitmap.createBitmap(fullBmp, 0, botTop, w, botH)
        val botTxt = try {
            normalizeAsciiUpper(runOcr(recognizer, botCrop)?.text ?: "")
        } finally {
            if (!botCrop.isRecycled) botCrop.recycle()
        }
        if (botTxt.contains("ASTEPTATI") || botTxt.contains("URMAT") ||
            botTxt.contains("PARIURI INCHIS") || botTxt.contains("NO MORE BET") ||
            botTxt.contains("WAIT FOR NEXT") || botTxt.contains("BAHISLER KAP")
        ) return true

        // Üst video alanı (BANCĂ / JUCĂTOR / EGALITATE kazanç bandı veya kapalı uyarı)
        val topY = (h * 0.12f).toInt().coerceIn(0, h - 20)
        val topH = (h * 0.22f).toInt().coerceAtMost(h - topY).coerceAtLeast(20)
        val topCrop = Bitmap.createBitmap(fullBmp, 0, topY, w, topH)
        val topTxt = try {
            normalizeAsciiUpper(runOcr(recognizer, topCrop)?.text ?: "")
        } finally {
            if (!topCrop.isRecycled) topCrop.recycle()
        }
        return topTxt.contains("NO MORE BET") || topTxt.contains("PARIURI INCHIS") ||
            topTxt.contains("ASTEPTATI") || topTxt.contains("WAIT FOR NEXT")
    }

    suspend fun readBaccaratStatsBar(fullBmp: Bitmap, recognizer: TextRecognizer): BaccaratStats {
        val w = fullBmp.width
        val h = fullBmp.height
        val yTop = (h * 0.415f).toInt().coerceIn(0, h - 20)
        val yH = (h * 0.056f).toInt().coerceAtMost(h - yTop).coerceAtLeast(20)
        val rawCrop = Bitmap.createBitmap(fullBmp, 0, yTop, w, yH)
        val scaled = Bitmap.createScaledBitmap(rawCrop, w * 2, yH * 2, true)
        rawCrop.recycle()

        fun parseStats(txt: String): BaccaratStats {
            val clean = normalizeAsciiUpper(txt).replace('O', '0').replace('I', '1')
            val hand = Regex("""#\s*(\d{1,3})""").find(clean)?.groupValues?.get(1)?.toIntOrNull()
            val pCnt = Regex("""\bP\s*[:.]?\s*(\d{1,3})\b""").find(clean)?.groupValues?.get(1)?.toIntOrNull()
            val bCnt = Regex("""\bB\s*[:.]?\s*(\d{1,3})\b""").find(clean)?.groupValues?.get(1)?.toIntOrNull()
            val tCnt = Regex("""\bT\s*[:.]?\s*(\d{1,3})\b""").find(clean)?.groupValues?.get(1)?.toIntOrNull()
            return BaccaratStats(hand, pCnt, bCnt, tCnt)
        }

        val enh = enhanceContrast(scaled)
        val st1 = try { parseStats(runOcr(recognizer, enh)?.text ?: "") } finally { if (!enh.isRecycled) enh.recycle() }
        val res = if (st1.handNo != null || st1.tieCount != null) st1 else parseStats(runOcr(recognizer, scaled)?.text ?: "")
        if (!scaled.isRecycled) scaled.recycle()
        return res
    }

    suspend fun scanBaccaratAndSave(
        context: Context, bitmap: Bitmap, recognizer: TextRecognizer, settings: BotSettings
    ): ScanReport {
        val w = bitmap.width.toFloat()
        val h = bitmap.height.toFloat()
        val profile = settings.profileId
        val fullVision = runOcr(recognizer, bitmap)
        val lines = mutableListOf<DetectedToken>()
        if (fullVision != null) {
            for (b in fullVision.textBlocks) for (l in b.lines) {
                l.boundingBox?.let { lines.add(DetectedToken(l.text.trim(), it.exactCenterX(), it.exactCenterY(), it)) }
            }
        }

        var foundCount = 0
        val tags = mutableListOf<String>()

        // BANCĂ (sağ kırmızı ana kutu — Speed Baccarat 11 gerçek oranı x≈0.820, y≈0.615)
        val bancaLine = lines.firstOrNull {
            it.centerY in (h * 0.50f)..(h * 0.72f) && it.centerX > w * 0.62f &&
                (normalizeAsciiUpper(it.raw).contains("BANCA") || normalizeAsciiUpper(it.raw).contains("BANKER"))
        }
        val bPt = bancaLine?.let { PointF(it.centerX.coerceIn(w * 0.70f, w * 0.94f), (it.centerY + h * 0.045f).coerceIn(h * 0.56f, h * 0.67f)) }
            ?: PointF(w * 0.820f, h * 0.615f)
        BotPrefs.savePoint(context, profile, "BAC_BANKER", bPt.x, bPt.y)
        foundCount++; tags.add("BANCĂ")

        // JUCĂTOR (sol mavi ana kutu — gerçek oranı x≈0.179, y≈0.615)
        val jucLine = lines.firstOrNull {
            it.centerY in (h * 0.50f)..(h * 0.72f) && it.centerX < w * 0.38f &&
                (normalizeAsciiUpper(it.raw).contains("JUCATOR") || normalizeAsciiUpper(it.raw).contains("PLAYER"))
        }
        val pPt = jucLine?.let { PointF(it.centerX.coerceIn(w * 0.06f, w * 0.30f), (it.centerY + h * 0.045f).coerceIn(h * 0.56f, h * 0.67f)) }
            ?: PointF(w * 0.179f, h * 0.615f)
        BotPrefs.savePoint(context, profile, "BAC_PLAYER", pPt.x, pPt.y)
        foundCount++; tags.add("JUCĂTOR")

        // Orta fiş (Speed Baccarat 11: merkez kırmızı '1' fişi ≈ 0.495, 0.755)
        val chipPt = PointF(w * 0.495f, h * 0.755f)
        BotPrefs.savePoint(context, profile, "BAC_CHIP", chipPt.x, chipPt.y)
        foundCount++; tags.add("Fiş")

        val balCand = findLabeledMoney(lines, w, h, leftSide = true)
        if (balCand != null) {
            BotPrefs.savePoint(context, profile, "BAL_CENTER", balCand.first.x, balCand.first.y)
            foundCount++; tags.add("Bal")
        }
        val pariuCand = findLabeledMoney(lines, w, h, leftSide = false)
        if (pariuCand != null) {
            savePariuPoint(context, profile, pariuCand.first.x, pariuCand.first.y)
            foundCount++; tags.add("Bahis")
        }

        val balStr = balCand?.second?.let { "%.2f".format(it) } ?: "-"
        return ScanReport(foundCount, balCand?.second, pariuCand?.second, "Baccarat Oto: ${tags.joinToString("+")} | Bal: $balStr")
    }

    suspend fun runOcr(recognizer: TextRecognizer, bmp: Bitmap): Text? =
        suspendCancellableCoroutine { cont ->
            recognizer.process(InputImage.fromBitmap(bmp, 0))
                .addOnSuccessListener { if (cont.isActive) cont.resume(it) }
                .addOnFailureListener { if (cont.isActive) cont.resume(null) }
        }
}
