---
titulo: "Criterios para series de términos positivos"
curso: "Sucesiones y series"
posicion: "Capítulo 05 de 10"
url: https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Criterios para series de términos positivos

*Casi nunca se sabe cuánto suma una serie, pero casi siempre se puede saber si suma algo. Para las series de términos positivos basta una regla: converge si sus sumas no pasan de cierto techo. De ahí salen todos los criterios de este capítulo, que comparan la serie con otra conocida: con la serie p, con una integral o con una geométrica. Al final, las mismas comparaciones dan la fórmula de Stirling para n!, el producto de Wallis para π y la respuesta a la pregunta del curso: cuántos términos hay que sumar para cada decimal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Series de términos positivos: convergen si y solo si sus sumas están acotadas

En el [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html) quedaron dos ejemplos frente a frente: la armónica $\sum 1/n$, que crece sin límite, y la geométrica $\sum 1/2^n$, que suma $1$. Sus términos se achican en los dos casos; la diferencia está en *qué tan rápido*. Este capítulo convierte ese «qué tan rápido» en pruebas que deciden.

> **Imagínalo así.** Llenas un tanque con un balde que cada vez trae menos agua. El nivel solo puede subir. Hay dos destinos posibles: o el agua se desborda por arriba, sin importar qué tan alto sea el tanque, o el nivel se acerca a una marca y no la pasa. No hay un tercer destino, como oscilar o quedarse quieto a medias. Para saber cuál de los dos te toca, no necesitas saber dónde termina el nivel: basta encontrar un tanque, cualquiera, que nunca se desborde.

Una **serie de términos positivos** (*series of positive terms*) es una serie $\sum a_n$ con $a_n\ge0$ para todo $n$. (Se dice «positivos» aunque se permite el cero.) Sus sumas parciales $S_n=a_1+\dots+a_n$ forman una sucesión creciente, porque $S_{n+1}=S_n+a_{n+1}\ge S_n$. Y una sucesión creciente converge si y solo si está acotada: es el teorema de la convergencia monótona del [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html).

**Teorema 5.1** (series positivas y sumas acotadas). Una serie de términos positivos converge si y solo si la sucesión de sus sumas parciales está acotada. Si no lo está, $S_n\to+\infty$.

**Demostración · [Teorema 5.1](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-acotadas).** Si la serie converge, $(S_n)$ converge, y toda sucesión convergente está acotada ([cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html)). Recíprocamente, si $S_n\le M$ para todo $n$, $(S_n)$ es creciente y acotada, así que converge al supremo de sus valores por el teorema de la convergencia monótona. Si no está acotada, para cada $M$ hay un $N$ con $S_N>M$, y como la sucesión crece, $S_n>M$ para todo $n\ge N$: eso es $S_n\to+\infty$.

∎

Por eso, para una serie positiva, se escribe $\sum a_n<\infty$ para decir «converge» y $\sum a_n=\infty$ para decir «diverge»: no hay otra posibilidad.

**Ejemplo 5.2** (Σ 1/n² está acotada por 2). Para $k\ge2$, $\dfrac1{k^2}<\dfrac1{k(k-1)}=\dfrac1{k-1}-\dfrac1k$. Sumando de $k=2$ a $n$, la suma de la derecha es telescópica ([cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html)):

$$
S_n=1+\sum_{k=2}^{n}\frac1{k^2}<1+\Bigl(1-\frac1n\Bigr)<2 .
$$

Las sumas están acotadas, así que $\sum 1/n^2$ converge, y su suma no pasa de $2$. El valor exacto es $\pi^2/6=1{,}6449\ldots$, que se verá en la sección 3.

Contraejemplo de que «acotadas» baste sin el signo: las sumas parciales de $\sum(-1)^n$ valen $-1,0,-1,0,\dots$, están acotadas y la serie no converge. El teorema usa que la sucesión crece.

*Diagrama: **Las sumas parciales de una serie positiva siempre suben.** Los puntos azules son las sumas de $\sum 1/n^2$ y los naranjas las de la armónica, para $n$ de 1 a 30. Las dos sucesiones crecen; la azul se queda bajo $\pi^2/6$ y la naranja pasa de $3$ en $n=11$ y no se detiene. A la derecha, los dos únicos destinos posibles.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-diagrama-1))

## Criterio de comparación y de comparación por límite

Si una serie positiva queda, término a término, debajo de otra cuya suma es finita, sus sumas parciales también quedan debajo: el techo de la grande sirve para la chica. Es el **criterio de comparación** (*comparison test*).

**Teorema 5.3** (criterio de comparación). Sean $0\le a_n\le b_n$ para todo $n\ge n_0$.

1. Si $\sum b_n$ converge, $\sum a_n$ converge.
2. Si $\sum a_n$ diverge, $\sum b_n$ diverge.

**Demostración · [Teorema 5.3](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-comparacion).** Los primeros $n_0-1$ términos no cambian la convergencia ([cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html)), así que se puede suponer $a_n\le b_n$ para todo $n$. Entonces $a_1+\dots+a_n\le b_1+\dots+b_n\le\sum_{k=1}^\infty b_k$, y las sumas de $\sum a_n$ están acotadas: converge por el [Teorema 5.1](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-acotadas). La parte 2 es la misma afirmación leída al revés.

∎

La regla de oro: **la de abajo hereda la convergencia; la de arriba hereda la divergencia**. Lo contrario no sirve: estar debajo de una divergente o encima de una convergente no dice nada.

*Diagrama: **Quién hereda qué.** A la izquierda, las barras azules de $1/(n^2+3n)$ caben dentro de las de $1/n^2$: como $\sum 1/n^2$ converge, la azul también. A la derecha, las barras naranjas de $1/\sqrt{n}$ sobresalen de las de $1/n$: como la armónica diverge, la naranja también.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-diagrama-2))

Encontrar la desigualdad exacta a veces cuesta. Con $a_n=\dfrac{1}{n^2-n+1}$ no vale $a_n\le1/n^2$, porque el denominador es *menor* que $n^2$. Pero para $n$ grande, $a_n$ y $1/n^2$ son casi iguales, y eso debería bastar. Lo que importa es el cociente, y de ahí sale el **criterio de comparación por límite** (*limit comparison test*).

**Teorema 5.4** (criterio de comparación por límite). Sean $a_n\ge0$ y $b_n>0$, y supón que $\dfrac{a_n}{b_n}\to L$.

1. Si $0<L<\infty$, las dos series convergen o las dos divergen.
2. Si $L=0$ y $\sum b_n$ converge, $\sum a_n$ converge.
3. Si $L=\infty$ y $\sum b_n$ diverge, $\sum a_n$ diverge.

La idea: si el cociente se acerca a $L$, desde algún lugar queda entre $L/2$ y $2L$, y eso es una comparación de las de antes, en los dos sentidos.

**Demostración · [Teorema 5.4](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-comp-limite).** (1) Con $\varepsilon=L/2$ en la definición de límite, hay $n_0$ tal que $\tfrac L2<\tfrac{a_n}{b_n}<\tfrac{3L}2$ para $n\ge n_0$, es decir, $\tfrac L2b_n<a_n<\tfrac{3L}2b_n$. Si $\sum b_n$ converge, también $\sum\tfrac{3L}2b_n$, y la desigualdad de la derecha con el [Teorema 5.3](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-comparacion) da la convergencia de $\sum a_n$. Si $\sum a_n$ converge, la de la izquierda da la de $\sum\tfrac L2b_n$ y, multiplicando por $2/L$, la de $\sum b_n$. (2) Hay $n_0$ con $a_n/b_n<1$, o sea $a_n<b_n$, para $n\ge n_0$; se aplica la comparación. (3) Hay $n_0$ con $a_n/b_n>1$, o sea $a_n>b_n$, para $n\ge n_0$; se aplica la comparación.

∎

