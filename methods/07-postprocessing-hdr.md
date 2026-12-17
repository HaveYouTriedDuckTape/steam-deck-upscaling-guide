[⬅️ 06 – OptiScaler & DittoSR](./06-optiscaler-dittosr.md) | [🏠 Hauptseite](../README.md) | [Weiter: 08 – System- & Hardware-Tuning ➡️](./08-system-hardware-tuning.md)

# 07. Post-Processing, Nachschärfung & OLED-HDR (`vkBasalt` & `LetMeReShade`)

> **Stand:** Dezember 2026 | **Repos:** [`simons-public/steam-deck-vkbasalt-install`](https://github.com/simons-public/steam-deck-vkbasalt-install) · [`Cliffback/LetMeReShade`](https://github.com/Cliffback/LetMeReShade)

> **⚡ TL;DR:** Rettet verwaschene TAA-/Upscaling-Spiele mit **AMD CAS** (~0,5–2 FPS Kosten) und spart FPS, wenn teures In-Game-AA durch leichtes **SMAA** ersetzt wird. **Tipp:** Nutzt du bereits [MAKO 5.5](./03-mako-5-5.md), ist `vkBasalt` dort bereits integriert!

---

## 🛠️ Weg A: Standalone `vkBasalt` (ohne Root, Vulkan-Layer)

1. Im Desktop Mode (Konsole) installieren:
   ```bash
   wget https://github.com/simons-public/steam-deck-vkbasalt-install/raw/main/vkbasalt_install.sh
   bash vkbasalt_install.sh
   ```
2. **Wichtig für gezielte Aktivierung pro Spiel:** Das Skript nutzt ab Werk `"SteamDeck": "1"` (aktiviert es global für alle Spiele). Ändere in `~/.local/share/vulkan/implicit_layer.d/vkBasalt.json` (und `vkBasalt.x86.json`) den Eintrag auf:
   ```json
   "enable_environment": { "ENABLE_VKBASALT": "1" }
   ```
3. Konfiguration in `~/.config/vkBasalt/vkBasalt.conf` anlegen:
   ```ini
   enableOnLaunch = True
   effects = cas            # Oder: smaa:cas (wenn In-Game-AA ausgeschaltet wird!)
   casSharpness = 0.30      # Sweet Spot auf 800p: 0.25 - 0.40
   toggleKey = Home
   ```
4. In den Steam-Startoptionen des gewünschten Spiels eintragen:
   ```bash
   ENABLE_VKBASALT=1 %command%
   ```

---

## 🛠️ Weg B: `LetMeReShade` (ReShade, vkBasalt & OLED AutoHDR)

> [!NOTE]
> `itsOwen/LetMeReShade` wurde im Sept. 2026 archiviert – nutze den aktiven Fork **[`Cliffback/LetMeReShade`](https://github.com/Cliffback/LetMeReShade)**! *(Für ReShade wegen DLL-Injektion gilt: am besten nur im Singleplayer nutzen.)*

1. Aktuelle ZIP von [`github.com/Cliffback/LetMeReShade/releases`](https://github.com/Cliffback/LetMeReShade/releases) laden und über den Decky-Entwicklermodus installieren.
2. Im Gaming Mode das gewünschte Spiel im Plugin patchen und eine Rücktaste auf **`Home` (Pos1)** legen.
3. Im Overlay moderates **AMD CAS (`0.25–0.40`)**, **SMAA** oder auf dem **Steam Deck OLED** **AutoHDR** aktivieren.
4. **Profi-Tipp für OLED-Besitzer:** Für Spiele mit kaputtem/fehlendem nativen HDR lohnt zusätzlich **RenoDX** (Engine-Level-HDR-Addons für ReShade).

---

[⬅️ 06 – OptiScaler & DittoSR](./06-optiscaler-dittosr.md) | [🏠 Hauptseite](../README.md) | [Weiter: 08 – System- & Hardware-Tuning ➡️](./08-system-hardware-tuning.md)
