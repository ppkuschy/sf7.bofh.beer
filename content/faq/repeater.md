+++
title = "FAQ für Repeater-Betreibende"
description = "Antworten für alle, die einen oder mehrere Repeater betreiben."
weight = 2
+++

Diese Fragen richten sich an alle, die einen Repeater betreiben und sich fragen, was ein SF7-Test technisch und organisatorisch bedeutet.

## Was muss ich an meinem Repeater umstellen?

Zum Stichtag stellst du den Spread Factor auf 7 und die Codierrate auf 8 (CR8) um – alternativ CR5 auf Strecken, auf denen du das testen möchtest:

```text
set radio 869.618,62.5,7,8
reboot
```

Frequenz (869,618 MHz) und Bandbreite (62,5 kHz) bleiben unverändert. Die vollständige Anleitung findest du unter [Konfiguration für Repeater](@/konfiguration/repeater.md).

## Soll ich CR5 oder CR8 verwenden?

Die **Codierrate darf von Knoten zu Knoten unterschiedlich sein**, der Spread Factor nicht. CR5 spart weitere Sendezeit, bietet aber weniger Fehlerkorrektur. Als Standard für den Test ist CR8 vorgesehen; CR5 lässt sich auf ausgewählten Strecken testen. Wichtig ist, dass sich Nachbarn vorher abstimmen, damit keine wichtigen Pfade versehentlich schwächer werden.

## Wie stelle ich nach dem Test zurück?

Zum vereinbarten Enddatum stellst du wieder auf die bisherigen Werte – das EU/UK-Preset (Narrow) mit SF8 und CR8:

```text
set radio 869.618,62.5,8,8
reboot
```

Repeater und Nodes sollten möglichst zeitgleich zurückstellen, damit das Netz schnell wieder vollständig ist.

## Was passiert mit schwachen Strecken und Randgebieten?

Genau diese Strecken sollen vorher und nachher gemessen werden. Wo das Signal schon heute knapp ist, kann SF7 einen Hop kosten. Wenn dir eine wichtige Zugangsstrecke bekannt ist, melde sie vorab – idealerweise mit einem Observer oder einer kurzen Notiz. So lassen sich Lücken gezielt beobachten und nach dem Test einordnen.

## Was ist mit Nachbar-Regionen, die auf SF8 bleiben?

An Grenzen zu Regionen mit anderem Spread Factor entstehen zwei getrennte Netze. Das ist bei einem Test hinnehmbar, weil er zeitlich begrenzt ist, aber es muss mitgedacht werden: Plant, welche Grenzstrecken während des Tests ausfallen, und informiert die Nachbarregionen über den Termin.

## Wie kann ich als Repeater-Betreibende:r Messwerte beisteuern?

Am besten über einen **Observer**. Ein Observer erfasst technische Messwerte wie Signalstärke (RSSI), Signal-Rausch-Abstand (SNR), Zustellquoten und Kanalauslastung. Hinweise findest du unter [Konfiguration für Observer](@/konfiguration/observer.md). Darüber hinaus helfen Erfahrungsberichte im [Beispiel-Formular](@/formular.md).

## Was mache ich, wenn sich mein Repeater während des Tests auffällig verhält?

Notiere die Beobachtung mit Uhrzeit, Datum und kurzer Beschreibung, und reiche sie über einen der Kanäle unter [Mitmachen](@/mitmachen.md) ein. Wenn ein Standort offensichtlich zum Problem wird, ist es in Ordnung, ihn vorzeitig zurückzustellen – melde das aber, damit nicht der Eindruck entsteht, SF7 selbst habe versagt.

## Ist das nicht eine Abspaltung vom EU-Standard?

Nein. Es soll **keine dauerhafte Umstellung** erfolgen, sondern eine zeitlich begrenzte Datenerhebung. Ziel ist es, gegebenenfalls einen neuen, gemeinsamen Standard auf den Weg zu bringen, der bei größeren Teilnehmerzahlen Vorteile bringt. Ein Inselnetz entsteht so nicht.

## Gibt es ein Preset dafür in der App?

Noch nicht in jeder Version, aber es gibt bereits Pull Requests, um ein passendes SF7-Preset in die MeshCore-App aufzunehmen. Bis dahin werden die Werte manuell eingestellt. Neulinge können sich an der Anleitung unter [Konfiguration](@/konfiguration/_index.md) orientieren.
