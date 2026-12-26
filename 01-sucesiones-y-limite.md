---
titulo: "Sucesiones de números reales y su límite"
curso: "Sucesiones y series"
posicion: "Capítulo 01 de 10"
url: https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sucesiones de números reales y su límite

*1; 1,4; 1,41; 1,414; 1,4142… Cada número de la lista es un poco mejor que el anterior, ninguno es √2 y, sin embargo, decimos que la lista «llega» a √2. Este capítulo convierte ese «llega» en una definición que se puede verificar: el límite ε-N, contado como un juego entre quien pide una tolerancia y quien responde con un punto de partida. Con ella se demuestran la unicidad del límite, que toda sucesión convergente está acotada, las reglas para sumar, multiplicar y dividir límites, el teorema del sándwich y la regla que conecta sucesiones con funciones continuas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html.

El material de Matemática está en proceso de curado: puede tener errores.

Este curso tiene un hilo: calcular $e$, $\pi$, $\sqrt2$ y $\ln 2$ con procesos que no terminan, y saber cuántos pasos hacen falta para cada decimal. Todos esos procesos producen **listas infinitas de números** que se acercan a un valor. Antes de sumar infinitos términos (desde el [cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html)) hay que saber qué quiere decir que una lista se acerque a algo. De eso trata este capítulo.

## Sucesiones: fórmula, recurrencia, rango y subsucesión

> **Imagínalo así.** Un termómetro que anota la temperatura de un horno cada minuto produce una lista: la lectura del minuto 1, la del minuto 2, la del minuto 3… Lo que importa no es una lectura suelta, sino hacia dónde van las lecturas cuando pasa el tiempo. Si el horno se estabiliza en 180 °C, a partir de algún minuto todas las lecturas quedan muy cerca de 180. Una sucesión es esa lista, sin fin, y su límite es el valor donde se estabiliza.

**Definición 1.1** (sucesión). Una **sucesión** (*sequence*) de números reales es una función $a:\{1,2,3,\dots\}\to\mathbb R$. El valor $a(n)$ se escribe $a_n$ y se llama **término** (*term*) $n$-ésimo; la sucesión completa se escribe $(a_n)_{n\ge1}$ o $(a_n)$.

Hay dos maneras habituales de dar una sucesión. La primera es una **fórmula** para el término general:

$$
a_n=\frac1n,\qquad b_n=(-1)^n,\qquad e_n=\Bigl(1+\frac1n\Bigr)^{n},\qquad d_n=\frac{\lfloor 10^{\,n-1}\sqrt2\rfloor}{10^{\,n-1}} .\tag{1.1}
$$

La última da las aproximaciones decimales truncadas de $\sqrt2$: $d_1=1$, $d_2=1{,}4$, $d_3=1{,}41$, $d_4=1{,}414$. La sucesión $(e_n)$ empieza $2$; $2{,}25$; $2{,}370\ldots$ y el [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) demuestra que se acerca a $e=2{,}718281828\ldots$

La segunda es una **recurrencia** (*recurrence relation*): se da el primer término y una regla que calcula cada término a partir del anterior (o de varios anteriores).

$$
a_1=1,\qquad a_{n+1}=\frac{a_n}{2}+1 .\tag{1.2}
$$

Da $1$; $1{,}5$; $1{,}75$; $1{,}875$… Cada término recorre la mitad de lo que falta para llegar a 2. La de Fibonacci usa los dos anteriores: $F_1=F_2=1$ y $F_{n+1}=F_n+F_{n-1}$. Una recurrencia es la forma natural de un algoritmo: el programa guarda el término actual y lo reemplaza por el siguiente. El método de Herón para $\sqrt2$ del [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) es una de ellas.

*Diagrama: **Una recurrencia es una máquina que se alimenta a sí misma.** El término $a_1=1$ entra en la caja de la regla $a\mapsto a/2+1$; sale $a_2=1{,}5$, que vuelve a entrar, y así sucesivamente. Debajo, la cinta de términos $1$; $1{,}5$; $1{,}75$; $1{,}875$; $1{,}9375$, cada uno a la mitad de distancia de 2 que el anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-diagrama-2))

Una sucesión y el conjunto de sus valores son cosas distintas. El **rango** (*range*) de $(a_n)$ es el conjunto $\{a_n:n\ge1\}$. La sucesión $b_n=(-1)^n$ tiene infinitos términos, $-1,1,-1,1,\dots$, pero su rango tiene solo dos elementos, $\{-1,1\}$. Una sucesión constante tiene rango de un solo punto. Por eso conviene mirar una sucesión de dos maneras.

*Diagrama: **Tres maneras de ver la misma sucesión.** Para $a_n=(-1)^n/n$: arriba, la lista $-1;\ 0{,}5;\ -0{,}333;\ 0{,}25;\ -0{,}2;\dots$ En el centro, los términos sobre la recta real, que se apiñan alrededor de 0 alternando de lado: es la vista del rango, que pierde el orden. Abajo, la gráfica de los puntos $(n,a_n)$, que conserva el orden y muestra cómo los puntos se pegan al eje.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-diagrama-1))

> **Laboratorio interactivo: Define una sucesión por fórmula o por recurrencia y mira sus términos a la vez en la recta y en la gráfica (n, aₙ)**
>
> Elige una fórmula o una recurrencia y ajusta su parámetro (y, en las recurrencias, el primer término $a_1$). Sube la cantidad de términos: arriba se ven sobre la recta real, abajo en la gráfica $(n,a_n)$, y el último término está resaltado en los dos lugares. La lectura lista los primeros términos, cuántos valores distintos tiene el rango y entre qué números queda.
>
> El parámetro solo actúa en rⁿ (como r) y en la recurrencia logística (como c, entre 0 y 4); a₁ solo actúa en las recurrencias.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-lab-3

De una sucesión se pueden extraer otras saltando términos, sin cambiar el orden.

**Definición 1.2** (subsucesión). Si $n_1<n_2<n_3<\cdots$ son índices naturales estrictamente crecientes, la sucesión $(a_{n_k})_{k\ge1}$, cuyo término $k$-ésimo es $a_{n_k}$, es una **subsucesión** (*subsequence*) de $(a_n)$.

