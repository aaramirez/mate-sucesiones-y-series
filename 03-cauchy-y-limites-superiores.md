---
titulo: "Sucesiones de Cauchy, límite superior e inferior"
curso: "Sucesiones y series"
posicion: "Capítulo 03 de 10"
url: https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sucesiones de Cauchy, límite superior e inferior

*¿Cómo se sabe que una sucesión converge si no se conoce su límite? Cauchy respondió mirando solo los términos: si terminan todos arbitrariamente cerca unos de otros, en ℝ hay un número al que se acercan. Este capítulo demuestra ese criterio, muestra por qué falla en los racionales con la sucesión de Herón que busca √2, mide con el límite superior y el inferior hacia dónde oscila una sucesión que no converge y termina con las contracciones, la iteración que encuentra el número de Dottie y que está detrás de PageRank.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Sucesiones de Cauchy: los términos se acercan entre sí

La definición de límite del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html) tiene un problema práctico: para probar que $a_n\to L$ hay que conocer $L$ de antemano. En el [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) el teorema de la convergencia monótona lo evitó para las sucesiones monótonas y acotadas. Hace falta algo que sirva para cualquier sucesión.

> **Imagínalo así.** Una flota de botes busca un faro en la niebla. Desde la orilla nadie ve el faro, pero sí se ve que los botes se van juntando: primero a cien metros unos de otros, después a diez, después a uno. Si el mar no tiene agujeros, un grupo que se aprieta así se está apretando alrededor de algún punto, aunque nadie sepa todavía cuál. Cauchy propuso juzgar la convergencia de esa manera: mirando las distancias entre los términos, no la distancia al límite.

**Definición 3.1** (sucesión de Cauchy). Una sucesión $(a_n)$ es **de Cauchy** (*Cauchy sequence*) si para todo $\varepsilon>0$ existe $N$ tal que

$$
|a_m-a_n|<\varepsilon\qquad\text{para todos }m,n\ge N.\tag{3.1}
$$

La condición compara los términos entre sí, de dos en dos, y no menciona ningún $L$. En la figura, la franja de alto $\varepsilon$ no está centrada en un límite: acompaña a la cola.

*Diagrama: **La franja de Cauchy.** Los puntos azules son los términos desde $N=10$; la franja naranja de alto menor que $\varepsilon$ los contiene a todos, y no hay ninguna recta $y=L$ dibujada. A la derecha, la definición y su diferencia con la de límite: una pide $L$, la otra no.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-diagrama-1))

**Ejemplo 3.2** (1/n es de Cauchy). Sea $\varepsilon>0$ y $N>2/\varepsilon$. Si $m,n\ge N$, entonces

$$
\left|\frac1m-\frac1n\right|\le\frac1m+\frac1n\le\frac2N<\varepsilon .
$$

No hizo falta saber que el límite es $0$.

Una trampa común: pensar que basta con que **términos consecutivos** se acerquen, $a_{n+1}-a_n\to0$. No basta.

**Ejemplo 3.3** (√n: pasos que se achican sin ser de Cauchy). Con $a_n=\sqrt n$, la diferencia entre consecutivos es

$$
\sqrt{n+1}-\sqrt n=\frac{1}{\sqrt{n+1}+\sqrt n}\to0,
$$

pero $a_{4n}-a_n=2\sqrt n-\sqrt n=\sqrt n$, que crece. Para $\varepsilon=1$ no hay ningún $N$: tomando $n\ge N$ y $m=4n$, la distancia es $\sqrt n\ge1$. Las sumas de la serie armónica del [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html) fallan del mismo modo.

*Diagrama: **$\sqrt n$: pasos chicos, distancias grandes.** A la izquierda, los términos $\sqrt n$ suben sin cota. A la derecha, las barras $\sqrt{n+1}-\sqrt n$ bajan hacia $0$. Que cada paso sea corto no impide que muchos pasos juntos recorran una distancia enorme.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-diagrama-2))

Dos propiedades que la definición da enseguida.

**Proposición 3.4** (toda sucesión convergente es de Cauchy). Si $a_n\to L$, entonces $(a_n)$ es de Cauchy.

La idea: dos términos cercanos al mismo $L$ están cerca entre sí.

**Demostración · [Proposición 3.4](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-conv-cauchy).** Sea $\varepsilon>0$. Por la definición de límite hay $N$ con $|a_n-L|<\varepsilon/2$ para todo $n\ge N$. Si $m,n\ge N$, por la desigualdad triangular,

$$
|a_m-a_n|\le|a_m-L|+|L-a_n|<\frac\varepsilon2+\frac\varepsilon2=\varepsilon.
$$

∎

**Proposición 3.5** (toda sucesión de Cauchy es acotada). Si $(a_n)$ es de Cauchy, existe $M$ con $|a_n|\le M$ para todo $n$.

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-acotada).** Con $\varepsilon=1$ hay $N$ tal que $|a_n-a_N|<1$ para $n\ge N$, y entonces $|a_n|<|a_N|+1$. Basta tomar $M=\max\{|a_1|,\dots,|a_{N-1}|,\ |a_N|+1\}$: los primeros términos son finitos y el resto queda bajo $|a_N|+1$.

∎

> **Laboratorio interactivo: Elige ε y mira una franja de ancho ε deslizarse con la cola de la sucesión hasta contenerla entera, sin conocer el límite**
>
> Elige una sucesión y el ancho $\varepsilon$, y mueve el punto de partida $N$ (o deja que el botón lo busque). La franja se coloca a la mitad de la cola: verde si todos los términos desde $N$ caben, naranja si alguno se sale. La lectura da la oscilación de la cola, $\sup-\inf$, y el primer $N$ que sirve. Compara las sumas de $1-\tfrac12+\tfrac13-\dots$, que siempre terminan cabiendo, con $\sqrt n$ y con las sumas de $1+\tfrac12+\tfrac13+\dots$, que nunca caben.
>
> La franja no sabe dónde está el límite: solo mira si los términos desde N caben juntos en un alto ε. Con √n y con las sumas de 1/n no cabe nunca.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-lab-3

## En ℝ, Cauchy equivale a convergente

El recíproco de la [Proposición 3.4](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-conv-cauchy) es el corazón del capítulo, y es una propiedad de $\mathbb R$, no de cualquier conjunto de números. Primero, un lema: si una sucesión de Cauchy tiene una parte que converge, la arrastra toda.

**Lema 3.6** (una subsucesión convergente basta). Si $(a_n)$ es de Cauchy y tiene una subsucesión $(a_{n_k})$ que converge a $L$, entonces $a_n\to L$.

