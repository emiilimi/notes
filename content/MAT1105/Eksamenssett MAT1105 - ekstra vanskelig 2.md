---
tags: [MAT1105, eksamen, oppgaver]
---

# MAT1105 — øvingseksamen 2, ekstra vanskelig

> [!info] Om settet
> Samme format som eksamen 2024–2026: **10 deloppgaver à 6 poeng**, 4 timer, bare [[formelsamling-mat1105.pdf|formelarket]] som hjelpemiddel. Du må begrunne alle svar og vise nok mellomregninger til at man lett kan følge argumentene dine.
> Oppgave 1–5 og 8 er av den vanskeligste typen fra tidligere eksamener og prøveeksamener, og er gjort litt tyngre. Oppgave 6 og 7 er på vanlig eksamensnivå.
>
> Fasit: [[Eksamenssett MAT1105 - ekstra vanskelig 2 - fasit]]

---

**Oppgave 1** (6 poeng)

La $A$ være en reell $n \times n$-matrise. Skriv et kontrapositivt bevis for følgende utsagn:

> Hvis $\vec x^{\,T} A \vec x = 0$ for alle $\vec x \in \mathbb{R}^n$, så er $A^T = -A$.

---

**Oppgave 2** (6 poeng)

En kvadratisk matrise $A$ kalles ortogonal . Skriv et motsigelsesbevis for følgende utsagn:

> La $A$ være en ortogonal $n \times n$-matrise der $n$ er et oddetall og $\det(A) = 1$. Da er $1$ en egenverdi for $A$.

---

**Oppgave 3** (6 poeng)

La $S = \{A \in \mathbb{R}^{2\times 2} : \det(A) = 1\}$. Definer $f : S \to S$ ved $f(A) = A^T A$. Bestem om $f$ er

(i) veldefinert

(ii) injektiv

(iii) surjektiv

(iv) inverterbar.

---

**Oppgave 4** (12 poeng)

Vi ser på matrisen
$$A = \begin{pmatrix} -1 & -1 & -1 & 1 & 0 & -6 \\ 1 & -2 & 4 & -2 & -7 & 5 \\ -1 & -2 & 0 & 0 & -3 & -5 \\ 0 & 1 & -1 & 1 & 3 & -1 \\ -1 & 0 & -2 & 2 & 3 & -7 \end{pmatrix}.$$

**4a** Finn en basis for søylerommet til $A$ og en basis for nullrommet til $A$.

**4b** Finn en basis for $\mathbb{R}^5$ som består av basisen for søylerommet du fant i a), og to vektorer som begge står vinkelrett på alle søylene i $A$. Begrunn at det du har funnet er en basis.

**Oppgave 4.2** (12 poeng)

Vi ser på matrisen  

$$A = \begin{pmatrix} 1 & 2 & 1 & 2 \\ -1 & -2 & 1 & 4 \\ 2 & 4 & 0 & -2 \\ 0 & 0 & -2 & -6 \end{pmatrix}.$$

**4a** Finn en basis for søylerommet til $A$ og en basis for nullrommet til $A$.

**4b** Finn en basis for $\mathbb{R}^4$ som består av basisen for søylerommet du fant i a), og to vektorer som begge står vinkelrett på alle søylene i $A$. Begrunn at det du har funnet er en basis.

Dette er en 4×4-matrise med rang 2, så radreduksjonen er kort. Den vanskelige delen er fortsatt 4b, der du må se at de to vektorene skal ligge i $\operatorname{Nul}(A^T)$ og forklare hvorfor de sammen med søylerommet utgjør en basis.



---

**Oppgave 5** (12 poeng)

La
$$A = \begin{pmatrix} -1 & 4 & -4 \\ -4 & 7 & -4 \\ -4 & 4 & -1 \end{pmatrix}.$$

**5a** Vis at $(1, 1, 1)$ er en egenvektor for $A$. Finn alle egenverdiene og egenvektorene til $A$.

**5b** Skriv ned en diagonalisering av $A$, det vil si matrisene $P$, $D$ og $P^{-1}$. Er $A$ ortogonalt diagonaliserbar? Sett $\vec x_0 = (1, 2, 3)$ og finn $\displaystyle\lim_{n \to \infty} 3^{-n} A^n \vec x_0$.

---

**Oppgave 6** (6 poeng)

Bruk trapesmetoden med fire delintervaller til å finne en tilnærming til $\displaystyle\int_0^2 x^4\,dx$. Hva er den eksakte verdien, og hva blir feilen? Er tilnærmingen for stor eller for liten, og hvorfor?

---

**Oppgave 7** (6 poeng)

Finn newtonformen til det kubiske polynomet $p$ som interpolerer $f(x) = 2^x$ i punktene $0, 1, 2$ og $3$. Hva blir tilnærmingene til $f(\tfrac12)$ og $f'(0)$ du får fra $p$?

---

**Oppgave 8** (6 poeng)

Vi bruker tilnærmingen
$$f'''(a) \approx \frac{f(a+2h) - 2f(a+h) + 2f(a-h) - f(a-2h)}{2h^3}$$
til den tredjederiverte. Vis at feilen oppfyller
$$\left|\frac{f(a+2h) - 2f(a+h) + 2f(a-h) - f(a-2h)}{2h^3} - f'''(a)\right| \le \frac{3h}{4}\max_{x\in[a-2h,\,a+2h]}|f^{(4)}(x)|.$$
Hvor liten må du velge $h$ for at feilen garantert er mindre enn $3\cdot 10^{-3}$ når $f(x) = \sin x$?

---

*Slutt på eksamenssettet*
