---
titulo: "Convergencia absoluta, condicional y reordenamientos"
curso: "Sucesiones y series"
posicion: "Capítulo 06 de 10"
url: https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Convergencia absoluta, condicional y reordenamientos

*En una suma finita el orden no importa: 1 + 2 + 3 da lo mismo que 3 + 1 + 2. En una serie infinita sí puede importar. La misma lista de números, 1, −1/2, 1/3, −1/4…, suma ln 2 en un orden, (3/2) ln 2 en otro y cualquier número que elijas en un tercero. Este capítulo separa las series que se portan como sumas finitas, las absolutamente convergentes, de las que no, y da las herramientas para las series con signos: el criterio de Leibniz, que calcula ln 2 y π/4 con su cota de error, el teorema de Riemann, el producto de Cauchy y los criterios de Dirichlet y de Abel.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Series alternadas y el criterio de Leibniz

Los criterios del [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html) (comparación, integral, razón, raíz) son para series de términos positivos. Allí las sumas parciales solo suben, y la única pregunta es si se quedan acotadas. Cuando los términos cambian de signo aparece un fenómeno nuevo: las cancelaciones. Una serie puede converger no porque sus términos sean pequeños muy rápido, sino porque lo que un término suma, el siguiente lo resta casi entero.

> **Imagínalo así.** Piensa en alguien que camina hacia una puerta dando un paso adelante y uno atrás, cada vez más cortos: un metro adelante, medio atrás, un tercio adelante, un cuarto atrás. Nunca se queda quieto, pero sus vaivenes se achican y su posición se va encerrando en un punto. La distancia total que camina es infinita (es la serie armónica), y sin embargo llega a un lugar preciso.

**Definición 6.1** (serie alternada). Una **serie alternada** (*alternating series*) es una serie de la forma

$$
\sum_{n=1}^{\infty}(-1)^{n+1}a_n=a_1-a_2+a_3-a_4+\cdots,\qquad a_n>0 .
$$

**Ejemplo 6.2** (alternadas y no alternadas). La **armónica alternada** $1-\tfrac12+\tfrac13-\tfrac14+\cdots$ es alternada con $a_n=1/n$. También lo es la serie de Leibniz $1-\tfrac13+\tfrac15-\cdots$, con $a_n=1/(2n-1)$. Contraejemplo: $\sum\operatorname{sen}n/n$ cambia de signo, pero no alterna uno a uno ($\operatorname{sen}1$, $\operatorname{sen}2$ y $\operatorname{sen}3$ son positivos); la estudia la última sección.

El criterio que sigue lleva el nombre de Leibniz, que lo usó con la serie de $\pi/4$.

**Teorema 6.3** (criterio de Leibniz). Si $(a_n)$ es decreciente y $a_n\to0$, la serie alternada $\sum(-1)^{n+1}a_n$ converge. Además, si $S$ es su suma y $S_n$ la suma parcial,

$$
|S-S_n|\le a_{n+1},\tag{6.1}
$$

y el resto $R_n=S-S_n$ tiene el signo del primer término omitido, $(-1)^{n}a_{n+1}$.

Este es el **criterio de Leibniz** (*alternating series test*, o *Leibniz test*). La idea de la demostración: las sumas parciales pares suben, las impares bajan, cada impar queda por encima de cada par y la distancia entre dos seguidas es un término, que tiende a $0$. Es el teorema de los intervalos encajados con las sumas parciales como extremos.

**Demostración · [Teorema 6.3](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-leibniz).** *Las pares suben y las impares bajan.* $S_{2n+2}-S_{2n}=a_{2n+1}-a_{2n+2}\ge0$ y $S_{2n+1}-S_{2n-1}=-a_{2n}+a_{2n+1}\le0$, porque $(a_n)$ decrece.

*Cada impar está sobre cada par.* $S_{2n+1}-S_{2n}=a_{2n+1}>0$. Dados $m$ y $n$, con $k=\max(m,n)$: $S_{2m}\le S_{2k}<S_{2k+1}\le S_{2n+1}$.

Entonces $(S_{2n})$ es creciente y acotada por $S_1$, y $(S_{2n+1})$ es decreciente y acotada por $S_2$. Por el teorema de la convergencia monótona del [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html), $S_{2n}\to P$ y $S_{2n+1}\to I$. Como $S_{2n+1}-S_{2n}=a_{2n+1}\to0$, $P=I$. Las dos subsucesiones (pares e impares) cubren todos los índices y tienen el mismo límite, así que $S_n\to S:=P$.

*La cota.* Por lo anterior, $S_{2n}\le S\le S_{2n+1}$ para todo $n$; también $S\le S_{2n+1}$ y $S\ge S_{2n+2}$. Es decir, $S$ queda siempre entre dos sumas parciales consecutivas $S_n$ y $S_{n+1}$. Entonces $|S-S_n|\le|S_{n+1}-S_n|=a_{n+1}$. Si $n$ es par, $S\ge S_n$ y el primer término omitido, $+a_{n+1}$, es positivo; si $n$ es impar, $S\le S_n$ y el término omitido es $-a_{n+1}$.

∎

*Diagrama: **Las sumas parciales encerradas.** Sobre la recta, $S_1$ a $S_8$ de la armónica alternada: cada arco azul salta a la derecha (se suma un término impar) y cada arco naranja a la izquierda (se resta un par), cada vez más corto. Debajo, los intervalos $[S_{2n},S_{2n+1}]$, encajados y de ancho $1/(2n+1)$. Todos contienen a $\ln2$ (verde).* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-diagrama-1))

Las dos hipótesis hacen falta. Sin $a_n\to0$, la serie diverge por la condición necesaria del [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html). Sin monotonía también puede fallar: con $a_{2k-1}=1/k$ y $a_{2k}=1/k^2$, los $a_n$ tienden a $0$ pero no decrecen, y $S_{2n}=\sum_{k\le n}(1/k-1/k^2)$ crece como la armónica.

> **Laboratorio interactivo: Suma la serie de Leibniz para π/4 y mira las sumas parciales saltar alrededor del valor**
>
> Sube $n$ con el deslizador o de a un término. Los puntos son las sumas parciales $S_n$: azules (n impar) por encima de $\pi/4$ y violetas (n par) por debajo; las curvas naranjas son la cota $\pi/4\pm1/(2n+1)$. Cambia a «$4\cdot S_n$ y $\pi$» para ver los decimales de $\pi$, y marca el promedio de dos sumas seguidas para ver cuánto mejora.
>
> Cada suma parcial salta al otro lado de π/4 y queda más cerca que la anterior. El salto es el término que se agrega, 1/(2n − 1): por eso la cota del error es el primer término omitido.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-lab-2

## ln 2 = 1 − 1/2 + 1/3 − … y la cota del error

