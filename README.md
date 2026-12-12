# mahlgrad-konverter

Der K-Ultra Mahlgrad-Konverter rechnet die Mahlgrad-Startwerte des Filter-Adventskalenders 2026 der Rösterei 19grams in die Einstellung der Handmühle 1Zpresso K-Ultra um.

Live-Version: <https://mgkurz.github.io/mahlgrad-konverter/>

## Was es tut

- Du wählst ein Türchen. Für Türchen mit hinterlegter Vorgabe setzt die Seite Red-Clix-Wert, Kaffee- und Wassermenge und das Ziel bei 0:45. Im Dezember 2026 ist beim Öffnen das heutige Türchen gewählt, wenn es dafür eine Vorgabe gibt. Änderst du Mühle, Wert oder Rezept von Hand, springt die Auswahl auf „Eigene Werte“. Die eigene Kaffeemenge lässt die Auswahl stehen.
- Ohne Vorgabe tippst du den Wert deiner Referenzmühle von der 19grams-Türchenseite ein. Unterstützt sind Comandante mit Red Clix (empfohlen), Comandante C40 MK4, Varia VS3 Gen 2, Baratza Encore ESP und Hario Mini-Slim+.
- Die Seite zeigt die K-Ultra-Einstellung in der Schreibweise Zahl.Klick. Beispiel: 7.8 heißt Ring auf 7 plus 8 Klicks, 100 Klicks je Umdrehung. Dazu gibt es einen Streubereich.
- Passt der eingetippte Wert nicht zur gewählten Mühle, aber zu einer anderen (etwa 24 bei Red Clix statt bei der C40), bietet die Seite das Umstellen an und schwächt das Ergebnis solange ab.
- Du wählst deine Kaffeemenge (Schritt 1 g, Tasten von 10 bis 35 g, Schnelltasten 16, 19 und 34 g). Weicht sie von der Rezeptmenge ab, rechnet die Seite einen Mengen-Zuschlag in den Mahlgrad ein und weist ihn aus. Die Menge wird nicht gespeichert, jeder Besuch startet bei der Rezeptmenge.
- Nach dem Brühen trägst du eine persönliche Korrektur in Klicks ein. Zielzeit für die Durchlaufzeit: 2:30 bis 3:15 Minuten. Die Korrektur gilt für alle Mengen, geeicht wird am besten mit der Rezeptmenge.
- Der Block „Rezept und Aufguss“ nimmt Kaffee- und Wassermenge aus dem Tagesrezept (voreingestellt das Grundrezept des Kalenders, 16 g auf 255 g) und liefert für deine Menge die Wassermenge und einen Aufguss-Plan mit drei Schritten nach dem Grundschema des Kalenders.
- Im Dezember 2026 steht im Kopf ein Link zur Türchenseite des gewählten Türchens, sonst des heutigen, bei 19grams. Die Seite ruft dort nichts ab, der Link wird erst beim Anklicken geöffnet.
- Nur Filter, kein Espresso.

## Rechenweg

19grams leitet alle Mühlenwerte aus einer Tageszahl ab. Der Konverter rechnet aus dem eingegebenen Wert auf den Comandante-Wert zurück und multipliziert mit dem Faktor 2,6 K-Ultra-Klicks je Comandante-Klick. Solche Umrechnungen streuen um etwa 5 Klicks, deshalb zeigt die Seite einen Bereich. Herstellerangaben in Mikrometern taugen nicht zur Umrechnung, weil die Hersteller Unterschiedliches messen.

```
Tageszahl = 7 + (Wert − Anker) / Faktor
Comandante = 24 + 0,5 × (Tageszahl − 7)
K-Ultra-Klicks = round(2,6 × Comandante)
```

