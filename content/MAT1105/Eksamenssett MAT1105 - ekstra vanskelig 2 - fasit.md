---
tags: [MAT1105, eksamen, fasit]
---

# Fasit: [[Eksamenssett MAT1105 - ekstra vanskelig 2]]

> Alle tall er sjekket på datamaskin. Løsningsskissene er korte: poenget er at du skriver ut argumentene selv.

**1.** Kontrapositivt: anta $A^T \ne -A$, og vis at det finnes $\vec x$ med $\vec x^{\,T}A\vec x \ne 0$.
Sett $B = A + A^T$. Da er $B \ne 0$ og $B$ er symmetrisk. Siden $\vec x^{\,T}A\vec x$ er et tall, er det lik sin egen transponerte $\vec x^{\,T}A^T\vec x$, så $\vec x^{\,T}A\vec x = \tfrac12\vec x^{\,T}B\vec x$.
- Hvis $B_{ii} \ne 0$ for en $i$: sett $\vec x = \vec e_i$. Da er $\vec x^{\,T}A\vec x = \tfrac12 B_{ii} \ne 0$.
- Ellers er alle diagonalelementene $0$, og da finnes $i \ne j$ med $B_{ij} \ne 0$. Sett $\vec x = \vec e_i + \vec e_j$. Da er $\vec x^{\,T}B\vec x = B_{ii} + B_{jj} + B_{ij} + B_{ji} = 2B_{ij}$, så $\vec x^{\,T}A\vec x = B_{ij} \ne 0$.

**2.** Anta for motsigelse at $1$ ikke er en egenverdi, det vil si $\det(A - I) \ne 0$. Siden $A^T = A^{-1}$ er $A - I = A - AA^T = A(I - A^T)$. Da er
$$\det(A - I) = \det(A)\det(I - A^T) = \det\big((I - A)^T\big) = \det(I - A) = (-1)^n\det(A - I) = -\det(A - I),$$
fordi $n$ er odde. Altså er $2\det(A - I) = 0$, som motsier $\det(A - I) \ne 0$.

**3.**
(i) Veldefinert: $\det(A^TA) = \det(A^T)\det(A) = \det(A)^2 = 1$, så $f(A) \in S$.
(ii) Ikke injektiv: $R = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} \in S$ og $I \in S$ er forskjellige, men $f(R) = I = f(I)$.
(iii) Ikke surjektiv: $A^TA$ er alltid symmetrisk, siden $(A^TA)^T = A^TA$. Matrisen $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ligger i $S$, men er ikke symmetrisk, så den er ikke i bildet.
(iv) Ikke inverterbar, siden $f$ verken er injektiv eller surjektiv.

**4a** Redusert trappeform:
$$\begin{pmatrix} 1&0&2&0&-1&3 \\ 0&1&-1&0&2&1 \\ 0&0&0&1&1&-2 \\ 0&0&0&0&0&0 \\ 0&0&0&0&0&0 \end{pmatrix}.$$
Pivotsøylene er 1, 2 og 4 i $A$. Basis for $\operatorname{Col}(A)$:
$$(-1, 1, -1, 0, -1),\quad (-1, -2, -2, 1, 0),\quad (1, -2, 0, 1, 2).$$
Nullrommet har dimensjon 3 (frie variable $x_3, x_5, x_6$), med basis
$$(-2, 1, 1, 0, 0, 0),\quad (1, -2, 0, -1, 1, 0),\quad (-3, -1, 0, 2, 0, 1).$$

**4b** En vektor $\vec y$ er vinkelrett på alle søylene i $A$ nøyaktig når $A^T\vec y = \vec 0$, altså $\vec y \in \operatorname{Nul}(A^T)$. Denne har dimensjon $5 - 3 = 2$, med basis
$$\vec y_1 = (-1, 0, 1, 1, 0), \qquad \vec y_2 = (-2, 0, 1, 0, 1).$$
Dette er en basis for $\mathbb{R}^5$ sammen med basisen fra a): hvis en vektor ligger både i $\operatorname{Col}(A)$ og $\operatorname{Nul}(A^T)$, er den vinkelrett på seg selv og dermed $\vec 0$. Da er de fem vektorene lineært uavhengige, og fem uavhengige vektorer i $\mathbb{R}^5$ er en basis. (Sjekk: determinanten av de fem vektorene er $-18 \ne 0$.) Andre basiser av $\operatorname{Nul}(A^T)$ er også riktige.

