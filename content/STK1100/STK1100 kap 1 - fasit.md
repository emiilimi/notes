---
tags: [STK1100, sannsynlighet, fasit]
---

# STK1100 kap. 1 — Sannsynlighetsrom: fasit og hint

> [!info]
> Løsninger og hint til [[STK1100 kap 1 - oppgavesett]]. Står du fast, les bare så mye du trenger. Lukk så notatet og prøv igjen.
> For 🔍-oppgavene finnes det ikke ett fasitsvar. Der står det hva du bør se etter.

---

## 1.2 Utfallsrom

**1.1** a) $\{I,F\}^3$, 8 utfall, endelig. b) $\{0,1,2,3\}$, endelig. c) $[0,\infty)$, overtellbart. Runder du av til hele sekunder, blir det $\{0,1,2,\ldots\}$, som er tellbart uendelig. d) $\{31, 37\} \times [0, \infty)$, overtellbart.
Fra utfallene i a) kan du *regne ut* svaret i b), men ikke omvendt. Det er også utfallene i a) som er like sannsynlige hvis hver buss er i rute med sannsynlighet $1/2$, ikke utfallene i b).

**1.2** 🔍 Et grovt rom er $\{\text{i rute}, \text{forsinket}\}$ (for eksempel med grensen 3 min ved endestopp). Et detaljert rom er $\mathbb{R}^2$, med utfall (forsinkelse ved start, forsinkelse ved slutt). Det grove rommet er enkelt å regne med. Det detaljerte lar deg stille nye spørsmål i etterkant, for eksempel om bussen tok inn forsinkelse underveis.

## 1.3 Hendelser og mengdeoperasjoner

**1.3** a) $A^c \cap B^c = (A \cup B)^c$: $11\,414 - 5574 = 5840$ turer. b) $(A \setminus B) \cup (B \setminus A)$, den symmetriske differansen (i Python `A ^ B`): $5574 - 502 = 5072$ turer. c) $A \setminus B = A \cap B^c$: $558 - 502 = 56$ turer.
a) og $A \cup B$ er komplementer av hverandre (De Morgan). De er derfor disjunkte og dekker alt, så antallene må summere seg til 11 414.

**1.4** a) Vis to inklusjoner. Hvis $\omega \in (A \cap B)^c$, er $\omega$ ikke i begge, så $\omega \in A^c$ eller $\omega \in B^c$. Omvendt: hvis $\omega \in A^c \cup B^c$, mangler $\omega$ i minst én av dem, og kan derfor ikke ligge i $A \cap B$.
b) $(A^c \cup B^c)^c = (A^c)^c \cap (B^c)^c = A \cap B$. Ta komplement på begge sider. $(A^c)^c = A$ fordi $\omega \notin A^c \iff \omega \in A$.

**1.5** Sjekken viser bare at loven holder for *disse to* mengdene i *dette* datasettet. Et bevis må dekke alle mulige $A$ og $B$.

**1.6** a) Union $[0,1]$, snitt $\{0\}$. b) Union $(-1, 4)$, snitt $[0, 3]$. Legg merke til de lukkede endepunktene: $0$ og $3$ ligger i alle $C_n$, mens et tall som $3{,}001$ faller ut så snart $1/n < 0{,}001$. c) Union $[0,\infty)$, snitt $\emptyset$. Ja, det er en partisjon: hvert $x \ge 0$ ligger i nøyaktig én $C_n$, nemlig den med $n = \lfloor x \rfloor$.

**1.7** $\omega \notin \bigcup_n A_n \iff \omega \notin A_n$ for alle $n \iff \omega \in \bigcap_n A_n^c$. Den andre loven: bruk den første på $A_n^c$ og ta komplement. Distributiv lov: $\omega \in B \cap \bigcup_n A_n \iff \omega \in B$ og $\omega \in A_n$ for minst én $n \iff \omega \in B \cap A_n$ for minst én $n$.

## 1.4 σ-algebraer

**1.8** σ-algebra ⇒ algebra: gitt $A, B$, sett $A_1 = A$, $A_2 = B$ og $A_n = \emptyset$ for $n \ge 3$. Da er $\bigcup_n A_n = A \cup B$. Endelig $\Omega$: det finnes bare $2^{|\Omega|}$ delmengder, så en følge $A_1, A_2, \ldots$ inneholder bare endelig mange *forskjellige* mengder. Den tellbare unionen er derfor lik en endelig union, og den ligger i $\mathcal{F}$ ved gjentatt bruk av algebra-egenskapen.

