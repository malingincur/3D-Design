# 3D Design — bibliotecă tehnică

Bibliotecă cumulativă de cercetare pentru proiectare CAD, reverse engineering, fabricație aditivă FDM și validarea pieselor funcționale.

## Principii

- Prioritate egală pentru piese auto/mecanice și produse comerciale.
- Separarea faptelor documentate de recomandările inginerești orientative și de ipotezele care necesită testare.
- Nicio toleranță, dimensiune sau proprietate de material nu este tratată ca universală fără o sursă și un context de aplicare.
- Pentru fiecare proiect funcțional se păstrează geometria CAD parametrică, versiunea materialului, imprimanta, profilul de proces și rezultatele măsurătorilor.
- Codul și modelele externe nu se reutilizează comercial înainte de verificarea licenței și a provenienței.

## Domenii

| Cod | Domeniu | Conținut |
|---|---|---|
| M01 | Măsurare și reverse engineering | Șubler, micrometru, calibre, scanare, fotografii, repere, incertitudine și metrologie dimensională FDM |
| C01 | CAD parametric | Schițe constrânse, parametri, arbori de operații, Fusion, Blender |
| M01-MEC | Piese auto și mecanice | Clipsuri, snap-fit, cleme, prinderi, filete, inserții, carcase |
| P01 | Produse comerciale | Decor, mobilier, iluminat, semnalistică, accesorii |
| T01 | Toleranțe și comportament mecanic | Ajustaje, jocuri, contracție, rezistență, anizotropie, oboseală, fluaj și relaxarea îmbinărilor, GD&T, datum-uri, tolerance stack-up și calibre funcționale |
| F01 | Materiale FDM | PLA, PETG, ABS/ASA, TPU, PA și materiale compozite |
| G01 | Geometrie și export | Manifold, auto-intersecții, pereți, STEP/STL/3MF |
| PRT01 | Procese și imprimante | Bambu X1 Carbon, P2S, H2D, Dowell DM1220-20 Pro, calibrare și capabilitate dimensională |

## Fișe tehnice

- [Snap-fit FDM: dimensionare, orientare și validare](docs/mechanical/snap-fits-fdm.md)
- [Inserții filetate heat-set în piese FDM](docs/mechanical/threaded-inserts-fdm.md)
- [Îmbinări filetate FDM: filet imprimat, șuruburi pentru plastic și piulițe captive](docs/mechanical/printed-threaded-joints-fdm.md)
- [Fluaj, relaxarea tensiunii și slăbirea la vibrații în îmbinări FDM](docs/mechanical/creep-stress-relaxation-vibration-fdm.md)
- [Calibrare dimensională FDM: metrologie, contracție și compensare XY](docs/process/dimensional-calibration-fdm.md)
- [GD&T, datum-uri și toleranțe geometrice în Fusion / FreeCAD](docs/process/gdt-datums-tolerancing-fusion-freecad.md)
- [Analiza lanțurilor de toleranțe și calibre funcționale GO/NO-GO](docs/process/tolerance-stackup-functional-gauges.md)
- [Poziția găurilor, pattern-uri și toleranțe geometrice 2D/3D](docs/process/hole-pattern-position-tolerancing.md)

## Echipamente de fabricație urmărite

- Bambu Lab X1 Carbon
- 2 × Bambu Lab P2S
- Bambu Lab H2D cu laser
- Dowell DM1220-20 Pro, duză de 1,6 mm

Compatibilitatea și parametrii de proces se verifică pentru fiecare configurație concretă; nu se transferă automat între imprimante.

## Convenții de documentare

Fiecare fișă trebuie să includă:
1. principiul tehnic și domeniul de valabilitate;
2. pașii de lucru și instrumentele software;
3. formule și valori numai cu sursă sau justificare;
4. riscuri și moduri de defectare;
5. exemplu practic;
6. verificări prin măsurare, prototip sau test;
7. surse, versiuni, date și licențe.

## Starea licenței repository-ului

Repository-ul nu are un fișier LICENSE. Nu se presupune implicit o licență pentru materialele adăugate aici; alegerea și publicarea unei licențe rămân o decizie a proprietarului repository-ului.
