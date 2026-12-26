---
titulo: "Convergencia puntual y convergencia uniforme"
curso: "Sucesiones y series"
posicion: "Capítulo 07 de 10"
url: https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Convergencia puntual y convergencia uniforme

*Hasta aquí cada término de una sucesión era un número. Desde ahora es una función entera, y aparece una sorpresa: las funciones xⁿ son continuas, se acercan en cada punto a un límite, y ese límite tiene un salto. Este capítulo separa las dos maneras de converger, la puntual y la uniforme, da tres herramientas para reconocer la buena (el supremo de la distancia, el criterio de Cauchy uniforme y el criterio M de Weierstrass) y demuestra con el argumento del ε/3 que el límite uniforme de funciones continuas es continuo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Sucesiones de funciones y convergencia puntual

Una calculadora que te da $e^{0{,}3}$ no guarda la función exponencial: suma los primeros términos de $1+x+\tfrac{x^2}{2!}+\dots$ y se detiene. Cada vez que agrega un término obtiene una función nueva, un polinomio, y espera que esos polinomios se parezcan cada vez más a $e^x$. El hilo del curso (calcular $e$, $\pi$, $\sqrt2$ y $\ln2$ con procesos que no terminan) pasa ahora por esta pregunta: ¿qué quiere decir que una sucesión de **funciones** se acerque a otra función?

> **Imagínalo así.** Piensa en una foto que se descarga por partes. Cada versión intermedia es una imagen completa, un poco borrosa, y la siguiente es más nítida. Puedes preguntar dos cosas distintas: si **cada píxel**, mirado por separado, termina en su color correcto, o si **la imagen entera** queda nítida a la vez, sin una esquina que siga borrosa cuando el resto ya está lista. La primera es la convergencia puntual; la segunda, la uniforme.

**Definición 7.1** (sucesión de funciones). Una **sucesión de funciones** (*sequence of functions*) en un conjunto $A\subseteq\mathbb{R}$ es una lista $f_1,f_2,f_3,\dots$ de funciones $f_n:A\to\mathbb{R}$. Se escribe $(f_n)_{n\ge1}$ o $(f_n)$.

Si fijas un punto $x\in A$, los valores $f_1(x),f_2(x),f_3(x),\dots$ forman una sucesión de números, y para esas ya tienes todo lo de los capítulos 1 a 3. La primera idea de convergencia es pedir que cada una de esas sucesiones numéricas converja.

**Definición 7.2** (convergencia puntual). La sucesión $(f_n)$ **converge puntualmente** (*converges pointwise*) a $f:A\to\mathbb{R}$ si para cada $x\in A$

$$
\lim_{n\to\infty}f_n(x)=f(x).\tag{7.1}
$$

Se escribe $f_n\to f$ en $A$. Con la definición ε-N del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html): para cada $x\in A$ y cada $\varepsilon>0$ existe $N$ tal que $|f_n(x)-f(x)|<\varepsilon$ para todo $n\ge N$.

El límite puntual, si existe, es único, porque el límite de cada sucesión numérica lo es. Para encontrarlo se trata a $x$ como una constante y se calcula un límite de sucesiones.

**Ejemplo 7.3** (tres límites puntuales). (a) $f_n(x)=\dfrac{x}{n}$ en $\mathbb{R}$: para cada $x$ fijo, $x/n\to0$. El límite puntual es la función $f=0$.

(b) $f_n(x)=\left(1+\dfrac{x}{n}\right)^n$ en $\mathbb{R}$: el [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) probó que $(1+1/n)^n\to e$, y el mismo argumento da $(1+x/n)^n\to e^x$ para cada $x$. El límite puntual es la exponencial.

(c) $f_n(x)=x^n$ en $[0,1]$: si $0\le x<1$, $x^n\to0$ (es una sucesión geométrica de razón menor que 1); si $x=1$, $1^n=1$. El límite puntual es la función que vale $0$ en $[0,1)$ y $1$ en $x=1$.

En (a) pasa algo que conviene notar ya. Para que $|x/n|<0{,}01$ hace falta $n>100|x|$: el $N$ depende del punto, y crece sin cota cuando $|x|$ crece. Ningún $N$ sirve a la vez para todo $\mathbb{R}$. La definición puntual lo permite, porque el $N$ se elige **después** de fijar $x$. Esa libertad es la que el resto del capítulo va a quitar.

## xⁿ en [0, 1]: funciones continuas con límite discontinuo

El ejemplo (c) merece una sección propia, porque es el que obligó a los matemáticos del siglo XIX a revisar sus demostraciones. Cada $x^n$ es un polinomio: continuo, derivable, todo lo bueno que puede ser una función. Y el límite tiene un salto en $x=1$.

*Diagrama: **Funciones continuas cuyo límite tiene un salto.** A la izquierda, $x^n$ en $[0,1]$ para $n=1,2,4,8,16$ y $32$: todas pasan por $(0,0)$ y $(1,1)$, y al crecer $n$ se aplastan contra el eje salvo en una franja cada vez más angosta junto a $x=1$, donde suben casi en vertical. A la derecha, el límite puntual: $0$ en $[0,1)$ y $1$ en $x=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-diagrama-1))

¿Por qué ocurre? Mira el $N$ que hace falta en cada punto. Para que $x^n<\varepsilon$ con $0<x<1$ basta $n>\ln\varepsilon/\ln x$ (los dos logaritmos son negativos). Con $\varepsilon=0{,}01$:

- en $x=0{,}5$ alcanza $N=7$;
- en $x=0{,}9$ hace falta $N=44$;
- en $x=0{,}99$, $N=459$;
- en $x=0{,}999$, $N=4603$.

*Diagrama: **El $N$ depende del punto.** Para $\varepsilon=0{,}01$, el primer $n$ con $x^n<\varepsilon$ en cuatro puntos de $[0,1)$, en escala logarítmica. Cada paso hacia $1$ multiplica el $N$ por diez, más o menos: la fórmula $N(x)=\lceil\ln\varepsilon/\ln x\rceil$ crece sin cota cuando $x\to1$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-diagrama-2))

En cada punto la sucesión converge, pero los puntos cercanos a $1$ llegan cada vez más tarde, y no hay un momento en que **todos** hayan llegado. Esa falta de sincronía es la que deja aparecer el salto: para cada $n$ fijo, la función $x^n$ todavía tiene que subir de casi $0$ a $1$ en un tramo muy corto, y esa subida se vuelve vertical en el límite.

