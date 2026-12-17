[⬅️ 08 – System- & Hardware-Tuning](./08-system-hardware-tuning.md) | [🏠 Hauptseite](../README.md) | [🎮 Zu den 10 Spiele-Guides ➡️](../games/README.md)

# 09. ⚠️ Externes Rendering / Video-Streaming (`Apollo + Moonlight` & `GeForce NOW`)

> **Stand:** Dezember 2026 | **Anti-Cheat:** ✅ 100 % sicher | **Akku:** 5–8 Stunden

> [!WARNING]
> **⚠️ KEIN LOKALES RENDERING AUF DEM STEAM DECK!**  
> Bei dieser Methode berechnet **nicht** dein Steam Deck das Spiel, sondern ein **zusätzlicher eigener Gaming-PC** oder ein **kostenpflichtiger Cloud-Gaming-Dienst (Abo)**. Das Steam Deck dient ausschließlich als Bildschirm/Controller und empfängt einen **Videostream** über dein WLAN bzw. Internet. **Funktioniert nicht offline!**

---

## ⚖️ Vergleich der Streaming-Optionen

| Option | Zusätzliche Voraussetzung | Bild & FPS | Input-Lag | Kosten |
| :--- | :--- | :--- | :---: | :--- |
| **Apollo + Moonlight** *(Heimnetz)* | **Eigener Windows-Gaming-PC** + 5-GHz-/Wi-Fi-6-WLAN | ⭐⭐⭐⭐⭐ `1280×800` (oder Supersampling) @ 60–90 FPS + HDR | 🟢 ~2–8 ms | Kostenlos *(PC vorausgesetzt)* |
| **NVIDIA GeForce NOW** *(Cloud)* | **Bezahltes Abo** + schnelles Internet (≥ 25–35 Mbit/s) | ⭐⭐⭐⭐⭐ 60 FPS (*Performance*) / **90 FPS OLED & 4K Docked (*Ultimate*)** | 🟢–🟡 ~15–30 ms | Monatliches Abo |
| **Steam Remote Play** *(Heimnetz)* | **Eigener Gaming-PC** | ⭐⭐⭐⭐☆ Bis 60 FPS | 🟡 Gut | Kostenlos *(PC vorausgesetzt)* |

---

## 🛠️ Weg A: Eigener PC → Steam Deck (`Apollo + Moonlight`)

**Apollo** ([`ClassicOldSong/Apollo`](https://github.com/ClassicOldSong/Apollo)) erstellt per virtuellem Display (`SudoVDA`) automatisch exakt `1280×800` @ 60/90 Hz + HDR – dein PC-Monitor kann beim Spielen aus bleiben!

1. **Auf dem Windows-Gaming-PC:** Apollo installieren ([Releases](https://github.com/ClassicOldSong/Apollo/releases)), Web-UI (`https://localhost:47990`) einrichten, PC idealerweise per **LAN-Kabel** anschließen. *(Andere Virtual-Display-Treiber vorher deinstallieren.)*
2. **Auf dem Steam Deck:** **Moonlight** im Desktop Mode über den **Discover Store** installieren und als Steam-fremdes Spiel hinzufügen.
3. **Empfohlene Moonlight-Settings:** Auflösung `1280×800` *(oder `2560×1600` für Supersampling)*, `60 FPS` (LCD) / `90 FPS` (OLED), Bitrate `30–65 Mbps`, Codec `HEVC (H.265)` oder `AV1`, HDR `Ein` (OLED).

---

## 🛠️ Weg B: Cloud-Gaming ohne eigenen PC (Native **GeForce NOW SteamOS-App**)

> [!IMPORTANT]
> **Tarif-Hinweis:** **90 FPS auf dem OLED** und **4K im Docked-Modus** erfordern zwingend das **Ultimate-Abo**. Zudem sind bestimmte Titel (wie *Path of Exile 2*) nicht im Free-Tier spielbar; prüfe vor Abo-Abschluss immer die aktuelle Spiel-Verfügbarkeit!

1. Auf dem Steam Deck in den **Desktop Mode** wechseln und **direkt auf dem Deck im Browser** öffnen: 👉 **`https://gfn.link/download`**
2. **`GeForceNOWSetup.bin`** laden und per Doppelklick (*Ausführen*) installieren – oder im Terminal:
   ```bash
   cd ~/Downloads && chmod +x GeForceNOWSetup.bin && ./GeForceNOWSetup.bin
   ```
3. Zurück im **Gaming Mode** unter *Steam-fremde Spiele* **NVIDIA GeForce NOW** starten und Store-Accounts verknüpfen.

---

[⬅️ 08 – System- & Hardware-Tuning](./08-system-hardware-tuning.md) | [🏠 Hauptseite](../README.md) | [🎮 Zu den 10 Spiele-Guides ➡️](../games/README.md)
