# Pandemirisiko – sammenligning av anslag

Sammenstilling av fire kilder som anslår sannsynligheten for store epidemier/pandemier. Tallene er ikke direkte sammenlignbare. Hendelsene har ulik størrelse (fra 1 000 døde til utryddelse), ulik tidshorisont (1 år til 2100), ulikt mål (totalt antall døde vs. dødsintensitet per år) og ulik årsak (naturlig vs. menneskeskapt). Tabellene under oversetter derfor alt til felles enheter der det er mulig.

> [!warning] Om de omregnede tallene
> Kolonner merket «per år» eller «omregnet» er **mine omregninger**, ikke tall fra rapportene. De antar konstant årlig risiko: $p_{år} = 1-(1-p)^{1/n}$ og $p_{n\text{ år}} = 1-(1-p_{år})^{n}$.
> - For **GH2050** er dette også kildens egen antakelse: Madhav et al. valgte bevisst «non-increasing risk» for å være konservative.
> - For **Marani** og **FRI-LLM** er det en forenkling, fordi kildene mener risikoen kan øke (Marani: opptil 3×, FRI-LLM: ved nye AI-evner).
> - **XPT** sine tall er kumulative sannsynligheter fra 2022. Omregning til «per år» bruker 8 år (2030), 28 år (2050) og 78 år (2100).

## 1. Kildene

| Kortnavn | Kilde | Når anslaget ble gjort | Metode | Hvem/hva | Årsak som dekkes |
| --- | --- | --- | --- | --- | --- |
| **XPT** | Karger et al., *Existential Risk Persuasion Tournament* (Forecasting Research Institute, 2023) | 2022 | Forecasting-turnering. Katastrofe-/utryddelsesspørsmålene om patogener var **ikke** med i turneringen (informasjonsfare), men ble stilt før og etter, uten begrunnelser. 1 %-spørsmålene og hendelsestellingene var med i turneringen | 88–89 superforecastere. Biorisiko-eksperter: N≈7 (katastrofe/utryddelse), N=13–14 (1 %-spørsmålene), N=4–7 (hendelsestellinger) | Konstruerte og naturlige patogener, separat |
| **FRI-LLM** | Williams et al., *Forecasting LLM-enabled biorisk and the efficacy of safeguards* (FRI, 2025) | Des. 2024 – feb. 2025 | Ekspertundersøkelse med betingede spørsmål | 46 eksperter (biosikkerhet/våtlab), 22 superforecastere | Kun **menneskeskapt** utslipp (ulykke eller bevisst) |
| **Marani** | Marani et al., *Intensity and frequency of extreme novel epidemics*, PNAS 118(35), 2021, med korreksjon i PNAS 120(12), 2023 | 2021 (korrigert 2023) | Statistisk modell (generalisert Pareto + MEVD) på 395 historiske epidemier 1600–1945, med utbruddsfrekvens fra 2000–2019 | Historiske data | Naturlige nye/gjenoppståtte epidemier |
| **GH2050** | Lancet-kommisjonen *Global Health 2050* (2024), del 6 og tabell 13, basert på Madhav et al. (2023) | 2023–24 | Katastrofemodellering: titusenvis av simulerte pandemier ut fra historiske og biologiske data | Modell | Kun naturlige **influensa- og koronaviruspandemier** |

## 2. Oversettelsesnøkkel for terskler

Verdens befolkning ≈ 8,2 milliarder (2025).