**Ejemplo 5.5** (cuatro comparaciones por límite)

- $a_n=\dfrac1{n^2-n+1}$, $b_n=\dfrac1{n^2}$: $\dfrac{a_n}{b_n}=\dfrac{n^2}{n^2-n+1}\to1$. Converge.
- $a_n=\dfrac{3n+1}{2n^3+5}$, $b_n=\dfrac1{n^2}$: el cociente $\dfrac{3n^3+n^2}{2n^3+5}\to\dfrac32$. Converge.
- $a_n=\operatorname{sen}\dfrac1n$, $b_n=\dfrac1n$: con $x=1/n$, el cociente es $\dfrac{\operatorname{sen}x}{x}\to1$, el límite notable del [capítulo 2 de Cálculo](https://aaramirez.github.io/mate-calculo/02-limites.html). Diverge, como la armónica.
- $a_n=1-\cos\dfrac1n$, $b_n=\dfrac1{n^2}$: el cociente es $\dfrac{1-\cos x}{x^2}\to\dfrac12$. Converge.

La receta para elegir $b_n$: quedarse con la potencia de $n$ que manda arriba y abajo. En $\dfrac{\sqrt n}{n^2+1}$ manda $\dfrac{n^{1/2}}{n^2}=\dfrac1{n^{3/2}}$; en $\dfrac1{\sqrt{n^2+n}}$, manda $\dfrac1n$.

> **Laboratorio interactivo: Elige una serie y una de referencia y mira el cociente aₙ/bₙ estabilizarse en un número positivo: la comparación por límite**
>
> Elige la serie $\sum a_n$ que quieres decidir y el exponente $p$ de la referencia $b_n=1/n^p$. La curva es el cociente $a_n/b_n$ con $n$ en escala logarítmica hasta $10^k$; si se aplana a una altura positiva, aparece la línea verde del límite $L$. La lectura dice qué concluye el criterio, o por qué esa referencia no sirve (cociente que tiende a $0$ contra una divergente, o a $\infty$ contra una convergente). Con $\ln n/n^2$ ninguna potencia da un $L$ positivo: busca una que alcance.
>
> El eje horizontal es logarítmico: 1, 10, 100, 1000… Si la curva se aplana a una altura L entre 0 e ∞, las dos series hacen lo mismo. Prueba varias referencias hasta que eso pase.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-lab-3

## Criterio de la integral y la serie p

Para comparar hace falta un catálogo de series conocidas. El más útil es la familia $\sum 1/n^p$, y para decidirla se compara la suma con un área.

Si $f$ es decreciente, en el intervalo $[k,k+1]$ la curva queda entre las alturas $f(k+1)$ y $f(k)$. Un rectángulo de base $1$ y altura $f(k)$ tapa el área bajo la curva en ese tramo; uno de altura $f(k+1)$ cabe debajo. Sumando los rectángulos, la serie queda atrapada entre dos integrales: es el **criterio de la integral** (*integral test*).

*Diagrama: **La suma entre dos áreas.** Con $f(x)=1/x$: a la izquierda, los rectángulos naranjas de alturas $a_1,\dots,a_6$ sobresalen de la curva, y su área total supera la integral de $1$ a $7$. A la derecha, los azules de alturas $a_2,\dots,a_7$, corridos un lugar, caben debajo.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-diagrama-3))

**Teorema 5.6** (criterio de la integral). Sea $f:[1,\infty)\to[0,\infty)$ continua y decreciente, y $a_n=f(n)$. Entonces, para todo $N\ge1$,

$$
\int_1^{N+1}f(x)\,dx\;\le\;S_N\;\le\;a_1+\int_1^{N}f(x)\,dx ,\tag{5.1}
$$

