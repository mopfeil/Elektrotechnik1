# Übungsblätter Grundlagen der Elektrotechnik – Teil 2: Wechselspannung

13 Übungsblätter (je ca. 60 Minuten) für Studierende im 1. Semester Elektrotechnik,
basierend auf dem Skript `GET_Teil2_Wechselspannung_Schenke.pdf` und den
`Trainingsaufgaben_GET.pdf` (Abschnitte 23–32 und 35).
Die Nummerierung setzt Teil 1 (Blätter 1–12, Ordner `../Tutorium1`) fort.
Zwei Beispielklausuren zu GET 1 + 2 liegen in `../Klausuren`.
Zu jedem Blatt gibt es ein **Aufgabenblatt** und eine **geführte Lösung**
(Schritte, Leitfragen, typische Fehler).

| Blatt | Thema | Skript | Trainingsaufgaben |
|------:|-------|--------|-------------------|
| 13 | Mittelwert, Gleichrichtwert und Effektivwert | 4.1 | 23 |
| 14 | Sinusgrößen, Spule und Kondensator, komplexe Zahlen | 5.1–5.3 | 24 |
| 15 | Komplexer Effektivwert und Zeigerdiagramm | 5.4 | 24, 25.1–25.4 |
| 16 | Impedanzen und Admittanzen | 5.5 | 25 |
| 17 | Wechselstromnetzwerke (Phasenbedingung, Ersatzquelle, Überlagerung) | 5.5 | – |
| 18 | Schwingkreise | 5.6 | 26 |
| 19 | Wirk-, Blind- und Scheinleistung, Kompensation, Leistungsanpassung | 5.7 | 27 |
| 20 | Drehstrom | 5.8 | 30 |
| 21 | Transformator | 5.9 | 35 |
| 22 | Ortskurven | 6.1 | 28 |
| 23 | Bodediagramme | 6.2, A.3 | 29 |
| 24 | Fourierreihe | 7 | 31 |
| 25 | Laplacetransformation | 8 | 32 |

## Aufbau

```
vorlage/get-uebung.sty   gemeinsames Layout und Umgebungen (wie Teil 1, Kopfzeile „Teil 2“,
                         zusätzlich Makros für komplexe Größen)
blattNN/blattNN.tex      EINE Quelldatei pro Blatt (Aufgaben + Lösungen)
build/                   erzeugte PDFs: blattNN_aufgaben.pdf, blattNN_loesung.pdf
Makefile
```

Aufgabenblatt und Lösung werden aus derselben Datei erzeugt. Inhalte in
`\begin{loesung} … \end{loesung}` erscheinen nur im Lösungsblatt.

## Übersetzen

```
make            # alle Blätter
make blatt18    # nur Blatt 18
make clean      # Hilfsdateien löschen
```

Benötigt: TeX Live mit `babel-german`, `circuitikz`, `pgfplots`, `tcolorbox`, `siunitx`,
`comment`, `eurosym`, `needspace`.

## Konventionen (zusätzlich zu Teil 1)

- Komplexe Größen unterstrichen: `\cx U`, imaginäre Einheit `\jj`, Euler-e `\ee`,
  Winkel im Exponenten `\eg{30}` für e^{j30°}.
- Zeiger sind **Effektivwertzeiger** mit **Sinus**-Bezug wie im Skript:
  u(t) = û sin(ωt + φ) → U = (û/√2) e^{jφ}.
- Phasenwinkel φ = φ_u − φ_i (induktiv: φ > 0). Komplexe Scheinleistung S = U · I*.
- Drehstrom: U_1N = U_Y e^{j0°}, U_2N = U_Y e^{−j120°}, U_3N = U_Y e^{j120°}.
- Fourierreihe: f(t) = a_0/2 + Σ (a_m cos mωt + b_m sin mωt), a_m, b_m = (2/T)∫…
- `xmode=log` bei pgfplots immer direkt in die Achsenoptionen schreiben, nicht in einen Stil.
- Alle Zahlenwerte vor dem Eintragen nachrechnen (z. B. mit Python).
