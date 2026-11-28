# Îmbinări filetate în piese FDM: filet imprimat, șurub pentru plastic și piuliță captivă

**Fișă:** M01-MEC / C01 / T01 / F01 / G01 / PRT01  
**Revizie:** 2026-11-28  
**Statut:** sinteză inginerească preliminară; nu este o calificare de produs.

## 1. Alegerea arhitecturii

| Soluție | Unde lucrează filetul | Avantaj | Limitare |
|---|---|---|---|
| Filet imprimat direct | În plasticul FDM | Fără hardware suplimentar | Sensibil la rezoluție, orientare, uzură și fluaj |
| Filet imprimat apoi tarodat | În plasticul FDM | Poate curăța profilul | Tarodarea poate rupe trasee sau delamina pereții |
| Șurub thread-forming pentru plastic | Șurubul formează filetul în pilot | Montaj rapid | Pilotul și boss-ul trebuie potrivite exact șurubului |
| Piuliță metalică captivă | În piulița metalică | Filet metalic reutilizabil | Buzunarul trebuie să împiedice rotirea și deplasarea |
| Inserție heat-set | În inserția metalică | Bună pentru filet mic și montaj dintr-o parte | Proces termic controlat |
| Inserție helicoil / wire thread | În inserția elicoidală | Poate întări sau repara filetul | Cere gaură și filet exterior potrivite |

**Regulă de selecție:**
- M2–M4 și demontare repetată: pornește de la inserție metalică sau piuliță captivă, nu de la filet FDM mic.
- Acces lateral pentru piuliță: evaluează întâi piulița captivă.
- Acces numai dintr-o parte: heat-set este o soluție de bază.
- Montaj rar, sarcină redusă și filet suficient de mare: filetul imprimat poate fi prototipat și testat.
- Șurub care formează filetul în plastic: folosește un fastener proiectat pentru termoplastice; nu presupune că orice șurub pentru tablă sau lemn este echivalent.
- Pentru sarcină structurală, vibrații sau temperatură ridicată este necesară testare reprezentativă și un factor de siguranță justificat.

## 2. Filet imprimat direct

Filetul este format din traseele FDM care reproduc profilul elicoidal. Calitatea funcțională depinde de diametrul major/minor, pas, unghiul flancurilor, rotunjirea vârfului, dimensiunea reală a găurii, lățimea traseului, orientare și fuziunea dintre trasee.

Reguli practice:
1. Alege un pas suficient de mare pentru a fi rezolvat de lățimea reală a traseului.
2. Verifică dacă flancurile nu dispar sau nu se rotunjesc în slicer.
3. Adaugă intrare de filet și zonă de ghidare.
4. Nu presupune că mai multe spire compensează pereți slabi sau goluri.
5. Inspectează preview-ul slicerului în secțiune.
6. Dacă tarodezi după print, testează dacă operația taie controlat sau desface straturile.

### Date experimentale

**Doğru et al. (2024), MEX, șuruburi și piulițe M8 din PLA și PET.** Au folosit BASF Ultrafuse PLA și Ultrafuse PET, Ultimaker 3, filament de 2,85 mm, strat de 0,2 mm și infill 100%. Au comparat orientări 0/90° și ±45°, au îndepărtat bavurile cu o filieră rotundă și au verificat profilul cu un calibru.

Cuplurile maxime medii raportate în configurația testată:
- PLA: 1,84 Nm pentru ±45° și 1,69 Nm pentru 0/90°;
- PET: 2,12 Nm pentru ±45° și 2,07 Nm pentru 0/90°.

Autorii au observat diferențe ale adâncimii filetului în funcție de orientarea traseelor. Valorile sunt pentru șuruburi și piulițe imprimate din materialele și procesul respectiv, nu pentru un șurub metalic introdus într-un boss FDM. PET nu trebuie confundat cu PETG. Nu transfera cuplurile la PLA/PETG de la X1 Carbon, P2S, H2D sau Dowell.

**Śliwka & Wójcik (2025/2026), SLS PA12, filet interior M8.** Au comparat:
- filet imprimat direct: 3,409 ± 0,320 kN;
- inserție heat-set: 3,827 ± 0,150 kN;
- inserție helicoil: 4,779 ± 0,288 kN.

