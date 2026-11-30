---
tags: [MAT1105, eksamen, fasit]
---

# Fasit: [[Eksamenssett MAT1105 - ekstra vanskelig]]

> Svarene er sjekket på datamaskin. Korte løsningsskisser: poenget er at du skriver ut argumentene selv.

**1.** Anta for motsigelse at $A \ne 0$. $A$ er symmetrisk, så $A = PDP^T$ med $P$ ortogonal og $D$ diagonal. Da er $A^k = PD^kP^T = 0$, og ved å gange med $P^T$ fra venstre og $P$ fra høyre får du $D^k = 0$. Altså er $\lambda_i^k = 0$, og dermed $\lambda_i = 0$, for alle $i$. Da er $D = 0$, og $A = P\,0\,P^T = 0$. Det motsier antagelsen.

**2.** Anta at søylene i $B$ er lineært avhengige. Da finnes $\vec x \ne \vec 0$ med $B\vec x = \vec 0$, og dermed $(AB)\vec x = A(B\vec x) = \vec 0$. Altså finnes en ikke-triviell lineær avhengighetsrelasjon mellom søylene i $AB$, så de er lineært avhengige.

**3.** $\det A = -(a-1)^2(a+2)$. Fordi $A$ er kvadratisk, er injektiv, surjektiv og inverterbar ekvivalente.
- $a \ne 1$ og $a \ne -2$: injektiv, surjektiv og inverterbar.
- $a = 1$: rang 1. Bildet er linja utspent av $(1, 1, 1)$.
- $a = -2$: rang 2. Bildet er planet utspent av $(1, 1, -2)$ og $(1, -2, 1)$, altså planet $x + y + z = 0$.

**4a** Redusert trappeform: $\left(\begin{smallmatrix} 1&2&0&1&3 \\ 0&0&1&2&1 \\ 0&0&0&0&0 \\ 0&0&0&0&0 \end{smallmatrix}\right)$. Pivotsøyle 1 og 3, så $(1, 2, -1, 3)$ og $(0, 1, 1, 1)$ er en basis for $\operatorname{Col}(A)$. Nullrommet har dimensjon 3, med basis
$(-2, 1, 0, 0, 0)$, $(-1, 0, -2, 1, 0)$, $(-3, 0, -1, 0, 1)$.

**4b** Radreduser $(A \mid \vec b)$. De to nullradene gir betingelsene
$$3b_1 - b_2 + b_3 = 0, \qquad -b_1 - b_2 + b_4 = 0.$$
(Sjekk at begge søylene i basisen oppfyller dem.) For å utvide basisen kan du legge til for eksempel $\vec e_3$ og $\vec e_4$: determinanten av $\big(\vec a_1\;\vec a_3\;\vec e_3\;\vec e_4\big)$ er $1 \ne 0$. (Andre valg fungerer også.)

**5a** $\lambda = 5$ med egenvektor $(1, 1, 1)$. $\lambda = 2$ (dobbel) med egenrom utspent av $(-1, 1, 0)$ og $(-1, 0, 1)$.

**5b** Velg en ortogonal basis i egenrommet til $\lambda = 2$, for eksempel $(1, -1, 0)$ og $(1, 1, -2)$, og normaliser:
$$P = \begin{pmatrix} \frac{1}{\sqrt3} & \frac{1}{\sqrt2} & \frac{1}{\sqrt6} \\ \frac{1}{\sqrt3} & -\frac{1}{\sqrt2} & \frac{1}{\sqrt6} \\ \frac{1}{\sqrt3} & 0 & -\frac{2}{\sqrt6} \end{pmatrix}, \qquad D = \begin{pmatrix} 5&0&0 \\ 0&2&0 \\ 0&0&2 \end{pmatrix}.$$
$A^{-1} = PD^{-1}P^T = \frac{1}{10}\begin{pmatrix} 4&-1&-1 \\ -1&4&-1 \\ -1&-1&4 \end{pmatrix}$. Kondisjonstallet er $K(A) = \frac{5}{2}$.
*Fellen: de to egenvektorene $(-1, 1, 0)$ og $(-1, 0, 1)$ er ikke ortogonale, så du må velge to ortogonale vektorer i egenrommet.*

**6.** Sjekk $f = 1, x, x^2, x^3$. Både metoden og integralet er lineære, så det holder. Med $f = 1$ og $f = x^2$ får du $2h = 2h$ og $\frac{2h^3}{3} = \frac{2h^3}{3}$. Med $f = x$ og $f = x^3$ blir begge sider $0$ (oddetallsfunksjoner). For $x^4$ gir metoden $\frac{2h^5}{3}$, mens integralet er $\frac{2h^5}{5}$, så feilen er $\frac{4h^5}{15}$.

**7.** Verdiene er $f = 0, 1, 0, -1$. Dividerte differanser:
$f[0,1] = 1$, $f[1,2] = -1$, $f[2,3] = -1$, $f[0,1,2] = -1$, $f[1,2,3] = 0$, $f[0,1,2,3] = \frac13$. Dermed er
$$p(x) = x - x(x-1) + \tfrac13\,x(x-1)(x-2).$$
$p(\tfrac32) = \tfrac58 = 0{,}625$ (riktig verdi: $\frac{\sqrt2}{2} \approx 0{,}707$).
$\int_0^3 p\,dx = \tfrac34$ (riktig verdi: $\frac{2}{\pi} \approx 0{,}637$).
Feilgrense: $|f^{(4)}| \le (\pi/2)^4$, så $|f - p| \le \frac{(\pi/2)^4}{4!}\cdot\left|\tfrac32\cdot\tfrac12\cdot(-\tfrac12)\cdot(-\tfrac32)\right| = \frac{(\pi/2)^4}{24}\cdot\frac{9}{16} \approx 0{,}143$. Den faktiske feilen, $0{,}082$, er innenfor.

