[⬅️ Methode 8: SteamOS & Hardware-Optimierung](./08-steamos-hardware-optimierung.md) | [🏠 Hauptseite](../README.md) | [Praxisbeispiel: Path of Exile 2 ➡️](./10-praxisbeispiel-path-of-exile-2.md)

# 9. Maximale Grafik & 60–90 FPS ohne Hardware-Limit: Streaming (`Apollo + Moonlight` & `GeForce NOW`)

> **Stand:** Dezember 2026 | **Anti-Cheat:** ✅ 100 % sicher | **Akku:** 5–8 Stunden Spielzeit

Wenn selbst bestes Upscaling an der 15-Watt-Physik scheitert (z. B. UE5-AAA-Titel oder vollgepackte Endgame-Maps in *Path of Exile 2*), liefert Game-Streaming **Ultra-Grafik, 60–90 FPS, flüsterleisen Lüfter und enorme Akkulaufzeit**.

---

## ⚖️ Vergleich der Streaming-Optionen

| Option | Qualität & FPS | Input-Lag | Voraussetzung | Kosten |
| :--- | :--- | :---: | :--- | :--- |
| **Apollo + Moonlight (Lokal)** | ⭐⭐⭐⭐⭐ 1280×800 (oder Supersampling) @ 60–90 FPS + HDR | 🟢 ~2–8 ms (LAN/Wi-Fi 6) | Eigener Gaming-PC (Windows) | Kostenlos |
| **NVIDIA GeForce NOW (Native App)** | ⭐⭐⭐⭐⭐ 60 FPS (*Performance*) / **90 FPS OLED & 4K Docked (*Ultimate*)** | 🟢–🟡 ~15–30 ms | Schnelles Internet (≥ 25–35 Mbit/s) | Abo (*Performance* / *Ultimate*) |
| **Steam Remote Play** | ⭐⭐⭐⭐☆ Bis 60 FPS | 🟡 Gut | Eigener Gaming-PC | Kostenlos |

---

## 🛠️ Anleitung A: Lokales Streaming mit **Apollo (PC) + Moonlight (Steam Deck)**

**Apollo** ([`ClassicOldSong/Apollo`](https://github.com/ClassicOldSong/Apollo)) ist ein verbesserter *Sunshine*-Fork mit eingebautem virtuellem Display (`SudoVDA`): Es legt beim Stream-Start automatisch ein Display exakt in **`1280×800` (60/90 Hz + HDR)** an und entfernt es danach wieder – dein PC-Monitor kann komplett aus bleiben!

### Schritt 1: Apollo auf dem Gaming-PC (Windows)
1. Lade **Apollo** von [`github.com/ClassicOldSong/Apollo/releases`](https://github.com/ClassicOldSong/Apollo/releases) herunter und installiere es.
2. Öffne die Web-UI (`https://localhost:47990`) und richte deinen Zugang ein. *(Deinstalliere vorher andere Virtual-Display-Treiber, um Konflikte zu vermeiden.)*
3. Verbinde den Host-PC idealerweise per **LAN-Kabel** mit dem Router.

### Schritt 2: Moonlight auf dem Steam Deck
1. Installiere im Desktop Mode **Moonlight** über den **Discover Store** (oder als offizielles AppImage).
2. Füge Moonlight über *Steam → Spiel hinzufügen → Steam-fremdes Spiel hinzufügen* zum Gaming Mode hinzu.
3. Empfohlene Moonlight-Einstellungen:
   * **Auflösung:** `1280×800` *(oder `2560×1600` für gestochen scharfes Supersampling, wenn der PC stark genug ist)*
   * **FPS:** `60` (LCD) oder `90` (OLED)
   * **Bitrate:** `30–65 Mbps` | **Codec:** `HEVC (H.265)` oder `AV1`
   * **HDR:** Ein (auf Steam Deck OLED)

---

## 🛠️ Anleitung B: Cloud-Gaming mit der offiziellen **NVIDIA GeForce NOW SteamOS-App**

NVIDIA bietet eine **offizielle, native GeForce NOW App für das Steam Deck** (kein Chrome-Workaround mehr nötig!).

> [!IMPORTANT]
> **Tarif-Hinweis:** Sowohl **90 FPS auf dem Steam Deck OLED** als auch **4K im Docked-Modus** erfordern zwingend das **Ultimate-Abo** (RTX-5080-Server). Im *Performance*-Tarif sind maximal 60 FPS möglich.

1. Wechsle auf dem Steam Deck in den **Desktop Mode**.
2. Öffne den Browser **direkt auf dem Steam Deck** (nicht auf einem anderen PC!) und gehe auf:
   👉 **`https://gfn.link/download`**
3. Lade die Datei **`GeForceNOWSetup.bin`** herunter.
4. Öffne den Dateimanager (**Dolphin**), wechsle in `Downloads`, klicke doppelt auf `GeForceNOWSetup.bin` und wähle **Ausführen (Execute)**.
   *(Falls es per Doppelklick nicht startet, im Terminal: `cd ~/Downloads && chmod +x GeForceNOWSetup.bin && ./GeForceNOWSetup.bin`)*
5. Kehre in den **Gaming Mode** zurück → **Bibliothek → Steam-fremde Spiele → NVIDIA GeForce NOW** starten, einloggen und Store-Konten (Steam, GGG, Epic, Battle.net, Xbox etc.) verknüpfen.

---

[⬅️ Methode 8: SteamOS & Hardware-Optimierung](./08-steamos-hardware-optimierung.md) | [🏠 Hauptseite](../README.md) | [Praxisbeispiel: Path of Exile 2 ➡️](./10-praxisbeispiel-path-of-exile-2.md)
