# Analiza lanțurilor de toleranțe și calibre funcționale GO/NO-GO

**Fișă tehnică:** T01 / M01 / M01-MEC / P01 / PRT01  
**Revizie:** 2026-12-02  
**Scop:** verificarea funcției unui ansamblu, alocarea toleranțelor și alegerea unei metode de inspecție potrivite pentru piese FDM și componente mecanice/comerciale.

## 1. Principiul: toleranța piesei nu este toleranța ansamblului

O dimensiune funcțională a unui ansamblu depinde de mai multe caracteristici ale pieselor și de modul în care acestea se poziționează una față de alta. Analiza lanțului de toleranțe (tolerance stack-up) estimează variația rezultatului funcțional, de exemplu:

- jocul axial dintre două componente;
- distanța dintre două suprafețe de sprijin;
- poziția unui ax față de un alezaj;
- compresia unei garnituri;
- alinierea unei găuri cu un șurub sau cu un pin;
- poziția unei lentile/difuzor față de o carcasă.

Ordinea corectă este:

1. se definește funcția și limita acceptabilă a ansamblului;
2. se identifică suprafețele reale de contact și datum-urile;
3. se construiește lanțul dimensional/geometric;
4. se calculează variația prin metoda potrivită;
5. se alocă toleranțele în funcție de sensibilitate și capabilitatea procesului;
6. se definește metoda de verificare și incertitudinea acesteia.

Nu se începe prin a strânge arbitrar toleranțele tuturor cotelor.

## 2. Modelul matematic pentru un lanț 1D

Pentru o cerință funcțională liniară:

\[
g=f(x_1,x_2,\ldots,x_n)
\]

În jurul dimensiunilor nominale, modelul poate fi liniarizat:

\[
g\approx g_0+\sum_{i=1}^{n}s_i\,\Delta x_i
\]

unde:

- \(g_0\) este valoarea nominală a cerinței funcționale;
- \(\Delta x_i\) este abaterea dimensiunii contributorului i;
- \(s_i=\partial g/\partial x_i\) este sensibilitatea (coeficientul semnat) a funcției la contributorul i.

Pentru un lanț simplu, coeficienții sunt de regulă +1 sau −1. În lanțuri cu pârghii, unghiuri sau geometrii oblice, sensibilitățile pot avea alte valori și trebuie calculate din geometria ansamblului.

### 2.1 Worst-case (limitele extreme)

Dacă fiecare contributor are o abatere limitată simetric \(t_i\), jumătatea intervalului worst-case este:

\[
T_{WC}=\sum_{i=1}^{n}|s_i|\,t_i
\]

Metoda presupune că fiecare contributor poate ajunge simultan la limita nefavorabilă. Este conservatoare și nu cere presupuneri despre distribuția statistică sau independența dimensiunilor.

Pentru toleranțe asimetrice, limitele superioară și inferioară ale lui g se calculează separat, folosind semnul fiecărui coeficient; nu se reduce automat totul la o singură valoare ±.

**Utilizare:** când fiecare ansamblu trebuie să funcționeze în limitele specificate, când lotul este mic, când nu există date de proces credibile sau când riscul unei neconformități este inacceptabil.

### 2.2 RSS și analiza statistică

Dacă dimensiunile sunt variabile aleatoare și modelul este local liniar, variația standard a funcției este:

\[
\sigma_g=\sqrt{\mathbf{s}^{T}\,\mathbf{\Sigma}\,\mathbf{s}
}
\]

unde \(\mathbf{\Sigma}\) este matricea de covarianță a contributorilor.

Dacă variabilele sunt independente:

\[
\sigma_g=\sqrt{\sum_{i=1}^{n}(s_i\sigma_i)^2}
\]

RSS (root-sum-square) nu este o garanție worst-case. Rezultatul statistic depinde de distribuții, centrarea procesului, independență și stabilitatea procesului.

**Conversia limitelor în deviație standard trebuie justificată:**

- dacă limitele simetrice ±t reprezintă explicit ±3σ pentru un proces normal, atunci \(\sigma=t/3\);
- pentru o distribuție uniformă între −t și +t, \(\sigma=t/\sqrt{3}\);
- dacă distribuția este trunchiată, asimetrică, multimodală sau procesul este deplasat față de nominal, se folosesc datele reale ori o simulare cu distribuția potrivită.

