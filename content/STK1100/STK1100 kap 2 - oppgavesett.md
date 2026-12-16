---
tags: [STK1100, sannsynlighet, oppgaver]
---

# STK1100 kap. 2 — Betinget sannsynlighet og uavhengighet: oppgavesett

> [!info] Om settet
> Oppgavene fra kapittel 2 i bussdata-boka mi, *Sannsynlighet og statistikk med bussdata*. Pensum er Devore, Berk & Carlton (3. utg.) 2.4–2.5 og forelesningsnotatene §3–4. Alle oppgavene er egne; ingen er kopiert fra læreboka, notatene eller eksamenssett.
>
> | Merke | Type |
> |---|---|
> | ✏️ | penn og papir, som på eksamen |
> | 💻 | Python (krever datasettet fra boka) |
> | 🔍 | utforskning, uten ett fasitsvar |
> | ★ | vanskeligere |
>
> Fasit og hint: [[STK1100 kap 2 - fasit]] · Forrige kapittel: [[STK1100 kap 1 - oppgavesett]]

> [!abstract]- Det du trenger fra kapitlet (klikk for å åpne)
> **Betinget sannsynlighet.** For $\Pr(B) > 0$ er $\Pr(A \mid B) = \Pr(A \cap B)/\Pr(B)$. **Teorem 2.1:** for fast $B$ er $A \mapsto \Pr(A \mid B)$ et sannsynlighetsmål, så alle regnereglene fra kapittel 1 gjelder med $B$ bak streken.
>
> **Multiplikasjonsregelen.** $\Pr(A \cap B) = \Pr(A \mid B)\Pr(B)$, og generelt $\Pr(A_1 \cap \cdots \cap A_n) = \Pr(A_1)\Pr(A_2 \mid A_1) \cdots \Pr(A_n \mid A_1 \cap \cdots \cap A_{n-1})$.
>
> **Loven om total sannsynlighet.** Hvis $B_1, \ldots, B_k$ er en partisjon med $\Pr(B_j) > 0$, er $\Pr(A) = \sum_j \Pr(A \mid B_j)\Pr(B_j)$, et vektet gjennomsnitt.
>
> **Bayes' formel.** $\Pr(A_i \mid B) = \dfrac{\Pr(B \mid A_i)\Pr(A_i)}{\sum_j \Pr(B \mid A_j)\Pr(A_j)}$. Posterior ∝ likelihood × prior. **Odds-form:** posterior-odds = likelihood-rate × prior-odds, der oddsen for $A$ er $\Pr(A)/\Pr(A^c)$.
>
> **Uavhengighet.** $A$ og $B$ er uavhengige hvis $\Pr(A \cap B) = \Pr(A)\Pr(B)$. Da er også komplementene uavhengige (proposisjon 2.6). $A_1, \ldots, A_n$ er gjensidig uavhengige hvis produktregelen holder for *alle* delmengder av dem med minst to elementer. Parvis uavhengighet er svakere.
>
> **Betinget uavhengighet** gitt $C$: $\Pr(A \cap B \mid C) = \Pr(A \mid C)\Pr(B \mid C)$. Det gir ikke uavhengighet, og omvendt.
>
> **Serie og parallell** (uavhengige ledd med $\Pr(A_j) = p_j$): alle fungerer med sannsynlighet $\prod p_j$, minst én fungerer med sannsynlighet $1 - \prod (1 - p_j)$.

