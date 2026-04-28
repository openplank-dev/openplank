# openPlank

**Open Source Praxisverwaltung — modular, KI-gestützt, für alle.**

---

## Die Idee

openPlank ist eine Plattform für Praxis-Software. Nicht ein Produkt, sondern ein Ökosystem:
ein gemeinsamer Kern, spezialisierte Module, offene Schnittstellen.

```
                    openPlank
                   ┌─────────┐
                   │  Core    │  ← Shared: Auth, Patienten, Termine,
                   │  Engine  │    UI, KI, Scene Graph, Pairing
                   └────┬─────┘
                        │
            ┌───────────┼───────────┐
            │                       │
      ┌─────┴─────┐          ┌─────┴─────┐
      │  dent     │          │  med      │
      │           │          │           │
      │ Zahnarzt  │          │ Allgemein │
      │ BEMA/GOZ  │          │ EBM/GOÄ  │
      │ Zahnschema│          │ ICD-10   │
      │ HKP       │          │ AU/Rezept│
      └───────────┘          └───────────┘
```

## Produkte

### [openPlank dent](https://github.com/openplank-dev/openplank-dent)
Praxisverwaltung für **Zahnarztpraxen**.
- Zahnschema, BEMA/GOZ, Heil- und Kostenpläne
- Dental-KI (Befundtexte, Abrechnungsvorschläge)
- Spezialisierte Behandlungsdokumentation

### [openPlank med](https://github.com/openplank-dev/openplank-med)
Praxisverwaltung für **Allgemeinmedizin** und Fachärzte.
- ICD-10 Kodierung, EBM/GOÄ Abrechnung
- Medikationsplan, Wechselwirkungsprüfung
- AU-Bescheinigungen, eRezept

## Gemeinsamer Kern

Beide Produkte teilen denselben technologischen Kern:

| Feature | Beschreibung |
|---------|-------------|
| **Trinity** | Setup → Init → Debug Architektur |
| **Duality UI** | Touch-first, patient-zentriert |
| **Scene Graph** | Widget Registry, Multi-Screen, AR-fähig |
| **KI Command Bridge** | Natürliche Sprache → UI-Steuerung |
| **Device Pairing** | QR-basiert, Tablets/Phones/Displays |
| **Theme Engine** | Dynamische Themes (inkl. Konkurrenz-Look 😏) |
| **Plugin-System** | Erweiterbar durch Community |
| **Degraded Mode** | Läuft auch ohne DB |

## Tech Stack

- **Backend:** Node.js + Fastify + TypeScript
- **Frontend:** Vanilla HTML/CSS/JS (kein Framework-Lock-in)
- **Datenbank:** PostgreSQL
- **KI:** Ollama / OpenAI-kompatibel
- **Lizenz:** MIT (Community Edition)

## Mitmachen

Contributions willkommen! Kein CLA nötig — einfach Pull Request öffnen.

- [dent Contributing Guide](https://github.com/openplank-dev/openplank-dent/blob/main/docs/CONTRIBUTING.md)
- [med Contributing Guide](https://github.com/openplank-dev/openplank-med/blob/main/docs/CONTRIBUTING.md)

## Lizenz

MIT — frei für alle, auch kommerziell. [Details](./LICENSING.md)

---

*openPlank — Open Source Praxis-Software. Für alle Ärzte.*
