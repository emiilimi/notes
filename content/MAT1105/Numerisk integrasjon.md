Også her må vi regne ut FEIL!

Integrasjon, numerisk.

**definisjoner:**
Partisjon
Uniform partisjon
Størrelse på partisjon / maskevidde. $|\prod|=max|x_{i}-x_{i-1}|,i=1,\dots ,n$
$m_{i}=min\; f(x), x \in [x_{i-1},x_{1}]$
$M_{i}=max\;f(x), x \in [x_{i-1},x_{i}]$

Midtpunktsmetode, trapesmetode, andre metoder etc. 

Regne ut feil -- tilsvarende som interpolasjon, taylorpolynom og litt triksing så er vi i mål



## Midtpunktsmetoden
ser på funkjsonsverdien av $\frac{a+b}{2}$, altså punktet midt mellom punktene vi interpolerer over. 




### Alternative metdoder

$J$ delintervaller,  med $k$ punkter , intrerpolerene polynom for hver $J$ 
$nk+1$ punkter, mellom $a$ og $b$ 
$h= \frac{b-a}{n}$

**Teorem** (vi hopper over beviset)
Trapesmetoden vil passe inn her. lineære polynomer, $k$ delintervaller, 

$|I-I(h)|\leq \frac{(b-a) M_{k+1}}{(k+1)!}h^{k+1}$
newton-cotes metode av orden $k$ med steglende $h$
(Bevis i foredragsnotater)

## Trapesmetoden 

Hvorfor integrerer vi? vi approkismerer integralet lol.

$\int_{x_{i-1}}^{x_{1}}p_{1,i}(x)  \, dx=\frac{h}{2}(f(x_{1})+f(x_{i-1}))$
gir mening geometrisk:)

$=\frac{h}{2}\left( f(a)+\sum_{i=1}^{n-1}2f(x_{i}) +f(b)\right)$


## Feilestimat:
Bruker newton cotes formel. (k=1, førstegradstilnærming?)
$I-I_{trap}(h)\leq \frac{ (b-a)M_{2}}{2} h^{2}$



# Tredje metode: SIMPSONS
$k=2$
Tilnærmer med et kvadratisk polynom i hvert delintervall 
