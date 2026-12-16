---
tags: [STK1100, sannsynlighet, fasit]
---

# STK1100 kap. 2 — Betinget sannsynlighet og uavhengighet: fasit og hint

> [!info]
> Løsninger og hint til [[STK1100 kap 2 - oppgavesett]]. Står du fast, les bare så mye du trenger. Lukk så notatet og prøv igjen.
> For 🔍-oppgavene finnes det ikke ett fasitsvar. Der står det hva du bør se etter.

---

## 2.2 Definisjonen

**2.1** a) $\Pr(F \mid S^c) = 48/184 \approx 0{,}261$, $\Pr(S^c \mid F) = 48/60 = 0{,}8$, $\Pr(F^c \mid S) = 4/16 = 0{,}25$.
b) Ja: det er komplementregelen under målet $\Pr(\cdot \mid S)$. Nei: $0{,}75 + 0{,}261 \neq 1$, fordi de to betinger på *forskjellige* ting.
c) $\Pr(F \mid S)$: «gitt at bussen startet sent, hvor sannsynlig er det at den kommer sent fram?» Det er passasjerens spørsmål. $\Pr(S \mid F)$: «blant turene som kom sent fram, hvor stor andel startet sent?» Det er spørsmålet til den som leter etter årsaken.

**2.2** I eksempel 2.1 er $\Pr(F \mid S) + \Pr(F \mid S^c) \approx 0{,}75 + 0{,}261 = 1{,}011$. Hvis $B \mapsto \Pr(F \mid B)$ var et mål, ville additivitet over de disjunkte mengdene $S$ og $S^c$ gitt $\Pr(F \mid \Omega) = \Pr(F) = 0{,}30$. Det gjør den ikke.

**2.3** $B \subseteq A$ gir $A \cap B = B$, så $\Pr(A \mid B) = \Pr(B)/\Pr(B) = 1$: vet du at $B$ skjedde, vet du at $A$ skjedde. $A \cap B = \emptyset$ gir teller 0: vet du at $B$ skjedde, vet du at $A$ ikke gjorde det.

**2.4** $\Pr(A \mid B) = \Pr(A \cap B)/\Pr(B) \ge \Pr(A \cap B)$ fordi $0 < \Pr(B) \le 1$. Likhet når $\Pr(B) = 1$ eller $\Pr(A \cap B) = 0$.

**2.5** 🔍 Når $t$ vokser, blir $S_t$ sjeldnere, og du betinger på færre og færre turer. Andelen regnes da av noen få turer og hopper, så kurven blir hakkete. $\Pr_n(F_t \mid S_t)$ holder seg typisk høy: en buss som er *mye* forsinket ved start, tar sjelden igjen alt. $\Pr_n(F_t \mid S_t^c)$ faller mot $\Pr_n(F_t)$, siden $S_t^c$ etter hvert er nesten alle turene.

## 2.3 Multiplikasjonsregelen

**2.6** $\frac{4}{10} \cdot \frac{3}{9} \cdot \frac{2}{8} = \frac{1}{30}$, og $\binom{4}{3}/\binom{10}{3} = 4/120 = 1/30$.

**2.7** Stien er forsinket, forsinket, i rute: $(1 - p_0)(1 - q)\,q$. Med $p = q = p_0$ blir det $(1-p)^2 p$. Det er den geometriske fordelingen fra kapittel 3.

## 2.4 Loven om total sannsynlighet

**2.8** Beviset bruker bare $\Pr(A) = \sum_j \Pr(A \cap B_j)$, som holder uten noe krav. Hvis $\Pr(B_j) = 0$, er $0 \le \Pr(A \cap B_j) \le \Pr(B_j) = 0$, så leddet er 0 uansett. Kravet trengs bare for å kunne *skrive* leddet som $\Pr(A \mid B_j)\Pr(B_j)$.

**2.9** $0{,}5 \cdot 0{,}25 + 0{,}3 \cdot 0{,}45 + 0{,}2 \cdot 0{,}12 = 0{,}284$.