La misma lista da la otra cara. Si te quedas lejos de $1$, por ejemplo en $[0;\,0{,}9]$, el peor punto es $x=0{,}9$, y desde $n=44$ **todos** los puntos del intervalo cumplen $x^n<0{,}01$. Lo que falla en $[0,1)$ funciona en $[0;\,0{,}9]$, y la diferencia está en si existe un peor punto que acote a los demás.

**Observación 7.4**. La convergencia puntual tampoco respeta integrales ni derivadas. El [cap. 8](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html) muestra funciones con $f_n\to0$ en cada punto cuya integral se queda cerca de $\tfrac12$, y funciones que convergen a una derivable cuyas derivadas no convergen a nada. Lo que se pierde con la continuidad se pierde también allí.

## Convergencia uniforme: la banda de ancho ε

La idea que falta es pedir un solo $N$ para todos los puntos. En la definición puntual el orden es «para cada $x$, para cada $\varepsilon$, existe $N$»; basta mover el $x$ al final.

**Definición 7.5** (convergencia uniforme). La sucesión $(f_n)$ **converge uniformemente** (*converges uniformly*) a $f$ en $A$ si para cada $\varepsilon>0$ existe $N$ tal que

$$
|f_n(x)-f(x)|<\varepsilon\qquad\text{para todo }n\ge N\text{ y todo }x\in A.\tag{7.2}
$$

Se escribe $f_n\rightrightarrows f$ en $A$.

Gráficamente, $|f_n(x)-f(x)|<\varepsilon$ para todo $x$ dice que la gráfica de $f_n$ entera queda dentro de la **banda** de ancho $\varepsilon$ alrededor de la gráfica de $f$: entre $f-\varepsilon$ y $f+\varepsilon$. La convergencia uniforme pide que, para cualquier banda, desde algún $n$ en adelante todas las gráficas quepan completas en ella. La puntual solo pide que cada recta vertical, por separado, termine dentro.

*Diagrama: **Puntual contra uniforme.** La tabla compara las dos definiciones: el orden de los cuantificadores, de qué depende el $N$, la fórmula con el supremo, cómo se ve en la gráfica, qué pasa con $x^n$ en $[0,1)$ y en $[0;\,0{,}9]$ y si se conserva la continuidad.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-diagrama-5))

Para medir si una gráfica cabe en la banda basta mirar su peor punto. Si $g:A\to\mathbb{R}$ es acotada, su **norma del supremo** (*supremum norm*, también norma uniforme) es

$$
\|g\|_\infty=\sup_{x\in A}|g(x)|.\tag{7.3}
$$

**Proposición 7.6** (la convergencia uniforme con el supremo). $f_n\rightrightarrows f$ en $A$ si y solo si $M_n=\|f_n-f\|_\infty=\sup_{x\in A}|f_n(x)-f(x)|$ tiende a $0$.

**Demostración · [Proposición 7.6](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-sup).** Si $f_n\rightrightarrows f$ y $\varepsilon>0$, hay $N$ con $|f_n(x)-f(x)|<\varepsilon$ para todo $x$ y todo $n\ge N$; el supremo de esos números es $\le\varepsilon$, así que $M_n\le\varepsilon$ para $n\ge N$ y $M_n\to0$. Recíprocamente, si $M_n\to0$, dado $\varepsilon$ hay $N$ con $M_n<\varepsilon$ para $n\ge N$, y $|f_n(x)-f(x)|\le M_n<\varepsilon$ para todo $x$.

∎

Así, decidir la convergencia uniforme se reduce a dos pasos: calcular el límite puntual $f$ y estudiar la sucesión **numérica** $M_n$. Cuando $f_n-f$ es derivable, $M_n$ sale de buscar el máximo con la derivada, como en el [capítulo 6 de Cálculo](https://aaramirez.github.io/mate-calculo/06-graficar-y-optimizar.html). Como $|f_n(x)-f(x)|\le M_n$ en cada punto, la convergencia uniforme implica la puntual con el mismo límite.

**Ejemplo 7.7** (x/(1 + nx²) cabe en la banda). Sea $f_n(x)=\dfrac{x}{1+nx^2}$ en $[0,\infty)$. Para cada $x$, $f_n(x)\to0$. Para el supremo, $f_n'(x)=\dfrac{1-nx^2}{(1+nx^2)^2}$, que se anula en $x=1/\sqrt n$, y ahí $f_n$ alcanza su máximo:

$$
M_n=f_n\!\left(\tfrac{1}{\sqrt n}\right)=\frac{1}{2\sqrt n}\to0 .
$$

La convergencia es uniforme en todo $[0,\infty)$. Para una banda de ancho $\varepsilon=0{,}1$ basta $1/(2\sqrt n)\le0{,}1$, es decir, $n\ge25$.

*Diagrama: **La banda de ancho $\varepsilon=0{,}1$.** Las curvas $x/(1+nx^2)$ para $n=1$, $4$ y $25$, con su máximo marcado. Las dos primeras se salen de la franja verde; la de $n=25$ la toca justo en $x=0{,}2$. Desde ahí, todas caben enteras.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-diagrama-3))

**Ejemplo 7.8** (la joroba que se corre). Sea $g_n(x)=\dfrac{nx}{1+n^2x^2}$ en $[0,1]$. Para $x=0$, $g_n(0)=0$; para $x>0$, $g_n(x)\le\dfrac{nx}{n^2x^2}=\dfrac{1}{nx}\to0$. El límite puntual es $0$. Pero con $t=nx$, $g_n(x)=\dfrac{t}{1+t^2}$, que vale $\tfrac12$ en $t=1$, o sea en $x=1/n$. Entonces $M_n=\tfrac12$ para todo $n$, y la convergencia **no** es uniforme.

En $[a,1]$ con $a>0$ sí lo es: para $n>1/a$ el máximo de $g_n$ en ese intervalo está en $x=a$ (la joroba ya pasó a su izquierda), y $M_n=\dfrac{na}{1+n^2a^2}\le\dfrac{1}{na}\to0$.

