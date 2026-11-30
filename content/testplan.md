+++
title = "Testplan-Vorschlag"
description = "Ein Vorschlag, wie ein gemeinsamer SF7-Test in Berlin und Brandenburg ablaufen könnte – mit ausdrücklicher Bitte um Beteiligung an der Diskussion."
+++

{% <notice kind="warning" title="Dies ist ein Vorschlag, keine Festlegung"> %}
Der folgende Ablauf ist bewusst als **Diskussionsgrundlage** formuliert. Termine, Umfang und Details ergeben sich erst aus dem Austausch über die unter [Mitmachen](@/mitmachen.md) genannten Kanäle. Bitte beteilige dich – jede Rückmeldung verbessert den Plan.
{% </notice> %}

Der Test besteht aus vier Phasen. Phase 0 und 1 dienen der Vorbereitung, Phase 2 der Durchführung, Phase 3 der Rückstellung, und Phase 4 der Auswertung.

## Phase 0 – Vorbereitung vor dem Test

Ziel dieser Phase ist es, genügend Reichweite und eine ausreichende Zahl von Mitwirkenden zu gewinnen. Sie dauert **mehrere Tage**, damit sich alle Beteiligten finden.

1. **Info-Bots ankündigen.** Eine kleine Zahl von Bots weist im Mesh nach einem festen Sendeplan auf die Info-Website und den geplanten Test hin. Jeder Bot sendet **höchstens einmal pro Tag** in den Kanälen `Public`, `#berlin`, `#brandenburg`, `#berlinbrandenburg` und `#sf7`. Die Bots werden nach der Postleitzahl ihres Standorts benannt (Beispiel: `12345-SF7-Bot`). Es sollen bewusst **nicht mehr als vier Bots** betrieben werden, damit niemand durch Spam gestört wird und die Abdeckung trotzdem groß genug ist. Wie das geht, steht in der [Bot-Anleitung](@/bots.md).
2. **Observer gewinnen.** Über Berlin und Brandenburg verteilt braucht es Repeater-Betreibende und Freiwillige, die als **Observer** technische Messwerte erfassen können. Hinweise dazu stehen in der [Konfiguration für Observer](@/konfiguration/observer.md).
3. **Termine abstimmen.** Mit möglichst vielen Repeater-Betreibenden und Freiwilligen wird ein Termin abgestimmt, der für genügend Teilnehmende machbar ist.

{% <notice kind="info" title="Warum Bots nach Postleitzahl?"> %}
Die Benamung nach Postleitzahl macht sichtbar, welcher Bot welche Region abdeckt. So lässt sich vorher festlegen, welche wenigen Bots sinnvoll sind, statt einfach viele Bots zu starten.
{% </notice> %}

## Phase 1 – Zeitpunkt des Tests festlegen

Über die verschiedenen Feedback-Kanäle – GitHub-Pull-Requests, E-Mail sowie die MeshCore-Kanäle `#sf7`, ein Telegram-Kanal und ein Matrix-Kanal – finden sich Freiwillige zusammen und stimmen einen konkreten **Start- und Endtermin** ab.

Ist ein Konsens erreicht, wird der Termin erneut über die bestehende Bot-Infrastruktur bekannt gegeben – mit ausreichender Vorwarnzeit, damit alle ihre Geräte rechtzeitig umstellen können.

## Phase 2 – Durchführung des Tests

Zum vereinbarten Stichtag stellen alle Teilnehmenden ihre Repeater und Nodes um:

- **Repeater:** Spread Factor 7 und Codierrate 8 (CR8) – alternativ CR5 auf ausgewählten Strecken.
- **Companion Nodes (Begleitknoten):** Spread Factor 7 und Codierrate 5 (CR5).

Die genauen Schritte stehen unter [Konfiguration](@/konfiguration/_index.md). Danach wird **über ein bis zwei Tage** beobachtet, wie sich das Netz in folgenden Punkten verhält:

1. **Reichweite:** Wer fällt weg? Welche Verbindungen brechen ab?
2. **Latenz:** Wie schnell kommen Nachrichten an?
3. **Zuverlässigkeit:** Wie gut kommen Nachrichten und Zustellbestätigungen durch?
4. **Alltag:** Gibt es bei den Nutzerinnen und Nutzern größere Probleme?

Die Teilnehmenden sind gebeten, **Notizen** zu führen und diese einzureichen. Parallel werden über die Observer technische Messwerte gesammelt. Als Orientierung dient das [Beispiel-Formular](@/formular.md).

## Phase 3 – Rückstellung auf die vorherigen Werte

Zum vereinbarten Enddatum stellen **alle** wieder auf die bisherigen Werte zurück:

- Frequenz 869,618 MHz, Bandbreite 62,5 kHz
- Spread Factor 8 (SF8) und Codierrate 8 (CR8) – das EU/UK-Preset (Narrow)

Wichtig: Repeater und Nodes müssen **vollständig und zeitgleich** zurückgestellt werden. Ein einzelner Knoten auf SF7 bleibt für den Rest des Netzes unsichtbar.

## Phase 4 – Auswertung der Daten und Rückmeldungen

Die über die Observer gesammelten Messwerte und die Rückmeldungen der Teilnehmenden werden ausgewertet und auf einer Informations-Website veröffentlicht.

Im Idealfall entstehen daraus **belastbare Ergebnisse**, mit denen auch andere Regionen in Deutschland und Europa eine fundierte Entscheidungshilfe erhalten – etwa zu Reichweite, Latenz, Zuverlässigkeit und den Stellen, an denen SF7 an seine Grenzen stößt.

{% <notice kind="warning" title="Keine dauerhafte Umstellung ohne Absprache"> %}
Eine Umstellung auf SF7 ist vorerst **nicht** geplant und soll nicht ohne weitere Abstimmungen umgesetzt werden. So vermeiden wir Inseldenken und eine Abspaltung von der übrigen Community.
{% </notice> %}

## Mach mit bei der Diskussion

Dieser Plan lebt von Widerspruch, Ergänzungen und praktischen Hinweisen. Alles, was zu einem besseren Test führt, ist willkommen.

{{ <cta title="Deine Rückmeldung ist gefragt" lede="Schlage Änderungen vor, melde dich als Observer oder bringe dich als Bot-Betreiberin ein." url="@/mitmachen.md" text="Zu den Kontaktmöglichkeiten" url2="@/formular.md" text2="Zum Beispiel-Formular" /> }}
