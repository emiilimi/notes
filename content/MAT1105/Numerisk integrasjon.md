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




### Alternative metdoder

$J$ delintervaller,  med $k$ punkter , intrerpolerene polynom for hver $J$ 
$nk+1$ punkter, mellom $a$ og $b$ 
$h= \frac{b-a}{n}$

**Teorem** (vi hopper over beviset)
Trapesmetoden vil passe inn her. lineære polynomer, $k$ delintervaller, 

$|I-I(h)|\leq \frac{(b-a) M_{k+1}}{(k+1)!}h^{k+1}$
newton-cotes metode av orden $k$ med steglende $h$

