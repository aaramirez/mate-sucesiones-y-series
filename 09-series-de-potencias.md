---
titulo: "Series de potencias y su radio de convergencia"
curso: "Sucesiones y series"
posicion: "Capítulo 09 de 10"
url: https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Series de potencias y su radio de convergencia

*Un polinomio con infinitos términos, Σ aₙ(x − c)ⁿ, no converge en todas partes, pero tampoco en cualquier parte: converge en un intervalo centrado en c y diverge fuera de él. Este capítulo calcula el radio de ese intervalo con la fórmula de Cauchy-Hadamard, revisa los extremos uno por uno, demuestra que adentro la serie se deriva e integra término a término como un polinomio, y usa el teorema de Abel para probar que 1 − 1/2 + 1/3 − … vale ln 2. De paso encuentra una serie que da ln 2 con un decimal nuevo cada tres términos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Series de potencias e intervalo de convergencia

Un polinomio es una suma finita de potencias: $3-x+2x^2$. Con un número finito de términos no hay preguntas de convergencia; se evalúa en cualquier $x$ y listo. ¿Qué pasa si se permite que la suma no termine? La serie geométrica del [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html) ya es un ejemplo:

$$
1+x+x^2+x^3+\dots=\frac{1}{1-x}\qquad\text{si }|x|<1 .\tag{9.1}
$$

A la izquierda hay un «polinomio infinito»; a la derecha, una función conocida. En $x=0{,}5$ la serie suma $2$; en $x=-0{,}5$, $2/3$; pero en $x=1$ o en $x=2$ los términos no se achican y la serie diverge, aunque $1/(1-x)$ siga teniendo sentido en $x=2$. La serie y la función coinciden solo en un tramo, y ese tramo es un intervalo centrado en $0$.

> **Imagínalo así.** Una serie de potencias es como la señal de una antena de radio: alrededor del centro se oye perfecto, hasta cierta distancia; más allá, solo ruido. La distancia de alcance es el **radio**. En el borde exacto la recepción depende del lugar: en un extremo se oye y en el otro no. Este capítulo mide el radio y revisa el borde.

**Definición 9.1** (serie de potencias). Una **serie de potencias** (*power series*) centrada en $c$ es una serie de funciones de la forma

$$
\sum_{n=0}^{\infty}a_n(x-c)^n=a_0+a_1(x-c)+a_2(x-c)^2+\cdots,
$$

con coeficientes reales $a_n$. El conjunto de los $x$ donde converge es su **dominio de convergencia**, y en él define la función suma $f(x)=\sum a_n(x-c)^n$.

En $x=c$ toda serie de potencias converge, porque solo queda $a_0$. La pregunta es qué tan lejos de $c$ se puede ir. El paso clave es un lema que compara con la geométrica: si la serie converge en un punto, converge, y con holgura, en todos los puntos más cercanos al centro.

**Lema 9.2** (comparación con la geométrica). Si los términos $a_n(x_0-c)^n$ están acotados para algún $x_0\ne c$ (en particular, si la serie converge en $x_0$), entonces la serie converge absolutamente en todo $x$ con $|x-c|<|x_0-c|$.

**Demostración · [Lema 9.2](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-lema-geom).** Sea $M$ con $|a_n|\,|x_0-c|^n\le M$ para todo $n$, y sea $q=|x-c|/|x_0-c|<1$. Entonces

$$
|a_n(x-c)^n|=|a_n|\,|x_0-c|^n\,q^n\le Mq^n .
$$

La serie $\sum Mq^n$ es geométrica de razón $q<1$ y converge; por el criterio de comparación del [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html), $\sum|a_n(x-c)^n|$ converge. Si la serie converge en $x_0$, sus términos tienden a $0$ y, por lo tanto, están acotados.

∎

**Teorema 9.3** (existencia del radio de convergencia). Para cada serie de potencias $\sum a_n(x-c)^n$ existe $R\in[0,\infty]$, su **radio de convergencia** (*radius of convergence*), tal que la serie converge absolutamente si $|x-c|<R$ y diverge si $|x-c|>R$. El conjunto donde converge es un intervalo, el **intervalo de convergencia** (*interval of convergence*), que contiene a $(c-R,c+R)$ y está contenido en $[c-R,c+R]$.

La idea: $R$ es el supremo de las distancias al centro donde la serie converge, y el lema reparte la convergencia hacia adentro.

**Demostración · [Teorema 9.3](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-radio).** Sea $A=\{|x-c|:\ \text{la serie converge en }x\}$. No es vacío ($0\in A$). Sea $R=\sup A$, con $R=\infty$ si $A$ no está acotado; el supremo existe por el axioma del supremo de [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html).

Si $|x-c|<R$, por la definición de supremo hay un $x_0$ donde la serie converge con $|x-c|<|x_0-c|$, y el [Lema 9.2](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-lema-geom) da convergencia absoluta en $x$. Si $|x-c|>R$ y la serie convergiera en $x$, el número $|x-c|$ estaría en $A$ y superaría al supremo: absurdo. Así que diverge.

∎

Los tres valores posibles del radio aparecen con ejemplos sencillos:

- $\sum n!\,x^n$ tiene $R=0$: para $x\ne0$, $n!\,|x|^n\to\infty$, así que los términos no tienden a $0$.
- $\sum x^n$ tiene $R=1$: converge en $(-1,1)$ y diverge en $x=\pm1$.
- $\sum x^n/n!$ tiene $R=\infty$: converge en toda la recta (lo prueba la sección siguiente; su suma es $e^x$, como verá el [cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html)).

*Diagrama: **Las tres formas del dominio de convergencia.** Arriba, $R=0$: solo el centro. En medio, $0<R<\infty$: convergencia absoluta en el intervalo abierto (verde), divergencia fuera (rosa) y un signo de pregunta en cada extremo. Abajo, $R=\infty$: toda la recta.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-diagrama-1))

> **Laboratorio interactivo: Mueve el centro y los coeficientes de una serie de potencias y mira el intervalo de convergencia cambiar**
>
> Elige la familia de coeficientes $a_n=b^{\,n}/n^p$ moviendo la base $b$ y el exponente $p$, y mueve el centro $c$. La recta muestra el intervalo de convergencia con sus extremos cerrados o abiertos, y la gráfica, la suma parcial de 40 términos sobre ese intervalo. La lectura da el radio $R=1/|b|$ y explica qué pasa en cada extremo según $p$.
>
> El radio solo depende de b; el exponente p decide qué pasa en los extremos. Mira las dos sumas parciales: donde se separan, la serie no converge.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-lab-1

