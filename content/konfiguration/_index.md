+++
title = "Konfiguration für den Test"
description = "Welche Einstellungen für den SF7-Test umzustellen sind – getrennt nach Begleitknoten, Repeater und Observern."
sort_by = "weight"
+++

Damit ein SF7-Test überhaupt funktioniert, müssen **alle Beteiligten zeitgleich** auf denselben Spread Factor umstellen. Diese Anleitungen zeigen Schritt für Schritt, was für Begleitknoten, Repeater und Observer zu tun ist.

{% <notice kind="warning" title="Erst zum vereinbarten Stichtag umstellen"> %}
Ein einzelner Knoten auf SF7 ist für alle anderen unsichtbar. Stelle deshalb erst um, wenn der gemeinsame Termin angekündigt und erreicht ist – und stelle am Enddatum ebenso gemeinsam zurück.
{% </notice> %}

## Die Werte im Überblick

| Rolle | Spread Factor | Codierrate | Frequenz | Bandbreite |
| --- | --- | --- | --- | --- |
| Begleitknoten (während des Tests) | 7 | 5 (CR5) | 869,618 MHz | 62,5 kHz |
| Repeater (während des Tests) | 7 | 8 (CR8)* | 869,618 MHz | 62,5 kHz |
| Zurückstellung (alle) | 8 | 8 (CR8) | 869,618 MHz | 62,5 kHz |

\* Auf ausgewählten Strecken kann CR5 getestet werden. Der Spread Factor muss innerhalb des Netzes einheitlich sein.

Die folgenden Anleitungen führen durch die Umstellung und die Rückstellung.

