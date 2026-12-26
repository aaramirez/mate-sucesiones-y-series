---
titulo: "Series: sumas parciales y suma"
curso: "Sucesiones y series"
posicion: "Capítulo 04 de 10"
url: https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Series: sumas parciales y suma

*Sumar infinitos números no es una operación: es un límite. 1 + 1/2 + 1/4 + … da exactamente 2; 1 + 1/2 + 1/3 + … crece sin fin, aunque sus términos también se achican. Este capítulo define la suma de una serie como el límite de sus sumas parciales, resuelve la paradoja de Zenón con la serie geométrica, suma las telescópicas, demuestra con Oresme que la armónica diverge, encuentra la constante γ = 0,5772… escondida en su crecimiento y traduce el criterio de Cauchy a series.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Zenón y la flecha que nunca llega

Zenón de Elea, en el siglo V a. C., propuso varias paradojas sobre el movimiento que conocemos por Aristóteles. Una de ellas, la de la **dicotomía**, dice así: una flecha que vuela hacia un blanco a un metro primero tiene que recorrer la mitad, medio metro; después la mitad de lo que falta, un cuarto; después un octavo, y así sin fin. Son infinitas tareas, cada una con su tiempo. ¿Cómo puede la flecha completarlas todas y llegar?

> **Imagínalo así.** Tienes una pizza y te comes la mitad. Del resto te comes la mitad, y del resto otra vez la mitad. Nunca te comes «la última porción», porque siempre queda algo. Pero lo que queda es cada vez más chico: una octava parte, una dieciseisava, una milésima, una millonésima. Ninguna cantidad positiva, por pequeña que sea, sobrevive al proceso. Decir que te comiste la pizza entera es decir exactamente eso.

Después de $n$ saltos, la flecha recorrió

$$
S_n=\frac12+\frac14+\dots+\frac1{2^n}=1-\frac1{2^n},
$$

y le falta $1/2^n$. La paradoja confunde dos cosas: que el proceso tenga infinitos pasos y que no termine nunca de cubrir la distancia. Lo que falta tiende a $0$, así que $S_n\to1$, y eso, por definición, es lo que significa $\frac12+\frac14+\frac18+\dots=1$. Si además la flecha vuela a velocidad constante, el tiempo de cada salto es proporcional a su largo: los tiempos también suman una cantidad finita.

*Diagrama: **La flecha de Zenón.** Cada arco es un salto que cubre la mitad de lo que falta: $1/2$, $1/4$, $1/8$… Debajo, lo recorrido $S_n$ y lo que falta $1-S_n=1/2^n$ después de cada salto. Lo que falta nunca es cero, pero tiende a cero.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-diagrama-1))

> **Laboratorio interactivo: La flecha de Zenón: cada salto recorre la mitad de lo que falta; mira los segmentos llenar el intervalo y las sumas parciales acercarse a 1**
>
> Da saltos de a uno o anima. Arriba, el segmento de $0$ a $1$ m con un arco por salto; abajo, la posición $S_n$ después de $n$ saltos. Cambia la fracción $q$ que cubre cada salto: con $q=0{,}5$ es la paradoja original, y con cualquier otra fracción la flecha también llega a $1$. La lectura dice cuántos saltos hacen falta para quedar a menos de un milímetro y a menos del ancho de un átomo.
>
> Cada salto es más corto, pero no hay un último salto. La suma de todos, con infinitos sumandos, es exactamente 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-lab-3

## Sumas parciales y la suma de una serie

**Definición 4.1** (serie, sumas parciales y suma). Dada una sucesión $(a_n)_{n\ge1}$, la **serie** (*series*) $\sum_{n=1}^{\infty}a_n$ es la sucesión de sus **sumas parciales** (*partial sums*)

$$
S_n=\sum_{k=1}^{n}a_k=a_1+a_2+\dots+a_n .\tag{4.1}
$$

La serie **converge** (*converges*) si $(S_n)$ converge a un número $S$, que se llama la **suma** de la serie y se escribe $\sum_{n=1}^{\infty}a_n=S$. Si $(S_n)$ no converge, la serie **diverge** (*diverges*). En una serie convergente, el **resto** (*remainder*) es $R_n=S-S_n=\sum_{k=n+1}^{\infty}a_k$.

Una serie involucra dos sucesiones, y conviene no confundirlas: los términos $a_n$ y las sumas parciales $S_n$. Cada término es un escalón: $a_n=S_n-S_{n-1}$. Todo lo que el [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), el [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) y el [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html) probaron sobre sucesiones se aplica ahora a $(S_n)$.

*Diagrama: **Términos y sumas parciales.** Para $\sum1/2^n$: a la izquierda, las barras de los términos $a_n$, que tienden a $0$; a la derecha, la escalera de las sumas $S_n$, que tiende a $1$. Cada escalón de la derecha mide lo que la barra de la izquierda.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-diagrama-2))