De $b_n=(-1)^n$, los términos pares ($n_k=2k$) forman la subsucesión constante $1,1,1,\dots$ y los impares ($n_k=2k-1$), la constante $-1$. De $(d_n)$ se puede sacar $d_1,d_3,d_5,\dots$ Lo que no se permite es repetir un índice o volver atrás: $a_2,a_1,a_3$ no es una subsucesión. Como los índices crecen de a uno por lo menos, $n_k\ge k$ para todo $k$ (por inducción: $n_1\ge1$ y $n_{k+1}>n_k\ge k$). El [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) estudia los límites de las subsucesiones.

*Diagrama: **Extraer una subsucesión.** Una fila con los términos $a_1,\dots,a_{12}$ en círculos. Se eligen $a_2$, $a_3$, $a_5$, $a_8$ y $a_{12}$, resaltados, y bajan con flechas a una segunda fila que los renumera como $a_{n_1},\dots,a_{n_5}$. Las flechas nunca se cruzan: el orden se conserva y $n_k\ge k$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-diagrama-3))

## La definición de límite ε-N, como un juego

Mirar los primeros mil términos no basta para saber a dónde va una sucesión: los términos que importan son los que vienen después. La definición tiene que hablar de **todos** los términos a partir de uno.

> **Imagínalo así.** El horno tiene un control de calidad. Quien inspecciona fija una tolerancia: «quiero lecturas a menos de $\varepsilon$ grados de 180». El fabricante responde con un minuto: «desde el minuto $N$, todas las lecturas cumplen». El horno se estabiliza en 180 si el fabricante puede responder a **cualquier** tolerancia, por exigente que sea, aunque el minuto que nombre sea cada vez más tardío.

**Definición 1.3** (límite de una sucesión). La sucesión $(a_n)$ **converge** (*converges*) al número $L$, y se escribe $a_n\to L$ o $\lim_{n\to\infty}a_n=L$, si para todo $\varepsilon>0$ existe un natural $N$ tal que

$$
n\ge N\implies |a_n-L|<\varepsilon .\tag{1.3}
$$

Una sucesión que converge a algún número es **convergente** (*convergent*); si no converge a ningún número, es **divergente** (*divergent*).

En la gráfica $(n,a_n)$, $\varepsilon$ dibuja una franja horizontal $L-\varepsilon<y<L+\varepsilon$, y la condición dice que, a la derecha de la recta vertical $n=N$, **todos** los puntos están dentro de la franja. Antes de $N$ puede pasar cualquier cosa: los primeros términos no cuentan.

*Diagrama: **La franja ε y el punto de partida N.** La sucesión $a_n=\tfrac{2n+1}{n+3}$, que se acerca a $L=2$. La franja naranja va de $2-\varepsilon$ a $2+\varepsilon$ con $\varepsilon=0{,}25$. Los puntos anteriores a $N=18$ (algunos fuera de la franja) están en gris; desde $n=18$ todos están dentro, en verde, y siguen dentro para siempre.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-diagrama-4))

Como en el juego del límite de funciones de [Cálculo](https://aaramirez.github.io/mate-calculo/02-limites.html), hay dos jugadores: el retador elige $\varepsilon$ y el defensor responde con $N$. El defensor gana la ronda si ningún término desde $N$ sale de la franja. El límite es $L$ si el defensor tiene una respuesta ganadora para **cada** $\varepsilon$.

*Diagrama: **El juego ε-N, paso a paso.** ① El retador elige una tolerancia $\varepsilon>0$. ② El defensor responde con un natural $N$. ③ El retador busca un $n\ge N$ con $|a_n-L|\ge\varepsilon$. Si lo encuentra, gana esa ronda; si no existe, gana el defensor y el retador puede volver a ① con un $\varepsilon$ más chico. $a_n\to L$ significa que el defensor gana con cualquier $\varepsilon$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-diagrama-5))

> **Laboratorio interactivo: El juego ε-N: elige ε y busca el N a partir del cual todos los términos quedan en la franja**
>
> Elige una sucesión. El retador fija $\varepsilon$ (con el deslizador o con «Retador: ε más chico», que lo divide por 10) y tú mueves $N$. Los términos desde $N$ que quedan dentro de la franja se pintan de verde y los que se escapan, de naranja. La lectura dice si ganaste la ronda y cuál es el menor $N$ que sirve. En una de las sucesiones el límite propuesto es falso: busca el $\varepsilon$ con el que el defensor pierde siempre.
>
> El deslizador de N va en escala logarítmica, de 1 a 100 000. El eje horizontal muestra hasta un poco más allá de N, y la comprobación revisa los términos hasta n = 2 000 000.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-lab-1

Para demostrar un límite hay que dar la estrategia del defensor: un $N$ en función de $\varepsilon$. La herramienta básica es la **propiedad arquimediana** (*Archimedean property*): para todo número real $x$ hay un natural mayor que $x$. Es una consecuencia del axioma del supremo, demostrada en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/07-supremo.html).

**Ejemplo 1.4** (1/n tiende a 0). Dado $\varepsilon>0$, la propiedad arquimediana da un natural $N>1/\varepsilon$. Si $n\ge N$, entonces $|1/n-0|=1/n\le1/N<\varepsilon$. Con $\varepsilon=0{,}001$ sirve $N=1001$.

**Ejemplo 1.5** ((2n + 1)/(n + 3) tiende a 2). Se mide la distancia al candidato: $\Bigl|\frac{2n+1}{n+3}-2\Bigr|=\frac{5}{n+3}$. Basta que $\frac5{n+3}<\varepsilon$, es decir $n>\frac5\varepsilon-3$. El defensor responde con cualquier natural $N>\frac5\varepsilon-3$. Con $\varepsilon=0{,}25$, $N=18$ (es el de la figura); con $\varepsilon=0{,}01$, $N=498$, porque $\frac5{501}<0{,}01$ pero $\frac5{500}=0{,}01$ no es menor.

**Proposición 1.6** (las potencias de una razón menor que 1). Si $|r|<1$, entonces $r^n\to0$.

