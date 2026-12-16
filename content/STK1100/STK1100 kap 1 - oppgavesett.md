---
tags: [STK1100, sannsynlighet, oppgaver]
---

# STK1100 kap. 1 — Sannsynlighetsrom: oppgavesett

> [!info] Om settet
> Oppgavene fra kapittel 1 i bussdata-boka mi, *Sannsynlighet og statistikk med bussdata*. Pensum er Devore, Berk & Carlton (3. utg.) 2.1–2.3 og forelesningsnotatene §1–2. Alle oppgavene er egne; ingen er kopiert fra læreboka, notatene eller eksamenssett.
>
> | Merke | Type |
> |---|---|
> | ✏️ | penn og papir, som på eksamen |
> | 💻 | Python (krever datasettet fra boka) |
> | 🔍 | utforskning, uten ett fasitsvar |
> | ★ | vanskeligere |
>
> Fasit og hint: [[STK1100 kap 1 - fasit]] · Neste kapittel: [[STK1100 kap 2 - oppgavesett]]

> [!abstract]- Det du trenger fra kapitlet (klikk for å åpne)
> **Sannsynlighetsrom** $(\Omega, \mathcal{F}, \Pr)$: utfallsrommet (hva *kan* skje), hendelsene (hva vi kan *avgjøre*) og sannsynlighetsmålet.
>
> **σ-algebra.** $\mathcal{F}$ er en familie av delmengder av $\Omega$ slik at (1) $\Omega \in \mathcal{F}$, (2) $A \in \mathcal{F} \Rightarrow A^c \in \mathcal{F}$ og (3) $A_1, A_2, \ldots \in \mathcal{F} \Rightarrow \bigcup_n A_n \in \mathcal{F}$. Kreves (3) bare for to mengder, heter det en **algebra**.
>
> **Proposisjon 1.3.** Hvis $D_1, \ldots, D_k$ er en partisjon av $\Omega$, er alle unioner av biter, $\bigcup_{i \in I} D_i$ for $I \subseteq \{1, \ldots, k\}$, en σ-algebra med $2^k$ elementer. Den er den minste σ-algebraen som inneholder alle $D_i$.
>
> **Kolmogorovs aksiomer.** (1) $\Pr(A) \ge 0$, (2) $\Pr(\Omega) = 1$, (3) for parvis disjunkte $A_1, A_2, \ldots$ er $\Pr(\bigcup_n A_n) = \sum_n \Pr(A_n)$.
>
> **Teorem 1.4 (regneregler).** $\Pr(\emptyset) = 0$; endelig additivitet; $\Pr(A^c) = 1 - \Pr(A)$; $\Pr(B \setminus A) = \Pr(B) - \Pr(A \cap B)$; $A \subseteq B \Rightarrow \Pr(A) \le \Pr(B)$; $0 \le \Pr(A) \le 1$; $\Pr(A \cup B) = \Pr(A) + \Pr(B) - \Pr(A \cap B)$.
>
> **Teorem 1.5 (kontinuitet).** For en voksende følge $A_1 \subseteq A_2 \subseteq \cdots$ er $\Pr(\bigcup_n A_n) = \lim_n \Pr(A_n)$. For en avtagende følge $B_1 \supseteq B_2 \supseteq \cdots$ er $\Pr(\bigcap_n B_n) = \lim_n \Pr(B_n)$.
>
> **Proposisjon 1.6.** På et endelig $\Omega = \{\omega_1, \ldots, \omega_k\}$ er hvert sannsynlighetsmål gitt ved $\Pr(A) = \sum_{\omega_j \in A} p_j$, der $p_j \ge 0$ og $\sum p_j = 1$. Hvis alle utfallene er like sannsynlige, er $\Pr(A) = |A|/|\Omega|$.
>
> **Det empiriske målet.** For observasjoner $\omega_1, \ldots, \omega_n$ er $\Pr_n(A)$ andelen av observasjonene som havner i $A$. Det er et sannsynlighetsmål.
>
> **Telling.** Når du velger $k$ av $n$, er antallet $n^k$ (med rekkefølge, med tilbakelegging), $n!/(n-k)!$ (med rekkefølge, uten tilbakelegging) eller $\binom{n}{k}$ (uten rekkefølge, uten tilbakelegging).