Dazu kommen der Mengen-Zuschlag und die persönliche Korrektur. Der Zuschlag ist 1 K-Ultra-Klick je 1,5 g Abweichung von der Rezeptmenge, symmetrisch gerundet (Hälften weg von null). Bei 16 g im Rezept: 10 g ergeben −4, 11 bis 12 g −3, 13 g −2, 14 bis 15 g −1, 16 g 0, 17 bis 18 g +1, 19 g +2, 20 bis 21 g +3, 22 g +4, 23 bis 24 g +5, 25 g +6, 26 bis 27 g +7, 28 g +8, 29 bis 30 g +9, 31 g +10, 32 bis 33 g +11, 34 g +12, 35 g +13.

```
Zuschlag = round((meine Menge − Rezeptmenge) / 3)
Einstellung = K-Ultra-Klicks + Zuschlag + Korrektur
```

Der Aufguss-Plan folgt dem Grundschema des Kalenders, alle Wassermengen auf 5 g gerundet:

```
Endmenge  = meine Menge × Wasser / Kaffee (laut Rezept)
0:00  doppelte Kaffeemenge aufgießen
0:45  auffüllen bis meine Menge × 150 / 16 (150 g je 16 g Kaffee, unabhängig von der Wassermenge)
1:15  auffüllen bis Endmenge
```

Die Rechenfunktionen stehen in `index.html` gebündelt zwischen den Markern `REIN-START` und `REIN-ENDE`.

## Türchen-Vorgaben

Die Vorgaben stehen in der Tabelle `TUERCHEN` im Rein-Bereich von `index.html`: je Türchen Red-Clix-Startwert, Kaffee- und Wassermenge und das Ziel bei 0:45 (`mitte`, `null` heißt unbekannt, dann gilt das Grundschema von 150 g je 16 g Kaffee). Martin überträgt die Zahlen von Hand von der Türchenseite, meist am selben Tag, Claude trägt sie ein, committet und pusht. Format im Chat: „T13: RC 48, 16/255, 150“. Es gibt keinen automatischen Abruf bei 19grams: Die Seite drosselt, ein Abruf aus dem Browser würde die IP-Adresse an 19grams übertragen, und das Auslesen bräche beim nächsten Umbau der Türchenseite. Übernommen werden nur Zahlen, keine Texte.

## Herkunft der Werte

Die Mühlenparameter (Anker und Faktor je Mühle) sind aus den Startwerten abgeleitet, die 19grams im Filter-Adventskalender 2026 öffentlich nennt. Der Ausgangswert 3,3 stammt aus dem Vergleich frei zugänglicher Praxistabellen (Barista Guide, Honest Coffee Guide, Coffee Chronicler, Homegrounds). Nach eigenen Messungen an einer K-Ultra ist der Faktor am 04.12.2026 auf 2,9 und am 07.12.2026 auf 2,6 gesenkt. Am 11.12.2026 ist er auf 2,7 angehoben, am 12.12.2026 wieder auf 2,6 gesenkt.

Der Mengen-Zuschlag ist ein vorläufiger eigener Erfahrungswert vom 06.12.2026, gestützt auf einen einzelnen Brühgang: Türchen 6, Red Clix 52, mit 35 g Kaffee auf rund 560 g Wasser nur 2 Klicks gröber als der Startwert gemahlen. Bis zum Abreißen des Strahls dauerte es 3:30 bis 3:40 Minuten, 15 bis 25 Sekunden über dem Zielfenster. Die zuerst angesetzte Regel von 1 Klick je 6 g (bei 35 g also +3) reicht damit nicht. Danach galt 1 Klick je 3 g (bei 35 g +6). Seit 07.12.2026 gilt 1 Klick je 1,5 g (bei 35 g +13): Der Faktor war auf 2,6 gesenkt, die Startwerte lagen rund 7 Klicks feiner, und der stärkere Zuschlag hielt den Wert für 35 g gleich (8.1 bei Red Clix 52). Mit dem Faktor 2,7 (11.12. bis 12.12.2026) ergab Red Clix 52 bei 35 g den Wert 8.3, seit 12.12.2026 wieder 8.1. Ein Brühgang mit 35 g steht aus. Mengen zwischen 20 und 30 g sind ungeprüft. Auf der Türchenseite ändert sich der Mahlgrad-Startwert mit der Menge nicht, 19grams rät nur allgemein zu einer Spur gröber bei mehr und einer Spur feiner bei weniger Kaffee. Der Zuschlag zählt also nichts doppelt. Zeiten und Aufteilung des Aufguss-Plans sind Eckwerte des Grundrezepts, an Türchen 6 geprüft.