**Ejemplo 4.2** (1 − 1 + 1 − 1 + …). Las sumas parciales son $1,0,1,0,\dots$, que no convergen: la serie diverge. Agrupar de dos maneras distintas parece dar dos sumas, $(1-1)+(1-1)+\dots=0$ y $1+(-1+1)+(-1+1)+\dots=1$. Las dos agrupaciones son series distintas, cuyas sumas parciales son subsucesiones de $(S_n)$; que una sucesión tenga subsucesiones con límites distintos es justamente la señal de que no converge ([cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html)). Esta serie se llama **serie de Grandi** (*Grandi's series*) y discutirla ocupó a matemáticos del siglo XVIII.

> **Laboratorio interactivo: Suma términos uno a uno de la geométrica y de la armónica y mira la suma parcial estabilizarse o seguir subiendo**
>
> Suma términos de a uno, de a diez o de a cien, o mueve el deslizador hasta $10\,000$. La curva azul son las sumas de $1+\tfrac12+\tfrac14+\dots$ y la naranja las de $1+\tfrac12+\tfrac13+\dots$; las punteadas son $y=2$ y $y=\ln n+\gamma$. Con la casilla, el eje $n$ pasa a escala logarítmica. La lectura da el último término sumado de cada serie y cuánto le falta a cada una.
>
> Los términos de las dos series se achican. Mira la diferencia: la azul deja de moverse en unos 20 términos; la naranja sigue subiendo aunque sumes miles.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-lab-1

En la computadora, las sumas parciales salen de una sola operación: `numpy.cumsum` devuelve el vector de todas las $S_n$ a partir del vector de los $a_n$. En SymPy, `Sum(a, (n, 1, oo))` representa la serie; `.doit()` intenta sumarla y `.is_convergent()` intenta decidir si converge. Así, `Sum(1/(n*(n+1)), (n, 1, oo)).doit()` devuelve `1` y `Sum(1/n, (n, 1, oo)).is_convergent()` devuelve `False`.

## La serie geométrica y su fórmula

La serie de Zenón es un caso de la más importante de todas. Como su fórmula se escribe mejor desde el exponente $0$, sus índices empiezan en $n=0$.

**Proposición 4.3** (serie geométrica). Para $r$ real, la **serie geométrica** (*geometric series*) $\sum_{n=0}^{\infty}r^n=1+r+r^2+\dots$ converge si y solo si $|r|<1$, y en ese caso

$$
\sum_{n=0}^{\infty}r^n=\frac{1}{1-r},\qquad R_N=\sum_{n=N+1}^{\infty}r^n=\frac{r^{N+1}}{1-r}.\tag{4.2}
$$

La idea: multiplicar la suma parcial por $r$ la corre un lugar, y al restar se cancela todo salvo dos términos.

**Demostración · [Proposición 4.3](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#s04-geom).** Sea $S_N=1+r+\dots+r^N$. Entonces $rS_N=r+r^2+\dots+r^{N+1}$, y restando, $(1-r)S_N=1-r^{N+1}$. Si $r\ne1$,

$$
S_N=\frac{1-r^{N+1}}{1-r}.
$$

Si $|r|<1$, $r^{N+1}\to0$ ([cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html)) y $S_N\to\frac1{1-r}$; el resto es $\frac1{1-r}-S_N=\frac{r^{N+1}}{1-r}$. Si $r=1$, $S_N=N+1\to\infty$. Si $|r|>1$, $|r^{N+1}|\to\infty$ y $(S_N)$ no está acotada. Si $r=-1$, $S_N$ alterna entre $1$ y $0$. En los tres últimos casos la serie diverge.

∎

Con un primer término $a$, $\sum_{n=0}^{\infty}ar^n=\frac{a}{1-r}$: **primer término sobre uno menos la razón**.

**Ejemplo 4.4** (0,999… = 1 y los decimales periódicos). $0{,}999\ldots=\frac9{10}+\frac9{100}+\dots=\dfrac{9/10}{1-1/10}=1$. No es «casi 1»: el decimal infinito es, por definición, la suma de la serie, y la suma es exactamente $1$. Del mismo modo, $0{,}272727\ldots=\dfrac{27/100}{1-1/100}=\dfrac{27}{99}=\dfrac{3}{11}$: todo decimal periódico es una fracción ([Sistemas numéricos](https://aaramirez.github.io/mate-numeros/09-decimales-y-aproximacion.html)).

*Diagrama: **$\tfrac14+\tfrac1{16}+\tfrac1{64}+\dots=\tfrac13$ sin palabras.** El cuadrado se divide en cuatro; el cuarto de abajo a la izquierda es azul y el de arriba a la derecha se vuelve a dividir igual. Cada forma de L tiene tres piezas iguales y una sola es azul: lo azul es un tercio del cuadrado.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-diagrama-3))

*Diagrama: **Todo depende de $|r|$.** Arriba, la suma $1/(1-r)$ en el tramo donde existe, con los valores en $r=-\tfrac12$ ($\tfrac23$), $r=\tfrac12$ ($2$) y $r=0{,}9$ ($10$). Abajo, el eje de la razón: verde entre $-1$ y $1$, donde converge; naranja afuera, donde diverge u oscila.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-diagrama-4))