**2.10** La $Q = \Pr(\cdot \mid C)$, som er et sannsynlighetsmål (teorem 2.1). Loven om total sannsynlighet for $Q$ gir $Q(A) = \sum_j Q(A \mid B_j)\,Q(B_j)$. Her er $Q(B_j) = \Pr(B_j \mid C)$, og
$$Q(A \mid B_j) = \frac{Q(A \cap B_j)}{Q(B_j)} = \frac{\Pr(A \cap B_j \cap C)/\Pr(C)}{\Pr(B_j \cap C)/\Pr(C)} = \Pr(A \mid B_j \cap C).$$

## 2.5 Bayes' formel

**2.11** $\frac{0{,}8 \cdot 0{,}02}{0{,}8 \cdot 0{,}02 + 0{,}1 \cdot 0{,}98} = \frac{0{,}016}{0{,}114} \approx 0{,}14$. 86 % av varslene er falske. For en linje som nesten alltid er i rute, er et varsel lite verdt med mindre appen nesten aldri gir falsk alarm.

**2.12** Vi trenger $0{,}016 \ge \Pr(V \mid F^c) \cdot 0{,}98$, altså en falsk-alarm-rate på høyst $0{,}0163$. Spesifisiteten må være minst 98,4 %.

**2.13** 🔍 Når terskelen øker, flytter posterioren seg mot linjene med tyngst hale, altså de som har relativt flest *store* forsinkelser. Prioren endrer seg ikke med terskelen. Det som endrer seg, er hvordan likelihoodene står i forhold til hverandre. T-bane 2 har lav likelihood allerede ved 10 minutter, og posterioren er bare 0,08 selv om prioren er 0,22. Ved 30 minutter blir det få turer, så tallene blir usikre.

**2.14** $\frac{0{,}49 \cdot 0{,}1}{0{,}49 \cdot 0{,}1 + 0{,}04 \cdot 0{,}9} = \frac{0{,}049}{0{,}085} \approx 0{,}576$, det samme. Generelt: skriv ut totrinnsregningen. Prioren i andre steg er $\Pr(D \mid F_1) = \Pr(F_1 \mid D)\Pr(D)/\Pr(F_1)$. Sett den inn, og forkort $\Pr(F_1)$. Da står det $\Pr(F_1 \mid D)\Pr(F_2 \mid D)\Pr(D)$ i telleren. Ved betinget uavhengighet er det $\Pr(F_1 \cap F_2 \mid D)\Pr(D)$, som er telleren i ettstegsregningen. Nevneren går på samme måte.

**2.15** I odds-form: prior-oddsen er $0{,}1/0{,}9 = 1/9$, og hver forsinket buss ganger oddsen med likelihood-raten $0{,}7/0{,}2 = 3{,}5$. Over 95 % betyr odds over 19.
- Prior 0,1: $3{,}5^k/9 > 19$ gir $k \ge 5$. Etter 4 busser er posterioren 0,943, etter 5 er den 0,983.
- Prior 0,01: $3{,}5^k/99 > 19$ gir $k \ge 7$. Etter 6 busser er den 0,949, etter 7 er den 0,985.

**2.16** Prior-oddsen er $0{,}2/0{,}8 = 1/4$, og likelihood-raten er $0{,}8/0{,}1 = 8$. Posterior-oddsen blir 2, som tilsvarer sannsynligheten $2/(1+2) = 2/3$. Steg for steg: posterior-oddsen er prior-oddsen ganget med én likelihood-rate per observasjon. Nevneren $\Pr(B)$ forsvinner, så det er ren multiplikasjon.

## 2.6 Uavhengighet

**2.17** $\Pr(A \mid B) = \Pr(A) \iff \Pr(A \cap B)/\Pr(B) = \Pr(A) \iff \Pr(A \cap B) = \Pr(A)\Pr(B)$. Den andre delen følger på samme måte, med rollene byttet.

**2.18** Hvis $\Pr(B) = 0$: $0 \le \Pr(A \cap B) \le \Pr(B) = 0 = \Pr(A)\Pr(B)$. Hvis $\Pr(B) = 1$: da er $\Pr(B^c) = 0$, så $A$ og $B^c$ er uavhengige, og da er også $A$ og $B$ det (proposisjon 2.6). At $A$ er uavhengig av seg selv, betyr $\Pr(A) = \Pr(A)^2$. Altså er $\Pr(A) \in \{0, 1\}$, og det er nøyaktig disse hendelsene.

**2.19** Én likhet for hver delmengde med minst to elementer: $2^n - n - 1$.

