[⬅️ 04 – Lossless Scaling](./04-lossless-scaling-lsfg-vk.md) | [🏠 Hauptseite](../README.md) | [Weiter: 06 – OptiScaler & DittoSR ➡️](./06-optiscaler-dittosr.md)

# 05. HelixSR 3.4.1 (`HLX FSR 4.1.2 Lite`, `HLX DLSS 3.7` & Custom FG)

> **Stand:** Dezember 2026 (`HelixSR 3.4.1` / `HelixSR-Decky 0.1.54`) | **Anti-Cheat:** ❌ **NUR SINGLEPLAYER!**  
> **Repos:** [`lonewolf0622/HelixSR`](https://github.com/lonewolf0622/HelixSR) · [`dawoodtogoo2020-code/HelixSR-Decky`](https://github.com/dawoodtogoo2020-code/HelixSR-Decky)

> **⚡ TL;DR:** **Qualitäts-Sieger für Singleplayer-Upscaling Ende 2026!** Mit **`HLX FSR 4` (AMD FSR 4.1.2.4555 Lite)** läuft echtes KI-Upscaling praxistauglich (~5–6 ms) auf der RDNA-2-GPU des Steam Decks. Geheimtrick: Gehe auf **`Balanced`/`Performance`** herunter – das Bild bleibt schärfer als *FSR 3 Quality* und gleicht den Rechenaufwand aus!

> [!CAUTION]
> **STRIKT NUR FÜR SINGLEPLAYER / OFFLINE!** HelixSR injiziert bzw. ersetzt DLLs im Spielprozess. Niemals in Online-/Anti-Cheat-Titeln (*Path of Exile 2*, *Helldivers 2*, *Elden Ring Online* etc.) installieren!

---

## 🔍 Die Modi in HelixSR 3.4.1

| Modus | Technologie | Praxis-Bewertung auf dem Steam Deck |
| :--- | :--- | :--- |
| **`HLX FSR 4`** ⭐ | **AMD FSR 4.1.2.4555 Lite** | **Empfehlung Nr. 1:** Sehr bewegungsscharf, kaum Flimmern, ~5–6 ms Rechenzeit. Auch als FSR-3.1-Drop-in nutzbar. |
| **`HLX DLSS`** | **NVIDIA DLSS Model E (3.7)** + *DeepReuse* | Minimal schneller (~4,8 ms), top Details im Stand, in Bewegung teils etwas weicher als HLX FSR 4. |
| **`HLX FSR 4 Full`** | Volles FSR 4.1.2 (INT8) | Sehr scharf, aber für das Steam Deck meist zu rechenintensiv. |
| **`HLX DLSS Preset K`** | DLSS 4 Preset K | ~2,5x teurer als Model E – nur für sehr leichte Spiele sinnvoll. |
| **`HelixSR Custom FG`** | Motion-Vector-FG (`2x`–`6x`) | Inkl. Dynamic MFG für DX12-Spiele mit DLSS FG; alternativ sind FSR FG & Intel XeFG wählbar. |

---

## 🛠️ Schritt-für-Schritt-Anleitung (`HelixSR-Decky`)

1. **Plugin laden:** Im Desktop Mode aktuelle ZIP von [`github.com/dawoodtogoo2020-code/HelixSR-Decky/releases`](https://github.com/dawoodtogoo2020-code/HelixSR-Decky/releases) laden und im Gaming Mode über *Decky → Entwickler → Plugin aus ZIP installieren* einbinden.
2. **Spiel patchen:**
   * Zielspiel schließen → **HelixSR Decky** öffnen → Spiel wählen → Release **`3.4.1`** auswählen.
   * **FSR-3.1-Drop-in** wählen (wenn das Spiel FSR 3.1 nativ anbietet) **oder** **HelixSR Scaler** (für alle DLSS-/FSR-2-/XeSS-Spiele in DX12/DX11/Vulkan).
   * Angezeigte Startoptionen übernehmen.
3. **Menü-Taste belegen:** In Steam Input eine Rücktaste (z. B. **R4**) auf **`Insert` (Einfg)** legen.
4. **Im Spiel optimal einstellen:**
   * Im Spiel **DLSS** (Scaler-Route) bzw. **FSR 3** (Drop-in) aktivieren.
   * Mit **`Insert`** prüfen, ob **`HLX FSR 4`** aktiv ist.
   * Qualitätsstufe bewusst auf **`Balanced`** oder **`Performance`** testen!

> [!TIP]
> **Kein GPU-Puffer für KI-Upscaling?** Fällt die Framerate trotz *Performance*-Modus zu stark, nutze stattdessen **[DittoSR](./06-optiscaler-dittosr.md)** (~0,56 ms) oder natives **[In-Game XeSS / FSR 3.1](./01-ingame-upscaling.md)**.

---

[⬅️ 04 – Lossless Scaling](./04-lossless-scaling-lsfg-vk.md) | [🏠 Hauptseite](../README.md) | [Weiter: 06 – OptiScaler & DittoSR ➡️](./06-optiscaler-dittosr.md)
