# mahlgrad-konverter

Der K-Ultra Mahlgrad-Konverter rechnet die Mahlgrad-Startwerte des Filter-Adventskalenders 2026 der Rösterei 19grams in die Einstellung der Handmühle 1Zpresso K-Ultra um.

Live-Version: <https://mgkurz.github.io/mahlgrad-konverter/>

## Was es tut

- Du tippst den Wert deiner Referenzmühle von der 19grams-Türchenseite ein. Unterstützt sind Comandante mit Red Clix (empfohlen), Comandante C40 MK4, Varia VS3 Gen 2, Baratza Encore ESP und Hario Mini-Slim+.
- Die Seite zeigt die K-Ultra-Einstellung in der Schreibweise Zahl.Klick. Beispiel: 7.8 heißt Ring auf 7 plus 8 Klicks, 100 Klicks je Umdrehung. Dazu gibt es einen Streubereich.
- Passt der eingetippte Wert nicht zur gewählten Mühle, aber zu einer anderen (etwa 24 bei Red Clix statt bei der C40), bietet die Seite das Umstellen an und schwächt das Ergebnis solange ab.
- Nach dem Brühen trägst du eine persönliche Korrektur in Klicks ein. Zielzeit für die Durchlaufzeit: 2:30 bis 3:15 Minuten.
- Ein kleiner Dosis-Rechner liefert die passende Wassermenge, voreingestellt ist das Grundrezept des Kalenders (16 g auf 255 g).
- Im Dezember 2026 steht im Kopf ein Link zur Türchenseite des Tages bei 19grams. Die Seite ruft dort nichts ab, der Link wird erst beim Anklicken geöffnet.
- Nur Filter, kein Espresso.

## Rechenweg

19grams leitet alle Mühlenwerte aus einer Tageszahl ab. Der Konverter rechnet aus dem eingegebenen Wert auf den Comandante-Wert zurück und multipliziert mit dem Faktor 2,9 K-Ultra-Klicks je Comandante-Klick. Solche Umrechnungen streuen um etwa 5 Klicks, deshalb zeigt die Seite einen Bereich. Herstellerangaben in Mikrometern taugen nicht zur Umrechnung, weil die Hersteller Unterschiedliches messen.

```
Tageszahl = 7 + (Wert − Anker) / Faktor
Comandante = 24 + 0,5 × (Tageszahl − 7)
K-Ultra-Klicks = round(2,9 × Comandante)
```

Die Rechenfunktionen stehen in `index.html` gebündelt zwischen den Markern `REIN-START` und `REIN-ENDE`.

## Herkunft der Werte

Die Mühlenparameter (Anker und Faktor je Mühle) sind aus den Startwerten abgeleitet, die 19grams im Filter-Adventskalender 2026 öffentlich nennt. Der Ausgangswert 3,3 stammt aus dem Vergleich frei zugänglicher Praxistabellen (Barista Guide, Honest Coffee Guide, Coffee Chronicler, Homegrounds). Nach eigenen Messungen an einer K-Ultra ist der Faktor am 04.12.2026 auf 2,9 gesenkt.

Beides sind Erfahrungswerte, keine Herstellerangaben. Der Wert ist ein Startpunkt, kein Gesetz. Wer die eigene Mühle kennt, korrigiert nach dem ersten Brühen.

An einer K-Ultra geprüft (Dezember 2026): Mit dem Faktor 3,3 lag die Brühzeit bei Red Clix 47 und 50 ohne Korrektur jeweils bei 2:15 Minuten, also unter dem Zielfenster. Der Faktor ist deshalb auf 2,9 gesenkt. Die Bestätigung mit dem neuen Wert steht noch aus. Grundlage sind eine Mühle und zwei Messpunkte, andere Bereiche der Skala sind nicht geprüft.

## Technik und Datenschutz

- Eine einzige `index.html`, kein Build-Schritt, kein Backend.
- Kein Tracking, keine externen Ressourcen zur Laufzeit. Die Schrift liegt lokal in `fonts/`.
- Mühle, Wert und Korrektur liegen nur im localStorage des eigenen Browsers, also je Gerät. Nichts verlässt das Gerät.
- Hell und dunkel nach Systemeinstellung.
- Lokal ansehen: `python3 -m http.server` im Projektordner, dann `http://localhost:8000` öffnen.

## Veröffentlichung

GitHub Pages aus dem Branch `main`. Ein Push geht direkt live.

## Lizenz

Quelltext und Texte stehen unter der MIT-Lizenz, siehe [`LICENSE`](LICENSE). © 2026 Martin Kurz.

Nicht von der MIT-Lizenz erfasst:

- Die Schrift IBM Plex (Sans und Mono) von IBM steht unter der SIL Open Font License 1.1. Die Dateien liegen als unveränderte Originale vor, der Lizenztext steht in `fonts/LICENSE.txt`.
- Marken- und Produktnamen Dritter (19grams, 1Zpresso, K-Ultra, Comandante, Red Clix, Varia, Baratza, Hario) gehören ihren Inhabern und werden nur beschreibend genannt.
- Die Inhalte der verlinkten Türchenseiten (Rezepte, Texte, Bilder) gehören 19grams. Der Konverter setzt nur einen Link auf die Seite des Tages und übernimmt nichts davon. Das Adressmuster ist beobachtet, keine Zusage von 19grams.

Dies ist ein privates Projekt ohne Verbindung zu diesen Unternehmen.