| Terskel | Kilde | ≈ antall døde i dag | ≈ andel av befolkningen |
| --- | --- | --- | --- |
| ≥ 1 000 døde (laboratorielekkasje eller biovåpen) | XPT | 1 000 | 0,00001 % |
| ≥ 100 000 døde (eller $1 bill. i skade) innen 3 år | FRI-LLM | 100 000 | 0,001 % |
| ≥ 100 000 døde (biovåpen) | XPT | 100 000 | 0,001 % |
| ≥ 1 million døde | GH2050 | 1 mill. | 0,012 % |
| COVID-19-intensitet (0,33 ‰ per år) | Marani | ≈ 2,5–2,7 mill. per år | ≈ 0,03 % per år |
| ≥ 10 millioner døde | GH2050 | 10 mill. | 0,12 % |
| ≥ 25 millioner døde («tilsvarer COVID-19» ifølge GH2050) | GH2050 | 25 mill. | 0,3 % |
| **> 1 % av befolkningen dør innen en 5-årsperiode** | XPT | > 82 mill. | > 1 % |
| ≥ 100 millioner døde | GH2050 | 100 mill. | 1,2 % |
| Spanskesyken-intensitet (5,7 ‰ per år) | Marani | ≈ 47 mill. per år, ≈ 140 mill. over 3 år | ≈ 0,57 % per år, ≈ 1,7 % totalt |
| **«Katastrofe»**: > 10 % dør innen en 5-årsperiode | XPT | > 820 mill. | > 10 % |
| **«Utryddelse»**: < 5 000 mennesker igjen | XPT | ≈ 8,2 mrd. | ≈ 100 % |

**Merk:**
- Marani måler *intensitet* (døde ÷ befolkning ÷ varighet i år), ikke totalt antall døde. Tall i ‰/år (5,7, 2,63, 0,33) er altså **ikke sannsynligheter**. Sannsynligheten er $1/T$, der *T* er gjentaksintervallet.
- Spanskesyken: Marani bruker 32 mill. døde (av 1,86 mrd., ≈ 1,7 %), mens GH2050 skriver «about 50 million» (≈ 2,7 %).
- XPT-katastrofen (> 10 %) er ca. 6–8 ganger større enn spanskesyken målt i andel døde, og ca. 8 000 ganger større enn FRI-LLM-terskelen.

## 3. Alle anslag, kilde for kilde

### 3a. XPT

#### Katastrofe (> 10 % døde) og utryddelse innen 2100 (tabell 22 og tabell 2–3)

«Før» = før turneringen, «Etter» = postmortem-undersøkelse.

| Hendelse | Gruppe | Før XPT | Etter XPT | Etter, omregnet per år |
| --- | --- | --- | --- | --- |
| Katastrofe, konstruerte patogener | Superforecastere | 1,15 % | 0,8 % | ≈ 0,010 % |
| | Domeneeksperter (biorisiko) | 2,45 % | 3 % | ≈ 0,039 % |
| | Ikke-domeneeksperter | – | 2,5 % | ≈ 0,032 % |
| | Generelle x-risk-eksperter | – | 5 % | ≈ 0,066 % |
| Katastrofe, naturlige patogener | Superforecastere | 1 % | 1 % | ≈ 0,013 % |
| | Domeneeksperter (biorisiko) | 1 % | 0,85 % | ≈ 0,011 % |
| | Ikke-domeneeksperter | – | 1,5 % | ≈ 0,019 % |
| | Generelle x-risk-eksperter | – | 1,9 % | ≈ 0,025 % |
| Utryddelse, konstruerte patogener | Superforecastere | 0,1 % | 0,01 % | ≈ 0,0001 % |
| | Domeneeksperter (biorisiko) | 0,7 % | 1 % | ≈ 0,013 % |
| | Ikke-domeneeksperter | – | 0,1 % | ≈ 0,001 % |
| | Generelle x-risk-eksperter | – | 1 % | ≈ 0,013 % |
| Utryddelse, naturlige patogener | Superforecastere | 0,01 % | 0,0018 % | ≈ 0,00002 % |
| | Domeneeksperter (biorisiko) | 0,1 % | 0,01 % | ≈ 0,0001 % |
| | Ikke-domeneeksperter | – | 0,008 % | ≈ 0,0001 % |
| | Generelle x-risk-eksperter | – | 0,001 % | – |

