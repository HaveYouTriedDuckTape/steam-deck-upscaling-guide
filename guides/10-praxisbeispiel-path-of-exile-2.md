[⬅️ Methode 9: Game-Streaming](./09-streaming-moonlight-geforcenow.md) | [🏠 Hauptseite](../README.md)

# 10. Praxisbeispiel: Path of Exile 2 (Version 1.0) optimal auf dem Steam Deck

> **Stand:** Dezember 2026 (`PoE 2 Version 1.0.0` – Full Release seit 11.12.2026) | **Status:** ✅ **Steam Deck Verified** | **Speicherbedarf:** ~150–155 GB SSD

**Path of Exile 2** ist das perfekte Praxisbeispiel für das Zusammenspiel aller Methoden: Mit **Patch 1.0.0** erhielt das Spiel nicht nur den **Steam Deck Verified**-Status und spürbare CPU-Optimierungen, sondern auch ein großes Upgrade aller In-Game-Upscaler (**AMD FSR 4.1 / 3.1.6**, **Intel XeSS 3.0**, **NVIDIA DLSS 4.5**). Gleichzeitig bleibt das Spiel im dichten Endgame extrem CPU-hungrig – und strikt online!

---

## ⚠️ WICHTIG: Welche Methoden sind in Path of Exile 2 sinnvoll & erlaubt?

| Methode | Status für PoE 2 | Begründung |
| :--- | :---: | :--- |
| **In-Game Intel XeSS 3.0 / AMD FSR 3.1.6 + DRS** | ✅ **Pflicht-Basis** | Offiziell integriert, 100 % sicher, kein natives Frame Gen im Spiel. |
| **SteamOS / APU-Tuning (40 Hz, GPU-Clock, Sound Low)** | ✅ **Sehr empfohlen** | Entlastet die CPU im Endgame und glättet Frame-Pacing. |
| **MAKO 5.5 (`Adaptive FG`) oder `LSFG-VK 2.0`** | 🟢 **Gut nutzbar*** | Vulkan-Post-Processing ohne Spieldatei-Änderung; hilft bei 30→60 / 40→80 FPS (*Nutzung in Online-Spielen auf eigenes Risiko; bei Bossen/Hardcore auslassen*). |
| **Apollo+Moonlight / GeForce NOW** | ✅ **Beste Endgame-Lösung** | Konstante 60–90 FPS selbst in extremen Tier-15+-Breach/Delirium-Maps *(Hinweis: GeForce NOW erfordert für PoE 2 ein bezahltes Abo, kein Free-Tier)*. |
| **HelixSR / OptiScaler / Decky-Framegen / DittoSR** | ❌ **STRIKT VERBOTEN!** | **Akutes Bannrisiko!** Client-/DLL-Modifikationen verstoßen gegen die Nutzungsbedingungen von Grinding Gear Games. |

> [!CAUTION]
> **Nutze in Path of Exile 2 niemals HelixSR, OptiScaler, Decky-Framegen oder DittoSR!** Das Injizieren oder Austauschen von DLLs verstößt gegen die AGB und kann zu Verwarnungen oder permanenten Account-Sperren führen.

---

## 🏆 Schritt 1: Die besten In-Game-Einstellungen (PoE 2 Version 1.0)

### Welcher Upscaler auf dem Steam Deck?
* **🥇 Intel XeSS 3.0 (`Quality` oder `Balanced`):** Beste Bildruhe auf 800p – dünne Bodenmarkierungen von Bossen, Blitzeffekte und Umrisse bleiben deutlich lesbarer.
* **🥈 AMD FSR (`3.1.6` auf RDNA 2, `Quality` / `Balanced`):** Oft 3–6 FPS schneller als XeSS, aber in Bewegung etwas unruhiger.
* *(Hinweis zu ProtonDB-Berichten direkt nach dem 1.0-Launch: Falls du nach Gebietswechseln ungewöhnliche Frame-Drops erlebst, teste **Proton Experimental** / aktuelles **GE-Proton**, wechsle testweise zwischen **DX12 & Vulkan** oder deaktiviere kurzzeitig den In-Game-Upscaler zum Gegentest.)*

### Empfohlene Grafik- & CPU-Einstellungen

