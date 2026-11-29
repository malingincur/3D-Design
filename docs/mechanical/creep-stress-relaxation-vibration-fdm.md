# Fluaj, relaxarea tensiunii și slăbirea la vibrații în îmbinări FDM

**Fișă:** M01-MEC / T01 / F01 / PRT01  
**Revizie:** 2026-11-29  
**Scop:** diferențierea fluajului polimerului, relaxării tensiunii și slăbirii filetului la vibrații; reguli de proiectare și protocol comparativ pentru piese FDM.  
**Statut:** sinteză inginerească și protocol de screening. Nu este o calificare de produs și nu furnizează sarcini admisibile.

## 1. Trei fenomene diferite

| Fenomen | Condiție de încărcare | Ce se măsoară | Efect tipic în îmbinare |
|---|---|---|---|
| Fluaj (creep) | Sarcină/tensiune aproximativ constantă | Deformația în timp | Boss-ul, peretele sau piesa comprimată se deformează lent |
| Relaxarea tensiunii | Deformație/distanță menținută aproximativ constantă | Forța/tensiunea în timp | Scade forța de strângere chiar dacă șurubul nu s-a rotit |
| Slăbire la vibrații | Încărcare ciclică, adesea cu alunecare transversală | Preîncărcarea reziduală, rotația relativă și ciclurile | Șurubul/piulița se pot roti și preîncărcarea se poate pierde |

Acestea nu sunt sinonime și nu se validează printr-un singur test. Într-o îmbinare cu polimer FDM pot apărea simultan: relaxarea materialului comprimat sub capul șurubului/șaibă, tasarea suprafețelor de contact, deformarea boss-ului și slăbirea prin alunecare transversală.

**Distincție esențială:** scăderea forței de strângere nu dovedește că șurubul s-a deșurubat. Pentru diagnostic trebuie măsurate separat forța reziduală și rotația relativă.

## 2. Dovezi experimentale pentru FDM

### 2.1 Fluaj PETG — studiu publicat la 29 iulie 2025

Stankevics et al., *Viscoelastic Creep of 3D-Printed Polyethylene Terephthalate Glycol Samples*, Polymers 17(15), 2075, DOI 10.3390/polym17152075.

Configurația experimentului:
- filament PETG Devil Design, diametru 2,85 mm;
- Ultimaker S5, duză 0,4 mm, Cura 4.9.1;
- 235 °C duză, 85 °C pat, strat 0,1 mm, viteză 20 mm/s;
- trasee Lines, 100% infill, fără shell/top/bottom, toate traseele într-o singură direcție;
- epruvete 120 mm × 3 mm × 10 mm, cu trasee orientate în două direcții în planul piesei;
- testare în mediu uscat, 21,3 ± 0,3 °C și 39 ± 1% RH;
- teste scurte de 5 h urmate de 15 h recuperare; teste lungi de 20 h.

Rezultate relevante raportate de autori:
- rezistența la tracțiune a epruvetelor cu trasee pe axa principală X: 50,44 ± 0,09 MPa; pe direcția Y: 22,48 ± 4,61 MPa;
- la tensiuni sub 50% din rezistența epruvetei, concluzia studiului raportează până la aproximativ 1% deformație suplimentară pentru X și 0,6% pentru Y în 5 h;
- la 50% din rezistență, deformația de fluaj după 5 h a fost aproximativ 5% din deformația elastică instantanee; după 20 h s-a dublat;
- la 70% din rezistență, răspunsul a devenit mai pronunțat neliniar și diferit între direcții.

**Limită de interpretare:** X și Y sunt direcții ale traseelor în planul epruvetei, nu comparația clasică între XY și Z/build orientation. Probele au avut trasee unidirecționale și 100% infill; nu reprezintă un perete cu mai multe contururi, un boss real sau un profil Bambu. PETG-ul și procesul nu sunt identice cu materialele și imprimantele noastre. Nu transfera MPa sau procentele ca valori admisibile de proiectare.

### 2.2 Relaxarea tensiunii PLA — studiu publicat în 2023

Tüfekci et al., *Stress relaxation of 3D printed PLA of various infill orientations under tensile and bending loadings*, Journal of Applied Polymer Science, DOI 10.1002/app.54463.

Studiul a testat PLA FDM în tracțiune și încovoiere la orientări de trasee 0°, ±45° și 90°. În configurația testată:
- ±45° a prezentat cea mai mică relaxare atât la tracțiune, cât și la încovoiere;
- încovoierea a produs o relaxare mai mare decât tracțiunea;
- relaxarea raportată pentru ±45° a fost 12,40% la tracțiune și 16,23% la încovoiere;
- autorii au identificat pentru modelul lor un interval de testare a relaxării de aproximativ 750–20.000 s.

