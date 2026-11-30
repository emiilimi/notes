$\sum_{n=0}^{\infty}c_{n}(x-a)^n$


Gitt en funksjon $f$ finn rekke på formen over slik at $f(x)=$ den uenelige summen av rekken
For hvilke $x$ er rekken konvergent?

Geometrisk rekke??

Konvergensradius.
Eksempel$\sum_{n=1}^{\infty} \frac{(x-2)^{n}}{n 5^n}$
Reminder forholdstest: $\sum a_{n}$ $L=\lim_{ n \to \infty } |\frac{a_{n+1}}{a_{n}}|$, om $L<1$ konv, $L>1$ div

$L=\frac{(x-2)n}{5(n+1)}=\frac{x-2}{5}$


KOnvergensradus for genrelle potensrekker:
$R=\frac{1}{\lim_{ n \to \infty } \frac{|c_{n+1}|}{|c_{n}|}}$
OM grenseverdiel er lik null, så er L=0 uansett x, betyr uendelig konvergensradius:) (Foreniklet unøyaktig teit men kinda riktig skrevet $\frac{1}{0}=\infty$)

OM grenseverdien er lik $\infty$ så er konvergensradiusen 0. Rekken er da kun konvergent i $x=a$ (Fordi det må den være? Den er lik seg selv når den er definert kinda)


$|x-a|<R$ konvergerer rekken (ABSOLUTT)
$|x-a|>R$ divergerer (kan konvergere betinget?)


## Leddvis derivasjon

$f(x)=\sum_{n=0}^{\infty}c_{n} (x-a)^{n}$
$f'(x)=\sum_{n=0}^{\infty} n c_{n} (x-a)^{n-1}$

Har SAMME KONVERGENSINTERVALL
## Leddvis integrasjon
$F(x)=\sum_{n=0}^{\infty} \frac{c_{n}}{n+1} (x-a)^{n+1}$
$f(x)=\sum_{n=0}^{\infty}c_{n} (x-a)^{n}$





# Bevis for samme konvergensinterall
"hva driver man med i reell analyse eksempelvis"

4 påstander/lemmaer
$f_{N}(x)=\sum_{n=0}^{N}c_{n} (x-a)^{n}$

### Uniform konvergens
uniform konvergens: for hver epsilon finnes $N$ slik at $|f(x)-f_{M}(x)|<\epsilon$ **for alle** $x \in J$ og alle $M\geq N$
$(J\subseteq U)$ ($U$ er åpent interfall, konvergensintervallet, $J$ er lukket intervall. $J \subset U$?)

Velg: $b \in U$ slik at $|x-a|\leq|b-a|\cdot r$, $r<1$, for alle $x \in J$   ($a$ ligger i $J$)(avstand mellom x og a er mindre ann b og a med litt margin, for alle x)
($b$ kan da ikke ligge i $J$, enkelt å vise tydeligvis)

$\sum_{n=0}^{\infty}c_{n} (b-a)^{n}$ må væere konvergent, som gir at $|c_{n}||b-a|^{n}\leq K$
begrenset for alle $n$ ($\leq K$) og $K$ er uavhengig av $n$

$|c_{n}(x-a)^{n}|\leq K r^{n}$ $\forall x \in J$ 


$|f(x)-f_{M}(x)|=|\sum_{n=M+1}^{\infty}c_{n} (x-a)^{n}|$

$\lim_{ n \to \infty }\sum_{n=M+1}^{\infty}K r^{n}=0<\varepsilon$ for $M\geq N$

Da har vi bevist uniform konvergens.

**Påstand 2** 
$f(x)=\sum_{n=0}^{\infty}c_{n} (x-a)^{n}$ er kontinuerlig på U. "grensen av en uniformt konvergeerende rekke av kontinuerlige funksjoner er kontinuerlig."

gitt $p \in U$ velg lukket int $J \subseteq U$ slik at $p \in J^*$ (indre av $J$)
fra 1: $|f(p)-f_{M}(p)|< \frac{\epsilon}{3}$ for $M\geq N$
Delsummen $f_{M}$ er kontinuerlig: $|f_{M}(x)-f_{M}(p)|< \frac{\epsilon}{3}$ for alle $x$ i et omegn (neighborhood) av $p$
$|f(x)-f(p)|=|f(x)-f_{M}(x)+f_{M}(x)-f_{M(p)+f_{M}(p)-f(p)}$ så trekantulikhet $\leq|f(x)-f_{M}(x)|+|f_{M}(x)-f_{M}(p)|+|f_{M}(p)-f(p)$
og alle disse er $\frac{<\epsilon}{3}$ (hvorfor??)

**Påstand 3**
gitt $f(x)=\sum_{n=0}^{\infty}c_{n} (x-a)^{n}$, konvergensradius $R$
da har rekken $h(x)=\sum_{n=0}^{\infty}nc_{n} (x-a)^{n-1}$
Steg 1: vise at $h$ er veldefinert og har samme konvergnsradius $R$
kan vi bruke forholdstesten? yeaa. polynomfaktorer har ingenting å si. gitt konkrete valg, bare bruk forholdstesten. 
"It has to be like this!"


gitt $x$ vlg $b$ slik at $|x-a|=|b-a|r, r<1$
$|nc_{n} (x-a)^{n-1}|=|nc_{n} (b-a)^{n-1}r^{n-1}|=|c_{n}(b-a)^{n}|\cdot| \frac{r^{n-1}n}{b-a}|$

$| \frac{r^{n-1}n}{b-a}|<K$ denne er begrenset. (grenseverdi = 0). 
hva fører til at de har samme konvergensområde? 
Hva betyr dette her egentlig??

vi har vist at for hver x der f er konvergent, så er h også konvergent. qed
hehe- 

**Påstand 4**
Analysens fundamentalteorem!
$\int_{b}^{c}f(x)  \, dx=\int_{b}^{c}\lim_{ N \to \infty }f_{N}(x)  \, dx=\lim_{ N \to \infty }\int_{b}^{c}f_{N}(x)  \, dx$

velg $N$ slik at $|f(x)-f_{M}(x)|< \frac{\epsilon}{c-b}$



[[triksing med potensrekker]]