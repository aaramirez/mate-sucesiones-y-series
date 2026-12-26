---
titulo: "Integrar y derivar término a término; el teorema de Weierstrass"
curso: "Sucesiones y series"
posicion: "Capítulo 08 de 10"
url: https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Integrar y derivar término a término; el teorema de Weierstrass

*Una serie de funciones es tentadora: si cada término se integra o se deriva fácil, ¿por qué no hacerlo con toda la serie a la vez? A veces funciona y da resultados preciosos, como ∫₀¹ x⁻ˣ dx = 1 + 1/2² + 1/3³ + …; a veces falla y da números falsos. Este capítulo dice cuándo el límite pasa bajo la integral y bajo la derivada, construye una función continua que no tiene derivada en ningún punto y demuestra, con los polinomios de Bernstein, que toda función continua en un intervalo cerrado se aproxima tanto como se quiera con polinomios. Los mismos polinomios dibujan las letras de las fuentes y las animaciones de una página web.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html.

El material de Matemática está en proceso de curado: puede tener errores.

## El límite de las integrales y la integral del límite

El hilo del curso es calcular $e$, $\pi$, $\sqrt2$ y $\ln2$ con procesos que no terminan. Muchas de esas cuentas tienen la misma forma: se conoce una serie para una función, se integra o se deriva término a término y se evalúa en un punto. El [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) obtiene así una serie rápida de $\ln2$, y el [cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html), las series de $\arctan$ que dan $\pi$. Antes de usar el truco hay que saber cuándo es legítimo, porque a veces no lo es.

En símbolos, la pregunta es si

$$
\lim_{n\to\infty}\int_a^b f_n(x)\,dx\overset{?}{=}\int_a^b\lim_{n\to\infty}f_n(x)\,dx .\tag{8.1}
$$

Las dos operaciones son límites (la integral de Riemann es un límite de sumas, como en el [capítulo 8 de Cálculo](https://aaramirez.github.io/mate-calculo/08-integral-definida.html)), y cambiar el orden de dos límites no es gratis.

> **Imagínalo así.** Imagina que empujas una pila de arena con una pala hacia la pared. Cada baldosa del piso, tarde o temprano, queda limpia; pero la arena no desaparece, se amontona contra la pared en una franja cada vez más angosta y más alta. Si miras baldosa por baldosa, el límite es un piso vacío. Si pesas la arena, sigue habiendo la misma cantidad. El peso de la arena es la integral, y el piso vacío es el límite puntual.

**Ejemplo 8.1** (la joroba que se escapa). Sea $f_n(x)=nx(1-x^2)^n$ en $[0,1]$. En $x=0$ y en $x=1$ vale $0$. Si $0<x<1$, con $q=1-x^2\in(0,1)$ queda $f_n(x)=x\cdot nq^n$, y $nq^n\to0$ (lo exponencial le gana a lo lineal, como en el [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html)). El límite puntual es la función $0$, cuya integral es $0$. Pero con el cambio $u=1-x^2$,

$$
\int_0^1 nx(1-x^2)^n\,dx=\frac{n}{2}\int_0^1u^n\,du=\frac{n}{2(n+1)}\longrightarrow\frac12 .
$$

El límite de las integrales es $\tfrac12$; la integral del límite es $0$.

*Diagrama: **La joroba que se escapa.** $nx(1-x^2)^n$ para $n=1$, $5$, $20$ y $100$, con el área sombreada. Las jorobas se angostan, crecen y se corren hacia el 0. La tabla da el área, $n/(2(n+1))$, que tiende a $\tfrac12$ aunque cada punto termina en 0.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-diagrama-1))

¿Qué falló? La convergencia no es uniforme: el máximo de $f_n$, en $x=1/\sqrt{2n+1}$, crece como $\sqrt{n/(2e)}$. En el lenguaje del [cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html), $\|f_n-0\|_\infty\to\infty$. Es la arena amontonándose contra la pared.

> **Laboratorio interactivo: La joroba que se escapa: n x (1 − x²)ⁿ tiende a 0 en cada punto, pero mira su área quedarse cerca de 1/2 al subir n**
>
> Mueve $n$ o pulsa «Animar». La curva y su área sombreada están arriba; abajo, el área contra $n$, que se acerca a $\tfrac12$. Elige un punto $x$ y lee cómo $f_n(x)$ baja a cero. Cambia a $x(1-x^2)^n$, sin el factor $n$: esa sí converge uniformemente, y su área también va a cero.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-lab-3

## Integración término a término bajo convergencia uniforme

Si la convergencia es uniforme, la arena no puede amontonarse: toda la gráfica de $f_n$ está dentro de una banda de alto $\|f_n-f\|_\infty$ alrededor de $f$, y el área entre las dos curvas cabe en un rectángulo de ese alto.

**Teorema 8.2** (el límite uniforme pasa bajo la integral). Si las $f_n$ son continuas en $[a,b]$ y $f_n\rightrightarrows f$ en $[a,b]$, entonces $f$ es integrable y

$$
\lim_{n\to\infty}\int_a^b f_n(x)\,dx=\int_a^b f(x)\,dx .\tag{8.2}
$$

Más aún, $F_n(x)=\int_a^x f_n$ converge uniformemente a $F(x)=\int_a^x f$ en $[a,b]$.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-integral).** Por el teorema del límite uniforme del [cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html), $f$ es continua en $[a,b]$, y toda continua en un intervalo cerrado es integrable ([capítulo 8 de Cálculo](https://aaramirez.github.io/mate-calculo/08-integral-definida.html)). Sea $M_n=\|f_n-f\|_\infty$. Por la monotonía de la integral, para todo $x\in[a,b]$,

$$
|F_n(x)-F(x)|=\left|\int_a^x\bigl(f_n(t)-f(t)\bigr)dt\right|\le\int_a^x|f_n(t)-f(t)|\,dt\le(x-a)M_n\le(b-a)M_n .
$$

La cota no depende de $x$ y tiende a $0$: $F_n\rightrightarrows F$. Con $x=b$ sale [(8.2)](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#eq:s08-integral).

∎

*Diagrama: **Por qué pasa el límite.** La función $f$ (azul), una $f_n$ (naranja punteada) y, sombreada, el área entre las dos. Como $|f_n-f|\le M_n$ en todo $[a,b]$, esa área cabe en un rectángulo de base $b-a$ y alto $M_n$. A la derecha, la cadena de desigualdades.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-diagrama-2))

El teorema vale igual si las $f_n$ son solo integrables (no necesariamente continuas): el límite uniforme sigue siendo integrable, y la demostración es la misma una vez probado eso, que está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html). Para series, aplicado a las sumas parciales, da el resultado que se usa en la práctica.

