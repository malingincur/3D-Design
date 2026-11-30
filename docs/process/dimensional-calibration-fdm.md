# Calibrarea dimensională FDM: metrologie, contracție și compensare XY

**Fișă tehnică:** PRT01 / T01 / M01  
**Revizie:** 2026-11-30  
**Scop:** metodă repetabilă de măsurare și corecție dimensională pentru piese funcționale și produse comerciale.

## 1. Principiul de bază

Dimensiunea din CAD nu este automat dimensiunea piesei răcite. La FDM, abaterea poate proveni din mecanica axelor, contracția materialului, traseul de extrudare, geometria locală, discretizarea pe straturi, răcire și metoda de măsurare.

Nu se aplică o singură corecție tuturor acestor cauze. Înainte de compensare, trebuie identificat tipul abaterii.

### Model simplificat pentru analiza dimensiunilor

Pentru o familie de caracteristici de același tip și aceeași orientare, se poate analiza relația:

\[
M = a + bN + \varepsilon
\]

unde N este dimensiunea nominală CAD, M dimensiunea măsurată, a componenta aproximativ constantă a erorii, b factorul proporțional cu dimensiunea, iar ε variația reziduală.

Interpretare orientativă:
- abatere aproape constantă în mm: investighează lățimea traseului, offsetul de contur sau geometria locală;
- abatere aproximativ proporțională cu dimensiunea: investighează contracția/scalarea XY;
- abatere diferită între X și Y: investighează axele, orientarea și răcirea;
- abatere dependentă de poziția pe pat: investighează gradientele termice și răcirea;
- abatere dependentă de orientarea cilindrului/găurii: investighează efectul de scară al straturilor și secțiunea locală;
- abatere predominantă în Z: nu o corecta printr-o setare XY.

Acest model este un instrument de diagnostic, nu o lege universală a procesului.

## 2. Ce fac efectiv setările Bambu Studio

Auditul codului Bambu Studio de pe ramura principală, commit verificat la 2026-11-30 (cf1945fdbcd4b12545b6c32d6d1bc220a032834e), confirmă existența și ordinea unor operații distincte.

### 2.1 Filament Shrinkage

În PrintObjectSlice.cpp, codul transformă procentul de contracție într-un factor invers și scalează poligoanele secțiunilor XY. Pentru valoarea procentuală S:

\[
k_{XY}=\frac{100}{S}
\]

Valoarea 100% înseamnă fără scalare. Dacă măsurarea necompensată arată că o dimensiune XY este proporțional prea mică, o valoare de pornire derivată este:

\[
S=100\cdot\frac{M}{N}
\]

Exemplu pur ilustrativ: o dimensiune nominală de 100 mm măsurată la 99,5 mm ar conduce la un candidat de 99,5%, dacă abaterea este într-adevăr proporțională și repetabilă.

**Limită verificată:** această operație scalează secțiunile XY; nu mărește înălțimea Z. Un colaborator Bambu a confirmat explicit în issue #5699 că filament shrinkage controlează doar XY. Codul curent aplică factorul secțiunilor fiecărui strat, nu modifică numărul sau înălțimea straturilor.

În cod, scalarea secțiunii include și golurile din secțiune, nu doar conturul exterior. De aceea, un shrinkage XY poate modifica și diametrul găurilor.

### 2.2 X-Y Contour Compensation

Această setare deplasează conturul exterior al secțiunii 2D. Este potrivită pentru o abatere de contur aproximativ constantă, nu pentru o contracție proporțională pe întreaga dimensiune.

Pentru o lățime exterioară nominală WN și măsurată WM, un candidat de pornire este:

\[
c_C=\frac{W_N-W_M}{2}
\]

Semnul pozitiv mărește conturul, iar cel negativ îl micșorează. Valoarea se aplică pe fiecare latură; modificarea totală a unei dimensiuni opuse este aproximativ 2cC.

### 2.3 X-Y Hole Compensation

Această setare tratează separat golurile închise din secțiunea fiecărui strat. Pentru o gaură circulară verticală, dacă diametrul nominal este DN, iar cel măsurat este DM:

\[
c_H=\frac{D_N-D_M}{2}
\]

