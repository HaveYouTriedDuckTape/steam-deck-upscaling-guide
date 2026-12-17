[⬅️ Methode 5: HelixSR (FSR 4.1 Lite & DLSS)](./05-helixsr-fsr4-lite-dlss.md) | [🏠 Hauptseite](../README.md) | [Methode 7: Post-Processing (vkBasalt & ReShade) ➡️](./07-postprocessing-vkbasalt-reshade.md)

# 6. OptiScaler, `Decky-Framegen` & `DittoSR` (Upscaler-Tausch & Motion-Vector-FG)

> **Stand:** Dezember 2026 | **Anti-Cheat:** ❌ **NUR SINGLEPLAYER!**  
> **Repos:** [`optiscaler/OptiScaler`](https://github.com/optiscaler/OptiScaler) · [`xXJSONDeruloXx/Decky-Framegen`](https://github.com/xXJSONDeruloXx/Decky-Framegen) · [`Vancete/DittoSR`](https://github.com/Vancete/DittoSR)

Wenn ein Singleplayer-Spiel nur **NVIDIA DLSS** oder veraltetes, flimmerndes **FSR 2.0/2.1** bietet – oder wenn du **echte Motion-Vector-Frame-Generation** (ohne HUD-Artefakte) nachrüsten möchtest – ist **OptiScaler** der Goldstandard. In Kombination mit dem neuen Handheld-Upscaler **`DittoSR`** bekommst du zudem maximale Effizienz bei extrem niedrigem GPU-Verbrauch.

---

## 🔍 Wie die Tools zusammenwirken

* **OptiScaler (`v0.9.4` / `WIP v10`):** Übersetzt DLSS-, FSR-2/3- und XeSS-Aufrufe eines Spiels in den Upscaler deiner Wahl (**FSR 3.1.x**, **Intel XeSS**, **FSR 4** oder Plugins wie **DittoSR**).
* **FakeNVAPI & `OptiPatcher`:** Schalten die ausgegrauten DLSS- und DLSS-Frame-Gen-Menüs im Spiel auf AMD-Hardware frei.
* **Motion-Vector-Frame-Gen (`Nukem9 dlssg-to-fsr3`, `OptiFG`, `XeFG`):** Wandelt DLSS Frame Gen in **AMD FSR 3 FG** oder **Intel XeFG** um – oder fügt via `OptiFG` (experimentell) FG in Spiele ohne eigene FG-Schnittstelle ein. Das **HUD/UI** wird sauber geschützt.
* **`DittoSR` (Handheld-Geheimtipp Ende 2026):** Ein handgeschriebener, nicht-ML-basierter Temporal-Upscaler speziell für Handhelds & schwächere GPUs. Liefert eine wahrgenommene Bildqualität **zwischen FSR 3.1 und FSR 4.1**, ist dabei aber **deutlich leichter als beide**!

---

## ⚖️ Bewertung

| Kriterium | Bewertung | Details |
| :--- | :---: | :--- |
| **Bildqualität** | ⭐⭐⭐⭐☆–⭐⭐⭐⭐⭐ | Sauberste Frame Generation (echte Motion Vectors); ersetzt schlechtes FSR 2 durch XeSS / FSR 3.1 / DittoSR. |
| **FPS-Gewinn** | ⭐⭐⭐⭐⭐ | Besonders stark in Kombination aus **DittoSR** (minimaler Overhead) + **FSR 3 FG / XeFG**. |
| **Input-Lag** | 🟡 Gering–Mittel | Direkter als Post-Processing-FG; ~30–40 Basis-FPS bleiben empfohlen. |
| **Anti-Cheat** | ❌ **UNSICHER** | **DLL-Injektion/Austausch – niemals in Online-Spielen verwenden!** |

---

## 🛠️ Anleitung A: OptiScaler bequem über `Decky-Framegen`

### Schritt 1: Installation
1. Lade im Desktop Mode die aktuelle ZIP von [`github.com/xXJSONDeruloXx/Decky-Framegen/releases`](https://github.com/xXJSONDeruloXx/Decky-Framegen/releases) herunter.
2. Installiere sie im Gaming Mode über *Decky → Entwickler → Plugin aus ZIP installieren*.
3. Öffne **Decky-Framegen** und klicke auf **`Setup OptiScaler Mod`** (installiert OptiScaler 0.9.4 inkl. FFX 2.3 SDK, Nukem9-Mod, FakeNVAPI und RDNA2-FSR4-Kompatibilitätspfade).

### Schritt 2: Spiel konfigurieren
`Decky-Framegen` bietet zwei getrennte Methoden:
* **Standard-Methode (Empfohlen):** Klicke auf **`Copy launch options`** und füge den kopierten Befehl in *Steam → Spiel → Eigenschaften → Allgemein → Startoptionen* ein.
* **Manual Mode (Optional für Wrapper-Befehle):** Aktiviere *Manual Mode* im Plugin und nutze **`Copy Patch Command`** (zum Aktivieren) bzw. **`Copy Unpatch Command`** (zum Entfernen).

### Schritt 3: Im Spiel aktivieren
1. Belege eine Rücktaste (z. B. **R4**) auf **`Insert` (Einfg)**.
2. Starte das Spiel und wähle im Grafikmenü **DLSS** (und ggf. **DLSS Frame Generation**).
3. Drücke **`Insert`**, um im OptiScaler-Overlay **FSR 3.1.x** oder **XeSS** auszuwählen, prüfe bei aktivem `OptiFG` den **HUD-Fix** und klicke auf **`Save INI`**.

*(Hinweis zu FSR 4 INT8 über OptiScaler 0.9.4: Auf RDNA 2 wähle in `Decky-Framegen` bevorzugt den „Valve RDNA2 Compatibility“-Pfad oder das separat gebündelte `FSR 4.0.2c`, da beim regulären 4.1.1-SDK-Pfad das Diagnose-Wasserzeichen teilweise aktiv bleibt – für FSR 4 ist aktuell [HelixSR](./05-helixsr-fsr4-lite-dlss.md) meist die bessere Wahl!)*

---

## 🛠️ Anleitung B: `DittoSR` (Maximale Effizienz auf dem Steam Deck)

Ideal, wenn ein Singleplayer-Spiel im GPU-Limit steckt und selbst `HLX FSR 4` zu schwer ist:

1. Lade die aktuelle Release von [`github.com/Vancete/DittoSR`](https://github.com/Vancete/DittoSR) herunter.
2. **Weg 1 – Direkter Drop-in (DX12-Spiele mit FSR 3.1+ oder XeSS):**
   * Starte den mitgelieferten Loader (oder ersetze die Spiel-DLL mit automatischem Backup im Ordner `dittosr-backup/`).
   * Wähle im Spiel einfach **FSR 3.1** oder **XeSS** aus.
   * Über eine kleine `dittosr.ini` neben der DLL steuerst du Schärfe und `frame_weight` (`0.25`–`4`, Standard `2`; `F9` lädt live neu, `F10` schaltet im Debug-Modus live zum Vergleich zwischen Original-FSR und DittoSR um).
3. **Weg 2 – Über OptiScaler Plugin-API (DX11 & DX12):**
   * Mit aktuellen OptiScaler-Builds (ab Plugin-API / `v10`) erscheint im OptiScaler-Menü direkt ein eigener **`DittoSR`-Tab** – damit läuft DittoSR sogar nativ in **DirectX-11-Spielen** als NGX-Runtime!

---

[⬅️ Methode 5: HelixSR (FSR 4.1 Lite & DLSS)](./05-helixsr-fsr4-lite-dlss.md) | [🏠 Hauptseite](../README.md) | [Methode 7: Post-Processing (vkBasalt & ReShade) ➡️](./07-postprocessing-vkbasalt-reshade.md)