**Demostración · [Lema 3.6](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-lema-sub).** Sea $\varepsilon>0$. Por ser de Cauchy, hay $N$ con $|a_m-a_n|<\varepsilon/2$ si $m,n\ge N$. Como $a_{n_k}\to L$ y $n_k\to\infty$, hay un $k$ con $n_k\ge N$ y $|a_{n_k}-L|<\varepsilon/2$. Para $n\ge N$:

$$
|a_n-L|\le|a_n-a_{n_k}|+|a_{n_k}-L|<\frac\varepsilon2+\frac\varepsilon2=\varepsilon.
$$

∎

**Teorema 3.7** (criterio de Cauchy para sucesiones). Una sucesión de números reales converge si y solo si es de Cauchy.

La idea: una sucesión de Cauchy es acotada; por Bolzano-Weierstrass tiene una subsucesión convergente; por el lema, converge toda.

**Demostración · [Teorema 3.7](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-completitud).** Si converge, es de Cauchy por la [Proposición 3.4](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-conv-cauchy). Recíprocamente, sea $(a_n)$ de Cauchy. Por la [Proposición 3.5](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-acotada) es acotada. Por el teorema de Bolzano-Weierstrass del [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html), toda sucesión acotada de números reales tiene una subsucesión convergente, digamos $a_{n_k}\to L$ con $L\in\mathbb R$. Por el [Lema 3.6](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-lema-sub), $a_n\to L$.

∎

*Diagrama: **La cadena de la demostración.** De izquierda a derecha: de Cauchy a acotada (①), de acotada a una subsucesión convergente por Bolzano-Weierstrass (②) y del lema a la convergencia de toda la sucesión (③). La flecha verde de regreso es la otra dirección, con el argumento de $\varepsilon/2$. El paso ② es el único que usa algo propio de $\mathbb R$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-diagrama-3))

¿Dónde está la propiedad de $\mathbb R$? Bolzano-Weierstrass se probó con la convergencia monótona, y esta con el **axioma del supremo** (*least-upper-bound property*), que se estudia en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html). El criterio de Cauchy es una de varias formas equivalentes de decir que $\mathbb R$ es **completo** (*complete*): no le faltan puntos. El círculo completo de equivalencias (supremo, convergencia monótona, Bolzano-Weierstrass, Cauchy, intervalos encajados) se cierra en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html).

**Ejemplo 3.8** (1 + 1/4 + 1/9 + … + 1/n² converge, sin saber a qué). Sea $b_n=\sum_{k=1}^{n}\frac1{k^2}$. Para $m>n$, como $\frac1{k^2}<\frac1{k(k-1)}=\frac1{k-1}-\frac1k$ si $k\ge2$,

$$
0<b_m-b_n=\sum_{k=n+1}^{m}\frac1{k^2}<\sum_{k=n+1}^{m}\left(\frac1{k-1}-\frac1k\right)=\frac1n-\frac1m<\frac1n .
$$

Dado $\varepsilon>0$, con $N>1/\varepsilon$ se cumple $|b_m-b_n|<\varepsilon$ para $m,n\ge N$. Es de Cauchy, así que converge. Que su límite es $\pi^2/6$ es otra historia, que cuenta el [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html).

**Observación 3.9**. Los programas que iteran hasta «converger» usan casi siempre una condición del tipo «parar cuando $|x_{n+1}-x_n|<\text{tol}$». Es una versión recortada de Cauchy: mira solo términos consecutivos, y el ejemplo de $\sqrt n$ muestra que eso solo no garantiza nada. Funciona cuando se sabe algo más de la iteración, como en las contracciones de la última sección. `scipy.optimize.fixed_point`, por ejemplo, tiene un parámetro `xtol` con ese papel.

## Por qué en los racionales no: una sucesión de Cauchy que busca √2

Todo lo anterior usa números reales. ¿Qué pasa si solo existen las fracciones? La sucesión de Herón del [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) contesta.

Recuerda: $x_1=2$ y $x_{n+1}=\tfrac12\bigl(x_n+\tfrac{2}{x_n}\bigr)$. Si $x_n=p/q$ es una fracción, $x_{n+1}=\dfrac{p^2+2q^2}{2pq}$ también lo es. Todos los términos son racionales:

$$
2,\quad\frac32,\quad\frac{17}{12},\quad\frac{577}{408},\quad\frac{665857}{470832},\quad\dots
$$

y en decimales: $2$; $1{,}5$; $1{,}41666\ldots$; $1{,}41421568\ldots$; $1{,}41421356237469\ldots$

*Diagrama: **Herón como fracciones.** Para cada $n$, la fracción $p/q$, el número $p^2-2q^2$, el decimal y el error. Desde $n=2$, $p^2-2q^2=1$: las fracciones resuelven la ecuación de Pell, y eso explica por qué el error es casi $1/(2\sqrt2\,q^2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-diagrama-5))

**Proposición 3.10** (ℚ no es completo). La sucesión de Herón es una sucesión de Cauchy de números racionales que no converge a ningún número racional.

La idea: si convergiera a una fracción $q$, la recurrencia obligaría a $q^2=2$, y ninguna fracción cumple eso.

**Demostración · [Proposición 3.10](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-q-no-completo).** En $\mathbb R$, $x_n\to\sqrt2$ ([cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html)); por la [Proposición 3.4](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-conv-cauchy) es de Cauchy. La condición [(3.1)](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#eq:s03-cauchy) solo habla de los términos, que son racionales, y se puede pedir con $\varepsilon$ racional: la sucesión es de Cauchy también dentro de $\mathbb Q$.

Supongamos que $x_n\to q$ con $q\in\mathbb Q$. Como $x_n\ge1$ para todo $n$, también $q\ge1$. Tomando límite en los dos lados de la recurrencia, con el álgebra de límites del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html),

$$
q=\frac12\left(q+\frac2q\right)\quad\Longrightarrow\quad q^2=2 .
$$

Pero $\sqrt2$ es irracional ([Sistemas numéricos](https://aaramirez.github.io/mate-numeros/05-irracionales.html)). Contradicción.

∎

*Diagrama: **El hueco en $\mathbb Q$.** Arriba, los términos $2$, $3/2$ y $17/12$ sobre la recta; abajo, la ampliación con $17/12$ y $577/408$. El círculo hueco es $\sqrt2$: en $\mathbb Q$ no hay nada ahí, y la sucesión se aprieta alrededor de un agujero.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-diagrama-4))