**¿Cuántos términos para cada decimal?** El resto [(4.2)](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#eq:s04-geom) responde de manera exacta. Con $r=\tfrac12$, el resto después de sumar hasta $r^N$ es $2^{-N}$; para seis decimales, $|R_N|<0{,}5\cdot10^{-6}$, basta $N=21$: 22 términos. Cada decimal cuesta $\log_2 10\approx3{,}3$ términos. Con $r=0{,}9$ el resto es $10\cdot0{,}9^{N+1}$, y hacen falta 160 términos: unos 22 por decimal. Cuanto más cerca de $1$ está $|r|$, más cara es cada cifra, pero el costo por cifra es siempre el mismo número de términos. Esa es la marca de una serie geométrica, y el [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html) la usa como regla de medir.

> **Laboratorio interactivo: Mueve la razón r de la serie geométrica y mira cuándo converge y a qué valor**
>
> Mueve la razón $r$ entre $-1{,}5$ y $1{,}5$, o usa los botones, y elige hasta qué potencia sumar. La gráfica muestra las sumas parciales $S_N$ y, si $|r|<1$, la suma $1/(1-r)$ punteada; la barra de abajo marca dónde cae $r$. La lectura da $S_N$, la fórmula cerrada, el resto y cuántos términos hacen falta para seis decimales.
>
> Con r negativo las sumas saltan de un lado al otro de la suma; con r cerca de 1 llegan, pero tarde; con |r| ≥ 1 no llegan a ningún lado.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-lab-2

> **En la práctica.** **Perpetuidades, préstamos y fractales.** Un pago de $C$ al final de cada año, para siempre, con una tasa de interés $i$, vale hoy $\sum_{n\ge1}\frac{C}{(1+i)^n}=\frac{C}{i}$: es una geométrica de razón $\frac1{1+i}$, y es la fórmula de la **perpetuidad** (*perpetuity*) que usan los bancos para valorar bonos sin vencimiento. Las cuotas de un préstamo salen de la suma geométrica finita. Las anualidades se estudian en [Matemática financiera](https://aaramirez.github.io/mate-matematica-financiera/temario.html). En computación gráfica, el perímetro y el área de los fractales como el copo de Koch se calculan con series geométricas: el área converge y el perímetro, de razón $\tfrac43$, no.

## Series telescópicas

Hay pocas series cuyas sumas parciales tienen fórmula cerrada. Las geométricas son una familia; las telescópicas, la otra.

**Proposición 4.5** (serie telescópica). Si $a_n=b_n-b_{n+1}$ para una sucesión $(b_n)$, entonces $S_n=b_1-b_{n+1}$. La **serie telescópica** (*telescoping series*) $\sum a_n$ converge si y solo si $(b_n)$ converge, y en ese caso

$$
\sum_{n=1}^{\infty}(b_n-b_{n+1})=b_1-\lim_{n\to\infty}b_n .\tag{4.3}
$$

**Demostración · [Proposición 4.5](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#s04-telesc).** $S_n=(b_1-b_2)+(b_2-b_3)+\dots+(b_n-b_{n+1})$. Cada $-b_{k+1}$ se cancela con el $+b_{k+1}$ del paréntesis siguiente, y quedan $b_1-b_{n+1}$. Entonces $(S_n)$ converge si y solo si $(b_{n+1})$ converge, y el límite es $b_1-\lim b_n$.

∎

El nombre viene del catalejo plegable: los tubos se meten uno dentro de otro y del largo total queda solo el primero.

**Ejemplo 4.6** (1/(n(n + 1))). Como $\dfrac1{n(n+1)}=\dfrac1n-\dfrac1{n+1}$, con $b_n=\frac1n\to0$:

$$
\frac1{1\cdot2}+\frac1{2\cdot3}+\frac1{3\cdot4}+\dots=1,\qquad R_n=\frac1{n+1}.
$$

El resto es mucho más lento que el de una geométrica: para seis decimales, $\frac1{n+1}<0{,}5\cdot10^{-6}$ exige $n=2\,000\,000$ términos, y cada decimal más multiplica por $10$ el trabajo. Pietro Mengoli trató sumas como esta en 1650, y Leibniz usó la misma cancelación en 1672 para sumar los inversos de los números triangulares.

**Ejemplo 4.7** (una telescópica que diverge). $\ln\!\left(1+\frac1n\right)=\ln(n+1)-\ln n$, con $b_n=-\ln n$. Entonces $S_n=\ln(n+1)\to\infty$: la serie diverge, aunque sus términos tienden a $0$. Es la primera de varias series de este capítulo con esa propiedad.

*Diagrama: **La cancelación.** $S_4$ de $\sum\frac1{n(n+1)}$ escrita con paréntesis: los arcos verdes unen cada $-\tfrac12$ con el $+\tfrac12$ siguiente, y lo mismo con $\tfrac13$ y $\tfrac14$. Solo sobreviven el primero y el último: $S_4=1-\tfrac15$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-diagrama-5))

> **Laboratorio interactivo: Telescópica: mira cancelarse término a término 1/n − 1/(n + 1) hasta quedar solo el primero y el último**
>
> Elige la serie y cuántos términos escribir, y cancela los pares de a uno o todos juntos. La tira muestra la suma con paréntesis: lo cancelado queda tachado en verde, y lo que sobrevive, en naranja. La gráfica muestra las sumas parciales $S_n=b_1-b_{n+1}$ para $n$ hasta $40$. Compara $\frac1n-\frac1{n+1}$, que suma $1$, con $\ln(n+1)-\ln n$, que no suma nada.
>
> Cada paréntesis le resta al siguiente exactamente lo que este le suma. Después de cancelar, solo quedan el primer bₙ y el último.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-lab-4

Las telescópicas sirven también para **acotar**. Como $\frac1{k^2}<\frac1{k(k-1)}$ para $k\ge2$, las sumas de $\sum\frac1{n^2}$ quedan bajo $1+1=2$; el [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html) usó esa misma cota para probar que convergen, y el [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html) convierte la idea en el criterio de comparación.

## La serie armónica diverge: la demostración de Oresme

La **serie armónica** (*harmonic series*) es $\sum_{n=1}^{\infty}\frac1n=1+\frac12+\frac13+\dots$, y sus sumas parciales se escriben $H_n$. Sus términos tienden a $0$, y las sumas crecen tan despacio que una computadora no lo nota: $H_{1000}=7{,}49$ y $H_{1\,000\,000}=14{,}39$. Sin embargo, diverge.

**Teorema 4.8** (la serie armónica diverge (Oresme)). Para todo $k\ge0$, $H_{2^k}\ge1+\dfrac k2$. En consecuencia, $H_n\to\infty$ y la serie armónica diverge.

La idea, de Nicole Oresme hacia 1350: agrupar los términos en bloques que se duplican y acotar cada bloque por debajo con su término más chico.

**Demostración · [Teorema 4.8](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#s04-armonica).** Se agrupa

$$
H_{2^k}=1+\frac12+\left(\frac13+\frac14\right)+\left(\frac15+\dots+\frac18\right)+\dots+\left(\frac1{2^{k-1}+1}+\dots+\frac1{2^k}\right).
$$

El bloque $j$ (para $j=1,\dots,k$) tiene los $2^{j-1}$ términos desde $\frac1{2^{j-1}+1}$ hasta $\frac1{2^j}$, y cada uno es $\ge\frac1{2^j}$. Así, el bloque suma al menos $2^{j-1}\cdot\frac1{2^j}=\frac12$, y $H_{2^k}\ge1+\frac k2$.

Como $(H_n)$ es creciente y la subsucesión $(H_{2^k})$ no está acotada, $(H_n)$ no está acotada y tiende a $\infty$.

∎

*Diagrama: **Los bloques de Oresme.** Las barras son los términos $1/n$ para $n$ de $1$ a $16$, con un color por bloque. La punteada de cada bloque marca su término más chico: el bloque tiene tantos términos que, aun reemplazándolos todos por el más chico, suma $\tfrac12$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-diagrama-6))