Au fost cinci probe pe soluție, testate axial la 2 mm/min. Cedarea a fost prin smulgerea filetului/inserției din material. Helicoil a crescut capacitatea medie cu aproximativ 40,2% față de filetul imprimat, în acea configurație. Rezultatele sunt pentru SLS PA12 și geometrie M8, nu pentru FDM; nu sunt valori admisibile pentru piesele noastre.

Concluzie prudentă: filetul imprimat poate funcționa în aplicații potrivite, dar filetul metalic oferă o suprafață de uzură și o geometrie de cuplare mai controlabile.

## 3. Șuruburi thread-forming pentru termoplastice

Nu confunda:
- **Thread-forming:** deplasează materialul din jurul pilotului pentru a crea filetul.
- **Thread-cutting:** îndepărtează material și poate genera așchii.
- **Self-drilling:** are vârf de găurire; nu înseamnă automat că geometria filetului este potrivită pentru plastic.
- **Șurub de tablă/lemn:** nu se presupune compatibil cu un boss FDM fără date și test.

EJOT descrie DELTA PT ca șurub pentru fixare directă în termoplastice. Geometria flancului de 20°/30° este proiectată să reducă tensiunea radială față de flancurile uzuale de 60°. Broșura oferă pentru această familie o regulă de pre-dimensionare a pilotului:

**d_b = 0,8 × d_1 ± toleranța diametrului șurubului**

Pentru materiale armate sau mai rezistente, documentația menționează că pilotul poate ajunge până la aproximativ **0,88 × d_1**. Zona de intrare/counterbore reduce concentrarea tensiunii la margine și ghidează începutul formării filetului.

**Limită esențială:** recomandările sunt dezvoltate pentru șuruburile DELTA PT și componente din termoplastice, în principal procese convenționale precum injecția. Nu se transferă ca diametru pilot pentru PLA/PETG/ASA FDM. FDM introduce goluri, linii de fuziune, anizotropie și variații dimensionale.

Pentru fiecare fastener se verifică: codul și desenul exact, pilotul recomandat, diametrul și înălțimea boss-ului, distanța față de margine, grosimea bazei, racordarea, adâncimea de angajare, cuplul de instalare, cuplul de strângere, stripping torque și relaxarea forței de strângere. Nu există un cuplu universal pentru șuruburi autofiletante în boss FDM.

## 4. Piulițe captive / nut traps

### Principiu

Piulița metalică preia sarcina filetului; plasticul imprimat împiedică rotirea, poziționează piulița coaxial și transmite local reacția de strângere.

Măsoară piulița reală sau folosește desenul furnizorului. Parametrii esențiali:
- distanța peste fețe;
- anvelopa peste colțuri;
- grosimea piuliței;
- jocul lateral;
- adâncimea buzunarului;
- deschiderea de introducere;
- buza de retenție;
- gaura coaxială pentru șurub.

ISO 4032:2023 definește piulițe hexagonale normale din oțel și inox cu filet metric grosier M5–M39. M3 și M4 sunt sub M5 și apar numai în Anexa A informativă; pentru dimensiunile funcționale ale buzunarului se folosesc desenele producătorului sau măsurători ale piuliței concrete. Colțurile și teșiturile reale nu sunt un hexagon matematic perfect.

ISO 273:1979 stabilește serii de diametre pentru găuri de trecere generale; ediția a fost confirmată în 2024. Standardul ajută la gaura de trecere din piesa pereche, nu dimensionează buzunarul piuliței și nu compensează contracția FDM.

### Joc și orientare

Nu există un clearance universal pentru hexagon. Kapy Academy indică pentru o duză de 0,4 mm un punct de pornire de +0,1…+0,15 mm peste dimensiunea peste fețe. Este un reper practic, nu standard sau specificație Bambu. Același ghid afirmă că filetele FDM cedează după câteva strângeri și nu țin sub M6; această formulare este prea generală pentru a deveni regulă de proiectare, deoarece nu oferă un set de probe reprezentative pentru imprimantele și materialele noastre. Folosim doar clearance-ul publicat ca punct de pornire pentru un coupon, nu verdictul general despre toate filetele FDM.

Protocol:
1. măsoară piulița;
2. imprimă un coupon cu buzunare hexagonale în trepte de joc;
3. verifică introducerea fără forțare și fără joc care permite rotirea;
4. aplică un cuplu controlat și observă rotirea piuliței, lărgirea buzunarului sau fisurarea pereților;
5. repetă pentru fiecare imprimantă, duză și material.

