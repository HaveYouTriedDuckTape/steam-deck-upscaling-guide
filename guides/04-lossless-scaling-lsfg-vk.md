[⬅️ Methode 3: MAKO 5.5](./03-mako-5-5.md) | [🏠 Hauptseite](../README.md) | [Methode 5: HelixSR (FSR 4.1 Lite & DLSS) ➡️](./05-helixsr-fsr4-lite-dlss.md)

# 4. Lossless Scaling auf dem Steam Deck (`lsfg-vk 2.0` & `Decky LSFG-VK`)

> **Stand:** Dezember 2026 | **Projekte:** [`lsfg-vk.dev`](https://lsfg-vk.dev) & [`xXJSONDeruloXx/decky-lsfg-vk`](https://github.com/xXJSONDeruloXx/decky-lsfg-vk) | **Kosten:** ~6,99 € (Steam)

**`lsfg-vk 2.0`** bringt das bekannte **Lossless Scaling Frame Generation (LSFG 3.1)** per bindless Vulkan-Pipeline auf das Steam Deck. Auch wenn das kostenlose [MAKO 5.5](./03-mako-5-5.md) inzwischen für viele Nutzer die erste Wahl ist, bleibt **`lsfg-vk 2.0`** eine extrem effiziente und beliebte Alternative – in manchen Spielen läuft LSFG im Quality-Modus sogar minimal sparsamer oder sauberer bei geraden Linien.

---

## 🔍 Was `lsfg-vk 2.0` auszeichnet

* **Bindless Pipeline + FP16-Beschleunigung:** Auf der RDNA-2-APU des Steam Decks 2–3x schneller als v1.0 und benötigt ca. **70 % weniger VRAM/Speicher**.
* **Breite Kompatibilität:** Unterstützt Vulkan 1.2+, 64-Bit- und 32-Bit-Spiele, Non-Steam-Games, Emulatoren und Flatpaks (inkl. Runtime `26.08` und Moonlight).
* **Live-Steuerung im Gaming Mode:** `Decky LSFG-VK` erkennt das laufende Spiel automatisch im **`Now Playing`**-Tab und lässt dich Multiplier, Flow Scale und Performance Mode live umschalten.

---

## ⚖️ Bewertung

| Kriterium | Bewertung | Details |
| :--- | :---: | :--- |
| **Bildqualität** | ⭐⭐⭐☆☆–⭐⭐⭐⭐☆ | Sehr flüssig; leichte Artefakte um UI/Fadenkreuz bei schnellen Schwenks (keine Motion Vectors). |
| **FPS-Gewinn** | ⭐⭐⭐⭐⭐ | Fixed `2x`, `3x`, `4x` (bis `6x` für externe Monitore) – hilft auch im CPU-Limit. |
| **Input-Lag** | 🟡 Spürbar | +1 bis 2 Frames Verzögerung; ab 35–40 Basis-FPS sehr gut spielbar. |
| **Anti-Cheat** | 🟢 Meist sicher* | Reiner Vulkan-Layer ohne Spieldatei-Modifikation (*Online-Spiele auf eigenes Risiko*). |

---

## 🛠️ Schritt-für-Schritt-Anleitung (Gaming Mode – Empfohlen)

### Voraussetzungen
1. **[Decky Loader](https://decky.xyz/)** ist installiert.
2. **Lossless Scaling** wurde auf Steam gekauft und auf dem Steam Deck installiert.

### Schritt 1: Lossless Scaling auf den `lsfg-vk`-Branch umstellen (Pflicht!)
1. Öffne **Lossless Scaling** in deiner Steam-Bibliothek.
2. Gehe zu **Eigenschaften (Zahnrad) → Spielversionen & Betas**.
3. Wähle den Branch **`lsfg-vk`** und lasse das Update herunterladen.

### Schritt 2: `Decky LSFG-VK` installieren
1. Lade im Desktop Mode die neueste **`Decky LSFG-VK.zip`** von GitHub herunter:
   👉 [`github.com/xXJSONDeruloXx/decky-lsfg-vk/releases`](https://github.com/xXJSONDeruloXx/decky-lsfg-vk/releases)
2. Wechsle in den **Gaming Mode** → Decky (`...` → Stecker) → Zahnrad → **Entwicklermodus aktivieren**.
3. Unter **Entwickler** → **Plugin aus ZIP installieren** → `Decky LSFG-VK.zip` auswählen.

### Schritt 3: Einrichten & Profile aktivieren
1. Öffne **Decky LSFG-VK** und klicke auf **`Install lsfg-vk`** (richtet den Vulkan-Layer automatisch ein).
2. Wähle dein Spiel in den Tabs (*Steam Games*, *Non-Steam Games*, *Flatpaks*) und aktiviere das Profil. Das Plugin patcht die Startoptionen automatisch *(alte manuelle v1-Einträge wie `~/lsfg %command%` vorher entfernen!)*.

---

## ⚙️ Empfohlene Einstellungen

| Einstellung | Empfehlung | Erklärung |
| :--- | :--- | :--- |
| **FPS Multiplier** | **`2x`** | Beste Balance (z. B. 30 → 60 FPS auf LCD oder 45 → 90 FPS auf OLED). |
| **Performance Mode** | **EIN (ON)** | Spart viel GPU-Leistung auf dem Steam Deck – fast immer empfehlenswert. |
| **FP16 Acceleration** | **EIN (ON)** | Globale Option – nutzt 2:1-FP16-Durchsatz auf AMD RDNA 2. |
| **Flow Scale** | **70 % – 85 %** | Niedriger = mehr GPU-Reserve, höher = sauberere Bewegungsschätzung. |
| **Basis-FPS-Limit** | **30 / 40 / 45 FPS** | Ideal im Spiel selbst limitieren (+ ggf. *Allow Tearing* im SteamOS-QAM für weniger Lag). |

---

## 💻 Hinweis für den Desktop Mode (ohne Root / ohne `pacman`!)

> [!NOTE]
> `lsfg-vk` ist auf **[`lsfg-vk.dev`](https://lsfg-vk.dev/docs/installation/)** umgezogen. Du musst das schreibgeschützte SteamOS-Dateisystem **nicht** mehr entsperren!

1. Lade den aktuellen Build von [`builds.lsfg-vk.dev`](https://builds.lsfg-vk.dev) herunter.
2. Entpacke das Archiv im Terminal direkt in deinen User-Space (übersteht SteamOS-Updates!):
   ```bash
   tar -xvf lsfg-vk-*.tar.xz -C ~/.local
   ```
3. *(Hinweis bei nativen Linux-OpenGL-Spielen)*: Erzwinge in Steam *Kompatibilität → Proton Experimental*, damit das Spiel über DXVK/Vulkan läuft.

---

[⬅️ Methode 3: MAKO 5.5](./03-mako-5-5.md) | [🏠 Hauptseite](../README.md) | [Methode 5: HelixSR (FSR 4.1 Lite & DLSS) ➡️](./05-helixsr-fsr4-lite-dlss.md)