**1.9** a) Den inneholder $\Omega$, komplementet av hver mengde ($\{f\}^c = \{t,r\}$ og omvendt) og alle unioner. b) Nei: $\{t\} \cup \{f\} = \{t,f\}$ mangler, og det samme gjør komplementene $\{r,f\}$, $\{t,r\}$ og $\{r\}$. Den minste σ-algebraen er hele $2^\Omega$, med atomene $\{t\}, \{r\}, \{f\}$. c) De fem er:
- $\{\emptyset, \Omega\}$: ingen informasjon
- $\{\emptyset, \{t\}, \{r,f\}, \Omega\}$: du vet bare om bussen var før tiden
- $\{\emptyset, \{r\}, \{t,f\}, \Omega\}$: du vet bare om den var nøyaktig i rute
- $\{\emptyset, \{f\}, \{t,r\}, \Omega\}$: sanntidsskjermen
- $2^\Omega$: full informasjon (GPS)

**1.10** Komplement: $\left(\bigcup_{i\in I} D_i\right)^c = \bigcup_{i \notin I} D_i$, fordi hvert $\omega$ ligger i nøyaktig én $D_i$. En union av unioner av biter er en union av biter. Familien har $2^k$ elementer, ett for hver $I \subseteq \{1,\ldots,k\}$, og ulike $I$ gir ulike mengder fordi bitene er ikke-tomme og disjunkte. Den er den minste fordi enhver σ-algebra som inneholder alle $D_i$, også inneholder alle unioner av dem.

**1.11** Én mulig løsning:

```python
def generer(omega, mengder):
    omega = frozenset(omega)
    familie = {frozenset(), omega} | {frozenset(m) for m in mengder}
    while True:
        nye = {omega - a for a in familie} | {a | b for a in familie for b in familie}
        if nye <= familie:      # ingenting nytt: ferdig
            return familie
        familie |= nye
```

Med $\Omega = \{1, \ldots, 6\}$ gir én mengde 4 elementer, to mengder med delvis overlapp 16, $A \subseteq B$ 8, og tre mengder (for eksempel $\{1,2\}, \{2,3\}, \{3,4,5\}$) 32.
Størrelsen er alltid $2^{\text{antall atomer}}$. Atomene er de ikke-tomme snittene der hver mengde er tatt med eller komplementert. $m$ mengder gir høyst $2^m$ atomer, så algebraen har høyst $2^{2^m}$ elementer, og færre hvis $\Omega$ er liten.

## 1.5 Sannsynlighetsmål

**1.12** 🔍 Svaret varierer fra gang til gang. Med 50 kurver trenger du flere turer enn med 5, fordi det er større sjanse for at én av dem er uheldig. For 50E trenger du *færre* turer for samme absolutte grense $\pm 0{,}02$. Variasjonen i en andel $p$ er omtrent $\sqrt{p(1-p)/n}$, og $p(1-p)$ er liten når $p$ er nær 0.

**1.13** a) Ja. b) Ja: alle verdier er $\ge 0$, $Q_2(\Omega) = (1+2+3+4)/10 = 1$, og summen er additiv. c) Nei: $Q_3(\{1\}) + Q_3(\{2\}) = 2/16$, men $Q_3(\{1,2\}) = 4/16$. d) Ja: all sannsynlighetsmasse ligger i punktet 3.

**1.14** $W(A) = 1$ for alle ikke-tomme $A$ og $W(\emptyset) = 0$ bryter bare aksiom 3. To ganger det uniforme målet bryter bare aksiom 2. La $W(\{1\}) = -1$, $W(\{2\}) = W(\{3\}) = 1$, og utvid additivt (så $W(A)$ er summen over punktene i $A$). Det bryter bare aksiom 1.

## 1.6 Regneregler

**1.15** a) $0{,}30 + 0{,}15 - 0{,}38 = 0{,}07$. b) $0{,}38 - 0{,}07 = 0{,}31$. c) $1 - 0{,}38 = 0{,}62$. d) $\Pr(A \cup B)$ ligger mellom $\max(\Pr(A), \Pr(B)) = 0{,}30$ (monotoni) og $\Pr(A) + \Pr(B) = 0{,}45$ (Boole). Både 0,50 og 0,10 er umulige.

