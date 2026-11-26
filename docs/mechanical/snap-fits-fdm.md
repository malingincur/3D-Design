# Snap-fit FDM: dimensionare, orientare și validare

**Fișă:** M01-MEC / T01 / F01 / PRT01  
**Revizie:** 2026-11-26  
**Scop:** reguli de proiectare și verificare pentru clipsuri, capace, carcase și îmbinări demontabile imprimate FDM.  
**Statut:** sinteză tehnică preliminară; nu este calcul de certificare și nu înlocuiește testarea piesei reale.

## 1. Tipuri de îmbinări

- **Cantilever / consolă:** braț flexibil prins la un capăt, cu cârlig la capătul liber.
- **U- sau L-shaped:** geometrie care mărește lungimea elastică disponibilă când spațiul nu permite o consolă dreaptă.
- **Annular / inelar:** un element circular se dilată sau se contractă radial peste un umăr.
- **Torsional:** o bară sau o punte se răsucește pentru a permite trecerea cârligului.
- **Pin despicat / slotted pin:** cap cilindric tăiat longitudinal, care se comprimă radial. Nu trebuie confundat cu o consolă simplă.

Alegerea se face după direcția de montaj, spațiul disponibil, accesul la demontare, numărul de cicluri și solicitarea în serviciu.

## 2. Model preliminar pentru o consolă dreptunghiulară

Pentru o consolă cu secțiune constantă, încărcată la vârf, teoria clasică a grinzii oferă o estimare a deformației maxime la rădăcină:

\[
\varepsilon_{max} \approx \frac{3 t y}{2 L^2}
\]

unde:
- \(L\) = lungimea liberă a brațului;
- \(t\) = grosimea brațului în direcția încovoierii;
- \(y\) = deplasarea vârfului necesară pentru a trece cârligul peste muchia de reținere;
- \(\varepsilon_{max}\) = deformația specifică estimată la suprafața brațului, fără unitate.

BASF prezintă și o corecție pentru deformarea peretelui-suport:

\[
\varepsilon_{max} \approx \frac{1.5\,t\,y}{L^2 Q}
\]

Q este factorul de amplificare a deplasării, ales în funcție de geometria brațului și flexibilitatea peretelui. Nu se presupune automat Q = 1 pentru o carcasă subțire. Ghidul BASF arată că modelul clasic este mai apropiat când raportul lungime/grosime depășește aproximativ 10:1; pentru brațe scurte, deformarea peretelui schimbă rezultatul.

**Exemplu strict ilustrativ:** pentru L = 15 mm, t = 1,2 mm și y = 0,8 mm, modelul clasic dă aproximativ 0,64% deformație la rădăcină. Acest rezultat nu declară piesa sigură: trebuie comparat cu limita admisibilă a materialului și procesului real, apoi validat experimental.

### Limitele modelului

Formula presupune comportament elastic liniar, deplasări relativ mici și o încastrare suficient de rigidă. Un braț FDM real poate avea:
- comportament viscoelastic și dependență de temperatură;
- proprietăți diferite în XY și Z;
- goluri, cusături și variații de extrudare;
- concentrații de tensiune la racordare;
- deformarea peretelui carcasei;
- frecare și contact neliniar la cârlig.

Prin urmare, formula este un **instrument de screening și comparare a variantelor**, nu o validare de rezistență pentru piesa imprimată.

Pentru o estimare a forței, ghidul BASF folosește modulul la deformația relevantă, lățimea brațului, frecarea și unghiul rampei. Nu se introduce un modul generic PLA/PETG fără a cunoaște marca, lotul, orientarea și condițiile de imprimare.

## 3. Reguli de geometrie

1. **Lungește brațul înainte să îl subțiezi excesiv.** Deformația estimată scade puternic cu creșterea lui L, deoarece L apare la pătrat în numitor.
2. **Controlează grosimea în direcția încovoierii.** O creștere mică a grosimii mărește rigiditatea și deformația la aceeași deplasare cerută.
3. **Adaugă o racordare generoasă la rădăcină.** BASF identifică unghiul interior ascuțit dintre braț și perete drept una dintre cele mai frecvente origini ale ruperii.
4. **Separă rampa de intrare de suprafața de reținere.** Unghiul de intrare controlează efortul de montaj; unghiul de revenire controlează reținerea și demontarea.
5. **Evită preîncărcarea permanentă a brațului.** Dacă acesta rămâne îndoit în stare montată, fluajul și relaxarea tensiunilor pot reduce forța de reținere.
6. **Pentru deschideri repetate, proiectează după oboseală, nu doar după prima montare.** Numărul de cicluri și temperatura de serviciu trebuie incluse în specificație.
7. **Nu subția local fără să verifici slicer-ul.** În previzualizare trebuie să existe trasee continue în braț și la rădăcină; nu se bazează rezistența pe un infill aleatoriu.

Nu există o rază de racordare, o grosime sau un joc universal pentru toate duzele, materialele și imprimantele. Acestea se parametrizează și se verifică pe epruvete.

## 4. Orientarea FDM