Este ejemplo es la semilla de una de las construcciones de los números reales: **un número real es lo que una sucesión de Cauchy de racionales está buscando**. Dos sucesiones buscan lo mismo si su diferencia tiende a $0$, y $\sqrt2$ es, por definición, la clase de la sucesión de Herón y de todas las que se le acercan. La construcción completa está en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/08-construccion-de-los-reales.html). Cantor la publicó en 1872, el mismo año en que Dedekind publicó la de las cortaduras.

> **En la práctica.** **Las computadoras viven en $\mathbb Q$.** Un número de punto flotante de 64 bits es una fracción con denominador potencia de $2$, así que toda la aritmética de una computadora ocurre dentro de un subconjunto finito de $\mathbb Q$. Cuando NumPy devuelve `1.4142135623730951` para `np.sqrt(2)`, da una fracción que está a menos de $10^{-16}$ del hueco. Python tiene además `fractions.Fraction`, que calcula con fracciones exactas: con ella, la recurrencia de Herón produce exactamente $577/408$ y $665857/470832$, con numeradores y denominadores que duplican su cantidad de cifras en cada paso.

## Límite superior y límite inferior

Una sucesión que no converge puede oscilar de maneras muy distintas: entre dos valores, sobre un intervalo entero, o sin cota. El límite superior y el inferior miden esa oscilación.

> **Imagínalo así.** Imagina el precio de una acción que sube y baja cada día. Hoy te preguntas: ¿cuál es el precio más alto que va a tener **de aquí en adelante**? Mañana haces la misma pregunta, pero ya perdiste un día del futuro: el récord por venir solo puede quedarse igual o bajar. Ese «récord de lo que queda» baja con el tiempo, y lo que vale al final es el límite superior.

Para una sucesión acotada $(a_n)$ se definen las **colas** (*tails*) $\{a_k: k\ge n\}$ y

$$
s_n=\sup_{k\ge n}a_k,\qquad i_n=\inf_{k\ge n}a_k .\tag{3.2}
$$

Al pasar de $n$ a $n+1$ se mira un conjunto más chico, así que $s_{n+1}\le s_n$ y $i_{n+1}\ge i_n$: $(s_n)$ decrece, $(i_n)$ crece, y las dos son acotadas. Por la convergencia monótona, las dos convergen.

**Definición 3.11** (límite superior e inferior). Para una sucesión acotada $(a_n)$, el **límite superior** (*limit superior*) y el **límite inferior** (*limit inferior*) son

$$
\limsup_{n\to\infty}a_n=\lim_{n\to\infty}s_n=\inf_n s_n,\qquad \liminf_{n\to\infty}a_n=\lim_{n\to\infty}i_n=\sup_n i_n .\tag{3.3}
$$

Si $(a_n)$ no está acotada por arriba se escribe $\limsup a_n=+\infty$, y si no lo está por abajo, $\liminf a_n=-\infty$.

Siempre $i_n\le s_n$, así que $\liminf a_n\le\limsup a_n$.

**Ejemplo 3.12** ((−1)ⁿ(1 + 1/n)). Los términos son $-2,\ \tfrac32,\ -\tfrac43,\ \tfrac54,\ -\tfrac65,\dots$: los pares, $1+\tfrac1n$, bajan hacia $1$; los impares, $-(1+\tfrac1n)$, suben hacia $-1$. El supremo de la cola desde $n$ es el primer término par de la cola: $s_n=1+\tfrac1n$ si $n$ es par y $s_n=1+\tfrac1{n+1}$ si es impar. Entonces $s_n\to1$ y, del mismo modo, $i_n\to-1$:

$$
\limsup(-1)^n\left(1+\tfrac1n\right)=1,\qquad\liminf(-1)^n\left(1+\tfrac1n\right)=-1 .
$$

Contraejemplo de una confusión frecuente: $\limsup a_n$ no es $\sup a_n$. Aquí $\sup_n a_n=\tfrac32$, el término $a_2$, pero ese valor no se repite: lo que cuenta es lo que pasa en la cola.

*Diagrama: **Las envolventes de $(-1)^n(1+1/n)$.** Los puntos son los términos; la escalera naranja es $s_n$, que baja; la verde es $i_n$, que sube. Las dos se aplanan sobre las punteadas $y=1$ e $y=-1$: el límite superior y el inferior.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-diagrama-6))

**Teorema 3.13** (converger es que se junten las envolventes). Una sucesión acotada converge si y solo si $\liminf a_n=\limsup a_n$, y en ese caso el límite es ese valor común.

**Demostración · [Teorema 3.13](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-limsup-conv).** Para todo $n$, $i_n\le a_n\le s_n$. Si $\liminf a_n=\limsup a_n=L$, es decir $i_n\to L$ y $s_n\to L$, el teorema del sándwich del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html) da $a_n\to L$.

Recíprocamente, si $a_n\to L$ y $\varepsilon>0$, hay $N$ con $L-\varepsilon<a_k<L+\varepsilon$ para todo $k\ge N$. Para $n\ge N$, la cola desde $n$ está en ese intervalo, así que $L-\varepsilon\le i_n\le s_n\le L+\varepsilon$. Como $\varepsilon$ es arbitrario, $i_n\to L$ y $s_n\to L$.

∎

Una forma de usar el límite superior sin calcular colas: $\limsup a_n=L$ (finito) si y solo si, para cada $\varepsilon>0$, **desde algún término en adelante** $a_n<L+\varepsilon$ y **infinitas veces** $a_n>L-\varepsilon$. La primera condición dice que $s_n$ termina bajo $L+\varepsilon$; la segunda, que nunca baja de $L-\varepsilon$. Así aparece en la fórmula de Cauchy-Hadamard para el radio de una serie de potencias, $1/R=\limsup\sqrt[n]{|a_n|}$, en el [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html).

> **Laboratorio interactivo: Mueve el término n de una sucesión oscilante y mira las envolventes sup y inf de la cola cerrarse sobre lim sup y lim inf**
>
> Elige una sucesión y mueve $n$, el comienzo de la cola. Los términos de la cola van en azul; las líneas gruesas naranja y verde son $s_n$ e $i_n$, y las escaleras finas muestran todo su recorrido. La lectura da los dos valores, el ancho $s_n-i_n$ y si las envolventes se cierran sobre un mismo número. Prueba $(-1)^n/n$: ahí sí se juntan.
>
> Avanza la cola: el supremo solo puede bajar y el ínfimo solo puede subir, porque cada vez miras menos términos.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-lab-1