**1.16** Addisjonssetningen gir $\Pr(A \cup B \cup C) = \Pr(A \cup B) + \Pr(C) - \Pr((A \cup B) \cap C)$. Distributiv lov: $(A \cup B) \cap C = (A \cap C) \cup (B \cap C)$, og snittet av disse to er $A \cap B \cap C$. Addisjonssetningen igjen gir $\Pr((A \cup B) \cap C) = \Pr(A \cap C) + \Pr(B \cap C) - \Pr(A \cap B \cap C)$. Sett inn $\Pr(A \cup B) = \Pr(A) + \Pr(B) - \Pr(A \cap B)$, og du er ferdig.
For fire hendelser: summen av enkeltsannsynlighetene, minus alle 6 parvise snitt, pluss alle 4 trippelsnitt, minus snittet av alle fire.

**1.17**
a) Addisjonssetningen gir $\Pr(A \cup B) = \Pr(A) + \Pr(B) - \Pr(A \cap B)$, og $\Pr(A \cap B) \ge 0$ ved aksiom 1.
b) $m = 1$ er åpenbart. Anta at påstanden holder for $m$. Med a) på de to mengdene $A_1 \cup \cdots \cup A_m$ og $A_{m+1}$:
$$\Pr(A_1 \cup \cdots \cup A_{m+1}) \le \Pr(A_1 \cup \cdots \cup A_m) + \Pr(A_{m+1}) \le \sum_{j=1}^{m+1} \Pr(A_j).$$
c) Tre ting må vises:
- **Disjunkte:** la $m < n$. Da er $D_m \subseteq A_m$, mens $D_n$ ikke har noen punkter i $A_1 \cup \cdots \cup A_{n-1} \supseteq A_m$. Altså er $D_m \cap D_n = \emptyset$.
- **Samme union:** $\bigcup D_n \subseteq \bigcup A_n$ fordi $D_n \subseteq A_n$. Omvendt: hvis $\omega \in \bigcup A_n$, la $n$ være den *minste* indeksen med $\omega \in A_n$. Da er $\omega$ ikke i noen av $A_1, \ldots, A_{n-1}$, så $\omega \in D_n$.
- **Sett sammen:** aksiom 3 og monotoni gir
$$\Pr\Big(\bigcup_n A_n\Big) = \Pr\Big(\bigcup_n D_n\Big) = \sum_n \Pr(D_n) \le \sum_n \Pr(A_n).$$

Hvorfor b) ikke er nok: induksjonen gir utsagnet for hver *endelig* $m$, men aldri for unionen av alle uendelig mange. Det steget krever aksiom 3, eller kontinuitet: $B_m = A_1 \cup \cdots \cup A_m$ er voksende med union $\bigcup_n A_n$, så $\Pr(\bigcup_n A_n) = \lim_m \Pr(B_m) \le \lim_m \sum_{j \le m} \Pr(A_j)$.

**1.18** $\Pr(\text{noe går galt}) \le 5 \cdot 0{,}04 = 0{,}20$ ved Boole, så $\Pr(\text{alt går bra}) \ge 0{,}80$. Med $m$ legg er grensen $1 - 0{,}04m$, som er verdiløs (≤ 0) fra $m = 25$.

**1.19** 🔍 $\Pr(A \cup B) \approx \Pr(A) + \Pr(B)$ når $\Pr(A \cap B)$ er liten, altså når hendelsene nesten ikke kan skje samtidig. Eksempel: «før tiden ved start» og «mer enn 10 min forsinket ved start» er disjunkte, så der stemmer det eksakt. Det bommer kraftig når hendelsene overlapper mye, som «forsinket ved start» og «forsinket ved slutt» på buss 37: 502 av de 558 turene i $A$ ligger også i $B$.

## 1.7 Kontinuitet

**1.20** *Disjunkte:* for $m < n$ er $D_m \subseteq A_m \subseteq A_{n-1}$, mens $D_n \cap A_{n-1} = \emptyset$. *$A_n = D_1 \cup \cdots \cup D_n$:* induksjon, siden $A_n = A_{n-1} \cup (A_n \setminus A_{n-1})$. *Samme union:* $D_n \subseteq A_n$ gir én retning. Omvendt ligger $\omega \in A_n$ i $D_1 \cup \cdots \cup D_n$.

**1.21** $B_n^c$ er voksende, og ved De Morgan er unionen $\left(\bigcap_n B_n\right)^c$. Del a) gir $1 - \Pr(\bigcap_n B_n) = \lim_n (1 - \Pr(B_n))$. Ordne om.