**5a** $A(1,1,1) = (-1,-1,-1) = -1\cdot(1,1,1)$, så $\lambda = -1$ med egenvektor $(1,1,1)$. Karakteristisk polynom: $(\lambda + 1)(\lambda - 3)^2$.
- $\lambda = -1$: egenrom utspent av $(1, 1, 1)$.
- $\lambda = 3$ (dobbel): $A - 3I$ har tre like rader $(-4, 4, -4)$, så egenrommet er planet $x - y + z = 0$, utspent av for eksempel $(1, 1, 0)$ og $(-1, 0, 1)$. Dimensjonen er 2, så den algebraiske og geometriske multiplisiteten er like.

**5b**
$$P = \begin{pmatrix} 1&1&-1 \\ 1&1&0 \\ 1&0&1 \end{pmatrix},\quad D = \begin{pmatrix} -1&0&0 \\ 0&3&0 \\ 0&0&3 \end{pmatrix},\quad P^{-1} = \begin{pmatrix} 1&-1&1 \\ -1&2&-1 \\ -1&1&0 \end{pmatrix}.$$
$A$ er ikke ortogonalt diagonaliserbar: en ortogonalt diagonaliserbar matrise er symmetrisk, og $A \ne A^T$. (Egenrommene er heller ikke ortogonale: $(1,1,1)\cdot(1,1,0) = 2 \ne 0$.)
Skriv $\vec x_0 = a(1,1,1) + \vec w$ der $\vec w$ ligger i planet $x - y + z = 0$. Betingelsen $(1-a) - (2-a) + (3-a) = 0$ gir $a = 2$ og $\vec w = (-1, 0, 1)$. Da er $3^{-n}A^n\vec x_0 = 2(-\tfrac13)^n(1,1,1) + \vec w \to \vec w$, så
$$\lim_{n\to\infty} 3^{-n}A^n\vec x_0 = (-1, 0, 1).$$

**6.** $h = \tfrac12$ og $f(0) = 0$, $f(\tfrac12) = \tfrac1{16}$, $f(1) = 1$, $f(\tfrac32) = \tfrac{81}{16}$, $f(2) = 16$:
$$T = \tfrac12\Big(\tfrac{0 + 16}{2} + \tfrac1{16} + 1 + \tfrac{81}{16}\Big) = \tfrac{113}{16} = 7{,}0625.$$
Eksakt verdi: $\tfrac{32}{5} = 6{,}4$. Feilen er $T - \tfrac{32}{5} = \tfrac{53}{80} \approx 0{,}66$. Tilnærmingen er for stor. $x^4$ er konveks, så hvert trapes ligger over grafen.

**7.** Verdiene er $1, 2, 4, 8$. Dividerte differanser: $f[0,1] = 1$, $f[1,2] = 2$, $f[2,3] = 4$, $f[0,1,2] = \tfrac12$, $f[1,2,3] = 1$, $f[0,1,2,3] = \tfrac16$. Dermed
$$p(x) = 1 + x + \tfrac12 x(x-1) + \tfrac16 x(x-1)(x-2).$$
$p(\tfrac12) = \tfrac{23}{16} = 1{,}4375$ (riktig verdi: $\sqrt2 \approx 1{,}4142$). $p'(0) = 1 - \tfrac12 + \tfrac13 = \tfrac56 \approx 0{,}83$ (riktig verdi: $\ln 2 \approx 0{,}69$).

**8.** Taylor av orden 3 med restledd om $a$, i punktene $a \pm h$ og $a \pm 2h$ (med $\xi$-er mellom $a$ og punktet):
$$f(a + kh) - f(a - kh) = 2khf'(a) + \tfrac{(kh)^3}{3}f'''(a) + \tfrac{(kh)^4}{24}\big(f^{(4)}(\xi_k^+) - f^{(4)}(\xi_k^-)\big).$$
Med $D_k$ for venstresiden er tilnærmingen $\dfrac{D_2 - 2D_1}{2h^3}$. $f'$-leddene gir $4h - 4h = 0$, og $f'''$-leddene gir $\tfrac83h^3 - \tfrac23h^3 = 2h^3$, så de gir akkurat $f'''(a)$. Resten er, med $M = \max|f^{(4)}|$ på $[a-2h, a+2h]$, begrenset av
$$\frac{1}{2h^3}\Big(\tfrac{16h^4}{24}\cdot 2M + 2\cdot\tfrac{h^4}{24}\cdot 2M\Big) = \frac{1}{2h^3}\cdot\frac{36h^4M}{24} = \frac{3h}{4}M.$$
For $f = \sin$ er $M \le 1$, så feilen er høyst $\tfrac{3h}{4}$. Kravet $\tfrac{3h}{4} < 3\cdot10^{-3}$ gir $h < 4\cdot10^{-3}$.