Das alles sind Erfahrungswerte, keine Herstellerangaben. Der Wert ist ein Startpunkt, kein Gesetz. Wer die eigene Mühle kennt, korrigiert nach dem ersten Brühen.

An einer K-Ultra geprüft (Dezember 2026): Mit dem Faktor 3,3 lag die Brühzeit bei Red Clix 47 und 50 ohne Korrektur jeweils bei 2:15 Minuten, also unter dem Zielfenster. Mit 2,9 liefen zwei Kaffees mit Red Clix 50 in 2:12 und 2:36 Minuten durch, einer unter dem Fenster, einer im unteren Drittel, beide eher sauer. Der Faktor wurde deshalb auf 2,6 gesenkt. Am 11.12.2026 liefen mit einem Kaffee (Red Clix 46) 61 und 65 Klicks in 2:35 und 2:46 Minuten durch, im Zielfenster, der Startwert von 19grams mit 74 Klicks in 2:10. Vom 11.12. bis 12.12.2026 galt 2,7. Ein Kaffee mit Red Clix 47 und dem Rezept 16 g auf 240 g lief mit 63 Klicks zweimal unter dem Fenster durch (2:28 und 2:15), seit 12.12.2026 gilt deshalb wieder 2,6. Grundlage sind eine Mühle und wenige Messpunkte, andere Bereiche der Skala sind nicht geprüft.

## Technik und Datenschutz

- Eine einzige `index.html`, kein Build-Schritt, kein Backend.
- Kein Tracking, keine externen Ressourcen zur Laufzeit. Die Schrift liegt lokal in `fonts/`.
- Mühle, Wert und Korrektur liegen nur im localStorage des eigenen Browsers, also je Gerät. Nichts verlässt das Gerät. Die Kaffeemenge wird nicht gespeichert.
- Hell und dunkel nach Systemeinstellung.
- Lokal ansehen: `python3 -m http.server` im Projektordner, dann `http://localhost:8000` öffnen.

## Veröffentlichung

GitHub Pages aus dem Branch `main`. Ein Push geht direkt live.

## Lizenz

Quelltext und Texte stehen unter der MIT-Lizenz, siehe [`LICENSE`](LICENSE). © 2026 Martin Kurz.

Nicht von der MIT-Lizenz erfasst:

- Die Schrift IBM Plex (Sans und Mono) von IBM steht unter der SIL Open Font License 1.1. Die Dateien liegen als unveränderte Originale vor, der Lizenztext steht in `fonts/LICENSE.txt`.
- Marken- und Produktnamen Dritter (19grams, 1Zpresso, K-Ultra, Comandante, Red Clix, Varia, Baratza, Hario) gehören ihren Inhabern und werden nur beschreibend genannt.
- Die Inhalte der verlinkten Türchenseiten (Rezepte, Texte, Bilder) gehören 19grams. Der Konverter setzt nur einen Link auf die Seite des Tages und übernimmt keine Texte und Bilder. Übernommen sind nur Eckwerte des Grundrezepts als Voreinstellung (Mengen, Zeiten, Aufteilung der Aufgüsse), in eigenen Worten wiedergegeben. Das Adressmuster ist beobachtet, keine Zusage von 19grams.

Dies ist ein privates Projekt ohne Verbindung zu diesen Unternehmen.