Fuera del intervalo, la suma parcial no se acerca a nada; adentro, se pega a la función. El laboratorio siguiente lo muestra con la geométrica, donde la función $1/(1-x)$ se conoce.

> **Laboratorio interactivo: Sumas parciales de 1/(1 − x): mira cómo se despegan cerca de x = 1 y fuera del intervalo**
>
> Sube el número de términos $N$ de $S_N(x)=1+x+\dots+x^{N}$ y mueve el punto $x$. La curva azul es $1/(1-x)$ y la naranja, la suma parcial. La lectura da el error $|x|^{N+1}/|1-x|$ y cuántos términos harían falta para un error menor que $0{,}001$ en ese $x$: crecen sin control al acercarse a $1$ y no existen fuera de $(-1,1)$.
>
> Deja N fijo y acerca x a 1: el error crece. Luego sal del intervalo: por mucho que subas N, la suma parcial no se acerca a nada.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-lab-2

*Diagrama: **La geométrica y sus sumas parciales.** $1/(1-x)$ (azul) y $S_2$, $S_5$, $S_{10}$ (naranja, más oscuras al crecer $N$) entre $-1{,}5$ y $1{,}5$. Dentro de $(-1,1)$ se apilan sobre la curva; cerca de $x=1$ quedan cada vez más abajo; a la izquierda de $-1$ oscilan entre valores enormes de signos alternados.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-diagrama-2))

## El radio de convergencia: fórmula de Cauchy-Hadamard y criterio de la razón

El [Teorema 9.3](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-radio) garantiza que el radio existe, pero no dice cuánto vale. La respuesta general la da el límite superior del [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html), que existe siempre, aunque la sucesión no converja.

**Teorema 9.4** (fórmula de Cauchy-Hadamard). El radio de convergencia de $\sum a_n(x-c)^n$ es

$$
\frac1R=\limsup_{n\to\infty}\sqrt[n]{|a_n|},\tag{9.2}
$$

con las convenciones $1/0=\infty$ y $1/\infty=0$.

La idea: el término $n$-ésimo se comporta como $\bigl(\sqrt[n]{|a_n|}\,|x-c|\bigr)^n$, una potencia; la serie converge cuando la base queda por debajo de $1$ desde algún momento y diverge cuando supera $1$ infinitas veces.

**Demostración · [Teorema 9.4](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-ch).** Sea $\rho=\limsup\sqrt[n]{|a_n|}$ y sea $x\ne c$.

*Si $\rho\,|x-c|<1$.* Se elige $q$ con $\rho\,|x-c|<q<1$. Como $\limsup$ es el límite de $\sup_{k\ge n}\sqrt[k]{|a_k|}$, hay un $N$ con $\sqrt[n]{|a_n|}<q/|x-c|$ para todo $n\ge N$. Entonces $|a_n(x-c)^n|<q^n$ para $n\ge N$, y la serie converge absolutamente por comparación con la geométrica.

*Si $\rho\,|x-c|>1$* (incluido $\rho=\infty$). Por la definición de límite superior, $\sqrt[n]{|a_n|}>1/|x-c|$ para infinitos $n$, y para esos $n$, $|a_n(x-c)^n|>1$. Los términos no tienden a $0$ y la serie diverge.

Las dos condiciones son $|x-c|<1/\rho$ y $|x-c|>1/\rho$; por el [Teorema 9.3](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-radio), $R=1/\rho$.

∎

Augustin-Louis Cauchy publicó la fórmula en su *Cours d'analyse* de 1821, pero pasó casi inadvertida hasta que Jacques Hadamard la redescubrió en 1888. Cuando los cocientes de coeficientes consecutivos tienen límite, hay una forma más cómoda.

**Proposición 9.5** (radio por el criterio de la razón). Si $a_n\ne0$ desde algún $n$ y $\left|\dfrac{a_{n+1}}{a_n}\right|\to L\in[0,\infty]$, entonces $R=1/L$.

**Demostración · [Proposición 9.5](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-razon).** Para $x\ne c$, el cociente de términos consecutivos es $\left|\dfrac{a_{n+1}(x-c)^{n+1}}{a_n(x-c)^n}\right|\to L|x-c|$. Por el criterio de la razón del [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html), la serie converge absolutamente si $L|x-c|<1$; si $L|x-c|>1$, los términos crecen en valor absoluto desde algún $n$ y no tienden a $0$. Entonces $R=1/L$.

∎

**Ejemplo 9.6** (cuatro radios). (a) $\sum x^n/n!$: $\left|\dfrac{a_{n+1}}{a_n}\right|=\dfrac{1}{n+1}\to0$, así que $R=\infty$.

(b) $\sum x^n/n^p$, con cualquier $p$: $\sqrt[n]{n^{-p}}=(\sqrt[n]{n})^{-p}\to1$, porque $\sqrt[n]{n}\to1$ ([cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html)). Entonces $R=1$ para todo $p$: el exponente $p$ no cambia el radio, solo lo que pasa en los extremos.

(c) $\sum x^{2n}/4^n=1+\frac{x^2}{4}+\frac{x^4}{16}+\cdots$: los coeficientes impares son $0$ y los cocientes no se pueden formar. Con [(9.2)](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#eq:s09-ch): $a_{2n}=4^{-n}$ y $\sqrt[2n]{4^{-n}}=\tfrac12$; los impares aportan $0$. El límite superior es $\tfrac12$ y $R=2$. Se confirma escribiendo la serie como geométrica de razón $x^2/4$.

(d) $\sum(2+(-1)^n)^n x^n$: $\sqrt[n]{|a_n|}$ vale $3$ para $n$ par y $1$ para $n$ impar. El límite superior es $3$ y $R=\tfrac13$. Los cocientes $|a_{n+1}/a_n|$ saltan entre $3^{-n}$ y $3^{n+1}$: no tienen límite y la [Proposición 9.5](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-razon) no sirve.

*Diagrama: **Raíz contra razón en el ejemplo (d).** A la izquierda, los puntos $\sqrt[n]{|a_n|}$: los pares en $3$ y los impares en $1$; la línea verde marca el límite superior, $3$, y de ahí $R=1/3$. A la derecha, los cocientes $|a_{n+1}/a_n|$ en escala logarítmica, que se alejan hacia arriba y hacia abajo sin acercarse a nada.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-diagrama-4))