#### > 1 % av befolkningen dør innen en 5-årsperiode (tabell 23)

| Hendelse | Gruppe | Til 2030 | Til 2050 | Til 2100 | Omregnet per år (2030 / 2050 / 2100) |
| --- | --- | --- | --- | --- | --- |
| Genmodifisert patogen | Superforecastere (N=89) | 0,25 % | 1,5 % | 4 % | 0,03 / 0,05 / 0,05 % |
| | Biorisiko-eksperter (N=14) | 1,22 % | 8 % | 10,25 % | 0,15 / 0,30 / 0,14 % |
| Ikke-genmodifisert (naturlig) patogen | Superforecastere (N=88) | 0,5 % | 1,69 % | 3,63 % | 0,06 / 0,06 / 0,05 % |
| | Biorisiko-eksperter (N=13) | 1 % | 5 % | 8,14 % | 0,13 / 0,18 / 0,11 % |

Rapporten skriver at ekspertenes tall er «consistent with or slightly lower than the probability suggested by historical base rates». Figur 14–15 viser også medianer for ikke-domeneeksperter og generelle x-risk-eksperter for 2100. For genmodifisert patogen står tallene 8 og 20 %, for naturlig 6 og 8,5 %. Fra teksten jeg har, kan jeg ikke avgjøre sikkert hvilket tall som hører til hvilken gruppe.

#### Forventet antall hendelser (tabell 23–24), kumulativt fra 2022

| Hendelse | Gruppe | Til 2024 | Til 2030 | Til 2050 | ≈ per år (fra 2050-tallet) |
| --- | --- | --- | --- | --- | --- |
| WHO erklærer PHEIC som dreper ≥ 10 000 | Superforecastere (N=33) | 0,5 | 2 | 7 | ≈ 0,25 hendelser/år |
| | Biorisiko-eksperter (N=5) | 0 | 1 | 5 | ≈ 0,18 hendelser/år |
| Laboratorielekkasje som dreper ≥ 1 000 | Superforecastere (N=32) | 0,013 | 0,15 | 0,68 | ≈ 2,4 %/år |
| | Biorisiko-eksperter (N=4) | 0,027 | 0,2 | 0,5 | ≈ 1,8 %/år |
| Biovåpen ≥ 1 000 døde, ikke-statlig aktør | SF / eksperter | 0 / 0 | 0,15 / 1 | 1 / 2 | – |
| Biovåpen ≥ 1 000 døde, statlig aktør | SF / eksperter | 0 / 0 | 0,024 / 0,05 | 1 / 1,4 | – |
| Biovåpen ≥ 100 000 døde, ikke-statlig aktør | SF / eksperter | 0 / 0 | 0,0005 / 0 | 0,038 / 0 | – |
| Biovåpen ≥ 100 000 døde, statlig aktør | SF / eksperter | 0 / 0 | 0,002 / 0 | 0,15 / 0 | – |

Rapporten sier at en median på 0 skal leses som «færre enn én», ikke bokstavelig null (fotnote 131). For små verdier er forventet antall hendelser ≈ sannsynlighet.

#### Andre kilder sitert i XPT

| Kilde | Anslag | Merknad |
| --- | --- | --- |
| Ord (2020) | 1 av 30 (≈ 3,3 %) innen 2120 | **Eksistensiell katastrofe** fra konstruerte pandemier. Dette er ikke det samme som utryddelse, men XPT-tabell 7 lister det under utryddelse |
| Sandberg & Bostrom (2008) | 2,1 % utryddelse innen 2100. Separat: 30 % sjanse for at den største konstruerte pandemien dreper ≥ 1 mill. innen 2100 | Uformell ekspertundersøkelse |
| Pamlin & Armstrong (2015) | 0,0001–5 % innen 2095 | |
| Metaculus (2021) | 0,2 % utryddelse innen 2100 | |

### 3b. FRI-LLM – menneskeskapt epidemi med ≥ 100 000 døde