### Práctica (en la terminal): Las colas de (−1)ⁿ(1 + 1/n) en Python

Vas a calcular los supremos e ínfimos de las colas con NumPy, comprobar que son monótonos y comparar con lo que dice SymPy. Trabaja en la carpeta `sucesiones` del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), con el entorno activado:

```
# Windows
cd $HOME\sucesiones
.venv\Scripts\activate

# macOS y Linux
cd ~/sucesiones
source .venv/bin/activate
```

1. Guarda este programa como `colas.py` dentro de `sucesiones`. El truco es recorrer la sucesión de atrás hacia adelante con un máximo (y un mínimo) acumulado.

```
"""Supremos e ínfimos de las colas de a_n = (-1)^n (1 + 1/n).

Uso: python colas.py   (guarda colas.png)
"""
import matplotlib
matplotlib.use("Agg")  # guarda un archivo, sin abrir ventana
import matplotlib.pyplot as plt
import numpy as np
import sympy as sp

K = 2000                      # términos calculados
n = np.arange(1, K + 1)
a = (-1.0) ** n * (1 + 1 / n)

# sup y inf de la cola {a_k : k >= n}: acumulados de derecha a izquierda
s = np.maximum.accumulate(a[::-1])[::-1]
i = np.minimum.accumulate(a[::-1])[::-1]

for m in (1, 2, 3, 10, 11, 100, 1000):
    print(f"n = {m:4d}:  a_n = {a[m-1]: .5f}   sup cola = {s[m-1]:.5f}   inf cola = {i[m-1]:.5f}")

print("sup de las colas no crece:", bool(np.all(np.diff(s) <= 0)))
print("inf de las colas no decrece:", bool(np.all(np.diff(i) >= 0)))

k = sp.symbols("k", integer=True, positive=True)
print("SymPy, limit_seq:", sp.limit_seq((-1) ** k * (1 + 1 / k), k))

M = 40
plt.figure(figsize=(8, 4))
plt.plot(n[:M], a[:M], "o", ms=4, label="a_n")
plt.step(n[:M], s[:M], where="post", label="sup de la cola")
plt.step(n[:M], i[:M], where="post", label="inf de la cola")
plt.axhline(1, ls="--", lw=0.8)
plt.axhline(-1, ls="--", lw=0.8)
plt.xlabel("n")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig("colas.png", dpi=120)
print("listo: colas.png")
```

2. Córrelo y abre `colas.png`:

```
# Windows
python colas.py

# macOS y Linux
python3 colas.py
```

En esta máquina, la salida fue:

```
n =    1:  a_n = -2.00000   sup cola = 1.50000   inf cola = -2.00000
n =    2:  a_n =  1.50000   sup cola = 1.50000   inf cola = -1.33333
n =    3:  a_n = -1.33333   sup cola = 1.25000   inf cola = -1.33333
n =   10:  a_n =  1.10000   sup cola = 1.10000   inf cola = -1.09091
n =   11:  a_n = -1.09091   sup cola = 1.08333   inf cola = -1.09091
n =  100:  a_n =  1.01000   sup cola = 1.01000   inf cola = -1.00990
n = 1000:  a_n =  1.00100   sup cola = 1.00100   inf cola = -1.00100
sup de las colas no crece: True
inf de las colas no decrece: True
SymPy, limit_seq: AccumBounds(-1, 1)
listo: colas.png
```

**Qué observar:** las dos curvas son monótonas, como promete la definición: el supremo de la cola nunca sube y el ínfimo nunca baja, y se acercan a $1$ y a $-1$. El programa mira solo 2000 términos de una cola infinita; aquí no importa, porque el extremo de cada cola está en sus primeros términos, pero con una sucesión como $\operatorname{sen}n$ el recorte sí cambiaría la respuesta. SymPy no da un límite: devuelve `AccumBounds(-1, 1)`, un intervalo que contiene todos los valores a los que la sucesión se acerca, que aquí es justamente $[\liminf,\limsup]$.

## Puntos de acumulación de una sucesión

El límite superior y el inferior son dos valores especiales entre todos aquellos a los que la sucesión vuelve una y otra vez.

**Definición 3.14** (punto de acumulación de una sucesión). Un número $c$ es un **punto de acumulación** de la sucesión $(a_n)$, o **límite subsecuencial** (*subsequential limit*, *cluster point*), si alguna subsucesión $(a_{n_k})$ converge a $c$. Equivalentemente: para todo $\varepsilon>0$, hay infinitos índices $n$ con $|a_n-c|<\varepsilon$.

Fíjate en que cuentan los **índices**, no los valores. La sucesión constante $a_n=5$ tiene a $5$ como punto de acumulación, aunque su conjunto de valores, $\{5\}$, es un solo punto y, como conjunto, no tiene puntos de acumulación. Esa otra noción, la de un conjunto, es de [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html).

**Ejemplo 3.15** (cos(nπ/2)). Los términos son $0,-1,0,1,0,-1,0,1,\dots$ Hay tres subsucesiones constantes: los índices impares dan $0$, los $n=4k+2$ dan $-1$ y los $n=4k$ dan $1$. Los puntos de acumulación son $\{-1,0,1\}$; el mayor es el $\limsup$ y el menor, el $\liminf$.

**Teorema 3.16** (el lim sup es el mayor punto de acumulación). Sea $(a_n)$ acotada. Entonces $\limsup a_n$ y $\liminf a_n$ son puntos de acumulación de $(a_n)$, y todo punto de acumulación $c$ cumple $\liminf a_n\le c\le\limsup a_n$.

La idea: se elige cada término de la subsucesión casi tan alto como el supremo de la cola que lo contiene; las dos cosas tienden a $L=\limsup a_n$.

**Demostración · [Teorema 3.16](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-limsup-max).** Sea $L=\limsup a_n=\lim s_n$. Se construyen $n_1<n_2<\dots$ por pasos. Con $n_0=0$, una vez elegido $n_{k-1}$, como $s_{n_{k-1}+1}=\sup_{j>n_{k-1}}a_j$, por la definición de supremo hay un índice $n_k>n_{k-1}$ con

$$
s_{n_{k-1}+1}-\frac1k<a_{n_k}\le s_{n_{k-1}+1} .
$$

Los dos extremos tienden a $L$, porque $(s_n)$ converge a $L$ y $n_{k-1}+1\to\infty$. Por el sándwich, $a_{n_k}\to L$. Lo mismo, con ínfimos, para $\liminf$.