Nu se introduce automat o toleranță de desen în formula RSS ca și cum ar fi 3σ.

### 2.3 Corelația și deplasarea mediei

Dimensiunile pot fi corelate dacă provin din aceeași operație, aceeași setare, același lot de material sau același gradient termic. În acest caz, termenii din afara diagonalei matricei de covarianță nu sunt zero.

O medie deplasată față de nominal trebuie inclusă separat în media rezultatului funcțional. O simulare care presupune toate procesele centrate și independente poate subestima riscul dacă această presupunere nu este adevărată.

### 2.4 Monte Carlo

Monte Carlo este potrivit când:

- funcția este neliniară;
- există contacte, interferențe, opritoare sau condiții de tip minimum/maximum;
- lanțul este radial ori 2D/3D;
- distribuțiile sunt neuniforme, trunchiate sau corelate;
- trebuie estimată probabilitatea de acceptare, nu doar un interval aproximativ.

Procedură:

1. se definesc variabilele și distribuțiile pe baza măsurătorilor sau a unei justificări;
2. se păstrează corelațiile relevante;
3. se generează seturi de dimensiuni;
4. se reconstruiește/rezolvă funcția ansamblului pentru fiecare set;
5. se raportează media, deviația standard, percentilele și proporția simulărilor în afara cerinței;
6. se verifică stabilitatea rezultatului prin creșterea eșantionului și repetarea cu seed controlat.

O simulare Monte Carlo nu validează singură modelul geometric sau distribuțiile introduse.

## 3. Exemplu numeric — pur ilustrativ

Se consideră o carcasă cu o înălțime internă nominală de 30,00 mm, în care sunt așezate un element de 12,00 mm, un distanțier de 8,00 mm și o componentă de 9,00 mm.

\[
g=H-A-B-C
\]

Valori ipotetice de proiectare, alese numai pentru a demonstra calculul:

| Contributor | Nominal | Jumătate de toleranță |
|---|---:|---:|
| H | 30,00 mm | 0,10 mm |
| A | 12,00 mm | 0,05 mm |
| B | 8,00 mm | 0,08 mm |
| C | 9,00 mm | 0,04 mm |

Jocul nominal este:

\[
g_0=30-12-8-9=1,00\text{ mm}
\]

**Worst-case:**

\[
T_{WC}=0,10+0,05+0,08+0,04=0,27\text{ mm}
\]

Intervalul worst-case este 0,73–1,27 mm.

**RSS, numai dacă fiecare limită ±t reprezintă ±3σ și variabilele sunt independente și centrate:**

\[
T_{3\sigma}=\sqrt{0,10^2+0,05^2+0,08^2+0,04^2}
\approx0,143\text{ mm}
\]

Intervalul aproximativ de ±3σ ar fi 0,857–1,143 mm.

**Dacă aceleași limite sunt distribuții uniforme independente între −t și +t**, deviația standard a jocului este:

\[
\sigma_g=\sqrt{\frac{0,10^2+0,05^2+0,08^2+0,04^2}{3}}
\approx0,0827\text{ mm}
\]

Intervalul ±3σ este aproximativ ±0,248 mm, nu ±0,143 mm.

Diferența arată de ce distribuția și sensul limitelor de desen trebuie documentate. Niciuna dintre valorile exemplului nu este o toleranță recomandată pentru o piesă auto sau un produs comercial real.

## 4. Alocarea toleranțelor: unde merită intervenit

Pentru fiecare contributor se poate urmări contribuția la variația funcțională:

- worst-case: \(|s_i|t_i\);
- statistic, independent: \(|s_i|\sigma_i\);
- cu corelații: se analizează matricea completă de covarianță.

Se prioritizează caracteristicile cu contribuție mare și se verifică dacă pot fi:
- aduse într-o singură operație sau într-un singur reper de montaj;
- mutate mai aproape de datum-ul funcțional;
- eliminate din lanț prin reproiectarea contactelor;
- realizate printr-o prelucrare secundară;
- ajustate printr-un distanțier selectiv, numai dacă selecția este controlată și documentată.

Nu se preia un factor de siguranță statistic dintr-un articol ca valoare universală. De exemplu, articolul Armillotta (2022) folosește un factor de inflație c=1,5 în metoda sa și pentru ipotezele discutate de autor; valoarea nu este o regulă generală pentru FDM.