**Corolario 8.3** (integrar una serie término a término). Si las $g_k$ son continuas en $[a,b]$ y $\sum g_k$ converge uniformemente en $[a,b]$ (por ejemplo, por el criterio M), entonces

$$
\int_a^b\sum_{k=1}^{\infty}g_k(x)\,dx=\sum_{k=1}^{\infty}\int_a^b g_k(x)\,dx .
$$

**Ejemplo 8.4** (el «sueño del estudiante»). En 1697 Johann Bernoulli calculó

$$
\int_0^1x^{-x}\,dx=\sum_{n=1}^{\infty}\frac{1}{n^n}=1+\frac{1}{2^2}+\frac{1}{3^3}+\dots\tag{8.3}
$$

La igualdad parece un error de principiante (por eso el nombre, en inglés *sophomore's dream*), y es cierta. Se escribe $x^{-x}=e^{-x\ln x}$ y se usa la serie de la exponencial:

$$
x^{-x}=\sum_{k=0}^{\infty}\frac{(-x\ln x)^k}{k!}\qquad(0<x\le1).
$$

En $(0,1]$ se cumple $0\le-x\ln x\le1/e$ (el máximo está en $x=1/e$), así que cada término está acotado por $M_k=e^{-k}/k!$, y $\sum M_k=e^{1/e}$ converge. Completando cada término con su límite en $x=0$, el criterio M da convergencia uniforme en $[0,1]$, y el [Corolario 8.3](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-serie-int) permite integrar término a término. Con el cambio $x=e^{-t/(k+1)}$ y la función gamma del [capítulo 12 de Cálculo](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html), $\int_0^1(-x\ln x)^k\,dx=\dfrac{k!}{(k+1)^{k+1}}$. Al dividir por $k!$ y sumar sale [(8.3)](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#eq:s08-sueno).

La serie converge rapidísimo. Si $n\ge N+1$, entonces $n^{-n}\le(N+1)^{-n}$, y el resto después de $N$ términos es menor que la geométrica $\dfrac{(N+1)^{-(N+1)}}{1-1/(N+1)}=\dfrac{(N+1)^{-N}}{N}$. Con siete términos el error es menor que $7\cdot10^{-8}$: la integral vale $1{,}2912859970\ldots$, y la cuenta a mano llega a seis decimales.

*Diagrama: **El sueño del estudiante.** A la izquierda, $x^{-x}$ en $[0,1]$: arranca en 1, sube hasta $e^{1/e}\approx1{,}4447$ en $x=1/e$ y vuelve a 1. A la derecha, las sumas parciales de $\sum n^{-n}$ y la cota del resto: naranja mientras supera $0{,}5\cdot10^{-6}$, verde cuando garantiza el sexto decimal.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-diagrama-3))

> **En la práctica.** **Derivar bajo la esperanza.** En aprendizaje automático se entrenan modelos estimando el gradiente de un promedio, por ejemplo de una pérdida sobre datos aleatorios, con el promedio del gradiente. Eso es intercambiar una derivada con una integral, la misma pregunta de este capítulo. Bibliotecas como PyTorch lo hacen sin preguntar, y la justificación matemática es un teorema de intercambio de límites: la versión que necesita convergencia uniforme es la de aquí; la que se usa con variables aleatorias es la **convergencia dominada** (*dominated convergence*) de la [Teoría de la medida](https://aaramirez.github.io/medida/07-teoremas-de-convergencia.html), que pide una función integrable que acote a todas las $f_n$ y no pide convergencia uniforme.

## Derivación término a término: la hipótesis sobre las derivadas

Con las derivadas, la convergencia uniforme de las funciones no basta. Dos ejemplos lo muestran.

**Ejemplo 8.5** (dos contraejemplos). (a) $f_n(x)=\dfrac{\operatorname{sen}(nx)}{\sqrt n}$ en $\mathbb{R}$: $\|f_n\|_\infty=1/\sqrt n\to0$, así que $f_n\rightrightarrows0$, cuya derivada es $0$. Pero $f_n'(x)=\sqrt n\cos(nx)$, y en $x=0$ vale $\sqrt n\to\infty$. Las funciones se aplanan y sus pendientes se disparan.

(b) $f_n(x)=\sqrt{x^2+1/n}$ en $[-1,1]$: cada $f_n$ es derivable, y $0\le f_n(x)-|x|=\dfrac{1/n}{\sqrt{x^2+1/n}+|x|}\le\dfrac{1}{\sqrt n}$. Entonces $f_n\rightrightarrows|x|$, que no es derivable en $0$.

*Diagrama: **Converger uniformemente no basta para derivar.** A la izquierda, $\operatorname{sen}(nx)/\sqrt n$ con $n=4$ y $n=64$: la altura baja, pero la pendiente en el origen sube a $\sqrt{64}=8$. A la derecha, $\sqrt{x^2+1/n}$ para $n=1$, $4$ y $100$, curvas lisas que se pegan a $|x|$, que tiene una esquina.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-diagrama-4))

La hipótesis correcta va sobre las derivadas: hay que pedir que **ellas** converjan uniformemente, y que la sucesión converja al menos en un punto (sumar una constante $c_n$ no cambia las derivadas, así que sin ese punto $f_n=n$ sería un contraejemplo).

**Teorema 8.6** (derivar el límite). Sean $f_n$ con derivada continua en $[a,b]$. Si $f_n'\rightrightarrows g$ en $[a,b]$ y $(f_n(x_0))$ converge para algún $x_0\in[a,b]$, entonces $(f_n)$ converge uniformemente en $[a,b]$ a una función $f$ derivable, con $f'=g$. Es decir,

$$
\Bigl(\lim_{n\to\infty}f_n\Bigr)'=\lim_{n\to\infty}f_n' .
$$

La idea: el teorema fundamental del cálculo escribe cada $f_n$ como su valor en $x_0$ más la integral de su derivada. La integral pasa al límite por el [Teorema 8.2](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-integral), y el teorema fundamental, usado al revés, deriva el resultado.

**Demostración · [Teorema 8.6](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-derivada).** Sea $L=\lim f_n(x_0)$. Por el teorema fundamental ([capítulo 9 de Cálculo](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html)), para todo $x\in[a,b]$

$$
f_n(x)=f_n(x_0)+\int_{x_0}^{x}f_n'(t)\,dt .
$$

