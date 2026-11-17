
kinda relatert [[interpolasjon]]
Og taylorpolynomer (den endelige rekken)

Tilnærme funksjon $f(x)$ gitt $f(a)$ - vi vet verdien for $f$ i punktet $a$

Def: La $f$ være $n$ ganger deriverbar i $x=a$. Da er taylorpolynomet til $f$ av grad $n$ i punktet $x=a$ gitt ved:
$T_{n}(x)=f(a)+f'(a)(x-a)+\frac{f''(a)}{2!}(x-a)+\frac{f'''(a)}{3!}(x-a)+\dots+\frac{f^{(n)}(a)}{n!}(x-a)$
$=\sum_{i=0}^n \frac{f^{(i)}(a)}{i!}(x-a)^i$
"brassklapp" (disclaimer)
Konvensjon/definisjonen vi MÅ BRUKE (MERK!!) denne notasjonen krever at $0^{0}=1$ for at $\frac{f^{(0)}(a)}{0!}(x-a)^0$ skal stemme når $x=a$
dette er standard når vi snakker taylorrekker: vi tar grenseverdien av $(x-a)^0$ når $x\to a$, blir 1



## Taylorrekken
Om $f$ er uendelig deriverbar i $x=a$
er taylorrekken$\sum_{i=0}^\infty \frac{f^{(i)}(a)}{i!}(x-a)^i$

"roll up your sleeves and just do it. No excuses. Do it ten times"
trenger konkrete eksempler for å skjønne hva den abstrakte teorien handler om!!
just play around? 


## Taylors teorem
Restleddfunkjson: $Rn(x)=\frac{f^{(n+1)}(c)}{n+1!}(x-a)^{j}$ der $c \in[a,x]$
$c=c(x)$

"I'm gonna go rant now, this is gonna take ten minutes" (SIDENOTE)
"det fins rare funksjoner som bare er et visst antall ganger deriverbare"
"every now and then I make little excursions, thank you for bearing with me"
"Bavc to Taylor"

## Bevis
Analysens fundamentalteorem [[Analysens fundamentalteorem]]. Som sier oss at: den integrerte av en funkjson er samme som antiderivert. 
Den deriverte av integralet er funksjonen selv. Den integrerte av den deriverte er lik funksjonen selv
$f(x)=\int_{a}^{x} f'(t)dt+f(a) \, dt{}$

Vi vil bruke delvis integrasjon. 

Deriverer $f'$, integrerer $G'(t)=1$ og får $-(x-t)$ (for å gjøre beregninger lettere) 

Ukesoppgave: Bevis middelverdisetningen for integral. ("Jeg skal ikke bevise, dette skal dere gjøre")
$\int_{a}^{b}f(x)g(x)  \, dx=f(c)\int_{a}^{b}g(t)  \, dx$ for en $c \in(a,b)$
		
Lemma: (hjelpeteorem for å bevise det store teoremet). Middelverditeoremet for integraler. 
Og da har vi $Rn(x)=f^{n+1}(c) \frac{(x-a)^{n+1}}{(n+1)!}$ for en $c \in(a,x)$

## feil i tilnærming!
restleddwet blir som oftest veldig lite (deler på $(n+1)!$)
(og $(x-a)$ er ca liten, avhenger av begrensing i oppgaven.)

om $f^{(n+1)}$ er ubegrenset kan vi ha et problem!
om $|f^{(n+1)}(x)|\leq M_{n}$ for alle $x \in [a-\delta,a +\delta]$
da er $|Rn(x)|\leq \frac{M_{n}}{(n+1)!}\delta^{n+1}$


Algebraens fundamentalteorem: øker grad i polynom, øker antall nullpunkt/røtter. 


### Deriverbare funksjoner (SIDENOTE)
[[Derivasjon]]
Eksempel: $f(x)=|x|$ er ikke deriverbar i $x=0$. 0 ganger kontinuerlig deriverbar. 

piecewise function: $x^{2}$ for $x\geq 0$, $0$ for $x<0$
Deriverbar: $\lim_{ x \to 0 }f'(x)$ ovenifra og nedenifra
Må skrive opp definisjonen av den deriverte for å sjekke. 

$f'(0)=\lim_{ h \to 0 }\frac{(f(0+h)-f(0))}{h}$

$\lim_{ h \to 0^{+} } \frac{h^{2}-0}{h}=0$

"hvorfor kan jeg ikke ta grenseverdien av ene deriverte og andre deriverte, uten definisjonen av den deriverte." Dette blir ikke alltid det samme. Bruk definisjon!
Men ikke dobbelderiverbar. 

# Konvergens i taylorrekker
Hvis restleddet grenser mot null, er rekken konvergent. $\lim_{ n \to \infty }Rn(x_{0})=0 \forall x \in I$ 
Funkjsonen må være uendelig ganger kontinuerlig deriverbar på $x \in I$

Bevis: 
$f(x)=T_{n}(x)+R_{n}(x)$
grensen av polynomet er taylorrekken. uansett n. 
$\lim_{ n \to \infty }R_{n}(x)+T_{n}(x)$ -- om grensen til restleddet lik null, konvergerer taylorrekken (den uenelige) mot funkjsonen.

hvis feilen er null, må rekken være konvergent hva er en konvergent funksjon? en veldefinert en? 



**Teorem**
Taylorrekkene for $e^{ x },\sin(x),\cos(x)$ er konvergente
To utsagn: Rekken er konvergent, og rekken er lik cosinus. Dette er implisitt: om rekken har en verdi, så må den være konvergent (?)

**Bevis**
Sjekker grensen. 
$\frac{e^{ c }}{(n+1)!}|x|^{n+1}$

$c \in (0,|x|)$
$e^{ c }\leq e^{ |x| }$
 [[Potensrekker]]
 