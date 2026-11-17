---
tags: [MAT1100, eksamen, fasit]
---

# Fasit: [[Eksamenssett MAT1100 - ekstra vanskelig]]

> Svarene er sjekket på datamaskin. Korte løsningsskisser: poenget er at du skriver ut argumentene selv.

**1.** Diskriminanten er $(3+i)^2 - 4(4+3i) = -8 - 6i = (1-3i)^2$. Altså $z = \frac{(3+i) \pm (1-3i)}{2}$, som gir $z = 2 - i$ og $z = 1 + 2i$.
*(Kvadratroten finner du ved å løse $a^2 - b^2 = -8$, $2ab = -6$.)*

**2a)** $\frac{f(h) - f(0)}{h} = h\sin\frac1h + \frac12 \to \frac12$, fordi $|h\sin\frac1h| \le |h|$ (skviseloven). Så $f'(0) = \frac12$.

**2b)** For $x \ne 0$ er $f'(x) = 2x\sin\frac1x - \cos\frac1x + \frac12$. I $x_k = \frac{1}{2\pi k}$ er $f'(x_k) = -1 + \frac12 = -\frac12 < 0$. Siden $f'$ er kontinuerlig i $x_k$, er $f' < 0$ på et lite intervall rundt $x_k$, og der er $f$ strengt avtakende. Og $x_k \to 0$, så hvert intervall $(-\delta, \delta)$ inneholder slike $x_k$.

**3.** Middelverdisetningen på $[0, \tfrac12]$ og $[\tfrac12, 1]$ gir $a \in (0, \tfrac12)$ og $b \in (\tfrac12, 1)$ med
$f'(a) = \frac{f(\frac12) - 0}{1/2} = 2f(\tfrac12)$ og $f'(b) = \frac{1 - f(\frac12)}{1/2} = 2 - 2f(\tfrac12)$.
Summen er $2$, og $a \ne b$ fordi intervallene er disjunkte.

**4.** Delbrøk: $\frac{1}{x(x^2+1)^2} = \frac1x - \frac{x}{x^2+1} - \frac{x}{(x^2+1)^2}$. Svar:
$$\ln|x| - \tfrac12\ln(x^2+1) + \frac{1}{2(x^2+1)} + C.$$

**5.** Konvergerer hvis og bare hvis $0 < p < 1$. Del ved $x = 1$:
- Nær $0$: $\frac{x^{p-1}}{1+x}$ oppfører seg som $x^{p-1}$, og $\int_0^1 x^{p-1}\,dx$ konvergerer for alle $p > 0$.
- Mot $\infty$: $\frac{x^{p-1}}{1+x}$ oppfører seg som $x^{p-2}$, og $\int_1^\infty x^{p-2}\,dx$ konvergerer hvis og bare hvis $p - 2 < -1$, altså $p < 1$.

Gjør sammenligningene presise, for eksempel med $\frac12 x^{p-2} \le \frac{x^{p-1}}{1+x} \le x^{p-2}$ for $x \ge 1$. *(For $p = \frac12$ er verdien $\pi$.)*

**6.** $V = 2\pi\int_1^e x\ln x\,dx = 2\pi\left[\tfrac{x^2}{2}\ln x - \tfrac{x^2}{4}\right]_1^e = \frac{\pi(e^2+1)}{2}$.

**7a)** $y' + \frac{2}{x}y = \frac{\ln x}{x}$. Integrerende faktor $x^2$: $(x^2y)' = x\ln x$, så $x^2 y = \tfrac{x^2}{2}\ln x - \tfrac{x^2}{4} + C$. $y(1) = 0$ gir $C = \frac14$:
$$y = \tfrac12\ln x - \tfrac14 + \frac{1}{4x^2}.$$

