# Status

**Wiedereinstieg (07.12.2026):** Seit 07.12.2026 gelten Faktor 2,6 (vorher 2,9) und Mengen-Zuschlag 1 Klick je 1,5 g (vorher je 3 g), beides nach den Brühgängen mit Türchen 4 und 7 (Befunde vom 07.12.). Beides ist noch nicht durch einen Brühgang bestätigt. Nächster Schritt: Ergebnis des Testbrühgangs mit Türchen 6 (16 g, 6.8) eintragen und daran Faktor und Zuschlag prüfen. Stopppunkt ist das trockene Kaffeebett. Offen: Entscheidung zur Postanschrift im Impressum.

## Stand

Version 1 ist am 01.12.2026 als GitHub Page veröffentlicht, hervorgegangen aus einem privaten Prototyp. Mit dem Faktor 3,3 lief der Kaffee an der eigenen Mühle zu schnell durch, vom 04.12. bis 07.12.2026 galt der Faktor 2,9. Auch damit liefen zwei Kaffees zu schnell oder am unteren Rand des Zielfensters, seit 07.12.2026 gilt 2,6. Die Bestätigung durch einen Brühgang mit dem neuen Wert steht aus.

Seit 06.12.2026: Die eigene Kaffeemenge steht im Hauptformular und ändert den Mahlgrad über den Mengen-Zuschlag. Der Seitenblock heißt „Rezept und Aufguss“ und zeigt Wassermenge und Aufguss-Plan für die eigene Menge. Die Menge wird nicht gespeichert. Seit 07.12.2026 beträgt der Zuschlag 1 Klick je 1,5 g Abweichung von der Rezeptmenge.

## Befunde

- 04.12.2026, drei Messpunkte, alle ohne Korrektur gebrüht: Red Clix 48 ergibt 79 Klicks, 47 ergibt 78, 46 ergibt 76. Geschmack gut. Die notierte Durchlaufzeit von grob 2:50 bis 3:00 war bis zum letzten Tropfen gestoppt, also zu spät. Real vermutlich 20 bis 30 Sekunden kürzer, damit am unteren Rand des Zielfensters oder knapp darunter. Die Punkte liegen nur 3 Klicks auseinander, sie sagen noch nichts über die Steigung des Faktors 3,3.
- 04.12.2026, Türchen 4: Red Clix 50 ergibt 83 Klicks, ohne Korrektur gebrüht, Rezept 16 g auf 270 g (1 zu 17). 2:15 Minuten, bis zum Abreißen des Strahls gestoppt, 15 Sekunden unter dem Zielfenster. Erster Hinweis, dass der Startwert etwas zu grob liegt. Ein einzelner sauber gestoppter Messpunkt, keine Grundlage für eine Änderung am Rechenweg.
- 04.12.2026: Nullpunkt der Mühle geprüft, kalibriert. Anleitung und Kalibrierung in `docs/k-ultra-anleitung.md`.
- 04.12.2026, Türchen 1 erneut: Red Clix 47 ergibt 78 Klicks, ohne Korrektur gebrüht, Rezept 16 g auf 240 g (1 zu 15). 2:15 Minuten, bis zum Abreißen des Strahls gestoppt, 15 Sekunden unter dem Zielfenster. Gerät und Aufguss-Schema wie im 19grams-Rezept. Zweiter sauberer Messpunkt, gleiche Richtung wie Türchen 4.
- 04.12.2026, Entscheidung Martin: Faktor von 3,3 auf 2,9. Eichziel ist die Fenstermitte, 2:45 bis 2:50. Aus den zwei sauberen Punkten geschätzt bringt ein Klick grob 2,4 bis 3,4 Sekunden, für das Ziel braucht es 6 bis 12 Klicks feiner (Faktor 2,8 bis 3,1). Mit 2,9 ergibt Red Clix 47 jetzt 68 Klicks, Red Clix 50 ergibt 73. Schätzung aus zwei verschiedenen Kaffees, noch nicht durch einen Brühgang bestätigt.
- 06.12.2026, Türchenseite 6 (ein Seitenaufruf im Browser, nichts gespeichert, Auswahl zurückgestellt), auch als Grundlage für die spätere Mail an 19grams:
  - Menge dort 10 bis 30 g in 1-g-Schritten.
  - Der Mahlgrad-Startwert ändert sich mit der Menge nicht (Red Clix 52 bei 10, 16 und 30 g). Es gibt nur den allgemeinen Rat, bei mehr Kaffee eine Spur gröber und bei weniger eine Spur feiner zu mahlen. Ein Zuschlag im Konverter zählt also nichts doppelt.
  - Aufguss: zuerst die doppelte Kaffeemenge, bei 0:45 auf 150/255 der Wassermenge, bei 1:15 auf die Endmenge, alles auf 5 g gerundet. Zeiten und Brühzeit bleiben bei jeder Menge gleich.
  - Mühlenliste: 31 Mühlen mit Startwert, 24 ohne. Die K-Ultra steht nicht namentlich drin, es gibt nur „1Zpresso (anderes Modell)“ ohne Startwert. Mit Startwert: X-Pro, X-Ultra, ZP6 Special.
