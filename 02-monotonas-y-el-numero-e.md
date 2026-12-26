---
titulo: "Sucesiones monótonas, subsucesiones y el número e"
curso: "Sucesiones y series"
posicion: "Capítulo 02 de 10"
url: https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sucesiones monótonas, subsucesiones y el número e

*Para usar la definición ε-N hay que conocer el límite de antemano. ¿Y si no se conoce? ¿Cómo se sabe que (1 + 1/n)ⁿ se acerca a algún número antes de saber que ese número se llama e? Este capítulo responde con dos teoremas que prueban la convergencia sin nombrar el límite: toda sucesión monótona y acotada converge, y toda sucesión acotada tiene una subsucesión convergente (Bolzano-Weierstrass). Con ellos se define e, se demuestra que el método de Herón calcula √2 duplicando las cifras correctas en cada paso y se aprende a leer una sucesión que no converge a través de sus subsucesiones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), cada demostración de convergencia empezaba con un candidato $L$ y medía $|a_n-L|$. Pero las sucesiones más interesantes del curso definen su límite: $(1+\frac1n)^n$ es la manera de construir $e$, y la recurrencia de Herón es una manera de construir $\sqrt2$. Hace falta un criterio que asegure que **hay** límite sin decir cuál es. El primero se apoya en la completitud de los números reales.

## Toda sucesión monótona y acotada converge (con el axioma del supremo)

> **Imagínalo así.** Alguien sube una escalera en una habitación con techo. Nunca baja un escalón y nunca atraviesa el techo. Los escalones pueden ser cada vez más bajos, pero tiene que haber una altura a la que se acerca: la más baja de todas las alturas que nunca supera. Esa altura puede estar por debajo del techo, pero existe. En los números reales, esa «altura más baja que nunca se supera» es el supremo, y su existencia es un axioma.

**Definición 2.1** (sucesión monótona). $(a_n)$ es **creciente** (*increasing*) si $a_n\le a_{n+1}$ para todo $n$, y **estrictamente creciente** si $a_n<a_{n+1}$. Es **decreciente** (*decreasing*) si $a_n\ge a_{n+1}$ para todo $n$. Es **monótona** (*monotone*) si es creciente o decreciente.

Las truncaciones decimales $d_n$ de $\sqrt2$ del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html) son crecientes: $1\le1{,}4\le1{,}41\le\cdots$; $\frac1n$ es decreciente; $(-1)^n$ no es monótona. Para saber si una sucesión es creciente se estudia el signo de $a_{n+1}-a_n$ o, si los términos son positivos, si el cociente $\frac{a_{n+1}}{a_n}$ es mayor o menor que 1.

El axioma que hace falta está en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html): todo conjunto de números reales no vacío y acotado superiormente tiene un **supremo** (*supremum*), una cota superior menor que todas las demás. Si $S=\sup A$, entonces $a\le S$ para todo $a\in A$ y, para cada $\varepsilon>0$, $S-\varepsilon$ ya no es cota: hay algún $a\in A$ con $a>S-\varepsilon$.

**Teorema 2.2** (convergencia monótona). Toda sucesión creciente y acotada superiormente converge, y su límite es $\sup\{a_n:n\ge1\}$. Toda sucesión decreciente y acotada inferiormente converge a $\inf\{a_n:n\ge1\}$.

La idea: el supremo $S$ del rango es la altura de la analogía. Como $S-\varepsilon$ no es cota, algún término la supera, y como la sucesión no baja, todos los siguientes también.

**Demostración · [Teorema 2.2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-monotona-conv).** Sea $(a_n)$ creciente y acotada superiormente. Su rango $A=\{a_n:n\ge1\}$ no es vacío y está acotado, así que tiene supremo $S$. Dado $\varepsilon>0$, $S-\varepsilon$ no es cota superior de $A$: hay un $N$ con $a_N>S-\varepsilon$. Para $n\ge N$, como la sucesión es creciente y $S$ es cota,

$$
S-\varepsilon<a_N\le a_n\le S<S+\varepsilon ,
$$

es decir, $|a_n-S|<\varepsilon$. Así $a_n\to S$. Si $(a_n)$ es decreciente y acotada inferiormente, $(-a_n)$ es creciente y acotada superiormente, converge a $\sup(-a_n)=-\inf a_n$, y el álgebra de límites da $a_n\to\inf a_n$.

∎

*Diagrama: **La escalera bajo el techo.** Los puntos $(n,a_n)$ de una sucesión creciente suben en escalones cada vez más bajos. Arriba, una recta de techo $M$ (una cota cualquiera) y, un poco más abajo, la recta del supremo $S$, la menor de las cotas. La sucesión se pega a $S$, no a $M$. Una franja $S-\varepsilon$ muestra el primer término que la supera, $a_N$, y todos los siguientes quedan entre $S-\varepsilon$ y $S$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-diagrama-1))

*Diagrama: **El esquema de la demostración, en cuatro pasos.** ① El rango es no vacío y acotado: el axioma da $S=\sup$. ② Dado $\varepsilon$, $S-\varepsilon$ no es cota: existe $a_N>S-\varepsilon$. ③ La sucesión crece: $a_n\ge a_N$ para $n\ge N$. ④ $S$ es cota: $a_n\le S$. Las cuatro cajas desembocan en $|a_n-S|<\varepsilon$ para todo $n\ge N$. A un costado, en gris, la caja que falla en los racionales: el paso ①.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-diagrama-2))

Si una sucesión creciente no está acotada superiormente, tiende a $+\infty$: dada una altura $M$, algún término la supera y los siguientes también. Así, **una sucesión monótona siempre tiene límite**, finito o infinito.

