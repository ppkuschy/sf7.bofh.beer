+++
title = "SF7-Test Berlin-Brandenburg"
description = "Planung und Koordination eines gemeinsamen Tests von LoRa Spread Factor 7 (SF7) statt SF8 im MeshCore-Netz der Regionen de-bebb, de-be und de-bb."

[extra.hero]
eyebrow = "MeshCore in Berlin und Brandenburg"
title = "Gemeinsam testen, ob SF7 unser Netz entlastet"
lede = "Diese Seite plant und koordiniert einen zeitlich begrenzten Test von Spread Factor 7 (SF7) statt SF8 in den Regionen de-bebb, de-be und de-bb. Sie erklärt die Hintergründe, beantwortet häufige Fragen und beschreibt, wie ein solcher Test ablaufen könnte."
actions = [
  { name = "Zum Testplan-Vorschlag", url = "@/testplan.md" },
  { name = "Häufige Fragen (FAQ)", url = "@/faq/_index.md" },
]
links = [
  { name = "Quellcode auf GitHub", url = "https://github.com/ppkuschy/sf7.bofh.beer", icon = "github" },
  { name = "Atom-Feed", icon = "feed" },
]
+++

{% <notice kind="info" title="TL;DR – das Wichtigste in Kürze"> %}
Wir möchten mit möglichst vielen Beteiligten testen, ob **Spread Factor 7 (SF7)** das vielerorts überlastete MeshCore-Netz in Berlin und Brandenburg entlastet und trotzdem zuverlässig bleibt.

Für einen abgestimmten, kurzen Zeitraum stellen Repeater und Begleitknoten (Companion Nodes) gemeinsam auf SF7 um. Während des Tests sammeln Observer technische Messwerte, und die Teilnehmenden notieren ihre Erfahrungen aus dem Alltag. Anschließend stellen **alle vollständig auf SF8 zurück**.

Eine dauerhafte Umstellung ist **nicht** geplant. Sie würde erst nach einer Auswertung und einer weiteren gemeinsamen Entscheidung erfolgen, damit kein Inselnetz und keine Abspaltung von der übrigen Community entsteht.
{% </notice> %}

## Worum es geht

MeshCore in Berlin und Brandenburg wächst. Vor allem in den dichten Innenstadtlagen wird es auf der Frequenz zunehmend eng: Viele Repeater leiten dieselben Pakete weiter, jedes davon belegt den Kanal, und Nachrichten brauchen länger oder kommen gar nicht an.

SF7 setzt genau dort an. Bei gleicher Frequenz und Bandbreite ist ein Paket mit SF7 nur etwa **halb so lange in der Luft** wie mit SF8. Kürzere Sendungen überlappen seltener, es passt mehr Verkehr in dieselbe Zeit. Der Preis: Der Empfänger braucht nominell rund **2,5 dB mehr Signal**, lange Strecken auf dem Land können dadurch wegfallen.

Ob dieser Tausch in unserer Region aufgeht, soll ein **gemeinsamer Feldtest mit echten Messwerten** klären – nicht ein Gefühl und nicht ein einzelner Standort. Genau dafür ist diese Seite gedacht.

## Warum ein Test und keine sofortige Umstellung

- **Wir wollen belastbare Daten.** Bisherige Tests, etwa im Großraum Hamburg oder in Teilen Brandenburgs, waren ermutigend und zeigten nur geringe Einbußen. Für Berlin und Brandenburg mit Innenstadt, Umland und dünn besiedelten Randlagen fehlen aber noch eigene Zahlen.
- **SF7 und SF8 hören sich gegenseitig nicht.** Ein Mischbetrieb auf derselben Frequenz erzeugt zwei getrennte Netze, die sich stören. Ein Test funktioniert daher nur **gemeinsam** über einen abgestimmten Zeitraum, mit klarem Start und klarem Ende.
- **Rückweg ist eingeplant.** Nach dem Test stellen alle wieder auf die bisherigen Werte zurück. Es gibt keine dauerhafte Änderung ohne vorherige Absprache.

## Wie der Test ablaufen könnte

Der Vorschlag gliedert sich in vier Phasen: Vorbereitung, Terminabstimmung, Durchführung und Auswertung. Von der Ankündigung über die Bots bis zur Rückstellung ist jeder Schritt beschrieben.

{{ <button url="@/testplan.md" text="Den vollständigen Testplan-Vorschlag lesen" style="primary" /> }}

## Wie du mitmachen kannst

Jede Rückmeldung hilft: ob du Nutzerin, Nutzer, Repeater-Betreiber oder einfach neugierig bist.

- **Diskutiere mit** über die Feedback-Kanäle, die unter [Mitmachen](@/mitmachen.md) gesammelt sind.
- **Beantworte die häufigen Fragen** auf der [FAQ-Seite](@/faq/_index.md), bevor du dich entscheidest.
- **Kenne deine Einstellungen**: Was für den Test umzustellen ist, steht unter [Konfiguration](@/konfiguration/_index.md).
- **Melde dich als Observer**, damit technische Messwerte erhoben werden können.
- **Biete dich als Bot-Betreiberin an**, wenn du zur Verbreitung der Informationen beitragen möchtest – die [Bot-Anleitung](@/bots.md) erklärt, wie.

## Ein ehrlicher Hinweis

Ein Test bringt nur dann verwertbare Ergebnisse, wenn möglichst viele mitmachen und die Umstellung **zeitgleich** erfolgt. Wer zu früh oder zu spät umstellt, ist für den Rest des Netzes unsichtbar. Deshalb steht am Anfang die Abstimmung über einen gemeinsamen Termin – und nicht ein einzelner Alleingang.
