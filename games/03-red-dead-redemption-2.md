[⬅️ Cyberpunk 2077](./02-cyberpunk-2077.md) | [🏠 Hauptseite](../README.md) | [Weiter: Baldur’s Gate 3 ➡️](./04-baldurs-gate-3.md)

# 3. Red Dead Redemption 2

> **Status:** ✅ Story-Modus Singleplayer (Mods ok) | ⚠️ **Red Dead Online** hat Anti-Cheat (keine DLL-Mods in RDO!)  
> **Besonderheit:** Läuft am besten unter **Vulkan**; **Ultra-Texturen** sind fast kostenlos und werten die Grafik enorm auf.

> **⚡ TL;DR:** **Vulkan**, **Texturen = `Ultra`**, Volumetrics/Wasser/Reflexionen senken. Für schärfste Kanten **nativ `800p + TAA`** (30 FPS) – oder **FSR 2 `Quality`** (40–45 FPS). Kombiniert mit **`Decky LSFG-VK 2.0` (`2x`)** ein Traumspiel für Frame Gen (**60–80 FPS**), weil der ruhige Rhythmus kaum Input-Lag spüren lässt!

---

## 🛠️ Schritt 1: Optimale In-Game-Einstellungen

| Einstellung | Empfehlung | Hinweis |
| :--- | :--- | :--- |
| **Graphics API** | **Vulkan** | Deutlich besseres Frame-Pacing als DX12 auf SteamOS |
| **Auflösung & VSync** | `1280×800`, VSync & Triple Buffering AUS | MSAA unbedingt AUS |
| **Texture Quality** | **`Ultra`** | Macht 80 % der Optik aus, kostet kaum FPS! |
| **Anisotropic Filtering** | `8x` | Scharfe Boden- & Wegtexturen ohne FPS-Verlust |
| **Upscaling (2 Wege)** | **Nativ `TAA (Medium)`** *(30 FPS)* **oder** **FSR 2 `Quality`** *(40–45 FPS)* | Nativ vermeidet FSR-2-Flimmern an Bäumen/Haaren |
| **Near & Far Volumetrics** | **`Low`** | Riesiger FPS-Gewinn bei Nebel & Sonnenstrahlen |
| **Volumetric Lighting / Reflections** | **`Low`** | Sehr hohe GPU-Ersparnis |
| **Water Physics Quality** | **1 Tick (25 %)** | Spart massiv FPS an Flüssen & Seen |
| **Tree Tessellation** | **AUS** | Versteckter Performance-Killer! |
| **Lighting & Shadows** | `Medium` | Gute Balance bei Nacht & Lagerfeuern |

---

## 🚀 Schritt 2: Frame Generation & Singleplayer-Upgrade

* **`Decky LSFG-VK 2.0` (Top-Empfehlung für RDR2!):**
  * Basis-FPS auf bombenfeste **`30 FPS`** (nativ 800p TAA) oder **`40 FPS`** (FSR 2 Quality) sperren.
  * `Decky LSFG-VK 2.0`: **`2x`**, *Performance Mode EIN*, *FP16 EIN*, *Flow Scale 80 %* → ultra-geschmeidige **60–80 FPS** selbst in Saint Denis!
* **`MAKO 5.5`:** Alternativ `MAKO FG` im *Adaptive*- oder *Fixed-2x*-Modus.
* **Story-Only-Upgrade:** Im Story-Modus kannst du das alte FSR 2 über **[OptiScaler](../methods/06-optiscaler-dittosr.md)** oder **[HelixSR](../methods/05-helixsr-fsr4-lite-dlss.md)** durch **Intel XeSS** oder **`HLX FSR 4`** ersetzen (deutlich sauberere Haare & Telegrafenleitungen).

---

## 💡 Zusätzliche Performance-Tipps speziell für RDR2

* **UMA Frame Buffer im BIOS auf `1 GB` belassen!** RDR2 ist bekannt dafür, bei statisch erzwungenen 4 GB VRAM auf dem Steam Deck eher zu VRAM-/RAM-Abstürzen in Saint Denis zu neigen.
* **TAA-Schärfe:** Bei nativem `800p + TAA (Medium)` stelle den **TAA-Sharpening-Regler** im Spiel auf ca. **25–35 %** (oder nutze leichtes `vkBasalt` CAS `0.25`) gegen leichte TAA-Weichheit.
* **Akku-Tipp:** Mit 30 FPS nativ (ohne FG) und `11–12 W TDP` läuft RDR2 überraschend leise mit 2,5–3+ Stunden Laufzeit (OLED).

---

[⬅️ Cyberpunk 2077](./02-cyberpunk-2077.md) | [🏠 Hauptseite](../README.md) | [Weiter: Baldur’s Gate 3 ➡️](./04-baldurs-gate-3.md)