Un candidat pozitiv mărește gaura. Acesta nu trebuie aplicat automat tuturor decupajelor:
- o gaură verticală închisă în secțiunea fiecărui strat poate fi recunoscută ca hole;
- un slot deschis către marginea piesei este tratat ca parte a conturului;
- o gaură orizontală care nu apare ca gol închis în secțiunea XY nu este corectată ca gaură;
- la intersecția unei găuri cu un canal lateral, topologia secțiunii se poate schimba și pot apărea trepte locale.

Documentația Bambu explică clasificarea hole/contour la nivelul secțiunii 2D. Issue-urile #2359 și #3333 arată concret limitarea pentru găuri care devin deschise în anumite straturi. Pentru astfel de geometrii, adaosul local în CAD este mai sigur decât o corecție globală de slicer.

### 2.4 Ordinea operațiilor și excepții

Codul curent aplică scalarea de filament înaintea offseturilor XY. Prin urmare:
1. se investighează și se calibrează mai întâi shrinkage XY;
2. apoi se reglează separat hole/contour compensation pentru ajustajele reziduale;
3. se verifică rezultatul în Preview, pe toate straturile relevante.

Codul și interfața mai arată că:
- activarea Auto Circle Compensation dezactivează câmpurile manuale hole/contour;
- compensarea XY nu este aplicată obiectelor color-paint cu mai multe filamente;
- există avertismente și pentru obiecte cu fuzzy skin personalizat.

Nu presupune că două metode de compensare pot fi cumulate sau că o valoare setată este folosită în toate cazurile.

## 3. Metrologie: cum evităm să calibrăm după o măsurare greșită

### 3.1 Instrumente

- **Dimensiuni exterioare:** șubler verificat; micrometru pentru dimensiuni mici și suprafețe accesibile.
- **Găuri mici:** pini etalon / calibre tampon cu dimensiune cunoscută; nu te baza exclusiv pe fălcile interioare ale șublerului.
- **Găuri mari și forme complexe:** alezometru, CMM sau scanare validată, după cerință.
- **Planeitate și paralelism:** masă de control și comparator, dacă funcția piesei o cere.

Mitutoyo documentează o eroare structurală la măsurarea găurilor mici cu fălcile interioare ale unui șubler tip M. În exemplul său pentru o gaură reală de 5 mm, eroarea calculată variază cu geometria fălcilor și jocul acestora. Rezoluția afișajului nu este echivalentă cu acuratețea măsurării.

### 3.2 Condiții de măsurare

- lasă piesa să se răcească și să se stabilizeze la temperatura încăperii;
- îndepărtează brim-ul, suporturile și bavurile fără să modifici suprafața funcțională;
- folosește aceeași orientare, aceeași presiune de măsurare și aceleași repere;
- măsoară în mai multe poziții când verifici ovalitatea, conicitatea sau deformarea;
- înregistrează rezoluția, acuratețea declarată și starea de verificare a instrumentului;
- nu declara conformitatea unei toleranțe dacă incertitudinea măsurării nu permite o decizie justificată.

ISO 14253-1:2017 tratează regulile de decizie pentru conformitate ținând cont de incertitudinea măsurării.

## 4. Artefact de testare și protocol pentru atelier

ISO/ASTM 52902:2023 descrie artefacte de testare și caracteristici de măsurat pentru evaluarea capabilității geometrice și calibrarea sistemelor AM. Standardul nu impune o anumită metodă de măsurare sau setare de imprimare.

### 4.1 Geometria de screening propusă

Un coupon reutilizabil ar trebui să conțină separat:
- trepte dimensionale X, Y și Z;
- bare exterioare pe X și Y;
- găuri verticale de mai multe diametre;
- găuri orizontale;
- bosaje cilindrice;
- sloturi închise și sloturi deschise către margine;
- pereți subțiri și suprafețe plane de referință.

Ca reper publicat, studiul Gebre et al. (2026) a folosit două artefacte tip scară, cu trepte de 3–18 mm și 6–36 mm, și un artefact cu cilindri verticali/orizontali și suprafețe curbe. Aceste dimensiuni sunt un exemplu de proiect experimental, nu toleranțe recomandate pentru piesele noastre.

### 4.2 Protocol minim de screening

