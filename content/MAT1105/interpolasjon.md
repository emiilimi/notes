Puntklig tilnærming, ingen dervierte. som i [[Taylorrekker]]
$x_{0},x_{1}\dots x_{n}$ interpolasjonspunkter. (like mange ledd som i en taylorpolynom)

$f(x_{k})=P_{n}(x_{k})$ er interpolasjonsbetingelser, der $P_{n}(x_{k})$ er interpolerende polynom

Kanonisk form betyr bare en vanlig form å skrive opp polynom på:
$P_{n}(x)=c_{0}+c_{1}x+c_{2}x^{2}+\dots_{0}c_{n}x^{n}$


Finne $\vec{c}$ ved matrise/likningsystem.

Newtonsk form...

$P_{n}=c_{0}+c_{1}(x-x_{0})+c_{2}(x-x_{0})(x-x_{1})+\dots+c_{n}(x-x_{0})(x-x_{1})\dots(x-x_{n})$

Dette er den viktigste for oss

SÅ UTLED GENERELL LØSNING FOR $c_{0},c_{1},c_{2}$
$c_{0}=f(p_{1})$
$c_{1}=\frac{f(p_{2})-f(p_{1})}{p_{2}-p_{1}}(x-p_{1})$


tilnærme den deriverte:) Int. polynom, newtonform, finn den deriverte

Lagrangeformen:
$$
\begin{align}
 \\
P_{3}(x) & =c_{0}(x-1)(x-3)(x-4)+c_{1} \\
 & +c_{1}x(x-3)(x-4) \\
 & +c_{2}x(x-1)(x-4) \\
 & +c_{3}x(x-1)(x-3) \\
 & \end{align}
$$
For betingelser gitt ved $x:0,1,3,4$
Delene blir nullet ut veldig veldig fint!
Likningsett å løse, ikke vanskelig.


Gir dette et annet polynom? 


Restleddfunksjon i [[Taylorrekker]]

## VIDERE

# Newtonkvotienten
sammenheng med den deriverte?



Trunkeringsfeil for Newtonkvotienten er gitt ved dette
$E_{1}\left( f;a,h_{0}=f'(a)-\frac{f(a+h)-f(a)}{h} \right)$
Bruker taylorsformel med restledd.
Kan utledes ved taylorformel?

estimatet for feilen: mer elller mindre linjær i h?
$|E_{1}(f;a,h)|=|-\frac{f''(c)h}{2}|\leq \frac{h}{2}M_{2}$
der $M_{2}$ er max$|f''(x)|$

Feilen i våre metoder: $e=Kh^k$
her er $k=1$ 
Og da er det best å plotte med loglog plott: $\log$ til trunkeringsfeilen mot $\log$ til steglengden $h$
for linearitetm


Stigningstallet og skjæring y-akse forteller masse om feilen, selv om du ikke kanskje har regnet den ut. Veldig spennende dette vil eg forstå. 
høyere grad: feilen går forteere mot null? Så liten feil da?

## Alternaiver
Punktmetode: basert på tre punkt $f(a-h),f(a),f(a+h)$
Newtonform til interpolerende polynom : $c_{0}+c_{1}(x-x_{0})+c_{2}(x-x_{0})(x-x_{1})$

$c_{0}=f(x_{0})=f(a-h)$
$c_{1}=\frac{f(x_{1})-f(x_{0})}{x_{1}-x_{0}}=\frac{f(a)-f(a-h)}{h}$
$c_{2})$

finne kvotientene, også derivere, også sette inn $a$ for å få den endelige tilnærmingen til den deriverte.

og så til slutt havner vi rundt igjen og får stigningstallet til sekanten: $\frac{f(a+h)-f(a-h)}{2h}$
Symmetrisk newtonkvotient! :)


Trunkeringsfeil for denne: 
taylor med tre ledd + restledd av enellerannen grunn. 

finner igjen trunkeringsfeilen men den ser ikke lik ut nå
$\frac{f(a+h)-f(a-h)}{2h}-f'(a)$




### Punktmetode for andrederiverte (samme punkter)
$p_{2}'(x)=\frac{f(a)-f(a-h)}{h} + \frac{f(a+h)-2f(a_{0}+f(a-h))}{2h^{2}}((x-a)+(x-(a-h)))$
$p_{2}''(x)=\frac{f(a+h)-2f(a)+f(a-h)}{h^{2}}$

finne trunkteringsfeil: bruke taylorformelen, velge antall ledd /hvordan? Forskjellen mellom de punktapproksimasjon og det intrepolerende polynom $|p_{2}''(a)-f''(a)|$
(Hint: bruk taylorrekke grad 3 (dette trekker vi opp av en hatt, noen andre har prøvd og feilet før oss))

Taylorrpolynomer for $f(a+h)$ og $f(a-h)$ for og så legge de sammen fordi det står i teller i $p_{2}''(x)$

$E_{1}(f;a,h)=p^{(n)}(a)-f^{(n)}a$
der $f$ er interpolerende polynom. 



hvorfor er $M_{4}$ lik for både $c_{1}$ og $c_{2}$? lite intervall? $c_{1} \in[a-h,a]$ og $c_{2}\in[a,a+h]$  right? men mindre eller lik uansett, så er vel bare begrensingen på hele intervallte. $M_{4}$ fordi fjerdederivert.

Deriverbarhet er forutsatt for alt det her. 

Hele analysen: h går fortere mot null når den er av høyere orden. 


[[Numerisk integrasjon]]