**1.22** 🔍 Kurver som blir omtrent rette på log-aksen, avtar omtrent eksponentielt. Kurver som flater ut, har tyngre hale (store forsinkelser er relativt vanligere). Et loddrett fall ved $t = 18$ betyr at $\Pr(X = 18) > 0$, og størrelsen på fallet *er* den sannsynligheten. En overlevelsesfunksjon kan godt ha hopp: det skjer nøyaktig der fordelingen har punktmasse. Her er hoppet en artefakt i dataene: sju avganger på buss 37 er registrert med nøyaktig 18,0 minutter.

**1.23** $\{X > -1/n\}$ er avtagende med snitt $\{X \ge 0\}$, fordi tallet 0 er med i alle. Kontinuitet gir resultatet. Snittet er *ikke* $\{X > 0\}$. Forskjellen er $\{X = 0\}$, og den betyr noe når $\Pr(X = 0) > 0$, slik som for Bybanen-radene der alle forsinkelser er nøyaktig 0.

## 1.8 Endelige utfallsrom

**1.24** Aksiom 1: en sum av $p_j \ge 0$ er $\ge 0$. Aksiom 2: $\Pr(\Omega) = \sum_j p_j = 1$. Aksiom 3: hvis $A_1, A_2, \ldots$ er disjunkte, ligger hver $\omega_j$ i høyst én av dem, så summen over unionen er summen av summene. Alle ledd er ikke-negative, så rekkefølgen spiller ingen rolle. Til slutt er $\Pr(\{\omega_j\}) = p_j$ fordi summen bare har ett ledd.

**1.25** $\Omega$ er de $n$ turene, og målet er uniformt: $\Pr(A) = |A|/n$. Det er andelen turer i $A$, altså $\Pr_n(A)$.

**1.26** Nei. Modellen «linje først» gir hver linje vekt $1/7$ uansett hvor mange turer den har, mens «tur først» vekter linjene med antall turer. Passasjeren opplever turene (og egentlig vektet med antall passasjerer). Den som sammenligner linjer, bryr seg om linjene.

## 1.9 Telling

**1.27** $1 - \frac{60 \cdot 59 \cdot 58}{60^3} = 1 - \frac{205\,320}{216\,000} \approx 0{,}0494$.

**1.28** 🔍 En rutetabell sprer avgangene jevnt, for eksempel hvert 10. minutt. Da kolliderer de nesten aldri, så modellen overvurderer kollisjonssannsynligheten kraftig. Se også etter «kollisjoner» som skyldes at samme avgang finnes to ganger i datasettet. Det er en datafeil, ikke to busser.

**1.29** $\binom{n}{k} = \binom{n}{n-k}$: å velge hvilke $k$ som skal være med, er det samme som å velge hvilke $n-k$ som *ikke* skal være med ($A \mapsto A^c$ er en bijeksjon). $\sum_k \binom{n}{k} = 2^n$: tell alle delmengder av en mengde med $n$ elementer. Sortert etter størrelse gir det venstresiden. Bestemmer du for hvert element om det er med eller ikke, får du $2^n$.

**1.30** Anta at teoremet holder for $n$. Da er
$$(a+b)^{n+1} = (a+b)\sum_{k=0}^n \binom{n}{k} a^k b^{n-k} = \sum_{k=0}^n \binom{n}{k} a^{k+1} b^{n-k} + \sum_{k=0}^n \binom{n}{k} a^k b^{n+1-k}.$$
Bytt indeks $j = k+1$ i den første summen. Koeffisienten foran $a^j b^{n+1-j}$ blir $\binom{n}{j-1} + \binom{n}{j} = \binom{n+1}{j}$ for $1 \le j \le n$ (Pascal), og 1 for $j = 0$ og $j = n+1$. Med $a = p$ og $b = 1-p$ er venstresiden $(p + 1 - p)^n = 1$.

**1.31** a) $\binom{12}{5} = 792$. b) Første og siste er med, og de 3 andre velges blant 10: $\binom{10}{3}/\binom{12}{5} = 120/792 \approx 0{,}152$. c) Komplementet er at alle 5 velges blant de 9 siste: $1 - \binom{9}{5}/\binom{12}{5} = 1 - 126/792 \approx 0{,}841$.

**1.32** a) $8^{10}$. b) $(7/8)^{10} \approx 0{,}263$. c) $8/8^{10} = 8^{-9} \approx 7{,}5 \cdot 10^{-9}$. d) La $E_j$ være «ingen går av på holdeplass $j$». Da er $\Pr(\text{alle 8}) = 1 - \Pr(\bigcup_j E_j)$, og inklusjon–eksklusjon gir
$$\sum_{j=0}^{8} (-1)^j \binom{8}{j} \left(\frac{8-j}{8}\right)^{10} \approx 0{,}0282.$$