Spørsmål: sannsynlighet for at et menneskeskapt patogenutslipp skjer **i 2028** og fører til ≥ 100 000 døde (eller $1 bill. i skade) innen 3 år. Altså en **årlig** sannsynlighet.

| Scenario | Eksperter (median) | Superforecastere (median) | Omregnet til 25 år |
| --- | --- | --- | --- |
| Grunnrisiko | 0,3 % (IQR 0,01–2 %) | 0,38 % (IQR 0,1–1,21 %) | ≈ 7–9 % |
| LLM-er matcher topp-virologer på feilsøkingstest | 1,5 % | 0,7 % | ≈ 16–32 % |
| LLM-er gjør 50 % av ikke-eksperter i stand til å syntetisere influensavirus | 1,25 % | 1,5 % | ≈ 27–31 % |
| Flere AI-evner kombinert | 2,3 % | – | ≈ 44 % |
| 50 %-syntese-scenariet **pluss** lukkede modeller, strenge anti-jailbreak-tiltak og lovpålagt DNA-screening (scenario P3) | 0,4 % (ned fra 1,25 %) | – | ≈ 10 % |

Studien fant at LLM-er allerede hadde passert virologi-terskelen i 2025. Median-respondenten trodde dette først ville skje etter 2030. Respondenter som var flinkere på andre lavsannsynlighetsspørsmål ga høyere grunnrisiko (0,93 % mot 0,08 %).

### 3c. Marani – naturlige epidemier etter intensitet (korrigerte tall)

Basert på utbruddsfrekvensen 2000–2019. Gjennomsnittlig gjentaksintervall *T* gir årlig sannsynlighet $1/T$.

| Hendelse (intensitet) | Gjentaksintervall *T* (95 % KI) | Per år | 25 år | 100 år («livstid») | Til 2100 (fra 2022) |
| --- | --- | --- | --- | --- | --- |
| COVID-19-lik (0,33 ‰/år, slik den faktisk ble med tiltak) | 129 år (120–140) | 0,78 % | ≈ 18 % | ≈ 54 % | ≈ 45 % |
| COVID-19 uten tiltak (8×, 2,63 ‰/år) | 523 år (450–622) | 0,19 % | ≈ 5 % | 17 % (oppgitt) | ≈ 14 % |
| …med 3× økning i utbruddsrate | ≈ 174 år | 0,57 % | ≈ 13 % | 44 % (oppgitt) | ≈ 35 % |
| Spanskesyke-lik (5,7 ‰/år) | 877 år (730–1081) | 0,11 % | ≈ 3 % | ≈ 11 % | ≈ 8,5 % |
| …med 3× økning i utbruddsrate | 292 år (243–360) | 0,34 % | ≈ 8 % | ≈ 29 % | ≈ 23 % |
| Spanskesyke-lik, slik risikoen var rundt 1918 | 181 år (151–223) | 0,55 % | – | – | – |

Historisk har den årlige sannsynligheten for en spanskesyke-lik hendelse variert mellom 0,11 % og 0,89 % (1600–i dag). Halen i fordelingen følger en potenslov med eksponent −0,71. Ti ganger høyere intensitet gir altså ca. 5 ganger lavere sannsynlighet.

> [!note] Korreksjonen (PNAS 120(12), mars 2023)
> Koden telte utbrudd i to påfølgende år som om de var i ett år, så utbruddsraten ble for høy. Alle tall over er de **korrigerte** verdiene. De opprinnelige, feilaktige tallene var: spanskesyke-lik i dag 400 år (0,25 %/år), med 3× rate 127 år, historisk 0,27–1,9 %/år, rundt 1918 91 år, COVID-lik 59 år, COVID uten tiltak 209 år.
>
> **«38 % i løpet av livet» i Significance-avsnittet er en rest fra det ukorrigerte tallet:** $1-(1-1/209)^{100} \approx 38\,\%$. Korreksjonen retter ikke Significance-avsnittet. Med korrigert tall (523 år) blir det ≈ 17 %, og ≈ 44 % med tredoblet utbruddsrate.
>
> Abstract sier 879 år og hovedteksten 877 år (begge 95 % KI 730–1081). Det er avrunding: $1/0{,}00114 \approx 877$.