> [!example] Data brukt i oppgavene
> Datasettet `turer` har én rad per busstur, med forsinkelse i minutter ved første stopp og ved endestopp, for åtte linjer i Bergen og Oslo, 19.10.–22.11.2026. La
> - $S$ = «mer enn 3 min forsinket ut fra første stopp»
> - $F$ = «mer enn 3 min forsinket ved endestopp»
>
> **Oslo buss 31** har 10 626 turer. 936 av dem startet forsinket. $\Pr_n(F) = 0{,}450$, $\Pr_n(F \mid S) = 0{,}757$ og $\Pr_n(F \mid S^c) = 0{,}421$. Brukt som «test» for $F$ har starten $\Pr_n(S \mid F) = 0{,}148$ og $\Pr_n(S \mid F^c) = 0{,}039$.
>
> **Etterfølgende turer** (samme linje, retning og dag): sjansen for at en tur er forsinket ved endestopp, avhengig av den forrige turen.
>
> | Linje | $\Pr(F)$ | forrige forsinket | forrige i rute |
> |---|---|---|---|
> | Bergen buss 20 | 0,458 | 0,533 | 0,395 |
> | Bergen buss 3 | 0,248 | 0,350 | 0,215 |
> | Bergen ekspress 50E | 0,123 | 0,267 | 0,103 |
> | Oslo T-bane 2 | 0,250 | 0,413 | 0,196 |
> | Oslo buss 31 | 0,453 | 0,601 | 0,331 |
> | Oslo buss 37 | 0,485 | 0,593 | 0,383 |
> | Oslo trikk 12 | 0,497 | 0,623 | 0,374 |

---

## 2.2 Definisjonen av betinget sannsynlighet

> [!note] Eksempel 2.1
> Et utvalg av 200 turer:
>
> | | forsinket ved slutt ($F$) | ikke ($F^c$) | sum |
> |---|---|---|---|
> | **forsinket ved start** ($S$) | 12 | 4 | 16 |
> | **i rute ved start** ($S^c$) | 48 | 136 | 184 |
> | **sum** | 60 | 140 | 200 |
>
> $\Pr(F) = 0{,}30$, $\Pr(F \mid S) = 12/16 = 0{,}75$ (teller i en rad) og $\Pr(S \mid F) = 12/60 = 0{,}20$ (teller i en kolonne).

**Oppgave 2.1** ✏️ Bruk tabellen i eksempel 2.1.

a) Finn $\Pr(F \mid S^c)$, $\Pr(S^c \mid F)$ og $\Pr(F^c \mid S)$.
b) Sjekk at $\Pr(F \mid S) + \Pr(F^c \mid S) = 1$. Er $\Pr(F \mid S) + \Pr(F \mid S^c) = 1$? Forklar.
c) Formuler $\Pr(F \mid S)$ og $\Pr(S \mid F)$ med ord. Hvilken er interessant for en passasjer midt på ruta, og hvilken for en som vil finne *årsaken* til at bussen kom sent fram?

**Oppgave 2.2** ✏️ Vis med et moteksempel at $B \mapsto \Pr(A \mid B)$ (med $A$ holdt fast) *ikke* er et sannsynlighetsmål. (Hint: hva er $\Pr(A \mid B) + \Pr(A \mid B^c)$ i eksempel 2.1?)

**Oppgave 2.3** ✏️ Vis at hvis $B \subseteq A$, er $\Pr(A \mid B) = 1$, og at hvis $A \cap B = \emptyset$, er $\Pr(A \mid B) = 0$. Tolk begge.

**Oppgave 2.4** ✏️ Vis at $\Pr(A \mid B) \ge \Pr(A \cap B)$. Når er det likhet?

**Oppgave 2.5** 💻🔍 Velg en linje og en terskel $t$ i stedet for 3 minutter. Regn ut $\Pr_n(F_t \mid S_t)$ og $\Pr_n(F_t \mid S_t^c)$, der $S_t$ og $F_t$ er «mer enn $t$ minutter forsinket» ved start og slutt. Plott begge som funksjon av $t$ for $t$ fra 0 til 10. Hva skjer når $t$ blir stor, og hvorfor blir kurven for $\Pr_n(F_t \mid S_t)$ etter hvert hakkete?

## 2.3 Multiplikasjonsregelen