El criterio de Leibniz dice que la armónica alternada converge, pero no a qué. Para saber que su suma es $\ln 2=0{,}693147180559\ldots$ hace falta una cuenta más, y la fórmula [(6.1)](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#eq:s06-cota) dice después cuántos términos hacen falta para cada decimal.

**Proposición 6.4** (la armónica alternada suma ln 2)

$$
1-\frac12+\frac13-\frac14+\cdots=\ln 2 .\tag{6.2}
$$

La idea: en la suma de los $2n$ primeros términos, los negativos se pueden reescribir y queda $\frac{1}{n+1}+\dots+\frac{1}{2n}$, una suma de rectángulos bajo la curva $1/x$ entre $n$ y $2n$, cuya área es $\ln 2n-\ln n=\ln 2$.

**Demostración · [Proposición 6.4](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-ln2).** Sea $H_m=1+\tfrac12+\dots+\tfrac1m$, la suma armónica del [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html). $S_{2n}$ es $H_{2n}$ con los términos pares restados en lugar de sumados, así que se obtiene restando dos veces los pares de $H_{2n}$:

$$
S_{2n}=H_{2n}-2\Bigl(\frac12+\frac14+\dots+\frac1{2n}\Bigr)=H_{2n}-H_n=\sum_{k=n+1}^{2n}\frac1k .
$$

Como $1/x$ es decreciente, para $k-1\le x\le k$ vale $\frac1k\le\frac1x$, y para $k\le x\le k+1$ vale $\frac1x\le\frac1k$. Integrando y sumando de $k=n+1$ a $2n$:

$$
\ln\frac{2n+1}{n+1}=\int_{n+1}^{2n+1}\frac{dx}{x}\le S_{2n}\le\int_{n}^{2n}\frac{dx}{x}=\ln 2 .
$$

El lado izquierdo tiende a $\ln2$, así que $S_{2n}\to\ln2$ por el teorema del sándwich ([cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html)). Y $S_{2n+1}=S_{2n}+\frac1{2n+1}\to\ln2$.

∎

*Diagrama: **$S_{2n}$ como área.** Con $n=4$: los cuatro rectángulos azules, de alturas $1/5$ a $1/8$, suman $H_8-H_4=S_8=0{,}6345$ y quedan bajo la curva $1/x$, cuya área entre $4$ y $8$ (verde) es $\ln2=0{,}6931$. A la derecha, las dos cotas de la demostración.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-diagrama-2))

Ahora la cota. Por la fórmula [(6.1)](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#eq:s06-cota), $|\ln2-S_n|\le\frac{1}{n+1}$, con desigualdad estricta porque $(1/n)$ decrece estrictamente. Para $d$ decimales se pide un error menor que $0{,}5\cdot10^{-d}$; la cota lo garantiza cuando $n+1>2\cdot10^{d}$.

| decimales $d$ | $n$ que garantiza la cota | $n$ que alcanza en la realidad |
|---|---|---|
| 1 | 20 | 10 |
| 2 | 200 | 100 |
| 3 | 2 000 | 1 000 |
| 4 | 20 000 | 10 000 |

*Diagrama: **$S_n$ dentro de su cota.** Las sumas parciales de la armónica alternada para $n\le30$: las impares arriba de $\ln2$, las pares abajo, y todas entre las curvas naranjas $\ln2\pm1/(n+1)$. Los puntos están más cerca de la línea verde que de las curvas: el error real es casi la mitad de la cota.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-diagrama-3))

La columna derecha muestra que el error real es cerca de $1/(2n)$: la cota se equivoca por un factor de 2. Con cualquiera de las dos, la serie es lenta: **cada decimal más cuesta diez veces más términos**. Con $n=1000$, $S_{1000}=0{,}6926474\ldots$, que tiene tres decimales correctos de $\ln2$ solo si se redondea con cuidado.

Que $S$ quede entre $S_n$ y $S_{n+1}$ sugiere un truco: el promedio $\tfrac12(S_n+S_{n+1})$ cae casi en el centro. Con $n=1000$ su error es $2{,}5\cdot10^{-7}$, contra $5\cdot10^{-4}$ de $S_{1000}$. Repetir la idea de promediar da los métodos de **aceleración de series alternadas** (*series acceleration*), como la transformación de Euler, que [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html) desarrolla; `mpmath.nsum` usa métodos de este tipo para sumar series lentas. Una serie mucho más rápida para $\ln2$ sale de la serie de potencias de $-\ln(1-x)$, en el [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html).

> **Laboratorio interactivo: Predice cuántos términos de 1 − 1/2 + 1/3 − … hacen falta para tres decimales de ln 2, y compruébalo con la cota del primer término omitido**
>
> Elige los decimales (3 de entrada), escribe tu predicción de $n$ y pulsa «Comprobar». La gráfica, en escala logarítmica en los dos ejes, muestra el error real (azul), la cota $1/(n+1)$ (naranja), la tolerancia (verde) y tu $n$ (rosa). La lectura dice si la cota garantiza tu $n$, si alcanza solo en la realidad o si no alcanza.
>
> Antes de comprobar, piensa: la cota dice que el error es menor que el primer término omitido, 1/(n + 1). ¿Qué n la deja por debajo de 0,0005?
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-lab-3

**El valor de π/4.** La serie de Leibniz cumple el criterio con $a_n=1/(2n-1)$, y su suma se calcula con la misma estrategia que en la [Proposición 6.4](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-ln2): escribir la suma parcial como una integral.

**Proposición 6.5** (serie de Leibniz)

$$
1-\frac13+\frac15-\frac17+\cdots=\frac{\pi}{4} .
$$

**Demostración · [Proposición 6.5](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-pi4).** La suma geométrica finita del [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html), con razón $-t^2$, da para todo $t$

$$
\frac{1}{1+t^2}=\sum_{k=0}^{n-1}(-1)^kt^{2k}+\frac{(-1)^nt^{2n}}{1+t^2} .
$$

Integrando entre $0$ y $1$, y usando $\int_0^1\frac{dt}{1+t^2}=\arctan1=\frac\pi4$ (el teorema fundamental del cálculo, en [Cálculo](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html)):

$$
\frac{\pi}{4}=\sum_{k=0}^{n-1}\frac{(-1)^k}{2k+1}+(-1)^n\int_0^1\frac{t^{2n}}{1+t^2}\,dt .
$$

La última integral está entre $0$ y $\int_0^1t^{2n}\,dt=\frac1{2n+1}$, que tiende a $0$.

∎

La demostración da de paso la cota de Leibniz: el error de $n$ términos es menor que $1/(2n+1)$. Para $\pi=4\cdot\frac\pi4$ el error se multiplica por 4: con $n=1000$, $4S_{1000}=3{,}14059265\ldots$, con error $0{,}001$. Hay un detalle curioso: los dígitos después del error vuelven a coincidir con los de $\pi=3{,}14159265358979\ldots$; su explicación queda como pregunta para investigar. Como método para calcular $\pi$, la serie de Leibniz es inservible: diez decimales pedirían unos $10^{10}$ términos. La fórmula de Machin del [cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html) los da con una decena de términos.

## Convergencia absoluta implica convergencia

La armónica alternada converge, pero la serie de sus valores absolutos, $\sum1/n$, diverge. La serie $\sum(-1)^{n+1}/n^2$ converge y la de sus valores absolutos también. La diferencia entre las dos situaciones es el tema del resto del capítulo.

**Definición 6.6** (convergencia absoluta). La serie $\sum a_n$ **converge absolutamente** (*absolute convergence*) si converge $\sum|a_n|$.

**Ejemplo 6.7** (absolutas y no absolutas). $\sum\frac{\operatorname{sen}n}{n^2}$ converge absolutamente, porque $\bigl|\frac{\operatorname{sen}n}{n^2}\bigr|\le\frac1{n^2}$ y $\sum1/n^2$ converge (es la serie $p$ con $p=2$, [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html)). La geométrica $\sum(-1/2)^n$ converge absolutamente. Contraejemplo: la armónica alternada no, porque $\sum1/n=\infty$.

Para una serie de términos positivos, converger y converger absolutamente son lo mismo. Para las demás, la convergencia absoluta permite usar todos los criterios del [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html) sobre $|a_n|$, y el teorema siguiente traslada la conclusión a la serie original.

**Teorema 6.8** (absoluta implica convergente). Si $\sum|a_n|$ converge, entonces $\sum a_n$ converge, y $\bigl|\sum a_n\bigr|\le\sum|a_n|$.

