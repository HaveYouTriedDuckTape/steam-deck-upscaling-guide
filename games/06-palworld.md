[⬅️ The Witcher 3 — Remastered](./05-witcher-3-remastered.md) | [🏠 Hauptseite](../README.md) | [Weiter: GTA V Enhanced ➡️](./07-gta-v-enhanced.md)

# 6. Palworld (Version 1.0)

> **Status:** 🟡 Solo, Koop & Multiplayer-Server | Seit v1.0 besser optimiert, aber weiterhin speicher- & CPU-intensiv bei großen Basen.

> **⚡ TL;DR:** Mit **DirectX 12** von der **internen SSD** starten, **View Distance = `Medium`**, **Grass/Tree/Shadows = `Low`**, **FSR 2 (`Balanced`)**, Basis auf **stabile `30 FPS`** sperren und per **`Decky LSFG-VK 2.0` (`2x`)** oder **`MAKO 5.5`** dauerhaft flüssige **60 FPS** genießen!

---

## 🛠️ Schritt 1: Optimale In-Game-Einstellungen

| Einstellung | Empfehlung | Hinweis |
| :--- | :--- | :--- |
| **Renderer** | **DirectX 12** | Standard-Pfad für beste Performance |
| **Auflösung & VSync** | `1280×800`, VSync AUS, Motion Blur AUS | SteamOS-Filter `Linear` |
| **Upscaler** | **AMD FSR 2 (`Balanced`)** | Alternative bei Flimmern: Upscaler AUS + **FXAA** statt TAA |
| **View Distance** | **`Medium`** *(große Basis: `Low`)* | **Größter einzelner FPS-Hebel** (steuert geladene Pals/Objekte) |
| **Texture Quality** | **`Medium`** | Schont RAM/VRAM bei langen Sessions |
| **Grass & Tree Detail** | **`Low`** | Sehr hoher GPU-Gewinn in offenen Biomen |
| **Shadow Quality** | **`Low`** | Stabilisiert Tag-/Nachtwechsel |
| **Effects & Post Processing** | `Low` | Verhindert Drops in Boss-Kämpfen |
| **Ambient Occlusion** | **AUS** | Spart spürbar GPU-Leistung |
| **Max FPS** | **`30`** *(oder `40` bei kleinen Basen)* | Saubere, schwankungsfreie Basis |

---

## 🚀 Schritt 2: Frame Generation (`Decky LSFG-VK 2.0` / `MAKO 5.5`)

Weil Palworld je nach Basis-Größe, Wetter und Pal-Anzahl spürbar schwankt, ist Frame Generation hier ein enormer Komfortgewinn:
* **`Decky LSFG-VK 2.0`:** In-Game-Cap auf stabile **`30 FPS`** + **`2x`**, *Performance Mode EIN*, *FP16 EIN*, *Flow Scale 75 %* → konstante **60 FPS**.
* **`MAKO 5.5`:** `MAKO FG`, *Adaptive* (Ziel `60` LCD / `80` OLED), *Balanced*.

---

## 💡 Zusätzliche Performance-Tipps speziell für Palworld

* **Basis-Design spart CPU:** Verteile riesige Produktionen lieber auf 2 kleinere Basen statt eine Megabasis mit 20+ Pals und dutzenden offenen Fackeln/Lichtquellen an einem Ort.
* **RAM- & Speicher-Tipp:** Unbedingt auf die **NVMe-SSD** installieren, **Steam Game Recording AUS** lassen und den **BIOS UMA Frame Buffer auf `1 GB`** belassen (Palworld profitiert von maximal freiem System-RAM).
* **CPU-Limit in Basen:** Wenn die CPU in deiner Hauptbasis ans Limit läuft, teste **Manuellen GPU-Takt `1100–1200 MHz`**.

---

[⬅️ The Witcher 3 — Remastered](./05-witcher-3-remastered.md) | [🏠 Hauptseite](../README.md) | [Weiter: GTA V Enhanced ➡️](./07-gta-v-enhanced.md)