**Ejemplo 2.3** (una raíz anidada). Sea $a_1=1$ y $a_{n+1}=\sqrt{2+a_n}$: $1$; $1{,}732\ldots$; $1{,}9318\ldots$; $1{,}9828\ldots$ Por inducción, $a_n<2$: vale para $n=1$, y si $a_n<2$, entonces $a_{n+1}<\sqrt{4}=2$. También es creciente: $a_{n+1}^2-a_n^2=2+a_n-a_n^2=(2-a_n)(1+a_n)>0$. Por el teorema converge a algún $L$, con $1\le L\le2$. Tomando límite en la recurrencia (la raíz es continua), $L=\sqrt{2+L}$, de donde $L^2-L-2=0$ y $L=2$.

El orden importa: primero se prueba que hay límite y después se lo calcula con la recurrencia. Sin el primer paso se llega a disparates. Con $b_1=1$ y $b_{n+1}=2b_n$, «tomar límite» da $L=2L$, o sea $L=0$, y la sucesión es $1,2,4,8,\dots$, que tiende a $+\infty$.

## El número e como límite de (1 + 1/n)ⁿ

Un peso prestado al 100 % anual se convierte en 2 pesos al cabo del año. Si el interés se capitaliza dos veces, al 50 % cada semestre, se convierte en $1{,}5^2=2{,}25$; si se capitaliza $n$ veces, en

$$
e_n=\Bigl(1+\frac1n\Bigr)^{n}.\tag{2.1}
$$

Capitalizar más seguido rinde más. ¿Sin tope? Jakob Bernoulli planteó la pregunta en 1683. La respuesta es que hay tope, y ese tope es $e$.

**Teorema 2.4** (el número e). La sucesión $e_n=(1+\frac1n)^n$ es estrictamente creciente y $2\le e_n<3$ para todo $n$. Por lo tanto converge. Su límite se llama **número $e$**:

$$
e=\lim_{n\to\infty}\Bigl(1+\frac1n\Bigr)^{n}=2{,}718281828459\ldots
$$

La idea: el binomio de Newton escribe $e_n$ como una suma de $n+1$ términos. Al pasar de $n$ a $n+1$, cada término crece y aparece uno nuevo. Y cada término es a lo sumo $\frac1{k!}$, que es a lo sumo $\frac1{2^{k-1}}$, y esos suman menos que 3.

**Demostración · [Teorema 2.4](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-e).** Por el binomio, $e_n=\sum_{k=0}^{n}\binom nk\frac1{n^k}$, y para $k\ge1$

$$
\binom nk\frac1{n^k}=\frac{n(n-1)\cdots(n-k+1)}{k!\,n^k}=\frac1{k!}\Bigl(1-\frac1n\Bigr)\Bigl(1-\frac2n\Bigr)\cdots\Bigl(1-\frac{k-1}n\Bigr).\tag{2.2}
$$

**Crece.** Cada factor $1-\frac jn$ aumenta al cambiar $n$ por $n+1$, así que el término $k$ de $e_{n+1}$ es mayor o igual que el término $k$ de $e_n$ (y mayor si $k\ge2$). Además $e_{n+1}$ tiene un término más, el de $k=n+1$, que es positivo. Por lo tanto $e_n<e_{n+1}$.

**No pasa de 3.** Cada factor $1-\frac jn$ está entre 0 y 1, así que el término $k$ es a lo sumo $\frac1{k!}$. Y $k!=1\cdot2\cdot3\cdots k\ge2^{k-1}$, porque cada factor desde el 2 es al menos 2. Entonces

$$
e_n\le1+\sum_{k=1}^{n}\frac1{k!}\le1+\sum_{k=1}^{n}\frac1{2^{k-1}}=1+\frac{1-(1/2)^n}{1-1/2}<1+2=3 .
$$

Como $e_1=2$ y la sucesión crece, $2\le e_n<3$. El [Teorema 2.2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-monotona-conv) da la convergencia.

∎

*Diagrama: **La demostración por el binomio, término a término.** Para cada $k$ de 0 a 4, cuatro barras: el término $k$ de $e_3$ (azul), el de $e_4$ (verde), el techo $\frac1{k!}$ (punteado) y el techo $\frac1{2^{k-1}}$ (gris). Los términos $k=0$ y $k=1$ valen 1 en todas; el de $k=2$ pasa de $\frac12(1-\frac13)=0{,}333$ a $\frac12(1-\frac14)=0{,}375$; el de $k=3$, de $0{,}037$ a $0{,}0625$; y $e_4$ trae un término nuevo, $k=4$, de $0{,}0039$. A la derecha, las sumas: $e_3=2{,}370$, $e_4=2{,}441$ y los dos techos, $2{,}708$ y $2{,}875$, por debajo de 3.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-diagrama-4))

> **Laboratorio interactivo: Demostración animada: expande (1 + 1/n)ⁿ con el binomio y compara cada término con el del n siguiente para ver que crece y no pasa de 3**
>
> Mueve $n$ o pulsa «Animar» para recorrer los términos $k=0,1,\dots,n+1$ de la expansión. Las barras azules son los términos de $e_n$, las verdes los de $e_{n+1}$ y el contorno punteado el techo $\frac1{k!}$. La lectura compara cada par, suma las dos columnas y muestra la cadena $e_n<e_{n+1}<1+\sum\frac1{k!}<3$.
>
> El término k de eₙ es (1/k!)(1 − 1/n)(1 − 2/n)⋯(1 − (k − 1)/n). Para k > n vale 0: eₙ tiene solo n + 1 términos.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-lab-3

El límite se acerca despacio. Estos son los primeros valores:

| $n$ | $e_n$ | $e-e_n$ | $\dfrac{e}{2n}$ |
|---|---|---|---|
| $1$ | $2$ | $0{,}718$ | $1{,}359$ |
| $10$ | $2{,}5937\ldots$ | $0{,}1245$ | $0{,}1359$ |
| $100$ | $2{,}7048\ldots$ | $0{,}01347$ | $0{,}01359$ |
| $1000$ | $2{,}7169\ldots$ | $0{,}001358$ | $0{,}001359$ |
| $10\,000$ | $2{,}71814\ldots$ | $0{,}0001359$ | $0{,}0001359$ |

