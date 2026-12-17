[⬅️ Palworld](./06-palworld.md) | [🏠 Hauptseite](../README.md) | [Weiter: ELDEN RING ➡️](./08-elden-ring.md)

# 7. Grand Theft Auto V Enhanced

> **Status:** ✅ **Story-Modus läuft hervorragend!** | ❌ **GTA Online wird durch BattlEye auf SteamOS offiziell blockiert!**

> **⚡ TL;DR:** Trage **`-nobattleye`** in die Steam-Startoptionen ein, schalte **alle Raytracing-Optionen AUS**, nutze **FSR 3 (`Quality`)** oder **nativ `800p TAA`** → läuft lokal mit butterweichen **45–60 FPS**! Auf dem **OLED** holst du mit `45 FPS` + **`Decky LSFG-VK 2.0` (`2x`)** sogar konstante **90 FPS**.

---

## 🛠️ Schritt 1: Pflicht-Startoption für den Story-Modus

1. Öffne in Steam **Grand Theft Auto V Enhanced → Eigenschaften → Allgemein → Startoptionen**.
2. Trage zwingend ein:
   ```bash
   -nobattleye
   ```
3. Stelle unter *Kompatibilität* **Proton Experimental** ein.

---

## 🛠️ Schritt 2: Optimale In-Game-Einstellungen (Story)

| Einstellung | Empfehlung | Hinweis |
| :--- | :--- | :--- |
| **Raytracing (alle Optionen)** | **UNBEDINGT AUS** | Mit RT fällt das Deck auf 20–30 FPS ab! |
| **Auflösung & VSync** | `1280×800`, VSync AUS, Motion Blur AUS | SteamOS-Filter `Linear` |
| **Upscaler** | **AMD FSR 3 (`Quality`)** oder **Nativ `800p TAA`** | Nativ vermeidet leichtes FSR-3-Ghosting an Rücklichtern |
| **Texture & Shader Quality** | **`High`** | Sehr scharfes Los Santos bei hohen FPS |
| **Shadow / Grass / Post FX** | `Normal` bis `High` | Gras auf `Normal` spart massiv FPS in Blaine County! |
| **Population Density / Variety** | `50–75 %` | Spart CPU bei schnellen Verfolgungsjagden |

---

## 🚀 Schritt 3: Frame Generation (`Decky LSFG-VK 2.0` / `MAKO 5.5`)

* **Steam Deck LCD (60 Hz):** Meist **gar kein Frame Gen nötig** – das Spiel erreicht ohne Raytracing lokal **50–60 FPS**!
* **Steam Deck OLED (90 Hz):** Dreh die Grafik weiter hoch, limitiere stabil auf **`45 FPS`** und aktiviere **`Decky LSFG-VK 2.0` (`2x`)** oder **`MAKO 5.5` (`Adaptive` Ziel `90`)** → flüssige **90 FPS**!

---

## 💡 Zusätzliche Performance-Tipps speziell für GTA V Enhanced

* **Akku-Champion bei 45 FPS:** Limitiere das Spiel auf **45 FPS** (ohne FG) und senke die **TDP im QAM auf `10–12 W`** – extrem leiser Lüfter und 3+ Stunden Akkulaufzeit!
* **Gras-Falle:** Wenn die FPS außerhalb der Stadt in den Hügeln plötzlich fallen, stelle **Grass Quality auf `Normal`** – der mit Abstand größte GPU-Fresser der GTA-V-Engine.

---

> [!WARNING]
> **⚠️ EXTERNES RENDERING / VIDEO-STREAMING FÜR GTA ONLINE (Zusätzlicher Windows-PC erforderlich!)**  
> Da Rockstar **BattlEye für SteamOS/Linux blockiert**, lässt sich **GTA Online** nicht lokal unter SteamOS starten (außer per Windows-Dual-Boot). Wenn du GTA Online auf dem Steam Deck spielen willst, musst du das Spiel **extern auf einem eigenen Windows-Gaming-PC rendern** und als Video ans Steam Deck streamen ([Apollo + Moonlight](../methods/09-external-streaming.md) oder *Steam Remote Play*).

---

[⬅️ Palworld](./06-palworld.md) | [🏠 Hauptseite](../README.md) | [Weiter: ELDEN RING ➡️](./08-elden-ring.md)
