---
tags: [MAT1105, eksamen, oppgaver]
---

# MAT1105 — øvingseksamen, ekstra vanskelig

> [!info] Om settet
> Samme format som eksamen 2024–2026: **10 deloppgaver à 6 poeng**, 4 timer, bare [[formelsamling-mat1105.pdf|formelarket]] som hjelpemiddel. Du må begrunne alle svar og vise nok mellomregninger til at man lett kan følge argumentene dine.
> Hver oppgave bygger på en oppgavetype som går igjen på eksamenene og prøveeksamenene 2024–2026, men er gjort vanskeligere.
>
> Etter selve eksamenssettet følger **ekstra oppgaver** på eksamensnivå om tema settet ikke dekker, og **bonusoppgaver** som ligger litt utenfor pensum.
>
> Fasit: [[Eksamenssett MAT1105 - ekstra vanskelig - fasit]]

---

**Oppgave 1** (6 poeng)

La $A$ være en symmetrisk $n \times n$-matrise, og anta at $A^k = 0$ for en $k \in \mathbb{N}$. Skriv et motsigelsesbevis for følgende utsagn:

> $A$ er nullmatrisen.

---

**Oppgave 2** (6 poeng)

La $A$ være en $m \times n$-matrise og $B$ en $n \times p$-matrise. Skriv et kontrapositivt bevis for følgende utsagn:

> Hvis søylene i $AB$ er lineært uavhengige, så er søylene i $B$ lineært uavhengige.

---

**Oppgave 3** (6 poeng)

La $a \in \mathbb{R}$, og definer $f_a : \mathbb{R}^3 \to \mathbb{R}^3$ ved $f_a(\vec x) = A\vec x$, der
$$A = \begin{pmatrix} 1 & 1 & a \\ 1 & a & 1 \\ a & 1 & 1 \end{pmatrix}.$$
Bestem for hvilke verdier av $a$ funksjonen $f_a$ er (i) injektiv, (ii) surjektiv og (iii) inverterbar. Beskriv bildet $f_a(\mathbb{R}^3)$ geometrisk for de verdiene av $a$ der $f_a$ ikke er surjektiv.

---

**Oppgave 4** (12 poeng)

Vi ser på matrisen
$$A = \begin{pmatrix} 1 & 2 & 0 & 1 & 3 \\ 2 & 4 & 1 & 4 & 7 \\ -1 & -2 & 1 & 1 & -2 \\ 3 & 6 & 1 & 5 & 10 \end{pmatrix}.$$

**4a** Finn en basis for søylerommet og en basis for nullrommet til $A$.

**4b** Finn likninger som $\vec b = (b_1, b_2, b_3, b_4)$ må oppfylle for at $A\vec x = \vec b$ skal ha en løsning. Utvid deretter basisen for søylerommet fra a) til en basis for $\mathbb{R}^4$.

---

**Oppgave 5** (12 poeng)

La
$$A = \begin{pmatrix} 3 & 1 & 1 \\ 1 & 3 & 1 \\ 1 & 1 & 3 \end{pmatrix}.$$

**5a** Finn egenverdiene og egenvektorene til $A$.

**5b** Skriv ned en ortogonal diagonaliseringn. Bruk den til å finne $A^{-1}$, og finn kondisjonstallet $K(A)$.

---

**Oppgave 6** (6 poeng)

Simpsons metode på ett dobbeltintervall $[-h, h]$ er
$$\int_{-h}^{h} f(x)\,dx \approx \frac{h}{3}\big(f(-h) + 4f(0) + f(h)\big).$$
Vis at tilnærmingen er eksakt for alle polynomer av grad $\le 3$, men ikke for $f(x) = x^4$. Hva er feilen for $f(x) = x^4$?

---

**Oppgave 7** (6 poeng)

Finn newtonformen til det kubiske polynomet $p$ som interpolerer $f(x) = \sin\frac{\pi x}{2}$ i punktene $0, 1, 2$ og $3$. Bruk $p$ til å finne tilnærminger til $f(\tfrac32)$ og $\int_0^3 f(x)\,dx$, og gi en øvre grense for feilen $|f(\tfrac32) - p(\tfrac32)|$.

---

**Oppgave 8** (6 poeng)

Finn konstanter $\alpha$, $\beta$ og $\gamma$ slik at tilnærmingen
$$f'(a) \approx \frac{\alpha f(a) + \beta f(a+h) + \gamma f(a+2h)}{h}$$
er eksakt for alle polynomer av grad $\le 2$. Vis at feilen er høyst $h^2 \max_{x \in [a, a+2h]} |f'''(x)|$.

---

*Slutt på eksamenssettet*

---

## Ekstra oppgaver

**E1.** Vis ved induksjon at
$$\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}^n = \begin{pmatrix} 2^n & n2^{n-1} \\ 0 & 2^n \end{pmatrix} \qquad \text{for alle } n \in \mathbb{N}.$$

**E2.** La $A = \begin{pmatrix} 1 & 2 & 0 \\ 2 & 5 & 1 \\ 0 & 1 & 3 \end{pmatrix}$. Finn $A^{-1}$, skriv $A$ som et produkt av elementærmatriser, og finn $\det(A)$.

**E3.** La $T : \mathbb{R}^2 \to \mathbb{R}^2$ ha matrise $\begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$. Finn en basis $\mathcal{B}$ for $\mathbb{R}^2$ slik at $[T]_{\mathcal{B}}$ er diagonal, og skriv ned $[T]_{\mathcal{B}}$ og $P_{\mathcal{E}\leftarrow\mathcal{B}}$.

**E4.** Løs systemet $\vec x'(t) = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}\vec x(t)$ med $\vec x(0) = (3, 1)$.

**E5.** Løs systemet $\vec x'(t) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}\vec x(t)$ med $\vec x(0) = (1, 0)$, og beskriv løsningskurven geometrisk.

**E6.** La $A = \begin{pmatrix} 0{,}7 & 0{,}2 \\ 0{,}3 & 0{,}8 \end{pmatrix}$ og $\vec v = (1, 0)$. Finn $\displaystyle\lim_{n\to\infty} A^n\vec v$.

**E7.** La $A = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$ og $\vec b = (9, 9)$.
a) Finn kondisjonstallet $K(A)$ og løsningen av $A\vec x = \vec b$.
b) Høyresiden endres til $\vec b + \delta\vec b$ med $\delta\vec b = (0;\, 0{,}09)$. Finn endringen $\delta\vec x$ i løsningen, og sjekk at $\frac{|\delta\vec x|/|\vec x|}{|\delta\vec b|/|\vec b|} \le K(A)$.

**E8.** Finn tilnærmingen til $\int_0^1 e^x\,dx$ med trapesmetoden og fire delintervaller. Hva er den faktiske feilen, og hva sier feilestimatet for trapesmetoden?

---

## Bonusoppgaver (litt utenfor pensum)

**B1.** Vis at
$$\det\begin{pmatrix} 1 & x_0 & x_0^2 \\ 1 & x_1 & x_1^2 \\ 1 & x_2 & x_2^2 \end{pmatrix} = (x_1 - x_0)(x_2 - x_0)(x_2 - x_1),$$
og forklar hva dette sier om interpolasjon med andregradspolynomer.

**B2.** La $A$ være en $m \times n$-matrise. Vis at $A\vec x = \vec b$ har en løsning hvis og bare hvis $\vec y \cdot \vec b = 0$ for alle $\vec y$ med $A^T\vec y = \vec 0$.