Define $f(x)=L+\int_{x_0}^{x}g(t)\,dt$; la integral existe porque $g$, límite uniforme de continuas, es continua. Entonces

$$
|f_n(x)-f(x)|\le|f_n(x_0)-L|+\left|\int_{x_0}^{x}\bigl(f_n'-g\bigr)\right|\le|f_n(x_0)-L|+(b-a)\|f_n'-g\|_\infty ,
$$

una cota que no depende de $x$ y tiende a $0$: $f_n\rightrightarrows f$. Como $g$ es continua, la primera parte del teorema fundamental da que $f$ es derivable con $f'(x)=g(x)$.

∎

El teorema sigue valiendo si las $f_n$ son solo derivables, sin derivada continua; la demostración usa entonces el teorema del valor medio en lugar de la integral y es más larga. Para series:

**Corolario 8.7** (derivar una serie término a término). Si las $g_k$ tienen derivada continua en $[a,b]$, $\sum g_k'$ converge uniformemente en $[a,b]$ y $\sum g_k(x_0)$ converge en algún punto, entonces $\sum g_k$ converge uniformemente, su suma es derivable y $\Bigl(\sum g_k\Bigr)'=\sum g_k'$.

**Ejemplo 8.8** (cuándo sí y cuándo no). $G(x)=\sum_{k\ge1}\dfrac{\operatorname{sen}(kx)}{k^3}$: la serie de derivadas, $\sum\dfrac{\cos(kx)}{k^2}$, converge uniformemente en $\mathbb{R}$ por el criterio M. Entonces $G$ es derivable y $G'(x)=\sum\cos(kx)/k^2$ en todo punto.

$S(x)=\sum_{k\ge1}\dfrac{\operatorname{sen}(kx)}{k^2}$, la del [cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html), es continua, pero la serie derivada $\sum\cos(kx)/k$ ni siquiera converge en $x=0$: el corolario no se aplica, y en efecto $S$ no es derivable en $x=0$.

Con la exponencial todo funciona: en cada $[-r,r]$ la serie $\sum x^k/k!$ y la de sus derivadas, que es ella misma, convergen uniformemente por el criterio M, y así $(e^x)'=e^x$ sale de la serie. El [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) lo convierte en una regla general para series de potencias.

*Diagrama: **¿Se puede intercambiar el límite?** Con la integral en $[a,b]$: si hay convergencia uniforme, sí; si no, la convergencia dominada de la Teoría de la medida puede salvarlo; si tampoco, puede fallar, como la joroba. Con la derivada: hace falta la convergencia uniforme de las derivadas y la convergencia en un punto; la de las funciones sola no alcanza.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-diagrama-5))

## Una función continua que no es derivable en ningún punto (Weierstrass)

Hasta mediados del siglo XIX se suponía que una función continua es derivable salvo en algunos puntos aislados, como $|x|$ en su esquina. El 18 de julio de 1872 Karl Weierstrass presentó en la Academia de Ciencias de Berlín un contraejemplo:

$$
W(x)=\sum_{k=0}^{\infty}a^k\cos(b^k\pi x),\tag{8.4}
$$

con $0<a<1$ y $b$ un entero impar tal que $ab>1+\tfrac32\pi$. En 1916 G. H. Hardy probó que basta $ab\ge1$; los laboratorios usan $a=\tfrac12$ y $b=3$.

Que $W$ es continua sale del [cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html): $|a^k\cos(b^k\pi x)|\le a^k$, la serie geométrica $\sum a^k$ converge, y por el criterio M la serie converge uniformemente a una función continua. Que no es derivable en ningún punto se ve en la serie de derivadas: el término $k$ tiene pendientes de tamaño $(ab)^k\pi$, que **crecen**. Cada término agrega ondas más finas y más empinadas que las anteriores, y en el límite la gráfica tiene picos a todas las escalas.

*Diagrama: **El zoom no la alisa.** La función de Weierstrass con $a=\tfrac12$ y $b=3$ en $[-1,1]$, y dos acercamientos alrededor de $x=0{,}3$, de 9 y de 81 aumentos. Una función derivable se vería cada vez más como una recta; esta se ve igual de quebrada a cualquier escala.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-diagrama-6))

> **Laboratorio interactivo: Suma términos de la función de Weierstrass y haz zoom: la gráfica nunca se alisa**
>
> Sube el número de términos $K$ y mueve el zoom, que acerca la ventana de a tres aumentos alrededor del punto que elijas. Con $K$ fijo, la suma parcial es una suma finita de cosenos, derivable: si acercas lo suficiente, termina por verse lisa. La lectura dice desde qué zoom pasa eso; agrega términos y mira que el detalle reaparece. Mueve también $a$: con $ab<1$ la serie de derivadas converge y la función sí es derivable.
>
> La escala vertical se ajusta sola a la ventana. Compara z = 4 con K = 3 y con K = 14.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-lab-1

La demostración para $W$ es delicada. La idea se ve completa con una función de la misma familia, armada con dientes de sierra en lugar de cosenos. Sea $\varphi(x)=|x|$ en $[-1,1]$, extendida a $\mathbb{R}$ con período $2$. Entonces $|\varphi(s)-\varphi(t)|\le|s-t|$ para todo $s,t$, y $\varphi$ es lineal en cada intervalo que no contiene un entero.

**Teorema 8.9** (continua y sin derivada en ningún punto). La función $f(x)=\displaystyle\sum_{n=0}^{\infty}\left(\frac34\right)^n\varphi(4^nx)$ es continua en $\mathbb{R}$ y no es derivable en ningún punto.

La idea: se elige un incremento $\delta_m$ tan chico que el término $m$ sea lineal entre $x$ y $x+\delta_m$, con pendiente $3^m$. Los términos anteriores aportan menos que eso en total, y los posteriores no aportan nada, porque su período cabe un número entero de veces en $\delta_m$.

**Demostración · [Teorema 8.9](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-sierra).** *Continuidad.* $0\le(3/4)^n\varphi(4^nx)\le(3/4)^n$ y $\sum(3/4)^n=4$: por el criterio M y el teorema del límite uniforme del [cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html), $f$ es continua.

*Sin derivada.* Fija $x$ y $m\ge1$. Toma $\delta_m=\pm\tfrac12\,4^{-m}$, con el signo elegido para que no haya un entero estrictamente entre $4^mx$ y $4^m(x+\delta_m)$; es posible porque esos dos números distan $\tfrac12$. Define

$$
\gamma_n=\frac{\varphi\bigl(4^n(x+\delta_m)\bigr)-\varphi(4^nx)}{\delta_m}.
$$