Las dos fórmulas no compiten: siempre $\liminf\left|\frac{a_{n+1}}{a_n}\right|\le\liminf\sqrt[n]{|a_n|}\le\limsup\sqrt[n]{|a_n|}\le\limsup\left|\frac{a_{n+1}}{a_n}\right|$, así que cuando la razón tiene límite, la raíz tiene el mismo. La razón es más fácil de calcular; la raíz funciona siempre.

*Diagrama: **Cómo hallar el intervalo de convergencia.** Se escriben los coeficientes $a_n$. Si los cocientes $|a_{n+1}/a_n|$ tienen límite $L$, $R=1/L$; si no, $R=1/\limsup\sqrt[n]{|a_n|}$. Con $R$ en la mano, el intervalo abierto está resuelto; cada extremo se estudia aparte con los criterios de series numéricas.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-diagrama-3))

> **Laboratorio interactivo: Calculadora de Cauchy-Hadamard: escribe los coeficientes y mira, paso a paso, ⁿ√|aₙ|, su límite superior y el radio**
>
> Elige una sucesión de coeficientes de la lista o escribe la tuya con `n` como variable (por ejemplo `2^n/n` o `(2+(-1)^n)^n`). La gráfica muestra $\sqrt[n]{|a_n|}$ para $n$ de 1 a 150 y, en verde, el supremo de cada cola, $\sup_{k\ge n}\sqrt[k]{|a_k|}$, que baja hacia el límite superior. Los pasos numerados dan los últimos valores, la estimación de $\limsup$, el radio $R$ y, si existe, lo que dice el criterio de la razón.
>
> El supremo de la cola (verde) nunca sube: es una sucesión decreciente, y su límite es el límite superior. Funciones permitidas: factorial, fib, sqrt, abs, exp, log, sin, cos; potencias con ^.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-lab-3

**Ejemplo 9.7** (la serie de Fibonacci). Los números de Fibonacci $F_0=0$, $F_1=1$, $F_{n+1}=F_n+F_{n-1}$ forman la serie $\sum F_nx^n=x+x^2+2x^3+3x^4+5x^5+\cdots$ El cociente $F_{n+1}/F_n$ tiende a la razón áurea $\varphi=\frac{1+\sqrt5}{2}\approx1{,}618$, así que $R=1/\varphi=\frac{\sqrt5-1}{2}\approx0{,}618$. Dentro de ese radio, multiplicar la serie por $1-x-x^2$ cancela todo salvo $x$ (por la recurrencia), y la suma es

$$
\sum_{n\ge0}F_nx^n=\frac{x}{1-x-x^2} .
$$

El radio es exactamente la distancia de $0$ a la raíz más cercana del denominador, $x=\frac{\sqrt5-1}{2}$.

*Diagrama: **El radio de la serie de Fibonacci.** A la izquierda, los cocientes $F_{n+1}/F_n$, que saltan alrededor de $\varphi\approx1{,}618$ y se acercan. A la derecha, la función $x/(1-x-x^2)$ con su asíntota en $x\approx0{,}618$: el intervalo de convergencia termina justo donde la función explota.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-diagrama-10))

En los ejemplos, el radio coincide con la distancia del centro al punto más cercano donde la función «se rompe». Para $1/(1+x^2)$ no hay ningún punto real donde se rompa, y sin embargo $\sum(-1)^nx^{2n}$ tiene radio $1$: la razón son los ceros complejos $\pm i$ del denominador, a distancia $1$ del origen, como explica [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html).

## Qué pasa en los extremos del intervalo

En $|x-c|=R$ la fórmula de Cauchy-Hadamard da exactamente $1$ como «base» y no decide. Cada extremo es una serie numérica distinta y se estudia con los criterios de los capítulos [5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html) y [6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html). Las cuatro series de radio $1$ que siguen cubren todas las combinaciones.

**Ejemplo 9.8** (los cuatro casos). (a) $\sum_{n\ge0}x^n$: en $x=1$ suma $1+1+\cdots$ y en $x=-1$ oscila; los términos no tienden a $0$ en ninguno. Intervalo $(-1,1)$.

(b) $\sum_{n\ge1}x^n/n$: en $x=1$ es la armónica, divergente; en $x=-1$ es $-1+\frac12-\frac13+\cdots$, convergente por el criterio de Leibniz del [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html). Intervalo $[-1,1)$.

(c) $\sum_{n\ge1}(-1)^{n+1}x^n/n$: es la anterior con $x$ cambiado por $-x$. En $x=1$ es $1-\frac12+\frac13-\cdots$, convergente; en $x=-1$ es menos la armónica. Intervalo $(-1,1]$.

(d) $\sum_{n\ge1}x^n/n^2$: en $x=\pm1$, $|a_nx^n|=1/n^2$, y la serie $p$ con $p=2$ converge. Intervalo $[-1,1]$.

*Diagrama: **Mismo radio, cuatro intervalos.** Para cada serie de radio $1$, su intervalo sobre la recta con extremos cerrados (círculo lleno) o abiertos (círculo vacío) y el criterio que decide en cada extremo: términos que no tienden a $0$, armónica, Leibniz o serie $p$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-diagrama-5))

Un hecho general sí se puede decir: si la serie converge **absolutamente** en un extremo, converge absolutamente en el otro, porque $|a_n(c+R-c)^n|=|a_n(c-R-c)^n|=|a_n|R^n$. Por eso, cuando un extremo converge y el otro diverge, como en (b) y (c), la convergencia en el extremo bueno es siempre condicional.

> **Laboratorio interactivo: Lado a lado, Σ xⁿ/n en x = 1 y en x = −1: mira una suma crecer sin fin y la otra estabilizarse**
>
> Sube el número de términos $N$ (hasta 5000, en escala logarítmica). A la izquierda, las sumas parciales en $x=1$, que siguen la curva $\ln N+\gamma$ y nunca se detienen; a la derecha, las de $x=-1$, que saltan alrededor de $-\ln2$ con saltos cada vez más chicos. La lectura compara las dos sumas y la cota de Leibniz $1/(N+1)$.
>
> Izquierda: x = 1, la armónica. Derecha: x = −1, la armónica alternada cambiada de signo. Las dos son la misma serie de potencias en los dos extremos de su intervalo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-lab-4

### Práctica (en la terminal): El radio con SymPy y los extremos sumados con NumPy

