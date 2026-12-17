[⬅️ Baldur’s Gate 3](./04-baldurs-gate-3.md) | [🏠 Hauptseite](../README.md) | [Weiter: Palworld ➡️](./06-palworld.md)

# 5. The Witcher 3: Wild Hunt — Remastered

> **Status:** ✅ Reines Singleplayer-Spiel (alle Mods inkl. **HelixSR & OptiScaler** erlaubt!)  
> **Besonderheit (2026):** Das Remastered-Update wertet Optik, Gesichter & Laub stark auf, erhöht aber die GPU-/CPU-Last. Natives FSR 4 fällt auf dem Deck (RDNA 2) auf FSR 3 zurück; **In-Game Frame Gen ruckelt auf dem Deck**.

> **⚡ TL;DR:** **Raytracing & HairWorks AUS**, **In-Game Frame Gen AUS**, **Texturen = `Ultra`**, Upscaler auf **Intel XeSS (`Quality`)** (oder **`HelixSR HLX FSR 4`**). Für butterweiche **60–85 FPS** kombiniere stabile 30–45 Basis-FPS mit **`Decky LSFG-VK 2.0` (`2x`)** *(Present-Mode nicht auf Mailbox!)* oder **`MAKO 5.5`**.

---

## 🛠️ Schritt 1: Optimale In-Game-Einstellungen

| Einstellung | Empfehlung | Hinweis |
| :--- | :--- | :--- |
| **Auflösung** | `1280×800`, VSync AUS | SteamOS-Filter `Linear` |
| **Upscaler (Ohne Mods)** | **Intel XeSS (`Quality` / `Quality+`)** | Deutlich ruhiger als FSR bei Bäumen & Gras im Remaster |
| **In-Game Frame Generation** | **AUS** | Verursacht auf dem Deck starke Ruckler/Artefakte |
| **Raytracing & NVIDIA HairWorks** | **Beide AUS** | Massive FPS-Fresser |
| **Texture Quality** | **`Ultra`** | Minimaler FPS-Verlust, riesiger Optik-Gewinn |
| **Shadows & Screen Space Reflections** | `Low` bis `Medium` | Wichtig für Novigrad & Toussaint |
| **Foliage Visibility & Grass Density** | `Medium` *(Novigrad/Wald: `Low`)* | Hält 1%-Lows beim Reiten stabil |
| **Background Characters** | `Low` / `Medium` | Entlastet die CPU in Novigrad |
| **Motion Blur / Blur** | **AUS** | Verbessert Upscaling-Schärfe |

---

## 🚀 Schritt 2: Frame Generation & Singleplayer-Upgrade

* **`Decky LSFG-VK 2.0` (Sweet Spot fürs Remaster!):**
  * Basis-FPS auf **`30 FPS`** (LCD / 100 % stabil auch in Novigrad) oder **`40–45 FPS`** (OLED) begrenzen.
  * `Decky LSFG-VK 2.0`: **`2x`**, *Performance Mode EIN*, *FP16 EIN*, *Flow Scale 66–75 %*.
  * **Wichtiger Fix:** Falls du Bewegungs-Artefakte siehst, stelle den Present-Mode auf Standard/`FIFO` (kein `Mailbox`)!
* **`MAKO 5.5`:** `MAKO FG`, *Adaptive* (Ziel `60` LCD / `80` OLED) – fängt den Unterschied zwischen offenen Wiesen und dichtem Novigrad elegant auf.
* **Singleplayer-Upgrade:** Teste **[HelixSR (`HLX FSR 4.1.2 Lite`)](../methods/05-helixsr-fsr4-lite-dlss.md)** für das ruhigste Laub im Remaster.

---

## 💡 Zusätzliche Performance-Tipps speziell für Witcher 3 Remastered

* **Launcher überspringen:** Füge in den Steam-Startoptionen `--launcher-skip` hinzu, um den REDlauncher zu umgehen und schneller direkt ins Spiel zu starten.
* **Fallback bei reinem Fokus auf native 60 FPS:** Über *Steam → Eigenschaften → Betas* stehen bei Bedarf auch ältere DX11-/Classic-Branches zur Verfügung, die extrem akkuschonend mit 60 FPS nativ laufen.

---

[⬅️ Baldur’s Gate 3](./04-baldurs-gate-3.md) | [🏠 Hauptseite](../README.md) | [Weiter: Palworld ➡️](./06-palworld.md)