- Si $n>m$, $4^n\delta_m=\pm\tfrac12\,4^{n-m}$ es un entero par, un múltiplo del período: $\gamma_n=0$.
- Si $n=m$, $\varphi$ es lineal con pendiente $\pm1$ entre $4^mx$ y $4^mx\pm\tfrac12$ (no hay enteros en medio): $|\gamma_m|=4^m$.
- Si $n<m$, $|\gamma_n|\le\dfrac{4^n|\delta_m|}{|\delta_m|}=4^n$.

Entonces

$$
\left|\frac{f(x+\delta_m)-f(x)}{\delta_m}\right|=\left|\sum_{n=0}^{m}\left(\frac34\right)^n\gamma_n\right|\ge3^m-\sum_{n=0}^{m-1}3^n=3^m-\frac{3^m-1}{2}=\frac{3^m+1}{2}.
$$

Cuando $m\to\infty$, $\delta_m\to0$ y el cociente incremental tiende a infinito en valor absoluto: no hay derivada en $x$. Como $x$ era cualquiera, $f$ no es derivable en ningún punto.

∎

*Diagrama: **La demostración con dientes de sierra.** Arriba, $\varphi$; debajo, los términos $(3/4)^n\varphi(4^nx)$ para $n=0$, $1$ y $2$, cada uno cuatro veces más rápido, tres cuartos más bajo y con pendiente $\pm3^n$. A la derecha, la suma. Abajo, la cuenta del cociente incremental con $\delta_m$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-diagrama-7))

> **Laboratorio interactivo: Achica h en la función de Weierstrass y mira el cociente incremental crecer sin control en el punto que elijas**
>
> Elige el punto $x_0$ y achica $h=3^{-m}$ subiendo $m$. Arriba, la función cerca de $x_0$ con la secante de pendiente $\bigl(W(x_0+h)-W(x_0)\bigr)/h$. Abajo, el valor absoluto de esa pendiente contra $m$, en escala logarítmica, junto a la recta de referencia $(ab)^m$ y al cociente de una función lisa, $\operatorname{sen}(\pi x)$, que se estabiliza en su derivada.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-lab-4

Lo que en 1872 pareció una rareza resultó lo normal. Las trayectorias del movimiento browniano, modelo de una partícula en un fluido y de los precios en finanzas, son continuas y, con probabilidad 1, no tienen derivada en ningún punto. Y la estructura de $W$, una suma de copias cada vez más finas y más chicas de una misma onda, es la del **ruido fractal** (*fractal noise*) con que los videojuegos y los programas de efectos generan montañas, nubes y costas: cada «octava» multiplica la frecuencia por un factor (la *lacunarity*, casi siempre 2) y la amplitud por otro (la *gain*, casi siempre $\tfrac12$).

## Teorema de aproximación de Weierstrass

La función de Weierstrass es tan irregular como puede ser una continua. Sorprende entonces que se la pueda imitar tan bien como se quiera con polinomios, las funciones más lisas que hay. El mismo Weierstrass lo probó en 1885.

**Teorema 8.10** (teorema de aproximación de Weierstrass). Si $f$ es continua en $[a,b]$, para cada $\varepsilon>0$ existe un polinomio $p$ tal que

$$
|f(x)-p(x)|<\varepsilon\qquad\text{para todo }x\in[a,b].
$$

Equivalentemente, existe una sucesión de polinomios $p_n\rightrightarrows f$ en $[a,b]$.

Dicho con la norma del [cap. 7](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html): los polinomios son **densos** (*dense*) en $C[a,b]$ con la distancia $\|f-g\|_\infty$. Tres observaciones antes de la demostración.

- **No es Taylor.** El polinomio de Taylor necesita derivadas, y $f$ puede no tener ninguna. Y aunque $f$ sea infinitamente derivable, su serie de Taylor puede no converger a ella (el [cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html) lo muestra con $e^{-1/x^2}$). La aproximación de Weierstrass es global en $[a,b]$, no alrededor de un punto.
- **No es cualquier interpolación.** Tomar el polinomio que pasa por $n$ puntos equiespaciados de $f$ puede empeorar al subir $n$, cerca de los bordes. Hay que elegir con cuidado cómo se construye el polinomio.
- **Se generaliza.** El teorema de Stone-Weierstrass cambia los polinomios por cualquier familia de funciones que separe puntos, y $[a,b]$ por un conjunto compacto; está en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/temario.html). Las sumas de senos y cosenos, por ejemplo, aproximan uniformemente a toda continua periódica; las series de Fourier están en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html).

> **En la práctica.** **Aproximar funciones en una computadora.** El teorema garantiza que el polinomio existe; los programas eligen uno bueno. NumPy (`numpy.polynomial.chebyshev`) y la biblioteca Chebfun interpolan en los nodos de Chebyshev, más densos cerca de los bordes, y logran errores cercanos a la precisión de la máquina con pocos términos para funciones lisas. Las redes neuronales tienen su versión del teorema: el **teorema de aproximación universal** (*universal approximation theorem*), de George Cybenko (1989) y Kurt Hornik (1991), dice que una red con una capa oculta suficientemente ancha aproxima uniformemente cualquier función continua en un compacto. Igual que el de Weierstrass, garantiza la existencia, no cómo encontrar los pesos ni cuántos hacen falta.

## La demostración con los polinomios de Bernstein

En 1912 Serguéi Bernstein dio una demostración con una fórmula explícita para los polinomios, y una idea tomada de la probabilidad.

**Definición 8.11** (polinomios de Bernstein). Para $f:[0,1]\to\mathbb{R}$ y $n\ge1$, el **polinomio de Bernstein** (*Bernstein polynomial*) de grado $n$ de $f$ es

$$
B_nf(x)=\sum_{k=0}^{n}f\!\left(\frac kn\right)b_{k,n}(x),\qquad b_{k,n}(x)=\binom nk x^k(1-x)^{n-k}.\tag{8.5}
$$

Los $b_{k,n}$ forman la **base de Bernstein** (*Bernstein basis*) de grado $n$.

$B_nf$ solo usa los valores de $f$ en los puntos $0,\tfrac1n,\tfrac2n,\dots,1$, y los mezcla con pesos: cerca de $x$, el peso $b_{k,n}(x)$ es mayor para los $k/n$ cercanos a $x$. No interpola (en general $B_nf(k/n)\ne f(k/n)$), sino que promedia.