> [!example] Data brukt i oppgavene
> Datasettet `turer` har én rad per busstur, med forsinkelse i minutter ved første stopp (`forsinkelse_start`) og ved endestopp (`forsinkelse_slutt`). Det dekker åtte linjer i Bergen og Oslo, 19.10.–22.11.2026.
>
> For **Oslo buss 37** er det 11 414 turer. La
> - $A$ = «mer enn 3 min forsinket ved første stopp»: inntreffer på **558** turer
> - $B$ = «mer enn 3 min forsinket ved endestopp»: inntreffer på **5518** turer
> - $A \cap B$: **502** turer, og $A \cup B$: **5574** turer
>
> I Python: `A = oslo37["forsinkelse_start"] > 3` og `B = oslo37["forsinkelse_slutt"] > 3`. Da er `&` snitt, `|` union og `~` komplement.

---

## 1.2 Utfallsrom

**Oppgave 1.1** ✏️ Skriv opp et rimelig utfallsrom for hvert eksperiment. Si om det er endelig, tellbart uendelig eller overtellbart.

a) Du ser på tre busser etter hverandre og noterer for hver om den er i rute eller forsinket.
b) Du teller antall forsinkede busser blant de tre i a).
c) Du måler ventetiden din på holdeplassen, i sekunder.
d) Du noterer hvilken av linjene 31 og 37 som kommer først, og hvor mange minutter du venter på den.

Sammenlign a) og b): hvorfor er det nyttig å ha *mer* detaljerte utfall enn det spørsmålet ditt krever?

**Oppgave 1.2** 🔍 Hver tur har variablene `forsinkelse_start` og `forsinkelse_slutt`. Foreslå to *forskjellige* utfallsrom for eksperimentet «velg en tilfeldig tur og se på den», ett grovt og ett detaljert. Hva er fordelen med hvert?

## 1.3 Hendelser og mengdeoperasjoner

**Oppgave 1.3** ✏️💻 Med $A$ og $B$ for buss 37 som over: uttrykk hendelsene som mengdeuttrykk, og finn antallet. Tallene i databoksen er nok til å regne for hånd.

a) Bussen er i rute både ved start og ved endestopp.
b) Nøyaktig én av $A$ og $B$ inntreffer.
c) Bussen er forsinket ved start, men har tatt det inn igjen ved endestopp.

Sjekk at tallet ditt i a) og antallet for $A \cup B$ summerer seg til antall turer. Hvorfor må de det?

**Oppgave 1.4** ✏️ De Morgans lover sier at $(A \cup B)^c = A^c \cap B^c$ og $(A \cap B)^c = A^c \cup B^c$. Bevis den andre loven på to måter:

a) direkte, ved å vise at hver side er en delmengde av den andre;
b) ved å bruke den første loven på $A^c$ og $B^c$ og så ta komplement på begge sider. Du trenger at $(A^c)^c = A$. Hvorfor stemmer det?

**Oppgave 1.5** 💻 Sjekk De Morgans lover på bussdataene med `A` og `B` (hint: `(~(A | B) == (~A & ~B)).all()`). Hvorfor *beviser* ikke en slik sjekk loven, selv om den gir `True`?

**Oppgave 1.6** ✏️ Finn $\bigcup_n C_n$ og $\bigcap_n C_n$ når

a) $C_n = [0, 1/n]$
b) $C_n = (-1/n,\ 3 + 1/n)$
c) $C_n = [n, n+1)$ for $n = 0, 1, 2, \ldots$ Er $C_0, C_1, \ldots$ en partisjon av $[0, \infty)$?

**Oppgave 1.7** ✏️★ Vis de generelle De Morgan-lovene $\left(\bigcup_n A_n\right)^c = \bigcap_n A_n^c$ og $\left(\bigcap_n A_n\right)^c = \bigcup_n A_n^c$, og den distributive loven $B \cap \bigcup_n A_n = \bigcup_n (B \cap A_n)$.

## 1.4 σ-algebraer: hendelser som informasjon