- 06.12.2026, Türchen 6, Messpunkt große Menge: Red Clix 52, Konverter 7.5, gemahlen auf 7.7 (2 Klicks gröber), 35 g Kaffee auf rund 560 g Wasser, keine gespeicherte Korrektur. 3:30 bis 3:40 Minuten, bis zum Abreißen des Strahls gestoppt, 15 bis 25 Sekunden über dem Zielfenster. 2 Klicks reichen bei 35 g also nicht.
- 06.12.2026, Entscheidung Martin: Mengen-Zuschlag linear, symmetrisch gerundet, in beide Richtungen, in die große Zahl eingerechnet und ausgewiesen. Aufguss fest nach dem Grundschema. Zuerst war 1 K-Ultra-Klick je 6 g Abweichung von der Rezeptmenge beschlossen (35 g gleich +3), durch den Messpunkt oben widerlegt. Der Vorschlag 1 Klick je 2,5 g (35 g gleich +8) ist als zu stark verworfen. Festgelegt ist vorläufig 1 Klick je 3 g (35 g gleich +6). Annahme: Ein Klick bringt bei 35 g rund 5 bis 7 Sekunden (bei 16 g geschätzt 2,4 bis 3,4). Erwartung mit +6: rund 3:02 bis 3:20, also am oberen Rand des Fensters.
- 07.12.2026, Türchen 7 (Red Clix 50), zwei Brühgänge mit demselben Kaffee, je 16 g, Güsse durchgehend mit rund 4 g/s (zweiter Guss von 0:45 bis 1:15, keine Pause):
  - 73 Klicks (Konverterwert mit Faktor 2,9, ohne Korrektur): Strahl geht bei 2:00 in schnelles Tropfen über, Kaffeebett trocken bei 2:12. Zu schnell, saurer als der zweite Brühgang.
  - 64 Klicks (9 feiner): Kaffeebett trocken bei 2:39. Geschmack besser, weniger sauer. Wassermenge 264 g statt der 255 g im Rezept, das verlängert die Zeit geschätzt um 2 bis 4 Sekunden.
  - Erste Steigung am selben Kaffee: 27 Sekunden für 9 Klicks, rund 3 Sekunden je Klick. Das stützt die Schätzung vom 04.12. (2,4 bis 3,4).
  - Quervergleich: Türchen 4 lief mit 83 Klicks 2:15 (Abreißen des Strahls), Türchen 7 mit 73 Klicks 2:00. Der Kaffee selbst verschiebt die Zeit also stärker als 10 Klicks.
  - Nicht notiert: Zeitpunkt „Endmenge erreicht“.