**1.33** $\frac{9!}{4!\,3!\,2!} = 1260$. Generelt: velg først $n_1$ av $n$, så $n_2$ av de $n - n_1$ som er igjen, og så videre. Produktet av binomialkoeffisientene forkortes til $\frac{n!}{n_1! \cdots n_r!}$.

**1.34** Skriv valget som en rekke: stjerner for antall av element 1, så en strek, så stjerner for element 2, og så videre. Det blir $k$ stjerner og $n-1$ streker, totalt $n+k-1$ plasser, og et valg tilsvarer å velge hvilke $k$ plasser som er stjerner. Utvalgene er ikke like sannsynlige: med $n = k = 2$ får du $\{1,1\}$ bare via $(1,1)$, med sannsynlighet $1/4$, men $\{1,2\}$ via både $(1,2)$ og $(2,1)$, med sannsynlighet $1/2$.

## 1.10 Simulering og blandede oppgaver

**1.35** 🔍 Helningen skal være omtrent $-1/2$, fordi standardavviket er proporsjonalt med $N^{-1/2}$.

**1.36** For eksempel:

```python
import numpy as np
rng = np.random.default_rng(1)
x = rng.integers(0, 8, size=(100_000, 10))       # én rad = ti passasjerer
print("b)", (x != 0).all(axis=1).mean())          # ingen på holdeplass 0
print("c)", (x == x[:, [0]]).all(axis=1).mean())  # alle like (blir nesten alltid 0)
print("d)", np.array([len(set(r)) == 8 for r in x]).mean())
```

Svaret i c) er så lite at du nesten aldri ser det i en simulering. Det er et eksempel på når simulering ikke holder.

**1.37** a) $\Pr(A \cup B) = 6/8$, $\Pr(A \cap B \cap C) = 1/8$ (bare $\{2\}$), $\Pr(A^c \cap B) = 2/8$ ($\{6, 8\}$). b) $\{\emptyset, A, A^c, \Omega\}$. $A$ og $B$ gir fire ikke-tomme atomer ($\{2,4\}, \{1,3\}, \{6,8\}, \{5,7\}$), så $2^4 = 16$ elementer. c) $2^8 = 256$.

**1.38** $\Pr(A \cap B) = \Pr(A) + \Pr(B) - \Pr(A \cup B) \ge \Pr(A) + \Pr(B) - 1$, fordi $\Pr(A \cup B) \le 1$. Med tallene: $0{,}9 + 0{,}8 - 1 = 0{,}7$.

**1.39** $R(A) \ge 0$ som en sum av ikke-negative ledd. $R(\Omega) = \lambda + (1 - \lambda) = 1$. For disjunkte $A_n$ er $R(\bigcup A_n) = \lambda \sum \Pr(A_n) + (1-\lambda) \sum Q(A_n) = \sum R(A_n)$, fordi to konvergente rekker kan legges sammen ledd for ledd. Eksempel: Sentur blander én avgangs egen historikk med hele linjas. Et annet: velg Bergen med sannsynlighet $\lambda$ og Oslo ellers, og så en tilfeldig tur i den byen.

**1.40** a) $\sum_{j \ge 1} 2^{-j} = 1$, så $c = 1$. b) $\sum_{j \ge 1} 2^{-2j} = \frac{1/4}{1 - 1/4} = 1/3$. c) Anta at alle $p_j = p$. Aksiom 3 gir $\Pr(\Omega) = \sum_j p$, som er 0 hvis $p = 0$ og $\infty$ hvis $p > 0$. Begge bryter aksiom 2. «Et tilfeldig positivt heltall» kan altså ikke bety at alle er like sannsynlige.

**1.41** 🔍 For buss 37 er $\Pr_n(A) = 558/11\,414 \approx 0{,}049$ og $\Pr_n(B) = 5518/11\,414 \approx 0{,}483$, så $\Pr_n(A)\Pr_n(B) \approx 0{,}024$. Men $\Pr_n(A \cap B) = 502/11\,414 \approx 0{,}044$, nesten det dobbelte. En buss som er forsinket fra start, er som regel fortsatt forsinket ved endestopp, så forsinkelsen «arves» langs ruta. Se etter linjer der forskjellen er liten: der tar bussene igjen forsinkelsen underveis, for eksempel med mye slakk i ruteplanen.

---

*Data: Entur sanntidsdata (SIRI ET), NLOD 2.0, via sentur.no.*