> [!note] Eksempel 1.7 (sanntidsskjermen)
> En buss kan være før tiden ($t$), i rute ($r$) eller forsinket ($f$), så $\Omega = \{t, r, f\}$. Skjermen viser bare «i rute» eller «forsinket», og den regner en buss som er før tiden som «i rute». Hendelsene du kan avgjøre ved å se på skjermen, er $\mathcal{F}_{\text{skjerm}} = \{\emptyset, \{f\}, \{t,r\}, \Omega\}$.

**Oppgave 1.8** ✏️ Vis at en σ-algebra alltid er en algebra. Vis så at hvis $\Omega$ er *endelig*, er en algebra også en σ-algebra. (Hint: hvor mange *forskjellige* mengder kan det være i en følge $A_1, A_2, \ldots$ av delmengder av en endelig mengde?)

**Oppgave 1.9** ✏️ La $\Omega = \{t, r, f\}$ som i eksempel 1.7.

a) Sjekk at $\mathcal{F}_{\text{skjerm}}$ er en σ-algebra.
b) Er $\{\emptyset, \{t\}, \{f\}, \Omega\}$ en σ-algebra? Hvis ikke: hvilke mengder mangler, og hva er den *minste* σ-algebraen som inneholder $\{t\}$ og $\{f\}$?
c) Finn alle σ-algebraer på $\Omega$ (det er fem). Gi hver av dem en tolkning som informasjon: hvem vet hva?

**Oppgave 1.10** ✏️★ Bevis proposisjon 1.3. (Hint: komplementet av $\bigcup_{i \in I} D_i$ er $\bigcup_{i \notin I} D_i$. Hvorfor?)

**Oppgave 1.11** 💻🔍 Skriv en Python-funksjon `generer(omega, mengder)` som finner den minste algebraen på en endelig mengde `omega` som inneholder alle mengdene i `mengder`. Bruk `frozenset`, og gjenta «legg til alle komplementer og alle parvise unioner» til familien slutter å vokse.

```python
def generer(omega, mengder):
    omega = frozenset(omega)
    familie = {frozenset(), omega} | {frozenset(m) for m in mengder}
    # ... din kode her: utvid familien til den slutter å vokse ...
    return familie

print(len(generer({"t", "r", "f"}, [{"f"}])))  # skal bli 4
```

Bruk funksjonen til å utforske:
- Hvor stor blir algebraen generert av $\{A\}$? Av $\{A, B\}$ der $A$ og $B$ overlapper delvis? Der $A \subseteq B$? Der de er disjunkte?
- Hvor stor kan algebraen generert av tre mengder bli? Av $m$ mengder?
- Lag en formodning om at størrelsen alltid er en toerpotens, og forklar den med proposisjon 1.3.

## 1.5 Sannsynlighetsmål og Kolmogorovs aksiomer

**Oppgave 1.12** 🔍💻 Stokk turene på buss 37 i tilfeldig rekkefølge, og plott andelen forsinkede turer blant de $n$ første mot $n$. Gjør det fem ganger. Hvor mange turer må du se før alle fem kurvene ligger innenfor $\pm 0{,}02$ fra andelen i hele datasettet? Gjenta med 50 kurver i stedet for 5. Endrer svaret seg? Gjør det samme for Bergen ekspress 50E, der forsinkelser er sjeldnere. Trenger du flere eller færre turer, og kan du gjette hvorfor?

**Oppgave 1.13** ✏️ La $\Omega = \{1, 2, 3, 4\}$ og $\mathcal{F} = 2^\Omega$. Hvilke av disse er sannsynlighetsmål? Begrunn med aksiomene.

a) $Q_1(A) = |A|/4$
b) $Q_2(A) = \frac{1}{10}\sum_{\omega \in A} \omega$
c) $Q_3(A) = (|A|/4)^2$
d) $Q_4(A) = 1$ hvis $3 \in A$, ellers $0$

**Oppgave 1.14** ✏️🔍 Finn en funksjon $W$ på $2^\Omega$ med $\Omega = \{1,2,3\}$ som oppfyller aksiom 1 og 2, men ikke 3. Kan du finne en som oppfyller 1 og 3, men ikke 2? 2 og 3, men ikke 1? (Dette viser at ingen av aksiomene er overflødige.)

## 1.6 Regneregler som følger av aksiomene