La idea: la desigualdad triangular dice que un tramo de la serie es, en valor absoluto, a lo sumo el mismo tramo de $\sum|a_n|$; si los tramos de esta se achican, los de la otra también. Es el criterio de Cauchy para series del [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html).

**Demostración · [Teorema 6.8](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-abs-conv).** Sea $\varepsilon>0$. Como $\sum|a_n|$ converge, cumple el criterio de Cauchy: hay $N$ tal que $\sum_{k=n+1}^{m}|a_k|<\varepsilon$ para todo $m>n\ge N$. Por la desigualdad triangular,

$$
\Bigl|\sum_{k=n+1}^{m}a_k\Bigr|\le\sum_{k=n+1}^{m}|a_k|<\varepsilon ,
$$

así que $\sum a_n$ también cumple el criterio de Cauchy y converge. Esto usa la completitud de $\mathbb R$ (en $\mathbb Q$ el criterio de Cauchy no basta: [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html)). La desigualdad final sale de $|S_n|\le\sum_{k\le n}|a_k|\le\sum_{k}|a_k|$ y de tomar el límite.

∎

**Ejemplo 6.9** (razón y raíz con signos). Para $\sum(-1)^n\frac{n^2}{3^n}$: el criterio de la razón sobre los valores absolutos da $\frac{(n+1)^2}{3n^2}\to\frac13<1$, así que la serie converge absolutamente y, por el [Teorema 6.8](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-abs-conv), converge. Cuando la razón o la raíz de $|a_n|$ dan un límite mayor que 1, los términos no tienden a $0$ y la serie diverge, con signos o sin ellos.

## Convergencia condicional

**Definición 6.10** (convergencia condicional). Una serie **converge condicionalmente** (*conditional convergence*) si converge pero $\sum|a_n|=\infty$.

La armónica alternada y la serie de Leibniz convergen condicionalmente. $\sum\operatorname{sen}n/n$ también, como se verá al final. Contraejemplo: $\sum(-1)^n$ no converge de ninguna forma; $\sum(-1)^n/n^2$ converge, pero de forma absoluta.

*Diagrama: **Tres clases de series.** Las absolutamente convergentes (verde) están dentro de las convergentes (azul), que están dentro de todas las series. La franja azul que no es verde es la de las condicionales: $\ln2$, $\pi/4$ y $\sum\operatorname{sen}n/n$. Afuera, las divergentes.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-diagrama-4))

Para entender una serie condicional conviene separar sus términos positivos de los negativos. Se definen la **parte positiva** y la **parte negativa** (*positive and negative parts*) de $a_n$:

$$
a_n^+=\max(a_n,0),\qquad a_n^-=\max(-a_n,0),
$$

de modo que $a_n=a_n^+-a_n^-$ y $|a_n|=a_n^++a_n^-$, con las dos partes $\ge0$.

**Proposición 6.11** (las dos mitades de una serie condicional). Si $\sum a_n$ converge absolutamente, $\sum a_n^+$ y $\sum a_n^-$ convergen y $\sum a_n=\sum a_n^+-\sum a_n^-$. Si $\sum a_n$ converge condicionalmente, $\sum a_n^+=\sum a_n^-=\infty$.

**Demostración · [Proposición 6.11](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-partes).** Si $\sum|a_n|$ converge, como $0\le a_n^\pm\le|a_n|$, las dos partes convergen por comparación, y la resta es la linealidad del [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html).

Supón ahora que $\sum a_n$ converge y $\sum|a_n|=\infty$. Si $\sum a_n^+$ convergiera, $\sum a_n^-=\sum(a_n^+-a_n)$ también convergería (resta de dos convergentes), y entonces $\sum|a_n|=\sum(a_n^++a_n^-)$ convergería: contradicción. Lo mismo si convergiera $\sum a_n^-$. Como son series de términos $\ge0$, divergen a $+\infty$.

∎

Una serie condicional es entonces la diferencia de dos montañas infinitas, $\infty-\infty$, que se cancela porque los términos se van intercalando en un orden preciso. En la armónica alternada, $1+\tfrac13+\dots+\tfrac1{2k-1}$ y $\tfrac12+\tfrac14+\dots+\tfrac1{2k}$ crecen como $\tfrac12\ln k$ cada una, y su diferencia tiende a $\ln2$. Cambiar ese orden cambia el resultado.

*Diagrama: **Dos sumas infinitas que se cancelan.** Para $k\le200$, la suma de los $k$ primeros positivos de la armónica alternada (azul) y la de los $k$ primeros negativos en valor absoluto (naranja). Las dos crecen sin cota, como $\tfrac12\ln k$; la flecha verde marca su diferencia, que se estabiliza en $\ln2$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-diagrama-5))

## Teorema de Riemann: reordenar una serie condicional para que sume lo que quieras

**Definición 6.12** (reordenamiento). Un **reordenamiento** (*rearrangement*) de $\sum a_n$ es una serie $\sum a_{\sigma(n)}$, donde $\sigma:\mathbb N\to\mathbb N$ es una biyección: cada término aparece exactamente una vez, en otra posición.

**Ejemplo 6.13** (1 + 1/3 − 1/2 + … = (3/2) ln 2). Se toman dos positivos por cada negativo, cada lista en su orden:

$$
1+\frac13-\frac12+\frac15+\frac17-\frac14+\frac19+\frac1{11}-\frac16+\cdots=\frac32\ln2\approx1{,}0397 .
$$

La suma de los $3n$ primeros términos es la de los $2n$ primeros impares menos la de los $n$ primeros pares:

$$
T_{3n}=\sum_{k=1}^{2n}\frac{1}{2k-1}-\sum_{k=1}^{n}\frac1{2k}=\Bigl(H_{4n}-\tfrac12H_{2n}\Bigr)-\tfrac12H_n ,
$$

porque los impares hasta $4n-1$ son todos los números hasta $4n$ menos los pares, $\tfrac12H_{2n}$. Reagrupando,

$$
T_{3n}=(H_{4n}-H_{2n})+\tfrac12(H_{2n}-H_n)\longrightarrow\ln2+\tfrac12\ln2 ,
$$

por la demostración de la [Proposición 6.4](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-ln2), que probó $H_{2m}-H_m\to\ln2$. Como $T_{3n+1}$ y $T_{3n+2}$ difieren de $T_{3n}$ en uno o dos términos que tienden a $0$, toda la sucesión $T_m$ tiende a $\frac32\ln2=1{,}039720\ldots$

*Diagrama: **Los mismos términos, otra suma.** Las sumas parciales de la armónica alternada en su orden (azul) oscilan alrededor de $\ln2$; las del reordenamiento con dos positivos por negativo (naranja) suben hacia $\frac32\ln2$. Ningún término se agregó ni se quitó.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-diagrama-6))

Riemann probó en 1854 (se publicó en 1867) que esto no es una rareza de esta serie, sino lo que pasa con toda serie condicional.

**Teorema 6.14** (teorema de reordenamiento de Riemann). Si $\sum a_n$ converge condicionalmente y $L$ es cualquier número real, existe un reordenamiento de $\sum a_n$ que converge a $L$. También existen reordenamientos que divergen a $+\infty$ y a $-\infty$.

La idea es un algoritmo voraz: sumar positivos hasta pasar $L$, después negativos hasta quedar debajo, después positivos otra vez, y así para siempre. Nunca se atasca, porque cada mitad suma $\infty$ ([Proposición 6.11](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-partes)), y cada vez se pasa menos, porque los términos tienden a $0$.

