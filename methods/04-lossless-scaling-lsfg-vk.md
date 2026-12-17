[⬅️ 03 – MAKO 5.5](./03-mako-5-5.md) | [🏠 Hauptseite](../README.md) | [Weiter: 05 – HelixSR ➡️](./05-helixsr-fsr4-lite-dlss.md)

# 04. Lossless Scaling (`lsfg-vk 2.0` & `Decky LSFG-VK`)

> **Stand:** Dezember 2026 | **Projekte:** [`lsfg-vk.dev`](https://lsfg-vk.dev) · [`xXJSONDeruloXx/decky-lsfg-vk`](https://github.com/xXJSONDeruloXx/decky-lsfg-vk) | **Kosten:** ~6,99 € (Steam)

> **⚡ TL;DR:** Die bewährteste Fixed-Multiplier-Alternative zu MAKO 5.5 (`2x`–`6x`). Dank bindless Vulkan-Pipeline und **FP16-Beschleunigung** extrem effizient auf RDNA 2. **Wichtig:** Installiere die aktuelle GitHub-ZIP (`lsfg-vk 2.0`) und stelle Lossless Scaling auf den Steam-Beta-Branch **`lsfg-vk`**!

---

## 🔍 `Decky LSFG-VK 2.0` vs. `MAKO 5.5`

* **Wann `Decky LSFG-VK 2.0` glänzt:** Sehr konstantes Frame-Pacing bei stabil gelockter Basis (`30→60` LCD / `40→80` oder `45→90` OLED), extrem sauber gepflegte Per-App-Profile über Steam-AppIDs, Live-Steuerung im **`Now Playing`**-Tab, breite Flatpak-Unterstützung (inkl. Runtime `26.08` & Moonlight).
* **Wann `MAKO 5.5` punktet:** Kostenlos (kein Steam-Kauf nötig) und **Adaptive FG** für Spiele mit schwankender Framerate.
* **Praxis-Tipp:** Beide Plugins lassen sich parallel installieren (pro Spiel aber immer nur **eins** aktivieren!).

---

## 🛠️ Schritt-für-Schritt-Installation (Gaming Mode)

### Voraussetzungen
1. **[Decky Loader](https://decky.xyz/)** ist installiert.
2. **Lossless Scaling** ist auf Steam gekauft und auf dem Steam Deck installiert.

### Schritt 1: Beta-Branch `lsfg-vk` aktivieren (Pflicht für v2.0!)
1. In der Steam-Bibliothek **Lossless Scaling** öffnen → **Eigenschaften (Zahnrad) → Spielversionen & Betas**.
2. Branch **`lsfg-vk`** wählen und Update laden lassen.

### Schritt 2: Aktuelle GitHub-ZIP installieren
> [!TIP]
> Der reguläre Decky Store hinkt bei `lsfg-vk 2.0` teils hinterher – lade daher direkt die GitHub-Release!
1. Desktop Mode → [`github.com/xXJSONDeruloXx/decky-lsfg-vk/releases`](https://github.com/xXJSONDeruloXx/decky-lsfg-vk/releases) → **`Decky LSFG-VK.zip`** laden.
2. Gaming Mode → Decky → Zahnrad → **Entwicklermodus aktivieren** → **Plugin aus ZIP installieren**.

### Schritt 3: Einrichten & Spiele profilieren
1. **Decky LSFG-VK** öffnen → **`Install lsfg-vk`** klicken.
2. Spiel in den Tabs (*Steam*, *Non-Steam*, *Flatpaks*) aktivieren – das Plugin setzt alle nötigen Launch-Parameter automatisch *(alte manuelle v1-Einträge wie `~/lsfg %command%` vorher entfernen!)*.

---

## ⚙️ Optimale Steam-Deck-Einstellungen

| Einstellung | Empfehlung | Wirkung |
| :--- | :--- | :--- |
| **FP16 Acceleration** *(Global)* | **EIN** | Nutzt 2:1-FP16-Leistung auf AMD RDNA 2 |
| **FPS Multiplier** | **`2x`** | Beste Balance (30→60 LCD / 40–45→80–90 OLED) |
| **Performance Mode** | **EIN** | Deutlich geringerer GPU-Overhead auf dem Deck |
| **Flow Scale** | **`70–85 %`** | Bei GPU-Engpass auf `70 %` senken |
| **Basis-FPS-Limit** | **Im Spiel setzen** | Stabile Basis (30/40/45) + ggf. *Allow Tearing* im QAM für weniger Lag |

---

## 💻 Desktop-Mode-Installation (ohne Root / ohne `pacman`)

`lsfg-vk` liegt inzwischen auf [`lsfg-vk.dev`](https://lsfg-vk.dev/docs/installation/). Lade den aktuellen Build von [`builds.lsfg-vk.dev`](https://builds.lsfg-vk.dev) und entpacke ihn direkt in den User-Space (übersteht SteamOS-Updates):

```bash
tar -xvf lsfg-vk-*.tar.xz -C ~/.local
```

*(Falls ein natives Linux-Spiel OpenGL statt Vulkan nutzt, erzwinge in Steam *Kompatibilität → Proton Experimental*.)*

---

[⬅️ 03 – MAKO 5.5](./03-mako-5-5.md) | [🏠 Hauptseite](../README.md) | [Weiter: 05 – HelixSR ➡️](./05-helixsr-fsr4-lite-dlss.md)