y la serie $\sum a_n$ converge si y solo si la integral impropia $\int_1^\infty f(x)\,dx$ converge.

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-integral).** Para $k\le x\le k+1$, como $f$ decrece, $f(k+1)\le f(x)\le f(k)$. Integrando en $[k,k+1]$, un intervalo de longitud $1$ ([capítulo 8 de Cálculo](https://aaramirez.github.io/mate-calculo/08-integral-definida.html)):

$$
a_{k+1}\le\int_k^{k+1}f(x)\,dx\le a_k .
$$

Sumando la desigualdad de la derecha para $k=1,\dots,N$ se obtiene $\int_1^{N+1}f\le a_1+\dots+a_N=S_N$. Sumando la de la izquierda para $k=1,\dots,N-1$ se obtiene $a_2+\dots+a_N\le\int_1^Nf$, es decir, $S_N\le a_1+\int_1^Nf$. Eso es [(5.1)](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#eq:s05-sandwich).

Como $f\ge0$, la función $R\mapsto\int_1^Rf$ es creciente. Si la integral impropia converge a $I$, la desigualdad derecha da $S_N\le a_1+I$, y la serie converge por el [Teorema 5.1](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-acotadas). Si diverge, $\int_1^{R}f\to\infty$, y la izquierda da $S_N\to\infty$.

∎

El criterio pide que $f$ sea decreciente; basta que lo sea desde algún punto en adelante, porque los primeros términos no cambian la convergencia. Las integrales $\int_1^\infty x^{-p}\,dx$ están calculadas en el [capítulo 12 de Cálculo](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html): convergen si y solo si $p>1$, y valen $\frac1{p-1}$.

**Corolario 5.7** (la serie p). La **serie p** (*p-series*) $\displaystyle\sum_{n=1}^{\infty}\frac{1}{n^p}$ converge si y solo si $p>1$. Para $p>1$, su suma $S$ cumple $1\le S\le1+\dfrac{1}{p-1}=\dfrac{p}{p-1}$.

**Demostración · [Corolario 5.7](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-serie-p).** Si $p\le0$, los términos no tienden a $0$ y la serie diverge por la condición necesaria del [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html). Si $p>0$, $f(x)=x^{-p}$ es continua, positiva y decreciente en $[1,\infty)$, y el [Teorema 5.6](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-integral) reduce todo a la integral impropia, que converge si y solo si $p>1$. La cota sale de [(5.1)](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#eq:s05-sandwich) haciendo $N\to\infty$: $S\le1+\int_1^\infty x^{-p}\,dx=1+\frac1{p-1}$.

∎

Con $p=1$ el criterio da otra prueba de que la armónica diverge, y además dice *cómo*: $\ln(N+1)\le H_N\le1+\ln N$. La diferencia $H_N-\ln N$ tiende a la constante de Euler-Mascheroni, $\gamma=0{,}5772\ldots$, que aparece en el [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html).

La suma de la serie p, como función de $p>1$, es la **función zeta de Riemann** (*Riemann zeta function*), $\zeta(p)=\sum_{n\ge1}n^{-p}$. Algunos valores: $\zeta(2)=\pi^2/6=1{,}6449\ldots$, el **problema de Basilea** (*Basel problem*), que Euler resolvió en 1734; $\zeta(4)=\pi^4/90=1{,}0823\ldots$; $\zeta(3)=1{,}2020\ldots$, la **constante de Apéry** (*Apéry's constant*), de la que no se conoce una fórmula cerrada. La demostración de $\sum1/n^2=\pi^2/6$ que se usa hoy sale de las series de Fourier y está en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html); aquí se toma el valor y se usa para medir errores.

*Diagrama: **La serie p como regla de medir.** A la izquierda de $p=1$ (franja naranja) la serie diverge, incluida la armónica. A la derecha, la curva azul es la suma $\zeta(p)$: baja desde $+\infty$ junto a $p=1$ (con $p=1{,}1$ ya suma $10{,}58$) y se acerca a $1$. Están marcados $\zeta(1{,}5)=2{,}612$, $\zeta(2)=\pi^2/6$, $\zeta(3)$ de Apéry y $\zeta(4)=\pi^4/90$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-diagrama-4))

**Ejemplo 5.8** (la escala de los logaritmos). Entre $1/n$, que diverge, y $1/n^{1{,}0001}$, que converge, hay series que la serie p no distingue. Con $f(x)=\dfrac{1}{x\ln x}$ en $[2,\infty)$, que es decreciente, la sustitución $u=\ln x$ da $\int_2^R\frac{dx}{x\ln x}=\ln\ln R-\ln\ln2\to\infty$: la serie $\sum_{n\ge2}\dfrac1{n\ln n}$ **diverge**, aunque de una manera casi imperceptible ($\ln\ln$ de mil millones es $3{,}03$). Con $f(x)=\dfrac{1}{x\ln^2x}$, en cambio, $\int_2^\infty\frac{dx}{x\ln^2x}=\frac1{\ln 2}$: la serie $\sum_{n\ge2}\dfrac1{n\ln^2n}$ **converge**. El criterio de la integral es la herramienta natural cuando aparecen logaritmos.

> **Laboratorio interactivo: Mueve p en la serie Σ 1/nᵖ y mira el área de la integral encerrar la suma por arriba y por abajo**
>
> Mueve el exponente $p$ y el número de términos $N$. Los rectángulos naranjas valen $a_1+\dots+a_N$ y tapan la curva $1/x^p$; los azules, corridos un lugar, valen $a_2+\dots+a_N$ y caben debajo. La lectura escribe la desigualdad [(5.1)](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#eq:s05-sandwich) con números y, si $p>1$, la cota $p/(p-1)$ y la suma de la serie. Prueba $p=1$, $p=1{,}1$ y $p=2$: con $p=1{,}1$ la serie converge, pero su suma pasa de $10$.
>
> Los rectángulos naranjas valen a₁ + … + a_N y tapan la curva; los azules valen a₂ + … + a_N y caben debajo. Mueve p cerca de 1 y mira qué pasa con la integral hasta el infinito.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-lab-1

## Criterio de la razón (D'Alembert) y de la raíz (Cauchy)

La serie geométrica $\sum r^n$ converge si $0\le r<1$. Los dos criterios de esta sección preguntan si una serie «se porta como una geométrica» desde algún lugar: el **criterio de la razón** (*ratio test*) mira cuánto se achica cada término respecto del anterior; el **criterio de la raíz** (*root test*), qué razón tendría una geométrica con el mismo término $n$-ésimo. Usan el límite superior y el inferior del [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html).

**Teorema 5.9** (criterio de la razón (D'Alembert)). Sea $a_n>0$.

1. Si $\limsup\dfrac{a_{n+1}}{a_n}<1$, la serie $\sum a_n$ converge.
2. Si $\dfrac{a_{n+1}}{a_n}\ge1$ desde algún $n$ en adelante, en particular si $\liminf\dfrac{a_{n+1}}{a_n}>1$, la serie diverge.

Si el cociente tiene límite $L$: converge si $L<1$ y diverge si $L>1$.

**Demostración · [Teorema 5.9](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-razon).** (1) Sea $\limsup\frac{a_{n+1}}{a_n}=L<1$ y elige $r$ con $L<r<1$. Por la definición de límite superior, hay $N$ tal que $\frac{a_{k+1}}{a_k}\le r$ para todo $k\ge N$. Encadenando, $a_{N+1}\le ra_N$, $a_{N+2}\le r^2a_N$ y en general

$$
a_{N+j}\le a_N\,r^{j}\qquad(j\ge0).
$$

La serie $\sum_j a_Nr^j$ es geométrica con $0<r<1$, así que converge, y por el [Teorema 5.3](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-comparacion) converge $\sum a_n$. (2) Si $a_{n+1}\ge a_n$ para $n\ge N$, los términos no bajan de $a_N>0$ y no tienden a $0$: la serie diverge por la condición necesaria. Si $\liminf\frac{a_{n+1}}{a_n}>1$, el cociente es mayor que $1$ desde algún $n$ y se está en el caso anterior.

∎

**Teorema 5.10** (criterio de la raíz (Cauchy)). Sea $a_n\ge0$ y $L=\limsup\sqrt[n]{a_n}$. Si $L<1$, la serie $\sum a_n$ converge; si $L>1$, diverge.

**Demostración · [Teorema 5.10](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-raiz).** Si $L<1$, elige $r$ con $L<r<1$: hay $N$ tal que $\sqrt[n]{a_n}\le r$, o sea $a_n\le r^n$, para $n\ge N$, y se compara con la geométrica. Si $L>1$, por la definición de límite superior hay infinitos $n$ con $\sqrt[n]{a_n}>1$, es decir, $a_n>1$; los términos no tienden a $0$ y la serie diverge.

∎

*Diagrama: **La razón manda una geométrica.** A la izquierda, los cocientes $a_{n+1}/a_n$ de tres series: los de $n^2/2^n$ tienden a $\tfrac12$, los de $n!/n^n$ a $1/e$ y los de $2^n/n!$ a $0$; todos terminan debajo de $1$. A la derecha, la idea de la demostración: desde $n=5$ los términos de $n^2/2^n$ (barras) quedan bajo la geométrica $a_5(3/4)^{n-5}$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-diagrama-5))

**Ejemplo 5.11** (factoriales y potencias)

- $a_n=\dfrac{n^2}{2^n}$: $\dfrac{a_{n+1}}{a_n}=\dfrac{(n+1)^2}{2n^2}\to\dfrac12$. Converge (su suma es $6$).
- $a_n=\dfrac{n!}{n^n}$: $\dfrac{a_{n+1}}{a_n}=\dfrac{(n+1)!\,n^n}{(n+1)^{n+1}\,n!}=\Bigl(\dfrac{n}{n+1}\Bigr)^n=\dfrac{1}{(1+1/n)^n}\to\dfrac1e$, con el límite de $e$ del [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html). Converge.
- $a_n=\dfrac{3^n}{n^3}$: el cociente tiende a $3$. Diverge.
- $a_n=\Bigl(\dfrac{n}{2n+1}\Bigr)^n$: la raíz es $\dfrac{n}{2n+1}\to\dfrac12$. Converge. La razón también decidiría, pero con una cuenta mucho peor.

La regla práctica: **factoriales piden razón** (se simplifican al dividir); **potencias $n$-ésimas piden raíz**.

¿Por qué el límite superior y no el límite a secas? Porque a veces el cociente no tiene límite y la raíz sí.

**Ejemplo 5.12** (la raíz decide donde la razón no). Sea $a_n=2^{-n+(-1)^n}$: los términos son $\tfrac14,\ \tfrac12,\ \tfrac1{16},\ \tfrac18,\ \tfrac1{64},\ \tfrac1{32},\dots$ El cociente $a_{n+1}/a_n$ vale $2^{-3}=\tfrac18$ si $n$ es par y $2^{1}=2$ si $n$ es impar: su $\limsup$ es $2$ y su $\liminf$ es $\tfrac18$, y la razón no decide. La raíz, en cambio, es $\sqrt[n]{a_n}=2^{-1+(-1)^n/n}\to\tfrac12$. La serie converge (está debajo de $\sum 2^{-n+1}$).

El ejemplo no es casual: siempre se cumple $\liminf\frac{a_{n+1}}{a_n}\le\liminf\sqrt[n]{a_n}\le\limsup\sqrt[n]{a_n}\le\limsup\frac{a_{n+1}}{a_n}$ (el [Ejercicio 5.8](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-ejr-8) pide la desigualdad de la derecha). Si la razón decide, la raíz también; al revés no. El criterio de la raíz, con su $\limsup$, es exactamente la fórmula de Cauchy-Hadamard para el radio de convergencia que usa el [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html).

> **Laboratorio interactivo: Calculadora de la razón y la raíz: escribe aₙ y mira, paso a paso, aₙ₊₁/aₙ y ⁿ√aₙ decidir o quedarse en 1**
>
> Escribe el término general con `n` (por ejemplo `n^2/2^n`, `n!/n^n` o `(n/(2n+1))^n`) o elige un ejemplo y súbelo con «Usar el ejemplo». La gráfica muestra, para cada $n$, el cociente $a_{n+1}/a_n$ (azul) y la raíz $\sqrt[n]{a_n}$ (verde) contra la línea $1$. La lectura da los últimos valores, una estimación de cada límite y la decisión. Prueba $1/n$ y $1/n^2$: los dos se pegan al $1$. Y prueba $2^{(-n+(-1)^n)}$: la razón salta y la raíz decide.
>
> Escribe tu propia aₙ: por ejemplo `n^3/3^n`, `(n!)^2/(2n)!` o `1/ln(n+1)^n`. El producto se escribe con `*` o pegado a un número (`2n`). Es una estimación numérica, no una demostración.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-lab-4

## Cuándo los criterios no deciden

La razón y la raíz comparan con una geométrica; por eso son ciegos a todo lo que crece o decrece más despacio que una geométrica. Para $a_n=1/n^p$, con cualquier $p$:

$$
\frac{a_{n+1}}{a_n}=\Bigl(\frac{n}{n+1}\Bigr)^p\to1,\qquad\sqrt[n]{a_n}=n^{-p/n}=e^{-p\ln n/n}\to1 .
$$

El límite es $1$ tanto si $p=1$ (diverge) como si $p=2$ (converge). Cuando la razón o la raíz dan $1$, el criterio **no dice nada**: ni converge ni diverge. Hace falta un criterio más fino, que casi siempre es la comparación con la serie p o la integral.

*Diagrama: **Mismo límite, destinos opuestos.** A la izquierda, los cocientes $a_{n+1}/a_n$ de la armónica (naranja) y de $\sum1/n^2$ (azul): los dos tienden a $1$ y se vuelven indistinguibles. A la derecha, sus sumas parciales: una sube sin techo y la otra se aplana bajo $\pi^2/6$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-diagrama-6))

Tampoco sirve observar que el cociente está debajo de $1$ para todo $n$. En la armónica, $\frac{n}{n+1}<1$ siempre, y la serie diverge. El criterio exige quedar debajo de un $r<1$ **fijo**, y los cocientes de la armónica se acercan a $1$ tanto como se quiera.

Los otros criterios también tienen su punto ciego. La comparación necesita adivinar con qué comparar. La integral necesita una $f$ decreciente que se sepa integrar: con $|\operatorname{sen}n|/n^2$ no hay $f$ decreciente, pero la comparación con $1/n^2$ resuelve en una línea. Y con $e-(1+1/n)^n$ hace falta saber cómo se acerca $(1+1/n)^n$ a $e$: el [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) da el error, cerca de $e/(2n)$, y la comparación por límite con $1/n$ dice que la serie diverge.

Ningún criterio decide todas las series. Lo que sí hay es un orden razonable para probarlos, que resume el diagrama.

*Diagrama: **¿Qué criterio uso?** Primero la condición necesaria: si $a_n\not\to0$, diverge. Si aparecen factoriales o potencias $n$-ésimas, razón o raíz; si dan $L=1$, se sigue bajando. Si $a_n$ se parece a una potencia $1/n^p$, comparación por límite con la serie p. Si $a_n=f(n)$ con $f$ decreciente e integrable, la integral. Si nada de eso, una comparación directa. Las series con signos se tratan en el [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html).* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-diagrama-7))