*Diagrama: **La base de Bernstein de grado 5.** A la izquierda, las seis campanas $b_{k,5}$, cada una con su máximo en $x=k/5$; en cada $x$ suman 1. A la derecha, una función $f$ (gris), sus valores en $k/5$ (puntos naranjas) y $B_5f$ (azul), que los sigue con suavidad sin pasar por ellos.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-diagrama-8))

**Lema 8.12** (tres sumas de la base de Bernstein). Para todo $x\in[0,1]$:

$$
\sum_{k=0}^{n}b_{k,n}(x)=1,\qquad\sum_{k=0}^{n}k\,b_{k,n}(x)=nx,\qquad\sum_{k=0}^{n}(k-nx)^2\,b_{k,n}(x)=nx(1-x).\tag{8.6}
$$

**Demostración · [Lema 8.12](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-identidades).** La primera es el binomio de Newton: $\sum\binom nk x^k(1-x)^{n-k}=(x+(1-x))^n=1$. Para la segunda, $k\binom nk=n\binom{n-1}{k-1}$, así que

$$
\sum_{k=1}^{n}k\binom nk x^k(1-x)^{n-k}=nx\sum_{j=0}^{n-1}\binom{n-1}{j}x^j(1-x)^{n-1-j}=nx .
$$

Del mismo modo $k(k-1)\binom nk=n(n-1)\binom{n-2}{k-2}$ da $\sum k(k-1)b_{k,n}=n(n-1)x^2$, y por tanto $\sum k^2b_{k,n}=n(n-1)x^2+nx$. Desarrollando el cuadrado:

$$
\sum(k-nx)^2b_{k,n}=\bigl(n(n-1)x^2+nx\bigr)-2nx\cdot nx+n^2x^2=nx-nx^2=nx(1-x).
$$

∎

**Teorema 8.13** (Bernstein). Si $f$ es continua en $[0,1]$, entonces $B_nf\rightrightarrows f$ en $[0,1]$.

La idea: $B_nf(x)-f(x)$ es un promedio ponderado de las diferencias $f(k/n)-f(x)$. Los $k/n$ cercanos a $x$ aportan poco porque $f$ es continua; los lejanos aportan poco porque, por la tercera identidad, su peso total es chico. Ninguna de las dos cotas depende de $x$.

**Demostración · [Teorema 8.13](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-bernstein-conv).** Sea $M=\|f\|_\infty$ y $\varepsilon>0$. Una función continua en $[0,1]$ es **uniformemente continua** (*uniformly continuous*): hay $\delta>0$ tal que $|s-t|<\delta$ implica $|f(s)-f(t)|<\varepsilon/2$ (es el teorema de Heine, que está en [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html)). Fija $x\in[0,1]$. Por la primera identidad, $f(x)=\sum f(x)\,b_{k,n}(x)$, y entonces

$$
|B_nf(x)-f(x)|\le\sum_{k=0}^{n}\left|f\!\left(\tfrac kn\right)-f(x)\right|b_{k,n}(x).
$$

Separa los $k$ en dos grupos. Si $|k/n-x|<\delta$, el término es menor que $\tfrac{\varepsilon}{2}b_{k,n}(x)$, y esos términos suman menos que $\varepsilon/2$. Si $|k/n-x|\ge\delta$, se usa $|f(k/n)-f(x)|\le2M\le2M\dfrac{(k/n-x)^2}{\delta^2}$, y por la tercera identidad

$$
\sum_{|k/n-x|\ge\delta}\left|f\!\left(\tfrac kn\right)-f(x)\right|b_{k,n}(x)\le\frac{2M}{\delta^2n^2}\sum_{k=0}^{n}(k-nx)^2b_{k,n}(x)=\frac{2M\,x(1-x)}{n\delta^2}\le\frac{M}{2n\delta^2},
$$

porque $x(1-x)\le\tfrac14$. En total, $|B_nf(x)-f(x)|<\dfrac{\varepsilon}{2}+\dfrac{M}{2n\delta^2}$ para todo $x$, y si $n>M/(\varepsilon\delta^2)$ el segundo sumando es menor que $\varepsilon/2$. Así $\|B_nf-f\|_\infty<\varepsilon$ desde ese $n$.

∎

*Diagrama: **Los cercanos y los lejanos.** Los pesos $b_{k,40}(0{,}35)$, dibujados en $k/40$. En verde, los $k/n$ a menos de $\delta=0{,}15$ de $x$: allí $f(k/n)$ está cerca de $f(x)$. En rosa, las colas: están lejos pero pesan $0{,}0487$ en total, por debajo de la cota $x(1-x)/(n\delta^2)=0{,}2528$. Abajo, la cuenta completa.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-diagrama-9))

Para un intervalo cualquiera $[a,b]$, se aplica el teorema a $h(t)=f(a+t(b-a))$, continua en $[0,1]$, y se vuelve con $t=(x-a)/(b-a)$: un polinomio en $t$ es un polinomio en $x$. Eso demuestra el [Teorema 8.10](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-aprox).

La demostración tiene una lectura probabilística. Si lanzas $n$ monedas que salen cara con probabilidad $x$, el número de caras $S_n$ es **binomial** (*binomial*), con $P(S_n=k)=b_{k,n}(x)$. Entonces $B_nf(x)$ es el **valor esperado** (*expected value*) de $f(S_n/n)$, y las dos primeras identidades dicen que $S_n/n$ tiene media $x$ y varianza $x(1-x)/n$. Que $S_n/n$ se concentre alrededor de $x$ al crecer $n$ es la **ley de los grandes números** (*law of large numbers*), de [Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html), y la cota de las colas es la desigualdad de Chebyshev escrita a mano.

> **Laboratorio interactivo: Bernstein con monedas: con semilla, lanza n monedas de probabilidad x, promedia f(k/n) en muchas repeticiones y mira aparecer Bₙf(x)**
>
> Elige la función, el punto $x$, el número de monedas $n$ y la semilla. Cada repetición lanza $n$ monedas con probabilidad $x$ de cara, cuenta las caras $k$ y anota $f(k/n)$. El histograma muestra las proporciones $k/n$ obtenidas; la lectura compara el promedio de los $f(k/n)$ con el valor exacto $B_nf(x)$ y con $f(x)$. Sube las repeticiones para que el promedio se acerque a $B_nf(x)$, y sube $n$ para que $B_nf(x)$ se acerque a $f(x)$.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-lab-5