**7b)** Karakteristisk likning $r^2 + 2r + 5 = 0$ gir $r = -1 \pm 2i$, så $y = e^{-x}(C\cos 2x + D\sin 2x)$. $y(0) = 0$ gir $C = 0$, og $y'(0) = 2D = 2$ gir $D = 1$:
$$y = e^{-x}\sin 2x.$$
$y' = e^{-x}(2\cos 2x - \sin 2x) = 0$ gir $\tan 2x = 2$. Minste positive løsning er $x = \tfrac12\arctan 2 \approx 0{,}554$. Det er et maksimum fordi $y'$ skifter fortegn fra $+$ til $-$ der (eller fordi $y'' < 0$).

**8a)** Forholdstesten: $\left|\frac{a_{n+1}}{a_n}\right| \to \frac{|x-2|}{3}$, så konvergensradius er $3$. I $x = 5$ får du den harmoniske rekken (divergerer). I $x = -1$ får du $\sum \frac{(-1)^n}{n}$ (konvergerer, alternerende). Konvergensområdet er $[-1, 5)$.

**8b)** Med $u = \frac{x-2}{3}$ er $s = \sum \frac{u^n}{n} = -\ln(1-u)$ (leddvis derivasjon gir $\sum u^{n-1} = \frac{1}{1-u}$). Altså
$$s(x) = -\ln\frac{5-x}{3} = \ln\frac{3}{5-x}.$$
$\sum \frac{1}{n2^n}$ svarer til $u = \frac12$, altså $x = \frac72$, og summen er $\ln 2$.

**9.** $e^{-x^2} = \sum_{k=0}^\infty \frac{(-1)^k x^{2k}}{k!}$. Integrer leddvis:
$$\int_0^1 e^{-x^2}\,dx = \sum_{k=0}^\infty \frac{(-1)^k}{k!\,(2k+1)} = 1 - \frac13 + \frac1{10} - \frac1{42} + \frac1{216} - \frac{1}{1320} + \cdots$$
Rekken er alternerende med avtakende ledd som går mot 0, så feilen er mindre enn første utelatte ledd. Med fem ledd er feilen mindre enn $\frac{1}{1320} \approx 7{,}6\cdot 10^{-4}$. Tilnærming: $\frac{5651}{7560} \approx 0{,}7475$. *(Riktig verdi: $0{,}74682\ldots$)*

## Ekstra oppgaver

**E1.** $-\frac13$. Skriv $\frac{\sin^2 x - x^2}{x^2\sin^2 x}$. Med Taylor: $\sin^2 x = x^2 - \frac{x^4}{3} + \cdots$, så telleren er $\approx -\frac{x^4}{3}$ og nevneren $\approx x^4$. (Eller l'Hôpital flere ganger.)

**E2.** $f(0) = 1$, så $g(1) = 0$. $g'(1) = \frac{1}{f'(0)} = \frac12$. Deriver $g'(y) = \frac{1}{f'(g(y))}$ en gang til: $g''(y) = -\frac{f''(g(y))\,g'(y)}{f'(g(y))^2}$, så $g''(1) = -\frac{1\cdot\frac12}{4} = -\frac18$.

**E3.** $f'(x) = -\tan x$, så $\sqrt{1 + \tan^2 x} = \frac{1}{\cos x}$. $\int_0^{\pi/4}\frac{dx}{\cos x} = \int_0^{\pi/4}\frac{\cos x}{1-\sin^2 x}\,dx$, og $u = \sin x$ med delbrøk gir $\left[\tfrac12\ln\frac{1+u}{1-u}\right]_0^{1/\sqrt2} = \ln(1+\sqrt2) \approx 0{,}881$.

**E4.** $\frac23$. l'Hôpital og fundamentalteoremet: $\frac{\sin(x)\cdot 2x}{3x^2} \to \frac23$. (Eller: $\sin\sqrt t \approx \sqrt t$, og $\int_0^{x^2}\sqrt t\,dt = \frac23 x^3$.)

**E5.** a) Konvergerer. Forholdstesten: $\frac{a_{n+1}}{a_n} = \frac{2}{(1+1/n)^n} \to \frac{2}{e} < 1$.
b) Konvergerer hvis og bare hvis $p > 1$. Integraltesten med $u = \ln x$: $\int_2^\infty \frac{dx}{x(\ln x)^p} = \int_{\ln 2}^\infty \frac{du}{u^p}$.