## 5. Calibre funcționale GO/NO-GO

### 5.1 Principiul

Un calibru limită verifică dacă o caracteristică de dimensiune este în limitele specificate. Nu oferă, în mod obișnuit, valoarea numerică exactă a dimensiunii și nu înlocuiește măsurarea pentru controlul tendinței procesului.

Conform principiului Taylor, membrul GO simulează condiția de material maxim și verifică funcția de ansamblu pe forma relevantă; membrul NO-GO verifică limita de material minim într-un mod local, conform tipului de caracteristică și calibrului.

Exemple conceptuale:

- **Alezaj:** dopul GO verifică limita inferioară a diametrului și trebuie să simuleze forma relevantă pe lungimea de control; dopul NO-GO verifică limita superioară și nu trebuie să intre conform regulii aplicabile.
- **Arbore:** inelul sau calibrul tip potcoavă GO verifică limita superioară a diametrului; membrul NO-GO verifică limita inferioară.

Aceste descrieri sunt principiul funcțional, nu instrucțiuni complete de dimensionare a calibrului. Forma exactă, toleranța calibrului, zona de uzură și limitele de acceptare trebuie stabilite conform standardului aplicabil.

### 5.2 Actualizare normativă importantă

**ISO 1938-1:2026, ediția 2, publicată la 29 mai 2026**, înlocuiește ISO 1938-1:2015. Standardul tratează calibrele netede limită pentru dimensiuni liniare până la 500 mm și include caracteristici de proiectare/metrologie, precum și limite maxime admisibile pentru starea nouă și starea de uzură a calibrului.

Nu trebuie proiectat un calibru de producție doar din nominalul piesei. Sunt necesare cel puțin:
- limitele dimensionale și interpretarea GPS aplicabilă;
- tipul și lungimea caracteristicii;
- toleranța de fabricație a calibrului;
- uzura admisă și intervalul de recalibrare;
- temperatura de referință și materialul calibrului;
- incertitudinea măsurării și regula de decizie.

Tabelele și formulele complete din ISO 1938-1:2026 sunt protejate de drepturi de autor; această fișă nu le reproduce.

### 5.3 Ce poate și ce nu poate verifica un calibru

Un calibru GO/NO-GO poate fi eficient pentru verificări rapide, repetabile, ale unei dimensiuni-limită bine definite. Nu este suficient pentru:
- evaluarea tuturor caracteristicilor GD&T;
- diagnosticarea procesului;
- determinarea valorii exacte a dimensiunii;
- verificarea unei geometrii 3D complexe fără un calibru special proiectat;
- acceptarea unei piese când calibrul însuși nu este verificat metrologic.

Pentru controlul procesului se păstrează și măsurători cantitative cu instrumente calibrate.

## 6. Calibre imprimate FDM: utilizare prudentă

Un calibru FDM poate fi util ca **șablon de potrivire/prototip** sau pentru o verificare rapidă internă, dar nu trebuie considerat automat calibru metrologic de acceptanță.

Riscurile specifice:
- abaterea dimensională a calibrului se adaugă la abaterea piesei;
- uzura muchiilor și a suprafețelor de contact;
- deformarea sub forța operatorului;
- anizotropie și variație între axe;
- rugozitate și trepte de strat;
- fluaj și relaxare în timp;
- schimbări dimensionale cu temperatura și umiditatea;
- contracție și variație între loturile de filament.

Recomandare orientativă:
- pentru prototipuri: un calibru FDM poate identifica rapid un joc evident prea mic/mare;
- pentru serii și decizii de conformitate: se preferă calibre metalice sau instrumente dimensionale verificate;
- dacă se dorește totuși un calibru imprimat, acesta trebuie verificat față de pini etalon/etaloane și comparat cu un instrument de referință; trebuie definită o limită de uzură și o frecvență de reverificare.

Nu există în această fișă o toleranță universală pentru un calibru FDM.

## 7. Aplicare în proiecte

### Piese auto și mecanice