> **Laboratorio interactivo: La demostración de Oresme: agrupa los términos de la armónica en bloques que suman al menos 1/2 y mira crecer la cota sin fin**
>
> Agrega bloques de a uno o anima hasta $20$ bloques (más de un millón de términos). A la izquierda, la suma real de cada bloque con la punteada en $\tfrac12$: ninguna barra baja de ahí. A la derecha, $H_{2^k}$ real (azul) y la cota $1+k/2$ (naranja). La lectura detalla el último bloque: cuántos términos tiene y por qué suma al menos $\tfrac12$.
>
> Cada bloque tiene el doble de términos que el anterior, y cada término es al menos el último del bloque: por eso ningún bloque baja de 1/2.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-lab-5

La cota de Oresme es generosa: para pasar de $10$ pide $2^{18}=262\,144$ términos, pero bastan $12\,367$. ¿Qué tan rápido crece entonces $H_n$? Como $\ln n$, y la diferencia tiene nombre propio.

**Proposición 4.9** (la constante de Euler-Mascheroni). La sucesión $d_n=H_n-\ln n$ es decreciente y positiva. Por lo tanto converge; su límite es la **constante de Euler-Mascheroni** (*Euler-Mascheroni constant*)

$$
\gamma=\lim_{n\to\infty}\left(1+\frac12+\dots+\frac1n-\ln n\right)=0{,}5772156649\ldots\tag{4.4}
$$

La idea: comparar cada término $\frac1k$ con el logaritmo $\ln(k+1)-\ln k$, que es casi lo mismo.

**Demostración · [Proposición 4.9](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#s04-gamma).** Para $x>0$, el teorema del valor medio ([Cálculo](https://aaramirez.github.io/mate-calculo/05-valor-medio.html)) aplicado a $\ln(1+t)$ en $[0,x]$ da $\ln(1+x)=\frac{x}{1+c}$ con $0<c<x$, de donde

$$
\frac{x}{1+x}<\ln(1+x)<x .
$$

*Decrece:* $d_n-d_{n+1}=\ln(n+1)-\ln n-\frac1{n+1}=\ln\!\left(1+\frac1n\right)-\frac1{n+1}>0$, por la desigualdad de la izquierda con $x=\frac1n$, ya que $\frac{1/n}{1+1/n}=\frac1{n+1}$.

*Es positiva:* por la desigualdad de la derecha, $\ln\!\left(1+\frac1k\right)<\frac1k$, y sumando de $k=1$ a $n$ (una telescópica), $\ln(n+1)<H_n$. Entonces $d_n>\ln(n+1)-\ln n>0$.

Una sucesión decreciente y acotada por abajo converge ([cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html)).

∎

Euler estudió esta constante en 1734 y Lorenzo Mascheroni publicó en 1790 un cálculo con muchas cifras. Así, $H_n\approx\ln n+\gamma$: con un millón de términos, $\ln10^6+\gamma=14{,}3927$, y la suma real es $14{,}392727$. Para que $H_n$ pase de $100$ hacen falta unos $e^{100-\gamma}\approx1{,}5\cdot10^{43}$ términos. Nadie sabe todavía si $\gamma$ es racional o irracional.

*Diagrama: **$H_n$ contra $\ln n$.** Con el eje $n$ en escala logarítmica: a la izquierda, $H_n$ (puntos) sigue de cerca a $\ln n+\gamma$ (naranja); a la derecha, la diferencia $H_n-\ln n$ baja de $1$ a $0{,}626$, $0{,}582$, $0{,}5777$… y se aplana sobre $\gamma$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-diagrama-7))

### Práctica (en la terminal): La armónica hasta un millón con NumPy

Vas a calcular con `numpy.cumsum` el primer millón de sumas parciales de la armónica, compararlas con $\ln n$ y repetir la cuenta en precisión simple. Trabaja en la carpeta `sucesiones` del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), con el entorno activado:

```
# Windows
cd $HOME\sucesiones
.venv\Scripts\activate

# macOS y Linux
cd ~/sucesiones
source .venv/bin/activate
```

1. Guarda este programa como `armonica.py` dentro de `sucesiones`.