Aceste procente nu sunt proprietăți generale ale PLA și nu înseamnă că ±45° este automat orientarea optimă pentru orice piesă: geometria, traseele de perimetru, temperatura, nivelul de deformare și modul de încărcare diferă între componente.

### 2.3 Efectul temperaturii

Dogan (2022), *Short-term Creep Behaviour of Different Polymers Used in Additive Manufacturing under Different Thermal and Loading Conditions*, Strojniški vestnik 68(7–8), 451–460, DOI 10.5545/sv-jme.2022.191.

Au fost comparate ABS, CPE, PLA, TPLA, PC și nylon la 25 °C, 40 °C și 60 °C și la niveluri de tensiune de 10 și 20 MPa. Autorul raportează că materialul, temperatura și nivelul încărcării au influențat semnificativ fluajul.

Consecință: o valoare de rezistență la temperatura camerei nu este suficientă pentru o piesă încărcată continuu într-un habitaclu auto, lângă o sursă de căldură sau într-un corp de iluminat închis.

## 3. Standarde și domeniu de aplicare

| Referință | Domeniu | Ce putem prelua |
|---|---|---|
| ASTM D2990-17(2025), activă | Fluaj și fluaj până la rupere în tracțiune, compresiune și încovoiere pentru materiale plastice | Principiul măsurării deformației în timp în condiții de mediu controlate |
| ISO 899-1 și ISO 899-2 | Fluaj la tracțiune și încovoiere | Metode relevante, dar conținutul diferă de ASTM D2990; rezultatele nu se compară direct între standarde |
| DIN 65151:2002-08, listată ca actuală | Test dinamic al comportării elementelor de asigurare la solicitare transversală | Test comparativ al comportării la slăbire în condiții definite |
| NASA RP-1228 (1990) | Manual de proiectare a elementelor de fixare: preîncărcare, cuplu, metode de blocare, șaibe, oboseală și inserții | Fundamente de proiectare a îmbinărilor filetate; nu este specific FDM |

ASTM D2990 este disponibilă contra cost; pagina publică indică ediția activă D2990-17(2025). Nu se reproduce textul standardului în această fișă.

DIN 65151 este în germană și contra cost. Descrierea publică a standardului precizează că rezultatul depinde de parametrii de test și nu oferă o garanție absolută pentru comportarea în exploatare; scopul este comparația elementelor de asigurare în condiții definite.

NASA RP-1228 este publicat de NASA și pagina NTRS indică „Public Use Permitted”. Folosirea manualului nu transformă o piesă FDM într-o îmbinare calificată.

## 4. Implicații pentru proiectarea îmbinărilor FDM

### 4.1 Scăderea preîncărcării fără rotirea șurubului

Într-o îmbinare clasică, șurubul întinde elementele de fixare și comprimă piesele strânse. Dacă plasticul din zona de sprijin se deformează lent, grosimea efectivă a pachetului se poate modifica, iar preîncărcarea scade. Șurubul poate rămâne în aceeași poziție unghiulară.

Măsuri de proiectare de evaluat:
1. mărește suprafața de sprijin sub capul șurubului sau șaibă, pentru a reduce presiunea locală;
2. evită pereți subțiri și boss-uri izolate care se pot ovaliza sau înclina;
3. folosește nervuri și racordări pentru a transmite efortul către corpul piesei;
4. evită strângerea directă pe o zonă decorativă subțire;
5. dacă este justificat, introdu un distanțier/bucșă metalică de compresiune care limitează tasarea polimerului;
6. dimensionează lungimea distanțierului după stack-up-ul real: prea lung poate împiedica strângerea pieselor, prea scurt permite comprimarea și fluajul plasticului;
7. verifică dacă șaiba, bucșa sau inserția nu creează o concentrație nouă de tensiune.

Un limitator metalic de compresiune nu elimină automat fluajul întregii piese; el schimbă traseul forței și trebuie validat în ansamblul complet.

### 4.2 Slăbirea la vibrații

Cercetările privind testul Junker arată importanța deplasării transversale relative dintre piesele strânse. Dacă interfața alunecă, elementele filetate pot pierde preîncărcarea și se pot roti.