La idea: si $|r|=\frac1{1+h}$ con $h>0$, el denominador $(1+h)^n$ crece por lo menos como $nh$.

**Demostración · [Proposición 1.6](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-rn).** Si $r=0$ no hay nada que probar. Si no, $\frac1{|r|}>1$ y se escribe $\frac1{|r|}=1+h$ con $h>0$. La **desigualdad de Bernoulli** (*Bernoulli's inequality*), $(1+h)^n\ge1+nh$, se prueba por inducción: vale para $n=1$, y si vale para $n$, $(1+h)^{n+1}\ge(1+nh)(1+h)=1+(n+1)h+nh^2\ge1+(n+1)h$. Entonces $|r^n-0|=\frac1{(1+h)^n}\le\frac1{1+nh}<\frac1{nh}$, y basta tomar $N>\frac1{h\varepsilon}$.

∎

Un límite que **no** existe también se demuestra con el juego: hay que dar un $\varepsilon$ con el que el defensor siempre pierde.

**Ejemplo 1.7** ((−1)ⁿ no converge). Sea cual sea el candidato $L$, el retador elige $\varepsilon=1$. Para cualquier $N$, los términos $b_N$ y $b_{N+1}$ valen $1$ y $-1$ (en algún orden). Si los dos estuvieran a menos de 1 de $L$, la desigualdad triangular daría $2=|1-(-1)|\le|1-L|+|L+1|<2$, imposible.

**Observación 1.8**. Cambiar, agregar o quitar un número finito de términos no cambia si una sucesión converge ni su límite: basta tomar $N$ más allá de los términos cambiados. Por eso se dice que la convergencia depende solo de la **cola** (*tail*) de la sucesión, los términos $a_N,a_{N+1},\dots$ para $N$ grande.

## Unicidad del límite y acotación de las convergentes

La definición dice «converge a $L$». Antes de escribir $\lim a_n$ hay que saber que ese $L$ es uno solo.

**Teorema 1.9** (unicidad del límite). Si $a_n\to L$ y $a_n\to M$, entonces $L=M$.

La idea: si $L\ne M$, dos franjas de ancho menor que la mitad de la distancia no se tocan, y la cola no puede estar en las dos.

**Demostración · [Teorema 1.9](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-unicidad).** Supón $L\ne M$ y toma $\varepsilon=\frac{|L-M|}{2}>0$. Hay $N_1$ con $|a_n-L|<\varepsilon$ para $n\ge N_1$, y $N_2$ con $|a_n-M|<\varepsilon$ para $n\ge N_2$. Para $n=\max(N_1,N_2)$ valen las dos, y la desigualdad triangular da $|L-M|\le|L-a_n|+|a_n-M|<2\varepsilon=|L-M|$, una contradicción.

∎

*Diagrama: **Por qué no hay dos límites.** Dos candidatos $L$ y $M$ con sus franjas de ancho $\varepsilon=|L-M|/2$, una azul y una naranja, que no se tocan. Desde $N_1$ la cola tendría que estar en la azul y desde $N_2$ en la naranja; a la derecha de $\max(N_1,N_2)$, un mismo punto tendría que estar en las dos a la vez.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-diagrama-6))

**Definición 1.10** (sucesión acotada). $(a_n)$ es **acotada** (*bounded*) si existe $M$ con $|a_n|\le M$ para todo $n$. Es **acotada superiormente** si hay $M$ con $a_n\le M$ para todo $n$, e **inferiormente** si hay $m$ con $a_n\ge m$ para todo $n$.

$(-1)^n$ y $\operatorname{sen}n$ son acotadas (por 1); $a_n=n$ está acotada inferiormente, pero no superiormente; $(-2)^n$ no lo está por ningún lado.

**Teorema 1.11** (toda sucesión convergente es acotada). Si $(a_n)$ converge, entonces es acotada.

La idea: con $\varepsilon=1$, la cola entera queda en una franja de ancho 2; fuera de ella quedan finitos términos, y un conjunto finito siempre tiene un máximo.

**Demostración · [Teorema 1.11](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-acotacion).** Sea $a_n\to L$. Con $\varepsilon=1$ hay un $N$ tal que $|a_n-L|<1$ para $n\ge N$, y para esos $n$, $|a_n|\le|a_n-L|+|L|<1+|L|$. Sea

$$
M=\max\bigl(|a_1|,|a_2|,\dots,|a_{N-1}|,\ 1+|L|\bigr).
$$

Es el máximo de un conjunto finito, y $|a_n|\le M$ para todo $n$: si $n<N$ porque $|a_n|$ es uno de los números del máximo, y si $n\ge N$ por la cuenta anterior.

∎

*Diagrama: **La cota de una convergente.** Una sucesión que tiende a $L=1$, con la franja $L\pm1$ en verde desde $N=6$. Los cinco primeros términos, algunos lejos (uno en $3{,}2$ y otro en $-1{,}4$), están marcados. La cota $M$ es el mayor de $|a_1|,\dots,|a_5|$ y de $1+|L|$: aquí $M=3{,}2$, y las rectas $y=\pm M$ encierran todos los términos.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-diagrama-7))

El recíproco es falso: $(-1)^n$ es acotada y no converge. Pero el teorema se usa mucho al revés: **una sucesión no acotada diverge**. Así, $n$, $n^2$ y $(-2)^n$ divergen sin hacer ninguna cuenta con $\varepsilon$. Qué les falta a las acotadas para converger es la pregunta del [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html).

## Álgebra de límites: suma, producto y cociente, con demostración

Demostrar cada límite con $\varepsilon$ sería agotador. Las reglas de esta sección arman límites nuevos con piezas conocidas.

**Teorema 1.12** (álgebra de límites). Si $a_n\to a$ y $b_n\to b$, entonces

$$
a_n+b_n\to a+b,\qquad c\,a_n\to c\,a\ \ (c\in\mathbb R),\qquad a_nb_n\to ab,
$$

y, si $b\ne0$ y $b_n\ne0$ para todo $n$, $\dfrac{a_n}{b_n}\to\dfrac ab$.