> **Laboratorio interactivo: Polinomios de Bernstein: sube el grado y mira cómo aproximan una función continua que tú dibujas**
>
> Elige una función o dibújala arrastrando sobre el lienzo. Sube el grado $n$: la curva azul es $B_nf$, y los puntos naranjas, los valores $f(k/n)$ que usa (se muestran hasta $n=30$). La franja de abajo marca el error $|B_nf(x)-f(x)|$ punto por punto; la lectura da el error máximo y lo compara con $1/\sqrt n$ y con $1/n$.
>
> Para dibujar, elige «la que dibujes» (o empieza a arrastrar) y pasa el dedo o el mouse sobre el lienzo de arriba: cada pasada fija la altura de f en esa zona.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-lab-2

Los polinomios de Bernstein convergen, pero despacio. Para $f(x)=x^2$, las identidades dan $B_nf(x)=x^2+\dfrac{x(1-x)}{n}$: el error es $x(1-x)/n$, del orden de $1/n$ aun para una función tan lisa. Para $|x-\tfrac12|$, con una esquina, es todavía más lento. Por eso, en el cálculo numérico, el teorema de Bernstein se usa para probar que el polinomio existe y otros métodos, como la interpolación en nodos de Chebyshev, para fabricarlo.

### Práctica (en la terminal): El error de Bernstein en una función con esquina

Vas a construir con NumPy y SciPy los polinomios de Bernstein de $f(x)=|x-\tfrac12|$ y a medir cómo baja el error máximo al subir el grado. En la carpeta `sucesiones` del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), con el entorno activado:

```
# Windows
cd $HOME\sucesiones
.venv\Scripts\activate

# macOS y Linux
cd ~/sucesiones
source .venv/bin/activate
```

1. Guarda este programa como `bernstein.py`.

```
"""Polinomios de Bernstein de f(x) = |x - 1/2|: el error máximo contra el grado.

Uso: python bernstein.py   (guarda bernstein.png)
"""
import matplotlib
matplotlib.use("Agg")  # guarda un archivo, sin abrir ventana
import matplotlib.pyplot as plt
import numpy as np
from scipy.stats import binom

def bernstein(f, n, x):
    """B_n f(x) = suma de f(k/n) C(n, k) x^k (1 - x)^(n - k), para un arreglo x."""
    k = np.arange(n + 1)
    pesos = binom.pmf(k[:, None], n, x[None, :])   # una columna por cada x
    return f(k / n) @ pesos

f = lambda t: np.abs(t - 0.5)
x = np.linspace(0, 1, 2001)
grados = [4, 16, 64, 256, 1024, 4096]
errores = []
for n in grados:
    err = np.abs(bernstein(f, n, x) - f(x))
    errores.append(err.max())
    print(f"n = {n:5d}   error máximo = {err.max():.6f} en x = {x[err.argmax()]:.3f}   error*sqrt(n) = {err.max() * np.sqrt(n):.4f}")

pendiente = np.polyfit(np.log(grados), np.log(errores), 1)[0]
print(f"pendiente en escala log-log: {pendiente:.3f}")
print(f"1/sqrt(2 pi) = {1 / np.sqrt(2 * np.pi):.4f}")

fig, (izq, der) = plt.subplots(1, 2, figsize=(10, 4))
izq.plot(x, f(x), "k", lw=2, label="|x - 1/2|")
for n in (4, 16, 64):
    izq.plot(x, bernstein(f, n, x), label=f"B_{n} f")
izq.legend()
izq.set_title("Bernstein de |x - 1/2|")
der.loglog(grados, errores, "o-", label="error máximo")
der.loglog(grados, 0.4 / np.sqrt(grados), "--", label="0,4/sqrt(n)")
der.set_xlabel("grado n")
der.legend()
der.grid(True, which="both", alpha=0.3)
fig.tight_layout()
fig.savefig("bernstein.png", dpi=120)
print("listo: bernstein.png")
```

2. Córrelo y abre `bernstein.png`:

```
# Windows
python bernstein.py

# macOS y Linux
python3 bernstein.py
```

En esta máquina, la salida fue:

```
n =     4   error máximo = 0.187500 en x = 0.500   error*sqrt(n) = 0.3750
n =    16   error máximo = 0.098190 en x = 0.500   error*sqrt(n) = 0.3928
n =    64   error máximo = 0.049673 en x = 0.500   error*sqrt(n) = 0.3974
n =   256   error máximo = 0.024910 en x = 0.500   error*sqrt(n) = 0.3986
n =  1024   error máximo = 0.012464 en x = 0.500   error*sqrt(n) = 0.3988
n =  4096   error máximo = 0.006233 en x = 0.500   error*sqrt(n) = 0.3989
pendiente en escala log-log: -0.493
1/sqrt(2 pi) = 0.3989
```

**Qué observar:** el error baja, pero hay que multiplicar el grado por 4 para dividirlo por 2: va como $1/\sqrt n$ (pendiente cercana a $-0{,}5$). El peor punto es siempre la esquina, $x=\tfrac12$, y el producto error$\cdot\sqrt n$ se estabiliza en $0{,}3989\ldots=1/\sqrt{2\pi}$: es la desviación media de la binomial, la misma lectura con monedas del texto. Para un error menor que $0{,}0005$ (tres decimales) harían falta unos 640 000 términos.

### Las curvas de Bézier