- Pentru un suport cu bucșă, se analizează distanța dintre fețele de sprijin, lungimea bucșei, grosimea suportului și poziția axei.
- Pentru un capac cu prindere în șuruburi, se analizează poziția găurilor față de datum-urile reale de montaj, nu doar distanța nominală între centre.
- Pentru un ansamblu cu rulment, jocul axial și poziția umărului arborelui pot depinde de mai multe dimensiuni și de contactele reale.
- Pentru clipsuri, analiza trebuie să includă variația fantei, grosimea piesei conjugate, poziția opritorului și deformarea elastică; un lanț pur dimensional nu surprinde complet forța de montaj.

### Produse comerciale

- La o lampă: se analizează stiva carcasă–difuzor–garnitură–inel de retenție; compresia garniturii poate face modelul neliniar.
- La mobilier: se verifică distanțele dintre găurile de montaj și grosimile panourilor; o gaură alungită poate reduce sensibilitatea la poziție, dar schimbă funcția și aspectul.
- La semnalistică: poziția punctelor de prindere și planeitatea suprafeței de contact pot domina alinierea panoului.
- La accesorii: se separă jocurile funcționale de cele estetice și se păstrează toleranțe doar acolo unde afectează asamblarea sau aspectul.

## 8. Flux software recomandat

| Instrument | Utilizare |
|---|---|
| Autodesk Fusion | Ansamblu, cote funcționale, datum-uri și desene GD&T |
| FreeCAD | Model parametric și verificări de geometrie; nu presupune un solver complet de toleranțe fără verificare |
| Excel / LibreOffice Calc | Lanțuri 1D și sensibilități simple, cu ipoteze documentate |
| Python + NumPy / SciPy | RSS, distribuții, Monte Carlo și analiza sensibilității |
| CAD cu analiză de toleranțe dedicată | Lanțuri 2D/3D, datum shift, poziție și variații de orientare |

Pentru un model 3D, simularea trebuie să respecte constrângerile, contactele și sistemul de datum al ansamblului. O sumă de cote de pe desen nu este un substitut pentru analiza cinematică/geometrică.

## 9. Audit GitHub: instrumente și limite observate

### Statistical Tolerance Analysis and Synthesis with Python

Repository: https://github.com/EinmalmitProfis/Statistical-Tolerance-Analysis-and-Synthesis-with-Python

- Ultimul commit identificat: 26 noiembrie 2025; modificarea inspectată a actualizat README-ul și citarea software-ului, nu nucleul numeric.
- Licență: MIT; reutilizarea codului cere păstrarea notificării de copyright și a licenței.
- Au fost inspectate README.md, common_analysis.py, numpy_analysis.py, cupy_analysis.py și LICENSE.
- Modelul este un caz specific cu șapte dimensiuni și o funcție de închidere care returnează minimum dintre două relații geometrice. Nu este un solver universal pentru orice ansamblu.
- Distribuția uniformă folosește intervalul nominal ± toleranță/2; distribuția normală folosește sigma = toleranță/6, deci tratează lățimea toleranței ca interval de ±3σ.
- Nucleul optimizează un cost și impune o limită asupra deviației standard a dimensiunii de închidere.
- Nu am identificat o suită de teste automate prin căutarea în fișierele repository-ului; nu trebuie tratată ca validare industrială independentă.

### Tol-Ninja

Repository: https://github.com/slehmann1/Tol-Ninja

- Ultimul commit identificat: 18 iunie 2022; repository-ul nu pare activ întreținut recent.
- Licență: MIT.
- README descrie lanțuri 1D și radiale și distribuții normale, uniforme și skew-normal, inclusiv trunchiere.
- În distributions.py, verificările de limite folosesc condiții de tipul if self.lower_lim; o limită numerică exact zero este falsy în Python și poate fi omisă. Este un edge case care trebuie corectat/testat înainte de folosire.
- Issue #1 cere documentație/exemple; README a fost ulterior completat cu un exemplu de utilizare.
- Issue #2 raportează butonul Calculate absent din interfață. Nu am identificat o suită de teste automate publicată prin căutarea efectuată.

Concluzie de audit: aceste repository-uri sunt utile ca exemple de modelare și simulare, dar rezultatele lor trebuie validate independent. Nici popularitatea, nici existența unei interfețe Monte Carlo nu demonstrează că distribuțiile, corelațiile sau modelul geometric corespund ansamblului nostru.

## 10. Surse, versiuni și licențe

