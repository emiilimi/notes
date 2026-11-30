---
tags: [MAT1105, eksamen, fasit]
---

# Fasit: [[Eksamenssett MAT1105 - ekstra vanskelig 3]]

> Alle tall er sjekket på datamaskin. Løsningsskissene er korte: poenget er at du skriver ut argumentene selv.

**1.** Kontrapositivt: anta at $3 \nmid a$ eller $3 \nmid b$, og vis at $3 \nmid a^2 + b^2$.
Et heltall er $\equiv 0$, $1$ eller $2 \pmod 3$, og kvadratet er $\equiv 0$, $1$ eller $1$. Altså er $x^2 \equiv 0$ hvis $3 \mid x$ og $x^2 \equiv 1$ ellers. Minst ett av tallene er ikke delelig med 3, så minst ett av $a^2, b^2$ er $\equiv 1$ og det andre er $\equiv 0$ eller $1$. Dermed er $a^2 + b^2 \equiv 1$ eller $2 \pmod 3$, aldri $0$.

**2.** Anta for motsigelse at $-1$ ikke er en egenverdi. Da er $A + I$ inverterbar. Fra $(A - I)(A + I) = A^2 - I = 0$ får vi, ved å gange med $(A+I)^{-1}$ fra høyre, $A - I = 0$, altså $A = I$. Det motsier $A \ne I$.
Anta tilsvarende at $1$ ikke er en egenverdi. Da er $A - I$ inverterbar, og $(A+I)(A-I) = 0$ gir $A + I = 0$, altså $A = -I$. Det motsier $A \ne -I$.

**3.** (i) Veldefinert: kryssproduktet av to vektorer i $\mathbb{R}^3$ er en vektor i $\mathbb{R}^3$.
(ii) Ikke injektiv: $f(\vec a) = \vec a \times \vec a = \vec 0 = f(\vec 0)$, og $\vec a \ne \vec 0$.
(iii) Ikke surjektiv: $\vec a \times \vec x$ står alltid vinkelrett på $\vec a$, så $(1, 0, 0)$ med $\vec a\cdot(1,0,0) = 1 \ne 0$ er ikke i bildet.
(iv) Ikke inverterbar.
Bildet er planet $x + 2y + 2z = 0$. At hele planet treffes følger for eksempel av at $f(\vec e_1) = (0, 2, -2)$ og $f(\vec e_2) = (-2, 0, 1)$ er lineært uavhengige og begge ligger i planet, så bildet har dimensjon minst 2, og høyst 2 siden det ligger i planet.

**4a** Redusert trappeform:
$$\begin{pmatrix} 1&1&0&-\tfrac12 \\ 0&0&1&\tfrac12 \\ 0&0&0&0 \\ 0&0&0&0 \end{pmatrix}.$$
Pivotsøyler 1 og 3, så basis for $\operatorname{Col}(A)$ er $\vec c_1 = (-2, 1, 1, 3)$ og $\vec c_3 = (2, 1, -3, 1)$. Basis for $\operatorname{Nul}(A)$ (dimensjon 2): $(-1, 1, 0, 0)$ og $(1, 0, -1, 2)$.

**4b** En vektor i søylerommet er $\vec v = s\vec c_1 + t\vec c_3$, og $A\vec v = sA\vec c_1 + tA\vec c_3$. Regner man ut, er $A\vec c_3 = -A\vec c_1$, med $A\vec c_1 = (10, 0, -10, -5) \ne \vec 0$. Da er $A\vec v = (s - t)A\vec c_1$, som er $\vec 0$ nøyaktig når $s = t$. Altså er $\operatorname{Col}(A)\cap\operatorname{Nul}(A)$ utspent av $\vec c_1 + \vec c_3 = (0, 2, -2, 4)$, med basis $(0, 1, -1, 2)$.
$\operatorname{Col}(A^2) = A(\operatorname{Col}(A))$, og $A$ sender $\operatorname{Col}(A)$ (dimensjon 2) på et rom av dimensjon $2 - \dim(\operatorname{Col}(A)\cap\operatorname{Nul}(A)) = 1$. Altså er $\operatorname{rang}(A^2) = 1$. Sjekk: alle søylene i $A^2$ er multipler av $(2, 0, -2, -1)$.