**E6.** Separabel: $\int\frac{dy}{1+y^2} = \int x\,dx$ gir $\arctan y = \frac{x^2}{2} + C$, og $y(0) = 1$ gir $C = \frac{\pi}{4}$. Altså $y = \tan\left(\frac{x^2}{2} + \frac{\pi}{4}\right)$. Løsningen er definert så lenge $\frac{x^2}{2} + \frac{\pi}{4} < \frac{\pi}{2}$, altså $|x| < \sqrt{\pi/2} \approx 1{,}253$.

**E7.** a) $T_3(x) = x - \frac{x^2}{2} + \frac{x^3}{3}$. $f^{(4)}(t) = -\frac{6}{(1+t)^4}$, så restleddet er $R_3(x) = -\frac{x^4}{4(1+c)^4}$ for en $c \in (0, x)$, og $|R_3(x)| \le \frac{x^4}{4}$.
b) $T_3(0{,}1) = 0{,}0953333\ldots$, med feil $\le \frac{0{,}1^4}{4} = 2{,}5\cdot 10^{-5}$. (Riktig verdi: $0{,}0953102\ldots$)

**E8.** $-8i = 8e^{-i\pi/2}$, så $z = 2e^{i(-\pi/6 + 2\pi k/3)}$ for $k = 0, 1, 2$:
$\sqrt3 - i = 2e^{-i\pi/6}$, $\;2i = 2e^{i\pi/2}$, $\;-\sqrt3 - i = 2e^{i7\pi/6}$.

**E9.** $\frac{\pi}{8}$. Delvis integrasjon: $\left[\frac{x^2}{2}\arcsin x\right]_0^1 - \frac12\int_0^1\frac{x^2}{\sqrt{1-x^2}}\,dx = \frac{\pi}{4} - \frac12\cdot\frac{\pi}{4}$. Det siste integralet regnes ut med $x = \sin t$.

**E10.** La $g(x) = e^x - 1 - 2x$. $g(0) = 0$ er én løsning. $g(1) = e - 3 < 0$ og $g(2) = e^2 - 5 > 0$, så skjæringssetningen gir én løsning i $(1, 2)$. Ikke flere: hvis $g$ hadde tre nullpunkter, ville Rolle to ganger gitt et nullpunkt for $g''(x) = e^x > 0$, som er umulig.

## Bonusoppgaver

**B1.** Homogen del: $r = -1 \pm 2i$. Gjett partikulær løsning $y_p = A\cos x + B\sin x$: innsatt gir det $4A + 2B = 10$ og $4B - 2A = 0$, så $A = 2$, $B = 1$. Med initialbetingelsene:
$$y = e^{-x}\big(-2\cos 2x - \tfrac32\sin 2x\big) + 2\cos x + \sin x.$$
Den første delen går mot $0$, så $y$ nærmer seg svingningen $2\cos x + \sin x$, som har amplitude $\sqrt5$.

**B2.** Gjetningen $A\cos x + B\sin x$ virker ikke, fordi den løser den homogene likningen (resonans). Gjett i stedet $y_p = x(A\cos x + B\sin x)$, som gir $A = 0$ og $B = \frac12$. Med initialbetingelsene: $y = \frac{x\sin x}{2}$. Den er ubegrenset. I B1 demper $e^{-x}$ den homogene delen, men her svinger systemet i takt med pådraget, og utslaget vokser lineært.

**B3.** Delvis integrasjon: $\int_1^b \frac{\sin x}{x}\,dx = \left[-\frac{\cos x}{x}\right]_1^b - \int_1^b\frac{\cos x}{x^2}\,dx$. Det første leddet går mot $\cos 1$. Det andre integralet konvergerer absolutt, fordi $\left|\frac{\cos x}{x^2}\right| \le \frac{1}{x^2}$. (Merk: $\int_1^\infty\left|\frac{\sin x}{x}\right|dx$ divergerer, så integralet konvergerer bare betinget.)