La última columna anticipa el ritmo: el error es cerca de $\frac{e}{2n}$. La cuenta usa el polinomio de Taylor de $\ln(1+x)$ ([Cálculo, cap. 7](https://aaramirez.github.io/mate-calculo/07-taylor.html)): $n\ln(1+\frac1n)=1-\frac1{2n}+\frac1{3n^2}-\cdots$, así que $e_n=e\cdot e^{-1/(2n)+\cdots}\approx e\bigl(1-\frac1{2n}\bigr)$.

*Diagrama: **Un decimal más cuesta diez veces más términos.** Barras horizontales en escala logarítmica para $n=1$, $10$, $100$, $1000$ y $10\,000$, con el valor de $e_n$ y sus cifras correctas de $e$ resaltadas en verde: ninguna, ninguna, una ($2{,}7$), dos ($2{,}71$) y tres ($2{,}718$). La columna del error $e-e_n$ baja de $0{,}72$ a $0{,}00014$, siempre pegada a $e/(2n)$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-diagrama-3))

Una sucesión creciente da aproximaciones por defecto, pero no dice cuánto falta. Para encerrar a $e$ hace falta una compañera que baje.

**Proposición 2.5** (la compañera que baja). $f_n=\bigl(1+\frac1n\bigr)^{n+1}$ es estrictamente decreciente, y para todo $n$

$$
e_n<e<f_n,\qquad f_n-e_n=\frac{e_n}{n}<\frac3n .\tag{2.3}
$$

La idea: el cociente de dos términos consecutivos de $(f_n)$ se compara con 1 usando la desigualdad de Bernoulli del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html).

**Demostración · [Proposición 2.5](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-fn).** Para $n\ge2$,

$$
\frac{f_{n-1}}{f_n}=\frac{\bigl(\frac{n}{n-1}\bigr)^{n}}{\bigl(\frac{n+1}{n}\bigr)^{n+1}}=\Bigl(\frac{n^2}{n^2-1}\Bigr)^{n}\frac{n}{n+1}=\Bigl(1+\frac1{n^2-1}\Bigr)^{n}\frac{n}{n+1}.
$$

Por Bernoulli, $\bigl(1+\frac1{n^2-1}\bigr)^n\ge1+\frac{n}{n^2-1}>1+\frac1n=\frac{n+1}{n}$, así que el cociente es mayor que 1 y $f_{n-1}>f_n$. Además $f_n=e_n\bigl(1+\frac1n\bigr)=e_n+\frac{e_n}{n}$, y $\frac{e_n}{n}<\frac3n\to0$; por el álgebra de límites, $f_n\to e$. Una sucesión estrictamente creciente queda por debajo de su límite y una estrictamente decreciente, por encima: $e_n<e<f_n$.

∎

Con $n=1000$, $2{,}71692<e<2{,}71964$: dos decimales seguros. Para seis decimales con $(1+\frac1n)^n$ el error debe bajar de $0{,}5\cdot10^{-6}$, y $\frac e{2n}<5\cdot10^{-7}$ pide $n$ mayor que unos $2{,}7$ millones. La serie $\sum\frac1{k!}$, que aparece como techo en la demostración, da esos seis decimales con solo diez términos; el [cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html) se ocupa de ella.

*Diagrama: **e atrapado entre dos sucesiones.** Para $n$ de 1 a 30, los puntos azules de $e_n$ suben desde 2 y los naranjas de $f_n$ bajan desde 4. La recta punteada $y=e$ queda siempre entre las dos. Un corchete en $n=10$ marca el intervalo $[2{,}594;\ 2{,}853]$, de ancho $e_{10}/10\approx0{,}26$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-diagrama-5))

> **Laboratorio interactivo: Lado a lado, (1 + 1/n)ⁿ, que sube, y (1 + 1/n)ⁿ⁺¹, que baja: mira el número e quedar atrapado entre las dos**
>
> Mueve $n$ (de 1 a 100 000, en escala logarítmica). La gráfica muestra las dos sucesiones hasta ese $n$ y la recta $y=e$; el recuadro amplía el intervalo $[e_n,f_n]$ alrededor de $e$. La lectura da el intervalo, su ancho y cuántos decimales de $e$ quedan garantizados.
>
> El deslizador va en escala logarítmica, de 1 a 100 000. El eje horizontal de la gráfica también es logarítmico.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-lab-4

La misma prueba, con $x$ en lugar de 1, muestra que $\bigl(1+\frac xn\bigr)^n\to e^x$, el interés compuesto continuo a la tasa $x$. Funciones da la exponencial ([Funciones, cap. 8](https://aaramirez.github.io/mate-funciones/08-exponencial-y-logaritmo.html)), y Cálculo usa el límite en la variable real ([cap. 2](https://aaramirez.github.io/mate-calculo/02-limites.html)), cuya existencia descansa en este teorema.

## Recurrencias: √2 por el método de Herón

Herón de Alejandría describió, hacia el siglo I, un método para sacar raíces cuadradas que ya se usaba en Babilonia. Su idea es geométrica: buscar un cuadrado de área 2.

> **Imagínalo así.** Se quiere un cuadrado de área 2. Se empieza con un rectángulo de área 2 cualquiera: lado $x$ y lado $\frac2x$. Si $x$ es demasiado grande, $\frac2x$ es demasiado chico, y viceversa. El promedio de los dos lados queda en medio, más cerca del lado del cuadrado. Se toma ese promedio como el lado nuevo, se calcula el otro lado para que el área siga siendo 2, y se repite. El rectángulo se va pareciendo cada vez más a un cuadrado.

*Diagrama: **Del rectángulo al cuadrado.** Tres rectángulos de área 2 dibujados a escala. El primero, de $2\times1$; el segundo, de $1{,}5\times1{,}333$; el tercero, de $1{,}4167\times1{,}4118$, casi un cuadrado. Bajo cada uno, el promedio de sus lados, que es el lado largo del siguiente. Un cuadrado punteado de lado √2 = 1,41421… sirve de referencia.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-diagrama-6))

