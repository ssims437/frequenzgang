# Frequenzgang

**Was ein Fenster mit der Wahrheit macht.** Ein Spektrum zeigt nie das Signal, sondern immer das
Signal mal dem Stück, das man herausgeschnitten hat. Dieses Blatt macht den Unterschied sichtbar,
messbar — und hörbar.

→ **[Blatt öffnen](https://ssims437.github.io/frequenzgang/)**

- **Eigene FFT** — Radix-2, an Ort und Stelle, mit Bit-Umkehr; daneben dieselbe Rechnung stumpf nach
  Definition als Referenz
- **Drei Teiltöne + Rauschen** frei einstellbar, Blocklänge 256 bis 2048, Abtastrate 1024/s
- **Sechs Fenster** — Rechteck, Hann, Hamming, Blackman, Blackman-Harris, Flat-Top
- **Leckeffekt** — ein Ton genau zwischen zwei Frequenzstufen, gemessen als Energieanteil außerhalb
  von ±3 Stufen: Rechteck **5,864 %**, Hann **0,007 %**
- **Aliasing** — die Frequenzregler gehen bis über die Abtastrate hinaus; ein Ton über 512 Hz
  erscheint gespiegelt, und das Spektrum verrät nicht, dass er dort nie war
- **Hören** — derselbe abgetastete Block über die Audio-Schnittstelle des Browsers
- **Prüflauf** — elf Zeilen, von der Rücktransformation bis zu den Fenster-Kennzahlen gegen Harris (1978)

## Wie gerechnet wird

Die FFT ist die übliche iterative Radix-2-Variante: Werte in bit-umgekehrte Reihenfolge bringen,
dann log₂N Runden Schmetterlinge. Der Vergleich mit der Definition (N² Multiplikationen) steht im
Prüflauf inklusive Zeitmessung — bei N = 512 sind es **0,0 ms gegen 33,1 ms**.

Die Fenster sind **periodisch** definiert (Teiler N, nicht N−1). Nur so stimmen die äquivalenten
Rauschbandbreiten mit den Tabellenwerten überein — sie werden hier aus dem eigenen Fensterfeld
gerechnet, als `N·Σw² / (Σw)²`:

| Fenster | Bandbreite gerechnet | Literatur | Nebenzipfel gemessen | Literatur |
|---|---|---|---|---|
| Rechteck | 1,0000 | 1,0000 | −13,3 dB | −13,3 dB |
| Hann | 1,5000 | 1,5000 | −31,5 dB | −31,5 dB |
| Hamming | 1,3628 | 1,3628 | −42,4 dB | −42,7 dB |
| Blackman | 1,7268 | 1,7269 | −58,1 dB | −58,1 dB |
| Blackman-Harris | 2,0044 | 2,0044 | −92,0 dB | −92,0 dB |
| Flat-Top | 3,7702 | 3,7702 | −88,2 dB | −93,6 dB |

## Was der Prüflauf zeigt

| Behauptung | Ergebnis |
|---|---|
| FFT = Definition | 9 Signale bis N = 512, größter relativer Unterschied 1,8·10⁻¹³ |
| Rücktransformation trifft | bis N = 4096, größter Punktfehler 9,8·10⁻¹⁴ |
| Parseval hält | größte relative Abweichung 3,6·10⁻¹⁵ |
| Linearität | 3,4·10⁻¹⁶ |
| Verschiebungssatz | **alle 64 Verschiebungen** bei N = 64, größter Fehler 3,7·10⁻¹³ |
| reelles Signal ist symmetrisch | alle 255 Stufenpaare |
| ganze Schwingungen landen in einer Stufe | **alle 127 Stufen**, größte Nebenstufe 1,6·10⁻¹⁴ |
| Bandbreiten treffen Harris (1978) | 6 Fenster, Abweichung unter 0,001 |
| Nebenzipfel treffen Harris (1978) | 6 Fenster (Toleranz 2,5 dB, bei den ganz tiefen 6 dB) |
| Aliasing folgt k mod N, gefaltet | **508 Stufen von 1 bis 511**, 508 Treffer |
| Amplitude bleibt Amplitude | Sollwert 0,7000 — von allen sechs Fenstern auf vier Stellen getroffen |

## Was mich das gekostet hat

**Flat-Top hat meine Nebenzipfel-Messung entlarvt.** Die Messung suchte die erste Nullstelle, indem
sie von Stufe 0 aus so lange absteigt, wie es abwärts geht — danach ist der höchste Wert der höchste
Nebenzipfel. Bei fünf Fenstern stimmte das. Flat-Top ist oben absichtlich **flach** und steigt in
den ersten Stufen sogar noch leicht an: der Abstieg endete sofort, der Hauptberg wurde
mitgemessen, und das Ergebnis war **0,0 dB** — also „der höchste Nebenberg ist genauso hoch wie der
Hauptberg". Richtig ist: erst den Gipfel suchen, dann von dort bis zur ersten Talsohle absteigen.
Danach steht **−88,2 dB**. Der Fehler war nicht die Formel, sondern die Annahme, ein Gipfel liege
immer bei null.

**Und −88,2 dB sind nicht −93,6 dB.** Die Literatur nennt für Flat-Top rund −93,6 dB; gemessen wird
hier mit einem 64-Punkt-Fenster, 64-fach überabgetastet. Bei so tiefen Nebenzipfeln reicht das
Raster nicht, um das Minimum zwischen zwei Zipfeln zu treffen — deshalb steht in der Prüfung für
alles unter −80 dB eine Toleranz von 6 dB statt 2,5 dB. Das ist die ehrliche Variante; die
unehrliche wäre, die Toleranz stillschweigend auf 10 dB zu setzen und „stimmt" zu schreiben.

**Die Bandbreiten stimmen nur mit periodischen Fenstern.** Mit der symmetrischen Definition
(Teiler N−1, die in vielen Lehrbüchern steht) ergibt Hann bei N = 4096 **1,500366** statt exakt
1,500000 — das reicht, um die Prüfung mit Toleranz 0,001 zu reißen; bei N = 64 sind es sogar
**1,523810**. Die Abweichung schrumpft mit N und ist deshalb genau die Art Fehler, die man bei
langen Fenstern nie bemerkt und bei kurzen für einen Rechenfehler hält. Die Tabellenwerte von
Harris gelten für die periodische Form; wer sie mit der symmetrischen vergleicht, sucht den Fehler
lange an der falschen Stelle.

**Die Legende hat das halbe Bild rot eingefärbt.** Der erste Entwurf hat „Leck" als Untergrund
markiert — also alles außer den drei Stufen um die Spitze. Bei 512 Stufen ist das praktisch die
ganze Fläche: das Spektrum lag auf rosa Grund, und die Aussage („hier ist Energie, die nicht
hingehört") war nicht zu sehen, weil sie überall war. Jetzt ist umgekehrt der **schmale Bereich um
die Spitze** hinterlegt, und das Leck ist alles daneben. Dieselbe Information, lesbar.

**Der eindrucksvollste Wert war der billigste.** Für den Fenstervergleich braucht es nur einen Ton
genau zwischen zwei Stufen — dann trennen Rechteck und Hann **5,864 % gegen 0,007 %** Leckenergie,
Faktor 800. Diese Zahl ist überzeugender als jedes dB, und sie kostet vier Zeilen Code. Die
Nebenzipfel-Messung, die dreimal so viel Code hat, war der schwierigere und fehleranfälligere Teil.

**Was das Blatt nicht kann:** Nur Zweierpotenzen (kein Bluestein, keine gemischten Radizes), nur
reelle Eingangssignale, keine Überlappung mehrerer Blöcke, kein Spektrogramm über die Zeit. Die
Abtastrate ist fest 1024/s, damit eine Stufe bei N = 1024 genau 1 Hz breit ist — das macht die
Zahlen lesbar und ist gleichzeitig unrealistisch niedrig. Das Hören läuft über die tatsächliche
Rate der Audio-Schnittstelle und hält die Werte dazwischen; es klingt deshalb stufig, zeigt aber
das Aliasing genau so, wie das Spektrum es abbildet.

## Technik

Eine einzelne HTML-Datei. Kein Build, keine Bibliothek, nichts verlässt den Browser.
Canvas 2D, `Float64Array`, `AudioContext` für den Ton, hell und dunkel.

## Verwandt

- [Plotterblätter](https://github.com/ssims437/plotterblaetter) — Wave Function Collapse, Wellengleichung, Physarum, Lenia
- [Redundanz](https://github.com/ssims437/redundanz) — LZ77 und Huffman, Bitkosten je Zeichen
- [Reparatur](https://github.com/ssims437/reparatur) — Reed-Solomon über GF(256)
- [Würfel](https://github.com/ssims437/wuerfel) — Prüfstand für Zufallsgeneratoren
- [Rechenwerk](https://github.com/ssims437/rechenwerk) — ein Rechner aus NAND-Gattern
- [Nachkomma](https://github.com/ssims437/nachkomma) — IEEE 754, exakt ausgeschrieben
- [Zeitsprung](https://github.com/ssims437/zeitsprung) — Zeitzonen und Sommerzeit
- [Gradtage](https://github.com/ssims437/gradtage) — 41 Jahre Heiz- und Kühlgradtage
- [Stimmführung](https://github.com/ssims437/stimmfuehrung) — Akkorde zu MIDI mit geführten Stimmen
- [Verzerrung](https://github.com/ssims437/verzerrung) — Kartenprojektionen und Tissot-Indikatrizen
- [Handschlag](https://github.com/ssims437/handschlag) — elliptische Kurven und der Schlüsseltausch
- [Wegewahl](https://github.com/ssims437/wegewahl) — Dijkstra, A* und der Preis des Suchens
- [Indexbaum](https://github.com/ssims437/indexbaum) — B+-Baum mit gezählten Seitenzugriffen
- [Auszählung](https://github.com/ssims437/auszaehlung) — Wahlverfahren und Sitzverteilung

## Lizenz

MIT