```
"""Sumas parciales de la serie armónica comparadas con ln n.

Uso: python armonica.py   (guarda armonica.png)
"""
import math

import matplotlib
matplotlib.use("Agg")  # guarda un archivo, sin abrir ventana
import matplotlib.pyplot as plt
import numpy as np

N = 1_000_000
n = np.arange(1, N + 1)
H = np.cumsum(1.0 / n)        # H[k-1] = 1 + 1/2 + ... + 1/k
d = H - np.log(n)             # la diferencia H_n - ln n

for k in (10, 100, 1_000, 10_000, 100_000, 1_000_000):
    print(f"n = {k:>7}:  H_n = {H[k-1]:.6f}   ln n = {math.log(k):.6f}   H_n - ln n = {d[k-1]:.7f}")

print("la diferencia baja en cada paso:", bool(np.all(np.diff(d) < 0)))
print("primer n con H_n >= 10:", int(np.argmax(H >= 10)) + 1)

# La misma suma con números de 32 bits (float32)
H32 = np.cumsum(1.0 / n.astype(np.float32), dtype=np.float32)
print(f"en float32, H_n con n = 1000000: {H32[-1]:.6f}  (error {H32[-1] - H[-1]:+.4f})")

plt.figure(figsize=(8, 4))
plt.semilogx(n, d)
plt.axhline(0.5772156649, ls="--", lw=0.8)
plt.xlabel("n (escala logarítmica)")
plt.ylabel("H_n - ln n")
plt.grid(True)
plt.tight_layout()
plt.savefig("armonica.png", dpi=120)
print("listo: armonica.png")
```

2. Córrelo y abre `armonica.png`:

```
# Windows
python armonica.py

# macOS y Linux
python3 armonica.py
```

En esta máquina, la salida fue:

```
n =      10:  H_n = 2.928968   ln n = 2.302585   H_n - ln n = 0.6263832
n =     100:  H_n = 5.187378   ln n = 4.605170   H_n - ln n = 0.5822073
n =    1000:  H_n = 7.485471   ln n = 6.907755   H_n - ln n = 0.5777156
n =   10000:  H_n = 9.787606   ln n = 9.210340   H_n - ln n = 0.5772657
n =  100000:  H_n = 12.090146   ln n = 11.512925   H_n - ln n = 0.5772207
n = 1000000:  H_n = 14.392727   ln n = 13.815511   H_n - ln n = 0.5772162
la diferencia baja en cada paso: True
primer n con H_n >= 10: 12367
en float32, H_n con n = 1000000: 14.357358  (error -0.0354)
listo: armonica.png
```

**Qué observar:** la diferencia $H_n-\ln n$ baja en cada paso, como dice la [Proposición 4.9](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#s04-gamma), y se estabiliza cerca de $0{,}5772$, la constante de Euler-Mascheroni: con un millón de términos coincide en seis decimales con $\gamma+\frac1{2n}$. Un millón de términos solo llevan la suma a $14{,}39$. En `float32`, con unos siete dígitos significativos, la misma suma ya se equivoca en el segundo decimal: los términos chicos se pierden al sumarlos a un total grande.

> **En la práctica.** **La armónica que deja de crecer.** En aritmética de punto flotante de 32 bits (`float32` de la norma **IEEE 754**, *IEEE Standard for Floating-Point Arithmetic*, que fija cómo guardan los números reales casi todos los procesadores), sumar $1/n$ uno por uno detiene la suma armónica para siempre en $n=2\,097\,152=2^{21}$, con el valor $15{,}403683$: desde ahí, $1/n$ no supera la mitad de la distancia entre $15{,}4$ y el siguiente número representable, $2^{-20}$, y $H+\tfrac1n$ se redondea a $H$. La serie diverge en la matemática y converge en la máquina. Por eso las bibliotecas no suman ingenuamente: `math.fsum` de Python lleva la cuenta exacta de lo que el redondeo descarta, la **suma compensada de Kahan** (*Kahan summation*) guarda el error de cada paso en una variable aparte, y `numpy.sum` suma por pares, en árbol, para que el error crezca mucho más despacio que con `cumsum`.

## La condición necesaria: el término general tiende a cero, y por qué no basta

**Proposición 4.10** (condición necesaria de convergencia). Si $\sum a_n$ converge, entonces $a_n\to0$.

**Demostración · [Proposición 4.10](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#s04-necesaria).** Si $S_n\to S$, también $S_{n-1}\to S$, y $a_n=S_n-S_{n-1}\to S-S=0$.

∎

Leída al revés, es el primer filtro para cualquier serie: **si $a_n$ no tiende a $0$, la serie diverge**. Así, $\sum\frac{n}{2n+1}$ diverge porque sus términos tienden a $\tfrac12$, y $\sum(-1)^n$ diverge porque sus términos no tienen límite.

Pero la condición es solo necesaria. La armónica, $\sum\ln(1+\frac1n)$ y $\sum\frac1{\sqrt n}$ (con $S_n\ge n\cdot\frac1{\sqrt n}=\sqrt n$) tienen términos que tienden a $0$ y divergen. Que los términos se achiquen no alcanza: hace falta que se achiquen **lo bastante rápido**, y medir esa rapidez es el trabajo del [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html).

*Diagrama: **Por dónde empezar con una serie.** Primero, ¿$a_n\to0$? Si no, diverge. Si sí, todavía no se sabe nada: ¿es geométrica o telescópica? Entonces se suma con su fórmula. Si no, el camino sigue con los criterios del [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html) para términos positivos o del [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html) para series con signos. El criterio de Cauchy vale siempre, pero pide acotar bloques.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-diagrama-8))

## Linealidad y el criterio de Cauchy para series

Las series convergentes se suman y se multiplican por constantes como las sumas finitas.

**Proposición 4.11** (linealidad). Si $\sum a_n=A$ y $\sum b_n=B$, y $\alpha,\beta$ son números reales, entonces $\sum(\alpha a_n+\beta b_n)=\alpha A+\beta B$. Si $\sum a_n$ converge y $\sum b_n$ diverge, $\sum(a_n+b_n)$ diverge.