**Oppgave 1.15** ✏️ En pendler vet at bussen er forsinket med sannsynlighet 0,30, T-banen med sannsynlighet 0,15, og at sannsynligheten for at *minst én* av dem er forsinket, er 0,38.

a) Hva er sannsynligheten for at begge er forsinket?
b) At nøyaktig én av dem er forsinket?
c) At ingen av dem er forsinket?
d) Er det mulig at sannsynligheten for «minst én forsinket» i stedet var 0,50? Enn 0,10? Finn det minste og det største mulige tallet.

**Oppgave 1.16** ✏️ (Inklusjon–eksklusjon) Vis at

$$\Pr(A \cup B \cup C) = \Pr(A) + \Pr(B) + \Pr(C) - \Pr(A \cap B) - \Pr(A \cap C) - \Pr(B \cap C) + \Pr(A \cap B \cap C).$$

(Hint: bruk addisjonssetningen på $A \cup B$ og $C$, og den distributive loven.) Hvordan ser du for deg at formelen blir for fire hendelser?

**Oppgave 1.17** ✏️ (Booles ulikhet)

a) Vis at $\Pr(A \cup B) \le \Pr(A) + \Pr(B)$.
b) Vis ved induksjon at $\Pr(A_1 \cup \cdots \cup A_m) \le \sum_{j=1}^m \Pr(A_j)$.
c) ★ Vis at ulikheten også holder for tellbart mange hendelser $A_1, A_2, \ldots$ (Hint: sett $D_1 = A_1$ og $D_n = A_n \setminus (A_1 \cup \cdots \cup A_{n-1})$. Vis at $D_n$-ene er disjunkte, har samme union som $A_n$-ene, og at $D_n \subseteq A_n$.)

**Oppgave 1.18** ✏️🔍 (Bonferroni) En reise har fem legg. Hvert legg har sannsynlighet høyst 0,04 for å gi deg en forsinkelse som gjør at du ikke rekker fram i tide. Bruk oppgave 1.17 til å finne en nedre grense for sannsynligheten for at *alt går bra*. Legg merke til at du ikke trenger å vite noe om hvordan leggene henger sammen! Hvor mange legg kan reisen ha før grensen blir verdiløs?

**Oppgave 1.19** 💻🔍 Lag tre hendelser $A$, $B$, $C$ om turene på én linje, for eksempel «forsinket ved start», «forsinket ved slutt» og «avgang i rushtida 7–9 eller 15–17». Sjekk inklusjon–eksklusjon numerisk. Finn så et par hendelser der $\Pr(A \cup B) \approx \Pr(A) + \Pr(B)$, og et par der det bommer kraftig. Hva kjennetegner parene?

## 1.7 Kontinuitet av sannsynlighetsmål

I beviset for teorem 1.5 a) settes $A_0 = \emptyset$ og $D_n = A_n \setminus A_{n-1}$, altså «det som er nytt i trinn $n$».

**Oppgave 1.20** ✏️ Fyll inn detaljene: vis at $D_n$-ene er parvis disjunkte, at $A_n = D_1 \cup \cdots \cup D_n$, og at $\bigcup_n A_n = \bigcup_n D_n$.

**Oppgave 1.21** ✏️ Bevis teorem 1.5 b) ved å bruke a) på komplementene $B_n^c$. (Hint: De Morgan.)

**Oppgave 1.22** 🔍 La $X$ være forsinkelsen ved endestopp. Funksjonen $t \mapsto \Pr(X > t)$ kalles **overlevelsesfunksjonen**. Plott den empiriske versjonen for Bergen ekspress 50E, Bergen buss 3, Oslo buss 37 og Oslo trikk 12, med logaritmisk y-akse. På en slik akse blir en eksponentielt avtagende funksjon $e^{-\lambda t}$ en rett linje. Ser noen av kurvene omtrent rette ut for store $t$? Hvilke linjer har tyngst hale? Kurven til buss 37 har et loddrett fall ved $t = 18$. Kan en overlevelsesfunksjon ha et slikt hopp, og hva betyr det for $\Pr(X = 18)$?