Si $a_{n_k}\to c$, como $n_k\ge k$ se tiene $i_k\le i_{n_k}\le a_{n_k}\le s_{n_k}\le s_k$. Tomando límite, $\liminf a_n\le c\le\limsup a_n$.

∎

Combinado con el [Teorema 3.13](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-limsup-conv): una sucesión acotada converge si y solo si tiene un único punto de acumulación.

**Ejemplo 3.17** (una sucesión que pasa por todos los racionales de (0, 1)). Escribe las fracciones irreducibles de $(0,1)$ por denominador: $\tfrac12,\ \tfrac13,\tfrac23,\ \tfrac14,\tfrac34,\ \tfrac15,\tfrac25,\tfrac35,\tfrac45,\dots$ y llama $(a_n)$ a esa lista. Todo $c\in[0,1]$ es un punto de acumulación: cualquier intervalo $(c-\varepsilon,c+\varepsilon)$ contiene fracciones $p/q$ con $q$ tan grande como se quiera ($q>1/\varepsilon$ basta para que dos fracciones seguidas de denominador $q$ estén a menos de $\varepsilon$), y cada una aparece en un lugar distinto de la lista. El conjunto de puntos de acumulación es $[0,1]$ entero: $\limsup a_n=1$ y $\liminf a_n=0$.

*Diagrama: **Los racionales de $(0,1)$ por denominador.** Cada fila es un denominador $q$ de $2$ a $8$, con sus fracciones irreducibles. La sucesión recorre las filas en orden. Abajo, todos los de denominador hasta $40$: ya no se ve un hueco, y cualquier intervalo contiene infinitos términos.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-diagrama-7))

Un caso más sorprendente es $a_n=\operatorname{sen}n$, con $n$ en radianes. Como $\pi$ es irracional, los restos de $n$ al dividir por $2\pi$ nunca se repiten y llenan $[0,2\pi)$ de manera densa; en consecuencia, cada valor de $[-1,1]$ es un punto de acumulación de $(\operatorname{sen}n)$, y $\limsup\operatorname{sen}n=1$, $\liminf\operatorname{sen}n=-1$. La demostración de esa densidad usa la aproximación de números irracionales por fracciones, y queda en «Para investigar». El laboratorio lo muestra.

> **Laboratorio interactivo: Con semilla, grafica sen n para n hasta 5000 y mira el histograma llenar todo [−1, 1]: cada punto es de acumulación**
>
> Sube el número de términos o anima hasta 5000. Arriba, los puntos $(n,\operatorname{sen}n)$; los que quedan a menos de $0{,}01$ del objetivo $y$ se pintan de naranja: son una subsucesión que se acerca a $y$. Abajo, el histograma de los valores. Con la casilla aparece, en contorno, el histograma de $\operatorname{sen}\theta$ con $\theta$ al azar (la semilla fija la muestra, para repetirla): tiene la misma forma.
>
> Mueve el objetivo a cualquier valor de [−1, 1]: siempre aparecen términos cerca, cada vez más. Esos términos forman una subsucesión que converge al objetivo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-lab-4

## Contracciones e iteración de punto fijo

Muchas cuentas se resuelven repitiendo una misma operación: $x_{n+1}=g(x_n)$. Si la sucesión converge a $x^*$ y $g$ es continua, el límite cumple $x^*=g(x^*)$: es un **punto fijo** (*fixed point*) de $g$. El criterio de Cauchy permite probar que converge sin saber cuánto vale $x^*$.

**Definición 3.18** (contracción). Sea $I$ un intervalo cerrado. Una función $g:I\to I$ es una **contracción** (*contraction*) si existe una constante $k$ con $0\le k<1$ tal que

$$
|g(x)-g(y)|\le k\,|x-y|\qquad\text{para todos }x,y\in I .
$$

Una contracción acerca cualquier par de puntos por el factor $k$. Por el teorema del valor medio ([Cálculo](https://aaramirez.github.io/mate-calculo/05-valor-medio.html)), si $g$ es derivable y $|g'(x)|\le k<1$ en $I$, entonces $g$ es una contracción de constante $k$. Contraejemplo: $g(x)=x+1$ en $\mathbb R$ cumple $|g(x)-g(y)|=|x-y|$, con $k=1$, y no tiene ningún punto fijo.

**Teorema 3.19** (teorema del punto fijo de Banach, en ℝ). Sea $g:I\to I$ una contracción de constante $k$ en un intervalo cerrado $I$. Entonces $g$ tiene un único punto fijo $x^*\in I$, y para cualquier $x_0\in I$ la sucesión $x_{n+1}=g(x_n)$ converge a $x^*$, con

$$
|x_n-x^*|\le\frac{k^n}{1-k}\,|x_1-x_0|\qquad\text{y}\qquad|x_n-x^*|\le\frac{k}{1-k}\,|x_n-x_{n-1}| .\tag{3.4}
$$

La idea: cada paso mide a lo sumo $k$ veces el anterior, así que los pasos que faltan suman como una serie geométrica, que es finita; eso hace a la sucesión de Cauchy.

**Demostración · [Teorema 3.19](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-banach).** Sea $d=|x_1-x_0|$. Por inducción, $|x_{j+1}-x_j|=|g(x_j)-g(x_{j-1})|\le k|x_j-x_{j-1}|\le\dots\le k^j d$. Para $m>n$, por la desigualdad triangular,

$$
|x_m-x_n|\le\sum_{j=n}^{m-1}|x_{j+1}-x_j|\le d\left(k^n+k^{n+1}+\dots+k^{m-1}\right)<\frac{k^n d}{1-k},
$$

usando la suma geométrica $1+k+k^2+\dots+k^{p}<\frac1{1-k}$, que el [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html) estudia. Como $k^n\to0$, la sucesión es de Cauchy y, por el [Teorema 3.7](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-completitud), converge a algún $x^*$. Como todos los $x_n$ están en $I$ y el intervalo es cerrado, $x^*\in I$.

Una contracción es continua (si $x_n\to x^*$, entonces $|g(x_n)-g(x^*)|\le k|x_n-x^*|\to0$), así que tomando límite en $x_{n+1}=g(x_n)$ queda $x^*=g(x^*)$. Si $y^*$ fuera otro punto fijo, $|x^*-y^*|=|g(x^*)-g(y^*)|\le k|x^*-y^*|$, y como $k<1$, $|x^*-y^*|=0$.

Para la primera cota se hace $m\to\infty$ en $|x_m-x_n|<k^nd/(1-k)$. Para la segunda se aplica la primera a la sucesión que arranca en $x_{n-1}$: $|x_n-x^*|\le\frac{k}{1-k}|x_n-x_{n-1}|$.

∎

*Diagrama: **Los pasos forman una geométrica.** Con $k=0{,}6$, los saltos de $x_0$ a $x_1$, de $x_1$ a $x_2$… miden $d$, $kd$, $k^2d$, $k^3d$. Debajo, sus largos como barras. El corchete naranja: lo que falta desde $x_4$ hasta $x^*$ no pasa de $k^4d/(1-k)$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-diagrama-10))