**Demostración · [Proposición 4.11](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#s04-lineal).** La suma parcial de $\sum(\alpha a_n+\beta b_n)$ es $\alpha S_n^{a}+\beta S_n^{b}$, que tiende a $\alpha A+\beta B$ por el álgebra de límites ([cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html)). Para la segunda parte: si $\sum(a_n+b_n)$ convergiera, $\sum b_n=\sum\bigl((a_n+b_n)-a_n\bigr)$ convergería por la primera.

∎

Dos series divergentes pueden sumar una convergente: $\sum1$ y $\sum(-1)$ divergen, y su suma término a término es $\sum0=0$. Y lo que no vale en general es reordenar ni agrupar libremente, como mostró la serie de Grandi; cuándo se puede es tema del [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html).

Para decidir si una serie converge sin conocer su suma, el [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html) ya tiene la herramienta: aplicada a las sumas parciales, $S_m-S_n=a_{n+1}+\dots+a_m$.

**Teorema 4.12** (criterio de Cauchy para series). La serie $\sum a_n$ converge si y solo si para todo $\varepsilon>0$ existe $N$ tal que

$$
|a_{n+1}+a_{n+2}+\dots+a_m|<\varepsilon\qquad\text{para todos }m>n\ge N.\tag{4.5}
$$

**Demostración · [Teorema 4.12](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#s04-cauchy-series).** La serie converge si y solo si $(S_n)$ converge, y por el criterio de Cauchy para sucesiones del [cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html), si y solo si $(S_n)$ es de Cauchy: para todo $\varepsilon>0$ hay $N$ con $|S_m-S_n|<\varepsilon$ para $m,n\ge N$. Con $m>n$, $S_m-S_n=a_{n+1}+\dots+a_m$; con $m=n$ la condición es trivial.

∎

En palabras: una serie converge si y solo si **los bloques lejanos suman poco**, por largos que sean. La condición necesaria es el caso de bloques de un solo término, $m=n+1$.

**Ejemplo 4.13** (la armónica falla el criterio). El bloque de $\frac1{n+1}$ a $\frac1{2n}$ tiene $n$ términos, cada uno $\ge\frac1{2n}$, así que suma al menos $\frac12$, por lejos que esté. Con $\varepsilon=\frac12$ no hay ningún $N$. Es una segunda demostración de que la armónica diverge, con la misma idea de Oresme.

**Ejemplo 4.14** (Σ sen n / n² converge). Los signos de $\operatorname{sen}n$ no siguen ningún patrón sencillo, pero el criterio no los necesita. Para $m>n$:

$$
\left|\sum_{k=n+1}^{m}\frac{\operatorname{sen}k}{k^2}\right|\le\sum_{k=n+1}^{m}\frac{1}{k^2}<\frac1n ,
$$

con la misma cota telescópica de antes. Dado $\varepsilon$, basta $N>1/\varepsilon$. La serie converge, aunque no sepamos sumarla. La idea de acotar por los valores absolutos se vuelve un criterio general en el [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html).

*Diagrama: **Los bloques lejanos.** A la izquierda, la escalera de $\sum\frac1{n^2}$; el bloque sombreado $a_9+\dots+a_{14}=S_{14}-S_8\approx0{,}049$ es chico, y los bloques más lejanos lo son más. A la derecha, la armónica: cada bloque de $\frac1{n+1}$ a $\frac1{2n}$ suma más de $\tfrac12$, y esas sumas suben hacia $\ln2$ en lugar de bajar a $0$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-diagrama-9))

Dos consecuencias que se usan todo el tiempo. Primera: **cambiar, agregar o quitar un número finito de términos no cambia si la serie converge** (sí cambia la suma), porque el criterio solo mira bloques desde algún $N$ en adelante. Segunda: en una serie convergente, el resto tiende a $0$, $R_n\to0$, porque $R_n=S-S_n$.

**El balance de cuántos términos por decimal**, para las series de este capítulo, queda así: en las geométricas cada decimal cuesta un número fijo de términos; en las de resto $\frac1n$, como la de Mengoli, cada decimal multiplica el trabajo por $10$; la armónica no tiene suma que aproximar. Para las series que buscan $e$, $\pi$ y $\ln2$, los [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html), [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html) y [cap. 10](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html) hacen la misma cuenta.

*Diagrama: **¿Cuántos términos para seis decimales?** Para cada serie, su resto después de $N$ términos, cuántos términos hacen falta para que sea menor que $0{,}5\cdot10^{-6}$ y cuánto cuesta cada decimal: $22$ términos para la geométrica de razón $\tfrac12$, $160$ para la de razón $0{,}9$, dos millones para $\sum\frac1{n(n+1)}$, y ninguno alcanza para la armónica.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html#04-diagrama-10))

## Ejercicios

**Ejercicio 4.1** ★☆☆. Aquiles corre a $10$ m/s y la tortuga a $1$ m/s, con $100$ m de ventaja. Aquiles tarda $10$ s en llegar a donde estaba la tortuga; en ese tiempo ella avanzó $10$ m, que él recorre en $1$ s, y así. Suma los tiempos con la serie geométrica y comprueba el resultado con la ecuación del encuentro.

**Pista.** Los tiempos son $10+1+0{,}1+\dots$: primer término $10$, razón $\frac1{10}$.

**Solución.** $\dfrac{10}{1-1/10}=\dfrac{100}{9}\approx11{,}11$ s. Con la ecuación: $10t=100+t$ da $t=\frac{100}9$. El encuentro ocurre a $\frac{1000}9\approx111{,}1$ m de la salida de Aquiles.