Vas a pedirle a SymPy el radio de cinco series del capítulo con el criterio de la razón, a preguntarle si converge en cada extremo y a sumar un millón de términos en cada uno. Trabaja en la carpeta `sucesiones` del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), con el entorno activado:

```
# Windows
cd $HOME\sucesiones
.venv\Scripts\activate

# macOS y Linux
cd ~/sucesiones
source .venv/bin/activate
```

1. Guarda este programa como `radios.py` dentro de `sucesiones`.

```
"""Radio de convergencia con SymPy y los extremos sumados con NumPy.

Uso: python radios.py
"""
import numpy as np
import sympy as sp

n = sp.symbols("n", integer=True, positive=True)

series = {
    "x^n": sp.Integer(1),
    "x^n/n": 1 / n,
    "x^n/n^2": 1 / n**2,
    "(-1)^(n+1) x^n/n": (-1) ** (n + 1) / n,
    "x^n/(n 2^n)": 1 / (n * 2**n),
}

k = np.arange(1, 10**6 + 1, dtype=float)
for nombre, a in series.items():
    R = sp.limit(sp.Abs(a / a.subs(n, n + 1)), n, sp.oo)
    print(f"{nombre:17} R = {R}")
    for extremo in (R, -R):
        termino = sp.simplify(a * extremo**n)
        converge = sp.Sum(termino, (n, 1, sp.oo)).is_convergent()
        f = sp.lambdify(n, termino, "numpy")
        S = np.cumsum(f(k) * np.ones_like(k))
        print(f"  x = {str(extremo):2}  SymPy: {'converge' if converge else 'diverge '}"
              f"  S(100) = {S[99]:10.6f}  S(10^4) = {S[9999]:12.6f}  S(10^6) = {S[-1]:14.6f}")
```

2. Córrelo:

```
# Windows
python radios.py

# macOS y Linux
python3 radios.py
```

En esta máquina, la salida fue:

```
x^n               R = 1
  x = 1   SymPy: diverge   S(100) = 100.000000  S(10^4) = 10000.000000  S(10^6) = 1000000.000000
  x = -1  SymPy: diverge   S(100) =   0.000000  S(10^4) =     0.000000  S(10^6) =       0.000000
x^n/n             R = 1
  x = 1   SymPy: diverge   S(100) =   5.187378  S(10^4) =     9.787606  S(10^6) =      14.392727
  x = -1  SymPy: converge  S(100) =  -0.688172  S(10^4) =    -0.693097  S(10^6) =      -0.693147
x^n/n^2           R = 1
  x = 1   SymPy: converge  S(100) =   1.634984  S(10^4) =     1.644834  S(10^6) =       1.644933
  x = -1  SymPy: converge  S(100) =  -0.822418  S(10^4) =    -0.822467  S(10^6) =      -0.822467
(-1)^(n+1) x^n/n  R = 1
  x = 1   SymPy: converge  S(100) =   0.688172  S(10^4) =     0.693097  S(10^6) =       0.693147
  x = -1  SymPy: diverge   S(100) =  -5.187378  S(10^4) =    -9.787606  S(10^6) =     -14.392727
x^n/(n 2^n)       R = 2
  x = 2   SymPy: diverge   S(100) =   5.187378  S(10^4) =     9.787606  S(10^6) =      14.392727
  x = -2  SymPy: converge  S(100) =  -0.688172  S(10^4) =    -0.693097  S(10^6) =      -0.693147
```

**Qué observar:** las cinco series tienen radio $1$ o $2$, y sin embargo cada una se comporta distinto en sus extremos: $x^n/n$ converge en $-1$ y diverge en $1$, y $(-1)^{n+1}x^n/n$ hace lo contrario. En los extremos que divergen, la suma de un millón de términos de la armónica apenas llega a $14{,}39$: sumar no basta para decidir, hace falta el criterio. La última serie, en $x=-2$, da $-0{,}693147$, que es $-\ln2$: la misma suma de la armónica alternada, porque $(-2)^n/(n2^n)=(-1)^n/n$.

## Convergencia uniforme en subintervalos cerrados

Dentro de $(c-R,c+R)$ la serie converge punto a punto. Para derivar, integrar o asegurar que la suma es continua, el [cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html) enseñó que hace falta algo más: convergencia uniforme. Una serie de potencias no siempre converge uniformemente en todo su intervalo abierto, pero sí en cualquier intervalo cerrado que se quede un poco adentro.

**Teorema 9.9** (convergencia uniforme en [c − r, c + r]). Si $0<r<R$, la serie $\sum a_n(x-c)^n$ converge uniformemente en $[c-r,c+r]$.

La idea: en el intervalo cerrado, cada término está dominado por su valor en el borde, $|a_n|r^n$, y esos números forman una serie convergente.

**Demostración · [Teorema 9.9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-unif).** Para $|x-c|\le r$, $|a_n(x-c)^n|\le|a_n|\,r^n=:M_n$. Como $r<R$, el [Teorema 9.3](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-radio) dice que la serie converge absolutamente en $x=c+r$, es decir, $\sum M_n<\infty$. El criterio M de Weierstrass del [cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html) da la convergencia uniforme en $[c-r,c+r]$.

∎

**Corolario 9.10** (la suma es continua). La función $f(x)=\sum a_n(x-c)^n$ es continua en $(c-R,c+R)$.

**Demostración · [Corolario 9.10](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-continua).** Sea $x_0$ con $|x_0-c|<R$ y sea $r$ con $|x_0-c|<r<R$. Las sumas parciales son polinomios, continuos, y convergen uniformemente en $[c-r,c+r]$ por el [Teorema 9.9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-unif). El límite uniforme de funciones continuas es continuo ([cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html)), así que $f$ es continua en $[c-r,c+r]$, y como $x_0$ está en el interior de ese intervalo, $f$ es continua en $x_0$.

∎

**Observación 9.11** (en el intervalo abierto puede fallar). La geométrica no converge uniformemente en $(-1,1)$. Su resto es $\frac{1}{1-x}-S_N(x)=\frac{x^{N+1}}{1-x}$, y para cada $N$ su supremo en $(-1,1)$ es $\infty$: por mucho que se sume, cerca de $x=1$ siempre hay puntos con error enorme. Es lo que mostró el laboratorio 2: el número de términos necesario para un error dado crece sin cota al acercarse al borde. La continuidad, en cambio, sí vale en todo el abierto, porque es una propiedad local.