Reguli inginerești:
- nu te baza exclusiv pe frecarea dintre două suprafețe FDM pentru preluarea forțelor laterale;
- folosește umeri, chei, locașuri, pini sau alte elemente geometrice de poziționare pentru a prelua forfecarea, dacă aplicația o cere;
- proiectează șurubul în principal pentru strângere, nu ca singur element de ghidare laterală într-un perete plastic subțire;
- o piuliță autoblocantă sau un element de blocare nu compensează o îmbinare care alunecă excesiv;
- nu presupune compatibilitatea adezivilor de blocare a filetului cu polimerul; verifică atacul chimic și fisurarea sub tensiune pentru materialul concret.

DIN 65151 este un test comparativ al elementelor de asigurare, nu o demonstrație a duratei de viață a unei carcase sau a unui suport auto.

## 5. Exemple de aplicare

### Piese auto și mecanice
- suporturi de senzori sau accesorii: verifică preîncărcarea în timp și deplasarea transversală;
- capace și carcase demontabile: urmărește scăderea forței de strângere și apariția jocului după cicluri termice;
- cleme și clipsuri menținute în deformare: evaluează relaxarea forței de revenire și pierderea retenției;
- piese din habitaclu: temperatura reală a zonei și durata sarcinii trebuie măsurate;
- piese din compartimentul motor, direcție, frânare sau alte zone de siguranță: nu se califică doar printr-un test maker; necesită analiză și validare inginerească specifică aplicației.

### Produse comerciale
- brațe de lampă și suporturi articulate: deformarea lentă poate schimba poziția și unghiul;
- mobilier modular și îmbinări demontabile: tasarea sub șaibă poate produce joc;
- suporturi de raft sau perete: încărcarea permanentă impune evaluarea fluajului, nu doar a rezistenței inițiale;
- carcase decorative: de obicei sarcina este mică, dar șuruburile prea strânse pot deforma local plasticul și pot crea fisuri.

## 6. Protocol de screening pentru atelier

Nu este o procedură de conformitate ASTM/DIN. Este un plan intern de comparație între material, imprimantă și geometrie.

### 6.1 Test de fluaj la sarcină aproximativ constantă
1. imprimă epruvete identice și măsoară secțiunea reală;
2. aplică o sarcină cunoscută pe direcția de interes;
3. măsoară lungimea/deplasarea inițială și la intervale stabilite;
4. înregistrează temperatura și umiditatea;
5. descarcă și măsoară recuperarea după o perioadă definită.

Deformația inginerească:
`epsilon(t) = [L(t) - L0] / L0`

### 6.2 Test de relaxare a îmbinării la deplasare impusă
1. construiește un stack-up reprezentativ cu șurub, inserție/piuliță, șaibă și două piese FDM;
2. aplică aceeași deplasare inițială sau aceeași procedură de strângere pentru toate probele;
3. măsoară direct forța de strângere inițială F0 și forța reziduală F(t);
4. păstrează geometria și temperatura constante;
5. urmărește și rotația relativă a șurubului, pentru a separa relaxarea materialului de deșurubare.

Retenția forței:
`R(t) = F(t) / F0`

Pierderea relativă:
`Loss(t) = 1 - F(t) / F0`

Cuplul aplicat singur nu este o măsură suficientă a preîncărcării, deoarece frecarea din filet și de sub cap variază. Când este posibil, măsoară forța cu un senzor/load washer adecvat.

### 6.3 Test de vibrație transversală
- fixează ansamblul într-un dispozitiv cu deplasare transversală controlată;
- măsoară preîncărcarea reziduală și unghiul de rotație al șurubului/piuliței;
- notează amplitudinea deplasării, frecvența, preîncărcarea inițială, temperatura și numărul de cicluri;
- compară arhitecturi identice cu și fără element de blocare;
- nu declara testul conform DIN 65151 decât dacă aparatura, epruveta și procedura respectă standardul integral.

### 6.4 Matrice recomandată
Pentru screening intern: minimum 3 replici pe variantă, cu același lot de filament și aceeași condiționare. Intervalele 1 h, 5 h, 24 h și 168 h pot fi folosite ca puncte de observație de atelier; nu sunt intervale impuse de ASTM sau DIN.

Testează separat:
- X1 Carbon;
- fiecare P2S;
- H2D;
- Dowell DM1220-20 Pro, duză 1,6 mm.

Păstrează un jurnal cu imprimanta, duza, materialul și lotul, uscarea, orientarea, stratul, lățimea traseului, numărul de pereți, infill, temperatura de test, sarcina și rezultatele. Nu combina rezultate între imprimante fără verificarea repetabilității.

## 7. Instrumente software și limitele simulării