**Ejercicio 4.2** ★☆☆. Calcula $\sum_{n=1}^{\infty}\dfrac{3}{10^n}$ y escribe $0{,}454545\ldots$ como fracción irreducible.

**Pista.** Primer término sobre uno menos la razón; el período $45$ da razón $\frac1{100}$.

**Solución.** $\dfrac{3/10}{1-1/10}=\dfrac13$. Y $0{,}4545\ldots=\dfrac{45/100}{1-1/100}=\dfrac{45}{99}=\dfrac5{11}$.

**Ejercicio 4.3** ★☆☆. Suma $\sum_{n=1}^{\infty}\dfrac{1}{n(n+2)}$.

**Pista.** $\dfrac{1}{n(n+2)}=\dfrac12\left(\dfrac1n-\dfrac1{n+2}\right)$: aquí la cancelación salta un lugar.

**Solución.** $S_n=\frac12\left(1+\frac12-\frac1{n+1}-\frac1{n+2}\right)$, porque de los $\frac1k$ positivos solo sobreviven los dos primeros y de los negativos los dos últimos. El límite es $\frac12\cdot\frac32=\frac34$.

**Ejercicio 4.4** ★☆☆. Decide si convergen: $\sum\dfrac{n}{2n+1}$, $\sum\cos\dfrac1n$ y $\sum\dfrac{2^n+1}{3^n}$. Si converge, súmala.

**Pista.** Las dos primeras no pasan la condición necesaria. La tercera es la suma de dos geométricas (empieza en $n=1$).

**Solución.** La primera diverge: $a_n\to\frac12$. La segunda diverge: $\cos\frac1n\to1$. La tercera converge por linealidad: $\sum_{n\ge1}\left(\frac23\right)^n+\sum_{n\ge1}\left(\frac13\right)^n=2+\frac12=\frac52$.

**Ejercicio 4.5** ★★☆. ¿Cuántos términos de $\sum_{n=0}^{\infty}0{,}9^n$ hacen falta para que el resto sea menor que $0{,}5\cdot10^{-6}$? ¿Y de $\sum_{n=0}^{\infty}0{,}99^n$?

**Pista.** El resto después de sumar hasta $r^N$ es $\frac{r^{N+1}}{1-r}$. Despeja $N+1$ con logaritmos.

**Solución.** Con $r=0{,}9$: $10\cdot0{,}9^{N+1}<0{,}5\cdot10^{-6}$ da $N+1>\frac{\ln(5\cdot10^{-8})}{\ln0{,}9}\approx159{,}6$: $160$ términos. Con $r=0{,}99$: $100\cdot0{,}99^{N+1}<0{,}5\cdot10^{-6}$ da $N+1>\frac{\ln(5\cdot10^{-9})}{\ln0{,}99}\approx1901{,}8$: $1902$ términos. Acercar la razón a $1$ encarece cada decimal unas diez veces: de unos $22$ términos por decimal a unos $229$.

**Ejercicio 4.6** ★★☆. Demuestra que $\sum_{n=2}^{\infty}\ln\!\left(1-\dfrac1{n^2}\right)=-\ln2$.

**Pista.** $1-\frac1{n^2}=\frac{(n-1)(n+1)}{n^2}$, así que el término es $\bigl(\ln(n-1)-\ln n\bigr)-\bigl(\ln n-\ln(n+1)\bigr)$: la diferencia de dos telescópicas.

**Solución.** Sumando de $n=2$ a $N$, la primera telescópica da $\ln1-\ln N$ y la segunda $\ln2-\ln(N+1)$. Entonces $S_N=-\ln N-\ln2+\ln(N+1)=-\ln2+\ln\frac{N+1}{N}\to-\ln2$.

**Ejercicio 4.7** ★★☆. Usa la cota de Oresme para encontrar un $n$ con $H_n\ge10$ y otro con $H_n\ge20$. Compara con los valores verdaderos, $12\,367$ y unos $2{,}7\cdot10^{8}$.

**Pista.** $1+\frac k2\ge10$ si $k\ge18$.

**Solución.** $H_{2^{18}}=H_{262\,144}\ge10$ y, con $k\ge38$, $H_{2^{38}}\ge20$, con $2^{38}\approx2{,}7\cdot10^{11}$. La cota pide unas 21 veces más términos de los necesarios para $10$, y unas mil veces más para $20$: pierde un poco en cada bloque, porque cada bloque suma casi $\ln2\approx0{,}69$ y no $0{,}5$.

**Ejercicio 4.8** ★★★. Sea $(a_n)$ decreciente con $a_n\ge0$ y $\sum a_n$ convergente. Demuestra con el criterio de Cauchy que $n\,a_n\to0$. Deduce otra vez que la armónica diverge.

**Pista.** El bloque $a_{n+1}+\dots+a_{2n}$ tiene $n$ términos, todos $\ge a_{2n}$.

**Solución.** Dado $\varepsilon>0$, hay $N$ con $a_{n+1}+\dots+a_{2n}<\varepsilon$ si $n\ge N$. Como $(a_n)$ decrece, ese bloque es $\ge n\,a_{2n}$, así que $2n\,a_{2n}<2\varepsilon$. Para los índices impares, $(2n+1)a_{2n+1}\le(2n+1)a_{2n}\le\frac{2n+1}{2n}\cdot2\varepsilon\le3\varepsilon$. Entonces $n\,a_n\to0$. Para la armónica, $n\cdot\frac1n=1\not\to0$, así que no puede converger.

**Ejercicio 4.9** ★★★. Sean $(a_n)$ con $a_n\ge0$. Demuestra que si $\sum a_n$ converge, también converge $\sum a_n^2$, y que el recíproco es falso.

