---
tags: [MAT1105, eksamen, oppgaver]
---

# MAT1105 — øvingseksamen 3, ekstra vanskelig

> [!info] Om settet
> Samme format som eksamen 2024–2026: **10 deloppgaver à 6 poeng**, 4 timer, bare [[formelsamling-mat1105.pdf|formelarket]] som hjelpemiddel. Du må begrunne alle svar og vise nok mellomregninger til at man lett kan følge argumentene dine.
> Oppgave 1–5 og 8 er av den vanskeligste typen fra tidligere eksamener, og er gjort litt tyngre. Oppgave 6 og 7 er på vanlig eksamensnivå. Ingen matrise er større enn 4×4.
>
> Fasit: [[Eksamenssett MAT1105 - ekstra vanskelig 3 - fasit]]

---

**Oppgave 1** (6 poeng)

La $a, b \in \mathbb{Z}$. Skriv et kontrapositivt bevis for følgende utsagn:

> Hvis $a^2 + b^2$ er delelig med $3$, så er både $a$ og $b$ delelige med $3$.

---

**Oppgave 2** (6 poeng)

La $A$ være en reell $n \times n$-matrise med $A^2 = I$, der $A \ne I$ og $A \ne -I$. Skriv et motsigelsesbevis for følgende utsagn:

> $A$ har både $1$ og $-1$ som egenverdier.

---

**Oppgave 3** (6 poeng)

La $\vec a = (1, 2, 2)$, og definer $f : \mathbb{R}^3 \to \mathbb{R}^3$ ved $f(\vec x) = \vec a \times \vec x$. Bestem om $f$ er

(i) veldefinert

(ii) injektiv

(iii) surjektiv

(iv) inverterbar.

Beskriv bildet $f(\mathbb{R}^3)$.

---

**Oppgave 4** (12 poeng)

Vi ser på matrisen
$$A = \begin{pmatrix} -2 & -2 & 2 & 2 \\ 1 & 1 & 1 & 0 \\ 1 & 1 & -3 & -2 \\ 3 & 3 & 1 & -1 \end{pmatrix}.$$

**4a** Finn en basis for søylerommet til $A$ og en basis for nullrommet til $A$.

**4b** Finn en basis for $\operatorname{Col}(A) \cap \operatorname{Nul}(A)$, altså for vektorene som ligger i både søylerommet og nullrommet. Hva er rangen til $A^2$? Begrunn svaret.

---

**Oppgave 5** (12 poeng)

Tre byer deler en bildelingsordning. Hver måned flytter biler seg mellom byene slik at andelene av bilene i by 1, 2 og 3 ved starten av måned $n+1$ er gitt av $\vec x_{n+1} = A\vec x_n$, der
$$A = \frac{1}{10}\begin{pmatrix} 4 & 2 & 2 \\ 1 & 7 & 1 \\ 5 & 1 & 7 \end{pmatrix}.$$

**5a** Finn egenverdiene og egenvektorene til $A$.

**5b** Er $A$ ortogonalt diagonaliserbar? Anta at alle $8$ bilene starter i by 1, det vil si $\vec x_0 = (8, 0, 0)$. Finn $\displaystyle\lim_{n\to\infty} \vec x_n$.

---

**Oppgave 6** (6 poeng)

Bruk Simpsons metode med fire delintervaller til å finne en tilnærming til $\displaystyle\int_0^\pi \sin x\,dx$. Hva er den eksakte verdien, og hva blir feilen?

---

**Oppgave 7** (6 poeng)

En funksjon $f$ oppfyller $f(-1) = 2$, $f(0) = 1$, $f(1) = 0$ og $f(3) = 10$. Finn newtonformen til det kubiske polynomet som interpolerer $f$ i disse punktene. Hvilke tilnærminger til $f(2)$ og $f'(0)$ kan du få fra polynomet?

---

**Oppgave 8** (6 poeng)

Vi bruker tilnærmingen
$$f''(a) \approx \frac{f(a) - 2f(a+h) + f(a+2h)}{h^2}$$
til den andrederiverte. Vis at feilen oppfyller
$$\left|\frac{f(a) - 2f(a+h) + f(a+2h)}{h^2} - f''(a)\right| \le \frac{5h}{3}\max_{x\in[a,\,a+2h]}|f'''(x)|.$$
Finn den eksakte feilen for $f(x) = x^3$, og sammenlign med grensen over.

---

*Slutt på eksamenssettet*