**Ejemplo 3.20** (el número de Dottie). Si escribes un número en una calculadora en radianes y aprietas la tecla $\cos$ una y otra vez, la pantalla se queda en $0{,}7390851332\ldots$ Es el **número de Dottie**, el único punto fijo de $\cos x$; [Cálculo](https://aaramirez.github.io/mate-calculo/03-continuidad.html) lo encontró como raíz de $\cos x-x$ por bisección, y en su capítulo de Taylor con el método de Newton.

En $I=[0,1]$: $\cos$ es decreciente ahí, así que $\cos([0,1])=[\cos1,1]=[0{,}5403;\,1]\subset I$, y $|\cos'x|=|\operatorname{sen}x|\le\operatorname{sen}1\approx0{,}8415$. Es una contracción con $k=\operatorname{sen}1$. Desde cualquier $x_0$ real, $x_1=\cos x_0\in[-1,1]$ y $x_2\in[\cos1,1]$: la iteración entra en $I$ en dos pasos y converge siempre.

Desde $x_0=1$: $0{,}5403$; $0{,}8576$; $0{,}6543$; $0{,}7935$; $0{,}7014\ldots$ La cota a priori de [(3.4)](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#eq:s03-banach) dice que con 91 pasos el error baja de $0{,}5\cdot10^{-6}$; contando, bastan 34. La cota es pesimista porque usa $k=0{,}84$ en todo el intervalo, cuando cerca del punto fijo el factor real es $|\operatorname{sen}0{,}739|=0{,}6736$. Con ese factor, cada decimal cuesta $\ln10/\ln(1/0{,}6736)\approx5{,}8$ pasos.

> **Laboratorio interactivo: Itera cos x desde cualquier punto y mira la telaraña converger al punto fijo**
>
> Elige el punto de partida $x_0$ (de $-3$ a $3$) y da pasos de a uno o de a cinco. La **telaraña** (*cobweb plot*) sube del eje a la curva $y=\cos x$, va en horizontal a la diagonal $y=x$ y repite; el punto verde es el número de Dottie. La lectura da el último iterado, su error, el factor por el que se multiplicó el error en el último paso y cuántos pasos hacen falta para seis decimales.
>
> Prueba un x₀ negativo o lejano: después del primer paso todos caen en [cos 1, 1] y desde ahí la telaraña se enrosca hacia el mismo punto.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-lab-2

**Ejemplo 3.21** (Herón también es una contracción). Con $g(x)=\tfrac12\bigl(x+\tfrac2x\bigr)$ en $I=[1,2]$: $g(1)=g(2)=1{,}5$ y el mínimo de $g$ es $g(\sqrt2)=\sqrt2$, así que $g(I)\subset[\sqrt2;\,1{,}5]\subset I$. Además $g'(x)=\tfrac12\bigl(1-\tfrac2{x^2}\bigr)\in[-\tfrac12,\tfrac14]$, de modo que $k=\tfrac12$. Banach garantiza que el error al menos se reduce a la mitad en cada paso. La realidad es mucho mejor: las cifras correctas se duplican, porque $g'(\sqrt2)=0$. Esa diferencia entre convergencia lineal y cuadrática, y cómo acelerar la lineal con el método de Aitken, es tema de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

El caso más simple muestra el mecanismo entero. Con $g(x)=kx+1$, el punto fijo es $x^*=\frac1{1-k}$ (si $k\ne1$) y $x_{n+1}-x^*=k(x_n-x^*)$, de donde

$$
x_n-x^*=k^n(x_0-x^*).
$$

Si $|k|<1$ el error se multiplica por $|k|$ en cada paso y cada decimal cuesta $\ln10/\ln(1/|k|)$ pasos; si $|k|>1$, el punto fijo existe pero repele; con $k=-1$ la sucesión salta entre dos valores para siempre.

*Diagrama: **Cuatro telarañas de $g(x)=kx+1$.** Con $k=0{,}5$, escalera hacia $2$; con $k=-0{,}5$, espiral que se cierra sobre $2/3$; con $k=1{,}2$, escalera que se aleja del punto fijo $-5$; con $k=-1{,}2$, espiral que se abre. El signo de $k$ decide la forma, y $|k|$ decide si converge.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-diagrama-8))

> **Laboratorio interactivo: Predice si la iteración de g(x) = kx + 1 converge para el k que elijas, y compruébalo contando los pasos hasta seis decimales**
>
> Mueve $k$ y el punto de partida $x_0$, y antes de ver nada elige tu predicción con los botones. Entonces aparecen la telaraña y, a la derecha, el error de cada paso en escala logarítmica, con la línea de seis decimales. La lectura dice si acertaste, el punto fijo, cuántos pasos predice la fórmula $\log(0{,}5\cdot10^{-6}/|x_0-x^*|)/\log|k|$ y cuántos hicieron falta.
>
> Antes de mirar: con este k, ¿la iteración xₙ₊₁ = k·xₙ + 1 converge?
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-lab-5

*Diagrama: **La iteración de punto fijo como algoritmo.** Con $x_0$, una tolerancia y un máximo de pasos: se calcula $g(x)$, se compara el paso con la tolerancia (devuelve el resultado) y se cuenta los pasos (avisa si no converge). A la derecha, por qué el criterio de parada es confiable con una contracción: el error real no pasa de $\frac{k}{1-k}$ veces el último paso, que con $k=0{,}9$ es hasta nueve veces el paso.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#03-diagrama-9))

> **En la práctica.** **PageRank es un punto fijo.** El algoritmo con que Google ordenaba páginas web, publicado por Brin y Page en 1998, asigna a cada página una importancia que depende de la importancia de las páginas que la enlazan: el vector de importancias $r$ cumple $r=G(r)$ para una función $G$ lineal. Con el **factor de amortiguación** (*damping factor*) $d=0{,}85$ del artículo original, $G$ es una contracción de constante $0{,}85$, así que basta iterar $r\leftarrow G(r)$ desde cualquier vector: es el método de la potencia, y cada decimal cuesta unas $\ln10/\ln(1/0{,}85)\approx14$ iteraciones, sin importar cuántas páginas haya. La misma idea, en espacios de funciones, es la **iteración de Picard** que prueba que una ecuación diferencial tiene solución ([Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html)).

