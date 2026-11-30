+++
title = "Warum SF7 testen?"
description = "Die Gründe für einen gemeinsamen SF7-Test in Berlin und Brandenburg – und was dabei technisch passiert."
+++

MeshCore in Berlin und Brandenburg wird voller. Diese Seite erklärt, warum ein Test von **Spread Factor 7 (SF7)** sinnvoll ist, was sich technisch ändert und welche Fragen dabei offen bleiben. Sie ersetzt keine Entscheidung, sondern liefert die Grundlage für eine gemeinsame Diskussion.

## Das Problem: das Netz wird eng

In dichten Gebieten senden viele Repeater dieselben Flood-Pakete weiter. Jedes Paket belegt die Frequenz für **alle** in Hörweite. Die 10-%-Duty-Cycle-Grenze im 869-MHz-Band gilt dabei für alle gemeinsam, und MeshCore begrenzt zusätzlich die Sendezeit jedes Knotens.

Das Ergebnis kennen viele aus dem Alltag: Nachrichten brauchen länger, Zustellbestätigungen bleiben aus, und in Stoßzeiten fühlt sich das Netz unzuverlässig an. Das ist kein Fehler einzelner Geräte, sondern die Folge davon, dass der Kanal voll ist.

{% <notice kind="info" title="Die Kernidee"> %}
Ein SF7-Paket ist bei gleicher Codierrate nur etwa **halb so lange in der Luft** wie ein SF8-Paket. Kürzere Sendungen überlappen seltener. So passt mehr Verkehr in dieselbe Zeit, und der Kanal wird entlastet.
{% </notice> %}

## Was sich technisch ändert

| Einstellung | Sendezeit (100 Byte) | Signalreserve |
| --- | --- | --- |
| SF8 mit CR8 (bisher) | Bezug (100 %) | Bezug |
| SF8 mit CR5 | ca. −31 % | ähnlich |
| SF7 mit CR8 | ca. −44 % | nominell −2,5 dB |
| SF7 mit CR5 | ca. −61 % | nominell −2,5 dB |

Die Zahlen sind Richtwerte für ein Paket mit rund 100 Byte Nutzlast. Zwei Dinge lassen sich daran ablesen:

- **Kürzere Sendezeit:** SF7 verkleinert die Paketdauer deutlich. Ein Teil des Gewinns kommt aus der niedrigeren Codierrate (CR5), die man auch **ohne** SF-Wechsel wählen könnte.
- **Weniger Reserve:** Der Empfänger braucht nominell rund 2,5 dB mehr Signal-Rausch-Abstand. Lange und schwache Strecken können dadurch wegfallen.

## Was für einen Test spricht

- **Entlastung des Kanals.** Kürzere Pakete bedeuten weniger Überlappungen und damit in der Regel eine bessere Zustellquote und kürzere Wartezeiten – genau dort, wo es heute wehtut.
- **Erfahrungen aus anderen Regionen.** Im Großraum Hamburg zeigte ein 24-Stunden-Test deutlich schnellere Abläufe und über 90 % erfolgreiche Direktabfragen über bis zu drei Hops. Der Signalverlust lag meist bei nur rund 1 dB. Auch die Niederlande haben nach einem dokumentierten Test gemeinsam umgestellt.
- **Handlungsfähigkeit.** Je länger gewartet wird, desto mehr Repeater müssen später gleichzeitig umgestellt werden. Ein frühzeitiger, gut dokumentierter Test hält die Option offen.
- **Messwerte statt Vermutungen.** Ein abgestimmter Test in unserer eigenen Region liefert belastbare Daten, mit denen auch andere Regionen in Deutschland und Europa eine fundierte Entscheidung treffen können.

## Was dagegen spricht oder offen bleibt

- **Reichweite:** Wo das Signal schon heute knapp ist, kann SF7 einen Hop kosten. Genau diese Stellen sollen vorher und nachher gemessen werden.
- **Mischbetrieb:** SF7- und SF8-Knoten hören sich gegenseitig nicht. Ohne einen **gemeinsamen Termin** entstehen zwei getrennte Netze, die sich gegenseitig stören.
- **Nachbarregionen:** Grenzen zu Regionen mit anderem Spread Factor machen die Planung aufwendiger. Die Hamburger Umstellung und die Umstellung in den Niederlanden sind dabei mitzudenken.
- **Standard:** Ein dauerhafter Wechsel wäre eine Abweichung vom bisherigen EU/UK-Preset. Deshalb ist das Ziel **Daten sammeln**, nicht sofort umstellen.

## Von wem wir lernen können

Einige Communitys haben SF7 bereits getestet oder eingeführt. Ihre Erfahrungen sind in die FAQ dieser Seite eingeflossen:

- **HanseMesh (Hamburg):** 24-Stunden-Test mit anschließender Entscheidung zur Umstellung.
- **Niederlande:** dokumentierter Test und gemeinsame Umstellung auf SF7.
- **Halle/Leipzig und Dresden:** begleitende Tests mit teils besseren Ergebnissen als erwartet.
- **Mesh Rheinland:** detaillierte Auswertung zu Sendezeit, Signalreserve und offenen Fragen auf dem Land.

Die vollständige Materialsammlung liegt dem Repository bei und wird unter [Mitmachen](@/mitmachen.md) erläutert.

## Das Ziel dieses Tests

Der Test soll zeigen, wie sich **unser** Netz mit SF7 verhält: Wer fällt weg, wie schnell kommen Nachrichten an, wie zuverlässig sind Zustellbestätigungen, und wo gibt es bei Nutzerinnen und Nutzern größere Probleme. Erst mit diesen Daten lässt sich sachlich entscheiden, ob SF7 für Berlin und Brandenburg ein Weg ist.

{{ <cta title="Testplan-Vorschlag ansehen" lede="Von der Vorbereitung über die Durchführung bis zur Auswertung – so könnte der Test aussehen." url="@/testplan.md" text="Zum Testplan" url2="@/mitmachen.md" text2="Wie du mitmachen kannst" /> }}
