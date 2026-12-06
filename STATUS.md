# Status

**Wiedereinstieg (06.12.2026):** Kaffeemenge bis 35 g mit Mengen-Zuschlag und Aufguss-Plan ist lokal gebaut. Der Zuschlag steht vorläufig auf 1 Klick je 3 g Abweichung von der Rezeptmenge (35 g gleich +6). Am 07.12. zuerst einen Brühgang mit 16 g ohne Korrektur bis zum Abreißen des Strahls stoppen, danach den Zuschlag neu rechnen. Push erst nach Martins Ja, er geht sofort live. Offen: Entscheidung zur Postanschrift im Impressum.

## Stand

Version 1 ist am 01.12.2026 als GitHub Page veröffentlicht, hervorgegangen aus einem privaten Prototyp. Mit dem Faktor 3,3 lief der Kaffee an der eigenen Mühle zu schnell durch, seit 04.12.2026 gilt der Faktor 2,9. Die Bestätigung durch einen Brühgang mit dem neuen Wert steht aus.

Seit 06.12.2026 (lokal, noch nicht veröffentlicht): Die eigene Kaffeemenge steht im Hauptformular und ändert den Mahlgrad über den Mengen-Zuschlag. Der Seitenblock heißt „Rezept und Aufguss“ und zeigt Wassermenge und Aufguss-Plan für die eigene Menge. Die Menge wird nicht gespeichert.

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

## Offen

- 07.12.2026: Brühgang mit 16 g ohne Korrektur, bis zum Abreißen des Strahls gestoppt. Danach den Mengen-Zuschlag neu rechnen.
- Zwischenmengen von 20 bis 30 g sind ungeprüft.
- Den Faktor 2,9 mit zwei bis drei sauber gestoppten Brühgängen bestätigen (bis zum Abreißen des Strahls, nicht bis zum letzten Tropfen). Ziel ist die Fenstermitte.
- Weitere Messpunkte bei deutlich anderen Tageswerten sammeln (Durchlaufzeit und tatsächliche Einstellung), etwa unter Red Clix 44 oder über 52.
- Idee für später: Öffnung zum allgemeinen Umrechner Comandante nach K-Ultra, unabhängig vom Adventskalender.

## Regel

Rechenweg und Faktor (seit 04.12.2026: 2,9) sowie der Mengen-Zuschlag (seit 06.12.2026 vorläufig: 1 Klick je 3 g Abweichung von der Rezeptmenge) werden nur nach ausdrücklicher Entscheidung von Martin geändert.
