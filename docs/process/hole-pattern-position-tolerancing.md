# Poziția găurilor, pattern-uri și toleranțe geometrice 2D/3D

**Fișă:** T01-GDT-02  
**Verificată la:** 2026-12-03  
**Scop:** proiectarea și verificarea modelelor de găuri, pini și prinderi pentru piese FDM, mecanice, auto și produse comerciale.

## 1. Principiul

Un pattern de găuri nu este doar o listă de diametre și coordonate. Funcția sa depinde de:
- diametrul și forma fiecărei găuri;
- poziția axelor față de datum-uri;
- orientarea axelor;
- relația dintre găuri ca grup;
- suprafața de sprijin și modul real de localizare;
- jocul cu șuruburile, pinii sau piesa pereche.

O piesă poate avea fiecare gaură la diametrul corect, dar pattern-ul poate fi deplasat sau rotit suficient cât șuruburile să nu intre simultan.

## 2. ISO 5458:2018 — reguli pentru pattern-uri

**Fapt verificat:** ISO 5458:2018, ediția 3, a fost confirmată în 2023 și rămâne publicată/curentă la verificarea din 2026-12-03. Standardul completează ISO 1101 pentru specificații geometrice aplicate pattern-urilor și combinarea specificațiilor. Include reguli privind pattern-urile și zonele de toleranță grupate prin modificatori precum CZ, CZR și SIM. Nu tratează aplicarea MMR/LMR, care ține de ISO 2692, și nici stabilirea unui datum comun pe baza pattern-ului, tratată în ISO 5459.

Sursă: https://www.iso.org/standard/65559.html

Nu se deduce doar dintr-un simbol CZ că toate găurile au aceeași toleranță individuală și că pattern-ul este controlat în orice mod dorit. Trebuie citită specificația completă conform ediției standardului și desenului aplicabil.

## 3. Separă patru cerințe

Pentru o placă cu patru găuri de montaj, analizează separat:

1. **Mărimea:** diametrul fiecărei găuri și limitele sale.
2. **Poziția:** localizarea fiecărei axe față de sistemul de datum.
3. **Orientarea:** perpendicularitatea axei față de suprafața de montaj sau orientarea comună cerută.
4. **Relația de grup:** dacă distanțele/relatiile dintre găuri trebuie menținute ca pattern rigid ori dacă fiecare gaură are o zonă individuală independentă.

Cotele de bază/TED definesc locațiile teoretice. Ele nu sunt toleranțe dimensionale ±. Toleranța geometrică definește zona admisă.

## 4. Model funcțional pentru un pattern de patru găuri

### Datum-uri

Pentru o placă așezată pe o structură:
- A: planul de sprijin;
- B: reper lateral care împiedică deplasarea transversală;
- C: opritor longitudinal.

Dacă piesa este de fapt centrată de doi pini și sprijinită pe trei pad-uri, sistemul de datum trebuie să reflecte acea interfață, nu o muchie aleasă arbitrar.

### Flux de specificare

1. Definește modul în care piesa se așază și se fixează.
2. Identifică datum-urile funcționale și ordinea lor.
3. Stabilește centrele nominale ale găurilor și cotează-le teoretic exact.
4. Specifică diametrul și toleranța de mărime.
5. Specifică poziția/orientarea necesară, inclusiv relația pattern-ului conform ISO 5458 sau ASME Y14.5 — fără amestecarea convențiilor.
6. Verifică dacă MMC/MMR este justificat de funcția de asamblare și dacă este permis pentru caracteristica respectivă.
7. Definește inspecția: pini, dispozitiv funcțional, mașină de măsurat în coordonate (CMM) sau metodă optică adecvată.

## 5. De ce coordonatele găurilor nu sunt suficiente

Cotarea X/Y a fiecărei găuri poate defini poziții nominale, dar nu comunică automat:
- dacă axele trebuie să fie perpendiculare pe A;
- dacă toate găurile sunt controlate ca un pattern comun;
- dacă există bonus de toleranță la MMC;
- cum se construiește sistemul de referință;
- ce abatere este permisă la relația dintre găuri.

Pentru un ansamblu cu șuruburi, criteriul real este adesea montarea simultană fără forțare, în timp ce piesa este așezată pe datum-urile sale. Un dispozitiv funcțional poate simula această condiție, dar trebuie dimensionat conform regulilor standardului și cu incertitudinea/uzura calibrului luate în calcul.

## 6. Analiza geometrică 2D/3D

Pentru pattern-uri, un model 1D de tolerance stack-up poate rata efectul combinat al deplasării și rotației.

Într-un model 2D simplificat, poziția unui centru poate fi transformată prin:
- translație X/Y;
- rotație în plan;
- eroare locală a poziției găurii.

Pentru un pattern cu coordonate nominale \(p_i\), o aproximație de poziție este:

\[
p_i' = R(\theta)p_i + t + e_i
\]

unde:
- \(R(\theta)\) este matricea rotației în plan;
- \(t\) este deplasarea pattern-ului;
- \(e_i\) este eroarea locală a caracteristicii i.

Pentru o piesă reală, orientarea axelor, planeitatea și contactele pot introduce și efecte 3D. Formula este un model conceptual, nu înlocuiește evaluarea GPS sau simularea completă a contactului.

## 7. Reguli practice pentru FDM