**Pista.** Por la condición necesaria, desde algún $N$ es $a_n\le1$, y entonces $a_n^2\le a_n$. Usa el criterio de Cauchy con los bloques desde $N$.

**Solución.** Hay $N_0$ con $a_n\le1$ para $n\ge N_0$, y ahí $a_n^2\le a_n$. Dado $\varepsilon$, el criterio de Cauchy para $\sum a_n$ da $N\ge N_0$ con $a_{n+1}+\dots+a_m<\varepsilon$ para $m>n\ge N$; entonces $a_{n+1}^2+\dots+a_m^2<\varepsilon$ también, y $\sum a_n^2$ converge. Recíproco falso: $\sum\frac1{n^2}$ converge ([cap. 3](https://aaramirez.github.io/mate-sucesiones-y-series/03-cauchy-y-limites-superiores.html)) y $\sum\frac1n$ no.

## Con la IA

### Prompt para la IA: Revisar mi suma telescópica

```
Voy a sumar una serie descomponiendo su término en fracciones simples y cancelando. No me des el resultado: revisa si la descomposición es correcta, cuántos términos sobreviven al principio y al final de $S_n$ y si tomé bien el límite. Empieza con $\sum_{n\ge1}\frac{1}{n(n+1)(n+2)}$.
```

### Prompt para la IA: ¿Converge o no?

```
Dame diez series, mezclando geométricas, telescópicas, series que no pasan la condición necesaria y series cuyos términos tienden a $0$ pero divergen. Para cada una pídeme que decida antes de calcular y que justifique con lo de este capítulo (fórmula, condición necesaria o criterio de Cauchy); corrige mi argumento, no solo la respuesta.
```

## La idea clave

Una serie converge si converge la sucesión de sus sumas parciales; que los términos se achiquen no alcanza. La geométrica converge exactamente cuando $|r|<1$, a $\frac1{1-r}$, con un resto que cuesta un número fijo de términos por decimal; las telescópicas se suman porque todo se cancela salvo el primero y el último; la armónica diverge porque sus bloques, que se duplican, suman cada uno al menos $\tfrac12$, y crece como $\ln n+\gamma$, con $\gamma=0{,}5772\ldots$ El criterio de Cauchy dice que una serie converge si y solo si sus bloques lejanos suman poco, y la condición necesaria, $a_n\to0$, es solo el caso de bloques de un término.

## Pruébate

### Pruébate

- **¿Qué es la suma de una serie?**
  Respuesta: El límite de la sucesión de sus sumas parciales $S_n=a_1+\dots+a_n$, si existe.
- **¿Cuándo converge $\sum_{n\ge0}r^n$ y a qué?**
  Respuesta: Si y solo si $|r|<1$, a $\frac1{1-r}$.
- **¿Cuánto vale $\sum_{n\ge1}\frac1{n(n+1)}$ y por qué?**
  Respuesta: $1$: es telescópica, $\frac1n-\frac1{n+1}$, y $S_n=1-\frac1{n+1}$.
- **¿Cómo agrupó Oresme los términos de la armónica?**
  Respuesta: En bloques de $1,2,4,8,\dots$ términos, que suman cada uno al menos $\tfrac12$.
- **Si $a_n\to0$, ¿la serie converge?**
  Respuesta: No necesariamente: la armónica tiene $a_n\to0$ y diverge. Si $a_n\not\to0$, en cambio, seguro diverge.
- **¿Qué dice el criterio de Cauchy para series?**
  Respuesta: Que converge si y solo si, para todo $\varepsilon>0$, los bloques $a_{n+1}+\dots+a_m$ con $m>n\ge N$ tienen valor absoluto menor que $\varepsilon$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué decía exactamente la paradoja de la flecha de Zenón, distinta de la de la dicotomía, y por qué algunos filósofos piensan que la serie geométrica no la resuelve del todo?
   Pista: busca «Zeno's paradoxes Stanford Encyclopedia of Philosophy».
2. ¿Qué es la sumación de Cesàro y qué «suma» le asigna a $1-1+1-1+\dots$?
   Pista: busca «Cesàro summation Grandi's series».
3. ¿Por qué no se sabe si $\gamma$ es irracional, y qué relación tiene con la función zeta y la función gamma?
   Pista: busca «Euler-Mascheroni constant open problem irrationality».
4. ¿Qué son los números armónicos generalizados y el problema de apilar bloques con el mayor voladizo posible?
   Pista: busca «book stacking problem harmonic series overhang».
5. ¿Cómo funciona por dentro el algoritmo de Shewchuk que usa `math.fsum`?
   Pista: busca «Shewchuk adaptive precision floating-point summation».

## Para saber más

### Para saber más

- [Harmonic series (mathematics)](https://en.wikipedia.org/wiki/Harmonic_series_%28mathematics%29) · divergencia, historia y la prueba de Oresme, en inglés
- [Geometric series](https://en.wikipedia.org/wiki/Geometric_series) · la fórmula, sus usos y su historia, en inglés
- [Euler's constant](https://en.wikipedia.org/wiki/Euler%27s_constant) · la constante γ, sus fórmulas y problemas abiertos, en inglés
- [Series and Their Convergence (OpenStax Calculus 2)](https://openstax.org/books/calculus-volume-2/pages/5-2-infinite-series) · sumas parciales, geométricas y telescópicas con ejercicios, en inglés
- [A002387 en la OEIS](https://oeis.org/A002387) · la On-Line Encyclopedia of Integer Sequences da el menor n con Hₙ ≥ k para cada k, en inglés
- [math.fsum](https://docs.python.org/3/library/math.html#math.fsum) · suma de punto flotante sin pérdida de precisión, en inglés