Los polinomios de Bernstein tienen una segunda vida. Si en [(8.5)](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#eq:s08-bernstein) los valores $f(k/n)$ se reemplazan por **puntos del plano** $P_0,\dots,P_n$, sale una curva:

$$
B(t)=\sum_{k=0}^{n}\binom nk t^k(1-t)^{n-k}P_k,\qquad0\le t\le1 .
$$

Es una **curva de Bézier** (*Bézier curve*) con **puntos de control** (*control points*) $P_k$. Empieza en $P_0$, termina en $P_n$ y, como los pesos son positivos y suman 1, queda siempre dentro del polígono que forman los puntos de control. Paul de Casteljau las usó en 1959 en Citroën para diseñar carrocerías, con un algoritmo estable para evaluarlas: interpolar linealmente entre puntos consecutivos, después entre los resultados, y así hasta quedarse con uno. Pierre Bézier las difundió en la década de 1960 desde Renault.

*Diagrama: **Bernstein con puntos en el plano.** A la izquierda, una Bézier cúbica con sus puntos de control $P_0$ a $P_3$ y la construcción de De Casteljau en $t=0{,}4$: tres puntos verdes sobre los lados, dos violetas y el punto final naranja, sobre la curva. A la derecha, la curva de la función `ease` de CSS, `cubic-bezier(0.25, 0.1, 0.25, 1)`: tiempo en el eje horizontal y avance en el vertical.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#08-diagrama-10))

Hoy están en todas partes. Las letras de las fuentes TrueType son tramos de Bézier cuadráticas, y las de PostScript y de las fuentes OpenType con contornos en formato compacto (*Compact Font Format*), de cúbicas. El comando `C` de un trazado SVG dibuja una cúbica, y las herramientas de pluma de los programas de diseño vectorial manipulan puntos de control. En las páginas web, la propiedad `transition-timing-function` de CSS acepta `cubic-bezier(x1, y1, x2, y2)`, una cúbica con $P_0=(0,0)$ y $P_3=(1,1)$ que dice cómo avanza una animación en el tiempo; las palabras `ease`, `ease-in` y `ease-out` son atajos de cúbicas fijas.

### Práctica (en el navegador): Las cúbicas de las animaciones web

Vas a mover los puntos de control de una `cubic-bezier` de CSS y a ver la animación que producen, en la herramienta pública cubic-bezier.com, sin registro.

1. Abre https://cubic-bezier.com en el navegador.
2. Arrastra los dos puntos de control, P1 y P2, que son los círculos de colores. Los extremos $P_0=(0,0)$ y $P_3=(1,1)$ no se mueven.
3. Pulsa «Go!» para ver correr la animación con tu curva junto a otra de la biblioteca de la página (por ejemplo `ease` o `linear`), y lee el texto `cubic-bezier(…)` que la describe.
4. Lleva un punto de control por encima de $y=1$ y vuelve a probar.

**Qué observar:** la curva queda dentro del cuadrilátero de sus cuatro puntos de control, como se dedujo de que los pesos de Bernstein son positivos y suman 1. Si un punto de control sale del cuadrado unidad, la animación se pasa del final y vuelve (un efecto de rebote): el avance supera el 100 % porque la curva sigue al punto de control.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Sea $f_n(x)=\dfrac{x}{n}$ en $[0,1]$. Calcula $\lim\int_0^1f_n$ y $\int_0^1\lim f_n$ y explica por qué coinciden.

**Pista.** $\|f_n\|_\infty=1/n$.

**Solución.** $\int_0^1x/n\,dx=1/(2n)\to0$, y el límite puntual es $0$, con integral $0$. Coinciden porque la convergencia es uniforme en $[0,1]$ y se aplica el [Teorema 8.2](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-integral).

**Ejercicio 8.2** ★☆☆. Calcula $B_nf$ para $f(x)=1$, $f(x)=x$ y $f(x)=x^2$.

**Pista.** Usa el [Lema 8.12](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-identidades): $\sum b_{k,n}=1$, $\sum(k/n)b_{k,n}=x$ y $\sum k^2b_{k,n}=n(n-1)x^2+nx$.

**Solución.** $B_n1=1$, $B_nx=x$ y $B_nx^2=\dfrac{n(n-1)x^2+nx}{n^2}=x^2+\dfrac{x(1-x)}{n}$. Los dos primeros son exactos; el tercero tiene error $x(1-x)/n\le\tfrac{1}{4n}$.

**Ejercicio 8.3** ★★☆. Prueba que $\displaystyle\int_0^{1/2}\sum_{k=0}^{\infty}x^k\,dx=\sum_{k=1}^{\infty}\frac{1}{k\,2^k}$ y que el valor es $\ln2$.

**Pista.** En $[0,\tfrac12]$ usa el criterio M con $M_k=2^{-k}$. La suma de la geométrica es $1/(1-x)$.

**Solución.** La serie converge uniformemente en $[0,\tfrac12]$ por el criterio M, así que se integra término a término: $\sum_{k\ge0}\int_0^{1/2}x^k\,dx=\sum_{k\ge0}\dfrac{(1/2)^{k+1}}{k+1}=\sum_{k\ge1}\dfrac{1}{k2^k}$. Por otro lado, $\int_0^{1/2}\dfrac{dx}{1-x}=-\ln\tfrac12=\ln2$. Es la serie rápida de $\ln2$ que desarrolla el [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html).

**Ejercicio 8.4** ★★☆. Sea $f_n(x)=n^2xe^{-nx}$ en $[0,1]$. Calcula el límite puntual y el límite de $\int_0^1f_n$. ¿Es uniforme la convergencia?

**Pista.** Para la integral, cambia $t=nx$: $\int_0^1n^2xe^{-nx}dx=\int_0^nte^{-t}dt$.

**Solución.** Para cada $x\in[0,1]$, $f_n(x)\to0$ (en $x=0$ vale 0; si $x>0$, $n^2e^{-nx}\to0$). La integral es $\int_0^nte^{-t}\,dt=1-(n+1)e^{-n}\to1\ne0$. La convergencia no puede ser uniforme, por el [Teorema 8.2](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-integral); de hecho, $f_n(1/n)=n/e\to\infty$.

**Ejercicio 8.5** ★★☆. Prueba que $G(x)=\displaystyle\sum_{k=1}^{\infty}\frac{\cos(kx)}{k^3}$ es derivable en $\mathbb{R}$ y escribe $G'$.

**Pista.** La serie de derivadas es $-\sum\operatorname{sen}(kx)/k^2$.

**Solución.** $|{-\operatorname{sen}(kx)/k^2}|\le1/k^2$, así que la serie de derivadas converge uniformemente por el criterio M, y $\sum\cos(kx)/k^3$ converge en $x=0$. Por el [Corolario 8.7](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-serie-der), $G'(x)=-\sum_{k\ge1}\operatorname{sen}(kx)/k^2$.

**Ejercicio 8.6** ★★☆. ¿Cuántos términos de $\sum n^{-n}$ hacen falta para que la cota del resto sea menor que $10^{-10}$?

**Pista.** Usa la cota $(N+1)^{-N}/N$.

**Solución.** Con $N=9$, $10^{-9}/9\approx1{,}1\cdot10^{-10}$, todavía no; con $N=10$, $11^{-10}/10\approx3{,}9\cdot10^{-12}$. Bastan diez términos: $\int_0^1x^{-x}dx=1{,}2912859970\ldots$ con diez decimales.

**Ejercicio 8.7** ★★★. Sea $f$ continua en $[0,1]$ con $\displaystyle\int_0^1f(x)\,x^n\,dx=0$ para todo $n\ge0$. Prueba que $f=0$.

**Pista.** Por linealidad, $\int fp=0$ para todo polinomio $p$. Toma $p_n\rightrightarrows f$ con el teorema de Weierstrass y calcula $\int f^2$.

**Solución.** $\int_0^1fp=0$ para todo polinomio $p$. Si $p_n\rightrightarrows f$, entonces $fp_n\rightrightarrows f^2$ (porque $|fp_n-f^2|\le\|f\|_\infty\|p_n-f\|_\infty$), y por el [Teorema 8.2](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-integral) $\int f^2=\lim\int fp_n=0$. Como $f^2\ge0$ es continua con integral nula, $f^2=0$, es decir, $f=0$.

**Ejercicio 8.8** ★★★. En la demostración del [Teorema 8.9](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html#s08-sierra), explica por qué hace falta que $\delta_m$ cambie de signo según $x$, y verifica la cuenta para $x=0$ y $m=1$.

**Pista.** Con $x=0$, $4x=0$ es entero: ¿hacia qué lado se puede mover sin cruzar un entero?

**Solución.** Si entre $4^mx$ y $4^m(x+\delta_m)$ hubiera un entero, $\varphi$ podría cambiar de pendiente en medio y $|\gamma_m|$ ser menor que $4^m$. Con $x=0$, $m=1$: $4x=0$, y tanto $\delta_1=\tfrac18$ como $-\tfrac18$ sirven ($4\delta_1=\pm\tfrac12$, sin enteros estrictamente en medio). Con $\delta_1=\tfrac18$: $f(\tfrac18)-f(0)=\varphi(\tfrac18)+\tfrac34\varphi(\tfrac12)+\sum_{n\ge2}(\tfrac34)^n\varphi(4^n/8)$, y para $n\ge2$, $4^n/8$ es un entero par, así que $\varphi=0$. Queda $\tfrac18+\tfrac38=\tfrac12$, y el cociente es $\tfrac12/\tfrac18=4\ge\tfrac{3+1}{2}=2$.

## Con la IA

### Prompt para la IA: ¿Puedo intercambiar?

```
Te voy a dar sucesiones o series de funciones y para cada una quiero decidir si puedo pasar el límite bajo la integral o bajo la derivada. No me des la respuesta: pídeme primero el límite puntual, después el supremo de la distancia (o de las derivadas) y luego qué teorema aplico. Empieza con $n x e^{-nx^2}$ en $[0,1]$ y con $\sum x^k/k^2$ en $[-1,1]$.
```

### Prompt para la IA: Revisar mi demostración de Bernstein

```
Voy a escribir la demostración de que $B_nf\rightrightarrows f$. Revisa paso a paso dónde uso la continuidad uniforme, dónde uso las tres identidades y si mis cotas dependen de $x$. Señala cualquier paso que haya saltado, sin reescribir la demostración por mí.
```

## La idea clave

La convergencia uniforme es la licencia para intercambiar límites con integrales; con derivadas hace falta más. Si $f_n\rightrightarrows f$ en $[a,b]$, el área entre $f_n$ y $f$ cabe en un rectángulo de alto $\|f_n-f\|_\infty$, y por eso $\int f_n\to\int f$ y las series se integran término a término; sin uniformidad, una joroba que se escapa conserva su área. Para derivar hay que pedir que las derivadas converjan uniformemente. Sumando ondas cada vez más empinadas sale una función continua sin derivada en ningún punto; promediando valores con los pesos de Bernstein sale, para toda continua, una sucesión de polinomios que converge uniformemente a ella, y esos mismos pesos dibujan las curvas de Bézier.

## Pruébate

### Pruébate

- **¿Por qué $\int_0^1nx(1-x^2)^n\,dx$ no tiende a $0$ aunque $nx(1-x^2)^n\to0$ en cada punto?**
  Respuesta: Porque la convergencia no es uniforme: la joroba crece y conserva un área cercana a $\tfrac12$.
- **¿Qué cota da la demostración de $\int f_n\to\int f$?**
  Respuesta: $\left|\int_a^bf_n-\int_a^bf\right|\le(b-a)\|f_n-f\|_\infty$.
- **¿Qué hipótesis pide el teorema para derivar el límite?**
  Respuesta: Que las derivadas converjan uniformemente y que la sucesión converja en al menos un punto.
- **¿Por qué la función de Weierstrass es continua?**
  Respuesta: Por el criterio M con $M_k=a^k$ y el teorema del límite uniforme de continuas.
- **¿Qué dice el teorema de aproximación de Weierstrass?**
  Respuesta: Toda función continua en $[a,b]$ es límite uniforme de una sucesión de polinomios.
- **¿Qué tiene que ver una curva de Bézier con Bernstein?**
  Respuesta: Es la misma fórmula, con puntos del plano en lugar de los valores $f(k/n)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el fenómeno de Runge y por qué los nodos de Chebyshev lo evitan al interpolar?
   Pista: busca «Runge phenomenon Chebyshev nodes».
2. ¿Qué es la dimensión fractal de la gráfica de la función de Weierstrass y cuánto vale en función de $a$ y $b$?
   Pista: busca «Weierstrass function graph box-counting dimension».
3. ¿Por qué las trayectorias del movimiento browniano no son derivables en ningún punto?
   Pista: busca «Brownian motion nowhere differentiable Paley Wiener Zygmund».
4. ¿Qué es el teorema de Müntz-Szász y qué potencias $x^{\lambda_k}$ bastan para aproximar toda continua en $[0,1]$?
   Pista: busca «Müntz–Szász theorem».
5. ¿Cómo se convierte una Bézier cúbica en una cadena de cuadráticas, y por qué importa al pasar una fuente de PostScript a TrueType?
   Pista: busca «cubic to quadratic Bézier conversion fonts».

## Para saber más

### Para saber más

- [Weierstrass function](https://en.wikipedia.org/wiki/Weierstrass_function_%28nowhere-differentiable_function%29) · la función, su historia (1872, Hardy en 1916) y su dimensión fractal, en inglés
- [Stone-Weierstrass theorem](https://en.wikipedia.org/wiki/Stone%E2%80%93Weierstrass_theorem) · el teorema de aproximación y su generalización, en inglés
- [Bernstein polynomial](https://en.wikipedia.org/wiki/Bernstein_polynomial) · propiedades de la base y la demostración de Bernstein, en inglés
- [Sophomore's dream](https://en.wikipedia.org/wiki/Sophomore%27s_dream) · la integral de Johann Bernoulli y su demostración, en inglés
- [Bézier curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve) · de Casteljau, Bézier, fuentes y gráficos vectoriales, en inglés
- [cubic-bezier() en la documentación de Mozilla](https://developer.mozilla.org/en-US/docs/Web/CSS/easing-function/cubic-bezier) · la función de CSS y las curvas de ease, en inglés
- [scipy.stats.binom](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.binom.html) · la distribución binomial que usa la práctica, en inglés