*Diagrama: **Por qué el intervalo cerrado.** Arriba, el intervalo $(c-R,c+R)$ con un subintervalo $[c-r,c+r]$ sombreado: ahí cada término queda bajo $M_n=|a_n|r^n$, y $\sum M_n$ converge porque $c+r$ está dentro del radio. Abajo, el resto de la geométrica $x^{N+1}/(1-x)$ para $N=5$ y $N=20$: en $[-0{,}8;\,0{,}8]$ queda bajo una franja que se cierra, pero junto a $x=1$ sube sin límite.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-diagrama-6))

## Derivar e integrar término a término

Un polinomio se deriva término a término. Una serie de funciones cualquiera, no: el [cap. 8](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html) mostró que hace falta convergencia uniforme de las derivadas. Las series de potencias cumplen esa condición sin pedir nada, porque derivar no cambia el radio.

**Lema 9.12** (derivar e integrar no cambian el radio). Las series $\sum_{n\ge1}na_n(x-c)^{n-1}$ y $\sum_{n\ge0}\dfrac{a_n}{n+1}(x-c)^{n+1}$ tienen el mismo radio $R$ que $\sum a_n(x-c)^n$.

**Demostración · [Lema 9.12](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-mismo-radio).** Para $x\ne c$, multiplicar o dividir una serie por el número fijo $x-c$ no cambia su convergencia, así que basta comparar los coeficientes $na_n$ y $a_n/(n+1)$ con $a_n$ en la fórmula [(9.2)](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#eq:s09-ch). Como $\sqrt[n]{n}\to1$ y $\sqrt[n]{n+1}\to1$, y multiplicar una sucesión por otra positiva que tiende a $1$ no cambia su límite superior,

$$
\limsup\sqrt[n]{n|a_n|}=\limsup\sqrt[n]{|a_n|}=\limsup\sqrt[n]{\tfrac{|a_n|}{n+1}} .
$$

Los tres radios son iguales.

∎

**Teorema 9.13** (derivación e integración de una serie de potencias). Sea $f(x)=\sum a_n(x-c)^n$ con radio $R>0$. En $(c-R,c+R)$, $f$ es derivable y

$$
f'(x)=\sum_{n\ge1}na_n(x-c)^{n-1},\qquad\int_c^x f(t)\,dt=\sum_{n\ge0}\frac{a_n}{n+1}(x-c)^{n+1} .\tag{9.3}
$$

La idea: en un intervalo cerrado dentro del radio, la serie derivada converge uniformemente (mismo radio y [Teorema 9.9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-unif)), y eso es lo que pide el teorema general del cap. 8.

**Demostración · [Teorema 9.13](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-derivar).** Sea $x_0$ con $|x_0-c|<R$ y $r$ con $|x_0-c|<r<R$. En $I=[c-r,c+r]$, las sumas parciales $S_N$ son polinomios con derivadas $S_N'(x)=\sum_{n=1}^{N}na_n(x-c)^{n-1}$. Por el [Lema 9.12](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-mismo-radio) y el [Teorema 9.9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-unif), $S_N'$ converge uniformemente en $I$; además $S_N(c)=a_0$ converge. El teorema de derivación término a término del [cap. 8](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html) dice entonces que $S_N$ converge uniformemente en $I$ a una función derivable cuya derivada es el límite de $S_N'$. Esa función es $f$, y en $x_0$, que está en el interior de $I$, $f'(x_0)=\sum na_n(x_0-c)^{n-1}$.

Para la integral, $S_N\rightrightarrows f$ en el intervalo cerrado entre $c$ y $x$, y la integración término a término bajo convergencia uniforme ([cap. 8](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html)) da $\int_c^xf=\lim\int_c^xS_N=\sum\frac{a_n}{n+1}(x-c)^{n+1}$.

∎

Como $f'$ es otra serie de potencias con el mismo radio, se puede derivar otra vez, y otra. La consecuencia es enorme.

**Corolario 9.14** (los coeficientes son las derivadas). La suma $f$ de una serie de potencias con $R>0$ tiene derivadas de todos los órdenes en $(c-R,c+R)$, y

$$
a_n=\frac{f^{(n)}(c)}{n!}\qquad\text{para todo }n\ge0 .
$$

En particular, si dos series de potencias centradas en $c$ coinciden en un intervalo alrededor de $c$, sus coeficientes son iguales.

**Demostración · [Corolario 9.14](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-coef).** Derivando $k$ veces con [(9.3)](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#eq:s09-deriv), $f^{(k)}(x)=\sum_{n\ge k}n(n-1)\cdots(n-k+1)\,a_n(x-c)^{n-k}$. En $x=c$ solo sobrevive el término $n=k$, que vale $k!\,a_k$. Si dos series coinciden cerca de $c$, sus sumas tienen las mismas derivadas en $c$, y por la fórmula, los mismos coeficientes.

∎

Es decir, toda serie de potencias es la serie de Taylor de su suma: el puente al [cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html). Con el teorema se fabrica una familia entera de series a partir de la geométrica.

**Ejemplo 9.15** (hijas de la geométrica). (a) Derivando [(9.1)](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#eq:s09-geom): $\dfrac{1}{(1-x)^2}=\sum_{n\ge1}nx^{n-1}$ para $|x|<1$. Multiplicando por $x$ y evaluando en $x=\frac12$: $\sum n/2^n=\frac{1/2}{(1/2)^2}=2$.

(b) Integrando de $0$ a $x$: $\int_0^x\frac{dt}{1-t}=-\ln(1-x)$, así que

$$
-\ln(1-x)=\sum_{n\ge1}\frac{x^n}{n},\qquad|x|<1 .\tag{9.4}
$$

(c) Cambiando $x$ por $-x$ en (b): $\ln(1+x)=\sum_{n\ge1}(-1)^{n+1}\dfrac{x^n}{n}$ para $|x|<1$.

(d) Cambiando $x$ por $-t^2$ en la geométrica, $\frac{1}{1+t^2}=\sum(-1)^nt^{2n}$, e integrando de $0$ a $x$:

$$
\arctan x=\sum_{n\ge0}(-1)^n\frac{x^{2n+1}}{2n+1}=x-\frac{x^3}{3}+\frac{x^5}{5}-\cdots,\qquad|x|<1 .\tag{9.5}
$$

*Diagrama: **El árbol de la geométrica.** En el centro, $1/(1-x)=\sum x^n$. Las flechas son operaciones con su serie: derivar da $1/(1-x)^2$; integrar da $-\ln(1-x)$; cambiar $x$ por $-x$ e integrar da $\ln(1+x)$; cambiar $x$ por $-x^2$ e integrar da $\arctan x$. Evaluar $-\ln(1-x)$ en $x=1/2$ da la serie rápida de $\ln2$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-diagrama-7))

La fórmula [(9.4)](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#eq:s09-log) en $x=\frac12$ da el resultado práctico del capítulo: $-\ln\frac12=\ln2$, y entonces

$$
\ln2=\sum_{k\ge1}\frac{1}{k\,2^k}=\frac12+\frac18+\frac1{24}+\frac1{64}+\cdots\tag{9.6}
$$

¿Cuántos términos hacen falta? El resto después de $n$ términos se acota con una geométrica:

$$
R_n=\sum_{k>n}\frac{1}{k\,2^k}<\frac{1}{(n+1)2^{n+1}}\Bigl(1+\frac12+\frac14+\cdots\Bigr)=\frac{1}{(n+1)\,2^{n}} .
$$

Cada término divide el error entre algo más de $2$, así que cada decimal cuesta unos $\log_2 10\approx3{,}3$ términos. Con 10 términos la suma es $0{,}693064\ldots$; con 17 ya da seis decimales correctos, $0{,}693147$, y con 30, diez decimales. La armónica alternada del [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html), con error cercano a $1/(2n)$, necesita alrededor de un millón de términos para los mismos seis decimales.

*Diagrama: **Dos series para ln 2.** El error después de $n$ términos, en escala logarítmica, para $n$ de 1 a 30. La armónica alternada (rosa) baja como $1/(2n)$ y apenas se mueve; la serie $\sum1/(k2^k)$ (azul) cae en línea recta, un decimal cada tres términos. La línea verde marca $0{,}5\cdot10^{-6}$: la serie rápida la cruza en $n=17$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-diagrama-8))