**Definición 2.6** (recurrencia de Herón para √2)

$$
x_1=2,\qquad x_{n+1}=\frac12\Bigl(x_n+\frac2{x_n}\Bigr).\tag{2.4}
$$

Los primeros términos son $2$; $1{,}5$; $1{,}41666\ldots$; $1{,}41421568\ldots$; $1{,}41421356237469\ldots$, y $\sqrt2=1{,}41421356237309\ldots$ Son las fracciones $2$, $\frac32$, $\frac{17}{12}$, $\frac{577}{408}$, $\frac{665\,857}{470\,832}$: todos los términos son racionales, aunque el límite no lo es. El [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html) usa justamente esa sucesión para mostrar por qué los racionales tienen huecos.

**Teorema 2.7** (Herón converge a √2). La sucesión [(2.4)](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#eq:s02-heron) es decreciente, cumple $x_n\ge\sqrt2$ para todo $n$ y converge a $\sqrt2$. Además, con $\varepsilon_n=x_n-\sqrt2$,

$$
\varepsilon_{n+1}=\frac{\varepsilon_n^2}{2x_n}\le\frac{\varepsilon_n^2}{2\sqrt2}.\tag{2.5}
$$

La idea: una cuenta de una línea da [(2.5)](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#eq:s02-cuadratica), que dice a la vez que ningún término baja de $\sqrt2$ y que el error se eleva al cuadrado. Lo demás es convergencia monótona.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-heron-conv).** Todos los términos son positivos, por inducción. Restando $\sqrt2$,

$$
x_{n+1}-\sqrt2=\frac{x_n^2-2\sqrt2\,x_n+2}{2x_n}=\frac{(x_n-\sqrt2)^2}{2x_n}\ge0 ,
$$

lo que prueba [(2.5)](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#eq:s02-cuadratica) y que $x_{n+1}\ge\sqrt2$; también $x_1=2\ge\sqrt2$. **Decrece:** $x_n-x_{n+1}=\frac{x_n^2-2}{2x_n}\ge0$, porque $x_n\ge\sqrt2$. Una sucesión decreciente y acotada inferiormente converge, por el [Teorema 2.2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-monotona-conv); sea $L$ su límite, con $L\ge\sqrt2>0$. Tomando límite en [(2.4)](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#eq:s02-heron) (el álgebra de límites, con $L\ne0$), $L=\frac12(L+\frac2L)$, de donde $L^2=2$ y $L=\sqrt2$. La desigualdad de [(2.5)](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#eq:s02-cuadratica) sale de $x_n\ge\sqrt2$.

∎

El valor inicial no importa mucho: si $x_1$ es cualquier número positivo, la misma cuenta da $x_2\ge\sqrt2$, y desde $x_2$ la sucesión decrece hacia $\sqrt2$. Con $x_1=2$ decrece desde el principio.

*Diagrama: **Herón como algoritmo.** Entrada: el número $a>0$, un valor inicial $x>0$ y una tolerancia. Se calcula el otro lado $a/x$, se promedia, $x\leftarrow\frac12(x+a/x)$, y se pregunta si $|x^2-a|$ ya es menor que la tolerancia. Si no, se repite; si sí, se devuelve $x$. Al costado, la garantía del teorema: desde el segundo paso los $x$ bajan hacia √a y nunca la cruzan.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-diagrama-7))

La fórmula [(2.5)](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#eq:s02-cuadratica) explica la velocidad. Como $2\sqrt2\approx2{,}83$, si el error tiene $d$ ceros después de la coma, el siguiente tiene unos $2d$: **las cifras correctas se duplican** en cada paso. Es la **convergencia cuadrática** (*quadratic convergence*). Herón es el método de Newton aplicado a $x^2-2=0$ ([Cálculo, cap. 7](https://aaramirez.github.io/mate-calculo/07-taylor.html)), y el estudio general del orden de convergencia es de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

*Diagrama: **Las cifras correctas se duplican.** Una tabla con los términos $x_1$ a $x_6$ escritos con 15 decimales. En cada uno, las cifras que coinciden con √2 = 1,414213562373095… están en verde y las demás en gris. En $x_3$, $x_4$ y $x_5$ coinciden 2, 5 y 11 decimales, y $x_6$ coincide en todos los que caben en la fila. A la derecha, el error de cada término: $0{,}59$; $0{,}086$; $0{,}0025$; $2{,}1\cdot10^{-6}$; $1{,}6\cdot10^{-12}$ y $9\cdot10^{-25}$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-diagrama-8))

> **Laboratorio interactivo: La escalera de Herón: mueve el valor inicial y mira la sucesión bajar hacia √2**
>
> Mueve el valor inicial $x_1$ (de 0,2 a 5) y elige el número $a$ cuya raíz se busca. La gráfica dibuja la curva $g(x)=\frac12(x+\frac ax)$ y la recta $y=x$; la escalera va de $x_1$ a $g(x_1)$, de ahí a la recta, y así hasta el punto fijo $\sqrt a$. La lectura lista los términos con sus decimales correctos. Prueba un $x_1$ menor que $\sqrt a$: el primer paso salta por encima y desde ahí baja.
>
> Cada escalón es un paso de Herón: subir a la curva calcula xₙ₊₁ = g(xₙ), ir a la recta lo copia al eje horizontal.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-lab-1

### Práctica (en la terminal): Herón con 60 cifras: contar los decimales correctos

Vas a iterar Herón para $\sqrt2$ y para $\sqrt{10}$ con 60 cifras significativas de mpmath (viene con SymPy) y a contar los decimales correctos de cada paso. Usa la carpeta `sucesiones` del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), con el entorno activado.

