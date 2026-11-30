+++
title = "Konfiguration für Nutzerinnen und Nutzer"
description = "So stellst du einen Begleitknoten (Companion Node) für den SF7-Test um und wieder zurück."
weight = 1
+++

Diese Anleitung richtet sich an alle, die MeshCore mit einem Begleitknoten (Companion Node) – also einem Handy oder einem kleinen Begleitgerät – nutzen.

## Was du während des Tests einstellst

| Einstellung | Wert während des Tests |
| --- | --- |
| Spread Factor | **7** |
| Codierrate | **5 (CR5)** |
| Frequenz | 869,618 MHz (unverändert) |
| Bandbreite | 62,5 kHz (unverändert) |

Frequenz und Bandbreite bleiben also gleich. Es ändern sich nur Spread Factor und Codierrate.

## Umstellen in der MeshCore-App

1. Öffne die MeshCore-App und gehe zu den **Funkeinstellungen** deines Knotens.
2. Ändere den **Spread Factor auf 7**.
3. Stelle die **Codierrate auf 5 (CR5)** um.
4. Speichern und den Knoten bei Bedarf **neu starten**.
5. Prüfe, ob du anschließend andere umgestellte Knoten wieder siehst.

{% <notice kind="info" title="Noch kein Preset?"> %}
In manchen App-Versionen gibt es für dieses Profil noch kein fertiges Preset. Dann trägst du die Werte manuell ein. Es gibt bereits Pull Requests, um ein passendes SF7-Preset in die App aufzunehmen.
{% </notice> %}

## Nach dem Test zurückstellen

Zum vereinbarten Enddatum stellst du wieder auf die bisherigen Werte um:

| Einstellung | Wert nach dem Test |
| --- | --- |
| Spread Factor | 8 |
| Codierrate | 8 (CR8) |
| Frequenz | 869,618 MHz |
| Bandbreite | 62,5 kHz |

Das entspricht wieder dem **EU/UK-Preset (Narrow)**.

## Worauf du achten solltest

- **Nicht zu früh umstellen.** Solange der Stichtag nicht erreicht ist, gilt weiter SF8.
- **Nach dem Enddatum konsequent zurückstellen**, damit das Netz schnell wieder vollständig ist.
- **Beobachte bewusst:** Notiere, ob Nachrichten schneller oder langsamer ankommen und ob Zustellbestätigungen ausbleiben.
- **Halte deine Beobachtungen fest** – am besten mit dem [Beispiel-Formular](@/formular.md).