**5a** Egenverdier $1$, $\tfrac35$ og $\tfrac15$, med egenvektorer
- $\lambda = 1$: $(1, 1, 2)$
- $\lambda = \tfrac35$: $(0, -1, 1)$
- $\lambda = \tfrac15$: $(-1, 0, 1)$.

(Sjekk: kolonnesummene i $A$ er 1, så 1 er en egenverdi.)

**5b** $A$ er ikke symmetrisk, så den er ikke ortogonalt diagonaliserbar. (Egenvektorene $(1,1,2)$ og $(0,-1,1)$ er heller ikke ortogonale: skalarproduktet er $1$.)
Skriv $\vec x_0 = a(1,1,2) + b(0,-1,1) + c(-1,0,1)$. Likningene $a - c = 8$, $a - b = 0$ og $2a + b + c = 0$ gir $a = 2$, $b = 2$, $c = -6$. Da er
$$\vec x_n = 2\cdot 1^n(1,1,2) + 2\left(\tfrac35\right)^n(0,-1,1) - 6\left(\tfrac15\right)^n(-1,0,1) \to (2, 2, 4).$$
Det er rimelig: 8 biler totalt bevares, og fordelingen $(1,1,2)$ skalert til sum 8 er $(2, 2, 4)$.

**6.** $h = \tfrac\pi4$, og $f = \sin$ i $0, \tfrac\pi4, \tfrac\pi2, \tfrac{3\pi}4, \pi$ er $0, \tfrac{\sqrt2}{2}, 1, \tfrac{\sqrt2}{2}, 0$.
$$S = \frac{\pi}{12}\Big(0 + 0 + 2\cdot 1 + 4\big(\tfrac{\sqrt2}{2} + \tfrac{\sqrt2}{2}\big)\Big) = \frac{\pi(1 + 2\sqrt2)}{6} \approx 2{,}0046.$$
Eksakt verdi: $2$. Feilen er $\approx 0{,}0046$.

**7.** Verdiene er $2, 1, 0, 10$. Dividerte differanser: $f[-1,0] = -1$, $f[0,1] = -1$, $f[1,3] = 5$, $f[-1,0,1] = 0$, $f[0,1,3] = 2$, $f[-1,0,1,3] = \tfrac12$. Dermed
$$p(x) = 2 - (x+1) + 0\cdot(x+1)x + \tfrac12(x+1)x(x-1).$$
$p(2) = 2 - 3 + \tfrac12\cdot 3\cdot 2\cdot 1 = 2$. $p'(0)$: $p(x) = 1 - x + \tfrac12(x^3 - x)$, så $p'(x) = -1 + \tfrac12(3x^2 - 1)$ og $p'(0) = -\tfrac32$.

**8.** Taylor av orden 2 med restledd om $a$:
$$f(a+h) = f + hf' + \tfrac{h^2}{2}f'' + \tfrac{h^3}{6}f'''(\xi_1),\qquad f(a+2h) = f + 2hf' + 2h^2f'' + \tfrac{8h^3}{6}f'''(\xi_2).$$
Da er $f(a) - 2f(a+h) + f(a+2h) = h^2f''(a) + h^3\big(-\tfrac13f'''(\xi_1) + \tfrac43f'''(\xi_2)\big)$, siden $f$-leddene gir $1 - 2 + 1 = 0$, $f'$-leddene gir $-2h + 2h = 0$ og $f''$-leddene gir $-h^2 + 2h^2 = h^2$. Dermed er feilen $h\big(-\tfrac13f'''(\xi_1) + \tfrac43f'''(\xi_2)\big)$, med absoluttverdi høyst $\big(\tfrac13 + \tfrac43\big)hM = \tfrac{5h}{3}M$.
For $f(x) = x^3$: tilnærmingen er $\dfrac{a^3 - 2(a+h)^3 + (a+2h)^3}{h^2} = 6a + 6h$, mens $f''(a) = 6a$. Feilen er altså nøyaktig $6h$. Grensen er $\tfrac{5h}{3}\cdot 6 = 10h$ (siden $f''' = 6$), så grensen holder, men er ikke skarp (faktor $\tfrac53$ for stor).