**Oppgave 1.23** ✏️★ Vis at $\Pr(X \ge 0) = \lim_{n\to\infty} \Pr(X > -1/n)$. Hvorfor kan vi *ikke* konkludere at $\Pr(X > 0) = \lim_n \Pr(X > -1/n)$? Hva er forskjellen på de to mengdene, og når har den betydning? (Tenk på Bybanen-radene i datasettet, som alle har forsinkelse nøyaktig 0.)

## 1.8 Endelige utfallsrom og like sannsynlige utfall

**Oppgave 1.24** ✏️ Bevis første del av proposisjon 1.6: at $\Pr(A) = \sum_{\omega_j \in A} p_j$ er et sannsynlighetsmål med $\Pr(\{\omega_j\}) = p_j$.

**Oppgave 1.25** ✏️ Du velger en tilfeldig tur fra datasettet. La $\Omega$ være mengden av alle turene. Forklar hvorfor sannsynlighetsmålet blir nøyaktig det empiriske målet $\Pr_n$.

**Oppgave 1.26** 💻🔍 Velg en tilfeldig *linje* (hver av de syv med sannsynlighet $1/7$), og så en tilfeldig tur på den linja. Er det det samme som å velge en tilfeldig tur blant alle? Finn sannsynligheten for at turen er mer enn 3 minutter forsinket under begge modellene, og forklar forskjellen. Hvilken modell er relevant for en *passasjer*, og hvilken for en som vurderer *linjene*?

## 1.9 Telling (kombinatorikk)

> [!note] Eksempel 1.13 (samme avgangsminutt)
> I løpet av en time går det $k$ busser fra et knutepunkt. Som en grov modell går hver av dem på et uniformt tilfeldig minutt $0, 1, \ldots, 59$, uavhengig av de andre. Da er
> $$\Pr(\text{minst to samme minutt}) = 1 - \frac{60 \cdot 59 \cdots (60 - k + 1)}{60^k}.$$
> For $k = 10$ blir det 0,5475.

**Oppgave 1.27** ✏️ Regn ut svaret i eksempel 1.13 for $k = 3$ for hånd.

**Oppgave 1.28** 💻🔍 Er antagelsen «uniformt tilfeldig minutt, uavhengig» rimelig? Velg én dag og én time på Oslo buss 37 eller 31. Hvor mange turer går det, og har to av dem samme avgangsminutt (kolonnen `avgang`)? Gjør det for mange timer, og sammenlign andelen timer med «kollisjon» med modellen. Hvorfor bommer modellen? (Hint: rutetabeller er ikke tilfeldige.) Hva sier dette om forskjellen på en modell og virkeligheten?

**Oppgave 1.29** ✏️ Gi kombinatoriske bevis for $\binom{n}{k} = \binom{n}{n-k}$ og $\sum_{k=0}^n \binom{n}{k} = 2^n$. (Hint for den siste: hvor mange delmengder har en mengde med $n$ elementer? Tell dem på to måter.)

**Oppgave 1.30** ✏️★ Bevis binomialteoremet, $(a+b)^n = \sum_{k=0}^n \binom{n}{k} a^k b^{n-k}$, ved induksjon på $n$, ved hjelp av Pascals regel $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$. Sett så $a = p$, $b = 1-p$, og forklar hvorfor $\sum_{k=0}^n \binom{n}{k} p^k (1-p)^{n-k} = 1$.

**Oppgave 1.31** ✏️ En linje har 12 holdeplasser. Bussen stopper bare der noen skal på eller av. En dag stopper den på nøyaktig 5 av dem.

a) Hvor mange mulige *mengder* av stoppesteder er det?
b) Anta at alle slike mengder er like sannsynlige. Hva er sannsynligheten for at den stopper på både første og siste holdeplass?
c) At den stopper på minst én av de tre første?

**Oppgave 1.32** ✏️ Ti passasjerer går på samme buss. Hver går av på en av de 8 neste holdeplassene, uniformt og uavhengig av hverandre.

a) Hvor mange utfall har utfallsrommet?
b) Hva er sannsynligheten for at ingen går av på den første?
c) At alle går av på samme holdeplass?
d) ★ At bussen må stoppe på alle 8? (Hint: inklusjon–eksklusjon på komplementet. Bruk Python til å regne ut summen.)