La idea de la suma es repartir la tolerancia en dos mitades. La del producto es una igualdad que separa los dos errores, y la acotación de la sección anterior.

**Demostración · [Teorema 1.12](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-algebra).** **Suma.** Dado $\varepsilon>0$, hay $N_1$ con $|a_n-a|<\frac\varepsilon2$ para $n\ge N_1$ y $N_2$ con $|b_n-b|<\frac\varepsilon2$ para $n\ge N_2$. Para $n\ge\max(N_1,N_2)$,

$$
|(a_n+b_n)-(a+b)|\le|a_n-a|+|b_n-b|<\varepsilon .
$$

**Producto.** Se suma y se resta $a_nb$:

$$
a_nb_n-ab=a_n(b_n-b)+b\,(a_n-a).\tag{1.4}
$$

Por el [Teorema 1.11](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-acotacion) hay $M>0$ con $|a_n|\le M$ para todo $n$. Dado $\varepsilon>0$, hay $N$ tal que, para $n\ge N$, $|b_n-b|<\frac{\varepsilon}{2M}$ y $|a_n-a|<\frac{\varepsilon}{2(|b|+1)}$. Entonces

$$
|a_nb_n-ab|\le M\,|b_n-b|+|b|\,|a_n-a|<\frac\varepsilon2+\frac{|b|}{|b|+1}\cdot\frac\varepsilon2<\varepsilon .
$$

El múltiplo $c\,a_n$ es el producto con la sucesión constante $c$.

**Cociente.** Basta ver que $\frac1{b_n}\to\frac1b$ y usar el producto. Con $\varepsilon=\frac{|b|}2$ hay $N_0$ tal que $|b_n-b|<\frac{|b|}2$ para $n\ge N_0$, y ahí $|b_n|\ge|b|-|b-b_n|>\frac{|b|}2$. Para esos $n$,

$$
\Bigl|\frac1{b_n}-\frac1b\Bigr|=\frac{|b-b_n|}{|b_n|\,|b|}<\frac{2}{b^2}\,|b_n-b| ,
$$

y basta pedir además $|b_n-b|<\frac{b^2}{2}\varepsilon$.

∎

*Diagrama: **La igualdad del producto, como áreas.** Un rectángulo de lados $a_n$ y $b_n$ encima de uno de lados $a$ y $b$, con una esquina común. La diferencia de áreas $a_nb_n-ab$ se parte en dos franjas: una de lados $a_n$ y $b_n-b$ (azul) y otra de lados $b$ y $a_n-a$ (naranja). Cuando los dos errores se achican, las dos franjas se adelgazan.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-diagrama-8))

> **Laboratorio interactivo: Arrastra los límites de aₙ y bₙ y mira la sucesión producto acercarse a su producto, con la cota de la demostración dibujada**
>
> Arrastra con el puntero (o mueve con los deslizadores) las rectas de los límites $a$ y $b$. Los puntos azules son $a_n$, los verdes $b_n$ y los naranjas el producto $a_nb_n$, que se acerca a la recta $ab$. Alrededor de $ab$, la envolvente punteada es la cota $M|b_n-b|+|b|\,|a_n-a|$ de la demostración: el producto nunca sale de ella. Con el deslizador de $n$, la lectura descompone el error de ese término en las dos franjas de [(1.4)](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#eq:s01-producto).
>
> Arrastra la recta azul (a) o la verde (b) hacia arriba o hacia abajo. Aquí aₙ = a + 1,5·(−1)ⁿ/n y bₙ = b + 2/(n + 1)^0,7.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-lab-4

**Ejemplo 1.13** (un cociente de polinomios). $\displaystyle\lim_{n\to\infty}\frac{3n^2+1}{n^2+5}$. El cociente directo no se puede usar, porque numerador y denominador no convergen. Se divide arriba y abajo por $n^2$: $\frac{3+1/n^2}{1+5/n^2}$. Como $1/n^2=(1/n)(1/n)\to0$, el álgebra da $\frac{3+0}{1+0}=3$. En general, para dos polinomios del mismo grado el límite es el cociente de los coeficientes principales; si el de arriba tiene grado menor, es 0.

Las hipótesis importan. Si $a_n=(-1)^n$ y $b_n=-(-1)^n$, la suma $a_n+b_n=0$ converge aunque ninguna de las dos lo haga: el teorema dice que la suma de convergentes converge, no al revés. Y la regla del cociente no dice nada si $b=0$.

## Límites infinitos y el teorema del sándwich

La sucesión $n^2$ no converge, pero diverge de una manera muy ordenada: supera cualquier altura y no vuelve a bajar.

**Definición 1.14** (límite infinito). $a_n\to+\infty$ si para todo $M$ existe $N$ tal que $n\ge N\implies a_n>M$. Y $a_n\to-\infty$ si $-a_n\to+\infty$.

$n^2\to+\infty$: dada la altura $M>0$, cualquier $N>\sqrt M$ sirve. Una sucesión con límite $+\infty$ es divergente (no es acotada), pero su divergencia tiene nombre. En cambio $(-2)^n$ no tiende ni a $+\infty$ ni a $-\infty$: salta de signo.

Dos reglas conectan lo infinito con lo pequeño. Si $a_n\to+\infty$, entonces $\frac1{a_n}\to0$: dado $\varepsilon$, con $M=\frac1\varepsilon$, desde algún $N$ vale $0<\frac1{a_n}<\varepsilon$. Y si $a_n\to0$ con $a_n>0$, entonces $\frac1{a_n}\to+\infty$. Las formas $\infty-\infty$, $0\cdot\infty$, $\frac\infty\infty$ y $1^\infty$ son **indeterminaciones** (*indeterminate forms*): la forma sola no decide. La sucesión $e_n=(1+\frac1n)^n$ es del tipo $1^\infty$ y su límite no es 1, sino $e$.

Cuando una sucesión es difícil de tratar directamente, a veces se la puede encerrar entre dos más simples.

**Teorema 1.15** (teorema del sándwich). Si $a_n\le c_n\le b_n$ para todo $n$ desde algún $N_0$, y $a_n\to L$ y $b_n\to L$, entonces $c_n\to L$.

El nombre en inglés es *squeeze theorem*. La idea: si el pan de arriba y el de abajo llegan al mismo lugar, el relleno no tiene adónde escaparse.

**Demostración · [Teorema 1.15](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-sandwich).** Dado $\varepsilon>0$, sea $N$ el mayor de tres: $N_0$, uno a partir del cual $a_n>L-\varepsilon$ y otro a partir del cual $b_n<L+\varepsilon$. Para $n\ge N$,

$$
L-\varepsilon<a_n\le c_n\le b_n<L+\varepsilon ,
$$

es decir, $|c_n-L|<\varepsilon$.

∎

**Ejemplo 1.16** (sen n / n). $\operatorname{sen}n$ no tiene límite, pero $|\operatorname{sen}n|\le1$, así que $-\frac1n\le\frac{\operatorname{sen}n}{n}\le\frac1n$. Como $\pm\frac1n\to0$, el sándwich da $\frac{\operatorname{sen}n}n\to0$. El mismo argumento prueba que **acotada por algo que tiende a cero tiende a cero**: si $(x_n)$ es acotada y $y_n\to0$, entonces $x_ny_n\to0$.

**Proposición 1.17** (la raíz n-ésima de n). $\sqrt[n]{n}=n^{1/n}\to1$.

La idea: si $n^{1/n}=1+h_n$, el binomio de $(1+h_n)^n=n$ obliga a $h_n$ a ser chico.

**Demostración · [Proposición 1.17](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-raiz-n).** Para $n\ge2$, $n^{1/n}>1$; sea $h_n=n^{1/n}-1>0$. Por el binomio de Newton, quedándose con un solo término,

$$
n=(1+h_n)^n\ge\binom n2h_n^2=\frac{n(n-1)}2h_n^2 ,
$$

de donde $0<h_n\le\sqrt{\frac{2}{n-1}}$. La cota de la derecha tiende a 0 (por la sección 6, porque $\sqrt{\ }$ es continua y $\frac2{n-1}\to0$), y el sándwich da $h_n\to0$.

∎

*Diagrama: **Irse lejos y quedar atrapada.** A la izquierda, $a_n=n^2/10$ supera la altura $M=40$ desde $N=21$ y no vuelve a bajar: límite $+\infty$. A la derecha, $\frac{\operatorname{sen}n}{n}$ en azul entre las cotas $\pm\frac1n$ en verde, que se cierran sobre el eje: el sándwich obliga al límite 0.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-diagrama-9))