### Práctica (en la terminal): SymPy decide diez series, y tú decides el criterio

Vas a pedirle a SymPy que decida diez series con `Sum(...).is_convergent()` y a comparar su respuesta con las sumas parciales numéricas. Antes de correrlo, escribe para cada serie qué criterio usarías y qué esperas. Usa la carpeta `sucesiones` del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), con el entorno activado:

```
# Windows
cd $HOME\sucesiones
.venv\Scripts\activate

# macOS y Linux
cd ~/sucesiones
source .venv/bin/activate
```

1. Guarda este programa como `criterios.py` dentro de `sucesiones`.

```
"""Diez series de términos positivos: qué dice SymPy y qué dicen las sumas parciales.

Uso: python criterios.py
"""
import numpy as np
import sympy as sp

n = sp.symbols("n", integer=True, positive=True)

# (nombre, término general, primer índice)
series = [
    ("1/n^2", 1 / n**2, 1),
    ("1/sqrt(n)", 1 / sp.sqrt(n), 1),
    ("sen(1/n)", sp.sin(1 / n), 1),
    ("n!/n^n", sp.factorial(n) / n**n, 1),
    ("n^2/2^n", n**2 / 2**n, 1),
    ("(n/(2n+1))^n", (n / (2 * n + 1)) ** n, 1),
    ("1/(n ln^2 n)", 1 / (n * sp.log(n) ** 2), 2),
    ("1 - cos(1/n)", 1 - sp.cos(1 / n), 1),
    ("e - (1+1/n)^n", sp.E - (1 + 1 / n) ** n, 1),
    ("|sen n|/n^2", sp.Abs(sp.sin(n)) / n**2, 1),
]

def suma_parcial(a, inicio, N):
    """Suma numérica de a(inicio) + ... + a(N) con NumPy (las de factoriales, término a término)."""
    if a.has(sp.factorial):
        return float(sum(sp.N(a.subs(n, k)) for k in range(inicio, min(N, 150) + 1)))
    f = sp.lambdify(n, a, "numpy")
    k = np.arange(inicio, N + 1, dtype=float)
    return float(np.sum(f(k)))

print(f"{'serie':<16}{'SymPy dice':<33}{'S_1000':>12}{'S_100000':>12}")
for nombre, a, inicio in series:
    try:
        r = sp.Sum(a, (n, inicio, sp.oo)).is_convergent()
        veredicto = "converge" if r is sp.true else "diverge" if r is sp.false else f"no sabe ({r})"
    except Exception as e:  # SymPy no siempre puede decidir
        veredicto = f"no decide: {type(e).__name__}"
    s1 = suma_parcial(a, inicio, 1000)
    s2 = suma_parcial(a, inicio, 100_000)
    print(f"{nombre:<16}{veredicto:<33}{s1:>12.6f}{s2:>12.6f}")
```

2. Córrelo (tarda unos quince segundos):

```
# Windows
python criterios.py

# macOS y Linux
python3 criterios.py
```

En esta máquina, con SymPy 1.14, la salida fue:

```
serie           SymPy dice                             S_1000    S_100000
1/n^2           converge                             1.643935    1.644924
1/sqrt(n)       diverge                             61.801009  630.996759
sen(1/n)        diverge                              7.293572   11.898247
n!/n^n          converge                             1.879854    1.879854
n^2/2^n         converge                             6.000000    6.000000
(n/(2n+1))^n    converge                             0.649762    0.649762
1/(n ln^2 n)    converge                             1.964988    2.022884
1 - cos(1/n)    diverge                              0.778259    0.778754
e - (1+1/n)^n   no decide: RecursionError            8.904574   15.161744
|sen n|/n^2     no decide: NotImplementedError       1.279253    1.279883
```

**Qué observar:** en dos series SymPy no decide, y la comparación las resuelve: $|\operatorname{sen}n|/n^2\le1/n^2$ converge, y $e-(1+1/n)^n\sim e/(2n)$ diverge, como delatan sus sumas, que crecen como un logaritmo. Más grave: para $1-\cos(1/n)$ SymPy **responde mal**: dice «diverge», pero la comparación por límite con $1/n^2$ (cociente $\to\tfrac12$) prueba que converge, y las sumas parciales casi no se mueven. Un sistema de álgebra computacional es una ayuda, no un árbitro. Fíjate también en $1/(n\ln^2n)$: converge, pero entre $S_{1000}$ y $S_{100\,000}$ todavía sube $0{,}06$; la tabla sola no basta para saber a qué valor llega.