*Diagrama: **La joroba que se corre hacia el 0.** $nx/(1+n^2x^2)$ para $n=2$, $5$, $20$ y $100$: siempre la misma altura, $\tfrac12$, en $x=1/n$. Cada vertical termina dentro de la franja verde (en $x=0{,}8$ los valores bajan hacia $0$), pero ninguna curva cabe entera.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-diagrama-4))

Este ejemplo muestra que el límite puede ser continuo, incluso la función $0$, sin que la convergencia sea uniforme. La continuidad del límite no basta para concluir nada; lo que sí se puede concluir en un sentido lo dice la última sección.

> **Laboratorio interactivo: Mueve n en xⁿ y en x/(1 + nx²) y mira si la gráfica cabe entera en la banda de ancho ε alrededor del límite**
>
> Elige la sucesión y mueve $n$ y $\varepsilon$. La franja verde es la banda alrededor del límite puntual; los tramos de la gráfica de $f_n$ que se salen se pintan de rosa. La lectura da el supremo $M_n=\|f_n-f\|_\infty$, dónde se alcanza y el primer $n$ desde el cual la gráfica entera cabe en la banda, si existe. Prueba $x^n$ en $[0,1)$ y en $[0;\,0{,}9]$ con el mismo $\varepsilon$.
>
> La banda es la misma para todos los x. La convergencia es uniforme si, para cualquier ε, desde algún n la curva entera queda adentro.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-lab-1

> **Laboratorio interactivo: Las funciones que se escapan: elige ε y mira en qué punto la convergencia deja de ser uniforme**
>
> Elige $\varepsilon$ y una sucesión. Para cada $n$ el laboratorio pinta en rosa la **zona de escape**: los $x$ donde todavía $|f_n(x)-f(x)|\ge\varepsilon$. Mueve $n$ o pulsa «Animar» y mira hacia dónde se corre esa zona. La gráfica de abajo la traza contra $n$: si se vacía desde algún $n$, ese es el $N$ uniforme; si se encoge hacia un borde del dominio sin desaparecer, ningún $N$ sirve para todos los $x$.
>
> Abajo cada fila es un n: el segmento rosa es su zona de escape. Mira si las filas se vacían o si se pegan a un borde.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-lab-2

### Práctica (en la terminal): El supremo de la distancia, calculado en una malla

Vas a calcular con NumPy $\sup|f_n(x)-f(x)|$ sobre un millón de puntos para las tres sucesiones de este capítulo, y a ver cuál tiende a cero. Trabaja en la carpeta `sucesiones` del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), con el entorno activado:

```
# Windows
cd $HOME\sucesiones
.venv\Scripts\activate

# macOS y Linux
cd ~/sucesiones
source .venv/bin/activate
```

1. Guarda este programa como `supremos.py`.

```
"""El supremo de |f_n(x) - f(x)| sobre una malla fina, para tres sucesiones de funciones.

Uso: python supremos.py   (guarda supremos.png)
"""
import matplotlib
matplotlib.use("Agg")  # guarda un archivo, sin abrir ventana
import matplotlib.pyplot as plt
import numpy as np

x01 = np.linspace(0, 1, 1_000_001)[:-1]   # [0, 1) sin el 1
x0inf = np.linspace(0, 50, 1_000_001)     # [0, 50] como muestra de [0, infinito)

casos = {
    "x^n en [0, 1)": (lambda x, n: x**n, x01),
    "x/(1 + n x^2) en [0, 50]": (lambda x, n: x / (1 + n * x**2), x0inf),
    "n x/(1 + n^2 x^2) en [0, 1)": (lambda x, n: n * x / (1 + (n * x) ** 2), x01),
}
ns = [1, 10, 100, 1000, 10_000, 100_000]

print("n".rjust(8), *[nombre.rjust(28) for nombre in casos])
tabla = {nombre: [] for nombre in casos}
for n in ns:
    fila = []
    for nombre, (f, x) in casos.items():
        sup = np.max(np.abs(f(x, n) - 0.0))   # el límite puntual es 0 en los tres casos
        tabla[nombre].append(sup)
        fila.append(f"{sup:28.6f}")
    print(f"{n:8d}", *fila)

fig, eje = plt.subplots(figsize=(7, 4))
for nombre, sups in tabla.items():
    eje.loglog(ns, sups, "o-", label=nombre)
eje.set_xlabel("n")
eje.set_ylabel("sup |f_n(x) - f(x)| en la malla")
eje.legend()
eje.grid(True, which="both", alpha=0.3)
fig.tight_layout()
fig.savefig("supremos.png", dpi=120)
print("listo: supremos.png")
```

2. Córrelo y abre `supremos.png`:

```
# Windows
python supremos.py

# macOS y Linux
python3 supremos.py
```

En esta máquina, la salida fue:

```
       n                x^n en [0, 1)     x/(1 + n x^2) en [0, 50]  n x/(1 + n^2 x^2) en [0, 1)
       1                     0.999999                     0.500000                     0.500000
      10                     0.999990                     0.158114                     0.500000
     100                     0.999900                     0.050000                     0.500000
    1000                     0.999000                     0.015811                     0.500000
   10000                     0.990050                     0.005000                     0.500000
  100000                     0.904837                     0.001581                     0.500000
```

**Qué observar:** la columna del medio es exactamente $1/(2\sqrt n)$ y baja a cero: convergencia uniforme. La de la derecha se queda en $0{,}5$, la altura de la joroba. La de $x^n$ parece bajar al final, pero es un engaño de la malla: su último punto es $1-10^{-6}$, y $(1-10^{-6})^{100000}\approx e^{-0{,}1}=0{,}9048$. El supremo verdadero en $[0,1)$ es $1$ para todo $n$. Una malla da una cota **inferior** del supremo, nunca una prueba de que tiende a cero; la prueba sale de la cuenta con la derivada.

## El criterio de Cauchy uniforme

Para usar la [Proposición 7.6](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-sup) hay que conocer el límite $f$. Muchas veces no se conoce: es justamente la función que se quiere definir, como $e^x$ a partir de sus polinomios o la suma de una serie que no tiene fórmula cerrada. El [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html) resolvió el mismo problema para números: una sucesión real converge si y solo si es de Cauchy, y eso se comprueba sin saber el límite. La versión para funciones pide lo mismo, pero con un $N$ que sirva en todos los puntos.