**Oppgave 1.33** ✏️ (Multinomialkoeffisienten) På hvor mange måter kan 9 turer deles inn i 4 «før tiden», 3 «i rute» og 2 «forsinket»? Vis at svaret generelt er $\frac{n!}{n_1!\, n_2! \cdots n_r!}$ når $n$ ting skal deles i grupper av størrelse $n_1, \ldots, n_r$ med $n_1 + \cdots + n_r = n$.

**Oppgave 1.34** ✏️★ (Stjerner og streker) Vis at antall måter å velge $k$ elementer fra $n$ *med* tilbakelegging, når rekkefølgen ikke betyr noe, er $\binom{n+k-1}{k}$. (Hint: et slikt valg kan skrives som en rekke med $k$ stjerner og $n-1$ skillestreker.) Hvorfor er disse utvalgene *ikke* like sannsynlige hvis man trekker med tilbakelegging én og én?

## 1.10 Simulering og blandede oppgaver

**Oppgave 1.35** 💻🔍 Feilen i et Monte Carlo-estimat skal være av størrelsesorden $1/\sqrt{N}$ for $N$ simuleringer. Undersøk påstanden med eksempel 1.13 for $k = 10$: for hver $N \in \{100, 400, 1600, 6400, 25600\}$, gjenta simuleringen 200 ganger og regn ut standardavviket til de 200 estimatene. Plott standardavviket mot $N$ med logaritmiske akser. Hvilken helning får du? Hva skulle den vært?

**Oppgave 1.36** 💻 Simuler oppgave 1.32 b), c) og d), og sammenlign med svarene dine.

**Oppgave 1.37** ✏️ (Eksamensstil) La $\Omega = \{1, 2, \ldots, 8\}$ med uniform sannsynlighet. La $A = \{1,2,3,4\}$, $B = \{2,4,6,8\}$ og $C = \{1,2,7,8\}$.

a) Finn $\Pr(A \cup B)$, $\Pr(A \cap B \cap C)$ og $\Pr(A^c \cap B)$.
b) Skriv ned den minste σ-algebraen som inneholder $A$. Hvor mange elementer har den minste σ-algebraen som inneholder både $A$ og $B$?
c) Hvor mange hendelser er det totalt i $2^\Omega$?

**Oppgave 1.38** ✏️ Vis at hvis $\Pr(A) = 0{,}9$ og $\Pr(B) = 0{,}8$, er $\Pr(A \cap B) \ge 0{,}7$. Generelt: vis at $\Pr(A \cap B) \ge \Pr(A) + \Pr(B) - 1$.

**Oppgave 1.39** ✏️ La $\Pr$ og $Q$ være to sannsynlighetsmål på samme $(\Omega, \mathcal{F})$, og $0 \le \lambda \le 1$. Vis at blandingen $R = \lambda \Pr + (1-\lambda) Q$ også er et sannsynlighetsmål. Gi et eksempel med bussdata der en slik blanding er naturlig.

**Oppgave 1.40** ✏️★ La $\Omega = \{1, 2, 3, \ldots\}$ og $p_j = c \cdot 2^{-j}$.

a) Finn $c$ slik at $\Pr(A) = \sum_{j \in A} p_j$ blir et sannsynlighetsmål.
b) Finn sannsynligheten for at utfallet er et partall.
c) Vis at det *ikke* finnes noe sannsynlighetsmål på $\Omega = \{1, 2, 3, \ldots\}$ der alle utfallene er like sannsynlige. (Hint: aksiom 2 og 3.) Hva betyr dette for setningen «velg et tilfeldig positivt heltall»?

**Oppgave 1.41** 🔍💻 (Prosjekt) Finn ut om «forsinket ved start» og «forsinket ved slutt» henger sammen. Sammenlign $\Pr_n(A \cap B)$ med $\Pr_n(A)\Pr_n(B)$ for hver linje. Hvis det ikke var noen sammenheng, burde de være omtrent like (det er definisjonen av *uavhengighet* i kapittel 2). Er de det? På hvilke linjer er forskjellen størst? Har du en forklaring?

---

*Data: Entur sanntidsdata (SIRI ET), NLOD 2.0, via sentur.no.*
