+++
title = "Konfiguration für Repeater"
description = "So stellst du einen Repeater für den SF7-Test um – per CLI, mit CR8 als Standard und CR5 auf ausgewählten Strecken."
weight = 2
+++

Diese Anleitung richtet sich an alle, die einen Repeater betreiben. Repeater werden in der Regel über die Kommandozeile (CLI) konfiguriert.

## Was du während des Tests einstellst

| Einstellung | Wert während des Tests |
| --- | --- |
| Spread Factor | **7** |
| Codierrate | **8 (CR8)** – optional CR5 auf ausgewählten Strecken |
| Frequenz | 869,618 MHz (unverändert) |
| Bandbreite | 62,5 kHz (unverändert) |

## Umstellen per CLI

Stelle den Repeater auf SF7 mit CR8 um und starte ihn neu:

```text
set radio 869.618,62.5,7,8
reboot
```

Möchtest du auf einer bestimmten Strecke zusätzlich CR5 testen, lautet der Befehl:

```text
set radio 869.618,62.5,7,5
reboot
```

{% <notice kind="warning" title="Der Spread Factor muss einheitlich sein"> %}
Die **Codierrate** darf von Knoten zu Knoten unterschiedlich sein – der **Spread Factor nicht**. Ein Repeater auf SF8 wäre für alle umgestellten Knoten unsichtbar und stört als starker Nachbar sogar Pakete.
{% </notice> %}

## Nach dem Test zurückstellen

Zum vereinbarten Enddatum stellst du wieder auf das EU/UK-Preset (Narrow) mit SF8 und CR8 zurück:

```text
set radio 869.618,62.5,8,8
reboot
```

## CR8 oder CR5?

| Codierrate | Vorteil | Nachteil |
| --- | --- | --- |
| CR8 | Mehr Fehlerkorrektur, robust bei Störungen | Längere Sendezeit |
| CR5 | Kürzere Sendezeit, entlastet den Kanal | Weniger Fehlerkorrektur, gestörte Pakete gehen eher verloren |

Als Standard für den Test ist **CR8** vorgesehen. CR5 ist eine sinnvolle Ergänzung auf Strecken, die es sich leisten können – am besten in Absprache mit den Nachbarn, damit keine wichtigen Pfade schwächer werden.

## Vor dem Test vorbereiten

- **Schwache Strecken identifizieren:** Welche Zugangsstrecken sind heute schon knapp? Melde sie, damit sie während des Tests besonders beobachtet werden.
- **Nachbarn informieren:** Sprich dich mit den Betreibenden benachbarter Repeater ab, damit zeitgleich umgestellt wird.
- **Observer einbeziehen:** Wenn möglich, sorge für einen Empfänger in der Nähe, der Messwerte aufzeichnet – siehe [Konfiguration für Observer](@/konfiguration/observer.md).
- **Rückweg festhalten:** Notiere die aktuellen Werte, damit du sie sicher wiederherstellen kannst.

## Während des Tests beobachten

- Kommen die erwarteten Nachbar-Adverts noch an?
- Werden Nachrichten weitergeleitet oder bleiben sie aus?
- Wie verhält sich die Sendezeit und die gefühlte Kanallast?
- Gibt es Auffälligkeiten (Neustarts, Aussetzer)?

Notiere deine Beobachtungen und reiche sie über einen der Kanäle unter [Mitmachen](@/mitmachen.md) ein.