### 3d. GH2050 – naturlige influensa-/koronaviruspandemier (tabell 13, Madhav et al. 2023)

| Antall døde | 1 år (oppgitt) | 5 år | 10 år | 25 år | Implisert per år fra 5 / 10 / 25 år | Til 2100 (76 år, konstant risiko) |
| --- | --- | --- | --- | --- | --- | --- |
| ≥ 1 mill. | 6 % | 28 % | 48 % | 80 % | 6,4 / 6,3 / 6,2 % | ≈ 99 % |
| ≥ 10 mill. | 4 % | 19 % | 35 % | 66 % | 4,1 / 4,2 / 4,2 % | ≈ 96 % |
| ≥ 25 mill. | 3 % | 12 % | 23 % | 48 % | 2,5 / 2,6 / 2,6 % | ≈ 86 % |
| ≥ 100 mill. | **1 %** | 3 % | 6 % | 14 % | **0,61 / 0,62 / 0,60 %** | ≈ 37 % (54 % hvis 1 %/år) |

Kommisjonens egne formuleringer i teksten:
- «more than 6% probability of a pandemic within 12 months … involving a million or more deaths»
- «3% probability of a pandemic involving 25 million or more deaths»
- «greater than 20% chance in the next 10 years» for ≥ 25 mill. døde
- «a potential one in seven risk of a pandemic killing 100 million people or more by 2050»
- I snitt 2,5 mill. pandemidødsfall per år (1,6 mill. fra influensa, 0,9 mill. fra korona), med null de fleste år
- Forventet årlig tap fra influensa er ca. dobbelt så høyt som fra koronavirus
- Resultatene skal brukes «to broadly position and inform thinking … rather than being interpreted as accurate estimates»

> [!note] 1 %-tallet for ≥ 100 mill. er trolig avrundet fra ≈ 0,6 %
> Tabellen oppgir 1 % for ett år. Men hvis risikoen virkelig var 1 % per år, skulle 25-årstallet vært ≈ 22 %, ikke 14 %. De tre lengre kolonnene gir alle uavhengig ≈ 0,6 % per år. Det stemmer også med kommisjonens egen formulering «one in seven by 2050» (= 14 %).
>
> Madhav et al. antok konstant (ikke-økende) risiko, så det er riktig å regne tilbake på denne måten. Tabellen bruker hele prosent, og teksten skriver «more than 6%» der tabellen sier 6 %. Samme mønster ses for ≥ 25 mill.: 3 % oppgitt, men ≈ 2,6 % implisert.
>
> Dette er min slutning. Madhavs uavrundede tall har jeg ikke sett.

## 4. Det som faktisk kan sammenlignes

### A. Naturlig pandemi der ≈ 1 % av verdens befolkning dør (≈ 80–100 mill.) ← beste sammenligningspunkt

Dette er det eneste nivået alle tre kildene for naturlig risiko dekker.

| Kilde | Hendelse | Til ≈ 2030 | Til 2050 | Til 2100 | ≈ per år |
| --- | --- | --- | --- | --- | --- |
| XPT, superforecastere | > 1 % dør innen 5 år, naturlig patogen | 0,5 % | 1,69 % | 3,63 % | 0,05–0,06 % |
| XPT, biorisiko-eksperter | > 1 % dør innen 5 år, naturlig patogen | 1 % | 5 % | 8,14 % | 0,11–0,18 % |
| Marani, dagens utbruddsrate | Spanskesyke-intensitet (≈ 1,7 % totalt) | ≈ 0,9 % | ≈ 3,1 % | ≈ 8,5 % | 0,11 % |
| Marani, 3× utbruddsrate | Spanskesyke-intensitet | ≈ 2,7 % | ≈ 9,2 % | ≈ 23,5 % | 0,34 % |
| GH2050 / Madhav | ≥ 100 mill. døde, kun influensa/korona | 3 % (5 år) | **14 %** («1 av 7») | ≈ 37 % (min ekstrapolering) | ≈ 0,6 % (1 % oppgitt) |