1. Înregistrează imprimanta, firmware-ul, slicerul, duza, materialul/lotul, uscarea, placa, profilul, temperaturile, vitezele, lățimea traseului, înălțimea stratului și poziția pe pat.
2. Imprimă fără compensări dimensionale și fără scalare globală.
3. Pentru screening inițial, imprimă cel puțin trei exemplare ale artefactului în aceeași configurație. Acest număr este o recomandare practică pentru detectarea variației, nu o cerință ISO și nu este suficient pentru o declarație robustă de capabilitate statistică.
4. Măsoară X, Y, Z, diametrele, poziția găurilor și caracteristicile de formă.
5. Repetă testul în centru și în mai multe zone ale patului; rotește artefactul cu 90° pentru a separa efectul axei mașinii de efectul orientării geometriei.
6. Analizează separat găurile, contururile exterioare și dimensiunile lungi.
7. Modifică o singură familie de setări o dată.
8. Reimprimă și confirmă că ajustajul funcțional este corect, nu doar dimensiunea nominală a couponului.

Pentru analiza statistică se pot păstra media, abaterea standard, intervalul și abaterea semnată. Indicii Pm/Pmk sau Cp/Cpk se raportează doar după un plan de eșantionare adecvat și verificarea stabilității procesului; nu se deduc din trei probe.

## 5. Rezultate experimentale relevante

Gebre et al., publicat la 27 aprilie 2026, a testat un Bambu Lab X1 Carbon cu PLA, duză de 0,4 mm, strat de 0,16 mm și setări de bază neoptimizate:
- peste 2.076 măsurători pentru dimensiunile X/Y și 900 pentru Z;
- șubler cu rezoluție 0,01 mm și acuratețe declarată ±0,02 mm pentru artefactul tip scară;
- CMM pentru artefactul geometric complex;
- grade ISO 286-1 observate între IT9 și IT14 în configurația testată;
- diferențe spațiale semnificative în Z pentru artefactul mic, asociate răcirii neuniforme;
- erori relative mai mari la caracteristicile mici și abateri dependente de geometrie/orientare.

**Limită:** aceste rezultate nu sunt specificații pentru toate X1C-urile și nici pentru P2S, H2D sau Dowell. Autorii precizează că valorile cantitative depind de mașină și material. Studiul nu include găuri interne în artefactul său complex; acestea necesită coupon separat.

## 6. Matrice de aplicare la echipamentele noastre

| Echipament | Ce trebuie calibrat separat |
|---|---|
| Bambu Lab X1 Carbon | profilul fiecărui material și orientarea piesei; studiul 2026 este un reper, nu o garanție |
| Bambu Lab P2S #1 | test propriu; nu prelua automat profilul X1C |
| Bambu Lab P2S #2 | test propriu; nu presupune identitate între cele două unități |
| Bambu Lab H2D | test separat pe configurația efectivă de duză/material; atenție la limitele compensării pentru obiecte color-paint |
| Dowell DM1220-20 Pro, duză 1,6 mm | artefact adaptat lățimii reale a traseului și profilului Dowell; nu transfera compensări de la duza de 0,4 mm |

Dowell publică pentru DM1220-20 Pro duze 0,8/1,2/1,6 mm, filament 2,85 mm și o „location accuracy” de 0,02 mm. Această specificație de poziționare nu trebuie confundată cu toleranța dimensională garantată a piesei imprimate. Nu a fost identificată o hartă oficială de capabilitate dimensională a pieselor FDM pentru această configurație.

## 7. Aplicare în proiecte

### Piese auto și mecanice
- găurile pentru șuruburi, bucșe și pini se verifică separat de contururile exterioare;
- pentru alezaje orizontale, canale laterale și găuri intersectate se preferă adaos CAD local sau prelucrare secundară;
- suprafețele de referință și distanțele dintre axe sunt mai importante decât o singură dimensiune a unui cub;
- pentru ajustaje repetabile se păstrează o matrice material–imprimantă–duză–profil.

### Produse comerciale
- la mobilier, se verifică locașurile de îmbinare și distanțele dintre prinderi;
- la iluminat și semnalistică, se verifică găurile de montaj, clipsurile și planeitatea suprafețelor de contact;
- la accesorii și produse decorative, dimensiunile cosmetice pot avea criterii diferite de cele funcționale;
- la producție în lot, se păstrează presetul și couponul de control asociate lotului de filament.

