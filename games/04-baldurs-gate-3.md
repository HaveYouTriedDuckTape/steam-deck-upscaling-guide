[⬅️ Red Dead Redemption 2](./03-red-dead-redemption-2.md) | [🏠 Hauptseite](../README.md) | [Weiter: The Witcher 3 — Remastered ➡️](./05-witcher-3-remastered.md)

# 4. Baldur’s Gate 3

> **Status:** ✅ Offizieller **nativer Steam-Deck-Linux-Build** (seit Hotfix #34/35) | Singleplayer & Koop  
> **Besonderheit:** Der native Linux-Build nutzt **Vulkan** direkt ohne Proton-Overhead – deutlich flüssiger in **Akt 3**!

> **⚡ TL;DR:** Stelle sicher, dass der **native Steam-Deck-Build** läuft (`Steam Linux Runtime 3.0 (sniper)`), nutze **AMD FSR 2.2 (`Quality`)**, schalte in Akt 3 **Dynamic Crowds AUS** und kombiniere stabile **30 FPS** mit **`Decky LSFG-VK 2.0` (`2x`)** oder **`MAKO 5.5`**. Da BG3 rundenbasiert ist, spürst du den FG-Lag praktisch null – bekommst aber **60 FPS** bis in die Unterstadt!

---

## 🛠️ Schritt 1: Nativen Steam-Deck-Build sicherstellen (Pflicht!)

1. Öffne in Steam **Baldur’s Gate 3 → Eigenschaften → Kompatibilität**.
2. Stelle sicher, dass **kein Windows-Proton** erzwungen wird – wähle den Haken aus oder explizit **`Steam Linux Runtime 3.0 (sniper)`**.
3. Vorteil: Niedrigerer RAM- & CPU-Verbrauch, schnellere Ladezeiten und spürbar ruhigeres Pacing in Akt 3.

---

## 🛠️ Schritt 2: Optimale In-Game-Einstellungen

| Einstellung | Empfehlung | Hinweis |
| :--- | :--- | :--- |
| **Auflösung** | `1280×800`, Vollbild, VSync AUS | SteamOS-Filter `Linear` |
| **AMD FSR 2.2** | **`Quality`** | Offizieller Standard des nativen Builds seit Hotfix #35 |
| **Texture Quality** | **`High`** | Scharfe Charaktere & Dialoge |
| **Shadow & Cloud Quality** | `Low` / `Medium` | Guter GPU-Gewinn |
| **Fog Quality** | `Low` | Spart Leistung in Höhlen & Akt 2 |
| **Dynamic Crowds** *(Akt 3!)* | **AUS** | **Riesiger CPU-Gewinn** in Baldur’s Gate (Unterstadt)! |
| **Basis-FPS-Cap** | `40 FPS` (Akt 1–2) / **`30 FPS`** (Akt 3) | Konstantes Pacing ohne Einbrüche |

---

## 🚀 Schritt 3: Frame Generation (`Decky LSFG-VK 2.0` / `MAKO 5.5`)

* *Wichtiger Hinweis:* Weil der native Linux-Build keine Windows-DLLs nutzt, funktionieren OptiScaler/HelixSR hier nicht – **Vulkan-Layer wie `Decky LSFG-VK 2.0` und `MAKO 5.5` funktionieren dagegen tadellos!**
* **Empfohlenes Setup:** In-Game-Cap auf stabile **`30 FPS`** setzen + **`Decky LSFG-VK 2.0`** (`2x`, *Performance Mode EIN*, *FP16 EIN*, *Flow Scale 75 %*) oder **`MAKO 5.5`** (`Adaptive` Ziel `60`).
* **Ergebnis:** Butterweiche **60 FPS** beim Erkunden und Kamera-Drehen – und durch die Rundenkämpfe praktisch kein spürbarer Nachteil beim Input-Lag!

---

## 💡 Zusätzliche Performance-Tipps speziell für Baldur’s Gate 3

* **Akt-3-CPU-Boost:** Begrenze in der Unterstadt den **Manuellen GPU-Takt auf `1100–1200 MHz`**, damit die CPU im dichten Stadtverkehr mehr vom 15-Watt-Budget erhält.
* **NVMe-SSD zwingend empfohlen:** BG3 lädt permanent Texturen & Daten nach – auf der internen SSD sind Ladezeiten und Nachladeruckler dramatisch geringer als auf einer microSD.
* **Steam Game Recording AUS:** Gerade in Akt 3 zählt jedes Prozent CPU/RAM.

---

[⬅️ Red Dead Redemption 2](./03-red-dead-redemption-2.md) | [🏠 Hauptseite](../README.md) | [Weiter: The Witcher 3 — Remastered ➡️](./05-witcher-3-remastered.md)