| Einstellung | Kampagne / Beste Balance (40 FPS) | Endgame / Max-Stabilität (30 FPS Lock) |
| :--- | :--- | :--- |
| **Renderer** | **DirectX 12** *(Vulkan als Alternative testen)* | **DirectX 12** |
| **Auflösung** | **1280×800** (Vollbild) | **1280×800** (Vollbild) |
| **Upscale Mode** | **Intel XeSS 3.0** *(oder FSR)* | **Intel XeSS 3.0** *(oder FSR)* |
| **Image Quality** | **Quality / Balanced** | **Balanced** |
| **Sharpness** | **35 % – 50 %** | **30 % – 40 %** |
| **Dynamic Culling** | **EIN** *(extrem wichtig!)* | **EIN** |
| **Dynamic Resolution** | **EIN (Ziel: 40 FPS)** *(oder Aus für konstante Schärfe)* | **EIN (Ziel: 30–35 FPS)** |
| **Engine Multithreading** | **EIN (Pflicht!)** | **EIN (Pflicht!)** |
| **Lighting** | **Shadows** *(GI AUS = +15–25 % FPS!)* | **Shadows** |
| **Shadow Quality** | **Low** | **Low** |
| **Sun Shadow / Water** | **Low** | **Low** |
| **Texture Quality** | **Medium** *(schont VRAM)* | **Medium** |
| **Sound Channel Count** *(Audio-Tab!)* | **Medium / Low** | **Low** *(riesiger kostenloser CPU-Gewinn!)* |

> [!TIP]
> **Die 2 größten Geheimwaffen für PoE 2 auf dem Steam Deck:**
> 1. **Lighting → `Shadows` (ohne Global Illumination):** Größter einzelner GPU-Booster.
> 2. **Audio → Sound Channel Count → `Low`:** Spart in dichten Endgame-Kämpfen mit hunderten Treffern enorm viel **CPU-Leistung** und stabilisiert die 1%-Lows!

---

## ⚙️ Schritt 2: SteamOS- & APU-Tuning für PoE 2

1. **Kompatibilität:** **Proton Experimental** oder aktuelles **GE-Proton** testen.
2. **Framerate-Lock (ohne Frame Gen):**
   * Kampagne: **40 FPS / 40 Hz** (LCD) bzw. **40 FPS @ 80 Hz** (OLED).
   * Dichtes Endgame: **30 FPS / 60 Hz** für gleichmäßiges Frame-Pacing.
3. **CPU-Entlastung:** Wenn die CPU im Overlay bei 95–100 % hängt, limitiere den **Manuellen GPU-Takt** testweise auf **1100–1200 MHz**, damit mehr Strom aus dem 15-Watt-Budget an die CPU geht.

---

## 🚀 Schritt 3 (Optional): 60–80 FPS mit **MAKO 5.5** (oder `LSFG-VK 2.0`)

Da PoE 2 nativ kein Frame Generation besitzt, kannst du bei stabilen **30–40 Basis-FPS** mit **[MAKO 5.5](./03-mako-5-5.md)** (kostenlos) oder **[Lossless Scaling](./04-lossless-scaling-lsfg-vk.md)** das Bild deutlich flüssiger machen:

* **Empfohlenes Setup mit MAKO 5.5:**
  * Im Spiel: **Foreground FPS Cap** auf **30** (LCD) oder **40** (OLED).
  * In `MAKO Decky`: **Model = `MAKO FG`**, **Mode = `Adaptive`** (Ziel: `60` auf LCD / `80` auf OLED), **Quality = `Balanced`** (oder `Performance` bei voller Map), **Flow Scale = `75–80 %`**.
* **Bei Pinnacle-Bossen oder im Hardcore-Modus:** Frame Generation ausschalten, um minimales Input-Lag zu behalten.

---

## ☁️ Schritt 4: Juiced Endgame ohne Hardware-Kompromisse

Im extremen Endgame (volle Atlas-Maps mit Breach, Delirium & Projektil-Stürmen) stößt die 4-Kern-APU physikalisch an ihre Grenzen. Für konstante 60–90 FPS bei maximaler Übersicht:
* **Lokal vom eigenen PC:** **[Apollo + Moonlight](./09-streaming-moonlight-geforcenow.md)**
* **Ohne Gaming-PC:** **[NVIDIA GeForce NOW (Native SteamOS-App)](./09-streaming-moonlight-geforcenow.md)** *(bezahlter Tarif erforderlich)*

---

[⬅️ Methode 9: Game-Streaming](./09-streaming-moonlight-geforcenow.md) | [🏠 Zurück zur Hauptseite](../README.md)