```
# Windows
cd $HOME\sucesiones
.venv\Scripts\activate

# macOS y Linux
cd ~/sucesiones
source .venv/bin/activate
```

1. Guarda este programa como `heron.py` y ejecútalo con `python heron.py`.

```
"""Herón para raíz de 2 y raíz de 10, con 60 cifras: cuántos decimales correctos da cada paso."""
from mpmath import floor, log10, mp, mpf, sqrt

mp.dps = 60   # trabajar con 60 cifras significativas

def heron(a, pasos):
    raiz = sqrt(mpf(a))
    x = mpf(a)            # x_1 = a (para a = 2, x_1 = 2)
    print(f"\nHerón para la raíz de {a} = {mp.nstr(raiz, 25)}")
    for i in range(1, pasos + 1):
        error = abs(x - raiz)
        decimales = int(floor(-log10(error))) if error > 0 else mp.dps
        print(f"  x_{i:<2} = {mp.nstr(x, 25):28}  error = {mp.nstr(error, 3):10}  decimales correctos: {max(decimales, 0)}")
        x = (x + a / x) / 2

heron(2, 7)
heron(10, 8)
```

2. Anota, para cada raíz, la columna de decimales correctos y compárala con la fórmula [(2.5)](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#eq:s02-cuadratica).

**Qué observar:** para $\sqrt2$, los decimales correctos son 0, 1, 2, 5, 11, 24 y 48: desde el tercer paso se duplican (y un poco más, porque el error se divide además por $2x_n\approx2{,}83$). Para $\sqrt{10}$, empezar en $x_1=10$ cuesta tres pasos sin ningún decimal correcto (10; 5,5; 3,659…), mientras la sucesión baja hacia $3{,}16$; después aparecen 1, 3, 8, 17 y 35 decimales. La duplicación empieza solo cuando el error ya es menor que 1: lejos de la raíz, Herón avanza poco más que dividiendo por 2.

## Subsucesiones y sus límites

La sucesión $a_n=(-1)^n\bigl(1+\frac1n\bigr)$ no converge: sus términos saltan entre valores cerca de $-1$ y cerca de $1$. Pero dentro de ella hay dos sucesiones que sí convergen: los términos pares, $1+\frac1{2k}\to1$, y los impares, $-\bigl(1+\frac1{2k-1}\bigr)\to-1$. Las subsucesiones, definidas en el [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), son la herramienta para describir una sucesión que no converge.

**Teorema 2.8** (las subsucesiones heredan el límite). Si $a_n\to L$, toda subsucesión $(a_{n_k})$ también tiende a $L$.

La idea: el $N$ que sirve para la sucesión sirve para la subsucesión, porque los índices $n_k$ van al menos tan rápido como $k$.

**Demostración · [Teorema 2.8](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-sub).** Dado $\varepsilon>0$, hay $N$ con $|a_n-L|<\varepsilon$ para $n\ge N$. Como $n_k\ge k$ (cap. 1), si $k\ge N$ entonces $n_k\ge N$ y $|a_{n_k}-L|<\varepsilon$.

∎

**Corolario 2.9** (criterio de divergencia). Si una sucesión tiene dos subsucesiones con límites distintos, o una subsucesión que no converge, entonces diverge.

Así se prueba en una línea que $(-1)^n(1+\frac1n)$ diverge: sus pares tienden a 1 y sus impares a $-1$. Lo mismo para $\cos\frac{2\pi n}3$, cuyas subsucesiones $n=3k$ valen siempre 1. El recíproco parcial también es útil: si los pares y los impares tienden al mismo $L$, toda la sucesión tiende a $L$ (ejercicio 6).

*Diagrama: **Una sucesión que no converge, vista en dos subsucesiones.** Los puntos de $(-1)^n(1+\frac1n)$ para $n$ de 1 a 24. Los de índice par, en verde, bajan hacia la recta $y=1$; los de índice impar, en naranja, suben hacia $y=-1$. Las dos rectas punteadas son los límites de las subsucesiones, y la sucesión completa salta entre ellas sin acercarse a ninguna.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-diagrama-9))

> **Laboratorio interactivo: Una sucesión acotada que no converge, y las subsucesiones que sí lo hacen, resaltadas en colores**
>
> Elige una sucesión acotada que no converge. En las periódicas, cada color es una subsucesión (los pares y los impares, o los índices que dejan el mismo resto al dividir por 3 o por 4) y la lectura da su límite. Con $\operatorname{sen}n$, elige un valor objetivo $t$: el laboratorio extrae una subsucesión con $|\operatorname{sen}n_k-t|<\frac1k$, que tiende a $t$, aunque nadie sepa escribir sus índices con una fórmula.
>
> En las tres primeras, cada color junta los índices n que dejan el mismo resto al dividir por 2, 3 o 4.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-lab-2

Los números a los que tienden las subsucesiones de una sucesión son sus **valores de acumulación** o **puntos de acumulación** de la sucesión; el mayor y el menor son el límite superior y el límite inferior, el tema del [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html).

## Toda sucesión tiene una subsucesión monótona

El teorema de convergencia monótona pide una sucesión monótona. Casi ninguna lo es; pero todas esconden una subsucesión que sí.

**Definición 2.10** (pico). El término $a_m$ es un **pico** (*peak*) de la sucesión si es mayor que todos los que vienen después: $a_m>a_n$ para todo $n>m$.

Imagina los términos como edificios en fila, uno por cada $n$, y alguien parado en la azotea del edificio $m$ mirando hacia la derecha. El término $a_m$ es un pico si desde ahí no ve ningún edificio tan alto como el suyo.

**Teorema 2.11** (subsucesión monótona). Toda sucesión de números reales tiene una subsucesión monótona.

La idea: o hay infinitos picos, y en fila forman una subsucesión decreciente, o hay finitos, y después del último cada término tiene a su derecha uno igual o más alto, con el que se arma una subsucesión creciente.

