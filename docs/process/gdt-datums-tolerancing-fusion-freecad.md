# GD&T, datum-uri și toleranțe geometrice în Fusion / FreeCAD

**Fișă:** T01-GDT-01  
**Verificată la:** 2026-12-01  
**Scop:** proiectarea și documentarea pieselor funcționale FDM, mecanice, auto și comerciale.  
**Statut:** sinteză inginerească; nu înlocuiește textele standardelor aplicabile sau verificarea de către un specialist GD&T.

## 1. Principiul de bază

O toleranță dimensională controlează o dimensiune de mărime (de exemplu diametrul unei găuri sau distanța dintre două fețe opuse). GD&T controlează caracteristici geometrice precum forma, orientarea, poziția și bătaia, raportate la o zonă de toleranță și, unde este necesar, la un sistem de referință.

Cele două tipuri de specificații nu se substituie automat. O gaură poate avea diametrul în limite, dar axa ei poate fi în poziția greșită; invers, poziția axei poate fi acceptabilă, dar diametrul poate împiedica montajul.

### Termeni care trebuie separați

- **Caracteristică de referință (datum feature):** suprafața, cilindrul, perechea de fețe sau alt element real al piesei identificat ca bază de referință.
- **Datum:** element geometric ideal asociat caracteristicii reale, utilizat pentru orientarea sau localizarea zonelor de toleranță.
- **Sistem de datum-uri / datum reference frame:** combinația ordonată a datum-urilor primar, secundar și terțiar.
- **Feature Control Frame:** cadrul care indică simbolul caracteristicii geometrice, valoarea toleranței, eventualii modificatori și referințele de datum.
- **Dimensiune de bază (ASME) / dimensiune teoretic exactă – TED (ISO GPS):** dimensiunea nominală fără variație proprie, folosită pentru a localiza teoretic o zonă de toleranță geometrică.

Un datum nu este pur și simplu originea XYZ din CAD. El trebuie să reprezinte modul în care piesa este localizată, montată sau inspectată în funcția reală.

## 2. Alegerea datum-urilor

### 2.1 Regula funcțională

Alege datum-urile pornind de la montaj și de la metoda realistă de verificare:

1. Ce suprafață sau ce element atinge primul piesa pereche?
2. Ce caracteristică împiedică deplasarea laterală?
3. Ce caracteristică oprește ultima translație sau rotație rămasă?
4. Cum poate fi reprodusă aceeași localizare într-un dispozitiv de control?

Într-un dispozitiv idealizat 3-2-1 pentru o piesă prismatică, un plan primar poate restrânge trei grade de libertate, planul secundar două, iar planul terțiar unul. Acesta este un model de înțelegere, nu o regulă universală pentru orice formă. ISO 5459:2024 tratează mai riguros modul de asociere a elementelor reale și gradele de libertate blocate în funcție de forma datum-ului și de ordinea referințelor.

### 2.2 Exemplu: placă de montaj cu patru găuri

Pentru o placă ce se așază pe un panou:

- **A – primar:** fața care se sprijină efectiv pe panou;
- **B – secundar:** muchia sau elementul lateral care stabilește poziția transversală;
- **C – terțiar:** muchia sau opritorul care stabilește poziția longitudinală.

Pozițiile teoretice ale găurilor se cotează ca dimensiuni de bază/TED față de sistemul A-B-C. Cadrul de toleranță a poziției definește zona admisă pentru axele găurilor.

Nu se aleg A, B și C doar pentru că sunt fețele cele mai ușor de selectat în Fusion. Dacă piesa se sprijină în realitate pe trei bosaje, pe un umăr sau pe pini, desenul și dispozitivul de măsurare trebuie să reflecte acea localizare. Pentru contacte discrete pot fi necesare datum targets, în conformitate cu standardul ales.

### 2.3 Atenție la suprafețele imprimate FDM

O față mare, imprimată direct pe pat, poate avea textură, deformare sau variație locală. Dacă funcția se bazează pe contact în trei zone, proiectarea a trei suprafețe/picioare controlate poate produce o referință mai repetabilă decât folosirea întregii fețe ca plan de sprijin. Dacă se prevede prelucrare ulterioară, datum-ul funcțional poate fi definit pe suprafața finală prelucrată, nu pe suprafața brută imprimată.

## 3. Tipuri de toleranțe geometrice