## 8. Surse, versiuni și licențe

1. **ISO/ASTM 52902:2023**, ediția 2, publicată în august 2023 — pagina ISO publică abstractul privind artefactele și evaluarea geometrică; textul integral este protejat și nu a fost reprodus: https://www.iso.org/standard/79683.html
2. **ISO 286-1:2010**, confirmată din nou în 2026 — sistemul de toleranțe dimensionale și ajustaje: https://www.iso.org/standard/45975.html
3. **ISO 14253-1:2017**, confirmată în 2023 — decizii de conformitate cu luarea în calcul a incertitudinii: https://www.iso.org/standard/70137.html
4. **Gebre et al. (2026)**, „Influence of Geometry and Size on Precision and Accuracy in Fused Deposition Modeling (FDM) Additive Manufacturing”, publicat 27 aprilie 2026, open access: https://doi.org/10.1155/mdp2/7177386
5. **Bambu Lab Wiki**, „XY Hole / Contour Compensation”: https://wiki.bambulab.com/en/software/bambu-studio/xy-hole-contour-compensation
6. **BambuStudio**, cod inspectat la commitul cf1945fdbcd4b12545b6c32d6d1bc220a032834e; README declară AGPL-3.0. Au fost inspectate PrintObjectSlice.cpp, PrintConfig.hpp, Layer.cpp, ConfigManipulation.cpp și profilul comun BBL. Nu s-a copiat cod: https://github.com/bambulab/BambuStudio
7. **BambuStudio issue #2359**, limitarea compensării găurilor care nu sunt închise în secțiunea 2D: https://github.com/bambulab/BambuStudio/issues/2359
8. **BambuStudio issue #5699**, confirmarea că filament shrinkage nu compensează Z: https://github.com/bambulab/BambuStudio/issues/5699
9. **Mitutoyo**, catalog tehnic pentru șublere și eroarea măsurării găurilor mici: https://www2.mitutoyo.co.jp/eng/support/service/catalog/08/E11003.pdf
10. **Dowell3D**, pagina oficială DM1220-20 Pro: https://www.dowell3dprinter.com/product/3d-printer-large-industrial-size-2000mm-dm1220-dual-color-carbon-fiber-large-volume-high-precision-printing-solution

**Notă de licențiere:** BambuStudio este AGPL-3.0; această fișă descrie comportamentul observat fără a reutiliza cod. Standardele ISO sunt protejate prin drepturi de autor; s-au folosit numai metadatele și rezumatele publice. Pentru articolul open access nu a fost confirmată în pagina consultată o licență de reutilizare a figurilor; nu au fost copiate figuri sau tabele. Repository-ul nostru nu are încă un fișier LICENSE, deci nu se presupune o licență generală de reutilizare pentru materialele sale.

## 9. Separarea nivelurilor de certitudine

### Fapte verificate
- BambuStudio are setări separate pentru filament shrinkage, XY hole compensation și XY contour compensation.
- Codul curent scalează secțiunile XY pentru filament shrinkage; nu aplică această corecție în Z.
- Compensarea manuală XY este dependentă de secțiunile 2D și poate fi ineficientă când o gaură devine deschisă într-un strat.
- ISO/ASTM 52902:2023 definește cadrul pentru artefacte și evaluarea capabilității geometrice.
- Studiul 2026 pe X1C demonstrează dependența de geometrie, orientare și poziție.

### Recomandări inginerești orientative
- separă eroarea proporțională de eroarea constantă înainte să alegi setarea;
- calibrează shrinkage înaintea offseturilor locale;
- păstrează corecțiile în profiluri distincte pentru fiecare combinație imprimantă/material/duză;
- folosește calibre tampon pentru găuri mici și nu confunda rezoluția șublerului cu acuratețea lui;
- verifică geometria reală în Preview după fiecare compensare.

### Ipoteze care necesită testare
- valorile efective pentru fiecare X1C/P2S/H2D și pentru Dowell cu duza de 1,6 mm;
- dacă deviația fiecărei imprimante este predominant proporțională, constantă sau dependentă de poziție;
- dacă setările automate de compensare circulară sunt mai stabile decât offseturile manuale pentru geometria concretă;
- repetabilitatea între loturi și culori de filament.