Pentru o consolă, urmărește ca **planul principal de încovoiere și direcția de flexare să fie în planul XY al straturilor**, astfel încât tensiunea principală de întindere să nu deschidă interfețele dintre straturi în Z.

Exemplu conceptual: brațul se dezvoltă pe X, se flexează pe Y, iar lățimea lui este pe Z. În această orientare, conturul brațului poate fi depus în planul XY. Dacă brațul este ridicat vertical și încovoierea solicită legătura dintre straturi, riscul de delaminare crește.

Aceasta este o regulă de orientare, nu o garanție de rezistență. Verifică în Bambu Studio:
- continuitatea pereților în zona rădăcinii;
- poziția cusăturii;
- traseele din interiorul brațului;
- golurile sau subextrudarea;
- necesitatea suporturilor și efectul lor asupra suprafeței de contact.

## 5. Materiale: ce se poate afirma și ce nu

Un studiu experimental publicat în 2020, pe îmbinări snap-fit FFF din PLA și PETG, raportează rezultate preliminare mai bune pentru PETG la cicluri repetate, cu stabilizarea forței de montaj pe perioade mai lungi; probele PLA au prezentat deteriorare permanentă. Concluzia este specifică materialelor, imprimantei și geometriei testate de autori, nu o regulă universală pentru orice PETG sau PLA.

Ghidul oficial Bambu Lab publică valori distincte XY și Z pentru proprietăți de impact. De exemplu, pentru filamentele Bambu din tabel:
- PLA Basic: impact XY 26,6 kJ/m²; impact Z 13,8 kJ/m²;
- PETG HF: impact XY 31,5 kJ/m²; impact Z 10,6 kJ/m².

Acestea sunt valori de impact din ghidul Bambu, **nu limite admisibile de deformație pentru snap-fit** și nu trebuie transformate în rezistență la tracțiune sau durată de viață.

Selecție inițială pentru prototip:
- **PLA:** candidat pentru clipsuri cu montaj rar și solicitare redusă; risc de fisurare la deformații mari sau cicluri repetate.
- **PETG:** candidat de test pentru clipsuri demontabile; comportamentul real depinde de marca și profilul filamentului.
- **ASA/ABS:** candidați când mediul termic sau exteriorul contează; trebuie verificate gradul exact, temperatura și oboseala.
- **TPU:** potrivit pentru elemente elastice/compliabile și picioare cu prindere, dar nu este substitut direct pentru o consolă rigidă.
- **PA/Nylon:** poate fi potrivit pentru componente elastice tehnice, dar umiditatea, uscarea și condițiile de proces trebuie controlate strict.

Valorile admisibile pentru materiale injectate din ghidurile BASF/Covestro nu se transferă direct la piese FDM. Se folosesc fișa tehnică a filamentului concret și teste pe epruvete imprimate cu aceeași orientare și același proces.

## 6. Flux de proiectare și validare

1. Definește funcția: montaj unic sau repetat, forță de montaj, forță minimă de reținere, direcția de demontare și temperatura de serviciu.
2. Măsoară piesa pereche și stabilește reperele: plan de sprijin, muchie de reținere, adâncimea locașului și toleranțele reale.
3. Alege tipul de snap-fit și direcția de montaj.
4. Creează parametri CAD separați: beam_length, beam_thickness, beam_width, required_deflection, root_fillet, lead_angle, return_angle, hook_depth, socket_clearance.
5. Folosește modelul de grindă doar pentru a compara variantele inițiale.
6. Orientează piesa pentru a păstra încovoierea în planul straturilor.
7. Generează o epruvetă cu variante de lungime, grosime, subdebit și racordare.
8. Imprimă minimum trei replici pentru fiecare variantă, cu același filament, lot, imprimantă și profil.
9. Măsoară forța de inserție și extracție cu un dinamometru/force gauge și un dispozitiv care păstrează alinierea.
10. Înregistrează deformarea permanentă, fisurile, delaminarea și numărul de cicluri până la degradare.
11. Repetă la temperatura și umiditatea relevante aplicației; pentru utilizare exterioară adaugă expunere UV și verificare după îmbătrânire.

**Date minime de jurnal:** imprimantă, duză, material și lot, uscare, profil slicer, înălțime strat, lățime linie, temperaturi, orientare, număr de pereți, geometrie CAD, forță de montaj, forță de extragere, cicluri și observații de defectare.

## 7. Aplicații și limite de utilizare

### Piese auto/mecanice
- clipsuri pentru ornamente interioare și capace de service;
- cleme pentru cabluri și suporturi;
- capace centrale și elemente de ornament — numai după validarea încărcărilor, temperaturii, vibrațiilor și retenției;
- carcase și suporturi cu acces pentru service.

Nu utiliza un clips FDM nevalidat pentru frâne, direcție, centuri, airbaguri sau alte funcții de siguranță. Pentru capace montate pe roți, desprinderea la viteză poate crea pericol; sunt necesare verificări specifice de retenție, vibrații, temperatură și încărcări centrifuge. Un test manual de „click” nu este suficient.