Un buzunar lateral evită uneori plafonul de bridging, dar cere acces lateral. Un buzunar deschis de sus simplifică montajul, dar poate cere capac sau retenție separată. O buză de retenție trebuie să țină piulița la montaj, nu să preia singură cuplul de strângere. Gaura trebuie să fie coaxială și suficient de liberă încât șurubul să nu împingă piulița în lateral.

## 5. CAD parametric în Fusion și OpenSCAD

Parametri Fusion recomandați:
- familia fastenerului;
- desemnarea filetului și pasul;
- diametrul nominal și lungimea șurubului;
- diametrul pilotului;
- dimensiunile piuliței peste fețe, peste colțuri și grosime;
- jocul și adâncimea buzunarului;
- gaura de trecere;
- diametrul și înălțimea boss-ului;
- distanța față de margine, grosimea nervurilor și raza racordării.

Pentru o piuliță captivă, gaura din corp este simplă, nu Tapped; filetul funcțional este în piulița metalică. Pentru un șurub thread-forming, pilotul este o gaură simplă dimensionată după produsul concret.

### Audit GitHub: BOSL2

Repository-ul [Belfry OpenSCAD Library v2](https://github.com/BelfrySCAD/BOSL2) conține în fișierul screws.scad modulele:
- **nut_trap_side()** — buzunar lateral;
- **nut_trap_inline()** — buzunar pe axa șurubului;
- **screw_hole()** — găuri pentru șuruburi și filet;
- parametrul **$slop** pentru ajustarea jocului imprimat.

nut_trap_inline() folosește dimensiunea piuliței din specificație și mărește lățimea buzunarului cu **2 × $slop**. Este un exemplu util de separare a dimensiunii hardware de compensarea imprimării.

Versiunea examinată: BOSL2 v2.0.788, commit 1351a9f7e5f30a95228e580d167fd4f2e184ad2c din 17 noiembrie 2026. README-ul declară OpenSCAD 2021.01+ și avertizează că biblioteca este beta și încă se reorganizează. Licența este BSD 2-Clause. Testul test_screws.scadtest verifică screw_info, screw, screw_hole, screw_head, nut și nut_info, dar nu conține un test nominal pentru nut_trap_side sau nut_trap_inline. Workflow-ul GitHub rulează suita de regresie și un control de acoperire; acestea nu dovedesc rezistența mecanică a buzunarului.

BOSL2 poate fi folosit ca referință sau cod-sursă cu respectarea BSD-2-Clause: păstrarea notificării de copyright, a condițiilor și a disclaimerului în redistribuiri. Nu am copiat cod în această bibliotecă.

## 6. Standarde și metode de test

| Referință | Domeniu real | Aplicare prudentă |
|---|---|---|
| ISO 4032:2023 | Piulițe hexagonale normale M5–M39 | Geometria hardware-ului; nu definește clearance-ul FDM |
| ISO 273:1979 | Găuri de trecere pentru șuruburi M1–M150; confirmată în 2024 | Gaura de trecere generală; nu buzunarul piuliței |
| ISO 16047:2005 | Teste cuplu/forță de strângere pentru fasteners metalice cu filet metric | Referință pentru șurub–piuliță metalice; exclude șuruburile care își formează singure filetul pereche |
| ASTM D6117-24 | Retragere axială și rezistență laterală a elementelor de fixare în plastic lumber/shapes | Metodă adaptabilă ca idee; nu declarăm conformitate pentru o piesă FDM fără analiză |

ASTM D6117-24 include factori precum proprietățile plasticului, geometria fastenerului, viteza de retragere, gaura pilot, orientarea fibrelor și temperatura. Domeniul său este plastic lumber și profile plastice; pentru epruvete FDM se poate folosi ca inspirație pentru un protocol comparativ, nu ca certificare automată.

ISO 16047:2005 nu este metoda potrivită pentru a declara performanța unui șurub thread-forming în plastic: pagina ISO precizează explicit excluderea șuruburilor care formează propriul filet pereche.

## 7. Protocol de testare pentru configurațiile noastre

### Coupon comparativ

Proiectează aceeași epruvetă de bază cu:
1. filet interior imprimat;
2. filet imprimat și tarodat;
3. pilot pentru șurub thread-forming;
4. buzunar pentru piuliță captivă;
5. locaș heat-set.

Păstrează constante materialul, lotul, orientarea, grosimea stratului, numărul de pereți și temperatura pentru comparația inițială. Apoi variază un singur parametru pe serie.

### Măsurători distincte

Înregistrează separat:
- cuplu de instalare;
- cuplu de strângere;
- cuplu la stripping/rotire;
- forță axială de smulgere;
- rezistență laterală;
- deplasare la cedare;
- forță de strângere și relaxarea ei în timp;
- număr de cicluri de montare/demontare;
- fisurare, delaminare, rotirea piuliței, smulgerea boss-ului și uzura filetului.

Folosește un dispozitiv de fixare care nu introduce în epruvetă încovoiere parazită. Notează viteza de testare și temperatura. Pentru aplicații auto, adaugă condiționare termică și vibrații reprezentative; un test static în atelier nu califică piesa pentru compartimentul motor.

### Imprimante urmărite

- Bambu Lab X1 Carbon;
- Bambu Lab P2S, unitatea 1;
- Bambu Lab P2S, unitatea 2;
- Bambu Lab H2D;
- Dowell DM1220-20 Pro, duză 1,6 mm.

În Bambu Studio, verifică în Preview că boss-ul și pereții buzunarului sunt formați din trasee continue, nu dintr-un perete subțire și infill rar. Manualul oficial H2D v1.0 (februarie 2026) recomandă 3–4 wall loops pentru piese funcționale; aceasta este o recomandare generală de slicer, nu o garanție de rezistență pentru filet sau nut trap. Numărul de pereți trebuie verificat în secțiunea reală a piesei.

Pentru Dowell cu duză de 1,6 mm, nu scala liniar clearance-ul de la duza de 0,4 mm. Filetele mici pot fi eliminate sau rotunjite de lățimea traseului. Verifică traseele efective; pentru filete mici, preferă hardware metalic și buzunare dimensionate pentru acesta. Nu există aici o calibrare fizică Dowell confirmată.

## 8. Exemple de aplicare

**Carcasă electronică sau accesoriu auto demontabil:** pentru un capac care se deschide repetat și are șuruburi M3, compară heat-set cu piuliță captivă. Alege nut trap dacă există acces de montaj și loc pentru piuliță; alege heat-set dacă accesul este numai dintr-o parte. Nu presupune că un boss FDM cu șurub autofiletant va păstra cuplul după cicluri și încălzire.

**Suport mecanic cu șurub mare:** un filet imprimat poate fi prototipat dacă sarcina este redusă și dimensiunea profilului este rezolvată de duză. Pentru o piesă solicitată repetat, folosește piuliță metalică sau inserție și testează smulgerea, rotația și strângerea.

**Produs comercial / mobilier modular:** piulița captivă este potrivită când clientul trebuie să poată reasambla produsul. Buzunarul trebuie să permită introducerea piuliței, să o împiedice să se rotească și să nu expună muchii care pot crăpa la strângere. Un capac de retenție separat poate îmbunătăți servisabilitatea.

## 9. Fapte, recomandări și ipoteze

### Fapte verificate
- EJOT proiectează DELTA PT special pentru termoplastice și publică o geometrie de flanc diferită de profilul comun de 60°.
- Studiul MEX din 2024 a testat șuruburi și piulițe M8 imprimate din PLA și PET, cu postprocesare prin filieră.
- Studiul SLS din 2025/2026 a comparat filete imprimate, heat-set și Helicoil în PA12 M8; rezultatele nu sunt FDM.
- ASTM D6117-24 se referă la plastic lumber/shapes, nu specific la piese FDM.
- ISO 16047 exclude șuruburile care formează propriul filet pereche.
- Manualul H2D v1.0/2026.02 indică 3–4 pereți pentru piese funcționale.
- BOSL2 include module pentru nut traps, dar testul test_screws.scadtest nu are test nominal pentru modulele nut-trap.

### Recomandări inginerești orientative
- Pentru M2–M4 și cicluri repetate, preferă filet metalic.
- Pentru acces pe ambele părți, evaluează întâi piulița captivă.
- Pentru șuruburi thread-forming, pornește de la desenul exact al șurubului și validează pilotul pe epruvetă FDM.
- Dimensionează buzunarul după piulița măsurată, apoi calibrează clearance-ul pe fiecare imprimantă.
- Inspectează preview-ul slicerului în jurul boss-ului și al buzunarului.

### Ipoteze care necesită măsurare/testare
- clearance-ul optim al buzunarului pentru fiecare imprimantă, duză și material;
- diametrul pilot pentru șurub thread-forming în PLA, PETG, ASA sau PA FDM;
- rezistența la torque-out și pull-out a boss-ului;
- numărul de cicluri înainte de slăbirea filetului;
- comportamentul la temperatură, fluaj și vibrații;
- capacitatea duzei Dowell de 1,6 mm de a reproduce un anumit profil de filet.

## 10. Surse, versiuni și licențe

1. **EJOT — DELTA PT, pagina producătorului:** https://www.ejot.com/Industrial-Fasteners-Division/Products/DELTA-PT%C2%AE/p/VBT_DELTA_PT  
   **Broșură tehnică:** https://www.ejot-atf.com/wp-content/uploads/2017/02/ATFDELTAPT2017LowRes.pdf  
   Documentație comercială EJOT; drepturile asupra broșurii și mărcilor aparțin EJOT. Folosită ca referință tehnică, nu copiată.

2. **Doğru et al. (2024), MEX PLA/PET fasteners:** https://dergipark.org.tr/en/pub/ij3dptdi/article/1549143  
   PDF: https://dergipark.org.tr/tr/download/article-file/4210271  
   Studiu experimental; acces public prin DergiPark. Nu presupunem drept de reutilizare a figurilor/tabelelor fără verificarea licenței articolului.

3. **Śliwka & Wójcik (2025/2026), Load-Bearing Assessment of Threads in 3D-Printed Polymer Elements:** https://doi.org/10.3390/polym18010112  
   MDPI, Polymers 18(1), 112; publicat online la 30 decembrie 2025. Articol open access CC BY. Dacă se reutilizează conținut/figuri, trebuie atribuită sursa și indicată licența.

4. **ASTM D6117-24 — Standard Test Methods for Mechanical Fasteners in Plastic Lumber and Shapes:** https://store.astm.org/d6117-24.html  
   Pagina ASTM indică D6117-24 drept ediție activă; textul standardului este protejat și se achiziționează separat.

5. **ISO 16047:2005 — Fasteners — Torque/clamp force testing:** https://www.iso.org/standard/27788.html  
   Ediția a fost confirmată în 2018; pagina ISO precizează excluderea șuruburilor care formează propriul filet pereche. Standard protejat, acces prin achiziție.

6. **ISO 4032:2023 — Hexagon regular nuts (style 1):** https://www.iso.org/standard/75016.html  
   Ediția 5, publicată în august 2023; domeniu M5–M39. Standard protejat, acces prin achiziție.

7. **ISO 273:1979 — Clearance holes for bolts and screws:** https://www.iso.org/standard/4183.html  
   Ediția curentă, confirmată în 2024. Standard protejat, acces prin achiziție.

8. **Autodesk Fusion — Holes and threads:** https://help.autodesk.com/cloudhelp/ENU/Fusion-Model/files/SLD-HOLE-THREAD.htm  
   **Parameters in Fusion:** https://help.autodesk.com/cloudhelp/ENU/Fusion-Model/files/SLD-MODIFY-PARAMETERS.htm  
   Documentație oficială Autodesk; drepturile asupra conținutului aparțin Autodesk.

9. **Bambu Lab H2D 3D Printing User Manual, v1.0 (2026.02):** https://csm.bblcdn.com/hub/4668d0ca43994ff3bff4b37f1a65c2e7.pdf  
   Capitolul 5.5.3 descrie wall loops, shells și infill. Manualul este protejat de Bambu Lab; folosim doar referințe și rezumate.

10. **BOSL2 — Belfry OpenSCAD Library v2:** https://github.com/BelfrySCAD/BOSL2  
    Versiune examinată: v2.0.788, commit 1351a9f7e5f30a95228e580d167fd4f2e184ad2c, 2026-11-17. Licență BSD 2-Clause; la redistribuirea codului trebuie păstrate notificarea de copyright, condițiile și disclaimerul. Repository-ul avertizează că biblioteca este beta/reorganizată.

11. **Kapy Academy — Captive nuts and clearance holes:** https://kapycad.com/en/academy/3dprint/captive-nuts-and-bolts  
    Ghid practic actualizat în iunie 2026; clearance-ul de 0,1–0,15 mm pentru duză de 0,4 mm este un punct de pornire publicat de autor, nu standard și nu valoare universală. Nu am reutilizat cod, imagini sau modele.

---