## Fórmula de Stirling y producto de Wallis

Los criterios deciden si una serie converge. Las mismas comparaciones también sirven para *aproximar* números, y el ejemplo clásico es el factorial. $100!$ tiene 158 cifras; ¿se puede dar su tamaño sin multiplicar cien números? La respuesta mezcla una suma, una integral y, sorprendentemente, el número $\pi$.

El primer paso es el **producto de Wallis** (*Wallis product*), que John Wallis publicó en 1656. Sale de las integrales $W_n=\int_0^{\pi/2}\operatorname{sen}^nx\,dx$, que en el [capítulo 10 de Cálculo](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html) se calculan con la fórmula de reducción $W_n=\frac{n-1}{n}W_{n-2}$, $W_0=\frac\pi2$ y $W_1=1$. Aplicándola hasta el final:

$$
W_{2n}=\frac{1\cdot3\cdots(2n-1)}{2\cdot4\cdots(2n)}\cdot\frac{\pi}{2},\qquad W_{2n+1}=\frac{2\cdot4\cdots(2n)}{3\cdot5\cdots(2n+1)} .\tag{5.2}
$$

**Teorema 5.13** (producto de Wallis)

$$
\frac{\pi}{2}=\lim_{n\to\infty}\prod_{k=1}^{n}\frac{(2k)(2k)}{(2k-1)(2k+1)}=\frac21\cdot\frac23\cdot\frac43\cdot\frac45\cdot\frac65\cdot\frac67\cdots
$$

La idea: las integrales $W_n$ bajan con $n$, y dos consecutivas se parecen cada vez más; su cociente tiende a $1$, y ese cociente, escrito con [(5.2)](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#eq:s05-wallis-int), es $\pi/2$ dividido por el producto.

**Demostración · [Teorema 5.13](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-wallis).** En $[0,\pi/2]$ se cumple $0\le\operatorname{sen}x\le1$, así que $\operatorname{sen}^{n+1}x\le\operatorname{sen}^nx$ y $W_{n+1}\le W_n$. En particular,

$$
W_{2n+1}\le W_{2n}\le W_{2n-1},\qquad\text{y entonces}\qquad1\le\frac{W_{2n}}{W_{2n+1}}\le\frac{W_{2n-1}}{W_{2n+1}}=\frac{2n+1}{2n},
$$

donde la última igualdad es la fórmula de reducción con $2n+1$. Por el teorema del sándwich ([cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html)), $W_{2n}/W_{2n+1}\to1$. Con [(5.2)](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#eq:s05-wallis-int),

$$
\frac{W_{2n}}{W_{2n+1}}=\frac{\pi}{2}\cdot\frac{1^2\cdot3^2\cdots(2n-1)^2\,(2n+1)}{2^2\cdot4^2\cdots(2n)^2}=\frac{\pi}{2}\cdot\frac{1}{P_n},
$$

donde $P_n=\prod_{k=1}^n\frac{(2k)^2}{(2k-1)(2k+1)}$ (reordenando los factores impares). Como el cociente tiende a $1$, $P_n\to\pi/2$.

∎

El producto es hermoso y muy lento: $2P_{10}=3{,}0677$, $2P_{100}=3{,}1338$, $2P_{1000}=3{,}1408$. El error de $2P_k$ es casi $\pi/(4k)$: cada decimal nuevo cuesta diez veces más factores. Como fórmula para calcular $\pi$ no sirve; como puente, es lo que hace falta.

*Diagrama: **Wallis: $\pi$ sale de las áreas de $\operatorname{sen}^nx$.** A la izquierda, las curvas $\operatorname{sen}^nx$ en $[0,\pi/2]$ para $n$ de 0 a 6: cada una queda debajo de la anterior, y sus áreas $W_n$ bajan. A la derecha, $2P_k$ para $k$ de 1 a 40, subiendo despacio hacia $\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-diagrama-8))

Ahora el factorial. Su logaritmo es una suma, $\ln n!=\sum_{k=1}^n\ln k$, y la comparación con $\int_1^n\ln x\,dx=n\ln n-n+1$ sugiere $n!\approx(n/e)^n$ por un factor que crece despacio. James Stirling encontró ese factor en 1730: es la **fórmula de Stirling** (*Stirling's formula*).

**Teorema 5.14** (fórmula de Stirling)

$$
n!\sim\sqrt{2\pi n}\,\Bigl(\frac{n}{e}\Bigr)^n,\qquad\text{es decir,}\qquad\lim_{n\to\infty}\frac{n!}{\sqrt{2\pi n}\,(n/e)^n}=1 .
$$

Más precisamente, $\sqrt{2\pi n}\,(n/e)^n<n!<\sqrt{2\pi n}\,(n/e)^n\,e^{1/(12n)}$ para todo $n\ge1$.

La idea: se mide el error en escala logarítmica con $d_n=\ln n!-(n+\frac12)\ln n+n$. Se prueba que $d_n$ baja y que $d_n-\frac1{12n}$ sube; una sucesión monótona encerrada por otra converge, a un número $C$. Eso da $n!\sim e^C\sqrt n\,(n/e)^n$, y el producto de Wallis fija $e^C=\sqrt{2\pi}$.

**Lema 5.15** (dos desigualdades para el logaritmo). Para $0<t<1$:

$$
2t\;<\;\ln\frac{1+t}{1-t}\;<\;2t+\frac{2t^3}{3(1-t^2)} .
$$

**Demostración · [Lema 5.15](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-lema-log).** Sea $g(t)=\ln\frac{1+t}{1-t}-2t$. Entonces $g(0)=0$ y $g'(t)=\frac{1}{1+t}+\frac{1}{1-t}-2=\frac{2}{1-t^2}-2=\frac{2t^2}{1-t^2}>0$, así que $g$ crece y $g(t)>0$ para $t>0$ ([capítulo 5 de Cálculo](https://aaramirez.github.io/mate-calculo/05-valor-medio.html)). Para la otra, sea $h(t)=2t+\frac{2t^3}{3(1-t^2)}-\ln\frac{1+t}{1-t}$. Con $\frac{d}{dt}\frac{t^3}{1-t^2}=\frac{3t^2-t^4}{(1-t^2)^2}$,

$$
h'(t)=2+\frac{2(3t^2-t^4)}{3(1-t^2)^2}-\frac{2}{1-t^2}=\frac{4t^4}{3(1-t^2)^2}>0,
$$

y como $h(0)=0$, $h(t)>0$ para $t>0$.

∎

**Demostración · [Teorema 5.14](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-stirling).** *Paso 1: la diferencia de dos términos.* Con $d_n=\ln n!-(n+\tfrac12)\ln n+n$,

$$
d_n-d_{n+1}=\Bigl(n+\tfrac12\Bigr)\ln\frac{n+1}{n}-1 .
$$

Con $t=\frac{1}{2n+1}$ se tiene $\frac{1+t}{1-t}=\frac{n+1}{n}$ y $n+\frac12=\frac{1}{2t}$, así que $d_n-d_{n+1}=\frac{1}{2t}\ln\frac{1+t}{1-t}-1$.

*Paso 2: $d_n$ decrece.* Por el [Lema 5.15](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-lema-log), $\frac1{2t}\ln\frac{1+t}{1-t}>1$, y $d_n-d_{n+1}>0$.

*Paso 3: $d_n-\frac{1}{12n}$ crece.* Por la otra desigualdad del lema,

$$
d_n-d_{n+1}<\frac{t^2}{3(1-t^2)}=\frac{1}{3\bigl((2n+1)^2-1\bigr)}=\frac{1}{12n(n+1)}=\frac{1}{12n}-\frac{1}{12(n+1)} ,
$$

que reordenado dice $d_n-\frac1{12n}<d_{n+1}-\frac{1}{12(n+1)}$.

*Paso 4: el límite.* $(d_n)$ decrece y está acotada por abajo por $d_1-\frac1{12}$, porque $d_n>d_n-\frac1{12n}\ge d_1-\frac1{12}$. Por el teorema de la convergencia monótona, $d_n\to C$, y de los pasos 2 y 3, $C<d_n<C+\frac1{12n}$. Exponenciando, $n!=e^{d_n}\sqrt n\,(n/e)^n$ y

$$
e^C\sqrt n\Bigl(\frac ne\Bigr)^n<n!<e^C\sqrt n\Bigl(\frac ne\Bigr)^ne^{1/(12n)} .
$$

*Paso 5: Wallis da la constante.* El producto de Wallis se puede escribir como $\dfrac{1}{2n+1}\Bigl(\dfrac{2^{2n}(n!)^2}{(2n)!}\Bigr)^2\to\dfrac{\pi}{2}$, porque $2\cdot4\cdots(2n)=2^nn!$ y $1\cdot3\cdots(2n-1)=\frac{(2n)!}{2^nn!}$. Con $n!\sim e^C\sqrt n(n/e)^n$ y $(2n)!\sim e^C\sqrt{2n}(2n/e)^{2n}$,

$$
\frac{2^{2n}(n!)^2}{(2n)!}\sim\frac{2^{2n}e^{2C}\,n\,(n/e)^{2n}}{e^C\sqrt{2n}\,2^{2n}(n/e)^{2n}}=e^C\sqrt{\frac n2},
$$

y el producto de Wallis queda $\frac{1}{2n+1}\cdot e^{2C}\frac n2\to\frac{e^{2C}}{4}$. Igualando con $\frac\pi2$, $e^{2C}=2\pi$ y $e^C=\sqrt{2\pi}$.

∎

*Diagrama: **La demostración de Stirling en un esquema.** A la izquierda, la cadena: definir $d_n$, ver que baja, ver que $d_n-\frac1{12n}$ sube, concluir que converge a $C$ y fijar $e^{2C}=2\pi$ con Wallis. A la derecha, las dos sucesiones: los puntos azules de $d_n$ bajan, los naranjas de $d_n-\frac1{12n}$ suben, y se encuentran en $\ln\sqrt{2\pi}=0{,}9189$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-diagrama-9))

