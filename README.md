# RiffOS 🪸

**Lokale IoT- und Steuerungsplattform – ohne Cloud.**

RiffOS ist die Zentrale für Sensoren, Aktoren und Steuerungen im eigenen Netz.
Alle Knoten sprechen lokal miteinander, Logik und Daten bleiben im Haus.

> *Local IoT & control platform for ESP-based devices – no cloud required.*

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

Noch festzulegen.

---

[riffos.de](https://riffos.de)