## Ejercicios

**Ejercicio 3.1** ★☆☆. Demuestra con la definición que $a_n=\dfrac{n+1}{n}$ es de Cauchy.

**Pista.** $a_m-a_n=\frac1m-\frac1n$. Copia el [Ejemplo 3.2](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-ej-1n).

**Solución.** $|a_m-a_n|=\left|\frac1m-\frac1n\right|\le\frac2N$ si $m,n\ge N$. Dado $\varepsilon>0$, basta $N>2/\varepsilon$.

**Ejercicio 3.2** ★☆☆. Calcula $\limsup$, $\liminf$ y los puntos de acumulación de $a_n=(-1)^n+\dfrac1n$ y de $b_n=\operatorname{sen}\dfrac{n\pi}{3}$.

**Pista.** Separa por la paridad de $n$ en la primera; en la segunda, los valores se repiten cada 6 términos.

**Solución.** Para $(a_n)$: los pares, $1+\frac1n\to1$; los impares, $-1+\frac1n\to-1$. Puntos de acumulación $\{-1,1\}$, $\limsup=1$, $\liminf=-1$. Para $(b_n)$: $\frac{\sqrt3}2,\frac{\sqrt3}2,0,-\frac{\sqrt3}2,-\frac{\sqrt3}2,0,\dots$ Puntos de acumulación $\{-\frac{\sqrt3}2,0,\frac{\sqrt3}2\}$, $\limsup=\frac{\sqrt3}2$, $\liminf=-\frac{\sqrt3}2$.

**Ejercicio 3.3** ★☆☆. Itera $g(x)=\frac x2+1$ desde $x_0=0$. ¿Cuál es el punto fijo y cuántos pasos hacen falta para que el error baje de $0{,}5\cdot10^{-6}$?

**Pista.** Es el caso $kx+1$ con $k=\frac12$: $x_n-x^*=k^n(x_0-x^*)$.

**Solución.** $x^*=\frac1{1-1/2}=2$ y $|x_n-2|=2\cdot2^{-n}=2^{1-n}$. Hace falta $2^{1-n}<0{,}5\cdot10^{-6}$, es decir $2^{n-1}>2\cdot10^6$: $n-1\ge21$, $n=22$ pasos.

**Ejercicio 3.4** ★★☆. Demuestra que si $|a_{n+1}-a_n|\le r^n$ para todo $n$, con $0<r<1$, entonces $(a_n)$ es de Cauchy. Úsalo para probar que $c_n=\sum_{k=1}^{n}\frac{\operatorname{sen}k}{2^k}$ converge.

**Pista.** Para $m>n$, suma las diferencias consecutivas entre $n$ y $m$ y acota con la geométrica, como en la demostración del [Teorema 3.19](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-banach).