**Demostración · [Teorema 6.14](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-riemann).** Los términos nulos no cambian ninguna suma; se intercalan al final de cualquier tramo y se ignoran en lo que sigue. Sean $p_1,p_2,\dots$ los términos positivos de la serie, en su orden, y $q_1,q_2,\dots$ los valores absolutos de los negativos, en su orden. Por la [Proposición 6.11](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-partes), $\sum p_i=\sum q_j=\infty$, y como $a_n\to0$, también $p_i\to0$ y $q_j\to0$.

*Construcción.* Se escribe la serie nueva así: se toman positivos $p_1,p_2,\dots$ hasta el primer momento en que la suma supera $L$; luego negativos $-q_1,-q_2,\dots$ hasta el primer momento en que la suma queda $\le L$; luego los positivos siguientes hasta superar $L$, y así. Cada tramo termina en un número finito de pasos, porque lo que queda de $\sum p_i$ o de $\sum q_j$ sigue siendo $\infty$. Cada tramo usa al menos un término nuevo, así que todos los $p_i$ y todos los $q_j$ se usan, cada uno una vez: es un reordenamiento.

*Convergencia.* Sea $T_m$ la suma de los $m$ primeros términos. Al terminar un tramo de positivos, cuyo último término fue $p$, la suma acaba de superar $L$ y antes de ese término no lo superaba: $L<T_m\le L+p$. Del mismo modo, al terminar un tramo de negativos que acabó en $-q$, $L-q<T_m\le L$. Durante un tramo de negativos, la suma baja desde un valor $\le L+p$ (el final del tramo anterior) y se mantiene $>L$ hasta el último paso; durante uno de positivos, sube desde un valor $>L-q$ y se mantiene $\le L$ hasta el último paso. Entonces, si en la posición $m$ se está en el tramo $r$, $|T_m-L|$ es a lo sumo el último término del tramo $r-1$ o el del tramo $r$. Como los tramos usan términos cada vez más lejanos de las listas $(p_i)$ y $(q_j)$, que tienden a $0$, $|T_m-L|\to0$.

*Divergencia.* Para $+\infty$, se cambia el objetivo en cada vuelta: se suman positivos hasta superar $1$, luego un solo negativo, luego positivos hasta superar $2$, un negativo, y así; las sumas superan cualquier $k$ y cada negativo baja a lo sumo $q_j\to0$. Para $-\infty$ es simétrico.

∎

*Diagrama: **El algoritmo de Riemann.** Con la serie condicional y el objetivo $L$: se separan positivos y negativos, cada lista en su orden, y en cada paso se pregunta si la suma es $\le L$. Si sí, entra el siguiente positivo; si no, el siguiente negativo. A la derecha, las tres razones por las que funciona.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-diagrama-7))

> **Laboratorio interactivo: El reordenamiento de Riemann: elige un número objetivo y mira cómo se reordena la armónica alternada para alcanzarlo**
>
> Mueve el objetivo $L$ (de $-1{,}5$ a $3$) y los términos escritos, o usa los botones para $L=\ln2$, $L=\frac32\ln2$ y $L=0$. Cada punto es una suma parcial: azul si entró un positivo, naranja si entró un negativo. La lectura muestra los primeros términos de la serie reordenada, cuántos positivos y negativos usó y cuántas veces cruzó el objetivo. Con «Animar», la serie se escribe término a término.
>
> Mueve L y mira cómo cambia el orden: para un L grande, el algoritmo gasta muchos positivos antes de cada negativo; para un L negativo, al revés.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-lab-1

### Práctica (en la terminal): El reordenamiento de Riemann en Python

Vas a programar el algoritmo de Riemann para que la armónica alternada sume $1{,}5$ y a mirar cuántos positivos y negativos usa en cada vuelta. Trabaja en la carpeta `sucesiones` del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), con el entorno activado:

```
# Windows
cd $HOME\sucesiones
.venv\Scripts\activate

# macOS y Linux
cd ~/sucesiones
source .venv/bin/activate
```

1. Guarda este programa como `riemann.py` dentro de `sucesiones`.

```
"""Reordenamiento de Riemann: la armónica alternada 1 - 1/2 + 1/3 - ... reordenada para que sume 1,5.

Uso: python riemann.py
"""
import math

objetivo = 1.5
total = 1_000_000          # cuántos términos escribir en total
siguiente_impar = 1        # positivos: 1, 1/3, 1/5, ...
siguiente_par = 2          # negativos: -1/2, -1/4, ...
suma = 0.0
tramos = []                # (positivos, negativos) de cada vuelta
pos = neg = 0

for k in range(1, total + 1):
    if suma <= objetivo:
        if neg:                          # empieza una vuelta nueva
            tramos.append((pos, neg))
            pos = neg = 0
        suma += 1 / siguiente_impar
        siguiente_impar += 2
        pos += 1
    else:
        suma -= 1 / siguiente_par
        siguiente_par += 2
        neg += 1
    if k in (10, 100, 1000, 10_000, 100_000, 1_000_000):
        print(f"{k:>9} términos: suma = {suma:.8f}   error = {suma - objetivo:+.2e}")

print("\nprimeras vueltas (positivos, negativos):", tramos[:10])
usados_pos = (siguiente_impar - 1) // 2
usados_neg = (siguiente_par - 2) // 2
print(f"positivos usados: {usados_pos}   negativos usados: {usados_neg}   "
      f"razón: {usados_pos / usados_neg:.4f}")
print(f"e^(2(1,5 - ln 2)) = {math.exp(2 * (objetivo - math.log(2))):.4f}")
```

2. Córrelo:

```
# Windows
python riemann.py

# macOS y Linux
python3 riemann.py
```

En esta máquina, la salida fue:

```
       10 términos: suma = 1.27180042   error = -2.28e-01
      100 términos: suma = 1.47140208   error = -2.86e-02
     1000 términos: suma = 1.49876551   error = -1.23e-03
    10000 términos: suma = 1.49975842   error = -2.42e-04
   100000 términos: suma = 1.50000217   error = +2.17e-06
  1000000 términos: suma = 1.49999766   error = -2.34e-06

primeras vueltas (positivos, negativos): [(3, 1), (5, 1), (5, 1), (5, 1), (5, 1), (5, 1), (5, 1), (5, 1), (5, 1), (5, 1)]
positivos usados: 833925   negativos usados: 166075   razón: 5.0214
e^(2(1,5 - ln 2)) = 5.0214
```

**Qué observar:** después de la primera vuelta, que toma tres positivos ($1+\tfrac13+\tfrac15=1{,}533$) antes del primer negativo, casi todas las vueltas toman cinco positivos y un negativo; de vez en cuando, seis. La llegada es lenta: con un millón de términos el error todavía es de $2\cdot10^{-6}$, y no baja de forma pareja (con cien mil términos fue menor que con un millón), porque la suma oscila alrededor de $1{,}5$. La razón entre positivos y negativos usados se acerca a $e^{2(1{,}5-\ln2)}\approx5{,}02$: es la fórmula que prueba un ejercicio del capítulo. Si en tu terminal las tildes salen mal, es la codificación de la consola, no el programa.

## Las absolutamente convergentes se reordenan sin cambiar su suma

El teorema de Riemann tiene una contracara: si la serie converge absolutamente, ningún reordenamiento la mueve. Las absolutamente convergentes son, en este sentido, las que se portan como sumas finitas.

**Teorema 6.15** (reordenar una serie absolutamente convergente). Si $\sum a_n$ converge absolutamente a $S$, todo reordenamiento $\sum a_{\sigma(n)}$ converge absolutamente y su suma es $S$.

