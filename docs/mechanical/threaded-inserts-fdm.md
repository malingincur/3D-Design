# Inserții filetate heat-set în piese FDM

**Fișă:** M01-MEC / C01 / T01 / F01 / G01 / PRT01  
**Revizie:** 2026-11-27  
**Scop:** proiectarea locașurilor, bosajelor și procesului de montare pentru inserții filetate metalice introduse termic în piese FDM.  
**Statut:** sinteză inginerească preliminară; dimensiunile și valorile de proces sunt specifice inserției, filamentului, imprimantei și geometriei testate. Nu este o calificare de produs.

## 1. Distincții esențiale

### 1.1 Heat-set nu înseamnă orice inserție filetată

- **Heat-set / thermal insert:** inserție metalică, de regulă alamă, încălzită și introdusă într-o gaură dintr-un termoplastic. Plasticul se înmoaie local, curge în canelurile/knurl-urile exterioare și se rigidizează la răcire.
- **Ultrasonic insert:** geometrie destinată instalării prin vibrații ultrasonice; plasticul este plastifiat local și intră în subdecupajele inserției.
- **Press-in / cold-pressed:** inserție cu geometrie proprie, proiectată să intre într-o gaură fără topirea plasticului. Nu se dimensionează și nu se instalează ca un heat-set.
- **Molded-in:** inserție plasată în matriță în timpul injecției; nu este procesul folosit la o piesă FDM deja imprimată.

SPIROL descrie separat inserțiile heat/ultrasonic și inserțiile press-in. Pentru press-in, knurl-urile elicoidale sunt proiectate să asigure rezistență la rotație și smulgere fără încălzirea plasticului. Nu se substituie o familie cu alta doar pentru că ambele au filet M3/M4 etc.

### 1.2 Mărimea filetului nu definește corpul inserției

„M3” identifică filetul interior nominal, nu diametrul exterior al inserției, diametrul pilotului, lungimea sau diametrul găurii din plastic. Două inserții M3 de la producători diferiți pot avea geometrii exterioare diferite.

În CAD se pornește de la codul exact al produsului și desenul/CAD-ul producătorului. Nu se deduce gaura din diametrul șurubului.

## 2. Principiul mecanic și moduri de defectare

Retenția provine din plasticul care se solidifică în jurul profilului exterior al inserției. Performanța depinde simultan de:

- geometria și rugozitatea exterioară a inserției;
- diametrul real al găurii după imprimare;
- adâncimea de instalare și volumul de plastic deplasat;
- grosimea și continuitatea materialului din jurul inserției;
- materialul, orientarea straturilor și calitatea fuziunii între trasee;
- temperatura, presiunea și perpendicularitatea instalării;
- cuplul șurubului, sarcina axială, vibrațiile și temperatura în serviciu.

Moduri tipice de defectare:

| Defect | Cauze probabile de investigat |
|---|---|
| Inserția se rotește | gaură prea mare, angajare insuficientă a knurl-urilor, boss slab, cuplu excesiv |
| Inserția se smulge axial | lungime/angajare insuficientă, gaură prea mare, perete slab, sarcină axială prea mare |
| Boss-ul crapă la montaj | gaură prea mică, perete insuficient, presiune/temperatură excesivă, discontinuitate între trasee |
| Inserția se înclină | ghidare slabă, vârf nepotrivit, instalare manuală fără perpendicularitate |
| Apare o bavură sub inserție | plastic deplasat în exces, gaură prea mică sau geometrie de intrare nepotrivită |
| Șurubul pare strâns, dar piesele rămân libere | șurubul ajunge în fundul găurii înainte să strângă ansamblul („bottoming/jack-out”) |
| Filetul se blochează | plastic ajuns în filet, inserție montată prea adânc, bavură sau contaminare |

Pull-out, torque-out și rezistența la cicluri sunt proprietăți diferite. Un filet care acceptă șurubul corect nu demonstrează că inserția este bine ancorată în piesa FDM.

## 3. Geometria locașului și a boss-ului

### 3.1 Parametri CAD de păstrat separat

