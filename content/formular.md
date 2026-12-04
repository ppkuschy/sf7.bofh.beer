+++
title = "Beispiel-Formular"
description = "Eine Vorlage, mit der Interessierte ihre Teilnahme und ihre Beobachtungen zum SF7-Test einreichen können."
+++

Damit Rückmeldungen vergleichbar bleiben, haben wir eine einfache Vorlage erstellt. Du kannst sie **kopieren, ausfüllen und per E-Mail oder über die [MeshCore-Kanäle](@/mitmachen.md#feedback-kanale)** einreichen. Nicht jede Zeile muss ausgefüllt werden – hilfreich ist, was du beitragen kannst.

Es gibt auch bereits ein [Formular zur direkten Erfassung](https://forms.gle/zoxPB9i23TiJvwBX7). (Datenschutz-Hinweis: Der Link geht zu Google Forms.)

{% <notice kind="info" title="Als Datei herunterladen"> %}
Die Vorlage gibt es auch als Markdown-Datei zum Herunterladen: [sf7-test-teilnahme.md](/formular/sf7-test-teilnahme.md). Öffne die Datei, fülle sie aus und schicke sie an [sf7@bofh.beer](mailto:sf7@bofh.beer).
{% </notice> %}

## Die Vorlage zum Kopieren

```markdown
# Teilnahme am SF7-Test – Rückmeldung

## A. Kontakt und Rolle
- Name oder Rufzeichen:
- PLZ / Region:
- Ich bin: [ ] Nutzer:in  [ ] Repeater-Betreiber:in  [ ] Observer  [ ] Bot-Betreiber:in  [ ] interessiert
- Bevorzugter Kontaktweg (E-Mail / MeshCore / Telegram / Matrix):
- MeshCore-Name oder Node-ID (optional):

## B. Technik
- Was betreibst du? [ ] Companion Node  [ ] Repeater  [ ] Observer
- Anzahl Repeater / Standorte:
- Aktuelle Einstellungen (Spread Factor, Coding Rate, Frequenz, Bandbreite):
- Hardware (optional):

## C. Teilnahme
- Möchtest du am Test teilnehmen? [ ] ja  [ ] nein  [ ] vielleicht
- Zeitfenster, die dir passen (z. B. Wochenende, konkrete Tage):
- Kannst du am Stichtag zeitgleich umstellen und am Enddatum zurückstellen?

## D. Beobachtungen während des Tests
- Zeitraum der Beobachtung:
- Reichweite: Wer fällt weg? Welche Verbindungen brechen ab?
- Latenz: Wie schnell kommen Nachrichten an?
- Zuverlässigkeit: Wie gut kommen Nachrichten und Zustellbestätigungen durch?
- Größere Probleme oder Auffälligkeiten:
- Sonstige Notizen:

## E. Observer (falls zutreffend)
- Standort und Höhe:
- Hardware und Antenne:
- Messzeitraum (von / bis):
- Kannst du Messwerte (RSSI, SNR, Zustellquote, Kanalauslastung) bereitstellen?

## F. Anmerkungen zum Testplan
- Was sollte aus deiner Sicht verbessert werden?
```

## Was wir mit den Angaben machen

- **Kontakt und Rolle** helfen uns, Rückfragen zu stellen und die Beteiligung zu koordinieren.
- **Technik und Einstellungen** machen nachvollziehbar, aus welcher Perspektive du berichtest.
- **Beobachtungen** fließen in die Auswertung ein und ergänzen die technischen Messwerte der Observer.
- **Observer-Angaben** helfen, die Abdeckung über Berlin und Brandenburg zu planen.

## Wie du das Formular einreichst

1. Vorlage kopieren oder die [Markdown-Datei herunterladen](/formular/sf7-test-teilnahme.md).
2. Ausfüllen – während des Tests gern laufend ergänzen.
3. Einreichen per E-Mail an [sf7@bofh.beer](mailto:sf7@bofh.beer) oder über die [Feedback-Kanäle](@/mitmachen.md#feedback-kanale).

Weitere Wege findest du unter [Mitmachen](@/mitmachen.md). Wenn du deine Angaben lieber strukturiert über GitHub beitragen möchtest, ist ein Pull Request mit einer neuen Markdown-Datei ebenfalls willkommen.
