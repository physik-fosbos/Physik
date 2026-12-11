# Messwert-Plotter

Auswertungswerkzeug für Messreihen im Physikunterricht (FOS/BOS). Eine einzige HTML-Datei, die ohne Installation und ohne Internetverbindung im Browser läuft (Windows, macOS, iPad, Android).

## Funktionen

- **Daten laden:** gespeicherte Auswertungen (.json), CSV-Dateien (Komma, Semikolon, Tabulator; Dezimalpunkt oder -komma), Excel-Dateien (.xls, .xlsx; erstes Arbeitsblatt), ZIP-Exporte aus PhyPhox
- **Daten von Hand eingeben:** Tabellen-Eingabe mit Kopfzeile wie `t (s)`, Enter springt in die nächste Zeile; Zellen aus Excel lassen sich einfügen
- **Beispieldaten nach Schwierigkeit:**
  - Einstieg: Temperatur in der Atmosphäre (Gerade mit Fit-Bereich; Normatmosphäre ISO 2533), Aufzugfahrt (a(t), Glättung, Flächen; PhyPhox-Messung, offsetkorrigiert)
  - Mittel: Kreisbewegung (a über ω²; PhyPhox-Messung), Gesetz von Boyle-Mariotte (Originaldaten Robert Boyle 1662, Tabelle nach C. Giunta, Le Moyne College), Luftdruck in der Atmosphäre (Exponentialfunktion; Normatmosphäre ISO 2533)
  - Fortgeschritten: Drittes Keplersches Gesetz (Bahndaten der Planeten und Jupitermonde, NASA NSSDCA und NASA/JPL)
- **Zehnerpotenzen:** in Einheiten (z. B. `10^6 km`) werden sie bei allen berechneten Einheiten mitgeführt; sehr große oder kleine Achsenwerte werden verkürzt und die Zehnerpotenz in die Einheit der Achsenbeschriftung übernommen (z. B. *a*³ in 10²⁹ km³); sie ist je Achse auch von Hand wählbar
- **Einheiten in der Legende:** Die Gleichungen der Ausgleichskurven zeigen die Parameter mit Einheiten (z. B. *a* = 0,376 m · ω²), abschaltbar unter „Darstellung“
- **Punktbeschriftungen:** Enthält eine Tabelle eine Textspalte (z. B. Namen), werden die Messpunkte damit beschriftet; zu dicht liegende Beschriftungen werden weggelassen, unter „Anzeigen“ abschaltbar
- **Mehrere Datenreihen** in einem Diagramm, z. B. Messungen mit verschiedenen Radien
- **Achsen transformieren:** x², x³, √x, 1/x, 1/x², 1/√x, ln x, lg x, eˣ, |x|, −x oder eigene Formel
- **Beschriftung in Formel-Schreibweise** (LaTeX-ähnlich, z. B. `\omega^2`, `\frac{m}{s^2}`)
- **Achsenstil:** Achsenkreuz mit Pfeilen (Beschriftung am Achsenende) oder Rahmen, Gitternetz wahlweise mit Nebenlinien
- **Fehlerbalken (optional):** absolut, relativ oder aus einer Spalte; Fehlerfortpflanzung bei transformierten Achsen; gewichtete Anpassung mit χ²/f
- **Kurvenanpassung:** Ursprungsgerade, Gerade, Ursprungsparabel, Polynom (Grad 2–6), antiproportional, Logarithmus-, Potenz-, Exponential- und Sinusfunktion, gedämpfte Schwingung, eigene Funktion, Glättung durch gleitenden Mittelwert oder lokale Ausgleichsparabel (Savitzky-Golay; mit Ableitung als neue Messreihe, z. B. a(t) aus v(t)), glatte Verbindungskurve (kubischer Spline) durch alle Punkte – mit Erklärung der Unterschiede direkt bei der Auswahl; Parameter mit Standardunsicherheit und Einheit, R², Residuendiagramm
- **Von Hand und Vergleich:** Gerade oder Ursprungsgerade von Hand mit ziehbaren Markierungen und anschließendem Vergleich mit der berechneten Geraden (Abweichung der Steigung in Prozent); Grenzgeraden (steilste und flachste Gerade durch alle Fehlerbalken, Steigung als Mittelwert ± halbe Differenz); Theoriekurve mit festen Werten (z. B. `r*x` mit `r = 0,376 m`) und Abweichung der Messwerte
- **Steigung und Fläche:** Tangentensteigung an einer Stelle mit Steigungsdreieck (Ecken ziehbar, rasten auf dem Gitter ein), mittlere Steigung (Sekante mit Steigungsdreieck) und Fläche unter dem Graphen – für Messwerte oder Ausgleichskurven, mit automatisch vereinfachten Einheiten und Hinweis auf die physikalische Bedeutung (z. B. Fläche unter v(t) → Weg)
- **Alles zurücksetzen:** leert Diagramm, Datenreihen und Auswertungen
- **Export:** Diagramm als PNG, dargestellte Werte als CSV, Ergebnisse als Text, Druckansicht A4 (Diagramm, Ergebnisse, Messwerttabelle mit Überschrift und Namen; drucken, als PDF oder als HTML-Datei speichern)
- **Auswertung speichern und laden:** der komplette Stand (Messwerte, Achsen, Kurven, Steigungen, Flächen) als .json-Datei, z. B. für vorbereitete Aufgaben

## Bedienung

- **Kopfleiste:** Daten (Datei öffnen, Werte eingeben, weitere Reihe, gespeicherte Auswertung laden), Beispiele, Export (PNG, CSV, Ergebnisse kopieren, Druckansicht, Auswertung speichern), Anleitung, Zurücksetzen
- **Werkzeugleiste am Diagramm:** Zoomen, Fit-Bereich, Punkte an/aus, Steigung/Fläche, Anzeigen (Messreihen, Kurven, Auswertungen und Legende ein- und ausblenden), Rückgängig (Strg+Z), Alles zeigen
- **Seitenleiste** mit Klappbereichen: Daten und Reihen, Achsen, Kurvenanpassung, Steigung und Fläche, Darstellung
- **Anleitung** in zwei Fassungen (Schülerinnen und Schüler / Lehrkräfte), direkt erreichbar über die ⓘ-Symbole
- **Einfache Ansicht** für Schülerinnen und Schüler: unter „Darstellung“ einschalten oder einen Link verteilen, der auf `#einfach` endet, z. B. `…/messwert-plotter.html#einfach`

## Bereitstellung über GitHub Pages

Die Datei `messwert-plotter.html` in das Repository legen, z. B. in den Ordner `werkzeuge/`. Erreichbar ist sie dann unter
`https://<benutzername>.github.io/<repository>/werkzeuge/messwert-plotter.html`.

Das Tool speichert nichts auf einem Server. Daten bleiben im Browser der Nutzerin bzw. des Nutzers; lokal gespeichert werden nur Anzeige-Einstellungen (Dezimalzeichen, Gitternetz usw.).

## Lizenzen der eingebetteten Schriften und Symbole

STIX Two Text (© The STIX Fonts Project) und Inter (© The Inter Project Authors), beide unter der SIL Open Font License 1.1. Symbole: Tabler Icons (© Paweł Kuna), MIT-Lizenz.
