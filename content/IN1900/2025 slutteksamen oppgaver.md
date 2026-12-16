Flervalg.
1. c) SkywalkerLuke
2. 010201 d
3. 2 11 4 12 6 13 8 14 10 15 12 16 14 17 16 18 18 19 20 20, 20 er riktig svar
4. lambda
5. 10?? vet ikkeh va call egt betyr
6. assertionerror
7. Dictionairy utskrift:
{('a':6"),('work':1),('dull':1)}
8. Volum av prisme: 
```Python
def volume(liste):
	l, b, h = liste #er dette gyldig?
	#l=liste[0] osv går også an
	volum=l*b*h
	return volum

```

9. Stykkvis lineær funksjon
```Python
def piecewise(x,a,b):
	if x<a:
		return 0
	else if x<b:
		return (x-a)/(b-a)
	else:
		return 1
		
def test_piecewise():
	a=0
	b=1
	x1,x2,x3=0.3,4,-1
	excpected=[0.3, 1,0]
	computed=[piecewise(x1),piecewise(x2),piecewise(x3)]
	assert excpected==computed
```

OBS GLEMTE FLYTTALL
9. Stykkvis lineær funksjon
```Python
def test_piecewise():
	a=0
	b=1
	tol=1e-10
	x1,x2,x3=0.3,4,-1
	excpected=[0.3, 1,0]
	computed=[piecewise(x1,a,b),piecewise(x2,a,b),piecewise(x3,a,b)]
	for e,c in zip(excpected, computed):
		assert abs(e-c)<tol

```
10. Implementasjon av en sum
```Python
import math
def sinh(x,N):
	return sum([(x**(2*n+1))/math.factorial(2*n+1) for n in range(N+1)])

```
11. Filhåndtering og dictionaries
```Python
def read_city_file(filename):
	bydict={}
	with open (filename) as fil:
		for line in fil.readlines() ## Hva er forskjellen på for line in fil og for line in fil.readlines()
			args=line.split(;) #line.split(";")?
			bydict[args[1]][args[0]]=int(args[2]) #er dette lov? ja men vi sjekker først om country er i dictionarien
			
def write_city_file(country_dict, filename):
	with open (filename, 'a') as fil:
	for country, city_dict in country_dict.items():
		for city, population in city_dict.items():
			fil.write(f'{city};{country};{population}')
			
def filter_cities(country_dict, min_pop):
	for country, city_dict in country_dict.items():
		for city, populaition in city_dict:
			if populaition<min_pop:
				city_dict.remove(city)
	 #riktig?
```

12. Vektorer i 3D
```Python
class Vec3D:
	def __init__(self, liste):
		self.x=liste[0]
		self.y=liste[1]
		self.z0=liste[2]
	def __add__(self, obj):
		x1=self.x+obj.x
		x2=self.y+obj.y
		x3=self.z+obj.z
		return(Vec3D([x1,x2,x3]))
	
	def __mul__(self, scalar): 
		return(Vec3D([self.x*scalar,self.y*scalar,self.z*scalar]))
	def __str__(self):
		return(f"({self.x}, {self.y}, {self.z})")	
```

13. Differenslikninger:
```Python
import numpy as np
def LotkaVolterra(N,a,b,c,d,x0,y0):
	xverdier=np.zeros(N)
	yverdier=[]
	x=x0
	y=y0
	xverdier[0]=x
	yverdier.append(y0)
	for n in range(1,N):
		forrigex=x
	
		x=x+a*x-(b*x*y)
		y=y+d*forrigex*y-c*y #eller definere de samtidig og droppe forrigex
		xverdier[n]=x
		yverdier.append(y)
	return(xverdier, np.array(yverdier))
```
14. Baklengs Euler
```Python
def backward_euler_decay(lmbda,T,N,u0):
	timesteps=np.linspace(0,T,N)
	deltat=timesteps[1]-timesteps[0] # eller T/(N)?
	løsninger=np.zeros(N)
	løsninger[0]=u0
	u=u0
	for n in range (1,N+1):
		u=u/(1+deltat*lmbda)
		løsninger[n]=u
	return(timesteps,løsninger)
```
15. Modellering med ODE-systemer
```Python
def SEID(t,u):
	p=0.0233
	q=0.1
	r=1/(10.38)
	s,e,i,d=u
	liste=[-p*s(t)*i(t), p*s(t)*i(t)]
	liste.append(-p*s(t)*i(t))
	
	
	
import numpy as np 
class ODESolver: 
	def __init__(self, f): 
		self.f = lambda t, u: np.asarray(f(t, u), float)
	
	def set_initial_condition(self, u0): 
		if np.isscalar(u0): # scalar ODE 
			self.neq = 1 # no of equations 
			u0 = float(u0) 
		else: # system of ODEs 
			u0 = np.asarray(u0) 
			self.neq = u0.size # no of equations 
		self.u0 = u0 
	def solve(self, t_span, N): # t_span: start and final time as a tuple/list of length 2 
	# N: number of time steps 
		t0, T = t_span 
		self.dt = (T - t0) / N 
		self.t = np.zeros(N + 1) # N steps ~ N+1 time points 
		if self.neq == 1: 
			self.u = np.zeros(N + 1) 
		else: 
			self.u = np.zeros((N + 1, self.neq)) 
			msg = "Please set initial condition before calling solve" 
			assert hasattr(self, "u0"), msg 
			self.t[0] = t0 
			self.u[0] = self.u0 
			for n in range(N): 
				self.n = n 
				self.t[n + 1] = self.t[n] + self.dt 
				self.u[n + 1] = self.advance() 
				return self.t, self.u 
				
class ForwardEuler(ODESolver): 
		def advance(self):
		u, f, n, t = self.u, self.f, self.n, self.t 
		dt = self.dt 
		return u[n] + dt * f(t[n], u[n]) 
class RungeKutta4(ODESolver): 
	def advance(self):
	 u, f, n, t = self.u, self.f, self.n, self.t dt = self.dt 
	 dt2 = dt / 2.0 
	 k1 = f(t[n], u[n],) 
	 k2 = f(t[n] + dt2, u[n] + dt2 * k1, ) 
	 k3 = f(t[n] + dt2, u[n] + dt2 * k2, ) 
	 k4 = f(t[n] + dt, u[n] + dt * k3, ) 
	 return u[n] + (dt / 6.0) * (k1 + 2.0 * k2 + 2.0 * k3 + k4)
```

Gjør etterpå: oppgave 11 og 12 fra 2022

```Python
def chebychev(n,x):
	if n==0:
		return 1
	t=np.zeros(n+1)
	t[0]=1
	t[1]=x
	for i in range(2,n+1):
		t[i]=2x*t[i-1]-t[i-2]
	return t[-1]
	
# eller med rekursjon
def chebychevrec(x,n):
	if n=0:
		return 1
	elif n=1:
		return x
	else
		return 2*x*chebychevrec(n-1) - chebychevrec(n-2)
	

```
12. koeffisienter
```Python
def chebychevcoef(n):
	B=np.zeros((n+1,n+1))
	B[0,0]=1
	if n>0:
		B[1,1]=1
	for i in range(2,n+1):
		B[i,0]=-B[i-2,0]
		for k in range(1,n+1):
			B[i,k]=2*B[i-1,k-1]-B[i-2,k]
	return B
```

13. representere polynoms om klasse:
```Python

def chebychevcoef(n):
	B=np.zeros((n+1,n+1))
	B[0,0]=1
	if n>0:
		B[1,1]=1
	for i in range(2,n+1):
		B[i,0]=-B[i-2,0]
		for k in range(1,n+1):
			B[i,k]=2*B[i-1,k-1]-B[i-2,k]
	return B[-1]
class Chebychev:
	def __init__(self,n):
		self.n=n
		self.rad=chebychevcoef(n)	
		
	def __call__(self,x):
		res=0
		for koef in len(self.rad):
			res+=self.rad[koef]*x**koef
		return res
	def __str__(self):
		output=f"T({n})= "
		
		for koef in range(len(rad)-1,-1,-1):
			if koef=len(rad)-1:
				output+=f"{B[0]}*x^^{koef}"
			else:
				if koef<0:
					output+=f" {B[0]}*x^^{koef}"
				if koef>0:
					output+=f" +{B[0]}*x^^{koef}"
		return output
		
	def __call__(self,x):
		```Python
def chebychev(n,x):
	if n==0:
		return 1
	t=np.zeros(n+1)
	t[0]=1
	t[1]=x
	for i in range(2,n+1):
		t[i]=2x*t[i-1]-t[i-2]
	return t[-1]
	
		
	
```
14. Differenslikninger
```Python
def bogdanov(N,k,x0,y0):
	x=[x0]
	y=[y0]
	for i in range(1,N+1):
		y.append(y[i-1]+k*x[i-1](x[i-1]-1))
		x.append(x[i-1]+y[i])
	return(x,y)
	
#b 
def convergence(x,eps):
	if abs(x[-1]-x[-2])>eps:
		return True
	else:
		return False
		
#c
x,y=bogdanov(100000, 3,3,4)
if convergence(x,1e-10)=True:
	print("Det kan se ut til at rekken konvergerer")
else:
	print("Det ser ikke ut til at rekken konvergerer")
	

#D 
def findCycle(x,kmax):
	for n in range(kmax+1):
		if isCycle(x,n):
			return n
	return 0	

def findCycle(x,kmax):
	x=x[:kmax] #antar at syklen starter ved første x-verdi, slik definert i oppgaven.
	for i in range(1,kmax):
		if kmax%i==0:
			for j in range(1,i):
				t=True
				if x[0:i]!=x[(j)*i:(j+1)*i]:
					t=False
					break
				if t:
					return i
					
	return 0


# mulig å ha en raskere løsning	?
```


Oppgave 8
```Python
def inv_tanh(x,n):
	result=0
	for n in range(1,n+1,2):
		result+=x**n*(1/n)

def test_inv_tanh():
	x1,x2,x3=-0.7,0,0.6
	n=50
	assert abs(inv_tanh(x1,n)-math.atanh(x1))>1e-10
	assert abs(inv_tanh(x2,n)-math.atanh(x2))>1e-10
	assert abs(inv_tanh(x3,n)-math.atanh(x3))>1e-10
```

9 To for løkker




# 2024 slutteksamen oppgaver
1. c: 3 4 0
2. d
3. a
4.  1: no output 2: Feil A 3: Feil B 4: FEIL C 5: no output (listeslicing gjelder frem til indeks 3???) 6: Feil B (typerror fordi ikke konv. til tall)
5. Ball formula, v0 = 5
6. ```
   from math import factorial
   def exp_approx(x,n):
	   return(sum[(x**k)/(factorial(k)) for k in range(n+1)])
	   
	   
	def exp_approx_better(x,n)
		sum=1 #første ledd
		fact=1
		xk=1
		for k in range(1,n+1):	
			xk*=x
			fact*=k
			sum+=(xk)/fact
		return sum
		
	def test_exp_approx():
		taylor=exp_approx(10,1)
		assert (taylor-math.exp(1))<10e-4
		
		
   ```


Og med det switcher vi til 2021
n0k10n2k11n4k12n6k13n8k14n10k15n12k16n14k17n16k18n18k19n20k19

1. 20
slicing inklujderer ikke begge endepunker vel. gir ny liste, ikke bare verdi? 
		```
		1. a:0,b:[-1], c: [-.1] d: [1] hæ e: [1] f: [[1]], g:0   ```

	3. a 
	4. 10
	5. rekkefølge wraaa. gir da (True or False) and True som gir True?. 2 True and ((not False)or True) som gir True. 3. True 4. not false må da gi true, så bare False lagres i listen? Så False? 5. True
	6. largest value: antar dette betyr største verdi, altså høyeste tall, ikke største absoluttverdi... A: funker ikke B: funker C: funker D: vil ikke gi største verdfi, bare den siste som er større enn den forrige. funker ikke (alltid). E: funker F: funker G: hva betyr dette?  s= f"y=max({x})"  exec(s) I guess ja dette vil fungere? 
	7. a: no output b: feil A c: feil b d: feil C e: no output (range frem til, ikke til og med)
	8. def midpoint(f,x0,dx=1e-4):
		return(((f(x0+dx)-f(x0-dx))/2dx)
		import numpy as np
		y = midpoint(lambda x: np.sin(x),np.pi/4)
		## Eller 
		def f(x):
			return np.sin(x)
		y = midpoint(f,(np.pi)/4)
	9. def arcsin_approx(x,N):
		sum=0
		for n in range(N): 
			sum+=((factorial(2*n))/(2**2n)(factorial(n))**2)*((x**(2n+1))/2n+1)
			return(sum)
	x=0
	print("N          approx          error")
	for n in range(1,21):
		print(f"{n}{arcsin_approx(x,n):20.3f} {abs((asin(x)-arcsin_approx(x,n)):20.3f}"}) #+formatering da
		
	10.
		class RandomGenerator():
			def __init__(self,seed,m,a,b):
				self.seed=seed
				self.m=m
				self.a=a
				self.b=b
			def __call__(self,n):
				res=[]
				x=self.seed
				for i in range(n):
					x=(a*x + b)%m
					res.append(x/(m-1))
				return res
			def __str__(self):
				return f"{self.seed},{self.m},{self.a}, {self.b}"
		
		rand = RandomGenerator
		(seed=0.01, m=2**16+1, a=75, b=74) x = rand(50)
	11
	def read_DNA(filename):
		with open (filename) as fil:
			st=""
			for line in fil:
				try:
					line.remove(" ") #funker dette?
					st+=st(line[1::])
				except Exception: #er det lov? except blank?
						parts=line.split(" ") #Vil denne fjerne triple mellomrom?line.split() gjør, men ikkedenne.  
							for part in parts:
								try:
									part=int(part)
								except ValueError:
									if not(part==" " or part=="  "): 
										st+=part
			return st
	def find_CG(dna):
		pos=[i for i in range(len(dna)-1) if dna[i]=="C" and dna[i+1]=="G"]
	def test_find_CG():
		dna1="TATACG"
		dna2="CGCGCG"
		e1=[4]
		e2=[0,2,4]
		assert (find_CG(dna1)==e1)
		assert(find_CG(dna2)==e2)

	def longest_CG_repitition(dna):
		ma=0
		count=0
		pos=find_CG(dna)
		for i in range(len(pos)-1)
			if pos[i]+2==pos[i+1]:
				count+=1
			else:
				ma=max(ma,count)
				count=0
		return max(count,ma)
	12.
	def secant(f,x0,x1,N):
		x=np.zeros(N)
		fx=np.zeros(N)
		x[0],x[1]=x0,x1
		fx[0],fx[1]=f(x0),f(x1)
		for n in range(2,N+1):
			x[n]=(f(x[n-1])*(x[n-2]) - f(x[n-2])*(x[n-1]))/(f(x[n-1])-f(x[n-2]))
			f[n]=f(x[n])
		return x[-1] #funker dette for arrays?
	def secant_tol(f,x0,x1,eps,Nmax):
		x=np.zeros(N)
		fx=np.zeros(N)
		x[0],x[1]=x0,x1
		fx[0],fx[1]=f(x0),f(x1)
		n=2
		while n<=Nmax and f(n-1)>eps:
			x[n]=(f(x[n-1])*(x[n-2]) - f(x[n-2])*(x[n-1]))/(f(x[n-1])-f(x[n-2]))
			f[n]=f(x[n])
		return x[n]
	13.
	def func(u,t):
		x,y,z=u[0],u[1],u[2]
			dx=
	def Lorenz(x0=0,y0=2,z0=0,a=4,b=16,c=0.5,T=100,N=500): #legger inn initalverdiene for b) håper det er greit. 
		delta=T/(N-1) #eller t[1]-t[0], skal gi samme
		t=np.linspace(T,N)
		model=RungeKutta4(lambda u: [a*(u[1]-u[0]),b*u[0]-u[1]-u[0]*u[2],u[0]*u[1]-c*u[2]])
		model.set_initial_condition([x0,y0,z0]):
		u, t = model.solve(t)
		x,y,z=u[:0],u[:1],u[:3]
		return (t,x,y,z)

	def plot()
		t,x,y,z=Lorenz()
		import matplotlip.pyplot as plt
		plt.figure(1)
		plt.plot(t,x,color="purple", label="x(t)")
		plt.plot(t,y,color="pink", label="y(t)")
		plt.plot(t,z,color="lilac", label="z(t)") #håper fargene er godkjent
		plt.legend()
		plt.show()

	#C DENNE ER KUL!
			plt.figure(1)
			xver=[]
			# x0values=np.linspace(100,0,0.01) #100 verdier, begynn på 0, hopp med 0.1 feil syntaks? ja
			x0values=np.linspace(0.01,100) #til 0.01, 100 verdier?
			for n in tvalues: #gir dette hundre verdier?? kunne også brukt noe random numbers
				t,x,y,z=Lorenz(x0=n, N=500)
				xver.append(x)
				plt.plot(tvalues,x)
			plt.show()
				
				
14
```Python
class Game:
	def __init__(self):
		with open "start.txt" as fil:
			lines=fil.readlines()
			N=int(lines[0])
			self.board=np.zeros((self.N,self.N),"int") #trengs ikke for N er allerede int?
			for i in range(1,N+1): #resterende linjer
				#typ, row, col = lines[i].split(",") #gir liste går det fint?
				# eller line=lines[i].split(",")
				#typ=int(line[0])
				line=lines[i].split(",")
				self.board[int(line[1]),int(line[2])]=int(line[0])
				
	def insideBoard(self,itr):
		for it in itr: 	
			if not(it <= self.N and it >= 0):
				return False
		return True
	
	def checkPieces(self,typ,row0,col0,row1,col1):	
		if (self.board[row0,col0]==typ) and (self.board[row1,col1]==0):##vil denne gi errors dersom man prøver å indeksere utenfor self.board?
				return True
		return False
				
			
	def move1(self,row0,col0,row1,col1):
		if insideBoard(row0) and insideboard(row1) and insideboard(col0) and insideboard(col1):
			if checkPieces(1,row0,col0,row1,col1):
				if (abs(row0-row1)+abs(col0-col1))<=1:
					self.board[row0,col0]=0
					self.board[row1,col1]=1
				
	def move2(self,row0,col0,row1,col1):
		if insideBoard(row0) and insideboard(row1) and insideboard(col0) and insideboard(col1):
			if checkPieces(2,row0,col0,row1,col1):
				if (abs(row0-row1)==2) and (abs(col0-col1)==1) or ((abs(col0-col1)==2) and abs(row0-row1)==1):
					self.board[row0,col0]=0
					self.board[row1,col1]=2
```

15. v
```Python
def Bspline0(t,p,x):
	if t<x[p] or t>x[p+1]:
		return 0
	elif x[p]<t and t<x[p+1]:
		return(1/(x[p+1]-x[p]))
	else: #gitt antagelser i oppgaven
		return (1/(2*(x[p+1]-x[p])))
		
		
	def Bspline(t,k,p,x):
		if k==0:
			return(Bspline0(t,p,x))
		else:
			xp=x[p]
			xpk1=x[p+k+1]
			prevp=Bspline(t,k-1,p,x)
			prevp1=Bspline(t,k-1,p+1,x)
			return ((t-xp)*prev+(xpk1-t)*prevp1)/(xpk1-xp)
			
			
			
			
			
			
			
			
			
	## oppgage 11 2025 slutteksamen
	def read_city_file(filename):
		landdict={}
		
		with open(filename) as fil:
			for line in fil:
				city,country,population=line.split(;)
				if country in landdict:
					landdict[country][city]=population
				else:
					x={city:population}
					landdict[country]=x
		return landdict
	def write_city_file(country_dict,filename):
		with open (filename,"w") as fil:
			for country, cities in countrydict.items():
				for city, population in cities.items():
					fil.write(f"{city};{country};{population}\n")
					
	def filter_cities(country_dict, min_pop):
		nydict={}
		 for country, cities in countrydict.items():
				for city, population in cities.items():
					if population<min_pop:
						if country in nydict:
							landdict[country][city]=population
						else:
							x={city:population}
							nydict[country]=x
		return nydict
``



