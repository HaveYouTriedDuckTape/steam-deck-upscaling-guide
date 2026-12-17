[⬅️ Methode 6: OptiScaler, Decky-Framegen & DittoSR](./06-optiscaler-decky-framegen-dittosr.md) | [🏠 Hauptseite](../README.md) | [Methode 8: SteamOS & Hardware-Optimierung ➡️](./08-steamos-hardware-optimierung.md)

# 7. Post-Processing, Nachschärfung, SMAA & AutoHDR (`vkBasalt` & `LetMeReShade`)

> **Stand:** Dezember 2026 | **Repos:** [`simons-public/steam-deck-vkbasalt-install`](https://github.com/simons-public/steam-deck-vkbasalt-install) · [`Cliffback/LetMeReShade`](https://github.com/Cliffback/LetMeReShade)

Wenn ein Spiel zwar flüssig läuft, aber durch Zwangs-TAA oder Upscaling verwaschen aussieht (oder teures In-Game-Anti-Aliasing zu viel Leistung kostet), holen leichtgewichtige Post-Processing-Shader das letzte Quäntchen Schärfe und Kontrast aus dem Display – auf dem **Steam Deck OLED** sogar inklusive **AutoHDR**.

---

## 💡 Kurz-Tipp vorab: Nutzt du schon MAKO 5.5?

> [!NOTE]
> Wenn du bereits **[MAKO 5.5](./03-mako-5-5.md)** installiert hast, ist **`vkBasalt` bereits fertig gebündelt integriert**! Du kannst Shader und Schärfung direkt im MAKO-Plugin aktivieren, ohne etwas extra zu installieren.

---

## ⚖️ Bewertung

| Tool | Stärke | FPS-Kosten | Anti-Cheat |
| :--- | :--- | :---: | :---: |
| **`vkBasalt` (CAS / SMAA)** | Extrem leichtgewichtige Nachschärfung & Kantenglättung für Vulkan/DXVK | ~0,5–2 FPS | 🟢 Vulkan-Layer (meist unkritisch) |
| **`LetMeReShade` (ReShade + AutoHDR)** | Riesige Shader-Auswahl, OLED-AutoHDR, bequemes Decky-Menü | ~1–4 FPS (je nach Shader) | 🟡 **Vorsicht** (DLL-Injektion – lieber offline nutzen!) |

---

## 🛠️ Anleitung A: Standalone `vkBasalt` (User-Space, ohne Root)

### Schritt 1: Installation im Desktop Mode
Öffne im Desktop Mode die **Konsole** und führe das User-Space-Installationsskript aus (verändert nicht das schreibgeschützte SteamOS-Dateisystem):

```bash
wget https://github.com/simons-public/steam-deck-vkbasalt-install/raw/main/vkbasalt_install.sh
bash vkbasalt_install.sh
```

> [!IMPORTANT]
> **Wichtige Korrektur für gezielte Aktivierung pro Spiel:** Standardmäßig trägt dieses Skript `"SteamDeck": "1"` als Auslöser ein – dadurch ist `vkBasalt` in **allen** Spielen aktiv. Wenn du es stattdessen nur gezielt pro Spiel per `ENABLE_VKBASALT=1` einschalten möchtest, öffne `~/.local/share/vulkan/implicit_layer.d/vkBasalt.json` (und `vkBasalt.x86.json`) und ändere den Eintrag unter `enable_environment` zurück auf:
> ```json
> "enable_environment": { "ENABLE_VKBASALT": "1" }
> ```

### Schritt 2: Konfiguration (`~/.config/vkBasalt/vkBasalt.conf`)
```ini
# Beim Spielstart sofort aktivieren
enableOnLaunch = True

# Aktive Effekte (z. B. nur cas, oder smaa:cas als Ersatz für teures In-Game-AA)
effects = cas

# AMD Contrast Adaptive Sharpening (0.0 bis 1.0)
# Empfehlung für 800p Steam Deck: 0.25 bis 0.40
casSharpness = 0.30

# Taste zum Live-Umschalten im Spiel
toggleKey = Home
```

### Schritt 3: Pro Spiel starten
Setze in Steam unter *Eigenschaften → Startoptionen*:
```bash
ENABLE_VKBASALT=1 %command%
```

---

## 🛠️ Anleitung B: `LetMeReShade` (ReShade & AutoHDR im Gaming Mode)

> [!NOTE]
> Das ursprüngliche Repo (`itsOwen/LetMeReShade`) wurde im September 2026 archiviert. Die aktive Weiterentwicklung liegt unter **[`Cliffback/LetMeReShade`](https://github.com/Cliffback/LetMeReShade)** (inkl. ReShade-Updates, Heroic-Support und **AutoHDR für das Steam Deck OLED**).

1. Lade die aktuelle ZIP von [`github.com/Cliffback/LetMeReShade/releases`](https://github.com/Cliffback/LetMeReShade/releases) herunter.
2. Installiere sie im Gaming Mode über *Decky → Entwickler → Plugin aus ZIP installieren*.
3. Wähle im Plugin das gewünschte Singleplayer-Spiel und patche es.
4. Belege eine Rücktaste (z. B. **L5**) auf **`Home` (Pos1)**, um im Spiel das ReShade-Overlay zu öffnen und dort moderates **AMD CAS (`0.25`–`0.40`)**, **SMAA** oder auf dem OLED **AutoHDR** zu aktivieren.

> [!TIP]
> **OLED-Bonus für echte HDR-Fixes:** Für Spiele mit defektem oder fehlendem nativen HDR lohnt sich neben AutoHDR auch ein Blick auf **RenoDX** (Engine-Level-HDR-Addons für ReShade).

---

[⬅️ Methode 6: OptiScaler, Decky-Framegen & DittoSR](./06-optiscaler-decky-framegen-dittosr.md) | [🏠 Hauptseite](../README.md) | [Methode 8: SteamOS & Hardware-Optimierung ➡️](./08-steamos-hardware-optimierung.md)