**Definición 7.9** (sucesión uniformemente de Cauchy). $(f_n)$ es **uniformemente de Cauchy** (*uniformly Cauchy*) en $A$ si para cada $\varepsilon>0$ existe $N$ tal que $|f_n(x)-f_m(x)|<\varepsilon$ para todo $n,m\ge N$ y todo $x\in A$; es decir, si $\|f_n-f_m\|_\infty<\varepsilon$ para $n,m\ge N$.

**Teorema 7.10** (criterio de Cauchy uniforme). $(f_n)$ converge uniformemente en $A$ a alguna función si y solo si es uniformemente de Cauchy en $A$.

La idea: la ida es la desigualdad triangular. Para la vuelta, cada sucesión numérica $(f_n(x))$ es de Cauchy y converge por el [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html); eso define $f$. Después se deja correr $m$ hasta el infinito en la desigualdad de Cauchy, y el mismo $N$ queda sirviendo para el límite.

**Demostración · [Teorema 7.10](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-cauchy).** ($\Rightarrow$) Si $f_n\rightrightarrows f$ y $\varepsilon>0$, sea $N$ con $|f_n(x)-f(x)|<\varepsilon/2$ para todo $n\ge N$ y todo $x$. Para $n,m\ge N$:

$$
|f_n(x)-f_m(x)|\le|f_n(x)-f(x)|+|f(x)-f_m(x)|<\tfrac{\varepsilon}{2}+\tfrac{\varepsilon}{2}=\varepsilon .
$$

($\Leftarrow$) Supón que $(f_n)$ es uniformemente de Cauchy. Para cada $x\in A$ fijo, la sucesión numérica $(f_n(x))$ es de Cauchy, y en $\mathbb{R}$ eso implica que converge. Llama $f(x)$ a su límite: así queda definida $f:A\to\mathbb{R}$ con $f_n\to f$ puntualmente.

Sea $\varepsilon>0$ y $N$ el de la definición. Fija $n\ge N$ y $x\in A$. Para todo $m\ge N$ vale $|f_n(x)-f_m(x)|<\varepsilon$. Si $m\to\infty$, $f_m(x)\to f(x)$, y como el valor absoluto es continuo y las desigualdades no estrictas pasan al límite,

$$
|f_n(x)-f(x)|\le\varepsilon .
$$

El $N$ no dependió de $x$, así que $\|f_n-f\|_\infty\le\varepsilon$ para todo $n\ge N$. Eso es $f_n\rightrightarrows f$.

∎

**Ejemplo 7.11** (xⁿ no es uniformemente de Cauchy en [0, 1)). Toma $m=2n$. La diferencia $x^n-x^{2n}=x^n(1-x^n)$ vale $\tfrac12\cdot\tfrac12=\tfrac14$ en el punto donde $x^n=\tfrac12$, que está en $[0,1)$. Entonces $\|f_n-f_{2n}\|_\infty\ge\tfrac14$ para todo $n$: la sucesión no es uniformemente de Cauchy y, por el teorema, no converge uniformemente. Esta vez la conclusión salió sin usar el límite.

> **Laboratorio interactivo: Mapa de calor de la distancia máxima entre fₙ y fₘ sobre la cuadrícula (n, m): mira si se apaga en la esquina, el criterio de Cauchy uniforme**
>
> Elige una sucesión. Cada casilla $(n,m)$ de la cuadrícula se colorea según $\|f_n-f_m\|_\infty$, calculada en una malla: oscuro si es grande, claro si es chica. Si la sucesión es uniformemente de Cauchy, la esquina de abajo a la derecha (los $n$ y $m$ grandes) se apaga entera. Toca una casilla para ver la distancia y las dos gráficas, y mueve $\varepsilon$ para marcar las casillas que ya están por debajo.
>
> Toca una casilla del mapa para ver sus dos funciones. Los índices van de 1 a 1000 en escala logarítmica.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-lab-3

**Observación 7.12**. El teorema dice que el conjunto de las funciones acotadas en $A$, con la distancia $d(f,g)=\|f-g\|_\infty$, es **completo** (*complete*): toda sucesión de Cauchy converge dentro del conjunto. Con la [Teorema 7.17](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-continua) de la última sección se ve que lo mismo vale para las funciones continuas en $[a,b]$. Ese espacio, $C[a,b]$, es el ejemplo de partida del [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/temario.html).

## Series de funciones y el criterio M de Weierstrass

Una **serie de funciones** (*series of functions*) $\sum_{k=1}^{\infty}g_k(x)$ es la sucesión de sus sumas parciales $S_n(x)=\sum_{k=1}^{n}g_k(x)$, igual que en el [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html) para números. La serie converge puntual o uniformemente en $A$ si $(S_n)$ lo hace, y su suma es el límite $S(x)$. Son las series de funciones las que dan $e^x$, $\operatorname{sen}x$ y $\ln(1+x)$ en la parte 4 del curso.

Para series el criterio de Cauchy uniforme toma una forma que casi siempre se usa así: $\sum g_k$ converge uniformemente si y solo si para cada $\varepsilon>0$ hay $N$ con

$$
\left|\sum_{k=n+1}^{m}g_k(x)\right|<\varepsilon\qquad\text{para todo }m>n\ge N\text{ y todo }x\in A .
$$

Con $m=n+1$ sale una condición necesaria: $\|g_k\|_\infty\to0$. Por eso $\sum x^k$ no converge uniformemente en $(-1,1)$, aunque converge en cada punto: $\sup_{(-1,1)}|x^k|=1$ para todo $k$.

El criterio más usado compara la serie de funciones con una serie de números positivos que ya se sabe convergente, como el criterio de comparación del [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html), pero con cotas que valen en todos los puntos a la vez.

**Teorema 7.13** (criterio M de Weierstrass). Sea $(g_k)$ una sucesión de funciones en $A$ y $(M_k)$ números con $|g_k(x)|\le M_k$ para todo $x\in A$ y todo $k$. Si $\sum M_k$ converge, entonces $\sum g_k$ converge uniformemente en $A$, y además converge absolutamente en cada punto.

La idea: el tramo $g_{n+1}+\dots+g_m$ queda acotado, en cada punto, por el tramo $M_{n+1}+\dots+M_m$ de una serie convergente de números, que es chico sin importar el $x$.

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-m).** Sea $\varepsilon>0$. Como $\sum M_k$ converge, cumple el criterio de Cauchy para series del [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html): existe $N$ con $\sum_{k=n+1}^{m}M_k<\varepsilon$ para todo $m>n\ge N$. Entonces, para todo $x\in A$,