Con $n=10$, Stirling da $3\,598\,696$ frente a $10!=3\,628\,800$: un $0{,}83$ % menos. El error relativo es casi $\frac1{12n}$, que con $n=100$ ya es $0{,}083$ %. Ojo: el error *absoluto* crece sin límite (con $n=100$ es de unas $7{,}8\cdot10^{154}$ unidades); lo que tiende a $0$ es el error relativo, y eso es lo que significa el símbolo $\sim$.

> **Laboratorio interactivo: Compara n! con la aproximación de Stirling al subir n y mira el error relativo bajar**
>
> Sube $n$ con el deslizador o con los botones. Los puntos son el error relativo $(k!-\text{aprox.})/k!$ para $k$ de 1 a $n$, en escala logarítmica, y la curva punteada es $\frac{1}{12k}$. La lectura da $n!$, la aproximación y los dos errores. Cambia la aproximación: con el factor $1+\frac1{12n}$ el error baja mucho más rápido, y sin la raíz $\sqrt{2\pi n}$ no baja nunca.
>
> El eje vertical es logarítmico: cada línea de la cuadrícula es diez veces más chica que la de arriba. Compara los puntos con la curva punteada 1/(12k).
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-lab-2

> **En la práctica.** **Stirling en una computadora.** Ningún programa calcula $\ln(10^6!)$ multiplicando: `math.lgamma(n + 1)` en Python y `scipy.special.gammaln` dan el logaritmo del factorial con fórmulas de la familia de Stirling. Así se manejan probabilidades binomiales con $n$ enorme, entropías en física estadística o verosimilitudes en estadística sin desbordar. En informática, Stirling da un límite famoso: un algoritmo que ordena $n$ datos comparándolos de a dos necesita, en el peor caso, al menos $\log_2(n!)$ comparaciones, porque cada comparación tiene dos respuestas y hay $n!$ órdenes posibles. Por Stirling, $\log_2 n!\approx n\log_2n-1{,}44\,n$: con $n=1000$, unas $8\,529$ comparaciones. Ningún método de ordenamiento por comparaciones puede hacerlo mejor, y algoritmos como el ordenamiento por mezcla (*merge sort*) se acercan a esa cota.

## Estimar el resto: cuántos términos hacen falta para cada decimal

Saber que una serie converge no dice cuántos términos hay que sumar. La pregunta del curso, cuántos términos para cada decimal, se responde acotando el **resto** (*remainder*) $R_N=S-S_N=\sum_{k>N}a_k$: lo que falta sumar.

**Proposición 5.16** (cota integral del resto). Si $f$ es continua, positiva y decreciente en $[N,\infty)$, $a_k=f(k)$ y $\int_N^\infty f$ converge, entonces

$$
\int_{N+1}^{\infty}f(x)\,dx\;\le\;R_N\;\le\;\int_{N}^{\infty}f(x)\,dx .\tag{5.3}
$$

**Demostración · [Proposición 5.16](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-resto-integral).** Es la cuenta del [Teorema 5.6](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-integral) empezando en $N$: de $a_{k+1}\le\int_k^{k+1}f\le a_k$, sumando la derecha para $k\ge N+1$ se obtiene $\int_{N+1}^\infty f\le a_{N+1}+a_{N+2}+\dots=R_N$, y sumando la izquierda para $k\ge N$, $R_N\le\int_N^\infty f$.

∎

**Ejemplo 5.17** (seis decimales de π²/6). Para $\sum 1/n^2$, [(5.3)](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#eq:s05-resto) da $\frac1{N+1}\le R_N\le\frac1N$. Si se usa $S_N$ como aproximación, el error es menor que $\frac1N$, y para seis decimales ($\text{error}<0{,}5\cdot10^{-6}$) hace falta $N=2\,000\,000$. Cada decimal más multiplica por diez el trabajo.

Pero la cota dice más que «menor que $1/N$»: dice que $S$ está en el intervalo $\bigl[S_N+\frac1{N+1},\ S_N+\frac1N\bigr]$, cuyo ancho es $\frac1N-\frac1{N+1}=\frac{1}{N(N+1)}$. Si se toma el punto medio, el error es a lo sumo la mitad del ancho, $\frac{1}{2N(N+1)}$, y basta $N(N+1)>10^6$, es decir, $N=1000$. Con mil términos:

$$
S_{1000}+\tfrac12\Bigl(\tfrac1{1000}+\tfrac1{1001}\Bigr)=1{,}6449340671\ldots,\qquad\frac{\pi^2}{6}=1{,}6449340668\ldots
$$

El error real es $3{,}3\cdot10^{-10}$, mucho menor que la cota. Y de paso sale $\pi$: $\sqrt{6\cdot1{,}6449340671\ldots}=3{,}1415926539\ldots$, con nueve decimales correctos, contra los dos de $\sqrt{6S_{1000}}=3{,}1406\ldots$

*Diagrama: **El resto de $\sum1/n^2$.** A la izquierda, los términos que faltan después de $N=4$ son rectángulos bajo la curva $1/x^2$: su área total, $R_4=0{,}2213\ldots$, queda entre el área desde $5$, que es $\frac15$, y el área desde $4$, que es $\frac14$. A la derecha, cuántos términos hacen falta para $d$ decimales: con la cota simple, $2\cdot10^d$; con el punto medio, cerca de $10^{d/2}$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-diagrama-10))

Cuando los términos bajan como una geométrica, el resto se acota con la geométrica misma.

**Proposición 5.18** (cota del resto con la razón). Si $a_k>0$ y $\dfrac{a_{k+1}}{a_k}\le r<1$ para todo $k\ge N+1$, entonces

