# sf7.bofh.beer

Informationswebsite zur Planung und Koordination eines gemeinsamen **SF7-Tests**
im MeshCore-Netz der Regionen **de-bebb**, **de-be** und **de-bb**
(Berlin und Brandenburg).

Die Website erklärt, *warum* ein Test von Spread Factor 7 (SF7) statt SF8
sinnvoll sein kann, beantwortet häufige Fragen und beschreibt, wie ein solcher
Test ablaufen könnte. Sie wird bald unter <https://sf7.bofh.beer> erreichbar sein.

## Technik

- **[Zola](https://www.getzola.org) 0.23.6** – statischer Website-Generator
- **Theme [arabesque](https://github.com/ArabesqueLabs/zola-theme-arabesque)** –
  als Git-Submodul unter `themes/arabesque`
- Auslieferung über **nginx** auf einer Ubuntu-Instanz, die hinter einem
  **Caddy**-Reverse-Proxy liegt

Die Inhalte liegen als **Markdown** unter `content/` und sind so aufgebaut, dass
sie sich gut per Pull Request erweitern lassen.

## Voraussetzungen

- Zola 0.23.6 oder neuer (die Theme-Vorgabe ist 0.23.x)

Zola lässt sich z. B. als vorkompiliertes Programm installieren:

```sh
curl -sL https://github.com/getzola/zola/releases/download/v0.23.6/zola-v0.23.6-x86_64-unknown-linux-gnu.tar.gz \
  | tar xz
sudo install -m755 zola /usr/local/bin/zola
zola --version
```

## Lokal bauen und ansehen

```sh
git clone https://github.com/ppkuschy/sf7.bofh.beer.git
cd sf7.bofh.beer
git submodule update --init --recursive   # Theme holen
zola serve                                # Vorschau unter http://127.0.0.1:1111
```

Einen statischen Build erzeugt:

```sh
zola build        # Ergebnis liegt in public/
```

## Seitenstruktur

```
content/
  _index.md                     Startseite mit TL;DR
  warum-sf7.md                  Warum ein SF7-Test?
  testplan.md                   Vorschlag für den Testablauf (4 Phasen)
  faq/
    _index.md                   FAQ-Übersicht
    nutzer.md                   FAQ für Nutzerinnen und Nutzer
    repeater.md                 FAQ für Repeater-Betreibende
    allgemein.md                Allgemeine FAQ
  konfiguration/
    _index.md                   Übersicht: Wer stellt was um?
    nutzer.md                   Begleitknoten (Companion Nodes)
    repeater.md                 Repeater (CLI)
    observer.md                 Observer und Messwerte
  mitmachen.md                  Kontaktmöglichkeiten und Beteiligung
  bots.md                       Anleitung für Info-Bot-Betreibende (max. 4 Bots)
  formular.md                   Beispiel-Formular zum Ausfüllen
  impressum.md                  Impressum (Vorlage)
  datenschutz.md                Datenschutzhinweise
  suche.md                      Suchseite
```

## Mitmachen

Beiträge sind ausdrücklich willkommen – ob Korrektur, neue FAQ-Frage,
Erfahrungsbericht oder Ergänzung des Testplans.

1. Dieses Repository forken (oder einen Branch im Projekt anlegen).
2. Einen **Feature-Branch** erstellen, z. B. `feature/faq-frage-xyz`.
3. Die Markdown-Dateien unter `content/` bearbeiten.
4. Lokal mit `zola serve` prüfen.
5. Einen **Pull Request** gegen den Branch `publish` stellen.

Weitere Hinweise stehen in [CONTRIBUTING.md](CONTRIBUTING.md).

## Branch-Modell

- **Feature-Branches** (`feature/…`) enthalten einzelne Änderungen.
- **`publish`** ist der Veröffentlichungs-Branch. Ihn überwacht der
  Update-Job auf der Instanz; nur Änderungen hier werden ausgeliefert.
- Beim Merge in `publish` wird die Website automatisch aktualisiert
  (siehe unten).

## Deployment

Auf der Instanz prüft ein **systemd-Timer** alle fünf Minuten per
`git ls-remote`, ob sich `publish` geändert hat. Bei Änderungen wird der Branch
gepullt, die Website mit Zola gebaut und das Ergebnis per `rsync` in das
Web-Verzeichnis gespiegelt.

Die Skripte und Konfigurationen liegen **außerhalb dieses Repositories** und
werden getrennt gepflegt (siehe `deploy/` im übergeordneten Arbeitsverzeichnis).

## Lizenz

[MIT](LICENSE) – sofern nicht anders angegeben.
