+++
title = "Bot-Anleitung"
description = "Wie du einen Info-Bot für den SF7-Test betreibst – mit Namensschema, Sendeplan und Regeln gegen Spam."
+++

Damit die Info-Website und der geplante Test im Mesh bekannt werden, möchten wir eine **kleine Zahl** von Info-Bots betreiben. Diese Anleitung erklärt, wie so ein Bot aufgebaut ist, wie er heißt und wie er sendet – ohne dass Nutzerinnen und Nutzer durch Spam gestört werden.

{% <notice kind="info" title="Das Wichtigste"> %}
Ziel sind **höchstens vier Bots**. Jeder Bot sendet **höchstens einmal pro Tag**. Die Benamung folgt der Postleitzahl des Standorts (Beispiel: `12345-SF7-Bot`). So bleibt sichtbar, welche Region abgedeckt ist, ohne das Netz zu fluten.
{% </notice> %}

## Warum überhaupt Bots?

Ein Test funktioniert nur, wenn er viele Menschen erreicht – Nutzerinnen, Nutzer und Repeater-Betreibende gleichermaßen. Ein paar wenige, gut verteilte Bots können über Tage hinweg auf die Website und den geplanten Termin hinweisen. Sie sollen **informieren, nicht belästigen**.

## Namensschema

Jeder Bot wird nach der **Postleitzahl seines Standorts** benannt:

```text
<PLZ>-SF7-Bot
```

Zum Beispiel:

- `10115-SF7-Bot` (Berlin Mitte)
- `14467-SF7-Bot` (Potsdam)
- `15230-SF7-Bot` (Frankfurt/Oder)
- `14776-SF7-Bot` (Brandenburg an der Havel)

Die PLZ macht die regionale Abdeckung sichtbar. So lässt sich vorher festlegen, welche vier Bots sinnvoll sind, statt einfach viele Bots zu starten.

## Sendeplan

- **Kanäle:** `Public`, `#berlin`, `#brandenburg`, `#berlinbrandenburg` und `#sf7`.
- **Häufigkeit:** **höchstens einmal pro Tag** und Kanal pro Bot.
- **Zeitliche Staffelung:** Die Bots senden zu **unterschiedlichen Zeiten**, damit nicht alle gleichzeitig dieselbe Nachricht absetzen. Ein möglicher Plan:

| Bot | Vorschlag für das Sendefenster |
| --- | --- |
| `10115-SF7-Bot` | vormittags |
| `14467-SF7-Bot` | mittags |
| `15230-SF7-Bot` | nachmittags |
| `14776-SF7-Bot` | abends |

Der genaue Sendeplan wird vor dem Start abgestimmt und **im MeshCore-Kanal `#sf7` veröffentlicht**, damit jeder Bot-Betreiber denselben Stand nutzt.

## Was ein Bot senden soll

Kurz, sachlich und mit klarem Bezug zur Info-Website:

- **Zweck:** Hinweis auf die Info-Website und den geplanten SF7-Test.
- **Link:** `https://sf7.bofh.beer`
- **Interesse wecken:** Bitte um Beteiligung an der Diskussion.
- **Keine Wiederholung in kurzer Folge:** Einmal am Tag genügt.

Ein Beispieltext:

```text
Info: In Berlin-Brandenburg ist ein gemeinsamer Test von SF7 statt SF8 geplant.
Alle Infos, FAQ und der Testplan: https://sf7.bofh.beer
Mach mit bei der Diskussion!
```

## Anforderungen an Bot-Betreibende

- **Technik:** Ein Knoten mit stabiler Stromversorgung, der automatisiert Nachrichten senden kann – entweder über eine Firmware mit Sendeplan oder ein kleines Skript, das die Companion-Schnittstelle nutzt.
- **Zuverlässigkeit:** Der Bot sollte über den ganzen Vorbereitungszeitraum verlässlich laufen.
- **Disziplin:** Der Sendeplan wird eingehalten. Mehr Bots als nötig und mehr Sendungen als vereinbart schaden mehr, als sie nutzen.
- **Rückmeldung:** Wer einen Bot betreibt, sagt kurz Bescheid, wenn er ausfällt oder pausieren muss.

## Was ein Bot nicht tun soll

- **Nicht mehrfach täglich senden.** Auch nicht als „Erinnerung“.
- **Nicht in allen verfügbaren Kanälen gleichzeitig spammen.** Die oben genannten Kanäle sind die Obergrenze.
- **Nicht bei Kritik fluten.** Wer widerspricht, verdient eine Antwort – nicht eine zweite Sendewelle.
- **Nach Testende aufhören.** Mit dem Ende des Tests endet der Sendeplan.

## Wie du dich als Bot-Betreiber:in meldest

Melde dich über einen der Kanäle unter [Mitmachen](@/mitmachen.md) – am einfachsten im MeshCore-Kanal `#sf7` oder per E-Mail. Bitte gib an:

- die **Postleitzahl** deines Standorts,
- welche **Hardware und Software** du einsetzen möchtest,
- ab wann du senden kannst und in welchem **Zeitfenster**,

Wir sammeln die Rückmeldungen und legen gemeinsam fest, welche vier Bots starten. Bei mehr Interesse als Plätzen entscheiden Abdeckung und Zuverlässigkeit – nicht die Geschwindigkeit der Zusage.

{% <notice kind="warning" title="Qualität vor Quantität"> %}
Lieber zwei gut abgestimmte Bots als sechs, die dieselbe Nachricht mehrfach senden. Der Test gewinnt nichts durch Lautstärke, sondern durch Reichweite und Vertrauen.
{% </notice> %}