$$
|S_m(x)-S_n(x)|=\left|\sum_{k=n+1}^{m}g_k(x)\right|\le\sum_{k=n+1}^{m}|g_k(x)|\le\sum_{k=n+1}^{m}M_k<\varepsilon .
$$

Las sumas parciales son uniformemente de Cauchy, y por el [Teorema 7.10](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-cauchy) convergen uniformemente. La desigualdad del medio, con $|g_k(x)|$, prueba también la convergencia absoluta en cada $x$ (la serie $\sum|g_k(x)|$ tiene sumas parciales acotadas por $\sum M_k$).

∎

Si la suma es $S$ y $R_n=S-S_n$, la demostración da una cota del resto que no depende de $x$: $|R_n(x)|\le\sum_{k>n}M_k$. Es la pregunta del hilo, «cuántos términos para cada decimal», contestada para todos los puntos a la vez.

**Ejemplo 7.14** (Σ sen(kx)/k²). $|\operatorname{sen}(kx)/k^2|\le1/k^2=M_k$ en todo $\mathbb{R}$, y $\sum1/k^2$ converge (es la serie $p$ con $p=2$, del [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html), y suma $\pi^2/6$). La serie converge uniformemente en $\mathbb{R}$. La cota $\sum_{k>n}1/k^2<1/n$ (por comparación con una integral) dice que con $n=2000$ términos el error es menor que $0{,}0005$ en **todos** los $x$: tres decimales garantizados en toda la recta con la misma suma parcial.

*Diagrama: **El criterio M en acción.** A la izquierda, las sumas parciales $S_1$, $S_2$, $S_5$ y $S_{50}$ de $\sum\operatorname{sen}(kx)/k^2$ en $[0,2\pi]$: se asientan sobre una curva límite continua. A la derecha, las cotas $M_k=1/k^2$, que suman $1{,}6449\ldots$; el resto, menor que $1/N$, vale para todo $x$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-diagrama-7))

**Ejemplo 7.15** (la exponencial en [−1, 1]: diez términos, seis decimales). En $[-1,1]$, $\left|\dfrac{x^k}{k!}\right|\le\dfrac{1}{k!}=M_k$, y $\sum1/k!$ converge por el criterio de la razón. La serie $\sum_{k\ge0}x^k/k!$ converge uniformemente en $[-1,1]$, y el resto después de los términos $k=0,\dots,9$ cumple

$$
|R_9(x)|\le\sum_{k\ge10}\frac{1}{k!}=e-\sum_{k=0}^{9}\frac{1}{k!}=3{,}03\cdot10^{-7}<0{,}5\cdot10^{-6} .
$$

Diez términos dan seis decimales de $e^x$ para todo $x\in[-1,1]$ a la vez; en $x=1$ es el cálculo de $e$ que hace el [cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html). En $[-r,r]$, con cualquier $r$, funciona igual con $M_k=r^k/k!$.

**Ejemplo 7.16** (la geométrica en [−r, r]). Si $0<r<1$, $|x^k|\le r^k$ en $[-r,r]$ y $\sum r^k$ converge: $\sum x^k$ converge uniformemente a $\dfrac{1}{1-x}$ en $[-r,r]$. En $(-1,1)$ no lo hace, como se vio arriba. Este patrón, uniforme en cada intervalo cerrado más chico pero no en el intervalo abierto entero, es el de todas las series de potencias, y el [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) lo convierte en teorema.

El criterio M es suficiente, no necesario. La serie $\sum_{k\ge1}(-1)^{k+1}x^k/k$ en $[0,1]$ tiene $\sup|g_k|=1/k$, cuya suma diverge, y aun así converge uniformemente: es alternada, y la cota de Leibniz del [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html) da $|R_n(x)|\le\dfrac{x^{n+1}}{n+1}\le\dfrac{1}{n+1}$ para todo $x\in[0,1]$. Esa uniformidad hasta $x=1$ es la que usa el [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) para el teorema de Abel y la suma $\ln2$.

> **Laboratorio interactivo: Criterio M de Weierstrass: coloca las cotas Mₙ sobre los términos de una serie de funciones y mira si Σ Mₙ converge**
>
> Elige una serie y, si tiene, el intervalo. Arriba, $|g_k(x)|$ para el término $k$ que elijas y su cota $M_k$, la línea horizontal que debe quedar por encima en todo el intervalo; la lectura avisa si la cota es válida. Abajo, las sumas parciales de $\sum M_k$: si se estabilizan, el criterio garantiza la convergencia uniforme, y la lectura da la cota del resto, igual para todos los $x$. La serie $\sum\cos(kx)/k$ muestra un caso en que el criterio no decide.
>
> Una cota sirve si queda por encima de |gₖ(x)| en todo el intervalo y para todo k, y si además la serie Σ Mₖ converge. Las dos cosas a la vez.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-lab-4

## El límite uniforme de funciones continuas es continuo, con demostración

Ya se puede contestar la pregunta de la segunda sección. La convergencia uniforme sí conserva la continuidad, y la demostración, llamada **argumento del ε/3** (*ε/3 argument*), es uno de los razonamientos más copiados del análisis.

**Teorema 7.17** (el límite uniforme de continuas es continuo). Si cada $f_n$ es continua en $x_0\in A$ y $f_n\rightrightarrows f$ en $A$, entonces $f$ es continua en $x_0$. En particular, el límite uniforme de funciones continuas en $A$ es continuo en $A$.

La idea: para comparar $f(x)$ con $f(x_0)$ se pasa por una $f_N$ que está cerca de $f$ en todas partes. Hay tres tramos: de $f(x)$ a $f_N(x)$, de $f_N(x)$ a $f_N(x_0)$ y de $f_N(x_0)$ a $f(x_0)$. El primero y el último son chicos por la convergencia uniforme; el del medio, por la continuidad de $f_N$.

**Demostración · [Teorema 7.17](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-continua).** Sea $\varepsilon>0$. Por la convergencia uniforme existe $N$ tal que

$$
|f_N(y)-f(y)|<\frac{\varepsilon}{3}\qquad\text{para todo }y\in A.
$$