> **En la práctica.** **Funciones generatrices.** En combinatoria y en ciencias de la computación, una sucesión de conteo $(c_n)$ se guarda en la serie $\sum c_nx^n$, su **función generatriz** (*generating function*). La recurrencia de Fibonacci se convierte en la fracción $x/(1-x-x^2)$, y el radio $1/\varphi$ dice que $F_n$ crece como $\varphi^n$. La OEIS (*On-Line Encyclopedia of Integer Sequences*, la enciclopedia en línea de sucesiones de enteros) [anota](https://oeis.org/A000045) la función generatriz de cada sucesión, y SymPy recupera los coeficientes con `series` o los expande con `sympy.fps` (*formal power series*). El análisis de algoritmos usa el radio para estimar cuánto crecen los costos, sin resolver la recurrencia.

## El teorema de Abel y la suma de ln 2

Dentro del radio, la serie [(9.4)](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#eq:s09-log) cambiada de signo es $\ln(1+x)$. En $x=1$ la serie converge, por Leibniz, a algún número $S$. Pero el [Teorema 9.13](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-derivar) solo habla de $|x|<1$: nada garantiza todavía que $S$ sea $\ln2$. El teorema de Abel cierra ese hueco: si la serie converge en el extremo, la función llega a ese valor con continuidad.

**Teorema 9.16** (teorema de Abel). Si $\sum_{n\ge0}a_n$ converge a $S$, entonces la serie $f(x)=\sum a_nx^n$ converge para $|x|<1$ y

$$
\lim_{x\to1^-}f(x)=S .
$$

La idea: la suma por partes (la herramienta del criterio de Abel del [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html)) escribe $f(x)-S$ como un promedio ponderado de los errores $s_n-S$ de las sumas parciales; los primeros pesan poco cuando $x$ está cerca de $1$ y los demás ya son chicos.

**Demostración · [Teorema 9.16](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-abel).** Los términos $a_n$ tienden a $0$ y están acotados, así que el radio es al menos $1$ por el [Lema 9.2](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-lema-geom). Sean $s_n=a_0+\dots+a_n$ y $s_{-1}=0$. Para $0<x<1$, como $a_n=s_n-s_{n-1}$,

$$
\sum_{n=0}^{N}a_nx^n=\sum_{n=0}^{N}s_nx^n-\sum_{n=0}^{N}s_{n-1}x^n=(1-x)\sum_{n=0}^{N-1}s_nx^n+s_Nx^N .
$$

Las $s_n$ están acotadas, así que $s_Nx^N\to0$, y al hacer $N\to\infty$ queda $f(x)=(1-x)\sum_{n\ge0}s_nx^n$. Como $(1-x)\sum x^n=1$, también $S=(1-x)\sum Sx^n$, y restando:

$$
f(x)-S=(1-x)\sum_{n\ge0}(s_n-S)\,x^n .
$$

Sea $\varepsilon>0$. Hay $N$ con $|s_n-S|<\varepsilon/2$ para $n>N$. Separando la suma en $n\le N$ y $n>N$, y llamando $K=\sum_{n=0}^{N}|s_n-S|$:

$$
|f(x)-S|\le(1-x)K+(1-x)\frac{\varepsilon}{2}\sum_{n>N}x^n\le(1-x)K+\frac{\varepsilon}{2} .
$$

Si $1-\frac{\varepsilon}{2K+1}<x<1$, el primer sumando es menor que $\varepsilon/2$, y $|f(x)-S|<\varepsilon$.

∎

*Diagrama: **La demostración de Abel en cuatro pasos.** Suma por partes: $f(x)=(1-x)\sum s_nx^n$. Restar $S$: $f(x)-S=(1-x)\sum(s_n-S)x^n$. Partir la suma en una cabeza finita, $n\le N$, que se aplasta con el factor $1-x$, y una cola donde $|s_n-S|<\varepsilon/2$, que suma a lo sumo $\varepsilon/2$. Concluir: $|f(x)-S|<\varepsilon$ cerca de $x=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-diagrama-9))

**Corolario 9.17** (la suma de la armónica alternada)

$$
1-\frac12+\frac13-\frac14+\cdots=\ln2,\qquad1-\frac13+\frac15-\frac17+\cdots=\frac{\pi}{4} .
$$