> **Laboratorio interactivo: Grafica los términos de (1 + 1/n)ⁿ, n^(1/n) y sen n / n y mira a qué se acerca cada una**
>
> Elige la sucesión y sube la cantidad de términos con el deslizador (hasta 5000, con el eje $n$ en escala logarítmica si lo marcas). La recta punteada es el límite. En $\frac{\operatorname{sen}n}{n}$ aparecen las cotas $\pm\frac1n$ del sándwich. La lectura da el último término, su distancia al límite y cuántos términos más harían falta para ganar un decimal.
>
> Con la escala logarítmica, cada tramo igual del eje multiplica n por 10: se ve a la vez el comienzo y la cola.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-lab-2

Las tres sucesiones del laboratorio convergen a velocidades muy distintas: con $n=1000$, $\frac{\operatorname{sen}n}{n}$ está a menos de $0{,}001$ de su límite, $n^{1/n}=1{,}0069\ldots$ todavía no tiene dos decimales de 1, y $e_{1000}=2{,}7169\ldots$ tiene solo dos decimales correctos de $e$. Saber **cuántos términos hacen falta para cada decimal** es tan importante como saber que hay límite, y vuelve en cada capítulo.

## Sucesiones y funciones: el límite de f(aₙ)

En la prueba de $n^{1/n}\to1$ se usó que $\sqrt{x_n}\to\sqrt{x}$ si $x_n\to x$. Es un caso de una regla general: las funciones continuas respetan los límites de sucesiones. La continuidad y su definición ε-δ están en [Cálculo, cap. 3](https://aaramirez.github.io/mate-calculo/03-continuidad.html).

**Teorema 1.18** (las funciones continuas conservan los límites). Si $f$ es continua en $a$, y $(x_n)$ es una sucesión del dominio de $f$ con $x_n\to a$, entonces $f(x_n)\to f(a)$.

La idea: la continuidad convierte la tolerancia $\varepsilon$ en $f$ en una tolerancia $\delta$ en $x$, y la convergencia de $x_n$ convierte ese $\delta$ en un $N$.

**Demostración · [Teorema 1.18](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-continua).** Dado $\varepsilon>0$, por la continuidad hay $\delta>0$ tal que $|x-a|<\delta$ implica $|f(x)-f(a)|<\varepsilon$. Como $x_n\to a$, con la tolerancia $\delta$ hay $N$ tal que $|x_n-a|<\delta$ para $n\ge N$. Para esos $n$, $|f(x_n)-f(a)|<\varepsilon$.

∎

Con el teorema, $\sqrt{n^2+n}-n=\frac{n}{\sqrt{n^2+n}+n}=\frac1{\sqrt{1+1/n}+1}\to\frac1{\sqrt1+1}=\frac12$, y $\cos(1/n)\to\cos0=1$. El recíproco también vale y caracteriza la continuidad por sucesiones, el **criterio de Heine** (*sequential criterion*).

**Proposición 1.19** (criterio de Heine). $f$ es continua en $a$ si y solo si, para toda sucesión $(x_n)$ del dominio con $x_n\to a$, se cumple $f(x_n)\to f(a)$.

**Demostración · [Proposición 1.19](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-heine).** Una dirección es el [Teorema 1.18](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-continua). Para la otra, supón que $f$ no es continua en $a$: hay un $\varepsilon>0$ tal que ningún $\delta$ sirve. Con $\delta=\frac1n$, para cada $n$ hay un $x_n$ con $|x_n-a|<\frac1n$ y $|f(x_n)-f(a)|\ge\varepsilon$. Entonces $x_n\to a$ y $f(x_n)\not\to f(a)$.

∎

El criterio sirve sobre todo para probar que algo **no** es continuo: basta una sucesión que lo delate. Con el escalón $f(x)=-1$ si $x<0$ y $f(x)=1+x$ si $x\ge0$, la sucesión $\frac1n$ da $f(\frac1n)\to1=f(0)$, pero $-\frac1n$ da $f(-\frac1n)=-1$, y $\frac{(-1)^n}{n}$ da una sucesión de imágenes que salta entre valores cercanos a $1$ y a $-1$ sin converger.

> **Laboratorio interactivo: Mira aₙ → a en el eje x y su imagen f(aₙ) en el eje y: con f continua llega a f(a), con una f con salto no**
>
> Elige una función y una sucesión que tiende a $a=0$. Los puntos $x_n$ se marcan sobre el eje horizontal y sus imágenes $f(x_n)$ sobre el vertical, unidos por la gráfica. Sube $n$ y mira si las imágenes se apiñan en $f(0)$. Con la función continua cualquier sucesión llega; con el salto o con $\operatorname{sen}(1/x)$, depende de la sucesión.
>
> La ventana es −1,2 ≤ x ≤ 1,2. Los puntos azules del eje x siempre se apiñan en 0; mira si los naranjas del eje y se apiñan en f(0).
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-lab-5

Una sucesión también puede salir de una función definida en los reales: si $\lim_{x\to+\infty}f(x)=L$, entonces $f(n)\to L$, porque el $N$ de la definición de límite en el infinito sirve para los naturales. Así, $\frac{\ln n}{n}\to0$ porque $\frac{\ln x}{x}\to0$ por L'Hôpital ([Cálculo, cap. 5](https://aaramirez.github.io/mate-calculo/05-valor-medio.html)). El recíproco es falso: $\operatorname{sen}(\pi n)=0$ para todo $n$, pero $\operatorname{sen}(\pi x)$ no tiene límite en $+\infty$.

*Diagrama: **Cómo atacar el límite de una sucesión.** Un árbol de decisión. ¿Es un cociente de polinomios o de potencias? Divide por la mayor potencia del denominador. ¿Hay una diferencia de raíces? Multiplica por el conjugado. ¿Hay un factor acotado, como $\operatorname{sen}n$ o $(-1)^n$? Encierra con el sándwich. ¿Es $f(x_n)$ con $f$ continua? Calcula $\lim x_n$ y aplica $f$. ¿Es $f(n)$ con $f$ derivable? Usa el límite de $f(x)$ en el infinito. Si nada sirve, prueba que no es acotada (diverge) o busca dos subsucesiones con límites distintos.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#01-diagrama-10))

### Práctica (en la terminal): Diez mil términos en NumPy contra el límite exacto de SymPy

Vas a crear la carpeta de prácticas del curso, `sucesiones`, con un entorno virtual que usarán todos los capítulos, y a comparar una tabla de 10 000 términos con el límite que calcula `sympy.limit_seq`. Necesitas Python 3.10 o más reciente.

```
# Windows
mkdir $HOME\sucesiones
cd $HOME\sucesiones
python -m venv .venv
.venv\Scripts\activate
pip install sympy numpy scipy matplotlib

# macOS y Linux
mkdir -p ~/sucesiones
cd ~/sucesiones
python3 -m venv .venv
source .venv/bin/activate
pip install sympy numpy scipy matplotlib
```

1. Guarda este programa como `limites.py` dentro de `sucesiones` y ejecútalo con `python limites.py`.

```
"""Cinco sucesiones del capítulo 1: 10 000 términos en NumPy contra el límite exacto de SymPy."""
import numpy as np
from sympy import limit_seq, log, sin, sqrt, symbols

n = symbols("n", integer=True, positive=True)
k = np.arange(1, 10_001, dtype=float)   # n = 1, 2, ..., 10 000

casos = [
    ("(1+1/n)^n", (1 + 1 / k) ** k, (1 + 1 / n) ** n),
    ("n^(1/n)", k ** (1 / k), n ** (1 / n)),
    ("sen(n)/n", np.sin(k) / k, sin(n) / n),
    ("raiz(n^2+n)-n", np.sqrt(k**2 + k) - k, sqrt(n**2 + n) - n),
    ("1/ln(n+1)", 1 / np.log(k + 1), 1 / log(n + 1)),
]

print(f"{'sucesión':15}{'n=10':>12}{'n=100':>12}{'n=1000':>12}{'n=10000':>12}   límite (SymPy)")
for nombre, terminos, expr in casos:
    fila = "".join(f"{terminos[m - 1]:12.6f}" for m in (10, 100, 1000, 10_000))
    print(f"{nombre:15}{fila}   {limit_seq(expr, n)}")

# ¿Desde qué n quedan todos los términos calculados a menos de 0,01 del límite?
limites = [np.e, 1.0, 0.0, 0.5, 0.0]
print("\nPrimer N tal que |a_n - L| < 0,01 para todo n entre N y 10 000:")
for (nombre, terminos, _), L in zip(casos, limites):
    fuera = np.nonzero(np.abs(terminos - L) >= 0.01)[0]
    N = 1 if fuera.size == 0 else fuera[-1] + 2
    print(f"  {nombre:15} {'no se alcanza antes de 10 000' if N > 10_000 else N}")
```

2. Compara la última columna con lo que sugiere la tabla, y el $N$ de cada sucesión con el que calcularías a mano.

**Qué observar:** SymPy da los límites exactos `E`, `1`, `0`, `1/2` y `0`. La tabla los sugiere bien en las tres primeras y en $\sqrt{n^2+n}-n$ (que en $n=10\,000$ vale `0.499988`), pero $\frac1{\ln(n+1)}$ todavía vale `0.108572` en $n=10\,000$: mirando la tabla nadie adivinaría que tiende a 0. El programa encuentra $N=135$ para $(1+\frac1n)^n$, $N=652$ para $n^{1/n}$, $N=100$ para $\frac{\operatorname{sen}n}n$ y $N=13$ para $\sqrt{n^2+n}-n$; para $\frac1{\ln(n+1)}$ no lo alcanza, porque $\frac1{\ln(n+1)}<0{,}01$ pide $n+1>e^{100}\approx2{,}7\cdot10^{43}$. Una tabla nunca prueba un límite: la prueba es el $N$ en función de $\varepsilon$.

> **En la práctica.** **Sucesiones en las computadoras.** `sympy.limit_seq` implementa un algoritmo de Manuel Kauers para límites de sucesiones: compara los términos que dominan cuando $n$ crece y, si la expresión tiene $(-1)^n$ o un seno, calcula por separado el límite de los términos pares y el de los impares (dos subsucesiones); si no coinciden, devuelve el intervalo entre ellos, como `AccumBounds(-1, 1)` para $\cos n$. Las recurrencias son la forma de casi todo cálculo iterativo: un programa guarda el término actual y lo reemplaza por el siguiente hasta que la diferencia es menor que una tolerancia, que es una versión práctica del $\varepsilon$ de este capítulo. La aritmética de punto flotante, fijada por la norma 754 del IEEE (*Institute of Electrical and Electronics Engineers*) y que siguen casi todos los procesadores, tiene finitos números, así que toda sucesión calculada termina en un valor fijo o en un ciclo, aunque la sucesión verdadera no lo haga. Y la **OEIS** (*On-Line Encyclopedia of Integer Sequences*, enciclopedia de sucesiones de enteros) reconoce una sucesión de enteros a partir de sus primeros términos: Fibonacci es la A000045.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Escribe los cinco primeros términos de $a_n=\dfrac{(-1)^n\,n}{n+1}$ y di cuál es su rango. ¿Es acotada?

**Pista.** Calcula $a_1,\dots,a_5$ y fíjate en que $\frac{n}{n+1}<1$.

**Solución.** $-\frac12,\ \frac23,\ -\frac34,\ \frac45,\ -\frac56$. El rango es $\{(-1)^n\frac{n}{n+1}:n\ge1\}$, un conjunto infinito de números en $(-1,1)$. Es acotada, porque $|a_n|=\frac n{n+1}<1$.

**Ejercicio 1.2** ★☆☆. Para $a_n=\dfrac{3n-1}{n+2}$, que tiende a 3, encuentra el menor $N$ que sirve con $\varepsilon=0{,}001$.

**Pista.** $\left|\frac{3n-1}{n+2}-3\right|=\frac7{n+2}$.

**Solución.** $\frac7{n+2}<0{,}001$ equivale a $n+2>7000$, es decir $n>6998$. El menor es $N=6999$.

**Ejercicio 1.3** ★☆☆. Calcula $\lim\dfrac{2n^3-n}{5n^3+4}$ y $\lim\left(\sqrt{n+1}-\sqrt n\right)$.

**Pista.** Divide por $n^3$ en el primero; multiplica por el conjugado en el segundo.

**Solución.** $\frac{2-1/n^2}{5+4/n^3}\to\frac25$. Y $\sqrt{n+1}-\sqrt n=\frac{1}{\sqrt{n+1}+\sqrt n}\le\frac1{2\sqrt n}\to0$, así que el límite es 0 por el sándwich.

**Ejercicio 1.4** ★★☆. Demuestra con $\varepsilon$ y $N$ que $\dfrac{n^2}{n^2+1}\to1$.

**Pista.** $\left|\frac{n^2}{n^2+1}-1\right|=\frac1{n^2+1}<\frac1n$.

**Solución.** Dado $\varepsilon>0$, sea $N>\frac1\varepsilon$ (propiedad arquimediana). Si $n\ge N$, $\left|\frac{n^2}{n^2+1}-1\right|=\frac1{n^2+1}<\frac1n\le\frac1N<\varepsilon$.

**Ejercicio 1.5** ★★☆. Sea $a_1=1$ y $a_{n+1}=\frac{a_n}2+1$. Demuestra que $a_n-2=-\left(\frac12\right)^{n-1}$ y deduce el límite.

**Pista.** Resta 2 a los dos lados de la recurrencia.

**Solución.** $a_{n+1}-2=\frac{a_n}{2}-1=\frac12(a_n-2)$: cada distancia a 2 es la mitad de la anterior. Como $a_1-2=-1$, por inducción $a_n-2=-\left(\frac12\right)^{n-1}$, que tiende a 0 por la [Proposición 1.6](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-rn). Así $a_n\to2$.

**Ejercicio 1.6** ★★☆. Demuestra que $\dfrac{2^n}{n!}\to0$.

**Pista.** Para $n\ge3$, $\frac{2^n}{n!}=\frac21\cdot\frac22\cdot\frac23\cdots\frac2n\le2\left(\frac23\right)^{n-2}$.

**Solución.** Cada factor $\frac2k$ con $k\ge3$ es a lo sumo $\frac23$, así que $0<\frac{2^n}{n!}\le2\left(\frac23\right)^{n-2}$ para $n\ge3$. La cota tiende a 0 por la [Proposición 1.6](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-rn) y el álgebra de límites, y el sándwich da el resultado.

**Ejercicio 1.7** ★★☆. Demuestra que si $a_n\to L$, entonces $|a_n|\to|L|$. ¿Vale el recíproco? ¿Y si $L=0$?

**Pista.** La desigualdad triangular da $\bigl||a_n|-|L|\bigr|\le|a_n-L|$.

**Solución.** El mismo $N$ sirve, por la pista. El recíproco es falso: $|(-1)^n|=1\to1$, pero $(-1)^n$ no converge. Si $L=0$ sí vale, porque $|a_n-0|=\bigl||a_n|-0\bigr|$.

**Ejercicio 1.8** ★★★. Demuestra que si $a>0$, entonces $\sqrt[n]{a}\to1$.

**Pista.** Si $a\ge1$, $1\le a^{1/n}\le n^{1/n}$ para $n\ge a$. Si $a<1$, usa $\frac1a$.

**Solución.** Si $a\ge1$ y $n\ge a$, entonces $1\le a^{1/n}\le n^{1/n}$, y el sándwich con la [Proposición 1.17](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html#s01-raiz-n) da $a^{1/n}\to1$. Si $0<a<1$, $a^{1/n}=\frac{1}{(1/a)^{1/n}}\to\frac11=1$ por el caso anterior y la regla del cociente.

**Ejercicio 1.9** ★★★. Demuestra que si $a_n\to L$, entonces el promedio $m_n=\dfrac{a_1+\cdots+a_n}{n}$ también tiende a $L$. Muestra con $(-1)^n$ que el promedio puede converger sin que la sucesión converja.

**Pista.** Dado $\varepsilon$, separa los primeros $N-1$ términos, cuya suma es un número fijo, de los demás, que están a menos de $\frac\varepsilon2$ de $L$.

**Solución.** Sea $N$ con $|a_k-L|<\frac\varepsilon2$ para $k\ge N$, y $C=\sum_{k<N}|a_k-L|$. Para $n\ge N$, $|m_n-L|\le\frac1n\sum_{k=1}^n|a_k-L|\le\frac Cn+\frac{n-N+1}{n}\cdot\frac\varepsilon2<\frac Cn+\frac\varepsilon2$, que es menor que $\varepsilon$ si además $n>\frac{2C}{\varepsilon}$. Con $a_n=(-1)^n$, las sumas parciales valen $-1$ o $0$, y $m_n\to0$ aunque $(a_n)$ diverja. Es el **promedio de Cesàro** (*Cesàro mean*).

## Con la IA

### Prompt para la IA: Juega el juego ε-N conmigo

```
Elige una sucesión convergente sencilla, sin decirme su límite, y dame sus primeros diez términos. Primero adivinaré el límite $L$. Después hazme de retador: dame un $\varepsilon$, espera mi $N$ y comprueba si todos los términos desde $N$ quedan a menos de $\varepsilon$ de $L$; si no, muéstrame un término que me haga perder. Tras tres rondas, pídeme una fórmula de $N$ en función de $\varepsilon$ y revisa mi demostración.
```

### Prompt para la IA: Revisa mi demostración con ε y N

```
Te voy a pasar una demostración de que una sucesión converge, o de que no converge. Revisa que el orden de los cuantificadores sea el correcto (primero $\varepsilon$, después $N$, después todo $n\ge N$), que el $N$ no dependa de $n$ y que cada desigualdad esté justificada. Señala el primer paso equivocado sin darme la demostración correcta.
```

## La idea clave

Una sucesión converge a $L$ si, para cualquier tolerancia, desde algún término en adelante todos quedan así de cerca. El límite es único y una sucesión convergente está acotada, así que una no acotada diverge. Las reglas de la suma, el producto y el cociente, el sándwich y las funciones continuas arman límites nuevos con piezas conocidas. Y los términos calculados nunca prueban un límite: lo prueba el $N$ que responde a cada $\varepsilon$, que también dice cuántos términos hacen falta para cada decimal.

## Pruébate

### Pruébate

- **¿En qué se diferencian una sucesión y su rango?**
  Respuesta: La sucesión es la lista ordenada con repeticiones; el rango es el conjunto de sus valores. $(-1)^n$ tiene infinitos términos y rango $\{-1,1\}$.
- **¿Qué elige el retador y qué responde el defensor en el juego ε-N?**
  Respuesta: El retador elige la tolerancia $\varepsilon$; el defensor responde con el índice $N$ desde el cual todos los términos quedan en la franja.
- **¿Cambia el límite si se modifican los primeros mil términos?**
  Respuesta: No: la convergencia depende solo de la cola; basta tomar $N$ mayor que mil.
- **¿Toda sucesión acotada converge?**
  Respuesta: No: $(-1)^n$ es acotada y diverge. Lo que vale es el recíproco: toda convergente es acotada.
- **¿Por qué $\frac{\operatorname{sen}n}{n}\to0$ aunque $\operatorname{sen}n$ no tenga límite?**
  Respuesta: Porque queda entre $-\frac1n$ y $\frac1n$, que tienden a 0, y el sándwich obliga.
- **¿Qué hace falta para pasar el límite adentro de $f$, es decir, $f(x_n)\to f(\lim x_n)$?**
  Respuesta: Que $f$ sea continua en el límite; con un salto, distintas sucesiones dan distintos resultados.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la notación $O$ grande y $o$ pequeña para sucesiones, y cómo se escribe con ella que $e-e_n$ se comporta como $\frac{e}{2n}$?
   Pista: busca «big O notation sequences asymptotic».
2. ¿Qué dice el teorema de Stolz-Cesàro y por qué se lo llama «la regla de L'Hôpital para sucesiones»?
   Pista: busca «Stolz–Cesàro theorem».
3. ¿Qué es la conjetura de Collatz y por qué no se sabe si toda sucesión de Collatz llega a 1?
   Pista: busca «Collatz conjecture 3n+1».
4. ¿Qué es el épsilon de máquina de la aritmética IEEE 754 y qué tiene que ver con el $\varepsilon$ de una definición de límite?
   Pista: busca «machine epsilon IEEE 754 double».
5. ¿Quién introdujo la notación $\varepsilon$-$N$ y cómo hablaban de límites Cauchy y Bolzano antes de Weierstrass?
   Pista: busca «history of the epsilon-delta definition Bolzano Cauchy Weierstrass».

## Para saber más

### Para saber más

- [Limit of a sequence](https://en.wikipedia.org/wiki/Limit_of_a_sequence) · definición, propiedades e historia, en inglés
- [OpenStax Calculus Volume 2, Sequences](https://openstax.org/books/calculus-volume-2/pages/5-1-sequences) · sucesiones, límites y el sándwich con ejercicios, libre, en inglés
- [SymPy: limits of sequences](https://docs.sympy.org/latest/modules/series/limitseq.html) · limit_seq y sus ejemplos, en inglés
- [OEIS](https://oeis.org/) · la enciclopedia de sucesiones de enteros: escribe los primeros términos y te dice cuál es
- [Desmos, calculadora gráfica](https://www.desmos.com/calculator) · para graficar los puntos (n,a_n) de una sucesión con una lista
- [Bernard Bolzano en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Bolzano/) · su vida y su trabajo sobre límites y continuidad, en inglés