| Familie | Exemple | Referință de datum |
|---|---|---|
| Formă | rectilinitate, planeitate, circularitate, cilindricitate | în general, nu |
| Orientare | paralelism, perpendicularitate, înclinare | da |
| Poziție | poziție | de regulă, da |
| Profil | profil de linie / suprafață | opțional, în funcție de cerință |
| Bătaie | circulară / totală | da |

Distincții practice:

- **Planeitate** controlează forma unei suprafețe fără a o orienta față de alt datum.
- **Paralelismul** controlează orientarea unei suprafețe sau a unei caracteristici față de datum.
- **Poziția** controlează localizarea unei caracteristici de mărime, de exemplu axa unei găuri, față de locația teoretică.
- **Bătaia** este relevantă pentru suprafețe/axe care se rotesc în raport cu o axă de referință.
- **Profilul de suprafață** poate controla o suprafață complexă, inclusiv una curbată, și poate fi util când o formă liberă trebuie să se potrivească unei piese pereche.

Nu se adaugă simultan planeitate, paralelism și profil doar pentru a „face desenul mai precis”. Fiecare cadru trebuie să controleze o cerință funcțională distinctă și să aibă o metodă de verificare.

## 4. Poziția găurilor și modificatorii de material

Pentru o gaură de trecere, diametrul și poziția axei sunt cerințe diferite. O cotă de coordonate singură nu exprimă neapărat aceeași zonă de toleranță ca un control geometric al poziției.

Flux de proiectare:

1. definește sistemul de datum-uri după montaj;
2. cotează teoretic exact pozițiile găurilor față de datum-uri;
3. specifică diametrul și toleranța dimensională;
4. adaugă toleranța geometrică de poziție, dacă funcția o cere;
5. stabilește metoda de verificare: pini/calibre, dispozitiv funcțional sau CMM.

### ASME și ISO nu trebuie amestecate

- În ASME Y14.5-2018, modificatorul MMC aplicat unei caracteristici de mărime poate permite o toleranță de poziție suplimentară atunci când dimensiunea reală a găurii se îndepărtează de limita de material maxim. Pentru o gaură, MMC este limita dimensională cea mai mică; bonusul este diferența dintre dimensiunea reală și MMC, dacă toate condițiile standardului sunt îndeplinite.
- ISO GPS folosește cerințele MMR/LMR/RPR din ISO 2692:2021. Logica, simbolurile și regulile de aplicare trebuie urmate în cadrul sistemului ISO; nu se traduc mecanic modificatorii ASME în ISO.

Acești modificatori sunt valabili numai pentru tipurile de caracteristici de mărime permise de standard. Nu se aplică arbitrar unei fețe plane sau unei cote care nu reprezintă o caracteristică de mărime.

## 5. Standardele de referință verificate la 2026-12-01

### Sistem ISO GPS

- **ISO 8015:2011** – principii fundamentale GPS; ediția 2 este confirmată ca actuală.
- **ISO 1101:2017** – limbajul simbolurilor și regulile pentru toleranțe de formă, orientare, poziție și bătaie; ediția 4, confirmată în 2022.
- **ISO 5459:2024** – datum-uri și sisteme de datum-uri; ediția 3, publicată în octombrie 2024.
- **ISO 5458:2018** – reguli suplimentare pentru toleranțarea modelelor/pattern-urilor; confirmată în 2023.
- **ISO 2692:2021** – cerințe de material maxim, material minim și reciprocitate; confirmată în 2026.
- **ISO 286-1:2010** – sistemul de toleranțe și ajustaje pentru dimensiuni liniare ale cilindrilor și ale două suprafețe opuse paralele; confirmată în 2026.
- **ISO 22081:2021** – specificații geometrice generale și specificații generale de mărime; confirmată în 2026. A înlocuit ISO 2768-2:1989, care este retrasă.

### Sistem ASME

- **ASME Y14.5-2018 (R2024)** – standardul ASME pentru dimensionare și toleranțare geometrică.
- **ASME Y14.46-2022** – definiții și recomandări pentru definirea produselor fabricate aditiv, incluzând informații relevante pentru proiectare, fabricație și calitate.

Alege sistemul cerut de client/contract și păstrează-l consecvent pe desen. ISO GPS și ASME Y14.5 au concepte înrudite, dar nu sunt interschimbabile în toate regulile și simbolurile.

## 6. Aplicarea în Autodesk Fusion

Documentația Autodesk verificată descrie instrumentele din Drawing workspace:

- Symbols > **Datum Identifier** pentru identificarea caracteristicilor de referință;
- Symbols > **Feature Control Frame** pentru cadre de toleranță;
- **Theoretically Exact** pentru încadrarea unei cote teoretic exacte;
- dialogul de dimensiune pentru toleranțe dimensionale și ajustaje.

Flux recomandat:

1. finalizează geometria și verifică funcția în ansamblu;
2. creează drawing-ul cu standardul ASME sau ISO corect înainte de adăugarea simbolurilor;
3. definește datum-urile și ordinea lor;
4. marchează cotele teoretic exacte/basic;
5. adaugă cadrele geometrice;
6. adaugă toleranțe dimensionale doar pentru caracteristicile de mărime;
7. verifică PDF-ul final și asocierea simbolurilor după modificări ale modelului.

Pentru toleranțe dimensionale, Fusion permite editarea cotei și selectarea tipului de toleranță. Dialogul Fit oferă sistem Hole/Shaft, Clearance/Transition/Interference și clase preferate sau personalizate. Această facilitate calculează/afișează ajustajul nominal selectat; nu demonstrează că imprimanta FDM poate produce acel ajustaj.

**Limită:** documentația Fusion descrie crearea și asocierea simbolurilor, nu un verificator care să valideze automat corectitudinea inginerească a schemei GD&T. Un cadru completat sintactic poate fi funcțional greșit.

## 7. FreeCAD TechDraw: stare verificată în cod și teste

Am inspectat repository-ul oficial **FreeCAD/FreeCAD** la ramura **main**:

- **src/Mod/TechDraw/App/DrawViewBalloon.cpp** definește un obiect Balloon cu text, formă, origine și leader;
- **src/Mod/TechDraw/TDTest/DrawViewBalloonTest.py** verifică adăugarea unui Balloon pe pagină și starea **Up-to-date**;
- **src/Mod/TechDraw/TDTest/DrawViewDimensionTest.py** testează cote de distanță și rază;
- aceste teste nu demonstrează validarea semantică a unui sistem GD&T.