La idea: casi toda la suma está en los primeros $N$ términos, y la cola pesa menos que $\varepsilon$ aun en valor absoluto. Un reordenamiento, a partir de cierto punto, ya incluyó esos $N$ términos; lo que lo separa de $S$ son términos de la cola, que pesan poco en cualquier orden.

**Demostración · [Teorema 6.15](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-reord-abs).** Sea $T_m=\sum_{k=1}^ma_{\sigma(k)}$. Dado $\varepsilon>0$, hay $N$ tal que $\sum_{k>N}|a_k|<\varepsilon$; en particular, $|S-S_N|<\varepsilon$. Como $\sigma$ es biyectiva, los índices $1,\dots,N$ aparecen entre $\sigma(1),\dots,\sigma(M)$ para algún $M$ (el mayor de $\sigma^{-1}(1),\dots,\sigma^{-1}(N)$). Para $m\ge M$, en $T_m-S_N$ se cancelan los términos $a_1,\dots,a_N$ y quedan solo términos $a_k$ con $k>N$, distintos entre sí. Entonces

$$
|T_m-S|\le|T_m-S_N|+|S_N-S|\le\sum_{k>N}|a_k|+\varepsilon<2\varepsilon .
$$

Así, $T_m\to S$. La convergencia absoluta del reordenamiento sale de aplicar lo mismo a $\sum|a_n|$, que es de términos positivos: sus sumas parciales reordenadas están acotadas por $\sum|a_n|$.

∎

**Ejemplo 6.16** (Σ (−1)ⁿ⁺¹/n² no se mueve). $1-\tfrac14+\tfrac19-\tfrac1{16}+\cdots=\frac{\pi^2}{12}=0{,}822467\ldots$ (la mitad de $\sum1/n^2=\pi^2/6$, que da el [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html), porque $\sum(-1)^{n+1}/n^2=\sum1/n^2-2\sum1/(2n)^2$). Con dos positivos por negativo, $1+\tfrac19-\tfrac14+\tfrac1{25}+\tfrac1{49}-\tfrac1{16}+\cdots$ da otra vez $\pi^2/12$: la serie converge absolutamente.

> **Laboratorio interactivo: Reordena a mano Σ (−1)ⁿ/n² arrastrando términos y mira que la suma no se mueve, al contrario que en la armónica alternada**
>
> Arma un patrón de signos con los botones o elige uno listo; toca un signo del patrón para cambiarlo. El patrón se repite para siempre, tomando cada vez el siguiente positivo o negativo no usado, y se aplica a la vez a $\sum(-1)^{n+1}/n^2$ (verde) y a la armónica alternada (naranja). Mira qué curva se mueve y cuál se queda en su lugar.
>
> El patrón se repite para siempre: cada «+» toma el siguiente positivo no usado y cada «−» el siguiente negativo, así que todos los términos aparecen una vez. Toca un signo del patrón para cambiarlo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-lab-4

En este laboratorio el reordenamiento se arma con clics sobre un patrón de signos en lugar de arrastrar términos sueltos. La razón es matemática, no técnica: mover un número finito de términos nunca cambia la suma de una serie convergente (después de la última posición tocada, las sumas parciales coinciden). Para cambiarla hay que reordenar infinitos términos, y un patrón que se repite lo hace.

> **En la práctica.** **En la computadora, ni siquiera las sumas finitas conmutan.** La aritmética de punto flotante del estándar **IEEE 754** (*IEEE Standard for Floating-Point Arithmetic*) redondea cada suma, y el redondeo depende del orden. En precisión simple (`float32`, unos siete dígitos), sumar $\sum_{n=1}^{10^6}1/n^2$ de $n=1$ hacia adelante da $1{,}6447253$; sumarla de atrás hacia adelante da $1{,}644933$, que coincide con el valor verdadero, $1{,}6449330668\ldots$, en siete cifras. Hacia adelante, cuando la suma ya vale $1{,}6$, los términos de $10^{-8}$ se pierden enteros en el redondeo; hacia atrás, los pequeños se acumulan primero. Por eso existen la **suma compensada de Kahan** (*Kahan summation*), que lleva aparte el error de cada redondeo, y `math.fsum` de Python, que devuelve la suma correctamente redondeada. `numpy.sum` usa suma por pares (*pairwise summation*), un término medio entre velocidad y exactitud. El teorema de esta sección dice que en los reales el orden no importa; la computadora agrega su propio error, que depende del orden.

## Producto de Cauchy de series y el teorema de Mertens

Para multiplicar dos sumas finitas se multiplica cada término de una por cada término de la otra. Con dos series aparece una tabla infinita de productos $a_ib_j$, y hay que decidir en qué orden sumarla. El orden natural, pensando en polinomios, agrupa por $i+j$: así se multiplican $\sum a_nx^n$ y $\sum b_nx^n$, porque $x^ix^j=x^{i+j}$. En esta sección los índices empiezan en $n=0$.

**Definición 6.17** (producto de Cauchy). El **producto de Cauchy** (*Cauchy product*) de $\sum_{n\ge0}a_n$ y $\sum_{n\ge0}b_n$ es la serie $\sum_{n\ge0}c_n$ con

$$
c_n=\sum_{k=0}^{n}a_kb_{n-k}=a_0b_n+a_1b_{n-1}+\dots+a_nb_0 .
$$

*Diagrama: **La tabla del producto.** Cada casilla es $a_ib_j$; las diagonales $i+j=n$, en colores, suman los términos $c_n$. A la derecha, el teorema de Mertens y el contraejemplo cuando ninguna serie es absoluta.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-diagrama-8))

**Ejemplo 6.18** (el cuadrado de la geométrica). Con $a_n=b_n=x^n$ y $|x|<1$: $c_n=\sum_{k=0}^nx^kx^{n-k}=(n+1)x^n$. Si el producto se porta bien, $\sum_{n\ge0}(n+1)x^n=\frac{1}{(1-x)^2}$. Con $x=\tfrac12$: $1+1+\tfrac34+\tfrac12+\tfrac5{16}+\cdots=4$.

**Teorema 6.19** (teorema de Mertens). Si $\sum a_n$ converge absolutamente a $A$ y $\sum b_n$ converge a $B$, su producto de Cauchy converge a $AB$.

Mertens publicó este teorema en 1875; Cauchy ya había probado el caso con las dos series absolutamente convergentes. La idea: la suma parcial $C_N$ es $\sum a_n$ por la suma parcial de $b$ que le toca; si se reemplaza cada suma parcial de $b$ por $B$, el error es un promedio ponderado de los restos de $\sum b_n$, y los pesos $|a_n|$ suman algo finito.

**Demostración · [Teorema 6.19](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-mertens).** Sean $A_N=\sum_{n\le N}a_n$, $B_N=\sum_{n\le N}b_n$ y $\beta_N=B_N-B\to0$. Agrupando por el índice de $a$,

$$
C_N=\sum_{n=0}^{N}c_n=\sum_{n=0}^{N}a_nB_{N-n}=A_NB+\sum_{n=0}^{N}a_n\beta_{N-n} .
$$

Como $A_NB\to AB$, basta ver que $\gamma_N=\sum_{n=0}^Na_n\beta_{N-n}\to0$. Sea $\alpha=\sum|a_n|<\infty$ y $M=\sup_m|\beta_m|$, finito porque $(\beta_m)$ converge. Dado $\varepsilon>0$, hay $K$ con $|\beta_m|<\varepsilon$ para $m\ge K$. Para $N\ge K$, se parte la suma según $N-n\ge K$ o no:

