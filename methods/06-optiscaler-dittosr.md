[⬅️ 05 – HelixSR](./05-helixsr-fsr4-lite-dlss.md) | [🏠 Hauptseite](../README.md) | [Weiter: 07 – Post-Processing & HDR ➡️](./07-postprocessing-hdr.md)

# 06. OptiScaler, `Decky-Framegen` & `DittoSR`

> **Stand:** Dezember 2026 | **Anti-Cheat:** ❌ **NUR SINGLEPLAYER!**  
> **Repos:** [`optiscaler/OptiScaler`](https://github.com/optiscaler/OptiScaler) · [`xXJSONDeruloXx/Decky-Framegen`](https://github.com/xXJSONDeruloXx/Decky-Framegen) · [`Vancete/DittoSR`](https://github.com/Vancete/DittoSR)

> **⚡ TL;DR:** Zwei starke Werkzeuge für **Singleplayer-Spiele**:
> 1. **OptiScaler (`Decky-Framegen`)** tauscht altes FSR 2 / DLSS gegen **FSR 3.1 / XeSS** und schaltet **sauberes Motion-Vector-Frame-Generation** (ohne HUD-Artefakte) frei.
> 2. **`DittoSR`** ist der **effizienteste Handheld-Upscaler** (~0,56 ms statt ~1,89 ms bei FSR 3.1) – ideal, wenn jeder einzelne GPU-Frame zählt!

> [!CAUTION]
> **NIEMALS in Online-/Anti-Cheat-Spielen einsetzen!** Beide Tools arbeiten über DLL-Austausch/Injektion.

---

## 🛠️ Teil A: OptiScaler via `Decky-Framegen`

### Installation & Einrichtung
1. Aktuelle ZIP von [`github.com/xXJSONDeruloXx/Decky-Framegen/releases`](https://github.com/xXJSONDeruloXx/Decky-Framegen/releases) laden und über den Decky-Entwicklermodus installieren.
2. Im Plugin **`Setup OptiScaler Mod`** ausführen (richtet OptiScaler inkl. FFX SDK, Nukem9 `dlssg-to-fsr3`, `OptiFG` & `FakeNVAPI` ein).
3. Spiel verknüpfen:
   * **Standard-Methode (Empfohlen):** **`Copy launch options`** klicken und in *Steam → Spiel → Eigenschaften → Startoptionen* einfügen.
   * **Manual Mode (Wrapper):** Optional *Manual Mode* aktivieren und **`Copy Patch Command`** (bzw. **`Copy Unpatch Command`** zum Entfernen) nutzen.
4. Rücktaste auf **`Insert` (Einfg)** belegen, im Spiel **DLSS** (+ ggf. **DLSS Frame Gen**) einschalten, mit **`Insert`** den Ziel-Upscaler (**FSR 3.1** oder **XeSS**) + ggf. **HUD-Fix** konfigurieren und **`Save INI`** klicken.

*(Hinweis: Für KI-Upscaling per FSR 4 ist auf dem Steam Deck aktuell [HelixSR (`HLX FSR 4.1.2 Lite`)](./05-helixsr-fsr4-lite-dlss.md) meist besser als das schwere Standard-INT8-Modell in OptiScaler 0.9.4, bei dem teils das Diagnose-Wasserzeichen sichtbar bleibt.)*

---

## 🛠️ Teil B: `DittoSR` (Ultraleichter Handheld-Upscaler)

`DittoSR` ist ein handgeschriebener **Non-ML-Temporal-Upscaler** (nur 4 Compute-Passes), der optisch oft zwischen FSR 3.1 und FSR 4.1 liegt, aber einen Bruchteil der GPU-Zeit benötigt.

1. Release von [`github.com/Vancete/DittoSR`](https://github.com/Vancete/DittoSR) laden.
2. **Weg 1 – Direkter Drop-in (DX12-Spiele mit FSR 3.1+ oder XeSS):** Loader ausführen (legt Backup in `dittosr-backup/` an) und im Spiel FSR 3.1 oder XeSS wählen. Feintuning über `dittosr.ini` (`frame_weight` Standard `2`, Live-Reload per `F9`).
3. **Weg 2 – Über OptiScaler Plugin-API (DX11 & DX12):** In aktuellen OptiScaler-Builds (`v10` / Plugin-API) direkt den **`DittoSR`-Tab** im Overlay wählen – damit läuft DittoSR sogar in **DX11-Spielen**.

---

[⬅️ 05 – HelixSR](./05-helixsr-fsr4-lite-dlss.md) | [🏠 Hauptseite](../README.md) | [Weiter: 07 – Post-Processing & HDR ➡️](./07-postprocessing-hdr.md)