- \`insert_part_number\` — codul exact al inserției;
- \`thread_designation\` și \`thread_pitch\` — filetul interior;
- \`insert_length\` — lungimea corpului;
- \`insert_body_diameter\` — diametrul exterior relevant;
- \`insert_pilot_diameter\` — diametrul pilotului/centratorului;
- \`insert_bore_diameter_CAD\` — diametrul desenat al găurii FDM;
- \`insert_bore_depth\` — adâncimea găurii;
- \`boss_min_wall\` — grosimea minimă de material indicată de producător;
- \`boss_outer_diameter\` — diametrul exterior al boss-ului;
- \`mating_clearance_hole\` — gaura șurubului din piesa pereche;
- \`screw_length\` și \`screw_engagement\` — lungimea șurubului și angajarea efectivă.

Nu folosi același parametru pentru gaura inserției și gaura de trecere a șurubului din piesa pereche.

### 3.2 Valori publicate pentru o familie concretă

Fișa CNC Kitchen „Dimensions & Design Guidelines” publică următoarele valori pentru propria familie de inserții. Sunt dimensiuni de catalog ale acelei familii, nu valori universale pentru toate inserțiile M3/M4/M5.

| Inserție CNC Kitchen | Lungime L | Ø corp D1 | Ø gaură D2 | Perete minim W |
|---|---:|---:|---:|---:|
| M3 × 5,7 | 5,7 mm | 4,6 mm | 4,0 mm | 1,6 mm |
| M4 × 8,1 | 8,1 mm | 6,3 mm | 5,7 mm | 2,1 mm |
| M5 × 9,5 | 9,5 mm | 7,1 mm | 6,5 mm | 2,6 mm |

Pentru un boss cilindric concentric, un diametru exterior geometric minim rezultat din tabel este:

\`D_boss = D2 + 2W\`

Rezultă 7,2 mm pentru exemplul M3, 9,9 mm pentru M4 și 11,7 mm pentru M5. Aceste rezultate sunt simple derivări geometrice din valorile tabelului CNC Kitchen; nu sunt dimensiuni de rezistență garantată și nu includ nervuri, excentricitate, sarcini, toleranțe sau variații FDM.

### 3.3 Două recomandări de adâncime care nu trebuie amestecate

- Pentru inserțiile FDM CNC Kitchen, ghidul lor recomandă în general un locaș orb cu aproximativ 1 mm mai adânc decât lungimea inserției.
- Pentru inserții heat/ultrasonic din ghidul SPIROL pentru componente din plastic turnate, adâncimea minimă recomandată este lungimea inserției plus două pasuri de filet.

Aceste recomandări provin din familii și procese diferite. Se aplică desenul producătorului inserției concrete. În orice caz, șurubul nu trebuie să ajungă în fundul găurii înainte să realizeze strângerea ansamblului.

### 3.4 Boss-ul și sprijinul local

SPIROL indică pentru componentele plastice turnate un diametru optim orientativ al boss-ului de aproximativ 2–3 ori diametrul inserției, cu multiplicatorul relativ descrescând la inserții mai mari. Ghidul avertizează și asupra liniilor de sudură slabe și recomandă nervuri când este nevoie.

Acesta este un reper pentru proiectarea pieselor din plastic turnat, nu o regulă dimensională de transfer direct la FDM. Pentru FDM se pornește de la desenul inserției și se validează boss-ul imprimat.

Recomandări inginerești:
1. leagă boss-ul de un perete sau de o bază suficient de rigidă; evită un cilindru subțire izolat;
2. folosește racordări la baza boss-ului și nervuri dacă geometria permite;
3. păstrează material continuu în jurul găurii; verifică traseele reale din slicer, nu doar volumul CAD;
4. evită plasarea foarte aproape de o muchie liberă fără test de fisurare;
5. proiectează suprafața de sprijin astfel încât capul șurubului/șaiba să nu strivească local peretele;
6. dacă inserția are flanșă sau pilot, verifică și geometria piesei pereche pentru a preveni tragerea inserției prin gaură.

### 3.5 Gaură dreaptă, conică sau teșită?

Pentru inserțiile CNC Kitchen FDM, recomandarea lor uzuală este gaură dreaptă, fără conicitate și, în mod normal, fără teșire la intrare. Alte ghiduri de makerspace recomandă o teșire mică pentru centrare. Nu există o regulă comună pentru toate geometriile: urmează desenul și instrucțiunile producătorului inserției folosite.

## 4. Ce arată testul experimental CNC Kitchen din 2026

Articolul „Are Our Heat-Set Insert Datasheets Wrong?” descrie un test pe aproape 50 de inserții M3, cu diametre CAD între 3,6 și 4,6 mm. Probele au fost imprimate pe Prusa CORE One L din PolySonic PLA; autorul menționează trei probe pentru fiecare diametru și testare axială cu mașină de tracțiune.

În configurația testată:
- găurile imprimate au ieșit aproximativ 0,25 mm sub dimensiunea CAD;
- găurile mai mici au avut retenție axială mai mare, dar montajul a produs bavură și a fost mai dificil;
- 4,2 mm în CAD a permis prepoziționarea inserției și a evitat bavura observată în acea configurație;
- retenția la 4,2 mm CAD a fost aproximativ 90% din maximul testat;
- autorul raportează valori medii în jur de 1.400 N pentru găurile mici din setul său de probe.

**Interpretare corectă:** 4,2 mm nu este „gaura universală M3”. Este rezultatul unui anumit insert, material, imprimantă, orientare, profil și dispozitiv de test. Valoarea nu se transferă automat la X1 Carbon, P2S, H2D, Dowell sau la alt filament.

Acest test este valoros deoarece măsoară compromisul dintre ușurința instalării și rezistența la smulgere, în loc să aleagă diametrul doar după o regulă geometrică.

## 5. Procesul de instalare

1. Confirmă codul inserției și măsoară lungimea, diametrul corpului și diametrul pilotului.
2. Imprimă o epruvetă cu o serie de găuri în jurul dimensiunii recomandate de producător. Pentru screening, pași de 0,1 mm pot evidenția sensibilitatea; nu sunt o toleranță de produs.
3. Folosește același material, lot, uscare, orientare, număr de pereți și profil de slicer ca la piesa finală.
4. Verifică gaura după imprimare; nu presupune că diametrul CAD este diametrul fizic.
5. Folosește un vârf dedicat diametrului inserției și o presă/ghidaj vertical când este posibil. Axa inserției trebuie menținută perpendiculară pe suprafața de montaj.
6. Temperatura se setează conform instrucțiunilor producătorului inserției și materialului. CNC Kitchen recomandă pentru propriile inserții o pornire în zona de 10–20 °C peste temperatura de imprimare; ruthex indică pentru propriile produse aproximativ 10–15 °C peste temperatura hotend-ului filamentului. Acestea sunt puncte de pornire specifice produselor, nu setări universale. Temperatura afișată de stația de lipit nu garantează temperatura reală a vârfului sub sarcină.
7. Aplică presiune axială controlată și lentă; nu lovi inserția cu ciocanul.
8. O metodă publicată de CNC Kitchen este introducerea termică până la aproximativ 90%, apoi așezarea ultimului segment cu o suprafață plană, pentru a controla poziția finală.
9. Verifică dacă partea superioară este la nivelul cerut de desen și dacă plasticul nu a intrat în filet.
10. Lasă ansamblul să se răcească înainte de strângerea șurubului sau de testele de rezistență.

Atenție la arsuri și fum: folosește suprafață liberă, ventilație adecvată și scule cu mâner izolat; nu atinge vârful sau inserția încălzită.

## 6. Protocol de testare pentru imprimantele urmărite

### 6.1 Epruvetă dimensională

Creează un coupon cu:
- o serie de găuri cu diametre CAD incrementate în jurul valorii din fișa inserției;
- găuri cu axa verticală și orizontală, dacă piesa finală va folosi ambele orientări;
- boss-uri cu grosimi diferite, păstrând aceeași gaură;
- o suprafață de referință pentru verificarea perpendicularității și a nivelului inserției.

Pentru un screening inițial, trei replici pe variantă sunt utile pentru a observa variația; nu constituie un plan statistic de calificare.

### 6.2 Teste funcționale

Înregistrează separat:
- forța de instalare sau observațiile de presiune/temperatură;
- perpendicularitatea și adâncimea inserției;
- forța axială de smulgere (pull-out);
- cuplul la care inserția începe să se rotească (torque-out);
- cuplul de strângere al șurubului fără bottoming;
- numărul de cicluri de montare/demontare;
- fisuri, deformare permanentă, bavură, bulging și deteriorarea filetului.

Testul axial trebuie să tragă pe axa inserției și să fixeze epruveta fără să introducă o solicitare parazită. Testul de torque-out trebuie să măsoare rotația inserției față de plastic, nu doar ruperea șurubului.

### 6.3 Matricea de proces

Calibrează separat:
- Bambu Lab X1 Carbon;
- fiecare dintre cele două Bambu Lab P2S;
- Bambu Lab H2D;
- Dowell DM1220-20 Pro cu duză de 1,6 mm.

Păstrează același lot de filament și același profil numai când comparația urmărește imprimanta. Când schimbi materialul, repetă testul. În Bambu Studio verifică traseele de perete în jurul boss-ului, golurile, cusătura și continuitatea materialului. La Dowell, geometria trebuie verificată special în previzualizarea traseelor: o grosime minimă publicată pentru o inserție nu garantează că boss-ul va fi suficient de robust cu o duză de 1,6 mm.

### 6.4 Jurnal minim

\`printer\`, \`nozzle\`, \`material\`, \`material_lot\`, \`drying\`, \`slicer_profile\`, \`layer_height\`, \`line_width\`, \`wall_count\`, \`infill\`, \`orientation\`, \`insert_part_number\`, \`CAD_hole_diameter\`, \`measured_hole_diameter\`, \`installation_temperature\`, \`installation_tool\`, \`insertion_depth\`, \`pull_out_force\`, \`torque_out\`, \`cycle_count\`, \`failure_mode\`.

## 7. CAD parametric în Fusion

1. Creează un component pentru inserția reală sau importă modelul CAD al producătorului numai ca referință geometrică.
2. Definește user parameters pentru lungime, diametrul pilotului, diametrul găurii, adâncime, grosimea minimă și diametrul boss-ului.
3. Modelează boss-ul și nervurile ca operații parametric separate.
4. Folosește Hole cu tipul **Simple** pentru locașul inserției. Nu selecta **Tapped** pentru gaura din plastic: filetul funcțional este în inserția metalică.
5. Pentru șurubul care trece prin componenta pereche, folosește un clearance hole separat, dimensionat după șurub și cerința de asamblare.
6. Păstrează în timeline operațiile pentru boss, racordări, nervuri și gaură astfel încât dimensiunile să poată fi schimbate fără remodelare.
7. Creează configurații pentru variantele de inserție sau pentru epruveta de calibrare.

Autodesk Fusion permite definirea găurilor simple, de trecere, counterbore și countersink, precum și a găurilor filetate. Pentru locașul heat-set, gaura simplă este de regulă operația relevantă; filetul nu se modelează în plastic.

## 8. Standarde: ce reglementează și ce nu

- **ISO 261:1998** — planul general al filetelor metrice ISO; pagina ISO indică faptul că ediția a fost confirmată în 2024 și rămâne curentă.
- **ISO 965-1:2026, ediția 5** — sistemul de toleranțe pentru filetele metrice generale conform ISO 261; publicată în aprilie 2026 și înlocuiește ediția ISO 965-1:2013. Este relevantă pentru filetul metalic interior al inserției și șurubul pereche, nu pentru diametrul locașului din plastic.
- **ISO 273:1979** — diametre de găuri de trecere pentru șuruburi și șuruburi filetate; ediția este confirmată în 2024. Se aplică găurii de trecere din piesa pereche, nu găurii în care se topește inserția.

Nu se copiază tabele complete din standarde. Se consultă ediția licențiată aplicabilă atunci când desenul contractual cere o clasă de toleranță sau o gaură standardizată.

## 9. Aplicabilitate

### Piese auto și mecanice
- carcase și suporturi demontabile;
- capace de service și panouri de acces;
- suporturi de cabluri, senzori și accesorii;
- componente de ornament unde șurubul trebuie demontat repetat.

Pentru componente din compartimentul motor, lângă surse de căldură sau expuse la vibrații, sunt necesare teste de temperatură, îmbătrânire, vibrații și retenție. Nu folosi un boss FDM neverificat în frâne, direcție, centuri, airbaguri sau alte funcții de siguranță. Pentru capace de roată/jantă, inserția filetată nu trebuie confundată cu sistemul de retenție al capacului.

### Produse comerciale
- carcase pentru electronice și iluminat;
- corpuri de semnalistică cu panouri demontabile;
- mobilier modular și accesorii cu șuruburi;
- produse decorative care necesită mentenanță sau înlocuirea componentelor.

Pentru fiecare produs repetabil, specifică un cuplu de strângere și o cerință de retenție numai după testarea materialului și a procesului real.

## 10. Audit GitHub: geometrie de filet vs. inserție metalică

Repository analizat: https://github.com/scottconverse/tq-threads

- Branch: \`main\`; versiunea declarată în CHANGELOG: \`0.6.0\`, 2026-06-23.
- Ultimul commit observat în istoricul consultat: 2026-11-02, modificare a filtrării CI pentru documentație.
- Licență: MIT.
- Fișiere inspectate: \`README.md\`, \`LICENSE\`, \`REFERENCES.md\`, \`PROVENANCE.md\`, \`tq_threads_selftest.scad\`, \`.github/workflows/ci.yml\`, \`CHANGELOG.md\`.
- Testele automate verifică preseturi de filet, formule declarate și randarea/validarea mesh-ului STL prin CI. Ele nu testează rezistența fizică a inserțiilor sau a boss-urilor FDM.
- README recomandă inserții heat-set pentru îmbinări care se desfac repetat sau pentru filete mici; biblioteca generează filete și găuri filetate, nu validează ancorarea inserției.
- Valoarea implicită de clearance FDM de 0,4 mm din biblioteca de filet este o alegere de printabilitate a proiectului, nu o toleranță ISO și nu se aplică locașului heat-set.

MIT permite reutilizare comercială cu păstrarea notificării de copyright și a licenței. Nu s-a copiat cod sau geometrie din repository în această fișă.

## 11. Surse și proveniență

1. **CNC Kitchen — Are Our Heat-Set Insert Datasheets Wrong?** Test experimental din 2026 cu diametre CAD, probe imprimate și pull-out. Valorile sunt specifice configurației descrise de autor.  
   https://cnckitchen.com/blog/are-our-heat-set-insert-datasheets-wrong

2. **CNC Kitchen — Dimensions & Design Guidelines (PDF).** Tabel de dimensiuni pentru familiile proprii de inserții și grosimea minimă publicată. Documentul este protejat de drepturi de autor; aici sunt rezumate doar date tehnice cu atribuire, nu este redistribuit PDF-ul.  
   https://cnckitchen.com/s/CNCKitchen_Heat-Set-Insert-Dimensions-and-Design-Guidelines.pdf

3. **CNC Kitchen — Tips & Tricks for Heat-Set Inserts.** Recomandări de instalare, gaură dreaptă, adâncime și epruvete de calibrare.  
   https://cnckitchen.com/blog/tips-amp-tricks-for-heat-set-inserts

4. **ruthex — RX-M3×5.7.** Pagina producătorului și acces la CAD-ul exact al produsului; modelul CAD nu este copiat în repository.  
   https://www.ruthex.de/products/ruthex-gewindeeinsatz-m3-100-stuck-rx-m3x5-7-messing-gewindebuchsen

5. **SPIROL — How to Design the Proper Hole for Heat / Ultrasonic Inserts.** Ghid pentru componente plastice turnate; recomandările de boss și adâncime nu se transferă automat la FDM.  
   https://www.spirol.com/resources/white-papers/how-to-design-the-proper-hole-for-heat-ultrasonic-inserts/

6. **SPIROL — Press-In Inserts.** Distincția dintre inserțiile presate la rece și cele instalate termic.  
   https://www.spirol.com/product/threaded-inserts-for-plastics/press-in-inserts/

7. **ISO 965-1:2026.** Metadate oficiale și domeniu de aplicare; standardul complet este cu plată și protejat de copyright.  
   https://www.iso.org/standard/87889.html

8. **ISO 261:1998.** Planul general al filetelor metrice; pagina oficială indică confirmarea din 2024.  
   https://www.iso.org/standard/4165.html

9. **ISO 273:1979.** Găuri de trecere pentru șuruburi; pagina oficială indică confirmarea din 2024.  
   https://www.iso.org/standard/4183.html

10. **Autodesk Fusion — Holes and threads / Create a hole.** Documentație oficială pentru gaura simplă, clearance, tapped, counterbore și countersink.  
    https://help.autodesk.com/cloudhelp/ENU/Fusion-Model/files/SLD-HOLE-THREAD.htm  
    https://help.autodesk.com/cloudhelp/ENU/Fusion-Model/files/GUID-0DFCBD4F-5130-4CC9-B1A7-23C88147752A.htm

## 12. Concluzie operațională

Pentru o piesă funcțională, alegerea inserției precedă proiectarea boss-ului. Se importă sau se măsoară inserția concretă, se parametrizează gaura și suportul, se imprimă o epruvetă pe fiecare imprimantă/material relevant, apoi se măsoară perpendicularitatea, pull-out și torque-out. O valoare publicată pentru un alt printer/filament este doar un punct de pornire.

Nu există o gaură M3, o temperatură de instalare sau o rezistență de smulgere universală pentru toate inserțiile FDM.
