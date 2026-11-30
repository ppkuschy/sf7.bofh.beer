+++
title = "Allgemeine FAQ"
description = "Hintergründe zu Technik, Organisation und Region rund um den geplanten SF7-Test."
weight = 3
+++

Diese Fragen behandeln die Hintergründe: Technik, Organisation und die Einordnung in die übrige Community.

## Was sind de-bebb, de-be und de-bb?

Das sind die Regionskürzel für das MeshCore-Netz in **Berlin und Brandenburg**: `de-bebb` steht für die gemeinsame Region, `de-be` für Berlin und `de-bb` für Brandenburg. Diese Website betrachtet den Test für alle drei zusammenhängenden Gebiete, damit keine künstlichen Grenzen mitten durch das Netz entstehen.

## Was bedeuten SF und CR?

- **SF (Spread Factor)** bestimmt, wie lange ein LoRa-Symbol dauert. Ein höherer SF macht das Paket länger, dafür kann der Empfänger es aus einem schwächeren Signal holen. Ein niedrigerer SF verkürzt das Paket und entlastet den Kanal, verlangt aber mehr Signal.
- **CR (Coding Rate)** ist die Fehlerkorrektur im Paket. CR5 hängt weniger Prüfbits an als CR8, das Paket wird also kürzer – gestörte Pakete lassen sich aber seltener retten.

Frequenz (869,618 MHz) und Bandbreite (62,5 kHz) bleiben beim Wechsel von SF8 auf SF7 gleich.

## Warum nicht einfach nur die Codierrate ändern?

Ein Teil des Gewinns steckt tatsächlich in der niedrigeren Codierrate. CR5 spart bei SF8 rund 31 % Sendezeit, ohne den Spread Factor und damit die Reichweite zu ändern. Das ist eine sinnvolle Ergänzung und kann auch für sich getestet werden. Der zusätzliche Effekt von SF7 ist größer, weil das Paket dann noch einmal deutlich kürzer wird – dafür sinkt die Signalreserve um nominell 2,5 dB. Ein Test kann beide Hebel getrennt betrachten.

## Was ist ein Observer?

Ein Observer ist ein Empfänger, der Pakete im Netz mithört und technische Messwerte aufzeichnet – etwa Signalstärke, Signal-Rausch-Abstand und Zustellquoten. Anders als ein Repeater leitet ein Observer nichts weiter; er beobachtet nur. Dadurch lässt sich ein Test objektiv auswerten, statt sich allein auf subjektive Eindrücke zu verlassen. Wie man mitmacht, steht unter [Konfiguration für Observer](@/konfiguration/observer.md).

## Wer entscheidet über den Test?

Entschieden wird **gemeinsam** in der Community. Diese Seite liefert den Vorschlag, die Daten und die Diskussionsgrundlage. Über die Kanäle unter [Mitmachen](@/mitmachen.md) finden sich Freiwillige und Repeater-Betreibende, stimmen den Termin ab und entscheiden über die Durchführung.

## Wird das Netz dauerhaft umgestellt?

Nein. Nach dem Test stellen alle wieder auf SF8 mit CR8 zurück. Eine dauerhafte Umstellung wäre ein eigener, weiterer Schritt und würde eine neue gemeinsame Entscheidung voraussetzen. So bleibt das Netz mit der übrigen Community kompatibel.

## Wie passt das zu anderen Regionen?

In Deutschland beobachten viele Communitys die Entwicklung. Eine Übersicht der Haltungen zu SF7 und SF8 pflegt unter anderem [Funkmesh Deutschland e.V.](https://funkmesh.de/koordination). Manche Regionen testen noch, andere bleiben vorerst bei SF8, wieder andere planen einen Wechsel. Berlin und Brandenburg kann mit einem sauber dokumentierten Test einen eigenen, belastbaren Beitrag dazu leisten.

## Was ist mit Grenzregionen wie Hamburg oder den Niederlanden?

Hamburg stellt auf SF7 um, und in den Niederlanden wurde SF7 nach einem dokumentierten Test gemeinschaftlich eingeführt. Grenzstrecken zwischen Regionen mit unterschiedlichem Spread Factor sind deshalb ein Thema, das in die Planung gehört. Innerhalb des Tests ist es vertretbar, weil er zeitlich begrenzt ist; langfristig braucht es Abstimmung.

## Wie wird der Termin festgelegt?

Über die Feedback-Kanäle sammeln wir Zeitfenster und Interesse. Wenn sich ein Termin abzeichnet, der für genügend Teilnehmende machbar ist, wird er über die Info-Bots mit ausreichender Vorwarnzeit angekündigt. Der Test selbst dauert ein bis zwei Tage; davor und danach liegen Vorbereitung und Rückstellung.

## Wo finde ich die Erfahrungen anderer Regionen?

Die Materialsammlung im Repository verweist auf die wichtigsten Quellen, zum Beispiel:

- [SF7-Test im Großraum Hamburg (HanseMesh)](https://hansemesh.de/neues/sf7-test-hamburg-ergebnis/)
- [Übersicht der Communitys (Funkmesh Deutschland)](https://funkmesh.de/koordination)
- [Daten und Einordnung aus dem Rheinland (Kernel-Error-Blog)](https://www.kernel-error.de/2026/11/24/meshcore-sf7-oder-sf8-daten-rheinland/)

Die Sammlung ist Teil des Git-Repositories und kann per Pull Request ergänzt werden.