**Oppgave 2.6** ✏️ En kontrollør velger tilfeldig tre av de 10 turene på en linje i løpet av morgenen, én etter én og uten tilbakelegging. 4 av de 10 turene er forsinket. Bruk multiplikasjonsregelen (ikke kombinatorikk) til å finne sannsynligheten for at alle tre kontrollerte turer er forsinket. Sjekk svaret med $\binom{4}{3}/\binom{10}{3}$.

**Oppgave 2.7** ✏️ (Første i rute) En linje har 5 avganger i timen. Hver buss er i rute med sannsynlighet $p$ hvis den forrige var i rute, og med sannsynlighet $q$ hvis den forrige var forsinket. Den første bussen er i rute med sannsynlighet $p_0$. Finn sannsynligheten for at den *tredje* bussen er den første som er i rute. Hva blir svaret hvis $p = q = p_0$?

## 2.4 Loven om total sannsynlighet

**Oppgave 2.8** ✏️ Forklar hvorfor kravet $\Pr(B_j) > 0$ i loven om total sannsynlighet egentlig kan droppes, hvis vi skriver $\Pr(A \cap B_j)$ i stedet for $\Pr(A \mid B_j)\Pr(B_j)$ for de $j$ der $\Pr(B_j) = 0$.

**Oppgave 2.9** ✏️ Halvparten av turene dine er med buss 3 (forsinket med sannsynlighet 0,25), 30 % med buss 20 (0,45), og resten med ekspress 50E (0,12). Hva er sannsynligheten for at en tilfeldig tur er forsinket?

**Oppgave 2.10** ✏️ (Loven med betingelse) Vis at hvis $B_1, \ldots, B_k$ er en partisjon og $\Pr(C \cap B_j) > 0$ for alle $j$, er

$$\Pr(A \mid C) = \sum_j \Pr(A \mid B_j \cap C)\Pr(B_j \mid C).$$

(Hint: teorem 2.1. Bruk loven om total sannsynlighet på målet $\Pr(\cdot \mid C)$.)

## 2.5 Bayes' formel

> [!note] Eksempel 2.4 (varselappen)
> 20 % av turene blir forsinket. Når turen blir forsinket, varsler appen i 80 % av tilfellene (sensitivitet). Når den ikke blir det, varsler appen likevel i 10 % av tilfellene (spesifisitet 90 %). Gitt varsel er
> $$\Pr(F \mid V) = \frac{0{,}8 \cdot 0{,}2}{0{,}8 \cdot 0{,}2 + 0{,}1 \cdot 0{,}8} = \frac{2}{3}.$$

**Oppgave 2.11** ✏️ Gjør eksempel 2.4 på nytt når bare 2 % av turene blir forsinket. Hva er nå $\Pr(F \mid V)$? Hva sier det om varslingsapper for linjer som nesten alltid er i rute?

**Oppgave 2.12** ✏️ Hvor høy må spesifisiteten være i oppgave 2.11 for at et varsel skal bety minst 50 % sjanse for forsinkelse?

> [!note] Eksempel 2.5 (hvilken linje var det?)
> Velg en tilfeldig Oslo-tur. Du får bare vite at den kom mer enn 10 minutter forsinket fram ($B$).
>
> | Linje | prior $\Pr(A_i)$ | likelihood $\Pr(B \mid A_i)$ | posterior $\Pr(A_i \mid B)$ |
> |---|---|---|---|
> | T-bane 2 | 0,220 | 0,023 | 0,080 |
> | buss 31 | 0,290 | 0,069 | 0,317 |
> | buss 37 | 0,311 | 0,077 | 0,383 |
> | trikk 12 | 0,180 | 0,077 | 0,220 |
>
> Buss 37 og trikk 12 har nesten samme likelihood, men buss 37 har flere turer og vinner derfor posterioren.

**Oppgave 2.13** 💻🔍 Gjenta eksempel 2.5 med terskel 3, 10 og 30 minutter. Hvordan endrer posterioren seg? Endrer rekkefølgen mellom linjene seg, og hvilken linje «tar over» de virkelig store forsinkelsene? Forklar med likelihood og prior.