$$
|\gamma_N|\le\sum_{n=0}^{N-K}|a_n|\,|\beta_{N-n}|+\sum_{n=N-K+1}^{N}|a_n|\,|\beta_{N-n}|\le\varepsilon\alpha+M\sum_{n=N-K+1}^{N}|a_n| .
$$

El último factor es una suma de $K$ términos de la cola de $\sum|a_n|$ y tiende a $0$ cuando $N\to\infty$ (con $K$ fijo). Entonces $\limsup|\gamma_N|\le\varepsilon\alpha$ para todo $\varepsilon$, y $\gamma_N\to0$.

∎

**Ejemplo 6.20** (sin convergencia absoluta, el producto puede divergir). Sea $a_n=b_n=\frac{(-1)^n}{\sqrt{n+1}}$. La serie converge por Leibniz (a $0{,}604899\ldots$), pero no absolutamente. El producto tiene

$$
c_n=(-1)^n\sum_{k=0}^{n}\frac{1}{\sqrt{(k+1)(n-k+1)}} .
$$

Por la desigualdad entre la media geométrica y la aritmética, $\sqrt{(k+1)(n-k+1)}\le\frac{n+2}{2}$, así que cada uno de los $n+1$ sumandos es al menos $\frac{2}{n+2}$ y $|c_n|\ge\frac{2(n+1)}{n+2}\to2$. Los términos $c_n$ no tienden a $0$: el producto diverge. Con $n=100$, $c_{100}=2{,}85$.

> **Laboratorio interactivo: Producto de Cauchy: multiplica dos series en una tabla y mira sumarse las diagonales para formar los términos del producto**
>
> Elige un par de series. La tabla muestra los productos $a_ib_j$ y resalta la diagonal $i+j=n$ que eliges con el deslizador; la lectura escribe $c_n$ como la suma de esa diagonal. Abajo, las sumas parciales del producto (azul) contra $A\cdot B$ (verde). Compara los pares con alguna serie absoluta con el último, donde ninguna lo es.
>
> Cada casilla de la tabla es aᵢ·bⱼ. Los términos de la diagonal i + j = n suman cₙ, el término n del producto.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-lab-5

El producto de Cauchy reaparece en el [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html), donde multiplica series de potencias dentro de su radio, y en el [cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html), donde da $e^ae^b=e^{a+b}$ directamente de las series. Un resultado de Abel completa el cuadro: si las tres series $\sum a_n$, $\sum b_n$ y $\sum c_n$ convergen, entonces $\sum c_n=AB$, aunque ninguna sea absoluta; su demostración usa el teorema de Abel para series de potencias.

## Criterios de Dirichlet y de Abel

El criterio de Leibniz no alcanza para $\sum\frac{\operatorname{sen}n}{n}$: los signos de $\operatorname{sen}n$ no alternan con regularidad. Lo que sí tiene $\operatorname{sen}n$ es que sus sumas no se escapan: suben y bajan dentro de una franja. Los criterios de Dirichlet y de Abel convierten esa observación en convergencia. La herramienta es la versión discreta de la integración por partes.

**Lema 6.21** (suma por partes de Abel). Sean $(a_k)$ y $(b_k)$ dos sucesiones y $A_k=a_1+\dots+a_k$ (con $A_0=0$). Entonces

$$
\sum_{k=1}^{n}a_kb_k=A_nb_n+\sum_{k=1}^{n-1}A_k(b_k-b_{k+1}) .\tag{6.3}
$$

**Demostración · [Lema 6.21](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-suma-partes).** Con $a_k=A_k-A_{k-1}$:

$$
\sum_{k=1}^{n}a_kb_k=\sum_{k=1}^{n}A_kb_k-\sum_{k=1}^{n}A_{k-1}b_k=\sum_{k=1}^{n}A_kb_k-\sum_{k=1}^{n-1}A_kb_{k+1},
$$

usando $A_0=0$ y corriendo el índice en la segunda suma. Separando el término $k=n$ de la primera suma queda la fórmula.

∎

Es la **suma por partes** (*summation by parts*), que Abel usó en 1826: $a_k$ hace el papel de $u'$, $A_k$ el de $u$, y $b_k-b_{k+1}$ el de $-v'$ en $\int u'v=uv-\int uv'$.

**Teorema 6.22** (criterio de Dirichlet). Si las sumas parciales $A_n=a_1+\dots+a_n$ están acotadas, $|A_n|\le M$, y $(b_n)$ es decreciente con $b_n\to0$, entonces $\sum a_nb_n$ converge.

**Demostración · [Teorema 6.22](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-dirichlet).** En la fórmula [(6.3)](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#eq:s06-partes), el primer término cumple $|A_nb_n|\le Mb_n\to0$. En el segundo, $b_k-b_{k+1}\ge0$ y

$$
\sum_{k=1}^{n-1}|A_k(b_k-b_{k+1})|\le M\sum_{k=1}^{n-1}(b_k-b_{k+1})=M(b_1-b_n)\le Mb_1 ,
$$

una suma telescópica ([cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html)). La serie $\sum A_k(b_k-b_{k+1})$ converge absolutamente y, por el [Teorema 6.8](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-abs-conv), converge. Entonces las sumas parciales de $\sum a_kb_k$ tienen límite.

∎

Con $a_n=(-1)^{n+1}$, las sumas parciales valen $1,0,1,0,\dots$, acotadas por $M=1$, y Dirichlet se convierte en el criterio de Leibniz (salvo la cota del error, que da la demostración de la primera sección).

**Ejemplo 6.23** (Σ sen n / n converge). Por la fórmula de producto a suma, $2\operatorname{sen}\tfrac12\operatorname{sen}k=\cos\bigl(k-\tfrac12\bigr)-\cos\bigl(k+\tfrac12\bigr)$. Sumando de $k=1$ a $n$, la suma es telescópica:

$$
\sum_{k=1}^{n}\operatorname{sen}k=\frac{\cos\tfrac12-\cos\bigl(n+\tfrac12\bigr)}{2\operatorname{sen}\tfrac12},\qquad\text{así que}\qquad\Bigl|\sum_{k=1}^{n}\operatorname{sen}k\Bigr|\le\frac{1}{\operatorname{sen}\tfrac12}\approx2{,}086 .
$$

Con $b_n=1/n$, el criterio de Dirichlet dice que $\sum\frac{\operatorname{sen}n}{n}$ converge. Su suma es $\frac{\pi-1}{2}=1{,}0708\ldots$; ese valor sale de la serie de Fourier de una función diente de sierra, que es de [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html). El mismo argumento, con $\operatorname{sen}\tfrac x2$ en lugar de $\operatorname{sen}\tfrac12$, prueba que $\sum\frac{\cos nx}{n}$ y $\sum\frac{\operatorname{sen}nx}{n}$ convergen para todo $x$ que no sea múltiplo de $2\pi$.

*Diagrama: **Dirichlet con $\operatorname{sen}n$.** A la izquierda, las sumas $\operatorname{sen}1+\dots+\operatorname{sen}n$: no convergen, pero no salen de la franja verde, entre $-0{,}13$ y $1{,}96$. A la derecha, las sumas parciales de $\sum\operatorname{sen}k/k$, que oscilan cada vez menos alrededor de $(\pi-1)/2=1{,}0708$ (naranja).* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-diagrama-9))

**Teorema 6.24** (criterio de Abel). Si $\sum a_n$ converge y $(b_n)$ es monótona y acotada, entonces $\sum a_nb_n$ converge.