**8.** Kravet om at formelen er eksakt for $1$, $x - a$ og $(x-a)^2$ gir $\alpha + \beta + \gamma = 0$, $\beta + 2\gamma = 1$ og $\beta + 4\gamma = 0$. Det gir $\alpha = -\tfrac32$, $\beta = 2$, $\gamma = -\tfrac12$:
$$f'(a) \approx \frac{-3f(a) + 4f(a+h) - f(a+2h)}{2h}.$$
Taylor med restledd: $f(a+h) = f + hf' + \tfrac{h^2}{2}f'' + \tfrac{h^3}{6}f'''(\xi_1)$ og $f(a+2h) = f + 2hf' + 2h^2f'' + \tfrac{8h^3}{6}f'''(\xi_2)$. Innsatt får du
$$\text{tilnærming} - f'(a) = \tfrac{h^2}{3}f'''(\xi_1) - \tfrac{2h^2}{3}f'''(\xi_2),$$
og absoluttverdien er høyst $\left(\tfrac13 + \tfrac23\right)h^2 M = h^2M$.

## Ekstra oppgaver

**E1.** For $n = 1$ stemmer det. Anta at det stemmer for $n$. Da er $A^{n+1} = A^nA = \begin{pmatrix} 2^n & n2^{n-1} \\ 0 & 2^n \end{pmatrix}\begin{pmatrix} 2&1 \\ 0&2 \end{pmatrix} = \begin{pmatrix} 2^{n+1} & 2^n + n2^n \\ 0 & 2^{n+1} \end{pmatrix}$, og $2^n + n2^n = (n+1)2^n$.

**E2.** $A^{-1} = \begin{pmatrix} 7&-3&1 \\ -3&\frac32&-\frac12 \\ 1&-\frac12&\frac12 \end{pmatrix}$ og $\det A = 2$. Elementærmatrisene får du ved å skrive ned radoperasjonene fra $(A \mid I)$ og bruke de omvendte operasjonene i motsatt rekkefølge.

**E3.** Egenverdier $5$ og $2$, med egenvektorer $(1, 1)$ og $(1, -2)$. Med $\mathcal{B} = \{(1, 1), (1, -2)\}$ er $[T]_{\mathcal{B}} = \begin{pmatrix} 5&0 \\ 0&2 \end{pmatrix}$ og $P_{\mathcal{E}\leftarrow\mathcal{B}} = \begin{pmatrix} 1&1 \\ 1&-2 \end{pmatrix}$.

**E4.** Egenverdier $3$ og $-1$, med egenvektorer $(1, 1)$ og $(1, -1)$. Startbetingelsen gir $C_1 = 2$, $C_2 = 1$:
$$\vec x(t) = 2e^{3t}(1, 1) + e^{-t}(1, -1).$$

**E5.** Egenverdier $\pm i$. $\vec x(t) = (\cos t, \sin t)$, som er enhetssirkelen, gjennomløpt mot klokka.

**E6.** Egenverdier $1$ og $\frac12$. Egenvektoren for $1$ er $(2, 3)$. Summen av komponentene bevares (søylesummene er 1), så grensen er $(0{,}4;\, 0{,}6)$.

**E7.** a) Egenverdier $9$ og $1$, så $K(A) = 9$, og $\vec x = (1, 1)$.
b) $\delta\vec x = A^{-1}\delta\vec b = (-0{,}04;\, 0{,}05)$. Relativ endring: $\frac{0{,}064/\sqrt2}{0{,}09/(9\sqrt2)} = \frac{0{,}0453}{0{,}00707} \approx 6{,}4 \le 9$.

**E8.** $T_4 \approx 1{,}72722$, mens $e - 1 \approx 1{,}71828$, så feilen er $\approx 0{,}0089$. Feilestimatet $\frac{(b-a)h^2}{12}\max|f''| = \frac{1}{16\cdot 12}\,e \approx 0{,}0142$.

## Bonusoppgaver

**B1.** Trekk rad 1 fra rad 2 og rad 3, og trekk så ut faktorene $(x_1 - x_0)$ og $(x_2 - x_0)$. Determinanten er $\ne 0$ når punktene er forskjellige, så systemet for koeffisientene til interpolasjonspolynomet har nøyaktig én løsning.

**B2.** «$\Rightarrow$»: Hvis $\vec b = A\vec x$ og $A^T\vec y = \vec 0$, er $\vec y \cdot \vec b = \vec y^TA\vec x = (A^T\vec y)^T\vec x = 0$.
«$\Leftarrow$» (kontrapositivt): Hvis $\vec b \notin \operatorname{Col}(A)$, blir siste søyle i $(A \mid \vec b)$ en pivotsøyle. Radoperasjonene gir da en kombinasjon $\vec y$ av radene med $\vec y^TA = \vec 0^T$ og $\vec y^T\vec b = 1$.