**Demostración · [Teorema 2.11](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-sub-monotona).** **Caso 1: infinitos picos.** Sean $m_1<m_2<\cdots$ sus índices. Como $a_{m_k}$ es pico y $m_{k+1}>m_k$, $a_{m_k}>a_{m_{k+1}}$: la subsucesión $(a_{m_k})$ es estrictamente decreciente.

**Caso 2: finitos picos (quizás ninguno).** Sea $n_1$ un índice mayor que todos los de los picos. Como $a_{n_1}$ no es pico, hay $n_2>n_1$ con $a_{n_2}\ge a_{n_1}$. Como $n_2$ también está después del último pico, $a_{n_2}$ no es pico y hay $n_3>n_2$ con $a_{n_3}\ge a_{n_2}$. Siguiendo así (por inducción) se obtiene una subsucesión creciente $(a_{n_k})$.

∎

*Diagrama: **El algoritmo de los picos y la cadena de Bolzano-Weierstrass.** Arriba, 16 términos como barras. Los picos (más altos que todo lo que tienen a la derecha) están en verde, con una flecha que mira hacia la derecha sin encontrar nada más alto; los demás, en gris, con una flecha al primer término igual o mayor. Los picos verdes en fila bajan: forman una subsucesión decreciente. Abajo, la cadena de la demostración: acotada → tiene subsucesión monótona → esa subsucesión es acotada → converge.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-diagrama-10))

> **Laboratorio interactivo: El algoritmo de los picos: término a término, mira marcarse los que solo ven valores menores a su derecha y salir la subsucesión monótona**
>
> Elige una sucesión y pulsa «Paso» (o «Todo»). Cada término se examina en orden: si es un pico se pinta de verde; si no, una flecha señala el primer término de su derecha que es igual o más alto. Al terminar, la lectura dice en qué caso de la demostración cae la sucesión y resalta la subsucesión monótona. Para decidir si un término es pico, el laboratorio mira los 3000 términos siguientes; en las sucesiones elegidas eso basta, y la lectura dice por qué.
>
> Un término es pico si es mayor que todos los que vienen después. Para decidirlo, el laboratorio revisa los 3000 términos siguientes.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#02-lab-5

En $\operatorname{sen}n$ no hay picos: ningún término llega a 1, y siempre hay más adelante términos más cerca de 1 (el [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html) explica por qué). La demostración cae en el caso 2 y produce una subsucesión creciente que se acerca a 1. En $\cos\frac{2\pi n}{3}$ el valor 1 se repite y tampoco hay picos (pico pide «mayor», no «mayor o igual»): la subsucesión creciente es la constante $1,1,1,\dots$

## Teorema de Bolzano-Weierstrass para sucesiones

Juntando las dos piezas se obtiene uno de los teoremas centrales del análisis.

**Teorema 2.12** (Bolzano-Weierstrass). Toda sucesión acotada de números reales tiene una subsucesión convergente.

**Demostración · [Teorema 2.12](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-bw).** Por el [Teorema 2.11](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-sub-monotona), la sucesión tiene una subsucesión monótona. Esa subsucesión es acotada, porque sus términos son términos de la sucesión original. Por el [Teorema 2.2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-monotona-conv), converge.

∎

Bernard Bolzano demostró en 1817 una versión de este resultado para probar el teorema de los valores intermedios, y Karl Weierstrass lo convirtió, hacia 1860, en una herramienta de uso general. Hay otra demostración clásica, por **bisección** (*bisection*): si todos los términos están en $[-M,M]$, una de las dos mitades contiene infinitos términos; se elige esa, se la parte otra vez, y los intervalos encajados se cierran sobre un punto al que se acerca una subsucesión. La versión para conjuntos, con la compacidad, es de [Análisis real](https://aaramirez.github.io/mate-analisis-real/temario.html).

El teorema no dice cuál es la subsucesión ni cuál es su límite, y eso es lo que lo hace poderoso. Algunos usos:

- **Funciones continuas en un intervalo cerrado alcanzan su máximo.** Si $f$ es continua en $[a,b]$ y $f(x_n)$ se acerca al supremo de $f$, Bolzano-Weierstrass da una subsucesión $x_{n_k}\to c\in[a,b]$, y la continuidad (el criterio de Heine del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html)) da $f(c)=\sup f$. Es el teorema de Weierstrass de [Cálculo, cap. 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html).
- **Las sucesiones de Cauchy convergen.** El [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html) lo prueba encontrando primero, con este teorema, una subsucesión convergente.
- **Un límite sin fórmula.** $\operatorname{sen}n$ tiene subsucesiones convergentes aunque no se conozcan sus índices: el teorema garantiza que existen.

Una sucesión no acotada puede no tener ninguna subsucesión convergente: $a_n=n$. Y el teorema es falso en los racionales: las truncaciones $d_n$ de $\sqrt2$ son racionales y acotadas, y ninguna subsucesión suya tiene límite racional, porque todas tienden a $\sqrt2$.