**Demostración · [Teorema 6.24](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-abel).** Una sucesión monótona y acotada converge ([cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html)): $b_n\to b$. Supón $(b_n)$ creciente (el caso decreciente es igual con $b_n-b$). Entonces $c_n=b-b_n$ es decreciente y tiende a $0$, y las sumas parciales de $\sum a_n$ están acotadas porque la serie converge. Por Dirichlet, $\sum a_nc_n$ converge. Como $a_nb_n=b\,a_n-a_nc_n$, la serie $\sum a_nb_n$ es la resta de dos convergentes.

∎

**Ejemplo 6.25** (un factor que crece hacia e). $\sum\frac{(-1)^{n+1}}{n}\bigl(1+\tfrac1n\bigr)^n$ converge por Abel: la armónica alternada converge y $(1+1/n)^n$ es creciente y acotada por $3$ ([cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html)). Leibniz no se aplica directamente, porque los valores absolutos $\frac1n(1+\frac1n)^n$ no son obviamente decrecientes.

Este criterio de Abel es para series numéricas. El **teorema de Abel** del [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) es otro resultado del mismo autor, sobre series de potencias: si $\sum a_n$ converge, entonces $\sum a_nx^n\to\sum a_n$ cuando $x\to1^-$. Usa la misma suma por partes, y es lo que permite escribir $\ln2$ como el valor en $x=1$ de la serie de $\ln(1+x)$.

*Diagrama: **Qué pide cada criterio.** Leibniz, Dirichlet, Abel y Mertens, con sus hipótesis, su conclusión y un ejemplo. Leibniz es un caso de Dirichlet; Abel se deduce de Dirichlet; Mertens necesita que al menos una serie sea absoluta.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#06-diagrama-10))

## Ejercicios

**Ejercicio 6.1** ★☆☆. Decide si cada serie converge absolutamente, condicionalmente o diverge: (a) $\sum\frac{(-1)^n}{\sqrt n}$; (b) $\sum\frac{(-1)^n}{n^{3/2}}$; (c) $\sum(-1)^n\frac{n}{n+1}$.

**Pista.** Mira primero $\sum|a_n|$ con la serie $p$ del [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html) y después, si hace falta, Leibniz o la condición necesaria.

**Solución.** (a) Condicional: $\sum1/\sqrt n$ diverge ($p=\tfrac12$), y $1/\sqrt n$ decrece a $0$, así que converge por Leibniz. (b) Absoluta: $p=\tfrac32>1$. (c) Diverge: $\frac{n}{n+1}\to1$, así que el término general no tiende a $0$.

**Ejercicio 6.2** ★☆☆. ¿Cuántos términos de $\sum_{n\ge1}\frac{(-1)^{n+1}}{n^2}$ garantizan un error menor que $10^{-4}$? ¿La suma parcial queda por encima o por debajo de $\pi^2/12$ si sumas un número impar de términos?