1. ISO — [ISO 1938-1:2026](https://www.iso.org/standard/87858.html), ediția 2, publicată 29 mai 2026; calibre netede limită, caracteristici metrologice și stare de uzură. Standard protejat prin copyright ISO.
2. ISO — [ISO 14253-1:2017](https://www.iso.org/standard/70137.html), confirmată în 2023; reguli de decizie pentru conformitate cu luarea în calcul a incertitudinii. Standard protejat prin copyright ISO.
3. ISO — [ISO/ASTM 52902:2023](https://www.iso.org/standard/79683.html), ediția 2; artefacte și evaluarea capabilității geometrice a sistemelor AM. Standard protejat prin copyright ISO/ASTM.
4. ASME — [Y14.5-2018 (R2024)](https://www.asme.org/codes-standards/find-codes-standards/dimensioning-and-tolerancing); referință pentru limbajul GD&T în sistemul ASME. Standard protejat prin copyright ASME.
5. Armillotta, A. (2022), [Allocation of geometric tolerances in one-dimensional stackup problems](https://doi.org/10.1007/s00170-022-09918-2), *The International Journal of Advanced Manufacturing Technology*, publicat 30 august 2022. Open Access CC BY 4.0; reutilizarea/adaptarea cere atribuire și indicarea modificărilor. Articolul tratează lanțuri 1D și discută limitele extinderii la toleranțe geometrice.
6. NIST — [Assessment of Conformity, Decision Rules and Risk Analysis](https://www.nist.gov/publications/assessment-conformity-decision-rules-and-risk-analysis), 1 aprilie 2014; explică relația dintre incertitudine, zona de acceptare și riscul deciziei.
7. Grohmann & Walter, [Speeding up Statistical Tolerance Analysis to Real Time](https://doi.org/10.3390/app11094207), *Applied Sciences* 11(9), 4207 (2021), citat în repository-ul Python; articol open access. Software-ul aferent este MIT.
8. GitHub — [Tol-Ninja](https://github.com/slehmann1/Tol-Ninja), MIT; ultimul commit identificat 18 iunie 2022.
9. GitHub — [Statistical Tolerance Analysis and Synthesis with Python](https://github.com/EinmalmitProfis/Statistical-Tolerance-Analysis-and-Synthesis-with-Python), MIT; ultimul commit identificat 26 noiembrie 2025.

## 11. Separarea nivelurilor de certitudine

### Fapte verificate
- ISO 1938-1:2026 este ediția publicată în mai 2026 și înlocuiește ediția 2015.
- ISO 1938-1:2026 include caracteristici metrologice și limite pentru starea nouă/de uzură a calibrelor.
- ISO 14253-1:2017 stabilește reguli de decizie care iau în calcul incertitudinea măsurării.
- ISO/ASTM 52902:2023 descrie artefacte și măsurători pentru evaluarea capabilității geometrice AM.
- RSS necesită ipoteze statistice; worst-case folosește limitele extreme.
- Codul Python inspectat are un model specific și ipoteze explicite privind distribuțiile.

### Recomandări inginerești orientative
- Definește întâi funcția și datum-urile, apoi lanțul.
- Folosește worst-case când este necesară o garanție pe limitele declarate.
- Folosește RSS numai cu date și ipoteze statistice justificate.
- Folosește Monte Carlo pentru funcții neliniare, distribuții reale sau lanțuri mai complexe.
- Folosește calibre FDM ca instrumente de fit-check, nu automat ca etaloane de acceptanță.

### Ipoteze care necesită măsurare/prototip
- Distribuțiile reale și corelațiile pentru X1C, cele două P2S, H2D și Dowell.
- Variația între loturi de filament și între pozițiile de pe pat.
- Jocul funcțional minim/maxim acceptabil în fiecare ansamblu concret.
- Uzura și stabilitatea unui eventual calibru imprimat.
- Incertitudinea sistemului de măsurare folosit la verificarea pieselor.

---

**Concluzie operațională:** lanțul de toleranțe trebuie să pornească din interfața funcțională a ansamblului. Calibrul GO/NO-GO verifică limite, nu înlocuiește măsurarea cantitativă. Pentru piese FDM, modelul statistic trebuie construit din datele fiecărei combinații imprimantă–material–duză–profil, nu din toleranțe presupuse.