- **Fusion:** folosește CAD parametric pentru stack-up, boss, nervuri, șaibe și distanțiere; păstrează parametrii măsurabili.
- **Bambu Studio:** inspectează traseele efective în zona boss-ului, a găurilor și a pereților; preview-ul este necesar pentru a confirma că secțiunea CAD are material depus continuu.
- **Python/Excel:** prelucrează CSV-ul de forță/deplasare/timp, calculează strain, retenția forței, media și deviația standard.
- **FEA:** analiza statică liniară nu prezice singură fluajul sau relaxarea. Este nevoie de date de material dependente de timp/temperatură și de un model viscoelastic/viscoplastic adecvat, calibrat pe epruvete imprimate în aceeași configurație.

## 8. Audit GitHub: aparat DIY de testare

Repository inspectat: [tm-mech/diy-tensile-tester](https://github.com/tm-mech/diy-tensile-tester).

Ce este documentat public:
- aparat de tracțiune desktop pentru epruvete FDM, prezentat ca proiect pentru ISO 527;
- actuator cu motor pas cu pas și șurub cu bile;
- celulă de sarcină 100 kg cu HX711, accelerometru ADXL345 și jurnalizare CSV;
- firmware cu control de deplasare, limită de forță și detectarea pierderii de pași;
- codul vizibil în `software/test.py` calculează deplasarea din numărul de pași și aplică un factor de calibrare forței;
- README descrie o corecție de complianță a cadrului printr-o probă cu bară rigidă și o tabelă de corecție.

Limitări identificate în snapshot-ul public:
- achiziția descrisă este la 10 Hz, adecvată pentru unele teste lente, dar nu suficientă pentru a caracteriza fără verificare fenomene dinamice rapide;
- deplasarea din numărul de pași nu înlocuiește un extensometru măsurat direct pe epruvetă;
- structura vizibilă nu arată un director dedicat de teste automate;
- pagina Issues arată zero issue-uri deschise, ceea ce nu reprezintă validare tehnică;
- nu am identificat un fișier LICENSE în lista rădăcinii repository-ului; nu reutilizăm codul sau CAD-ul fără clarificarea licenței.

Concluzie de proiectare a unui viitor stand intern: măsoară direct forța și deplasarea epruvetei/îmbinării, calibrează complianța dispozitivului și verifică deriva senzorilor pe durate lungi. Un accelerometru poate ajuta la diagnosticarea vibrației, dar nu înlocuiește măsurarea preîncărcării.

## 9. Surse, versiuni și licențe

1. Stankevics et al. (2025), PETG creep, Polymers 17(15), 2075: https://doi.org/10.3390/polym17152075 — articol open access CC BY 4.0; valorile de test sunt specifice epruvetelor și procesului publicat.
2. Tüfekci et al. (2023), PLA stress relaxation, Journal of Applied Polymer Science: https://doi.org/10.1002/app.54463 — articol open access; licența exactă nu a fost stabilită din pagina consultată; se citează, nu se reutilizează grafice/tabele.
3. Dogan (2022), creep în șase materiale AM la 25/40/60 °C: https://doi.org/10.5545/sv-jme.2022.191 — CC BY 4.0 conform paginii revistei.
4. ASTM D2990-17(2025), pagina oficială și status activ: https://store.astm.org/standards/d2990 — standard contra cost; se folosește doar descrierea publică a domeniului, fără reproducerea conținutului.
5. DIN 65151:2002-08, status CURRENT la DIN Media: https://www.dinmedia.de/en/standard/din-65151/51636949 — standard contra cost, limba germană.
6. NASA RP-1228, *Fastener Design Manual* (1990): https://ntrs.nasa.gov/citations/19900009424 — lucrare guvernamentală SUA, pagina NASA indică Public Use Permitted.
7. GitHub, tm-mech/diy-tensile-tester: https://github.com/tm-mech/diy-tensile-tester — repository public, 11 commit-uri afișate la audit, zero issue-uri deschise; licență neidentificată, fără reutilizare de cod/CAD.

## 10. Concluzie de proiectare

Pentru o îmbinare FDM solicitată permanent, întrebarea nu este doar „ce șurub ține?”, ci:
- câtă preîncărcare se pierde în timp;
- câtă deformare permanentă apare sub sarcină;
- dacă suprafețele alunecă transversal;
- dacă șurubul se rotește sau doar se relaxează polimerul;
- cum se schimbă comportarea la temperatura reală de utilizare.

Înainte de producție, califică ansamblul complet, nu doar filamentul sau o epruvetă generică. Pentru piese auto de siguranță și componente structurale, testul maker nu înlocuiește proiectarea și validarea inginerească specifică aplicației.
