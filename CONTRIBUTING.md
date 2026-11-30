# Mitmachen – Leitfaden für Beiträge

Danke, dass du diese Website verbessern möchtest! Alle Inhalte liegen als
Markdown unter `content/` und lassen sich am einfachsten per **Pull Request**
ändern.

## Was gebraucht wird

- **Korrekturen** von Tippfehlern, sachlichen Fehlern oder missverständlichen
  Formulierungen.
- **Neue FAQ-Fragen** – bitte jeweils im passenden Bereich unter `content/faq/`.
- **Erfahrungsberichte** und Verweise auf Tests anderer Regionen.
- **Ergänzungen** zu Konfiguration, Testplan oder Bot-Anleitung.
- **Übersetzungen** sind derzeit nicht vorgesehen; die Website ist auf Deutsch.

## Der Weg zum Beitrag

1. **Forken** oder einen Branch im Projekt anlegen.
2. Einen **Feature-Branch** mit sprechendem Namen erstellen, z. B.
   `feature/faq-reichweite` oder `fix/tippfehler-bots`.
3. Die gewünschten Markdown-Dateien bearbeiten.
4. Lokal prüfen mit `zola serve` (siehe [README](README.md)).
5. Einen **Pull Request** gegen den Branch **`publish`** stellen.
6. Kurz beschreiben, was geändert wurde und warum.

## Aufbau einer Inhaltsseite

Jede Seite beginnt mit einem GitHub-kompatiblen Front-Matter-Block in TOML:

```toml
+++
title = "Titel der Seite"
description = "Ein Satz, der die Seite beschreibt."
+++
```

Seiten innerhalb eines Bereichs erhalten zusätzlich ein `weight`
(Sortierreihenfolge):

```toml
+++
title = "Titel"
description = "…"
weight = 2
+++
```

## Schreibstil

Damit die Seite einheitlich bleibt:

- **Auf Deutsch**, sachlich und kurz, aber nicht als Einzeiler.
- **Inklusive Ansprache**, z. B. „Nutzerinnen und Nutzer“,
  „Repeater-Betreibende“ oder neutrale Formulierungen.
- **Überschriften als Fragen** in der FAQ, mit einer `##`-Überschrift je Frage.
- **Keine Werbung, kein Tracking**, keine externen Skripte ohne guten Grund.
- **Quellen verlinken**, wenn du Zahlen oder Erfahrungen anderer Regionen
  nennst.

## Redaktionelle Hinweise

- Die FAQ ist in drei Bereiche gegliedert: `nutzer.md`, `repeater.md` und
  `allgemein.md`. Bitte ordne neue Fragen dort ein.
- Konfigurationsanleitungen liegen unter `content/konfiguration/`. Befehle bitte
  in Code-Blöcken und mit Frequenz, Bandbreite, Spread Factor und Codierrate.
- **Keine Zugangsdaten, keine personenbezogenen Daten** in die Inhalte
  aufnehmen. Für das Impressum gelten die Angaben der verantwortlichen Person.

## Tests

Vor dem Pull Request bitte lokal bauen:

```sh
zola build
```

Der Build prüft unter anderem, ob interne Links (`@/…`) auf existierende Seiten
zeigen. Fehler bitte beheben, bevor du den Pull Request stellst.

## Lizenz

Mit deinem Beitrag stimmst du zu, dass er unter der [MIT-Lizenz](LICENSE)
veröffentlicht werden darf.