> [!note] Eksempel 2.6 (dårlige dager)
> En dag er «normal» ($N$) eller «dårlig» ($D$), med $\Pr(D) = 0{,}1$. Hver buss er forsinket med sannsynlighet 0,2 på en normal dag og 0,7 på en dårlig dag. Ser du at første buss er forsinket, er $\Pr(D \mid F_1) = 0{,}28$. Er bussene uavhengige *gitt dagtypen*, kan 0,28 brukes som ny prior, og etter to forsinkede busser er $\Pr(D \mid F_1 \cap F_2) \approx 0{,}576$.

**Oppgave 2.14** ✏️ Regn ut $\Pr(D \mid F_1 \cap F_2)$ direkte, i ett steg, med $\Pr(F_1 \cap F_2 \mid D) = 0{,}7^2$ og $\Pr(F_1 \cap F_2 \mid N) = 0{,}2^2$. Får du det samme? Bevis generelt at de to fremgangsmåtene gir samme svar under betinget uavhengighet.

**Oppgave 2.15** 💻🔍 Fortsett eksempel 2.6: hvor mange forsinkede busser på rad må du se før du er over 95 % sikker på at det er en dårlig dag? Hva om prioren var 0,01? Plott posterioren mot antall forsinkede busser for begge priorene.

**Oppgave 2.16** ✏️ Løs eksempel 2.4 med odds-formen. Forklar hvorfor odds-formen gjør oppdateringen steg for steg i eksempel 2.6 til ren multiplikasjon.

## 2.6 Uavhengighet

**Oppgave 2.17** ✏️ Bevis proposisjon 2.5: hvis $\Pr(B) > 0$, er $A$ og $B$ uavhengige hvis og bare hvis $\Pr(A \mid B) = \Pr(A)$.

**Oppgave 2.18** ✏️ Vis at hvis $\Pr(B) = 0$ eller $\Pr(B) = 1$, er $B$ uavhengig av *enhver* hendelse $A$. Hva betyr det at en hendelse er uavhengig av seg selv? Finn alle slike hendelser.

> [!note] Eksempel 2.7 (parvis, men ikke gjensidig)
> $\Omega = \{1, 2, 3, 4\}$ uniformt, $A = \{1, 2\}$, $B = \{1, 3\}$, $C = \{1, 4\}$. Hvert par er uavhengig, men $\Pr(A \cap B \cap C) = 1/4 \neq 1/8$.

**Oppgave 2.19** ✏️ Hvor mange likheter må sjekkes for at $n$ hendelser skal være uavhengige? (Hint: $\sum_k \binom{n}{k} = 2^n$.)

**Oppgave 2.20** ✏️ Vis at hvis $A_1, A_2, A_3$ er uavhengige, er $A_1 \cap A_2$ og $A_3$ uavhengige, og $A_1 \cup A_2$ og $A_3$ uavhengige.

**Oppgave 2.21** ✏️ La $\Omega = \{1, \ldots, 6\}$, $A = \{2, 4, 6\}$ og $B = \{1, 2\}$.

a) Vis at $A$ og $B$ er uavhengige under uniform sannsynlighet.
b) Finn et annet sannsynlighetsmål på $\Omega$ (gi $p_1, \ldots, p_6$) der $A$ og $B$ er avhengige.
c) ★ Finn et sannsynlighetsmål der ingen av utfallene har sannsynlighet $1/6$, men $A$ og $B$ likevel er uavhengige.

**Oppgave 2.22** ✏️ (Minst én) La $A_1, \ldots, A_n$ være uavhengige med $\Pr(A_j) = p_j$. Vis at

$$\Pr(\text{minst én av } A_j \text{ inntreffer}) = 1 - \prod_{j=1}^n (1 - p_j).$$

(Hint: De Morgan og proposisjon 2.6, utvidet til $n$ hendelser.) Finn sannsynligheten for at minst én av 10 uavhengige turer er forsinket, når hver er forsinket med sannsynlighet 0,25.