Issue-ul oficial [FreeCAD #29772 – PMI Workbench for 3D ISO GPS / GD&T Workflow](https://github.com/FreeCAD/FreeCAD/issues/29772) este deschis, cu 27 sub-issue-uri și zero marcate complete la data verificării. Propunerea urmărește PMI semantic și STEP AP242; nu trebuie tratată ca funcționalitate deja livrată.

Concluzie: TechDraw poate crea desene și adnotări, dar pentru un flux profesional cu PMI semantic trebuie verificată versiunea exactă și starea implementării. Nu ne bazăm pe workaround-ul Balloon ca pe o implementare completă de GD&T.

## 8. Reguli specifice pentru piesele FDM

1. **Datum-ul vine din funcție, nu din orientarea implicită a modelului.** O față de contact a carcasei, o axă de pivot sau o pereche de ghidaje poate fi datum funcțional.
2. **Separă starea „as-printed” de starea „post-processed”.** Dacă se alezează, frezează sau rectifică o suprafață după imprimare, notează clar starea la care se aplică specificația.
3. **Nu copia clase ISO 286 direct în FDM.** Sistemul ISO 286 definește ajustaje standard pentru caracteristici de mărime; nu este o garanție de capabilitate pentru găuri FDM.
4. **Caracterizează procesul înainte să atribui toleranțe.** Folosește probe repetate, mai multe poziții pe pat, orientări și loturi de material; separă variația procesului de eroarea de măsurare.
5. **Inspectează în același sistem de referință folosit la montaj.** Un șubler ținut liber nu reproduce neapărat modul în care piesa este localizată în ansamblu.
6. **Pentru geometrii mari sau deformabile, proiectează puncte de sprijin/zone de măsurare explicite.** Trei pad-uri, bosaje de măsurare sau găuri de referință pot face verificarea mai repetabilă.
7. **Nu tolera decorul fără funcție.** Pentru suprafețe estetice, specifică doar cerințele de profil/finisaj care contează pentru aspect, asamblare sau curățare.

### Exemple de aplicare

**Suport auto cu placă de fixare:** fața care se așază pe panou devine datum primar; elementul lateral de ghidare devine secundar; opritorul de capăt devine terțiar. Poziția găurilor se raportează la acest sistem. Dacă suprafața de sprijin este imprimată și se deformează, pot fi necesare pad-uri dedicate sau prelucrare ulterioară.

**Suport de lampă comercială:** fața de montaj și axa optică pot fi referințe funcționale. Poziția găurilor și perpendicularitatea axei față de suprafața de montaj pot controla alinierea. Nu se aplică toleranțe geometrice pe toate suprafețele decorative.

## 9. Verificare și acceptare

Înainte de lansarea unei piese:

- verifică dacă datum-urile corespund contactelor reale din ansamblu;
- verifică dacă ordinea datum-urilor elimină gradele de libertate necesare;
- verifică dacă fiecare cadru are o metodă realistă de măsurare;
- verifică dacă dimensiunile de bază/TED sunt coerente cu sistemul de datum;
- verifică dacă modificatorii de material sunt permisi și corect interpretați în standardul ales;
- compară toleranțele cu capabilitatea măsurată a imprimantei/materialului/profilului;
- stabilește regula de decizie ținând cont de incertitudinea măsurării.

Nu se stabilesc valori numerice generice în această fișă. Toleranțele pentru X1 Carbon, P2S, H2D și Dowell DM1220-20 Pro trebuie stabilite separat prin măsurători; nu există aici date experimentale proprii care să justifice valori.

## 10. Surse, versiuni și licențe

### Surse normative și oficiale

- Autodesk Fusion – [Geometric tolerancing symbols](https://help.autodesk.com/cloudhelp/ENU/Fusion-Drawing/files/DWG-SYMBOLS.htm)
- Autodesk Fusion – [Create a feature control frame](https://help.autodesk.com/cloudhelp/ENU/Fusion-Drawing/files/GUID-911E6E93-4001-4789-BE2F-DA97888A3D70.htm)
- Autodesk Fusion – [Create a datum identifier](https://help.autodesk.com/cloudhelp/ENU/Fusion-Drawing/files/GUID-73443250-4D8F-4E34-A179-D1BF6ABE8E5D.htm)
- Autodesk Fusion – [Dimension reference / fits and tolerances](https://help.autodesk.com/cloudhelp/ENU/Fusion-Drawing/files/DWG-REF-DIMENSION-DLG.htm)
- Autodesk Support – [Adding tolerances to dimensions in Fusion drawings, 2026-05-12](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/Adding-tolerances-to-dimension-in-the-Fusion-360-drawing-environment.html)
- ISO – [1101:2017](https://www.iso.org/standard/66777.html)
- ISO – [5459:2024](https://www.iso.org/standard/87855.html)
- ISO – [5458:2018](https://www.iso.org/standard/65559.html)
- ISO – [2692:2021](https://www.iso.org/standard/74592.html)
- ISO – [8015:2011](https://www.iso.org/standard/55979.html)
- ISO – [286-1:2010](https://www.iso.org/standard/45975.html)
- ISO – [22081:2021](https://www.iso.org/standard/72514.html)
- ASME – [Y14.5-2018 (R2024)](https://www.asme.org/codes-standards/find-codes-standards/dimensioning-and-tolerancing)
- ASME – [Y14.46-2022 Product Definition for Additive Manufacturing](https://www.asme.org/codes-standards/find-codes-standards/y14-46-product-definition-additive-manufacturing)
- NIST – [Tolerance Specification and Related Issues for Additively Manufactured Products, 2015](https://www.nist.gov/publications/tolerance-specification-and-related-issues-additively-manufactured-products)
- NIST – [Updated Standard Provides Fundamental 3D-Printing Design Guidance, 2022-06-09](https://www.nist.gov/news-events/news/2022/06/updated-standard-provides-fundamental-3d-printing-design-guidance)

### Licențe și reutilizare

- Textele ISO și ASME sunt publicații protejate prin drepturi de autor; această fișă rezumă concepte și leagă sursele, fără a reproduce tabele sau pagini din standarde.
- FreeCAD core declară LGPL-2.1-or-later; codul inspectat nu a fost copiat în această bibliotecă.
- Repository-ul **FreeCAD/FreeCAD-documentation** este arhivat și declară CC0-1.0; pagina wiki veche despre TechDraw menționează workaround-ul Balloon și avertizează că suportul GD&T era limitat în FreeCAD 0.20. Pentru starea curentă am prioritizat codul, testele și issue-urile din repository-ul principal.
- Repository-ul **malingincur/3D-Design** nu are fișier LICENSE; nu se presupune implicit o licență pentru materialele sale.

---

**Concluzie operațională:** pentru piesele funcționale, schema de datum-uri trebuie să descrie montajul și controlul real. Fusion poate documenta simbolurile, dar decizia GD&T rămâne inginerească. În FDM, orice toleranță numerică trebuie justificată prin capabilitate măsurată și metodă de inspecție.