### Produse comerciale
- capace de carcase și cutii electronice;
- panouri decorative și mobilier modular;
- închideri pentru accesorii și produse care trebuie deschise pentru mentenanță;
- suporturi, cleme și organizatoare.

Pentru produse repetat demontabile, testul de cicluri este obligatoriu înainte de stabilirea duratei de viață sau a unei garanții.

## 8. CAD și software

**Autodesk Fusion**
- comanda Snap Fit din Design Extension creează variante cantilever cu cârlig și canal paralel/perpendicular sau cârlig și buclă;
- permite Section Analysis și poziționarea elementelor din puncte de schiță;
- Plastic Rules pot furniza parametri comuni pentru componente.

Comanda este o unealtă de modelare; faptul că Fusion generează geometria nu validează rezistența ei.

**OpenSCAD**
- util pentru generatoare parametrice simple de clipsuri și epruvete;
- pentru geometrii mecanice cu suprafețe și operații CAD complexe, Fusion, FreeCAD, CadQuery sau build123d pot fi mai potrivite.

## 9. Audit GitHub: exemplu util și limitele lui

Repository analizat: https://github.com/CameronBrooks11/snapfit-scad

- Limbaj: OpenSCAD.
- Licență curentă: MIT.
- Ultimul commit verificat: 31b8a0085fe82f7de003419a3d72906ca7c74d9c, 2026-11-21.
- Repository-ul oferă un pin cilindric despicat și gaura pereche, parametri pentru diametru, buză, lungimea coloanei, toleranță și fantă.
- Testele verifică dimensiuni STL, numărul de corpuri și interferența geometrică pentru poziții montate/decalate.
- CI verifică randarea cu OpenSCAD și formatarea sursei.
- Issue #6 cere încă testarea fizică a geometriei rescrise; README-ul precizează că versiunea rescrisă nu fusese încă imprimată.

**Evaluare:** bun exemplu de parametrică simplă și teste geometrice explicite; nu este dovadă de rezistență mecanică. Testele CAD nu înlocuiesc măsurarea forței, oboselii sau comportamentului materialului. Proiectul a fost rescris sub MIT în commit-ul eb9656224409d9279bd8c1d8ba90c958d265c880; versiunile mai vechi din istoricul repository-ului au fost GPL-3.0. Pentru reutilizare comercială trebuie folosită doar versiunea curentă MIT și păstrată notificarea de copyright și licență. Această fișă nu copiază codul proiectului.

## 10. Surse

1. **BASF / UL Prospector**, Chul Lee, *Improving Snapfit Design (Part 3)*, 2007. Explică limitele formulelor clasice, corecția pentru flexibilitatea peretelui, concentrarea tensiunilor, fluajul/relaxarea și oboseala.  
   https://ulprospector.ul.com/1248/pe-snapfit-3/

2. **BASF Snap-Fit Design Manual**, copie PDF găzduită de un terț; sursă utilă pentru ecuațiile și exemplele din partea IV, dar hostingul nu este domeniul BASF.  
   https://productdesignonline.com/wp-content/uploads/2019/08/Snap-Fit-Design-Manual.pdf

3. **Autodesk Fusion Help**, *Create a snap fit*. Documentație oficială pentru comanda Fusion Design Extension.  
   https://help.autodesk.com/cloudhelp/ENU/Fusion-Model/files/SLD-SNAP-FIT.htm

4. **Bambu Lab**, *Bambu Filament Guide*. Tabelul compară proprietăți XY/Z și condiții de proces pentru filamentele Bambu listate. Datele nu sunt limite de proiectare pentru snap-fit.  
   https://cdn1.bambulab.com/filament/filament-guide/wksdyyzd8n9/filament-guide-en.pdf

5. **Santana, Alves, Sabino Netto**, *PLA and PETG applied to extrusion-based 3D printed snap-fit connections for product assembly*, 2020. Rezumat de conferință cu rezultate preliminare despre ciclurile PLA/PETG; dovezi limitate la configurația studiului.  
   https://www.scholarsresearchlibrary.com/articles/pla-and-petg-applied-to-extrusionbased-3d-printed-snapfit-connections-for-product-assembly.pdf

6. **Università degli Studi di Genova**, Federico Faggio, *Progettazione di uno snap-fit cilindrico realizzato in additive manufacturing e verifiche sperimentali*, 2025. Lucrare academică despre testarea experimentală a unui snap-fit cilindric FFF din PLA. Fișa de față a consultat metadatele și rezumatul, nu a extras valori numerice din teză.  
   https://unire.unige.it/handle/123456789/14479

7. **GitHub**, CameronBrooks11/snapfit-scad, MIT, commit și issue verificate la 2026-11-26.  
   https://github.com/CameronBrooks11/snapfit-scad

## 11. Concluzie operațională

Pentru primul prototip funcțional, se recomandă o epruvetă parametrică, nu proiectarea directă a clipsului final. Se pornește cu o consolă suficient de lungă, rădăcină racordată și flexare în planul XY; se testează separat montarea inițială, retenția și ciclurile. Materialul, jocul și geometria finală se aleg numai după rezultate măsurate pe imprimanta și profilul care vor produce piesa de serie.