**Sprik: faktor ≈ 8–10** mellom laveste (XPT superforecastere) og høyeste (GH2050). Til 2050 er det 1,7 % mot 14 %.

GH2050 er høyest **selv om** den har strengere terskel (100 mill. mot ≈ 82 mill.) og bare dekker to virusfamilier. Den reelle uenigheten er derfor trolig enda større enn faktor 8–10. Marani (dagens rate) og XPT-ekspertene ligger nesten likt.

### B. Hvor bratt faller sannsynligheten med størrelsen? (formen på halen)

Alle kildene sier noe om hvor mye mindre sannsynlig en 10 ganger større hendelse er:

| Kilde | Sammenligning | Faller med faktor |
| --- | --- | --- |
| Marani | Potenslov, eksponent −0,71, per 10× intensitet | ≈ 5× |
| GH2050 | ≥ 10 mill. (4,2 %/år) → ≥ 100 mill. (0,6 %/år) | ≈ 7× |
| XPT superforecastere, naturlig | > 1 % (3,63 %) → > 10 % (1 %) innen 2100 | ≈ 3,6× |
| XPT biorisiko-eksperter, naturlig | > 1 % (8,14 %) → > 10 % (0,85 %) | ≈ 9,6× |
| XPT superforecastere, konstruert | > 1 % (4 %) → > 10 % (0,8 %) | ≈ 5× |
| XPT biorisiko-eksperter, konstruert | > 1 % (10,25 %) → > 10 % (3 %) | ≈ 3,4× |

Her er kildene påfallende enige: **10 ganger flere døde ≈ 3–10 ganger lavere sannsynlighet.** Det er en tykk hale. Ekstreme pandemier er altså ikke så mye sjeldnere enn moderate, som man kanskje intuitivt skulle tro.

### C. Naturlig katastrofe (> 10 % døde innen 5 år)

| Kilde | ≈ Per år | Til 2100 |
| --- | --- | --- |
| XPT, superforecastere | 0,013 % | 1 % |
| XPT, biorisiko-eksperter | 0,011 % | 0,85 % |
| XPT, generelle x-risk-eksperter | 0,025 % | 1,9 % |
| *Grov ekstrapolering av Marani* | 0,015–0,05 % | ≈ 1–3,5 % (3–10 % med 3× rate) |

*Ekstrapoleringen er min egen, ikke Maranis.* For at 10 % skal dø må intensiteten være ≈ 20 ‰/år (over 5 år) til 100 ‰/år (på 1 år), altså 3,5–17,5 ganger spanskesyken. Med eksponent −0,71 gir det 0,13–0,41 × spanskesyke-sannsynligheten. Dette er langt utenfor Maranis data, men havner nær XPT.

**Sprik: faktor ≈ 2.** Her er kildene mest enige.

### D. Menneskeskapte og konstruerte patogener