- Nu aplica automat toleranțe ISO 286 găurilor FDM; caracterizează procesul pentru material, imprimantă, orientare, profil și poziție pe pat.
- Nu compensa pattern-ul prin mărirea tuturor găurilor înainte de a verifica datum-urile și eroarea de poziție.
- Dacă găurile sunt pentru șuruburi de trecere, separă diametrul de trecere de poziția axelor.
- Pentru găuri funcționale repetate, proiectează probe cu același pattern și verifică montajul simultan.
- Măsoară poziția centrelor raportat la suprafețele care localizează piesa; măsurarea fiecărei distanțe cu șublerul poate să nu detecteze rotația globală a pattern-ului.
- Dacă se folosește alezare/prelucrare după imprimare, definește referințele și ordinea operațiilor astfel încât pattern-ul final să fie raportat la datum-urile funcționale.
- Evită forțarea șuruburilor pentru a „trage” piesa în poziție: aceasta poate masca neconformitatea și introduce tensiuni reziduale.

### Exemplu auto/mecanic

Suportul unui senzor are trei găuri de fixare. Diametrele sunt corecte, dar pattern-ul este ușor rotit față de baza de sprijin. Șuruburile de margine pot intra, însă al treilea nu se aliniază. Corecția inginerească este să verifici localizarea pattern-ului față de datum-uri și orientarea, nu să mărești arbitrar toate găurile.

### Exemplu comercial

O placă de montaj pentru corp de iluminat are patru găuri. Dacă pattern-ul nu este controlat în raport cu fața de montaj și cu axa optică, corpul se poate fixa, dar poate rămâne înclinat sau decalată față de difuzor. Datum-urile trebuie să urmărească interfața mecanică și cerința estetică.

## 8. Autodesk Fusion

Documentația oficială confirmă:
- Hole poate plasa o singură gaură sau găuri dintr-o schiță;
- geometria poate fi poziționată prin puncte și referințe;
- Drawing permite toleranțe dimensionale și ajustaje;
- cadrul de toleranță și identificatorii datum se adaugă în mediul de desen.

Surse:
- https://help.autodesk.com/cloudhelp/ENU/Fusion-Model/files/GUID-0DFCBD4F-5130-4CC9-B1A7-23C88147752A.htm
- https://help.autodesk.com/cloudhelp/ENU/Fusion-Drawing/files/DWG-REF-DIMENSION-DLG.htm
- https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/Adding-tolerances-to-dimension-in-the-Fusion-360-drawing-environment.html

Notă: modelarea găurilor dintr-o schiță nu înseamnă că desenul are automat o specificație GD&T corectă. Poziția nominală și toleranța funcțională rămân două decizii distincte.

## 9. Starea PMI în FreeCAD — verificare GitHub

La 2026-12-03, issue-ul oficial FreeCAD #29772 privind un flux PMI/GD&T ISO GPS rămâne o propunere deschisă, nu o funcționalitate completă disponibilă. Sub-issue-ul #29797 descrie exportul PMI semantic în STEP AP242 și cere teste de round-trip; #29796 descrie importul PMI. Issue-ul părinte menționează explicit validarea cu modele PMI NIST.

Surse:
- https://github.com/FreeCAD/FreeCAD/issues/29772
- https://github.com/FreeCAD/FreeCAD/issues/29796
- https://github.com/FreeCAD/FreeCAD/issues/29797
- https://github.com/FreeCAD/FreeCAD/issues/19795

Consecință: nu presupune că un fișier STEP exportat dintr-o versiune FreeCAD păstrează semantic datum-urile și toleranțele. Testează importul/exportul în ambele sisteme și inspectează PMI, nu doar geometria solidului.

## 10. Fapte, recomandări și ipoteze

**Fapte verificate**
- ISO 5458:2018 este ediția publicată și confirmată în 2023.
- Standardul tratează pattern-uri și specificații geometrice combinate, complementar ISO 1101.
- Fusion documentează Hole, toleranțe dimensionale și ajustaje în drawing.
- PMI semantic STEP AP242 este încă subiectul unor issue-uri deschise în FreeCAD la data verificării.

**Recomandări inginerești**
- Proiectează pattern-ul din datum-uri funcționale.
- Separă mărimea, poziția, orientarea și relația de grup.
- Verifică montarea simultană cu un dispozitiv reprezentativ.
- Folosește worst-case când montajul trebuie garantat fără ipoteze statistice.

**Necesită măsurare/test**
- abaterea reală a poziției găurilor pe X1C, P2S, H2D și Dowell;
- repetabilitatea între imprimări și poziții pe pat;
- efectul orientării și al contracției;
- jocul efectiv cu șuruburile/pinii folosiți;
- dacă un calibru imprimat poate fi suficient de stabil și repetabil pentru verificarea internă.

## 11. Licențe și utilizare

Standardele ISO sunt documente protejate de copyright; această fișă rezumă concepte și nu reproduce tabele sau pagini normative. Pentru utilizarea contractuală trebuie consultată ediția licențiată aplicabilă.

Documentația Autodesk este proprietară. Issue-urile FreeCAD sunt publice; nu s-a copiat cod. Repository-ul bibliotecii 3D-Design nu are încă fișier LICENSE, deci nu se presupune o licență implicită pentru conținutul său.

## 12. Surse

- ISO 5458:2018: https://www.iso.org/standard/65559.html
- ISO 1101:2017: https://www.iso.org/standard/66777.html
- ISO 5459:2024: https://www.iso.org/standard/878ಿತ್ತು.html
- Autodesk Fusion — Hole: https://help.autodesk.com/cloudhelp/ENU/Fusion-Model/files/GUID-0DFCBD4F-5130-4CC9-B1A7-23C88147752A.htm
- Autodesk Fusion — Dimension reference: https://help.autodesk.com/cloudhelp/ENU/Fusion-Drawing/files/DWG-REF-DIMENSION-DLG.htm
- FreeCAD PMI proposal: https://github.com/FreeCAD/FreeCAD/issues/29772
- FreeCAD STEP AP242 export: https://github.com/FreeCAD/FreeCAD/issues/29797