- 07.12.2026, Türchen 4 erneut: Red Clix 50, Konverterwert 7.3 mit Faktor 2,9, ohne Korrektur, 16 g auf 270 g. 2:36 Minuten, im Zielfenster, unteres Drittel. Erwartet waren rund 2:55 bis zum trockenen Kaffeebett. Geschmack: vielleicht noch minimal zu sauer. Stopppunkt nicht bestätigt (Annahme: trockenes Kaffeebett). Gegenüber dem 04.12. (83 Klicks, 2:15 bis zum Abreißen des Strahls) sind das je nach Stopppunkt nur 1 bis 2 Sekunden je Klick, deutlich weniger als bei Türchen 7. Die Steigung hängt also vom Kaffee ab.
- 07.12.2026, Entscheidung Martin: Faktor von 2,9 auf 2,6, Mengen-Zuschlag von 1 Klick je 3 g auf 1 Klick je 1,5 g, beides zusammen. Grundlage Faktor: Türchen 7 passt bei etwa 6.2 bis 6.4 (entspricht rund 2,5), Türchen 4 bei etwa 7.0 (rund 2,8), mit 2,6 ergibt Red Clix 50 jetzt 6.5. Erwartung: Türchen 7 etwa 2:36, Türchen 4 etwa 2:45 bis 3:00. Grundlage Zuschlag: Die Basis für große Mengen liegt mit 2,6 rund 7 Klicks feiner, mit +13 statt +6 bleibt Türchen 6 bei 35 g beim bisherigen Zielwert 8.1 (Basis 6.8). Der Zuschlag stützt sich weiter auf den einen Brühgang vom 06.12. Entschieden vor dem Testbrühgang mit Türchen 6.
- 07.12.2026, Messregel: Stopppunkt ist ab jetzt das trockene Kaffeebett, weil eindeutiger. Es kam in der einen Beobachtung 12 Sekunden nach dem Übergang des Strahls in Tropfen (2:00 zu 2:12). Beim Vergleich mit älteren Messpunkten berücksichtigen. Zusätzlich notieren, wann die Endmenge erreicht ist: Die Spanne von dort bis zum trockenen Kaffeebett hängt als einziger Teil der Brühzeit vom Mahlgrad ab.

## Offen

- Türchen 7: nächster Brühgang mit 6.2 (62 Klicks), 16 g, sonst alles gleich. Erwartung rund 2:45 bis zum trockenen Kaffeebett.
- Testbrühgang Faktor 2,6: Türchen 6, Red Clix 52, 16 g auf 255 g, Mühle auf 6.8, ohne Korrektur. Notieren: Endmenge erreicht, Kaffeebett trocken, Geschmack, tatsächliche Wassermenge. Im Fenster und weder sauer noch bitter stützt 2,6, unter 2:30 oder sauer heißt noch zu grob, über 3:15 oder bitter heißt zu fein. Ersatz: Türchen 4 mit 6.5.
- Mengen-Zuschlag prüfen: Das Ergebnis mit 16 g und der Brühgang mit 35 g vom 06.12. sind derselbe Kaffee. Daraus den Zuschlag nachrechnen, dann ein Brühgang mit 35 g und dem neuen Wert 8.1.
- Zwischenmengen von 20 bis 30 g sind ungeprüft.
- Den Faktor 2,6 mit zwei bis drei sauber gestoppten Brühgängen bestätigen (bis zum trockenen Kaffeebett). Ziel ist das Zielfenster, Geschmack zählt mit.
- Weitere Messpunkte bei deutlich anderen Tageswerten sammeln (Durchlaufzeit und tatsächliche Einstellung), etwa unter Red Clix 44 oder über 52.
- Idee für später: Öffnung zum allgemeinen Umrechner Comandante nach K-Ultra, unabhängig vom Adventskalender.

## Regel

Rechenweg und Faktor (seit 07.12.2026: 2,6) sowie der Mengen-Zuschlag (seit 07.12.2026 vorläufig: 1 Klick je 1,5 g Abweichung von der Rezeptmenge) werden nur nach ausdrücklicher Entscheidung von Martin geändert.