**Oppgave 2.23** 💻🔍 Tabellen over etterfølgende turer viser at sjansen for forsinkelse er høyere når forrige tur var forsinket. Gjør det samme for turer som er to, tre, fem og ti avganger fra hverandre (bruk `shift(k)`). Hvordan avtar avhengigheten med avstanden? Hva forventer du hvis avhengigheten skyldes «smitte» fra tur til tur, og hva forventer du hvis den skyldes at noen *dager* er dårlige?

**Oppgave 2.24** 💻🔍 Sammenlign turer i *motsatt* retning samme dag og samme time. Er de avhengige? Det er ofte samme buss som snur ved endestoppet. Hva ville du forventet da?

## 2.7 Betinget uavhengighet

> [!note] Eksempel 2.8
> Med tallene fra eksempel 2.6, og to busser som er betinget uavhengige gitt dagtypen:
> $\Pr(F_1) = 0{,}7 \cdot 0{,}1 + 0{,}2 \cdot 0{,}9 = 0{,}25$ og $\Pr(F_1 \cap F_2) = 0{,}7^2 \cdot 0{,}1 + 0{,}2^2 \cdot 0{,}9 = 0{,}085 \neq 0{,}25^2$. Bussene er *avhengige*: $\Pr(F_2 \mid F_1) = 0{,}34$.

**Oppgave 2.25** ✏️ Regn ut $\Pr(F_2 \mid F_1^c)$ eksakt i eksempel 2.8. En simulering av modellen ga omtrent 0,220.

**Oppgave 2.26** 💻🔍 Kan modellen i eksempel 2.8 forklare dataene? Velg én linje. Del dagene i «dårlige» og «normale» etter andelen forsinkede turer den dagen (for eksempel: dårlig hvis andelen er over 75-persentilen). Regn så $\Pr(F \mid \text{forrige } F)$ og $\Pr(F)$ *innenfor* hver dagtype. Forsvinner avhengigheten? Hva sier svaret om «smitte» mot «felles årsak»?

**Oppgave 2.27** ✏️ Konstruer et eksempel der $A$ og $B$ er uavhengige, men *ikke* betinget uavhengige gitt $C$. (Hint: to busser som er i rute uavhengig av hverandre med sannsynlighet $1/2$, og $C$ = «nøyaktig én av dem er i rute».)

## 2.8 Pålitelighet: serie og parallell

**Oppgave 2.28** ✏️ To busser (linje 3 og 20) kan begge ta deg til sentrum, og de er i rute med sannsynlighet 0,75 og 0,55, uavhengig av hverandre. Du tar den som kommer først, men du rekker toget bare hvis bussen er i rute. Kan du bruke parallellformelen her? Hva betyr det egentlig at systemet «fungerer»?

**Oppgave 2.29** ✏️★ Et system består av to delsystemer i serie. Det første er to komponenter i parallell (hver fungerer med sannsynlighet 0,9), det andre er én komponent (0,95). Alle er uavhengige. Finn sannsynligheten for at systemet fungerer. Tegn systemet. Gi en tolkning som en reise.

**Oppgave 2.30** 🔍 Hvor mange uavhengige reserveplaner, hver med sannsynlighet 0,5, trenger du for å komme fram med sannsynlighet minst 0,99? Hvordan endrer svaret seg hvis planene er positivt avhengige? Argumenter uten å regne.

## 2.9 Feilslutninger, simulering og blandede oppgaver

> [!note] Simpsons paradoks (konstruerte tall)
> | | Linje X | | Linje Y | |
> |---|---|---|---|---|
> | | turer | forsinket | turer | forsinket |
> | rushtid | 800 | 400 (50 %) | 200 | 120 (60 %) |
> | utenom rush | 200 | 20 (10 %) | 800 | 120 (15 %) |
> | **totalt** | **1000** | **420 (42 %)** | **1000** | **240 (24 %)** |
>
> X er bedre enn Y både i rushtiden og utenom, men dårligere totalt.