Ese $N$ queda fijo. Como $f_N$ es continua en $x_0$, existe $\delta>0$ tal que $|f_N(x)-f_N(x_0)|<\varepsilon/3$ para todo $x\in A$ con $|x-x_0|<\delta$. Para esos $x$, con la desigualdad triangular,

$$
|f(x)-f(x_0)|\le\underbrace{|f(x)-f_N(x)|}_{<\varepsilon/3}+\underbrace{|f_N(x)-f_N(x_0)|}_{<\varepsilon/3}+\underbrace{|f_N(x_0)-f(x_0)|}_{<\varepsilon/3}<\varepsilon .
$$

Esto es la definición de continuidad de $f$ en $x_0$ ([capítulo 3 de Cálculo](https://aaramirez.github.io/mate-calculo/03-continuidad.html)).

∎

¿Dónde se usó que la convergencia es uniforme? En el primer tramo: $x$ es un punto cualquiera cerca de $x_0$, que no se conoce cuando se elige $N$. Con convergencia puntual, el $N$ que sirve en $x$ podría ser otro, y el $\delta$ (que depende de $N$) cambiaría con él: el razonamiento se muerde la cola. Con $x^n$ pasa exactamente eso cerca de $x_0=1$.

*Diagrama: **El ε/3 en un dibujo.** La función límite $f$ (azul) y una $f_N$ (naranja punteada) que nunca se aleja de ella más que $\varepsilon/3$: la franja celeste. En $x_0$ y en un $x$ cercano, los tres tramos verticales ①, ② y ③ que suman menos que $\varepsilon$. A la derecha, de dónde sale cada cota.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-diagrama-8))

**Corolario 7.18** (un salto en el límite delata la convergencia no uniforme). Si las $f_n$ son continuas en $A$, convergen puntualmente a $f$ y $f$ no es continua en algún punto de $A$, la convergencia no es uniforme en $A$.

Es la prueba más corta de que $x^n$ no converge uniformemente en $[0,1]$. Y da un resultado positivo para las series.

**Corolario 7.19** (suma de una serie de continuas). Si las $g_k$ son continuas en $A$ y $\sum g_k$ converge uniformemente (por ejemplo, por el criterio M), su suma es continua en $A$.

Por el [Corolario 7.19](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-cor-serie), $\sum\operatorname{sen}(kx)/k^2$ es continua en todo $\mathbb{R}$. La misma cuenta, con otras cotas, dará en el [cap. 8](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html) una función continua que no tiene derivada en ningún punto.

> **Laboratorio interactivo: Demostración animada del ε/3: tres segmentos que suman menos que ε prueban que el límite uniforme de continuas es continuo**
>
> Avanza paso a paso: (1) se elige $\varepsilon$; (2) se elige $N$ para que $f_N$ quede en la banda de ancho $\varepsilon/3$; (3) la continuidad de $f_N$ da un $\delta$; (4) se mueve $x$ dentro de $(x_0-\delta,x_0+\delta)$ y aparecen los tres tramos, con su largo. Cambia a la sucesión $x^n$ con $x_0=1$ y mira en qué paso se rompe el argumento.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-lab-5

Que el teorema necesite la convergencia uniforme no se vio de inmediato. Augustin-Louis Cauchy publicó en 1821 una demostración de que la suma de una serie convergente de funciones continuas es continua. En 1826 Niels Henrik Abel señaló una excepción: la serie

$$
\operatorname{sen}x-\frac{\operatorname{sen}2x}{2}+\frac{\operatorname{sen}3x}{3}-\dots=\frac{x}{2}\qquad(-\pi<x<\pi),
$$

cuya suma, repetida con período $2\pi$, salta de $\pi/2$ a $-\pi/2$ en cada múltiplo impar de $\pi$. Christoph Gudermann habló en 1838 de una convergencia «de igual grado»; su alumno Karl Weierstrass usó la convergencia uniforme en 1841 en un trabajo sobre series de potencias, que se publicó en 1894; Philipp von Seidel y George Stokes aislaron en 1847, cada uno por su lado, la condición que faltaba. Por el [Corolario 7.18](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-cor-salto), la serie de Abel no puede converger uniformemente cerca de $\pi$.

*Diagrama: **El contraejemplo de Abel.** Las sumas parciales de $\sum(-1)^{k+1}\operatorname{sen}(kx)/k$ con 3 términos (violeta punteada) y con 25 (azul), sobre el límite: el diente de sierra verde, que vale $x/2$ en $(-\pi,\pi)$ y se repite. Cada suma parcial es continua y cruza el salto en vertical; cerca del salto queda un sobresalto que no desaparece al sumar más términos.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-diagrama-9))

*Diagrama: **Cómo se descubrió que hacía falta.** De la afirmación de Cauchy en 1821 a la serie de Abel en 1826, la «convergencia de igual grado» de Gudermann en 1838, el trabajo de Weierstrass de 1841 y las notas de Stokes y Seidel de 1847. En 1872 Weierstrass presentó la función del [cap. 8](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html).* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-diagrama-10))