**Pista.** Usa la fórmula [(6.1)](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#eq:s06-cota): el error es menor que el primer término omitido, $1/(n+1)^2$.

**Solución.** $1/(n+1)^2<10^{-4}$ si $n+1>100$, es decir $n\ge100$. Con $n$ impar el último término sumado es positivo y el primero omitido es negativo: la suma parcial queda por encima de $\pi^2/12$.

**Ejercicio 6.3** ★☆☆. Muestra que $\sum\frac{\cos n}{n^2}$ converge absolutamente y que $\sum\frac{(-1)^n n}{2^n}$ también.

**Pista.** Para la primera, compara con $1/n^2$; para la segunda, usa la razón sobre los valores absolutos.

**Solución.** $\bigl|\frac{\cos n}{n^2}\bigr|\le\frac1{n^2}$ y $\sum1/n^2$ converge. Para la segunda, $\frac{(n+1)/2^{n+1}}{n/2^n}=\frac{n+1}{2n}\to\frac12<1$.

**Ejercicio 6.4** ★★☆. Calcula los cuatro primeros términos del producto de Cauchy de $\sum_{n\ge0}\frac{1}{2^n}$ consigo misma y de $\sum_{n\ge0}\frac{(-1)^n}{2^n}$ por $\sum_{n\ge0}\frac1{2^n}$, y comprueba con Mertens que suman $4$ y $\tfrac43$.

**Pista.** En el primero, $c_n=(n+1)/2^n$. En el segundo, $c_n=\frac1{2^n}\sum_{k=0}^n(-1)^k$.

**Solución.** Primero: $1,1,\tfrac34,\tfrac12$; como las dos series son absolutas, $\sum c_n=2\cdot2=4$. Segundo: $c_n=1/2^n$ si $n$ es par y $0$ si es impar, es decir $1,0,\tfrac14,0$; la suma es $\sum_m\frac1{4^m}=\frac43=\frac23\cdot2$.

**Ejercicio 6.5** ★★☆. Prueba que $\sum\frac{|\operatorname{sen}n|}{n}$ diverge. Concluye que $\sum\frac{\operatorname{sen}n}{n}$ converge condicionalmente.

**Pista.** $|\operatorname{sen}n|\ge\operatorname{sen}^2n=\frac{1-\cos2n}{2}$, y $\sum\frac{\cos2n}{n}$ converge por Dirichlet.

**Solución.** $\frac{|\operatorname{sen}n|}{n}\ge\frac{1}{2n}-\frac{\cos2n}{2n}$. Si $\sum\frac{|\operatorname{sen}n|}{n}$ convergiera, $\sum\frac{1}{2n}$ sería la suma de dos series convergentes (la primera más la de $\frac{\cos2n}{2n}$, que converge por Dirichlet con $x=2$), y diverge. Como $\sum\frac{\operatorname{sen}n}{n}$ converge por el [Ejemplo 6.23](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html#s06-ej-sen), la convergencia es condicional.

**Ejercicio 6.6** ★★☆. Encuentra, con el algoritmo de Riemann a mano, los primeros diez términos del reordenamiento de la armónica alternada que suma $0$.

**Pista.** Empiezas con $1>0$: entonces van negativos hasta quedar $\le0$.

**Solución.** $1-\tfrac12-\tfrac14-\tfrac16$ (la suma pasa por $0{,}5$, $0{,}25$ y $0{,}083$; todavía es $>0$) $-\tfrac18$ (queda $-0{,}042$) $+\tfrac13$ ($0{,}292$) $-\tfrac1{10}-\tfrac1{12}-\tfrac1{14}$ ($0{,}037$) $-\tfrac1{16}$ ($-0{,}026$). Los diez términos: $1,-\tfrac12,-\tfrac14,-\tfrac16,-\tfrac18,\tfrac13,-\tfrac1{10},-\tfrac1{12},-\tfrac1{14},-\tfrac1{16}$.

**Ejercicio 6.7** ★★☆. Prueba que si $\sum a_n$ converge absolutamente, también converge $\sum a_n^2$. Muestra con un ejemplo que, si la convergencia es solo condicional, $\sum a_n^2$ puede divergir.

**Pista.** Si $\sum|a_n|$ converge, $|a_n|\to0$ y desde algún $n$ vale $|a_n|\le1$. Para el ejemplo, piensa en $(-1)^n/\sqrt n$.

**Solución.** Desde cierto $N$, $|a_n|\le1$ y $a_n^2\le|a_n|$: converge por comparación. Con $a_n=(-1)^n/\sqrt n$, la serie converge por Leibniz, pero $\sum a_n^2=\sum1/n$ diverge.

**Ejercicio 6.8** ★★★. Se reordena la armónica alternada tomando $p$ positivos seguidos de $q$ negativos, cada lista en su orden. Prueba que la suma es $\ln2+\tfrac12\ln\frac pq$. Usa que $H_m-\ln m\to\gamma$, la constante de Euler-Mascheroni del [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html).

**Pista.** Después de $n$ vueltas se usaron $pn$ impares y $qn$ pares: $T=\bigl(H_{2pn}-\tfrac12H_{pn}\bigr)-\tfrac12H_{qn}$. Escribe cada $H_m$ como $\ln m+\gamma+o(1)$.

**Solución.** $T_{(p+q)n}=H_{2pn}-\tfrac12H_{pn}-\tfrac12H_{qn}=\ln(2pn)-\tfrac12\ln(pn)-\tfrac12\ln(qn)+\bigl(1-\tfrac12-\tfrac12\bigr)\gamma+o(1)=\ln2+\tfrac12\ln\frac pq+o(1)$. Las sumas parciales intermedias difieren en a lo sumo $p+q$ términos que tienden a $0$. Con $p=2$, $q=1$ sale $\frac32\ln2$; con $p=q$, $\ln2$. Para que la suma sea $1{,}5$ hace falta $\frac pq=e^{2(1{,}5-\ln2)}\approx5{,}02$, la razón que mide la práctica.

**Ejercicio 6.9** ★★★. Sea $\sum a_n$ condicionalmente convergente. Prueba que existe un reordenamiento cuyas sumas parciales tienen $\liminf$ igual a $-1$ y $\limsup$ igual a $2$.

**Pista.** Modifica el algoritmo de Riemann: positivos hasta superar $2$, negativos hasta bajar de $-1$, y repite. Los $\limsup$ y $\liminf$ están en el [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html).

**Solución.** Con el algoritmo de la pista, cada tramo termina en finitos pasos porque $\sum p_i=\sum q_j=\infty$. Al terminar un tramo de positivos, $2<T_m\le2+p$; al terminar uno de negativos, $-1-q<T_m\le-1$, con $p,q\to0$. Entre esos momentos, las sumas están entre $-1-q$ y $2+p$. Entonces $\limsup T_m=2$ (hay infinitos $T_m$ en $(2,2+p]$ y ninguno se pasa más) y $\liminf T_m=-1$.

## Con la IA

### Prompt para la IA: Revisar mi demostración de Riemann

```
Voy a escribir con mis palabras la demostración del teorema de reordenamiento de Riemann. No la escribas tú: revisa si justifico que cada tramo del algoritmo termina, que todos los términos se usan exactamente una vez y que la distancia al objetivo tiende a cero. Señala el paso más débil y hazme una pregunta para arreglarlo.
```

### Prompt para la IA: Clasificar series con signos

```
Dame ocho series con signos, mezcladas: absolutamente convergentes, condicionales y divergentes, algunas que piden Leibniz, otras Dirichlet o Abel. Para cada una pídeme la clasificación y el criterio antes de mostrarme la respuesta, y corrígeme si uso un criterio cuyas hipótesis no se cumplen.
```

## La idea clave

Solo las series absolutamente convergentes se comportan como sumas finitas: el orden no importa. Una serie con signos converge absolutamente si converge la de sus valores absolutos, y entonces converge, se reordena sin cambiar su suma y se multiplica término a término (Mertens). Si converge pero no absolutamente, sus positivos y sus negativos suman infinito cada uno, y el teorema de Riemann la reordena para que sume cualquier número. Para estas series condicionales están los criterios de Leibniz, que da $\ln2=1-\frac12+\frac13-\cdots$ y $\pi/4=1-\frac13+\frac15-\cdots$ con un error menor que el primer término omitido, y los de Dirichlet y Abel, que se apoyan en la suma por partes.

## Pruébate

### Pruébate

- **¿Qué dos hipótesis pide el criterio de Leibniz sobre $a_n$?**
  Respuesta: Que $a_n$ sea decreciente y que tienda a $0$.
- **Si sumas los $n$ primeros términos de una serie alternada que cumple Leibniz, ¿cuánto te equivocas como máximo?**
  Respuesta: A lo sumo el primer término omitido, $a_{n+1}$, y el error tiene su signo.
- **¿Cuántos términos de la armónica alternada garantiza la cota para tres decimales de $\ln2$?**
  Respuesta: 2 000 (en la realidad bastan unos 1 000).
- **¿Toda serie convergente converge absolutamente?**
  Respuesta: No: la armónica alternada converge y $\sum1/n$ diverge.
- **¿Qué pasa con las sumas de los positivos y de los negativos de una serie condicional?**
  Respuesta: Divergen las dos a $+\infty$.
- **¿Qué suma $1+\frac13-\frac12+\frac15+\frac17-\frac14+\cdots$?**
  Respuesta: $\frac32\ln2\approx1{,}0397$.
- **¿Qué pide el teorema de Mertens para que el producto de Cauchy sume $AB$?**
  Respuesta: Que al menos una de las dos series converja absolutamente y la otra converja.
- **¿Por qué converge $\sum\operatorname{sen}n/n$?**
  Respuesta: Por Dirichlet: las sumas de $\operatorname{sen}n$ están acotadas y $1/n$ decrece a $0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué los dígitos de $4\sum_{k<N}\frac{(-1)^k}{2k+1}$ con $N=500\,000$ coinciden con los de $\pi$ salvo en unos pocos lugares aislados, y qué tienen que ver los números de Euler?
   Pista: busca «Leibniz series pi Euler numbers digits Borwein».
2. ¿Qué dice el teorema de Lévy-Steinitz sobre los reordenamientos de series de vectores en el plano, y por qué allí el conjunto de sumas posibles puede ser una recta?
   Pista: busca «Lévy–Steinitz theorem rearrangement vectors».
3. ¿Qué es la suma de Cesàro y qué valor le asigna a la serie $1-1+1-1+\cdots$, que no converge?
   Pista: busca «Cesàro summation Grandi series».
4. ¿Qué es una serie incondicionalmente convergente en un espacio de Banach y por qué el teorema de Dvoretzky-Rogers dice que en dimensión infinita no equivale a absolutamente convergente?
   Pista: busca «unconditional convergence Dvoretzky–Rogers theorem».
5. ¿Cómo funciona el algoritmo de Cohen, Rodriguez Villegas y Zagier para acelerar series alternadas, y cuántos decimales gana por término?
   Pista: busca «Cohen Villegas Zagier convergence acceleration alternating series».

## Para saber más

### Para saber más

- [Alternating series test](https://en.wikipedia.org/wiki/Alternating_series_test) · el criterio de Leibniz, su demostración y la cota del error, en inglés
- [Riemann series theorem](https://en.wikipedia.org/wiki/Riemann_series_theorem) · el teorema de reordenamiento con ejemplos y su historia, en inglés
- [Cauchy product](https://en.wikipedia.org/wiki/Cauchy_product) · el producto de Cauchy, el teorema de Mertens y el contraejemplo, en inglés
- [Dirichlet's test](https://en.wikipedia.org/wiki/Dirichlet%27s_test) · el criterio de Dirichlet con la suma por partes, en inglés
- [Alternating Series and Absolute Convergence (OpenStax Calculus 2)](https://openstax.org/books/calculus-volume-2/pages/5-5-alternating-series) · series alternadas, convergencia absoluta y condicional, con ejercicios, en inglés
- [Kahan summation algorithm](https://en.wikipedia.org/wiki/Kahan_summation_algorithm) · la suma compensada y por qué el orden importa en punto flotante, en inglés
- [math.fsum](https://docs.python.org/3/library/math.html#math.fsum) · la suma correctamente redondeada de Python, en inglés
- [mpmath.nsum](https://mpmath.org/doc/current/calculus/sums_limits.html) · sumas de series con aceleración de convergencia, en inglés
