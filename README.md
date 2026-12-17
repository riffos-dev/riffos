# RiffOS 🪸

> **Beta:** RiffOS (Pagurus OS, Pagurus Cloud, Apps und Werkzeuge) ist in der **Beta-Phase**. Es läuft im Alltag,
> aber einzelne Funktionen sind noch nicht auf jeder Hardware getestet und können sich noch ändern.
> Vor Updates eine Sicherung machen; Fehler bitte als Issue melden.

**Lokale IoT- und Steuerungsplattform – ohne Cloud.**

RiffOS ist die Zentrale für Sensoren, Aktoren und Steuerungen im eigenen Netz.
Alle Knoten sprechen lokal miteinander, Logik und Daten bleiben im Haus.

> *Local IoT & control platform for ESP-based devices – no cloud required.*
> *Source available under the PolyForm Noncommercial License 1.0.0.*

---

## Aufbau

```
              ┌─────────────────────────┐
              │         RiffOS          │
              │  Zentrale · Logik · UI  │
              └────────────┬────────────┘
                           │  lokales Netz
        ┌──────────────────┼──────────────────┐
        │                  │                  │
  ┌─────┴─────┐      ┌─────┴─────┐      ┌─────┴─────┐
  │  Pagurus  │      │  Pagurus  │      │  Pagurus  │
  │  Knoten   │      │  Knoten   │      │  Knoten   │
  │ (ESP32)   │      │ (ESP8266) │      │ (Shelly)  │
  └───────────┘      └───────────┘      └───────────┘
```

| Komponente | Aufgabe | Repo |
|---|---|---|
| **RiffOS** | Zentrale Steuerung, Automationen, Weboberfläche | dieses Repo |
| **Pagurus** | Firmware für die Knoten (ESP32 / ESP8266) | [riffos-dev/pagurus](https://github.com/riffos-dev/pagurus) |

**Warum die Namen?** *Pagurus* ist der Einsiedlerkrebs – er zieht in fremde
Schalen ein, so wie die Firmware auf vorhandene Hardware. Das *Riff* ist der
Lebensraum, in dem alle zusammenleben.

## Ziele

- **Lokal zuerst** – funktioniert vollständig ohne Internet und ohne Herstellercloud
- **Vorhandene Hardware weiter nutzen** – z. B. alte Shelly Gen1 (ESP8266) mit Pagurus-Firmware
- **Eine Zentrale für alles** – Licht, Heizung, Tore, Lüfter, Messwerte
- **Nachvollziehbar** – offene Protokolle, lesbare Konfiguration

## Status

🚧 **In Entwicklung.** Struktur, Protokoll und Installation folgen.

## Lizenz

RiffOS steht unter der **[PolyForm Noncommercial License 1.0.0](LICENSE)**.

- ✅ **Erlaubt:** private Nutzung, Basteln, Ändern und Weitergeben für nicht-kommerzielle Zwecke – auch für
  Vereine, Schulen, gemeinnützige und öffentliche Einrichtungen.
- ❌ **Nicht erlaubt:** jede kommerzielle Nutzung, z. B. Verkauf, Einbau in Produkte, bezahlte Installation
  oder Betrieb als kostenpflichtiger Dienst.
- 💼 **Kommerzielle Lizenz:** auf Anfrage an [info@dakonet.de](mailto:info@dakonet.de).

**Beiträge:** Mit einem Pull Request erklärst du dich einverstanden, dass dein Beitrag unter der
Projektlizenz steht und vom Rechteinhaber zusätzlich unter anderen (auch kommerziellen) Lizenzen
weitergegeben werden darf.

---

[riffos.de](https://riffos.de)
