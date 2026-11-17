---
tags: [MAT1100, eksamen, oppgaver]
---
\
# MAT1100 — øvingseksamen, ekstra vanskelig

> [!info] Om settet
> Samme format som eksamen 2025: **12 punkter à 6 poeng**, 4 timer, [[MAT1100_formelsamling_H25.pdf|formelsamlingen]] og godkjent kalkulator. Husk å begrunne svarene dine.
> Hver oppgave er bygd på en oppgavetype som går igjen på eksamenene 2021–2025, men er gjort vanskeligere. Oppgavetyper som ikke lenger er pensum (funksjoner av flere variable, matriser) er utelatt.
>
> Etter selve eksamenssettet følger **ekstra oppgaver** på eksamensnivå om tema settet ikke dekker, og **bonusoppgaver** som ligger litt utenfor pensum.
>
> Fasit: [[Eksamenssett MAT1100 - ekstra vanskelig - fasit]]

---

**Oppgave 1**

Finn alle komplekse løsninger av likningen
$$z^2 - (3+i)\,z + 4 + 3i = 0,$$
og skriv dem på formen $a + ib$.

---

**Oppgave 2**

La $f : \mathbb{R} \to \mathbb{R}$ være gitt ved
$$f(x) = \begin{cases} x^2\sin\dfrac{1}{x} + \dfrac{x}{2} & \text{for } x \ne 0, \\[2mm] 0 & \text{for } x = 0. \end{cases}$$

**a)** Vis at $f$ er deriverbar i $0$, og finn $f'(0)$.

**b)** Vis at $f$ ikke er voksende på noe intervall $(-\delta, \delta)$ med $\delta > 0$, selv om $f'(0) > 0$.

---

**Oppgave 3**

La $f : [0, 1] \to \mathbb{R}$ være kontinuerlig og deriverbar på $(0, 1)$, med $f(0) = 0$ og $f(1) = 1$. Vis at det finnes to forskjellige tall $a, b \in (0, 1)$ slik at
$$f'(a) + f'(b) = 2.$$

---

**Oppgave 4**

Finn integralet
$$\int \frac{1}{x\,(x^2+1)^2}\,dx.$$

---

**Oppgave 5**

Finn alle $p > 0$ slik at det uegentlige integralet
$$\int_0^\infty \frac{x^{p-1}}{1+x}\,dx$$
konvergerer.

---

**Oppgave 6**

Området mellom $x$-aksen og grafen til $f(x) = \ln x$, $1 \le x \le e$, dreies om $y$-aksen. Finn volumet til omdreiningslegemet.

---

**Oppgave 7**

**a)** Løs initialverdiproblemet
$$x\,y' + 2y = \ln x, \qquad y(1) = 0, \qquad x > 0.$$

**b)** Finn løsningen av
$$y'' + 2y' + 5y = 0, \qquad y(0) = 0, \quad y'(0) = 2,$$
og finn det minste $x > 0$ der $y$ har et lokalt maksimum.

---

**Oppgave 8**

**a)** Finn konvergensområdet til potensrekken
$$\sum_{n=1}^{\infty} \frac{(x-2)^n}{n\,3^n}.$$
Husk å undersøke endepunktene.

**b)** La $s(x)$ være summen av rekken i a). Finn et uttrykk for $s(x)$ uten summetegn, og bruk det til å finne summen av rekken
$$\sum_{n=1}^{\infty} \frac{1}{n\,2^n}.$$

---

**Oppgave 9**

Finn en tilnærming til
$$\int_0^1 e^{-x^2}\,dx$$
som garantert har feil mindre enn $10^{-3}$. Begrunn at feilen er så liten.

---

*Slutt på eksamenssettet*

---

## Ekstra oppgaver

**E1.** Finn grensen
$$\lim_{x \to 0}\left(\frac{1}{x^2} - \frac{1}{\sin^2 x}\right).$$

**E2.** Funksjonen $f(x) = x + e^x$ er strengt voksende på $\mathbb{R}$ og har derfor en omvendt funksjon $g = f^{-1}$. Finn $g'(1)$ og $g''(1)$.

**E3.** Finn buelengden til grafen til $f(x) = \ln(\cos x)$ for $0 \le x \le \frac{\pi}{4}$.

**E4.** Finn grensen
$$\lim_{x \to 0^+} \frac{1}{x^3}\int_0^{x^2} \sin\sqrt{t}\,dt.$$

**E5.** Avgjør om rekkene konvergerer.
a) $\displaystyle\sum_{n=1}^{\infty} \frac{n!\,2^n}{n^n}$
b) $\displaystyle\sum_{n=2}^{\infty} \frac{1}{n(\ln n)^p}$, for alle $p > 0$.

**E6.** Løs initialverdiproblemet
$$y' = x(1 + y^2), \qquad y(0) = 1,$$
og finn det største intervallet rundt $0$ der løsningen er definert.

**E7.**
a) Finn taylorpolynomet $T_3(x)$ av orden 3 for $f(x) = \ln(1+x)$ om $a = 0$, og vis at $|\ln(1+x) - T_3(x)| \le \frac{x^4}{4}$ for $x \ge 0$.
b) Bruk a) til å finne $\ln 1{,}1$ med feil mindre enn $3 \cdot 10^{-5}$.

**E8.** Finn alle komplekse løsninger av $z^3 = -8i$, og skriv dem både på formen $a + ib$ og på formen $re^{i\theta}$.

**E9.** Regn ut $\displaystyle\int_0^1 x\arcsin x\,dx$.

**E10.** Vis at likningen $e^x = 1 + 2x$ har nøyaktig to reelle løsninger.

---

## Bonusoppgaver (litt utenfor pensum)

**B1.** Finn løsningen av
$$y'' + 2y' + 5y = 10\cos x, \qquad y(0) = 0, \quad y'(0) = 0.$$
Beskriv hvordan $y(x)$ oppfører seg når $x \to \infty$.

**B2.** Finn løsningen av
$$y'' + y = \cos x, \qquad y(0) = 0, \quad y'(0) = 0.$$
Er løsningen begrenset når $x \to \infty$? Sammenlikn med B1.

**B3.** Vis at det uegentlige integralet $\displaystyle\int_1^\infty \frac{\sin x}{x}\,dx$ konvergerer.
