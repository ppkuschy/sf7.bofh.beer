+++
title = "Konfiguration für Observer"
description = "Wie Observer technische Messwerte für den SF7-Test erfassen – und worauf es dabei ankommt."
weight = 3
+++

Ein **Observer** ist ein Empfänger, der Pakete im Netz mithört und technische Messwerte aufzeichnet. Er leitet nichts weiter, sondern beobachtet. Ohne Observer bleibt die Auswertung eines Tests auf subjektive Eindrücke beschränkt – mit ihnen lassen sich Reichweite, Latenz und Zuverlässigkeit belastbar vergleichen.

## Warum Observer wichtig sind

- **Objektive Zahlen:** Signalstärke (RSSI), Signal-Rausch-Abstand (SNR), Zustellquote und Kanalauslastung lassen sich messen statt schätzen.
- **Vorher-Nachher-Vergleich:** Derselbe Standort liefert vor, während und nach dem Test vergleichbare Werte.
- **Regionale Abdeckung:** Je mehr Standorte über Berlin und Brandenburg verteilt mithören, desto genauer das Bild – besonders in dünn besiedelten Randlagen.

## Was ein Observer erfasst

Ein typischer Observer zeichnet für empfangene Pakete fest:

- **Zeitstempel**
- **Signalstärke (RSSI)** und **Signal-Rausch-Abstand (SNR)**
- **Absender / Pfad** (soweit das Paket es hergibt)
- **Pakettyp** (z. B. Advert, Direktnachricht, Flood)
- **Standort** der Empfangsantenne

Wichtig ist, dass der Standort und die Antenne während des Tests **unverändert** bleiben, damit die Werte vergleichbar sind.

## Wie du einen Observer beiträgst

1. **Hardware bereitstellen:** Ein LoRa-Empfänger, der 869,618 MHz mit 62,5 kHz Bandbreite dekodieren kann, mit einer gut platzierten Antenne. Observer müssen den **jeweils aktuellen** Spread Factor beherrschen – also während des Tests SF7 und davor/danach SF8.
2. **Feste Position:** Ein erhöhter, freier Standort mit möglichst geringer Bebauung im Weg liefert die aussagekräftigsten Werte.
3. **Aufzeichnung vorbereiten:** Sorge dafür, dass die Messwerte laufend gespeichert werden – etwa über eine Observer-Software oder eine eigene Logging-Lösung. Beginne **vor** dem Test, damit auch Vergleichswerte mit SF8 entstehen.
4. **Zeitraum vollständig abdecken:** Idealerweise läuft der Observer von **einigen Tagen vor** dem Test bis **einige Tage nach** der Rückstellung durch.
5. **Daten bereitstellen:** Halte die Rohdaten samt Standort und Antennenbeschreibung zusammen und stelle sie nach dem Test zur Auswertung bereit. Der Weg dazu steht unter [Mitmachen](@/mitmachen.md).

{% <notice kind="info" title="Observer ≠ Repeater"> %}
Ein Observer darf **nichts weiterleiten**. Er soll nur mithören. Betreibt man ihn versehentlich als Repeater, verfälscht er den Verkehr und damit das Ergebnis.
{% </notice> %}

## Worauf es besonders ankommt

- **Nicht mehr umstellen als nötig:** Ein Observer, der selbst sendet, sollte mit den anderen zeitgleich umstellen.
- **Konstante Bedingungen:** Keine Änderungen an Antenne, Verkabelung oder Standort während des Messzeitraums.
- **Vollständigkeit vermerken:** Wenn der Observer zeitweise ausfällt, ist das kein Beinbruch – Hauptsache, es ist dokumentiert.
- **Einheitliche Auswertung:** Ein Abgleich der Messwerte vor, während und nach dem Test ist wichtiger als die absolute Zahl eines einzelnen Standorts.

## Bereit, mitzumachen?

Melde dich über einen der Kanäle unter [Mitmachen](@/mitmachen.md). Gib an, wo dein Observer steht, welche Hardware du einsetzt und ab wann du aufzeichnen kannst. So lässt sich die Abdeckung vor dem Test gezielt planen.