| Kilde | Hendelse | Hvem | ≈ Per år | Til 2050 | Til 2100 |
| --- | --- | --- | --- | --- | --- |
| XPT | Laboratorielekkasje ≥ 1 000 døde | SF / eksperter | 2,4 % / 1,8 % (forventet antall) | 0,68 / 0,5 hendelser | – |
| Sandberg & Bostrom | Største konstruerte pandemi ≥ 1 mill. døde | Eksperter | – | – | 30 % |
| FRI-LLM | Menneskeskapt (ulykke + bevisst) ≥ 100 000 døde | Eksperter / SF | 0,3 % / 0,38 % | ≈ 7–10 % (konstant) | ≈ 21–26 % (konstant) |
| XPT | Biovåpen ≥ 100 000 døde (statlig + ikke-statlig) | Superforecastere | ≈ 0,7 % (forventet antall) | ≈ 0,19 hendelser | – |
| | | Biorisiko-eksperter | «< 1» (median 0) | – | – |
| XPT | Genmodifisert patogen > 1 % døde | SF / eksperter | 0,05 % / 0,14–0,30 % | 1,5 % / 8 % | 4 % / 10,25 % |
| XPT | Konstruert patogen > 10 % døde | SF / eksperter | 0,010 % / 0,039 % | – | 0,8 % / 3 % |
| XPT | Konstruert patogen, utryddelse | SF / eksperter | ≈ 0,0001 % / 0,013 % | – | 0,01 % / 1 % |

Kommentarer:
- **XPT biovåpen ≥ 100 000 (SF ≈ 0,7 %/år) mot FRI-LLM ≥ 100 000 (0,3–0,38 %/år):** Nesten samme terskel. XPT-tallet er grovt (summen av to medianer fra N≈33–35, og forventet antall ≠ sannsynlighet). Likevel er det overraskende at superforecasterne i XPT (2022) ligger *høyere* enn i FRI-LLM (2025), selv om FRI-LLM også tar med ulykker. XPT-ekspertenes median var «< 1» hendelse innen 2050, så de bekrefter ikke tallet.
- **Superforecastere:** Natur og konstruksjon vurderes som omtrent like farlig (> 1 %: 4 % mot 3,63 %; > 10 %: 0,8 % mot 1 %).
- **Biorisiko-eksperter:** Konstruerte patogener vurderes som farligere. Forskjellen er liten på 1 %-nivå (10,25 % mot 8,14 %), men faktor 3,5 for katastrofe og faktor 100 for utryddelse.

## 5. Hvor stor er variasjonen?

| Type variasjon | Eksempel | Sprik |
| --- | --- | --- |
| Mellom kilder, naturlig ≈ 1 % døde | Til 2050: XPT SF 1,69 % vs. GH2050 14 % | **≈ 8×** |
| | Per år: Marani 0,11 % vs. GH2050 0,6 % (1 % oppgitt) | ≈ 5–9× |
| Mellom grupper, naturlig ≈ 1 % døde | XPT SF 3,63 % vs. biorisiko-eksperter 8,14 % (2100) | ≈ 2× |
| Mellom grupper, naturlig katastrofe | XPT 0,85 % vs. 1,9 % | ≈ 2× |
| Mellom grupper, konstruert katastrofe | XPT 0,8 % (SF) vs. 5 % (x-risk-eksperter) | ≈ 6× |
| Mellom grupper, konstruert utryddelse | XPT 0,01 % vs. 1 % | **≈ 100×** |
| Mellom individer, samme spørsmål | FRI-LLM eksperter, IQR 0,01–2 % (kun midtre halvdel!) | **≈ 200×** |
| | FRI-LLM: gode vs. dårlige på kalibreringsspørsmål, 0,93 % vs. 0,08 % | ≈ 12× |
| Over tid, samme gruppe | XPT SF konstruert utryddelse: 0,1 % → 0,01 % etter turneringen | 10× |
| | XPT eksperter naturlig utryddelse: 0,1 % → 0,01 % | 10× |
| Samme kilde før/etter feilretting | Marani spanskesyke-lik: 0,25 %/år → 0,11 %/år | ≈ 2,3× |
| Mellom kilder, «utryddelse»/eksistensiell katastrofe fra biorisiko | Ord 3,3 % vs. XPT SF 0,012 % | **≈ 275×** (men ulik definisjon) |
| Betingelser/scenario | FRI-LLM: 0,3 % → 2,3 % ved kombinerte AI-evner | ≈ 8× |
| Halens helning | 10× flere døde → 3–10× lavere sannsynlighet, i alle kilder | ≈ 3× |

