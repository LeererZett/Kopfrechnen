# Kopfrechnen-Generator

Programm von R. Zimmermann, erstellt mit Unterstützung von KI. Die Aufgaben werden automatisch erzeugt. Lizenz: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de).

Dieses Projekt generiert dynamische Arbeitsblätter (inklusive Lösungsblätter) für das Kopfrechnen. 

## Aufgabenverteilung Klasse 5 (45 Aufgaben)
* **18x** Kleines Einmaleins - Multiplikation (Fokus auf Faktoren 3 bis 9)
* **10x** Kleines Einmaleins - Division (Fokus auf Teiler 3 bis 9)
* **5x** Zehner-Einmaleins - Multiplikation (Faktoren 3 bis 9 mit 20 bis 90)
* **4x** Zehner-Einmaleins - Division 
* **3x** Addition bis 100
* **3x** Subtraktion bis 100
* **1x** Addition bis 1000 (vereinfacht, an Zehnern orientiert)
* **1x** Subtraktion bis 1000 (vereinfacht, an Zehnern orientiert)

## Aufgabenverteilung Klasse 6 (60 Aufgaben)
* **2x** Quadratzahlen (1 bis 20)
* **21x** Kleines Einmaleins - Multiplikation (Fokus auf Faktoren 3 bis 9)
* **6x** Zehner-Einmaleins - Multiplikation (Faktoren 3 bis 9 mit 20 bis 90)
* **10x** Kleines Einmaleins - Division (Fokus auf Teiler 3 bis 9)
* **7x** Zehner-Einmaleins - Division 
* **4x** Addition bis 100
* **4x** Subtraktion bis 100
* **3x** Addition bis 1000 (vereinfacht, an Zehnern orientiert)
* **3x** Subtraktion bis 1000 (vereinfacht, an Zehnern orientiert)

## Aufgabenverteilung Klasse 7 Hauptschule (45 Aufgaben)
* **20x** Kleines Einmaleins - Multiplikation
* **10x** Kleines Einmaleins - Division
* **5x** Addition bis 1000 (vereinfacht)
* **5x** Subtraktion bis 1000 (vereinfacht)
* **5x** Zehner-Einmaleins - Multiplikation (Faktoren 3 bis 9 mit Nullen, 20 bis 90)

## Aufgabenverteilung Klasse 9 (60 Aufgaben, überarbeitet 2026-11-29)
Regler **„Anteil schwerer Aufgaben“** (Standard 40 %): Jede Aufgabenart hat eine leichte und eine schwere Form, viele davon mit Kommazahlen.
* **4x** Quadrat & Wurzel 1 bis 20 und 25 (schwer: 13 bis 20 und 25)
* **4x** Quadrat & Wurzel mit Komma oder Nullen, z. B. 0,7², √2500, 150² (schwer auch √0,0049, 0,17²)
* **6x** Terme zusammenfassen (höchstens 3 Glieder, im Ergebnis höchstens 2; schwer: zwei Variablen, Kommazahlen, x²)
* **6x** Ausmultiplizieren, z. B. 3(x + 4) = 3x + 12 (schwer: −3(2x − 7), x(x + 5) = x² + 5x, a(b + 3) = ab + 3a, 0,5(4x + 6))
* **4x** Terme mal / geteilt, z. B. 4 · 3x, 18x : 3 (schwer: −7b · 5b = −35b², 0,9x · 4; kein Geteilt mit Hochzahl)
* **6x** Wert eines Terms, geschrieben als „x = −3 | 2x + 7 =“ (senkrechter Strich statt Doppelpunkt; schwer: x² − 3x, Kommazahlen, 4(x − 3))
* **8x** Rationale Zahlen + und −, ganze Zahlen und Kommazahlen (leicht: −12 + 7, 3,7 + 4,6; schwer: 2,8 + 0,75, 10 − 3,45, −8 + 5 − 9)
* **8x** Rationale Zahlen · und :, ganze Zahlen und Kommazahlen (leicht: −7 · 8, −56 : 7, 0,7 · 8, 4,8 : 6; schwer: 1,2 · 0,3, 11er-/12er-Reihe, 0,25 · 16). Geteilt wird nur durch ganze Zahlen, nie durch Kommazahlen wie 0,2, und nie eine Zahl zwischen 0 und 1 wie 0,56 : 7 (schwer stattdessen 2,45 : 7). Keine Ketten wie 5 · (−6) · (−6).
* **4x** Mal/geteilt durch 10 und 100 (kein mal 0,1 oder 0,01; geteilt nur Zahlen ab 1)
* **2x** Einmaleins bis zur 12er-Reihe (schwer: 11er- und 12er-Reihe, 70 · 80, 120 · 7)
* **je 2x** Einheiten umrechnen: Länge, Masse, Fläche, Volumen. Immer nur in die nächstgrößere oder nächstkleinere Einheit, ohne Ar (a). Bei Volumen wird nicht zwischen Kubik und Liter gewechselt (nur mm³–cm³–dm³–m³ und ml–l).

Ausklammern ist zurzeit nicht als Regler eingebaut (Baustein `genAusklammern` steht noch im Code).

Gibt es für eine Aufgabenart nicht genug verschiedene Aufgaben, zeigt das Programm einen Hinweis. Lange Aufgaben werden automatisch etwas kleiner gesetzt, damit Platz zum Schreiben bleibt.

## Übung oder Leistungskontrolle
Oben schaltest du zwischen **Übung** und **Leistungskontrolle (mit Note)** um. Oben links trägt der Schüler Name, Klasse und Datum ein, oben rechts die Lehrkraft: bei der Übung „Richtig: ___ / Anzahl“, bei der Leistungskontrolle „Punkte: ___ / Anzahl“, ein größeres Feld für die Note (Platz für Note und Kürzel der Lehrkraft). Die Aufgaben bleiben beim Umschalten gleich.

## Lizenz
Kopfrechen-Generator · Programm: R. Zimmermann, erstellt mit Unterstützung von KI · Aufgaben werden automatisch erzeugt · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de) (Namensnennung, nicht kommerziell, Weitergabe unter gleichen Bedingungen). Der Hinweis steht nur auf dem Lösungsblatt, nicht auf dem Schülerblatt.