**2.20** Snitt: $\Pr(A_1 \cap A_2 \cap A_3) = \Pr(A_1)\Pr(A_2)\Pr(A_3) = \Pr(A_1 \cap A_2)\Pr(A_3)$.
Union: med distributiv lov og addisjonssetningen er
$$\Pr((A_1 \cup A_2) \cap A_3) = \Pr(A_1 \cap A_3) + \Pr(A_2 \cap A_3) - \Pr(A_1 \cap A_2 \cap A_3) = \Pr(A_3)\big(\Pr(A_1) + \Pr(A_2) - \Pr(A_1)\Pr(A_2)\big),$$
og parentesen er $\Pr(A_1 \cup A_2)$.

**2.21** a) $\Pr(A) = 1/2$, $\Pr(B) = 1/3$, og $\Pr(A \cap B) = \Pr(\{2\}) = 1/6 = \frac{1}{2} \cdot \frac{1}{3}$.
b) For eksempel $p = (0{,}5;\ 0{,}1;\ 0{,}1;\ 0{,}1;\ 0{,}1;\ 0{,}1)$. Da er $\Pr(A) = 0{,}3$, $\Pr(B) = 0{,}6$ og $\Pr(A \cap B) = 0{,}1 \neq 0{,}18$.
c) For eksempel $p = (\tfrac14, \tfrac14, \tfrac18, \tfrac18, \tfrac18, \tfrac18)$. Da er $\Pr(A) = \tfrac14 + \tfrac18 + \tfrac18 = \tfrac12$, $\Pr(B) = \tfrac12$ og $\Pr(A \cap B) = \tfrac14$.

**2.22** «Minst én» er komplementet av «ingen», og ved De Morgan er «ingen» $= \bigcap_j A_j^c$. Komplementene er også uavhengige, så $\Pr(\bigcap_j A_j^c) = \prod_j (1 - p_j)$. Med tallene: $1 - 0{,}75^{10} \approx 0{,}944$.

**2.23** 🔍 Skyldes avhengigheten smitte fra tur til tur, bør den avta raskt med avstanden: ti avganger senere er bussen en helt annen. Skyldes den dårlige dager, holder den seg omtrent like stor gjennom dagen, fordi alle turene samme dag deler den felles årsaken. I praksis ser du ofte en blanding.

**2.24** 🔍 Når samme buss snur ved endestoppet, tar den med seg forsinkelsen inn i neste tur i motsatt retning (hvis det er lite tid til å snu). Da forventer du positiv avhengighet, sterkest når tiden mellom ankomst og neste avgang er kort.

## 2.7 Betinget uavhengighet

**2.25** $\Pr(F_2 \cap F_1^c) = 0{,}7 \cdot 0{,}3 \cdot 0{,}1 + 0{,}2 \cdot 0{,}8 \cdot 0{,}9 = 0{,}165$. Delt på $\Pr(F_1^c) = 0{,}75$ gir det $0{,}22$, som stemmer med simuleringen.

**2.26** 🔍 Forsvinner avhengigheten (eller blir mye mindre) innenfor hver dagtype, peker det mot felles årsak: dagen forklarer sammenhengen. Blir den værende, er det også noe som smitter fra tur til tur. Inndelingen er grov, så noe avhengighet vil nok bli igjen uansett.

**2.27** La $A$ og $B$ være «buss 1 i rute» og «buss 2 i rute», uavhengige med sannsynlighet $1/2$ hver. La $C$ = «nøyaktig én i rute». Da er $\Pr(A \mid C) = \Pr(B \mid C) = 1/2$, men $\Pr(A \cap B \mid C) = 0$.

## 2.8 Serie og parallell

**2.28** Nei. Parallellformelen $1 - 0{,}25 \cdot 0{,}45$ gjelder hvis du kommer fram når *minst én* av bussene er i rute. Men du tar den første som kommer, og da er det bare den som teller. Med total sannsynlighet: $\Pr(\text{fram}) = 0{,}75 \cdot \Pr(\text{3 først}) + 0{,}55 \cdot \Pr(\text{20 først})$. Det er et vektet snitt, ikke parallell. «Fungerer» må defineres ut fra hva du faktisk gjør.

**2.29** $(1 - 0{,}1^2) \cdot 0{,}95 = 0{,}9405$. Tolkning: to alternative busser til et knutepunkt (det holder at én er i rute), og så ett tog derfra.