**Oppsummert:**

1. **Naturlig pandemi der ≈ 1 % dør** er det beste sammenligningspunktet. Spriket er ca. **faktor 8–10** (1,7–14 % til 2050). GH2050/Madhav er klart høyest, XPT-superforecasterne lavest. Marani og XPT-ekspertene ligger midt imellom og nesten likt.
2. **Halens form** er kildene overraskende enige om. Én størrelsesorden flere døde gir 3–10 ganger lavere sannsynlighet. Uenigheten handler altså mer om *nivået* enn om *formen*.
3. **Naturlig katastrofe (> 10 %)** ligger rundt 1 % til 2100 i alle anslag, med ca. faktor 2 i sprik.
4. **Menneskeskapte/konstruerte patogener** har større sprik: faktor 6 mellom grupper for katastrofe, og faktor 100 for utryddelse. Her finnes nesten ingen historiske data.
5. **Utryddelse** er der uenigheten er størst, med mer enn to størrelsesordener.
6. Mønsteret: **jo større og mer «ny» hendelsen er, jo større blir spriket.** Det gjelder også individene innad i en gruppe (IQR på faktor 200 i FRI-LLM).

## 6. Forbehold

- Omregningene antar konstant årlig risiko. Det er Madhavs egen antakelse, men ikke Maranis eller FRI-LLMs.
- **XPT «domeneeksperter» i tabell 22 er trolig bare biorisiko-ekspertene (N≈7).** Tabell 7 oppgir «XPT biorisk experts 1.01%» (N=7) for utryddelse, og det er nøyaktig 1 % (konstruert) + 0,01 % (naturlig) fra tabell 22. Teksten omtaler dem også som «biosecurity experts». Fotnote 31 nevner N=45 eksperter fra AI, atom og bio, men det ser ut til å gjelde hele utvalget. Uansett er N svært lav.
- XPT-ekspertenes N på hendelsestellingene er 4–7. Medianene er derfor svært usikre.
- Katastrofe-/utryddelsesspørsmålene om patogener var ikke med i selve XPT-turneringen, bare i undersøkelser før og etter, uten begrunnelser.
- Marani ekskluderer epidemier etter 1945 og pågående epidemier når fordelingen tilpasses. Tallene her er korrigerte ([PNAS 120(12) e2302169120](https://doi.org/10.1073/pnas.2302169120)). Significance-avsnittet («38 %») ble ikke rettet og bør ikke siteres.
- GH2050 dekker bare influensa og koronavirus. Kommisjonen skriver selv at tallene ikke skal tolkes som presise anslag.
- FRI-LLM regner også $1 bill. i skade som utløsende, og dekker kun menneskeskapte utslipp.
- Kildegrunnlag: FRI-LLM, Marani og korreksjonen er lest i sin helhet. For XPT er sammendraget og biorisiko-kapitlet lest (tabell 2, 3, 7 og 22–24). For GH2050 er del 6 lest (tabell 12–14).

## Kilder

- [Forecasting LLM-enabled biorisk and the efficacy of safeguards (FRI, 2025)](https://forecastingresearch.org/pdf/llm-enabled-biorisk.pdf)
- [Existential Risk Persuasion Tournament (FRI, 2023)](https://forecastingresearch.org/pdf/existential-risk-persuasion-tournament.pdf)
- [Marani et al. 2021, Intensity and frequency of extreme novel epidemics, PNAS](https://research.unipd.it/bitstream/11577/3457653/2/marani-et-al-2021-intensity-and-frequency-of-extreme-novel-epidemics.pdf)
- [Correction for Marani et al. (PNAS 120(12), 2023)](https://doi.org/10.1073/pnas.2302169120)
- [Global Health 2050, Lancet-kommisjonen (2024)](https://globalhealth2050.org/files/2024/10/EMBARGOED_Global-Health-2050.pdf)