**Solución.** $|a_m-a_n|\le r^n+\dots+r^{m-1}<\frac{r^n}{1-r}\to0$, así que dado $\varepsilon$ hay $N$ con $\frac{r^N}{1-r}<\varepsilon$, y sirve para todos $m>n\ge N$. Para $(c_n)$: $|c_{n+1}-c_n|=\frac{|\operatorname{sen}(n+1)|}{2^{n+1}}\le\left(\tfrac12\right)^{n}$. Es de Cauchy y, por el [Teorema 3.7](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html#s03-completitud), converge.

**Ejercicio 3.5** ★★☆. Demuestra que $\limsup(a_n+b_n)\le\limsup a_n+\limsup b_n$ para sucesiones acotadas, y da un ejemplo con desigualdad estricta.

**Pista.** $\sup_{k\ge n}(a_k+b_k)\le\sup_{k\ge n}a_k+\sup_{k\ge n}b_k$. Para el ejemplo, dos sucesiones que oscilan en contrafase.

**Solución.** La desigualdad de la pista vale para cada $n$ porque cada $a_k+b_k$ con $k\ge n$ es menor o igual que la suma de los dos supremos; tomando límite cuando $n\to\infty$ queda la afirmación. Con $a_n=(-1)^n$ y $b_n=(-1)^{n+1}$: $a_n+b_n=0$, así que $\limsup(a_n+b_n)=0<1+1=2$.

**Ejercicio 3.6** ★★☆. Demuestra que $g(x)=\sqrt{2+x}$ es una contracción en $[0,2]$, encuentra su punto fijo y calcula los cuatro primeros iterados desde $x_0=0$.

**Pista.** $g'(x)=\frac1{2\sqrt{2+x}}$ y $\sqrt{2+x}\ge\sqrt2$ en el intervalo.

**Solución.** $g$ es creciente con $g(0)=\sqrt2$ y $g(2)=2$, así que $g([0,2])\subset[0,2]$; y $|g'(x)|\le\frac1{2\sqrt2}\approx0{,}354$. El punto fijo cumple $x^2=2+x$ con $x\ge0$: $x^*=2$. Iterados: $1{,}41421$; $1{,}84776$; $1{,}96157$; $1{,}99037$. Los errores ($0{,}586$; $0{,}152$; $0{,}038$; $0{,}0096$) se dividen por casi $4$ en cada paso: el factor real es $g'(2)=\frac14$, mejor que la cota $0{,}354$.

**Ejercicio 3.7** ★★★. En la sucesión de Herón escrita como $x_n=p_n/q_n$, con $p_{n+1}=p_n^2+2q_n^2$ y $q_{n+1}=2p_nq_n$: (a) prueba que $p_{n+1}^2-2q_{n+1}^2=(p_n^2-2q_n^2)^2$; (b) deduce que $p_n^2-2q_n^2=1$ para $n\ge2$; (c) prueba que entonces $0<x_n-\sqrt2<\dfrac{1}{2\sqrt2\,q_n^2}$.

**Pista.** En (a) desarrolla los dos cuadrados. En (c), $x_n-\sqrt2=\dfrac{p_n^2-2q_n^2}{q_n(p_n+\sqrt2\,q_n)}$.

**Solución.** (a) $(p^2+2q^2)^2-2(2pq)^2=p^4+4p^2q^2+4q^4-8p^2q^2=(p^2-2q^2)^2$. (b) Con $x_1=2/1$, $p_1^2-2q_1^2=2$; entonces $p_2^2-2q_2^2=4$, pero $x_2=3/2$ se simplifica: con $p_2=6$, $q_2=4$ hay un factor común $2$, y reducida queda $9-8=1$. Desde ahí, (a) da $1^2=1$ en cada paso (la recurrencia conserva fracciones irreducibles porque $p$ es impar y $\gcd(p,q)=1$). (c) Con $p^2-2q^2=1$, $x_n-\sqrt2=\frac{1}{q_n(p_n+\sqrt2q_n)}>0$, y como $p_n>\sqrt2q_n$, el denominador es mayor que $2\sqrt2q_n^2$. Con $577/408$: la cota da $2{,}1\cdot10^{-6}$, igual al error de la tabla.

**Ejercicio 3.8** ★★★. Demuestra que si toda subsucesión de $(a_n)$ tiene a su vez una subsucesión que converge a $L$, entonces $a_n\to L$.

**Pista.** Por el absurdo: si $a_n\not\to L$, hay $\varepsilon>0$ e infinitos $n$ con $|a_n-L|\ge\varepsilon$. Arma con ellos una subsucesión.

**Solución.** Si $a_n\not\to L$, existe $\varepsilon>0$ tal que para todo $N$ hay $n\ge N$ con $|a_n-L|\ge\varepsilon$. Eligiendo esos índices en orden creciente se obtiene una subsucesión $(a_{n_k})$ con $|a_{n_k}-L|\ge\varepsilon$ para todo $k$. Ninguna subsucesión suya puede converger a $L$, porque todos sus términos están a distancia al menos $\varepsilon$. Contradice la hipótesis.

## Con la IA

### Prompt para la IA: Revisar mi prueba de que es de Cauchy

```
Voy a probar que una sucesión es de Cauchy con la definición, sin usar su límite. No me des la prueba: revisa si elegí $N$ en función de $\varepsilon$ y no de $m$ o $n$, si mi cota vale para todos los pares $m,n\ge N$ y no solo para consecutivos, y si usé en algún momento el valor del límite. Empieza con $a_n=\sum_{k=1}^{n}\frac{1}{k\,3^k}$.
```

### Prompt para la IA: Límites superiores para practicar

```
Propónme cinco sucesiones acotadas que no convergen, de dificultad creciente (con $(-1)^n$, con funciones periódicas, con $\operatorname{sen}n$). Para cada una pídeme el $\limsup$, el $\liminf$ y el conjunto de puntos de acumulación, y corrige mis respuestas explicando qué subsucesión realiza cada valor.
```

## La idea clave

Una sucesión de números reales converge si y solo si sus términos terminan arbitrariamente cerca unos de otros. El criterio de Cauchy no pide conocer el límite: se prueba con Bolzano-Weierstrass, y por eso descansa en la completitud de $\mathbb R$; en $\mathbb Q$ falla, como muestra la sucesión de Herón que se aprieta alrededor del hueco de $\sqrt2$. Cuando una sucesión no converge, el límite superior y el inferior, límites de los supremos y de los ínfimos de las colas, marcan el mayor y el menor de sus puntos de acumulación, y coinciden exactamente cuando hay convergencia. Las contracciones son la aplicación estrella: sus pasos se achican como una geométrica, la sucesión es de Cauchy y encuentra el único punto fijo, como el número de Dottie o el vector de PageRank.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre la definición de límite y la de sucesión de Cauchy?**
  Respuesta: La de límite compara cada término con $L$; la de Cauchy compara los términos entre sí y no menciona ningún $L$.
- **¿Basta que $a_{n+1}-a_n\to0$ para que $(a_n)$ sea de Cauchy?**
  Respuesta: No: $\sqrt n$ cumple eso y no es de Cauchy, porque $\sqrt{4n}-\sqrt n=\sqrt n$.
- **¿Qué teorema del cap. 2 hace funcionar la demostración de que toda sucesión de Cauchy real converge?**
  Respuesta: Bolzano-Weierstrass, que da una subsucesión convergente de una sucesión acotada.
- **¿Por qué la sucesión de Herón no converge en $\mathbb Q$?**
  Respuesta: Porque su límite tendría que cumplir $q^2=2$, y ningún racional lo cumple.
- **¿Cuánto valen $\limsup$ y $\liminf$ de $(-1)^n(1+1/n)$, y cuánto vale $\sup a_n$?**
  Respuesta: $1$ y $-1$; en cambio $\sup a_n=3/2$, que es el término $a_2$.
- **¿Qué garantiza el teorema de Banach para una contracción de un intervalo cerrado en sí mismo?**
  Respuesta: Un único punto fijo, al que la iteración converge desde cualquier punto, con error menor que $k^n|x_1-x_0|/(1-k)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué los restos de $n$ al dividir por $2\pi$ llenan densamente $[0,2\pi)$, y qué dice el teorema de equidistribución de Weyl?
   Pista: busca «teorema de aproximación de Dirichlet» y «Weyl equidistribution theorem».
2. ¿Qué son los números $p$-ádicos y por qué son otra manera de completar $\mathbb Q$ con sucesiones de Cauchy?
   Pista: busca «números p-ádicos» y «teorema de Ostrowski».
3. ¿Qué es un espacio métrico completo y qué es un espacio de Banach?
   Pista: busca «espacio métrico completo ejemplos».
4. ¿Qué hace el método `del2` (Steffensen con la aceleración de Aitken) que `scipy.optimize.fixed_point` usa por defecto?
   Pista: busca «Steffensen's method Aitken delta squared».
5. ¿Qué dice el teorema del punto fijo de Brouwer y en qué se diferencia del de Banach?
   Pista: busca «Brouwer fixed point theorem».

## Para saber más

### Para saber más

- [Cauchy sequence](https://en.wikipedia.org/wiki/Cauchy_sequence) · definición, ejemplos y espacios completos, en inglés
- [Limit inferior and limit superior](https://en.wikipedia.org/wiki/Limit_inferior_and_limit_superior) · definiciones por colas y propiedades, en inglés
- [Banach fixed-point theorem](https://en.wikipedia.org/wiki/Banach_fixed-point_theorem) · enunciado general, demostración y aplicaciones, en inglés
- [Dottie number](https://mathworld.wolfram.com/DottieNumber.html) · el punto fijo del coseno en MathWorld, en inglés
- [scipy.optimize.fixed_point](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.fixed_point.html) · la iteración de punto fijo en SciPy, en inglés
- [Construction of the real numbers](https://en.wikipedia.org/wiki/Construction_of_the_real_numbers) · cortaduras de Dedekind y sucesiones de Cauchy, en inglés