**Oppgave 2.31** ✏️ Skriv $\Pr(F \mid X)$ og $\Pr(F \mid Y)$ i tabellen som vektede gjennomsnitt med loven om total sannsynlighet (betinget på linje), og vis nøyaktig hvor paradokset kommer fra. Hvilket tall er det «riktige» å bruke hvis du skal velge linje en morgen i rushtiden?

**Oppgave 2.32** 💻🔍 Let etter Simpsons paradoks i bussdataene: velg par av linjer og del opp etter tid på døgnet, dagtype eller retning. (Jeg lette med 5 tidsperioder, 3 dagtyper og retning, med terskel 1, 3 og 5 minutter, og fant ingen, men jeg lette ikke overalt.) Hvorfor er paradokset sjeldent? Hva må til for at det skal oppstå?

**Oppgave 2.33** ✏️ Tre busser kommer, hver forsinket med sannsynlighet 0,3, uavhengig. Finn sannsynligheten for at alle tre er forsinket, *gitt at minst to er det*.

**Oppgave 2.34** 💻🔍 Betingede sannsynligheter kan simuleres ved å forkaste simuleringene der betingelsen ikke inntraff. Hva skjer med presisjonen når betingelsen blir sjelden (for eksempel «alle ti av ti busser forsinket» med $p = 0{,}3$)? Hvor mange simuleringer «kaster» du? Foreslå en bedre måte å regne ut slike sannsynligheter på.

**Oppgave 2.35** ✏️ (Eksamensstil) Et selskap har to typer busser: 70 % er nye, 30 % er gamle. En ny buss får teknisk feil på en tur med sannsynlighet 0,01, en gammel med sannsynlighet 0,05.

a) Hva er sannsynligheten for at en tilfeldig tur får teknisk feil?
b) En tur fikk teknisk feil. Hva er sannsynligheten for at bussen var gammel?
c) Den samme bussen kjører en tur til, og får feil igjen. Hva er nå sannsynligheten for at den er gammel? Hvilken antagelse gjør du?
d) Er hendelsene «feil på tur 1» og «feil på tur 2» uavhengige? Regn ut.

**Oppgave 2.36** ✏️ Vis at $\Pr(A \mid B) > \Pr(A)$ hvis og bare hvis $\Pr(B \mid A) > \Pr(B)$ (når alt er definert og positivt). Tolk: «$B$ gjør $A$ mer sannsynlig» er symmetrisk.

**Oppgave 2.37** ✏️★ Vis at hvis $\Pr(A \mid B) > \Pr(A \mid B^c)$, er $\Pr(A \mid B) > \Pr(A) > \Pr(A \mid B^c)$. (Hint: loven om total sannsynlighet sier at $\Pr(A)$ er et vektet snitt.)

**Oppgave 2.38** ✏️ En pendler ankommer holdeplassen på et tilfeldig tidspunkt. Med sannsynlighet $1/3$ går neste buss om 0–5 minutter, ellers om 5–15 minutter. Hun gir opp og går hvis hun må vente mer enn 10 minutter. Innenfor hvert intervall er ventetiden uniformt fordelt. Hva er sannsynligheten for at hun gir opp? Gitt at hun ikke ga opp, hva er sannsynligheten for at hun ventet mindre enn 5 minutter?

**Oppgave 2.39** 🔍💻 (Prosjekt) Bruk loven om total sannsynlighet til å forklare *hvorfor* $\Pr(F)$ er forskjellig for Oslo buss 31 og 37. Del opp etter tid på døgnet. Skyldes forskjellen at linjene er ulike *innenfor* hver periode, eller at de kjører ulik andel av turene sine i rushtiden? Lag en tabell som skiller de to effektene.

---

*Data: Entur sanntidsdata (SIRI ET), NLOD 2.0, via sentur.no.*