**2.30** $1 - 0{,}5^n \ge 0{,}99$ gir $n \ge 7$. Er planene positivt avhengige, svikter de gjerne samtidig, og du trenger flere. I verste fall hjelper ekstra planer nesten ikke.

## 2.9 Feilslutninger, simulering og blandede oppgaver

**2.31** $\Pr(F \mid X) = 0{,}5 \cdot 0{,}8 + 0{,}1 \cdot 0{,}2 = 0{,}42$ og $\Pr(F \mid Y) = 0{,}6 \cdot 0{,}2 + 0{,}15 \cdot 0{,}8 = 0{,}24$. Andelene innenfor gruppene ganges med vektene $\Pr(\text{rush} \mid \text{linje})$, og de er helt forskjellige: 0,8 for X og 0,2 for Y. Skal du reise i rushtiden, er det $\Pr(F \mid X, \text{rush}) = 0{,}5$ mot $0{,}6$ som teller. Velg X.

**2.32** 🔍 Paradokset krever *både* at vektene er svært ulike mellom gruppene, *og* at gruppene har svært ulike andeler. Linjer i samme by kjører ofte omtrent samme døgnrytme, så vektene blir like, og da kan ikke totalen snu.

**2.33** «Minst to» har sannsynlighet $3 \cdot 0{,}3^2 \cdot 0{,}7 + 0{,}3^3 = 0{,}216$, og «alle tre» er en del av den. Svaret er $0{,}027/0{,}216 = 0{,}125$.

**2.34** 🔍 $0{,}3^{10} \approx 5{,}9 \cdot 10^{-6}$, så av en million simuleringer beholder du omtrent seks. Estimatet blir nesten verdiløst. Bedre: regn eksakt når du kan. Ellers kan du simulere direkte fra den betingede fordelingen, eller trekke oftere der betingelsen er oppfylt og vekte tilbake (*importance sampling*, utenfor pensum).

**2.35** a) $0{,}7 \cdot 0{,}01 + 0{,}3 \cdot 0{,}05 = 0{,}022$. b) $0{,}015/0{,}022 \approx 0{,}682$. c) Med betinget uavhengighet gitt busstype:
$$\frac{0{,}05^2 \cdot 0{,}3}{0{,}05^2 \cdot 0{,}3 + 0{,}01^2 \cdot 0{,}7} \approx 0{,}915.$$
d) $\Pr(\text{feil begge}) = 0{,}05^2 \cdot 0{,}3 + 0{,}01^2 \cdot 0{,}7 = 0{,}00082$, mens $0{,}022^2 = 0{,}000484$. De er avhengige, fordi busstypen er en felles årsak.

**2.36** $\Pr(A \mid B) > \Pr(A) \iff \Pr(A \cap B) > \Pr(A)\Pr(B) \iff \Pr(B \mid A) > \Pr(B)$. Først gang med $\Pr(B)$, så del på $\Pr(A)$.

**2.37** Loven om total sannsynlighet gir $\Pr(A) = w\,\Pr(A \mid B) + (1-w)\,\Pr(A \mid B^c)$ med $w = \Pr(B)$. Begge betingede sannsynligheter er definert, så $0 < w < 1$. Et vektet snitt av to ulike tall med vekter strengt mellom 0 og 1 ligger strengt mellom dem.

**2.38** $\Pr(\text{gir opp}) = \frac{2}{3} \cdot \frac{5}{10} = \frac{1}{3}$: hun må være i det lange intervallet, og ventetiden må være over 10, som er 5 av 10 minutter. $\Pr(<5 \mid \text{ikke gitt opp}) = \frac{1/3}{2/3} = \frac{1}{2}$.

**2.39** 🔍 Skriv $\Pr(F \mid \text{linje}) = \sum_j \Pr(F \mid B_j, \text{linje})\,\Pr(B_j \mid \text{linje})$ for periodene $B_j$. Lag så en «blandet» sum med andelene til buss 31 og vektene til buss 37. Forskjellen mellom den og buss 31s egen sum er effekten av ulik døgnrytme. Forskjellen mellom den og buss 37s sum er effekten av at linjene er ulike innenfor periodene.

---

*Data: Entur sanntidsdata (SIRI ET), NLOD 2.0, via sentur.no.*