$$
R_N\le\frac{a_{N+1}}{1-r} .
$$

**Demostración · [Proposición 5.18](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#s05-resto-razon).** Encadenando el cociente, $a_{N+1+j}\le a_{N+1}r^j$ para $j\ge0$, y $R_N=\sum_{j\ge0}a_{N+1+j}\le a_{N+1}\sum_{j\ge0}r^j=\frac{a_{N+1}}{1-r}$.

∎

**Ejemplo 5.19** (Σ n²/2ⁿ con seis decimales). Para $a_k=k^2/2^k$, el cociente $\frac{(1+1/k)^2}{2}$ decrece con $k$, así que para $k\ge N+1$ queda debajo de $r=\frac{(1+1/(N+1))^2}{2}$. Con $N=31$ la cota da $5{,}09\cdot10^{-7}$, todavía por encima de $0{,}5\cdot10^{-6}$; con $N=32$ da $2{,}70\cdot10^{-7}$. Treinta y dos términos garantizan seis decimales de la suma, que es $6$. Comparado con los dos millones de la cota simple de $\sum1/n^2$, se ve la diferencia entre una serie que baja como una geométrica y una que baja como una potencia.

El mismo razonamiento, aplicado a $\sum 1/k!$, muestra que diez términos dan seis decimales de $e$; ese cálculo es del [cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html).

> **Laboratorio interactivo: Elige cuántos decimales quieres de Σ 1/n² y mira la cota integral del resto decir cuántos términos hay que sumar**
>
> Elige los decimales $d$ y el método: la cota simple, que usa $S_N$ con error menor que $1/N$, o el punto medio del intervalo de [(5.3)](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#eq:s05-resto). La gráfica, con las dos escalas logarítmicas, muestra la cota (naranja) y el error real (puntos azules) contra la tolerancia $\frac12\cdot10^{-d}$ (verde); la línea vertical marca el $N$ que hace falta. La lectura da $N$, la estimación, el error real y el valor de $\pi$ que se obtiene con $\sqrt{6S}$.
>
> Las dos escalas son logarítmicas. La cota simple baja como 1/N; la del punto medio, como 1/N²: por eso necesita la raíz cuadrada de los términos.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#05-lab-5

Una advertencia que el ejemplo esconde: un error menor que $0{,}5\cdot10^{-6}$ no garantiza que redondear a seis decimales dé el valor correcto, si el número está muy cerca de un punto medio entre dos redondeos. Para afirmar cifras, hay que mirar el intervalo completo, no solo su ancho.

En la computadora, sumar dos millones de términos no es solo lento: cada suma de punto flotante agrega un error de redondeo. Sumarlos de los más chicos a los más grandes, o usar `math.fsum`, que lleva la cuenta de lo que se pierde, reduce ese error; `mpmath.nsum` va más lejos y acelera la convergencia con extrapolación, la misma idea del punto medio llevada más lejos, que se estudia en [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

## Ejercicios

**Ejercicio 5.1** ★☆☆. Decide si convergen: (a) $\sum\dfrac{1}{n^2+5}$; (b) $\sum\dfrac{n+1}{n^2}$; (c) $\sum\dfrac{1}{\sqrt{n^3+1}}$.

**Pista.** Quédate con la potencia que manda arriba y abajo y compara por límite con la serie p.

**Solución.** (a) Converge: $\frac{1}{n^2+5}\le\frac1{n^2}$. (b) Diverge: $\frac{n+1}{n^2}\ge\frac1n$. (c) Converge: el cociente con $1/n^{3/2}$ tiende a $1$ y $\frac32>1$.

**Ejercicio 5.2** ★☆☆. Usa la razón o la raíz: (a) $\sum\dfrac{5^n}{n!}$; (b) $\sum\dfrac{n^{10}}{1{,}1^n}$; (c) $\sum\Bigl(\dfrac{2n}{3n+1}\Bigr)^n$.

**Pista.** Factoriales con razón, potencias $n$-ésimas con raíz. En (b), el cociente es $\frac{(1+1/n)^{10}}{1{,}1}$.

**Solución.** (a) $\frac{a_{n+1}}{a_n}=\frac{5}{n+1}\to0$: converge. (b) El cociente tiende a $\frac1{1{,}1}<1$: converge, aunque los primeros términos crezcan mucho (el máximo está cerca de $n=105$). (c) La raíz es $\frac{2n}{3n+1}\to\frac23$: converge.

**Ejercicio 5.3** ★☆☆. ¿Para qué valores de $p$ converge $\sum_{n\ge2}\dfrac{1}{n(\ln n)^p}$?

**Pista.** Criterio de la integral con la sustitución $u=\ln x$.

**Solución.** $\int_2^R\frac{dx}{x(\ln x)^p}=\int_{\ln2}^{\ln R}\frac{du}{u^p}$, que converge cuando $R\to\infty$ si y solo si $p>1$. La serie converge exactamente para $p>1$, como la serie p, pero una escala más abajo.

**Ejercicio 5.4** ★★☆. Usa la cota integral del resto para decidir cuántos términos de $\sum 1/n^3$ garantizan un error menor que $10^{-6}$ si se usa $S_N$, y cuántos si se usa el punto medio del intervalo.

**Pista.** $\int_N^\infty x^{-3}\,dx=\frac{1}{2N^2}$. El ancho del intervalo es $\frac1{2N^2}-\frac1{2(N+1)^2}$.

**Solución.** Con $S_N$: $\frac1{2N^2}<10^{-6}$ pide $N\ge708$. Con el punto medio, el error es a lo sumo $\frac14\bigl(\frac1{N^2}-\frac1{(N+1)^2}\bigr)\approx\frac{1}{2N^3}$, y basta $N=79$ (con $N=79$ la cota exacta es $9{,}95\cdot10^{-7}$; con $N=78$ todavía pasa de $10^{-6}$). La suma es $\zeta(3)=1{,}2020569\ldots$

**Ejercicio 5.5** ★★☆. Demuestra que si $a_n\ge0$ y $\sum a_n$ converge, entonces $\sum a_n^2$ converge. ¿Vale el recíproco?

**Pista.** Si $a_n\to0$, desde algún $n$ se tiene $a_n\le1$.

**Solución.** Como la serie converge, $a_n\to0$, y hay $N$ con $a_n\le1$ para $n\ge N$; entonces $a_n^2\le a_n$ y se aplica la comparación. El recíproco es falso: $\sum1/n^2$ converge y $\sum1/n$ no.

**Ejercicio 5.6** ★★☆. Usa Stirling para estimar el coeficiente binomial central $\binom{2n}{n}$ y verifica con $n=10$.

**Pista.** $\binom{2n}{n}=\frac{(2n)!}{(n!)^2}$; reemplaza cada factorial por su aproximación.

**Solución.** $\binom{2n}{n}\sim\dfrac{\sqrt{4\pi n}\,(2n/e)^{2n}}{2\pi n\,(n/e)^{2n}}=\dfrac{4^n}{\sqrt{\pi n}}$. Con $n=10$: $\frac{4^{10}}{\sqrt{10\pi}}\approx187\,079$, frente a $\binom{20}{10}=184\,756$; un $1{,}3$ % de más. Es la probabilidad de que en $2n$ lanzamientos de una moneda salgan exactamente $n$ caras, $\binom{2n}{n}/4^n\approx1/\sqrt{\pi n}$.

**Ejercicio 5.7** ★★☆. Decide si converge $\sum\dfrac{n!}{n^n}\,2^n$ y $\sum\dfrac{n!}{n^n}\,3^n$.

**Pista.** El cociente de $n!/n^n$ tiende a $1/e$; multiplica por $2$ o por $3$ y compara con $e=2{,}718\ldots$

**Solución.** Los cocientes tienden a $2/e<1$ y $3/e>1$: la primera converge y la segunda diverge. Con $e$ en lugar de $2$ o $3$ el cociente tiende a $1$ y la razón no decide; Stirling muestra que entonces $a_n\sim\sqrt{2\pi n}$, que no tiende a $0$, y la serie diverge.

**Ejercicio 5.8** ★★★. Demuestra que si $a_n>0$, entonces $\limsup\sqrt[n]{a_n}\le\limsup\dfrac{a_{n+1}}{a_n}$. Concluye que si la razón decide, la raíz también.

**Pista.** Si el cociente es $\le r$ desde $N$, entonces $a_n\le a_Nr^{n-N}$, y $\sqrt[n]{a_Nr^{-N}}\to1$.

**Solución.** Si el $\limsup$ de la razón es $+\infty$ no hay nada que probar. Si no, sea $r$ mayor que él; hay $N$ con $a_{k+1}\le ra_k$ para $k\ge N$, y entonces $a_n\le a_Nr^{n-N}=(a_Nr^{-N})\,r^n$ para $n\ge N$. Tomando raíz, $\sqrt[n]{a_n}\le\sqrt[n]{a_Nr^{-N}}\cdot r$, y el primer factor tiende a $1$ porque $c^{1/n}\to1$ para $c>0$. Así $\limsup\sqrt[n]{a_n}\le r$ para todo $r$ mayor que el $\limsup$ de la razón, que es lo pedido. Si la razón da $\limsup<1$, la raíz también; la desigualdad simétrica con $\liminf$ cubre el caso de divergencia.

**Ejercicio 5.9** ★★★. (a) Demuestra que $\ln(N+1)\le H_N\le1+\ln N$, donde $H_N=1+\frac12+\dots+\frac1N$. (b) ¿Cuántos términos de la armónica hacen falta para que su suma pase de $100$?

**Pista.** (a) Es [(5.1)](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html#eq:s05-sandwich) con $f(x)=1/x$. (b) Usa $H_N\approx\ln N+\gamma$.

**Solución.** (a) Con $f(x)=1/x$, $\int_1^{N+1}\frac{dx}x=\ln(N+1)$ y $1+\int_1^N\frac{dx}x=1+\ln N$. (b) La parte (a) dice que hace falta $\ln(N+1)\ge 99$ como mucho y $1+\ln N\ge100$ como mínimo, así que $N$ está entre $e^{99}$ y $e^{100}$. Con $H_N\approx\ln N+0{,}5772$, $N\approx e^{99{,}42}\approx1{,}5\cdot10^{43}$. Ninguna computadora puede sumar tantos términos.

## Con la IA

### Prompt para la IA: Elegir el criterio

```
Dame diez series de términos positivos, mezcladas, sin decirme si convergen. Para cada una, primero te digo qué criterio usaría y por qué, y después tú me dices si mi elección funciona, qué cuentas faltan y si había un camino más corto. Incluye al menos dos donde la razón dé $1$ y una con logaritmos.
```

### Prompt para la IA: Revisar mi cota del resto

```
Voy a acotar el resto de una serie para saber cuántos términos hacen falta para cinco decimales. No me des la respuesta: revisa si la función que uso es decreciente desde el $N$ que elijo, si confundí $\int_N^\infty$ con $\int_{N+1}^\infty$ y si el número de cifras que afirmo está garantizado. Empieza con $\sum 1/n^4$.
```

## La idea clave

Para decidir si una serie converge, se compara con una que ya se conoce. En una serie de términos positivos, las sumas parciales solo suben, así que converge si y solo si tiene techo; de ahí salen la comparación y la comparación por límite. La serie p, decidida con una integral, es la regla de medir para lo que baja como una potencia; la geométrica, a través de la razón y la raíz, para lo que baja como una exponencial. Cuando esos dos límites dan $1$, no deciden. Las mismas desigualdades entre sumas e integrales acotan el resto, y así responden cuántos términos hacen falta para cada decimal, y dan la fórmula de Stirling, con el $\pi$ del producto de Wallis.

## Pruébate

### Pruébate

- **¿Por qué una serie de términos positivos no puede oscilar?**
  Respuesta: Porque sus sumas parciales forman una sucesión creciente: o están acotadas y convergen, o tienden a $+\infty$.
- **Si $0\le a_n\le b_n$ y $\sum a_n$ converge, ¿qué se sabe de $\sum b_n$?**
  Respuesta: Nada: estar encima de una convergente no dice nada.
- **¿Para qué $p$ converge $\sum1/n^p$?**
  Respuesta: Para $p>1$.
- **¿Qué dice el criterio de la razón si el límite es $1$?**
  Respuesta: Nada: la armónica y $\sum1/n^2$ dan $1$ y una diverge y la otra converge.
- **¿Qué criterio conviene con factoriales? ¿Y con potencias $n$-ésimas?**
  Respuesta: La razón con factoriales; la raíz con potencias $n$-ésimas.
- **¿Qué dice la fórmula de Stirling?**
  Respuesta: Que $n!$ dividido por $\sqrt{2\pi n}(n/e)^n$ tiende a $1$: el error relativo tiende a $0$, cerca de $1/(12n)$.
- **¿Entre qué números está el resto de $\sum1/n^2$ después de $N$ términos?**
  Respuesta: Entre $\frac1{N+1}$ y $\frac1N$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el criterio de condensación de Cauchy y por qué con él la serie p se decide sin integrales?
   Pista: busca «Cauchy condensation test p-series».
2. ¿Qué son los criterios de Raabe y de Gauss, y qué series deciden cuando la razón da 1?
   Pista: busca «Raabe's test Gauss's test ratio equals 1».
3. ¿Qué demostró Roger Apéry en 1978 sobre $\zeta(3)$ y qué se sabe hoy de la irracionalidad de $\zeta(5)$?
   Pista: busca «Apéry's theorem zeta(5) irrational».
4. ¿Por qué la serie completa de Stirling, $\ln n!\approx\dots+\frac{1}{12n}-\frac{1}{360n^3}+\dots$, diverge para todo $n$ y aun así sirve para calcular?
   Pista: busca «Stirling series asymptotic divergent».
5. ¿Cómo calcula una biblioteca la función gamma, por ejemplo con la aproximación de Lanczos?
   Pista: busca «Lanczos approximation gamma function».
6. ¿Qué relación hay entre $6/\pi^2$ y la probabilidad de que dos enteros elegidos al azar no tengan divisores comunes?
   Pista: busca «probability two integers coprime 6/pi^2».

## Para saber más

### Para saber más

- [The Divergence and Integral Tests (OpenStax Calculus 2)](https://openstax.org/books/calculus-volume-2/pages/5-3-the-divergence-and-integral-tests) · el criterio de la integral y la serie p, con ejercicios, en inglés
- [Comparison Tests (OpenStax Calculus 2)](https://openstax.org/books/calculus-volume-2/pages/5-4-comparison-tests) · comparación directa y por límite, en inglés
- [Ratio and Root Tests (OpenStax Calculus 2)](https://openstax.org/books/calculus-volume-2/pages/5-6-ratio-and-root-tests) · los dos criterios y una guía para elegir, en inglés
- [Integral Test (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcII/IntegralTest.aspx) · ejemplos resueltos y la estimación del resto, en inglés
- [Stirling's approximation](https://en.wikipedia.org/wiki/Stirling%27s_approximation) · historia, demostraciones y la serie completa, en inglés
- [Wallis product](https://en.wikipedia.org/wiki/Wallis_product) · el producto y su relación con Stirling, en inglés
- [Basel problem](https://en.wikipedia.org/wiki/Basel_problem) · las demostraciones de Euler y las modernas de π²/6, en inglés
- [Summation en SymPy](https://docs.sympy.org/latest/modules/concrete.html) · Sum, is_convergent y doit, en inglés
