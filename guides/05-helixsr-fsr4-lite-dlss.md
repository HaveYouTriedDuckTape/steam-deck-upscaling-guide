[⬅️ Methode 4: Lossless Scaling (lsfg-vk)](./04-lossless-scaling-lsfg-vk.md) | [🏠 Hauptseite](../README.md) | [Methode 6: OptiScaler, Decky-Framegen & DittoSR ➡️](./06-optiscaler-decky-framegen-dittosr.md)

# 5. HelixSR (`HLX FSR 4.1.2 Lite`, `HLX DLSS 3.7` & HelixSR FG)

> **Stand:** Dezember 2026 (`HelixSR 3.4.1` / `HelixSR-Decky 0.1.54`) | **Anti-Cheat:** ❌ **NUR SINGLEPLAYER!**  
> **Repos:** [`lonewolf0622/HelixSR`](https://github.com/lonewolf0622/HelixSR) & [`dawoodtogoo2020-code/HelixSR-Decky`](https://github.com/dawoodtogoo2020-code/HelixSR-Decky)

Lange galt echtes KI-Upscaling (wie AMD FSR 4 oder NVIDIA DLSS) auf der RDNA-2-GPU des Steam Decks als zu langsam. **HelixSR** ändert das Ende 2026 grundlegend: Mit **„FSR 4.1 LITE HLX“ (`HLX FSR 4`)** läuft AMDs abgespecktes **FSR 4.1.2.4555 Lite**-Modell erstmals praxistauglich auf dem Steam Deck – und liefert die **derzeit beste Upscaling-Bildqualität für Singleplayer-Spiele**.

---

## 🔍 Was in HelixSR 3.4.1 steckt

HelixSR bringt eine eigene angepasste OptiScaler-Variante (**HelixSR Scaler 2.3.1**) sowie mehrere hochoptimierte KI-Upscaler für RDNA 2 / Steam Deck mit:

| Modus in HelixSR | Basis-Modell | Eigenschaften auf dem Steam Deck |
| :--- | :--- | :--- |
| **`HLX FSR 4`** ⭐ *(Top-Tipp)* | **AMD FSR 4.1.2.4555 Lite** | Deutlich schneller als volles FSR 4 (~5–6 ms), enorm ruhiges und bewegungsscharfes Bild. Auch als FSR-3.1-Drop-in nutzbar. |
| **`HLX DLSS`** *(Default)* | **NVIDIA DLSS Model E (3.7)** | Lokal aus offizieller NVIDIA-DLL gebaut; dank **DeepReuse** bis zu ~23 % schneller (~4,8 ms). Extrem detailliert im Stand, in Bewegung teils etwas weicher als HLX FSR 4. |
| **`HLX FSR 4 Full`** | **AMD FSR 4.1.2 (Volles Netz)** | INT8-Kernels für RDNA 2; maximal scharf, aber für das Steam Deck meist zu rechenintensiv. |
| **`HLX DLSS Preset K`** | **NVIDIA DLSS 4 Preset K** | Schärfer als Model E, aber ~2,5x teurer – auf dem Deck nur bei sehr leichten Spielen sinnvoll. |
| **`HelixSR Custom FG`** | **Eigenes Motion-Vector-FG** | 2x bis 6x inkl. Dynamic MFG (für DX12-Spiele mit DLSS FG); zusätzlich bleiben AMD FSR FG & Intel XeFG wählbar. |

---

## ⚖️ Bewertung

| Kriterium | Bewertung | Details |
| :--- | :---: | :--- |
| **Bildqualität** | ⭐⭐⭐⭐⭐ | **Qualitätskönig Ende 2026!** *HLX FSR 4 Balanced/Performance* schlägt oft *FSR 3 Quality*. |
| **FPS-Gewinn** | ⭐⭐⭐☆☆ | Höherer GPU-Overhead als FSR 3.1/DittoSR – wird aber durch nutzbare niedrigere Render-Stufen ausgeglichen. |
| **Input-Lag** | 🟢 Niedrig | Reines Upscaling; bei aktiviertem HelixSR FG geringer als bei Post-Processing-FG. |
| **Aufwand** | 🟡 Mittel | Mit `HelixSR-Decky` komfortabel im Gaming Mode verwaltbar. |
| **Anti-Cheat** | ❌ **UNSICHER** | **Injiziert/ersetzt DLLs – strikt verboten in Online-/Anti-Cheat-Spielen!** |

> [!CAUTION]
> **NIEMALS in Online- oder Anti-Cheat-Spielen installieren!** (z. B. *Path of Exile 2*, *Destiny 2*, *Helldivers 2*, *Elden Ring Online*).

---

## 🛠️ Schritt-für-Schritt-Anleitung (mit `HelixSR-Decky`)

### Voraussetzungen
* **[Decky Loader](https://decky.xyz/)** ist installiert.
* Ein **Singleplayer-Spiel** mit DirectX 12, DirectX 11 oder Vulkan und DLSS-, FSR-2/3- oder XeSS-Unterstützung.

### Schritt 1: `HelixSR-Decky` installieren
1. Lade im Desktop Mode die aktuelle Release-ZIP (z. B. `HelixSR-Decky-0.1.54.zip`) herunter:
   👉 [`github.com/dawoodtogoo2020-code/HelixSR-Decky/releases`](https://github.com/dawoodtogoo2020-code/HelixSR-Decky/releases)
2. Wechsle in den **Gaming Mode** → Decky (`...` → Stecker) → Zahnrad → **Entwicklermodus aktivieren**.
3. Gehe zu **Entwickler → Plugin aus ZIP installieren** und wähle die ZIP-Datei aus.

### Schritt 2: Spiel mit `HLX FSR 4` (oder `HLX DLSS`) einrichten
1. Beende das Zielspiel und warte, bis alle Steam-Downloads abgeschlossen sind.
2. Öffne **HelixSR Decky** im Decky-Menü.
3. Wähle das gewünschte Spiel und stelle als Release **`3.4.1`** (inkl. `HLX FSR 4` Runtime) ein.
4. Wähle den Installationspfad:
   * **FSR-3.1-Drop-in (am einfachsten, wenn das Spiel FSR 3.1 unterstützt):** Ersetzt direkt den FSR-Upscaler durch `HLX FSR 4`.
   * **HelixSR Scaler (universell für DLSS-, FSR-2- & XeSS-Spiele):** Bindet OptiScaler/HelixSR Scaler ein.
5. Starte die Installation im Plugin und übernehme ggf. die angezeigte Steam-Startoption.
6. *(Tipp)*: Belege in Steam Input eine Rücktaste (z. B. **L4** oder **R4**) auf **`Insert` (Einfg)**, um das Scaler-Menü im Spiel zu öffnen.

### Schritt 3: Optimale Einstellungen im Spiel
1. Aktiviere im Grafikmenü des Spiels **DLSS** (bei Scaler-Route) bzw. **FSR 3** (bei Drop-in).
2. Öffne mit **`Insert`** das Menü und prüfe, ob **`HLX FSR 4`** (oder zum Vergleich `HLX DLSS` + `DeepReuse`) aktiv ist.
3. **Der Steam-Deck-Trick:** Gehe bei der Qualitätsstufe bewusst eine Stufe tiefer auf **`Balanced`** oder **`Performance`**! Da das KI-Modell Details sauber rekonstruiert, erreichst du damit oft **höhere Bildqualität UND ähnliche/bessere FPS** als mit normalem FSR 3 Quality.

> [!TIP]
> **Wenn die GPU am absoluten Limit hängt:** Hat das Spiel keine 5–6 ms GPU-Budget für KI-Upscaling übrig, wechsle für dieses Spiel lieber auf **[DittoSR](./06-optiscaler-decky-framegen-dittosr.md)** (~0,56 ms) oder **[In-Game XeSS / FSR 3.1](./01-ingame-upscaling.md)**.

---

[⬅️ Methode 4: Lossless Scaling (lsfg-vk)](./04-lossless-scaling-lsfg-vk.md) | [🏠 Hauptseite](../README.md) | [Methode 6: OptiScaler, Decky-Framegen & DittoSR ➡️](./06-optiscaler-decky-framegen-dittosr.md)