Hay un recíproco parcial. Si $A=[a,b]$, las $f_n$ son continuas, la sucesión es monótona en cada punto y el límite puntual es continuo, entonces la convergencia es uniforme: es el **teorema de Dini** (*Dini's theorem*), que usa la compacidad de $[a,b]$ y está en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/temario.html). La joroba de la tercera sección no es monótona en $n$, y por eso escapa.

*Diagrama: **Un camino para decidir.** Si la sucesión es una serie, se prueba primero el criterio M. Si no, se calcula el límite puntual; si las $f_n$ son continuas y el límite no, la respuesta es no. Si no, se estudia $M_n=\sup|f_n-f|$. Cuando el límite no se conoce, el criterio de Cauchy uniforme reemplaza al supremo.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#07-diagrama-6))

> **En la práctica.** **El error de una biblioteca matemática es una norma del supremo.** Cuando una biblioteca promete que su `exp` o su `sin` se equivocan como mucho en una unidad del último dígito, habla del peor caso en todo el rango, no de un error promedio: es $\|f_{\text{biblioteca}}-f\|_\infty$ medido en unidades de la máquina. El manual de glibc, la biblioteca de C más usada en Linux, publica una tabla con ese máximo para cada función y cada procesador. Los polinomios que esas bibliotecas evalúan se eligen para que ese máximo sea lo más chico posible (aproximación *minimax*), y la sucesión de aproximaciones cada vez mejores es, en el lenguaje de este capítulo, una sucesión que converge uniformemente. Lo mismo hace la biblioteca Chebfun de MATLAB, que representa cada función por un polinomio con error uniforme cercano a la precisión de la máquina.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Calcula el límite puntual de $f_n(x)=\dfrac{x^n}{1+x^n}$ en $[0,\infty)$. ¿Es uniforme la convergencia?

**Pista.** Separa $0\le x<1$, $x=1$ y $x>1$; en el último caso divide arriba y abajo por $x^n$.

**Solución.** El límite es $0$ en $[0,1)$, $\tfrac12$ en $x=1$ y $1$ en $(1,\infty)$. Las $f_n$ son continuas y el límite no, así que por el [Corolario 7.18](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-cor-salto) la convergencia no es uniforme en $[0,\infty)$.

**Ejercicio 7.2** ★☆☆. Demuestra que $f_n(x)=\dfrac{\operatorname{sen}(nx)}{n}$ converge uniformemente a $0$ en $\mathbb{R}$, y que $f_n(x)=\dfrac{x}{n}$ converge a $0$ puntualmente en $\mathbb{R}$ pero no uniformemente.

**Pista.** Calcula $\|f_n\|_\infty$ en cada caso.

**Solución.** $|\operatorname{sen}(nx)/n|\le1/n$ y el supremo es $1/n\to0$. Para $x/n$, el supremo en $\mathbb{R}$ es $+\infty$ para todo $n$ (con $x=n$ ya vale $1$), así que no tiende a $0$. En cualquier intervalo acotado $[-c,c]$ sí: $\|x/n\|_\infty=c/n$.

**Ejercicio 7.3** ★★☆. Prueba que $\left(1+\dfrac{x}{n}\right)^n\rightrightarrows e^x$ en $[0,1]$ y que el supremo de la diferencia es $e-(1+1/n)^n$. ¿Desde qué $n$ es menor que $0{,}005$?

**Pista.** Deriva $h(x)=e^x-(1+x/n)^n$ y usa que $(1+x/n)^{n-1}\le(1+x/n)^n\le e^x$ para $x\ge0$.

**Solución.** $h'(x)=e^x-(1+x/n)^{n-1}\ge0$, así que $h$ crece en $[0,1]$ y su máximo es $h(1)=e-(1+1/n)^n$, que tiende a $0$ por el [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) (y $h\ge0$ porque $h(0)=0$). Por la cuenta de ese capítulo el error es cerca de $e/(2n)$; numéricamente, $e-(1+1/n)^n<0{,}005$ desde $n=271$. La convergencia a $e$ es lenta en $x=1$ y eso es lo que manda en todo el intervalo.

**Ejercicio 7.4** ★★☆. Estudia la convergencia uniforme de $f_n(x)=\dfrac{x}{n+x}$ en $[0,1]$ y en $[0,\infty)$.

**Pista.** El límite puntual es $0$. La función es creciente en $x$.

**Solución.** Como $f_n$ crece en $x$, en $[0,1]$ el supremo es $f_n(1)=\dfrac{1}{n+1}\to0$: uniforme. En $[0,\infty)$, $f_n(x)\to1$ cuando $x\to\infty$, así que $\|f_n\|_\infty=1$ para todo $n$: no es uniforme.

**Ejercicio 7.5** ★★☆. Prueba que $F(x)=\displaystyle\sum_{k=1}^{\infty}\frac{\cos(kx)}{k^2+x^2}$ está definida y es continua en todo $\mathbb{R}$.

**Pista.** Busca una cota de cada término que no dependa de $x$.

**Solución.** $\left|\dfrac{\cos(kx)}{k^2+x^2}\right|\le\dfrac{1}{k^2}$ y $\sum1/k^2$ converge. Por el criterio M la serie converge uniformemente en $\mathbb{R}$, y como cada término es continuo, $F$ es continua por el [Corolario 7.19](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-cor-serie).

**Ejercicio 7.6** ★★☆. ¿Cuántos términos de $\sum_{k\ge1}x^k/k^2$ garantizan dos decimales en todo $[-1,1]$ a la vez? ¿Es continua la suma en $x=\pm1$?

**Pista.** Usa $M_k=1/k^2$ y la cota $\sum_{k>n}1/k^2<1/n$.

**Solución.** El resto cumple $|R_n(x)|<1/n$ para todo $x\in[-1,1]$; para que sea menor que $0{,}005$ basta $n=200$ (la cota es grosera, pero vale en todos los puntos). La convergencia es uniforme en $[-1,1]$ y la suma es continua también en los extremos.

**Ejercicio 7.7** ★★★. Sea $f_n\rightrightarrows f$ en $A$, con cada $f_n$ acotada. Prueba que $f$ es acotada y que las $f_n$ son **uniformemente acotadas**: existe $C$ con $|f_n(x)|\le C$ para todo $n$ y todo $x$.

**Pista.** Con $\varepsilon=1$, $|f(x)|\le|f_N(x)|+1$. Para las $f_n$ con $n<N$ hay finitas cotas.

**Solución.** Sea $N$ con $|f_n(x)-f(x)|<1$ para $n\ge N$ y todo $x$. Si $|f_N|\le C_N$, entonces $|f(x)|\le C_N+1$, y para $n\ge N$, $|f_n(x)|\le|f(x)|+1\le C_N+2$. Para $n<N$ cada $f_n$ tiene su cota $C_n$. Basta $C=\max(C_1,\dots,C_{N-1},C_N+2)$.

**Ejercicio 7.8** ★★★. (a) Si $f_n\rightrightarrows f$ y $g_n\rightrightarrows g$ en $A$ y todas son acotadas, prueba que $f_ng_n\rightrightarrows fg$. (b) Muestra que sin la acotación falla: $f_n(x)=x+\tfrac1n$ en $\mathbb{R}$ converge uniformemente, pero $f_n^2$ no.

**Pista.** $f_ng_n-fg=f_n(g_n-g)+g(f_n-f)$, y el ejercicio anterior da una cota común de las $f_n$.

**Solución.** (a) Con $C$ cota común de las $f_n$ y $D$ cota de $g$: $|f_ng_n-fg|\le C\|g_n-g\|_\infty+D\|f_n-f\|_\infty\to0$, uniformemente en $x$. (b) $\|f_n-x\|_\infty=1/n\to0$, pero $f_n(x)^2-x^2=\dfrac{2x}{n}+\dfrac{1}{n^2}$, que no está acotado en $\mathbb{R}$ para ningún $n$.

**Ejercicio 7.9** ★★★. Prueba que $\sum_{k\ge1}(-1)^{k+1}x^k/k$ converge uniformemente en $[0,1]$ aunque el criterio M no se puede aplicar, y que no converge uniformemente en $(-1,0]$.

**Pista.** En $[0,1]$ la serie es alternada con términos que decrecen a $0$; usa la cota de Leibniz. En $(-1,0]$, todos los términos tienen el mismo signo: compara la suma con $-\ln(1+x)$ cerca de $-1$.

**Solución.** Para $x\in[0,1]$, $x^k/k$ decrece y tiende a $0$, así que $|R_n(x)|\le x^{n+1}/(n+1)\le1/(n+1)$: uniforme. El criterio M pediría $M_k\ge\sup_{[0,1]}x^k/k=1/k$, y $\sum1/k$ diverge. En $(-1,0]$ la suma es $\ln(1+x)$, no acotada cerca de $-1$, mientras que cada suma parcial es un polinomio acotado en $(-1,0]$; por el [Ejercicio 7.7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html#s07-ejr-7) la convergencia no puede ser uniforme allí.

## Con la IA

### Prompt para la IA: Revisar mi supremo

```
Voy a decidir si una sucesión de funciones converge uniformemente calculando $M_n=\sup|f_n(x)-f(x)|$. No me des la respuesta: revisa si calculé bien el límite puntual, si encontré el máximo correcto (incluidos los extremos del intervalo) y si concluí bien. Empieza con $f_n(x)=nxe^{-nx}$ en $[0,\infty)$ y luego en $[1,\infty)$.
```

### Prompt para la IA: Inventar contraejemplos

```
Propónme cinco afirmaciones sobre convergencia uniforme, algunas verdaderas y otras falsas (por ejemplo, «si el límite es continuo, la convergencia es uniforme»). Para cada una pídeme una demostración o un contraejemplo antes de decirme la respuesta, y corrige mi argumento.
```

## La idea clave

Converger uniformemente es acercarse a la vez en todos los puntos, con la misma tolerancia. La convergencia puntual deja que cada punto llegue a su ritmo, y por eso $x^n$, continuas todas, terminan en una función con un salto. La uniforme pide que la gráfica entera quepa en la banda de ancho $\varepsilon$, y se comprueba con el supremo $\|f_n-f\|_\infty$, con el criterio de Cauchy uniforme cuando el límite no se conoce, o con el criterio M de Weierstrass para series. A cambio, el argumento del $\varepsilon/3$ garantiza que el límite de funciones continuas es continuo.

## Pruébate

### Pruébate

- **¿Qué cambia entre la definición puntual y la uniforme?**
  Respuesta: El orden: en la puntual el $N$ se elige después de fijar $x$; en la uniforme, un mismo $N$ sirve para todos los $x$.
- **¿Por qué $x^n$ no converge uniformemente en $[0,1]$?**
  Respuesta: Porque cada $x^n$ es continua y el límite tiene un salto en $1$; además $\sup_{[0,1)}x^n=1$.
- **¿Y en $[0;\,0{,}9]$?**
  Respuesta: Sí: el supremo es $0{,}9^n\to0$.
- **¿Qué dice el criterio M de Weierstrass?**
  Respuesta: Si $|g_k(x)|\le M_k$ en todo el conjunto y $\sum M_k$ converge, $\sum g_k$ converge uniformemente (y absolutamente en cada punto).
- **Si el límite puntual de funciones continuas es continuo, ¿la convergencia es uniforme?**
  Respuesta: No necesariamente: $nx/(1+n^2x^2)\to0$ en $[0,1]$ y su supremo es siempre $\tfrac12$.
- **¿En qué tramo del argumento del $\varepsilon/3$ se usa la convergencia uniforme?**
  Respuesta: En los tramos de $f(x)$ a $f_N(x)$ y de $f_N(x_0)$ a $f(x_0)$: hacen falta para un $x$ desconocido, con un $N$ elegido antes.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el fenómeno de Gibbs y por qué el sobresalto de las sumas parciales de la serie de Abel cerca del salto no baja de un 9 % del tamaño del salto?
   Pista: busca «Gibbs phenomenon overshoot 0.0895».
2. ¿Qué es una unidad en el último lugar (ulp) de un número de punto flotante y cómo se mide el error de `sin` o `exp` en ulps?
   Pista: busca «unit in the last place floating point error ulp».
3. ¿Qué dice el teorema de equioscilación de Chebyshev sobre el polinomio que minimiza el error máximo, y qué hace el algoritmo de Remez?
   Pista: busca «Chebyshev equioscillation theorem Remez algorithm».
4. ¿Qué es la convergencia uniforme sobre compactos y por qué es la que se usa para series de potencias y funciones analíticas?
   Pista: busca «uniform convergence on compact sets».
5. ¿Qué es la convergencia en norma $L^2$ y por qué una sucesión puede converger en $L^2$ sin converger en ningún punto?
   Pista: busca «typewriter sequence convergence in L2 not pointwise».

## Para saber más

### Para saber más

- [Uniform convergence](https://en.wikipedia.org/wiki/Uniform_convergence) · definición, ejemplos e historia (Cauchy, Abel, Gudermann, Weierstrass), en inglés
- [Weierstrass M-test](https://en.wikipedia.org/wiki/Weierstrass_M-test) · el criterio M, su demostración y variantes, en inglés
- [Uniform limit theorem](https://en.wikipedia.org/wiki/Uniform_limit_theorem) · el teorema del límite uniforme de continuas, en inglés
- [Basic Analysis, de Jiří Lebl](https://www.jirka.org/ra/) · libro libre de análisis real; el capítulo 6 trata sucesiones de funciones, en inglés
- [Errors in Math Functions (manual de glibc)](https://sourceware.org/glibc/manual/latest/html_node/Errors-in-Math-Functions.html) · la tabla del error máximo de cada función matemática, en inglés
- [numpy.max](https://numpy.org/doc/stable/reference/generated/numpy.max.html) · la función de la práctica, en inglés