> **En la práctica.** **Interés compuesto, raíces cuadradas y cálculos de precisión.** Los bancos expresan tasas con capitalización mensual o diaria; la capitalización continua, con factor $e^{rt}$, es el límite de $(1+\frac rn)^{nt}$ y es la convención de los modelos de valuación de opciones como Black-Scholes; las anualidades y perpetuidades son de [Matemática financiera](https://aaramirez.github.io/mate-matematica-financiera/temario.html). La recurrencia de Herón vive en el software: algunos procesadores y bibliotecas calculan raíces y divisiones partiendo de una aproximación de pocas cifras, leída de una tabla, y la refinan con dos o tres pasos de Newton, que duplican las cifras en cada paso; la norma 754 del IEEE (*Institute of Electrical and Electronics Engineers*) exige que `sqrt` devuelva el resultado correctamente redondeado. Las bibliotecas de precisión arbitraria como mpmath o GMP (*GNU Multiple Precision*), que se usan para calcular millones de cifras de $\sqrt2$ o de $e$, eligen siempre algoritmos de convergencia cuadrática o más rápida por la misma razón: cada paso duplica lo que ya se tiene.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Decide si son monótonas y acotadas: $a_n=\dfrac{n}{n+1}$, $b_n=\dfrac{(-1)^n}{n}$, $c_n=\dfrac{n!}{n^n}$.

**Pista.** Estudia $a_{n+1}-a_n$ y el cociente $\frac{c_{n+1}}{c_n}$.

**Solución.** $a_{n+1}-a_n=\frac{1}{(n+1)(n+2)}>0$: creciente, acotada por 1, converge a 1. $(b_n)$ no es monótona (cambia de signo), pero es acotada. $\frac{c_{n+1}}{c_n}=\frac{(n+1)\,n^n}{(n+1)^{n+1}}=\bigl(\frac{n}{n+1}\bigr)^n<1$: decreciente y positiva, así que converge (su límite es 0, porque $c_n\le\frac1n$).

**Ejercicio 2.2** ★☆☆. Calcula los cuatro primeros términos de Herón para $\sqrt3$ con $x_1=2$, como fracciones, y el error del cuarto.

**Pista.** $x_{n+1}=\frac12\bigl(x_n+\frac3{x_n}\bigr)$.

**Solución.** $2$, $\frac74=1{,}75$, $\frac{97}{56}=1{,}732142\ldots$, $\frac{18\,817}{10\,864}=1{,}7320508100\ldots$ Como $\sqrt3=1{,}7320508075\ldots$, el error del cuarto es cerca de $2{,}5\cdot10^{-9}$.

**Ejercicio 2.3** ★★☆. Sea $a_1=0$ y $a_{n+1}=\sqrt{6+a_n}$. Demuestra que converge y calcula su límite.

**Pista.** Prueba por inducción que $0\le a_n<3$ y que es creciente.

**Solución.** Si $a_n<3$, $a_{n+1}<\sqrt9=3$. Y $a_{n+1}^2-a_n^2=6+a_n-a_n^2=(3-a_n)(2+a_n)>0$, así que crece. Converge a $L$ con $L=\sqrt{6+L}$, $L^2-L-6=0$, $L=3$.

**Ejercicio 2.4** ★★☆. Usa $e_n<e<f_n$ para encontrar el menor $n$ con el que el intervalo $[e_n,f_n]$ tiene ancho menor que $0{,}01$.

**Pista.** El ancho es $\frac{e_n}{n}$, y $e_n$ está cerca de $2{,}7$ para $n$ grande.

**Solución.** Hay que tener $\frac{e_n}{n}<0{,}01$, es decir $e_n<0{,}01n$. Con $n=271$, $e_{271}\approx2{,}7133$ y $0{,}01\cdot271=2{,}71$: no alcanza. Con $n=272$, $e_{272}\approx2{,}7133<2{,}72$: sí. El menor es $n=272$.

**Ejercicio 2.5** ★★☆. Demuestra que $\bigl(1-\frac1n\bigr)^n\to\frac1e$.

**Pista.** $1-\frac1n=\frac{n-1}{n}=\frac{1}{1+\frac1{n-1}}$.

**Solución.** $\bigl(1-\frac1n\bigr)^n=\frac{1}{\bigl(1+\frac1{n-1}\bigr)^{n}}=\frac{1}{f_{n-1}}$, y $f_{n-1}\to e$ por la [Proposición 2.5](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html#s02-fn). El cociente da $\frac1e$.

**Ejercicio 2.6** ★★☆. Demuestra que si $a_{2k}\to L$ y $a_{2k-1}\to L$, entonces $a_n\to L$.

**Pista.** Toma el mayor de los dos $N$ y tradúcelo a índices de la sucesión completa.

**Solución.** Dado $\varepsilon$, hay $K_1$ con $|a_{2k}-L|<\varepsilon$ para $k\ge K_1$ y $K_2$ con $|a_{2k-1}-L|<\varepsilon$ para $k\ge K_2$. Con $N=2\max(K_1,K_2)$, todo $n\ge N$ es $2k$ o $2k-1$ con $k\ge\max(K_1,K_2)$, y $|a_n-L|<\varepsilon$.

**Ejercicio 2.7** ★★★. Generaliza Herón: para $a>0$ y $x_1>0$ cualquiera, $x_{n+1}=\frac12\bigl(x_n+\frac a{x_n}\bigr)$. Demuestra que $x_n\to\sqrt a$.

**Pista.** Repite la cuenta $x_{n+1}-\sqrt a=\frac{(x_n-\sqrt a)^2}{2x_n}$ y empieza desde $n=2$.

**Solución.** La cuenta da $x_{n+1}\ge\sqrt a$ para todo $n\ge1$, así que $x_n\ge\sqrt a$ desde $n=2$. Desde ahí $x_n-x_{n+1}=\frac{x_n^2-a}{2x_n}\ge0$: decreciente y acotada inferiormente por $\sqrt a$. Converge a $L\ge\sqrt a>0$ con $L=\frac12(L+\frac aL)$, de donde $L=\sqrt a$. Quitar el primer término no cambia el límite.

**Ejercicio 2.8** ★★★. Demuestra que $\operatorname{sen}n$ tiene una subsucesión convergente y que toda subsucesión convergente suya tiene límite en $[-1,1]$. ¿Puedes dar una explícitamente?

**Pista.** Bolzano-Weierstrass para la primera parte; para la segunda, si $-1\le x_k\le1$ y $x_k\to L$, ¿puede $L$ estar fuera?

**Solución.** $|\operatorname{sen}n|\le1$, así que Bolzano-Weierstrass da una subsucesión convergente. Si $x_k\to L>1$, con $\varepsilon=L-1$ habría términos mayores que $1$, imposible; igual con $L<-1$. Dar una explícita es otra cosa: el teorema garantiza que existe, pero no dice cómo encontrarla. El laboratorio 2 la construye buscando, término a término.

**Ejercicio 2.9** ★★★. Sea $(a_n)$ acotada y tal que todas sus subsucesiones convergentes tienen el mismo límite $L$. Demuestra que $a_n\to L$.

**Pista.** Si no convergiera a $L$, habría un $\varepsilon$ y una subsucesión que se queda a distancia $\ge\varepsilon$ de $L$. Aplícale Bolzano-Weierstrass.

**Solución.** Si $a_n\not\to L$, hay $\varepsilon>0$ tal que $|a_n-L|\ge\varepsilon$ para infinitos $n$; con ellos se forma una subsucesión $(a_{n_k})$. Es acotada, así que tiene una subsucesión convergente, cuyo límite $M$ cumple $|M-L|\ge\varepsilon$. Es una subsucesión convergente de $(a_n)$ con límite distinto de $L$, contra la hipótesis.

## Con la IA

### Prompt para la IA: Otra recurrencia, paso a paso

```
Dame una recurrencia $a_{n+1}=g(a_n)$ distinta de Herón que converja por el teorema de convergencia monótona. No me digas el límite. Guíame con preguntas para que yo pruebe por inducción que es monótona y acotada, y solo después pídeme que calcule el límite con la ecuación $L=g(L)$. Si me salto el orden, avísame con un contraejemplo.
```

### Prompt para la IA: Revisa mi prueba de que (1 + 1/n)ⁿ crece

```
Te voy a mostrar mi demostración de que $(1+\frac1n)^n$ es creciente y acotada por 3, con el binomio de Newton. Revisa que compare los términos correctos de $e_n$ y $e_{n+1}$, que no olvide el término nuevo y que la cota $k!\ge2^{k-1}$ esté justificada. Señala el primer paso flojo sin escribirme la demostración.
```

## La idea clave

Monótona y acotada basta para converger: no hace falta saber hacia dónde. El supremo, que el axioma garantiza, es el límite. Así se define $e$ como el tope de $(1+\frac1n)^n$, encerrado entre ella y $(1+\frac1n)^{n+1}$, y así se prueba que Herón llega a $\sqrt2$ duplicando las cifras correctas en cada paso. Cuando una sucesión no es monótona, siempre esconde una subsucesión que sí lo es, y si es acotada esa subsucesión converge: es el teorema de Bolzano-Weierstrass, que asegura un límite sin dar ninguna fórmula para él.

## Pruébate

### Pruébate

- **¿Qué teorema garantiza que $(1+\frac1n)^n$ converge sin conocer su límite?**
  Respuesta: El de convergencia monótona: la sucesión es creciente y está acotada por 3.
- **¿Por qué no basta resolver $L=g(L)$ para encontrar el límite de una recurrencia?**
  Respuesta: Porque esa ecuación solo dice cuál sería el límite si existe; $b_{n+1}=2b_n$ da $L=0$ y diverge.
- **¿Cuántos términos de $(1+\frac1n)^n$ hacen falta, más o menos, para seis decimales de $e$?**
  Respuesta: Unos 2,7 millones, porque el error es cerca de $e/(2n)$.
- **¿Qué pasa con las cifras correctas en cada paso de Herón cerca de la raíz y por qué?**
  Respuesta: Se duplican, porque el error nuevo es $\varepsilon_n^2/(2x_n)$: proporcional al cuadrado del anterior.
- **¿Cómo se prueba con subsucesiones que una sucesión diverge?**
  Respuesta: Mostrando dos subsucesiones con límites distintos, como los pares y los impares de $(-1)^n(1+\frac1n)$.
- **¿Qué dice Bolzano-Weierstrass y qué no dice?**
  Respuesta: Que toda sucesión acotada tiene una subsucesión convergente; no dice cuál es ni cuál es su límite.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué fracción continua tiene $\sqrt2$ y qué relación hay entre sus convergentes y los términos de Herón, como $\frac{17}{12}$ y $\frac{577}{408}$?
   Pista: busca «continued fraction sqrt 2 convergents Pell numbers».
2. ¿Qué decía la tablilla babilónica 7289 de la colección de Yale (*Yale Babylonian Collection*, YBC) sobre $\sqrt2$ y cuántas cifras correctas tenía?
   Pista: busca «YBC 7289 square root of 2».
3. ¿Por qué el número $e$ es irracional, y qué demostración dio Fourier?
   Pista: busca «proof that e is irrational Fourier».
4. ¿Qué es la **media aritmético-geométrica** de Gauss y por qué también duplica las cifras correctas en cada paso?
   Pista: busca «arithmetic-geometric mean quadratic convergence».
5. ¿Qué es un espacio compacto y qué tiene que ver con Bolzano-Weierstrass?
   Pista: busca «sequential compactness Bolzano-Weierstrass».

## Para saber más

### Para saber más

- [Monotone convergence theorem](https://en.wikipedia.org/wiki/Monotone_convergence_theorem) · el teorema para sucesiones y sus versiones para series e integrales, en inglés
- [Bolzano–Weierstrass theorem](https://en.wikipedia.org/wiki/Bolzano%E2%80%93Weierstrass_theorem) · las dos demostraciones y su historia, en inglés
- [e (mathematical constant)](https://en.wikipedia.org/wiki/E_%28mathematical_constant%29) · la historia de e y el problema del interés compuesto de Bernoulli, en inglés
- [Methods of computing square roots](https://en.wikipedia.org/wiki/Methods_of_computing_square_roots) · el método de Herón y otros algoritmos para raíces, en inglés
- [mpmath](https://mpmath.org/doc/current/) · la biblioteca de precisión arbitraria de la práctica, en inglés
- [Karl Weierstrass en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Weierstrass/) · su vida y su papel en la fundamentación del análisis, en inglés