**Demostración · [Corolario 9.17](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-ln2).** Para $|x|<1$, $\ln(1+x)=\sum(-1)^{n+1}x^n/n$ (ejemplo de la sección anterior). La serie numérica $\sum(-1)^{n+1}/n$ converge por Leibniz, así que, por el [Teorema 9.16](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-abel), su suma es $\lim_{x\to1^-}\ln(1+x)=\ln2$, porque el logaritmo es continuo en $2$. Igual con [(9.5)](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#eq:s09-arctan): $\sum(-1)^n/(2n+1)$ converge por Leibniz y su suma es $\lim_{x\to1^-}\arctan x=\arctan1=\pi/4$.

∎

Niels Henrik Abel probó el teorema en 1826, en su trabajo sobre la serie binomial. La recíproca es falsa: $\sum(-1)^nx^n=\frac1{1+x}\to\frac12$ cuando $x\to1^-$, pero $\sum(-1)^n=1-1+1-\cdots$ diverge. Los teoremas que agregan una condición sobre los $a_n$ para que la recíproca valga se llaman **tauberianos** (*Tauberian theorems*), por Alfred Tauber, que en 1897 probó el primero.

> **Laboratorio interactivo: Acerca x a 1 por la izquierda en Σ (−1)ⁿ⁺¹ xⁿ/n y mira el valor de la función acercarse a ln 2: el teorema de Abel**
>
> Mueve $x$ hacia $1$ con el deslizador (de $0$ a $0{,}9999$) y elige cuántos términos sumar. La curva azul es $\ln(1+x)$ y los puntos naranjas, la suma parcial de la serie en ese $x$. La lectura da $f(x)$, la distancia $\ln2-f(x)$, que baja como $(1-x)/2$, y lo que pasa justo en $x=1$, donde la serie numérica converge a $\ln2$ por Leibniz. Prueba también la serie $\sum(-1)^nx^n$, donde el límite existe y la serie en $1$ no.
>
> Desliza x hacia la derecha: el valor de la función se acerca al punto verde. El deslizador avanza en escala logarítmica de 1 − x, para que puedas llegar a 0,9999.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#09-lab-5

El teorema de Abel no hace más rápida la serie: para tres decimales de $\ln2$, la función $\ln(1+x)$ necesita $x\ge0{,}999$ (allí la distancia a $\ln2$ es $0{,}0005$), y la armónica alternada, cerca de mil términos. Para calcular, la serie que sirve es [(9.6)](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#eq:s09-ln2-rapida); el teorema de Abel sirve para **saber** a qué converge la lenta.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Halla el radio y el intervalo de convergencia de $\sum_{n\ge1}\dfrac{(x-2)^n}{n\,3^n}$.

**Pista.** Razón de los coeficientes: $\frac{n\,3^n}{(n+1)3^{n+1}}\to\frac13$. En los extremos, $x-2=\pm3$.

**Solución.** $R=3$. En $x=5$ queda $\sum1/n$, divergente; en $x=-1$, $\sum(-1)^n/n$, convergente por Leibniz. El intervalo es $[-1,5)$.

**Ejercicio 9.2** ★☆☆. Halla el radio de $\sum n^2x^n$ y de $\sum\dfrac{n^n}{n!}x^n$.

**Pista.** Para la segunda, el cociente es $\left(1+\frac1n\right)^n$, cuyo límite es del [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html).

**Solución.** La primera tiene $R=1$, porque $\sqrt[n]{n^2}\to1$. En la segunda, $\frac{a_{n+1}}{a_n}=\frac{(n+1)^{n+1}}{(n+1)!}\cdot\frac{n!}{n^n}=\left(1+\frac1n\right)^n\to e$, así que $R=1/e$.

**Ejercicio 9.3** ★☆☆. Usa la serie $\sum nx^{n-1}=\frac1{(1-x)^2}$ para calcular $\sum_{n\ge1}\dfrac{n}{3^n}$.

**Pista.** Multiplica por $x$ y evalúa en $x=1/3$.

**Solución.** $\sum nx^n=\frac{x}{(1-x)^2}$; en $x=\frac13$ vale $\frac{1/3}{4/9}=\frac34$.

**Ejercicio 9.4** ★★☆. Halla el radio de $\sum a_nx^n$ con $a_n=2^n$ si $n$ es par y $a_n=5^n$ si $n$ es impar. ¿Qué dice el criterio de la razón?

**Pista.** $\sqrt[n]{|a_n|}$ toma solo dos valores.

**Solución.** $\sqrt[n]{|a_n|}$ vale $2$ o $5$; el límite superior es $5$ y $R=\frac15$. Los cocientes $a_{n+1}/a_n$ valen $5^{n+1}/2^n\to\infty$ o $2^{n+1}/5^n\to0$: no tienen límite y la razón no decide.

**Ejercicio 9.5** ★★☆. Prueba que $\sum_{n\ge1}\dfrac{x^n}{n^2}$ converge uniformemente en todo $[-1,1]$, aunque el [Teorema 9.9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-unif) solo lo garantiza en $[-r,r]$ con $r<1$.

**Pista.** Criterio M con $M_n=1/n^2$.

**Solución.** Para $|x|\le1$, $|x^n/n^2|\le1/n^2$ y $\sum1/n^2$ converge: el criterio M del [cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html) da convergencia uniforme en $[-1,1]$, incluidos los extremos. Es el caso de convergencia absoluta en los extremos.

**Ejercicio 9.6** ★★☆. ¿Cuántos términos de $\sum1/(k2^k)$ garantizan ocho decimales de $\ln2$ con la cota $R_n<\frac{1}{(n+1)2^n}$?

**Pista.** Busca el menor $n$ con $\frac{1}{(n+1)2^n}<0{,}5\cdot10^{-8}$.

**Solución.** Con $n=22$, $\frac{1}{23\cdot2^{22}}\approx1{,}04\cdot10^{-8}$, todavía grande; con $n=23$, $\frac{1}{24\cdot2^{23}}\approx4{,}97\cdot10^{-9}$, apenas por debajo de $5\cdot10^{-9}$. Basta $n=23$. El error real con 23 términos es $4{,}78\cdot10^{-9}$: la cota es casi exacta.

**Ejercicio 9.7** ★★☆. Escribe $\dfrac{1}{(1+x)^2}$ como serie de potencias en $0$ y di su radio.

**Pista.** Deriva $\frac{1}{1+x}=\sum(-1)^nx^n$.

**Solución.** $-\frac{1}{(1+x)^2}=\sum_{n\ge1}(-1)^nnx^{n-1}$, así que $\frac{1}{(1+x)^2}=\sum_{n\ge0}(-1)^n(n+1)x^n$, con $R=1$.

**Ejercicio 9.8** ★★★. (a) Prueba que $\sum_{n\ge1}\dfrac{x^n}{n(n+1)}$ converge en $[-1,1]$. (b) Calcula su suma en $(-1,1)$ y, con el teorema de Abel, el valor de $\sum\frac{1}{n(n+1)}$ por ese camino.

**Pista.** $\frac{1}{n(n+1)}=\frac1n-\frac1{n+1}$; usa [(9.4)](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#eq:s09-log) dos veces.

**Solución.** (a) $|x^n|/(n(n+1))\le1/n^2$. (b) Para $0<|x|<1$: $\sum\frac{x^n}{n}=-\ln(1-x)$ y $\sum\frac{x^n}{n+1}=\frac1x\left(-\ln(1-x)-x\right)$. Restando, $f(x)=1+\frac{(1-x)\ln(1-x)}{x}$. Cuando $x\to1^-$, $(1-x)\ln(1-x)\to0$, así que $f(x)\to1$, y por Abel $\sum\frac1{n(n+1)}=1$, como da la suma telescópica del [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html).

**Ejercicio 9.9** ★★★. Sea $f(x)=\sum_{n\ge0}a_nx^n$ con radio $R>0$. Prueba que si $f$ es par, todos los coeficientes impares son $0$.

**Pista.** $f(-x)=\sum(-1)^na_nx^n$ y usa la unicidad del [Corolario 9.14](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html#s09-coef).

**Solución.** $f(-x)=\sum(-1)^na_nx^n$ y $f(x)=f(-x)$ en $(-R,R)$. Por la unicidad de los coeficientes, $a_n=(-1)^na_n$ para todo $n$; si $n$ es impar, $a_n=-a_n$ y $a_n=0$.

## Con la IA

### Prompt para la IA: Practicar radios y extremos

```
Dame seis series de potencias, de dificultad creciente, para que yo halle el radio y el intervalo de convergencia. Incluye una donde el criterio de la razón no sirva y haga falta Cauchy-Hadamard, y una que converja en un extremo y diverja en el otro. No me des las respuestas: corrige mi razonamiento en cada extremo y dime qué criterio de series numéricas tenía que usar.
```

### Prompt para la IA: Revisar mi demostración del teorema de Abel

```
Voy a escribir con mis palabras la demostración del teorema de Abel. Revisa si justifico la suma por partes, por qué $s_Nx^N\to0$ y cómo elijo $x$ en función de $\varepsilon$. Señala cualquier paso donde use sin decirlo que $x<1$ o que las sumas parciales están acotadas.
```

## La idea clave

Dentro de su radio de convergencia, una serie de potencias se trata como un polinomio. El radio existe porque la convergencia en un punto se contagia, por comparación con la geométrica, a todos los puntos más cercanos al centro; se calcula con $1/R=\limsup\sqrt[n]{|a_n|}$, o con el cociente de coeficientes cuando tiene límite. En los extremos no hay regla: cada uno es una serie numérica. En cada intervalo cerrado interior la convergencia es uniforme, por el criterio M, y por eso la suma es continua y se deriva e integra término a término sin cambiar el radio. Así nacen de la geométrica $\ln(1+x)$, $\arctan x$ y la serie rápida de $\ln2$, y el teorema de Abel prueba que, si la serie converge en el borde, su valor es el límite de la función.

## Pruébate

### Pruébate

- **¿Qué tipo de conjunto es el dominio de convergencia de una serie de potencias?**
  Respuesta: Un intervalo centrado en $c$, con o sin sus extremos; puede ser solo $\{c\}$ o toda la recta.
- **¿Cuál es el radio de $\sum x^n/n^5$?**
  Respuesta: $1$: el exponente de $n$ no cambia el radio, porque $\sqrt[n]{n^5}\to1$.
- **¿Por qué se usa el límite superior en la fórmula de Cauchy-Hadamard?**
  Respuesta: Porque $\sqrt[n]{|a_n|}$ puede no tener límite, y el límite superior existe siempre.
- **¿Converge uniformemente la geométrica en $(-1,1)$?**
  Respuesta: No: el supremo del resto es infinito; converge uniformemente en cada $[-r,r]$ con $r<1$.
- **¿Qué relación hay entre los coeficientes y las derivadas de la suma?**
  Respuesta: $a_n=f^{(n)}(c)/n!$.
- **¿Qué agrega el teorema de Abel que no da el teorema de derivación?**
  Respuesta: El valor de la serie en el extremo: si converge allí, es el límite de la función desde adentro.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la suma de Abel de una serie divergente y por qué asigna el valor $1/2$ a $1-1+1-\cdots$?
   Pista: busca «Abel summation divergent series».
2. ¿Qué dice el teorema tauberiano de Hardy y Littlewood, y por qué fue tan difícil de probar?
   Pista: busca «Hardy Littlewood Tauberian theorem».
3. ¿Cómo se usa el radio de convergencia de una función generatriz para estimar el número de árboles binarios o de caminos en una red?
   Pista: busca «analytic combinatorics singularity analysis Flajolet».
4. ¿Qué es la fórmula BBP (Bailey, Borwein y Plouffe) y por qué permite calcular una cifra hexadecimal de π sin las anteriores?
   Pista: busca «Bailey Borwein Plouffe formula digit extraction».
5. ¿Qué es el método de Horner y por qué es la forma estándar de evaluar un polinomio truncado de una serie?
   Pista: busca «Horner's method polynomial evaluation».

## Para saber más

### Para saber más

- [Radius of convergence](https://en.wikipedia.org/wiki/Radius_of_convergence) · definición, fórmulas y ejemplos, en inglés
- [Cauchy-Hadamard theorem](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Hadamard_theorem) · el enunciado, su historia y la demostración, en inglés
- [Abel's theorem](https://en.wikipedia.org/wiki/Abel%27s_theorem) · el teorema, su demostración y aplicaciones, en inglés
- [Power Series and Functions (OpenStax Calculus 2)](https://openstax.org/books/calculus-volume-2/pages/6-1-power-series-and-functions) · intervalo de convergencia con ejercicios, en inglés
- [Properties of Power Series (OpenStax Calculus 2)](https://openstax.org/books/calculus-volume-2/pages/6-2-properties-of-power-series) · derivar e integrar término a término, en inglés
- [Power Series (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcII/PowerSeries.aspx) · ejemplos resueltos de radios y extremos, en inglés
- [Generating function](https://en.wikipedia.org/wiki/Generating_function) · funciones generatrices en combinatoria, en inglés
