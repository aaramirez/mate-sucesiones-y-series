---
titulo: "Series de Taylor: las funciones como polinomios infinitos"
curso: "Sucesiones y series"
posicion: "Capítulo 10 de 10"
url: https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Series de Taylor: las funciones como polinomios infinitos

*El polinomio de Taylor de Cálculo copia n derivadas y se equivoca en un resto. Si se copian todas, sale una serie, y la pregunta es si esa serie vuelve a dar la función. Para eˣ, sen x y cos x, sí, en toda la recta; para ln(1 + x), solo hasta x = 1; para e^(−1/x²), nunca, aunque la serie converja. Este capítulo lo decide con el resto, arma las series que usa toda la matemática, define con ellas la exponencial y el seno sin geometría, saca π/2 como el primer cero de una serie y termina calculando mil decimales de π con la fórmula de Machin.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html.

El material de Matemática está en proceso de curado: puede tener errores.

## De la fórmula de Taylor a la serie: cuándo el resto tiende a cero

En [Cálculo](https://aaramirez.github.io/mate-calculo/07-taylor.html) se construyó el polinomio de Taylor de grado $n$ de una función en un punto $a$,

$$
P_n(x)=\sum_{k=0}^{n}\frac{f^{(k)}(a)}{k!}(x-a)^k,
$$

y se probó la fórmula de Taylor con resto de Lagrange: si $f$ tiene $n+1$ derivadas entre $a$ y $x$,

$$
f(x)=P_n(x)+R_n(x),\qquad R_n(x)=\frac{f^{(n+1)}(c)}{(n+1)!}(x-a)^{n+1}\ \text{ para algún }c\text{ entre }a\text{ y }x .\tag{10.1}
$$

Allí $n$ era fijo. Si $f$ tiene derivadas de todos los órdenes, nada impide seguir subiendo $n$. Los polinomios $P_n(x)$ son entonces las sumas parciales de una serie de potencias, y la pregunta del capítulo es una sola: ¿esa serie converge a $f(x)$?

> **Imagínalo así.** Copiar las derivadas de una función en un punto es como copiar a un cantante escuchándolo solo durante un segundo: el tono, cómo sube, cómo se curva. Con algunas voces, ese segundo basta para reconstruir la canción entera; con otras, la copia suena bien al principio y se desafina lejos; y hay voces raras que en ese segundo están en silencio total y después cantan. Esas son las tres posibilidades de este capítulo.

**Definición 10.1** (serie de Taylor y función analítica). Si $f$ tiene derivadas de todos los órdenes en $a$, su **serie de Taylor** (*Taylor series*) en $a$ es

$$
\sum_{n=0}^{\infty}\frac{f^{(n)}(a)}{n!}(x-a)^n .
$$

Con $a=0$ se llama **serie de Maclaurin** (*Maclaurin series*). La función es **analítica** (*analytic*) en $a$ si su serie de Taylor converge a $f(x)$ en algún intervalo $(a-r,a+r)$ con $r>0$.

Las sumas parciales de la serie son los $P_n(x)$, y $f(x)-P_n(x)=R_n(x)$. De ahí sale el criterio, sin más cuentas.

**Proposición 10.2** (la serie da la función si y solo si el resto tiende a cero). La serie de Taylor de $f$ en $a$ converge a $f(x)$ si y solo si $R_n(x)\to0$ cuando $n\to\infty$.

**Demostración · [Proposición 10.2](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-criterio).** $P_n(x)\to f(x)$ equivale a $f(x)-P_n(x)\to0$, y esa diferencia es $R_n(x)$.

∎

El [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) dio la otra mitad del puente: si $f$ es la suma de **alguna** serie de potencias en un intervalo alrededor de $a$, esa serie es su serie de Taylor, porque los coeficientes son $f^{(n)}(a)/n!$. No hay dos series de potencias distintas para la misma función. Para usar el criterio hace falta un lema sobre factoriales.

**Lema 10.3** (el factorial le gana a toda potencia). Para todo número real $h$, $\dfrac{h^n}{n!}\to0$ cuando $n\to\infty$.

**Demostración · [Lema 10.3](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-fact).** La serie $\sum h^n/n!$ tiene radio infinito (ejemplo de cuatro radios del [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html)), así que converge en $h$, y los términos de una serie convergente tienden a $0$ ([cap. 4](https://aaramirez.github.io/mate-sucesiones-y-series/04-series-y-suma.html)).

∎

**Teorema 10.4** (derivadas uniformemente acotadas). Sea $I$ un intervalo que contiene a $a$. Si existe $M$ con $|f^{(n)}(t)|\le M$ para todo $n\ge0$ y todo $t\in I$, entonces la serie de Taylor de $f$ en $a$ converge a $f(x)$ para todo $x\in I$.

**Demostración · [Teorema 10.4](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-acotadas).** Por [(10.1)](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#eq:s10-lagrange), con $c$ entre $a$ y $x$ (y por lo tanto en $I$), $|R_n(x)|\le M\dfrac{|x-a|^{n+1}}{(n+1)!}$, que tiende a $0$ por el [Lema 10.3](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-fact). El [Proposición 10.2](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-criterio) termina la demostración.

∎

No siempre el resto tiende a cero. La serie de $\ln(1+x)$ en $0$, del [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html), es $x-\frac{x^2}{2}+\frac{x^3}{3}-\cdots$; en $x=2$ sus términos $2^n/n$ crecen sin límite. El logaritmo sigue tan tranquilo en $x=2$, pero su serie no lo alcanza.

> **Laboratorio interactivo: Sube el grado de la serie de Taylor de ln(1 + x) y mira que más allá de x = 1 no la alcanza nunca**
>
> Sube el grado $n$ y mueve el punto $x$ entre $-0{,}99$ y $3$. La curva azul es $\ln(1+x)$ y la naranja, el polinomio $P_n$. La franja verde marca $(-1,1]$, el intervalo de convergencia. La lectura da $P_n(x)$, el error y si el error baja o sube al agregar un término: dentro de la franja baja, aunque cerca de $x=1$ despacio; a la derecha de $1$, cada término nuevo lo empeora.
>
> Pon x = 1,2 y sube el grado: el error no baja, sube. Pon x = 0,9 y repite: baja, aunque despacio.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-lab-1

*Diagrama: **ln(1 + x) y sus polinomios de Taylor.** La curva $\ln(1+x)$ (azul) entre $-1$ y $3$, y $P_5$, $P_{10}$ y $P_{20}$ (naranja). Dentro de $(-1,1]$, sombreado en verde, se pegan a la curva; a la derecha de $x=1$ se abren hacia arriba y hacia abajo, cada vez más rápido al subir el grado.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-diagrama-3))

*Diagrama: **Tres destinos de una serie de Taylor.** De una función con todas sus derivadas en $a$ se forma la serie. Si el radio es $0$, la serie solo converge en $a$. Si es positivo, se mira el resto: si tiende a $0$, la serie es la función (analítica, como $e^x$ o $\operatorname{sen}x$); si no, converge a otra cosa, como pasa con $e^{-1/x^2}$, cuya serie es la función nula.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-diagrama-1))

## Las series de eˣ, sen x, cos x, ln(1 + x) y arctan x

Con el [Teorema 10.4](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-acotadas) y las series del [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html), las cinco series que más se usan quedan probadas en dos páginas.

**Teorema 10.5** (las series elementales)

$$
\begin{aligned}
e^x&=\sum_{n\ge0}\frac{x^n}{n!}=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\cdots, &&x\in\mathbb R,\\
\operatorname{sen}x&=\sum_{n\ge0}(-1)^n\frac{x^{2n+1}}{(2n+1)!}=x-\frac{x^3}{3!}+\frac{x^5}{5!}-\cdots, &&x\in\mathbb R,\\
\cos x&=\sum_{n\ge0}(-1)^n\frac{x^{2n}}{(2n)!}=1-\frac{x^2}{2!}+\frac{x^4}{4!}-\cdots, &&x\in\mathbb R,\\
\ln(1+x)&=\sum_{n\ge1}(-1)^{n+1}\frac{x^n}{n}=x-\frac{x^2}{2}+\frac{x^3}{3}-\cdots, &&-1<x\le1,\\
\arctan x&=\sum_{n\ge0}(-1)^n\frac{x^{2n+1}}{2n+1}=x-\frac{x^3}{3}+\frac{x^5}{5}-\cdots, &&-1\le x\le1.
\end{aligned}\tag{10.2}
$$

**Demostración · [Teorema 10.5](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-cinco).** *Exponencial.* Sea $x$ fijo e $I=[-|x|,|x|]$. Todas las derivadas de $e^t$ son $e^t$, y en $I$ valen a lo sumo $M=e^{|x|}$. El [Teorema 10.4](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-acotadas) da la serie en $x$, y $x$ era cualquiera.

*Seno y coseno.* Sus derivadas son $\pm\operatorname{sen}$ y $\pm\cos$, acotadas por $M=1$ en toda la recta. En $0$ valen $0,1,0,-1$ en ciclo para el seno y $1,0,-1,0$ para el coseno, lo que da los coeficientes.

*Logaritmo y arcotangente.* En $(-1,1)$ son las series obtenidas en el [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) integrando la geométrica término a término. En $x=1$ (y en $x=-1$ para la arcotangente) las series numéricas convergen por el criterio de Leibniz del [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html), y el teorema de Abel del [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) dice que su suma es el límite de la función, que es continua allí. Fuera de esos intervalos los términos no tienden a $0$, y en $x=-1$ la serie del logaritmo es menos la armónica.

∎

*Diagrama: **Las seis series de este capítulo.** Para $e^x$, $\operatorname{sen}x$, $\cos x$, $\ln(1+x)$, $\arctan x$ y $(1+x)^\alpha$: los primeros términos, el radio, el intervalo donde la serie es la función y la herramienta que lo prueba (derivadas acotadas, integrar la geométrica con Abel, o una ecuación diferencial).* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-diagrama-2))

**Observación 10.6** (el resto de Lagrange no siempre alcanza). Para $\ln(1+x)$, el resto de Lagrange es $R_n(x)=\dfrac{(-1)^n}{n+1}\Bigl(\dfrac{x}{1+c}\Bigr)^{n+1}$. Si $0\le x\le1$, el paréntesis es a lo sumo $1$ y $|R_n|\le\frac{1}{n+1}\to0$. Si $-1<x<-\frac12$, lo único que se sabe es $\frac{|x|}{1+c}<\frac{|x|}{1+x}$, que es mayor que $1$, y la cota no prueba nada. La serie igual converge a $\ln(1+x)$ allí; el camino del [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html), integrar la geométrica, lo prueba sin esa dificultad.

Para la exponencial, el resto en un $x$ fijo **sube antes de bajar**. La cota es $e^{|x|}|x|^{n+1}/(n+1)!$: el numerador multiplica por $|x|$ en cada paso y el denominador por $n+2$, así que mientras $n+2<|x|$ la cota crece. Con $x=5$, el factor $5^{n+1}/(n+1)!$ es máximo en $n=3$, donde vale $26$, y recién en $n=26$ la cota baja de $0{,}5\cdot10^{-6}$. Con $x=1$ alcanza $n=10$, como calculó Cálculo; con $x=10$ hacen falta $n=44$.

> **Laboratorio interactivo: Elige x y mira la cota del resto de eˣ subir primero y luego caer a cero al crecer n**
>
> Mueve $x$ entre $-10$ y $10$. Las barras, en escala logarítmica, son la cota de Lagrange $e^{\max(x,0)}|x|^{n+1}/(n+1)!$ para cada grado $n$ de $0$ a $50$, y los puntos, el error real $|e^x-P_n(x)|$. La línea verde es $0{,}5\cdot10^{-6}$. La lectura da el grado donde la cota es máxima, cuánto vale allí y el primer $n$ que garantiza seis decimales. Con $x$ negativo, mira la columna de la cota más baja: usa $e^c\le1$.
>
> El eje vertical es el exponente de 10: −6 significa 10⁻⁶. Mueve x hacia 10 y mira cómo la joroba crece y se corre a la derecha.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-lab-3

*Diagrama: **La joroba del resto de eˣ en x = 5.** Barras de $5^{n+1}/(n+1)!$ para $n$ de $0$ a $30$, en escala logarítmica: suben hasta $n=3$ (cerca de $26$) y luego caen cada vez más rápido. La línea verde es la tolerancia de seis decimales dividida por $e^5$; las barras la cruzan en $n=26$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-diagrama-4))

En la práctica, nadie suma la serie de $e^{10}$ desde $0$: se usa que $e^{10}=(e^{10/16})^{16}$, o se descuenta un múltiplo de $\ln2$, y la serie se suma con un argumento pequeño. Lo cuenta la última sección.

## La serie binomial (1 + x)ᵅ

El binomio de Newton da $(1+x)^m$ como suma finita si $m$ es natural. Newton se preguntó, hacia 1665, qué pasaba con exponentes fraccionarios, como $\sqrt{1+x}=(1+x)^{1/2}$. La respuesta es una serie que no termina.

**Definición 10.7** (coeficiente binomial generalizado). Para $\alpha$ real y $n\ge0$ entero,

$$
\binom{\alpha}{n}=\frac{\alpha(\alpha-1)(\alpha-2)\cdots(\alpha-n+1)}{n!},\qquad\binom{\alpha}{0}=1 .
$$

Si $\alpha$ es natural, coincide con el coeficiente combinatorio y vale $0$ para $n>\alpha$; si no, ningún coeficiente es $0$.

**Teorema 10.8** (serie binomial). Para todo $\alpha$ real y $|x|<1$,

$$
(1+x)^\alpha=\sum_{n\ge0}\binom{\alpha}{n}x^n=1+\alpha x+\frac{\alpha(\alpha-1)}{2}x^2+\cdots\tag{10.3}
$$

Si $\alpha$ es natural, la suma es finita y vale para todo $x$.

La idea: en lugar de acotar el resto, se prueba que la suma de la serie cumple la misma ecuación diferencial que $(1+x)^\alpha$, con el mismo valor inicial.

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-binomial).** Si $\alpha$ es natural, es el binomio de Newton. Si no, los coeficientes no se anulan y

$$
\left|\binom{\alpha}{n+1}\Big/\binom{\alpha}{n}\right|=\frac{|\alpha-n|}{n+1}\to1,
$$

así que el radio es $1$ ([cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html)). Sea $g(x)=\sum\binom{\alpha}{n}x^n$ en $(-1,1)$. Derivando término a término, el coeficiente de $x^n$ en $(1+x)g'(x)$ es

$$
(n+1)\binom{\alpha}{n+1}+n\binom{\alpha}{n}=(\alpha-n)\binom{\alpha}{n}+n\binom{\alpha}{n}=\alpha\binom{\alpha}{n},
$$

porque $(n+1)\binom{\alpha}{n+1}=(\alpha-n)\binom{\alpha}{n}$. Entonces $(1+x)g'=\alpha g$. Sea $h(x)=g(x)(1+x)^{-\alpha}$. Su derivada es

$$
h'(x)=(1+x)^{-\alpha-1}\bigl[(1+x)g'(x)-\alpha g(x)\bigr]=0,
$$

así que $h$ es constante en $(-1,1)$, igual a $h(0)=g(0)=1$. Es decir, $g(x)=(1+x)^\alpha$.

∎

En los extremos depende de $\alpha$: en $x=1$ la serie converge si y solo si $\alpha>-1$, y en $x=-1$, si y solo si $\alpha\ge0$ (la demostración usa los criterios del [cap. 5](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html) y la fórmula de Stirling para los coeficientes).

**Ejemplo 10.9** (√2 con la serie binomial). Con $\alpha=\frac12$: $\sqrt{1+x}=1+\frac{x}{2}-\frac{x^2}{8}+\frac{x^3}{16}-\frac{5x^4}{128}+\cdots$ En $x=1$ la serie converge a $\sqrt2$, pero muy despacio: con diez mil términos el error todavía es $1{,}4\cdot10^{-7}$. El truco es sacar un cuadrado conocido. Como $\left(\frac75\right)^2=\frac{49}{25}$ y $2=\frac{49}{25}\cdot\frac{50}{49}$,

$$
\sqrt2=\frac75\Bigl(1+\frac1{49}\Bigr)^{1/2} .
$$

Ahora $x=\frac1{49}$ y cada término gana casi dos decimales: con 3 términos, $1{,}41421283$ (error $7{,}3\cdot10^{-7}$); con 5, $1{,}4142135622$ (error $1{,}3\cdot10^{-10}$); con 7, el error es $3\cdot10^{-14}$. El método de Herón del [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) duplica las cifras en cada paso y sigue siendo más rápido, pero la serie no necesita dividir.

> **Laboratorio interactivo: Mueve el exponente α de la serie binomial y mira cuándo se corta en un polinomio y cuándo solo converge en (−1, 1)**
>
> Mueve $\alpha$ entre $-3$ y $5$ (los botones saltan a valores enteros y a $\frac12$) y el grado $n$. La curva azul es $(1+x)^\alpha$ entre $-1$ y $2$; la naranja, el polinomio de grado $n$. Abajo, las barras de los coeficientes $\binom{\alpha}{k}$. Con $\alpha$ natural, las barras se cortan después de $k=\alpha$ y el polinomio coincide con la función en toda la gráfica; si no, las barras siguen y el polinomio se despega a la derecha de $x=1$. La lectura dice qué pasa en cada extremo.
>
> Con α natural, las barras se cortan y el polinomio es exactamente la función, en toda la gráfica. Con cualquier otro α, a la derecha de x = 1 el polinomio se escapa.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-lab-4

*Diagrama: **Los coeficientes binomiales para tres exponentes.** Barras de $\binom{\alpha}{k}$ para $k$ de $0$ a $8$. Con $\alpha=3$: $1,3,3,1$ y después ceros, un polinomio. Con $\alpha=\frac12$: $1;\ 0{,}5;\ -0{,}125;\ 0{,}0625;\dots$, con signos alternados y tamaño que baja lento. Con $\alpha=-1$: $1,-1,1,-1,\dots$, la geométrica de $1/(1+x)$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-diagrama-5))

## Una función que no es su serie de Taylor: e^(−1/x²)

Hasta aquí, cada vez que la serie de Taylor convergía, convergía a la función. No es una ley. Cauchy dio el contraejemplo que todo curso de análisis repite.

**Definición 10.10** (la función de Cauchy)

$$
f(x)=\begin{cases}e^{-1/x^2}, & x\ne0,\\ 0, & x=0.\end{cases}
$$

Cerca de $0$ esta función es increíblemente plana: $f(0{,}5)=e^{-4}\approx0{,}018$, $f(0{,}2)=e^{-25}\approx1{,}4\cdot10^{-11}$ y $f(0{,}1)=e^{-100}\approx3{,}7\cdot10^{-44}$. Tan plana que todas sus derivadas en $0$ son $0$.

**Lema 10.11** (la forma de las derivadas). Para $x\ne0$ y cada $n\ge0$, $f^{(n)}(x)=p_n(1/x)\,e^{-1/x^2}$, donde $p_n$ es un polinomio.

**Demostración · [Lema 10.11](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-forma-deriv).** Por inducción. Con $n=0$, $p_0=1$. Si $f^{(n)}(x)=p_n(1/x)e^{-1/x^2}$, la regla de la cadena da

$$
f^{(n+1)}(x)=\Bigl[-\frac{1}{x^2}p_n'\Bigl(\frac1x\Bigr)+\frac{2}{x^3}p_n\Bigl(\frac1x\Bigr)\Bigr]e^{-1/x^2},
$$

y el corchete es $p_{n+1}(1/x)$ con $p_{n+1}(u)=-u^2p_n'(u)+2u^3p_n(u)$, otro polinomio.

∎

**Proposición 10.12** (todas las derivadas en 0 son nulas). $f$ tiene derivadas de todos los órdenes en $\mathbb R$ y $f^{(n)}(0)=0$ para todo $n$. Su serie de Maclaurin es la serie nula, que converge en toda la recta, y coincide con $f$ solo en $x=0$.

La idea: cerca de $0$, $e^{-1/x^2}$ tiende a $0$ más rápido que cualquier potencia de $x$, y eso aplasta el polinomio $p_n(1/x)$.

**Demostración · [Proposición 10.12](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-cauchy).** Primero, para cada $k\ge0$, $\lim_{x\to0}x^{-k}e^{-1/x^2}=0$: con $t=1/x^2\to\infty$, la expresión es, en valor absoluto, $t^{k/2}e^{-t}$, y la exponencial le gana a cualquier potencia (regla de L'Hôpital, [Cálculo](https://aaramirez.github.io/mate-calculo/05-valor-medio.html)). Como $p_n(1/x)$ es una combinación de potencias $x^{-k}$, también $p_n(1/x)e^{-1/x^2}\to0$.

Ahora la inducción. $f(0)=0$. Si $f^{(n)}(0)=0$, entonces

$$
f^{(n+1)}(0)=\lim_{h\to0}\frac{f^{(n)}(h)-0}{h}=\lim_{h\to0}\frac1h\,p_n\Bigl(\frac1h\Bigr)e^{-1/h^2}=0,
$$

porque $\frac1hp_n(\frac1h)$ es otro polinomio en $1/h$. Así existen todas las derivadas en $0$ y valen $0$; fuera de $0$ existen por el [Lema 10.11](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-forma-deriv). La serie de Maclaurin tiene todos los coeficientes nulos, y como $f(x)>0$ para $x\ne0$, solo coincide con $f$ en el origen.

∎

Es el tercer destino de la figura 1: la serie converge, pero a otra función. Por eso «infinitamente derivable» y «analítica» son cosas distintas: $f$ es de clase $C^\infty$ y no es analítica en $0$.

> **Laboratorio interactivo: La función e^(−1/x²) y su serie de Taylor en cero, que es la función nula: haz zoom en el origen**
>
> Mueve el zoom para mirar la ventana $[-L,L]$ con $L$ de $2$ a $0{,}05$; la escala vertical se ajusta sola. La curva azul es $e^{-1/x^2}$ y la naranja, su serie de Taylor en $0$, la recta $y=0$. Mueve el punto $x$ y lee el valor de la función: positivo siempre, y más pequeño que cualquier potencia de $x$. La lectura lo compara con $x^{10}$ y $x^{20}$ para mostrar que la función se aplasta antes.
>
> Achica la ventana: la escala vertical se vuelve astronómicamente fina y la curva sigue teniendo la misma forma de valle aplastado. Nunca deja de ser positiva fuera de 0, y su serie de Taylor nunca deja de ser 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-lab-2

*Diagrama: **La función de Cauchy y su serie nula.** La curva $e^{-1/x^2}$ entre $-3$ y $3$, que se acerca a $1$ lejos del origen y se aplasta contra el eje cerca de $0$. Un recuadro amplía $[-0{,}3;\,0{,}3]$ con la escala vertical multiplicada por mil: la curva sigue pegada al eje. Su serie de Maclaurin es la recta $y=0$, en naranja.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-diagrama-6))

> **En la práctica.** **Funciones que se apagan suavemente.** Pegando dos copias de la función de Cauchy se obtiene una **función meseta** (*bump function*): vale $0$ fuera de un intervalo, es positiva adentro y tiene todas las derivadas. Se usan para suavizar sin modificar nada lejos: los **mollificadores** (*mollifiers*) del análisis, las transiciones suaves en el diseño de trayectorias de robots y las particiones de la unidad de la geometría diferencial. Ninguna puede ser analítica: una función analítica que se anula en un intervalo se anula en todo su dominio conexo, como estudia [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html).

## Definir la exponencial y las funciones trigonométricas con series

En la escuela, el seno se define con triángulos y la exponencial con potencias. Las dos definiciones tienen huecos: ¿qué es $2^{\sqrt2}$?, ¿qué es un ángulo sin medir arcos? El análisis los cierra al revés: **define** las funciones con sus series y prueba las propiedades.

**Definición 10.13** (exponencial, seno y coseno por series). Para todo $x$ real,

$$
E(x)=\sum_{n\ge0}\frac{x^n}{n!},\qquad S(x)=\sum_{n\ge0}(-1)^n\frac{x^{2n+1}}{(2n+1)!},\qquad C(x)=\sum_{n\ge0}(-1)^n\frac{x^{2n}}{(2n)!} .
$$

Las tres series tienen radio infinito (criterio de la razón).

**Proposición 10.14** (lo que se deduce de las series). (a) $E'=E$, $S'=C$, $C'=-S$, con $E(0)=C(0)=1$ y $S(0)=0$. (b) $E(x+y)=E(x)E(y)$ para todo $x,y$; en particular $E(x)>0$ y $E(-x)=1/E(x)$. (c) $S(x)^2+C(x)^2=1$ para todo $x$.

**Demostración · [Proposición 10.14](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-props).** (a) Derivando término a término ([cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html)): $E'(x)=\sum_{n\ge1}\frac{nx^{n-1}}{n!}=\sum_{n\ge1}\frac{x^{n-1}}{(n-1)!}=E(x)$; las otras dos, igual.

(b) Se fija $y$ y se define $\varphi(x)=E(x)E(y-x)$. Por (a), $\varphi'(x)=E(x)E(y-x)-E(x)E(y-x)=0$, así que $\varphi$ es constante: $\varphi(x)=\varphi(0)=E(y)$. Cambiando $y$ por $x+y$ se obtiene $E(x)E(y)=E(x+y)$. Con $y=-x$, $E(x)E(-x)=E(0)=1$, así que $E$ no se anula; como es continua y $E(0)=1$, es positiva.

(c) La derivada de $S^2+C^2$ es $2SC-2CS=0$, y en $0$ vale $1$.

∎

Con (b), $E(n)=E(1)^n$ y $E(p/q)^q=E(p)=E(1)^p$: en los racionales, $E$ es la potencia del número

$$
e=E(1)=\sum_{n\ge0}\frac{1}{n!} .
$$

Para un irracional, $e^x$ se **define** como $E(x)$, y el problema de $2^{\sqrt2}$ desaparece: $2^{\sqrt2}=E(\sqrt2\ln2)$, con $\ln$ la inversa de $E$. El [cap. 2](https://aaramirez.github.io/mate-sucesiones-y-series/02-monotonas-y-el-numero-e.html) definió $e$ como el límite de $(1+1/n)^n$; es el mismo número, porque $(1+1/n)^n=E\bigl(n\ln(1+1/n)\bigr)$ y, por la serie del logaritmo, $n\ln(1+1/n)=1-\frac1{2n}+\frac1{3n^2}-\cdots\to1$.

Falta lo más sorprendente: el número $\pi$, que en la escuela es la razón entre la circunferencia y el diámetro, sale de la serie de $C$ sin dibujar ningún círculo.

**Teorema 10.15** (π/2 es el primer cero positivo del coseno). La función $C$ tiene un único cero en $(0,2)$, y ese es su menor cero positivo. Se **define** $\pi$ como el doble de ese cero. Además, $\sqrt2<\pi/2<\sqrt{6-2\sqrt3}$, es decir, $2{,}828<\pi<3{,}185$.

La idea: para $0<x\le2$ la serie de $C$ es alternada con términos que bajan, así que queda atrapada entre dos sumas parciales; la de abajo es positiva hasta $\sqrt2$ y la de arriba es negativa en $2$.

**Demostración · [Teorema 10.15](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-pi).** Sea $0<x\le2$. Los términos $b_n=x^{2n}/(2n)!$ cumplen $b_{n+1}/b_n=\frac{x^2}{(2n+1)(2n+2)}\le\frac{4}{12}<1$ para $n\ge1$: desde $b_1$ decrecen estrictamente. Por el argumento de Leibniz del [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html), la cola $b_1-b_2+b_3-\cdots$ queda estrictamente entre $b_1-b_2$ y $b_1$, y entonces

$$
1-\frac{x^2}{2}<C(x)<1-\frac{x^2}{2}+\frac{x^4}{24},\qquad0<x\le2 .\tag{10.4}
$$

*Hay un cero.* En $x=2$, la cota de arriba da $C(2)<1-2+\frac{16}{24}=-\frac13<0$, y $C(0)=1>0$. Por el teorema de Bolzano ([Cálculo](https://aaramirez.github.io/mate-calculo/03-continuidad.html)), $C$ se anula en $(0,2)$.

*Es único.* Con el mismo argumento para $S$, cuyos términos $x^{2n+1}/(2n+1)!$ decrecen desde $n=0$ si $0<x\le2$, se obtiene $S(x)>x-\frac{x^3}{6}>0$. Entonces $C'=-S<0$ en $(0,2]$: $C$ es estrictamente decreciente allí y tiene un solo cero, llamado $\pi/2$. Como $C(x)>0$ en $[0,\pi/2)$, es el menor cero positivo.

*Dónde está.* Si $0<x\le\sqrt2$, la cota de abajo da $C(x)>1-\frac{x^2}{2}\ge0$, así que $\pi/2>\sqrt2$. El polinomio $1-\frac{x^2}{2}+\frac{x^4}{24}$ se anula en $x_0=\sqrt{6-2\sqrt3}\approx1{,}5925$, y la cota de arriba da $C(x_0)<0$; como $C$ decrece, $\pi/2<x_0$.

∎

*Diagrama: **π/2 atrapado entre dos parábolas.** Entre $0$ y $2$, la curva $C(x)$ (azul) entre $1-x^2/2$ (abajo, naranja) y $1-x^2/2+x^4/24$ (arriba, morada). La primera corta el eje en $\sqrt2\approx1{,}414$; la segunda, en $1{,}5925$. El cero de $C$, $\pi/2\approx1{,}5708$, queda en ese tramo. En $x=2$, la cota de arriba ya vale $-1/3$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-diagrama-8))

¿Por qué este $\pi$ es el de la circunferencia? Por (c), el punto $(C(t),S(t))$ recorre el círculo de radio $1$, y su velocidad es $\sqrt{C'(t)^2+S'(t)^2}=\sqrt{S^2+C^2}=1$: avanza una unidad de arco por unidad de $t$. Con las fórmulas de la suma, que se prueban como la (b), se ve que $C(t+\frac\pi2)=-S(t)$ y $S(t+\frac\pi2)=C(t)$, así que el punto da una vuelta completa exactamente cuando $t$ recorre $2\pi$. La longitud de la circunferencia es $2\pi$.

*Diagrama: **Las funciones elementales construidas desde cero.** Tres series de radio infinito definen $E$, $S$ y $C$. Derivar término a término da $E'=E$, $S'=C$, $C'=-S$. De ahí salen $E(x+y)=E(x)E(y)$, que define $e=E(1)$ y las potencias reales, y $S^2+C^2=1$, que pone el punto $(C,S)$ sobre el círculo. El primer cero positivo de $C$ define $\pi/2$, y con él, el período $2\pi$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-diagrama-7))

Cada suma parcial de $C$ es un polinomio, y su primer cero positivo se acerca a $\pi/2$ al subir el grado. El de $1-\frac{x^2}{2}$ es $\sqrt2=1{,}414\ldots$; con grado 4, $1{,}5925$; con grado 6, $1{,}56991$; con grado 10, $1{,}5707959$, a $4{,}7\cdot10^{-7}$ de $\pi/2=1{,}5707963\ldots$

> **Laboratorio interactivo: Suma términos de la serie de cos x y mira dónde cruza cero por primera vez: π/2 sale de la serie, sin geometría**
>
> Agrega términos de a uno a la suma parcial de $C(x)=1-\frac{x^2}{2!}+\frac{x^4}{4!}-\cdots$ entre $0$ y $4$. La curva naranja es la suma parcial, la azul tenue es la suma completa y el punto rosa marca el primer cero positivo de la suma parcial, hallado por bisección. La lectura da ese cero, el doble (una aproximación de $\pi$) y cuántas cifras de $\pi$ acierta. Activa el cerco [(10.4)](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#eq:s10-cerco) para ver las dos cotas de la demostración.
>
> Con un término no hay cero; con dos, el cero es √2; con cada término nuevo el punto rosa se acerca a π/2 = 1,5707963…
>
> Se usa en la página: https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-lab-5

## Calcular π y e con muchas cifras

El hilo del curso termina aquí: calcular $e$ y $\pi$ con sumas que no terminan, y saber cuántos términos hacen falta por cada decimal.

**El número e.** La serie $e=\sum1/k!$ converge muy rápido, y su resto se acota con una geométrica: después de sumar de $k=0$ a $k=n$,

$$
\begin{aligned}
0<e-\sum_{k=0}^{n}\frac1{k!}&=\frac{1}{(n+1)!}\Bigl(1+\frac{1}{n+2}+\frac{1}{(n+2)(n+3)}+\cdots\Bigr)\\
&<\frac{1}{(n+1)!}\cdot\frac{n+2}{n+1}<\frac{1}{n!\,n} .
\end{aligned}\tag{10.5}
$$

Con 10 términos ($n=9$) la suma es $2{,}7182815\ldots$ y la cota, $1/(9!\cdot9)\approx3{,}1\cdot10^{-7}$: seis decimales seguros, $e=2{,}718281\ldots$ Cada término nuevo divide el error por $n+1$, así que los decimales por término **aumentan**: mil decimales de $e$ piden unos 450 términos, porque $450!\approx10^{1000}$. La misma cota prueba que $e$ es irracional (ejercicio 8).

**El número π.** La serie de Leibniz $\frac\pi4=1-\frac13+\frac15-\cdots$ del [cap. 6](https://aaramirez.github.io/mate-sucesiones-y-series/06-convergencia-absoluta.html) es la de $\arctan1$, en el borde del intervalo, y por eso es lentísima. La idea de John Machin, en 1706, fue escribir $\pi/4$ con arcotangentes de números pequeños, donde la serie [(10.2)](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#eq:s10-cinco) vuela.

**Proposición 10.16** (fórmula de Machin)

$$
\frac{\pi}{4}=4\arctan\frac15-\arctan\frac1{239} .\tag{10.6}
$$

**Demostración · [Proposición 10.16](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-machin).** Sea $a=\arctan\frac15$. Con la fórmula $\tan2u=\frac{2\tan u}{1-\tan^2u}$: $\tan2a=\frac{2/5}{24/25}=\frac{5}{12}$ y $\tan4a=\frac{10/12}{119/144}=\frac{120}{119}$. Con la de la resta, $\tan\bigl(4a-\frac\pi4\bigr)=\dfrac{\frac{120}{119}-1}{1+\frac{120}{119}}=\dfrac{1}{239}$. Como $\tan4a$ es apenas mayor que $1$, $4a-\frac\pi4$ está en $(0,\frac\pi2)$, donde la tangente es inyectable, y entonces $4a-\frac\pi4=\arctan\frac1{239}$.

∎

Con Leibniz, el error después de $N$ términos de $\arctan\frac1q$ es menor que el primer término omitido, $\frac{1}{(2N+1)\,q^{2N+1}}$. Para $q=5$, cada término divide el error por $25$: unos $\log_{10}25\approx1{,}4$ decimales por término. Para $q=239$, por $239^2=57\,121$: unos $4{,}76$ decimales por término. Machin calculó cien decimales a mano; en 1873 William Shanks publicó 707 con la misma fórmula, de los cuales solo los primeros 527 resultaron correctos.

### Práctica (en la terminal): Mil decimales de π con la fórmula de Machin y mpmath

Vas a sumar las dos series de arcotangente de [(10.6)](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#eq:s10-machin) con la aritmética de precisión arbitraria de `mpmath` (viene con SymPy) y a contar los términos. Trabaja en la carpeta `sucesiones` del [cap. 1](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html), con el entorno activado:

```
# Windows
cd $HOME\sucesiones
.venv\Scripts\activate

# macOS y Linux
cd ~/sucesiones
source .venv/bin/activate
```

1. Guarda este programa como `machin.py` dentro de `sucesiones`.

```
"""Mil decimales de pi con la fórmula de Machin y mpmath.

Uso: python machin.py
"""
import time
from mpmath import mp, mpf

DECIMALES = 1000
mp.dps = DECIMALES + 10  # diez cifras de guarda contra el redondeo

def arctan_inv(q):
    """arctan(1/q) = 1/q - 1/(3 q^3) + 1/(5 q^5) - ...; devuelve la suma y los términos usados."""
    tol = mpf(10) ** (-(DECIMALES + 5))
    potencia = mpf(1) / q  # 1/q^(2k+1)
    suma, k = mpf(0), 0
    while potencia / (2 * k + 1) > tol:
        suma += (-1) ** k * potencia / (2 * k + 1)
        potencia /= q * q
        k += 1
    return suma, k

inicio = time.perf_counter()
a, na = arctan_inv(5)
b, nb = arctan_inv(239)
pi_machin = 4 * (4 * a - b)
segundos = time.perf_counter() - inicio

texto = mp.nstr(pi_machin, DECIMALES + 1, strip_zeros=False)
print("primeras cifras:", texto[:52])
print("últimas cifras: ", texto[-50:])
print(f"términos de arctan(1/5):   {na}  ({DECIMALES / na:.2f} decimales por término)")
print(f"términos de arctan(1/239): {nb}  ({DECIMALES / nb:.2f} decimales por término)")
print("diferencia con mp.pi:", mp.nstr(abs(pi_machin - mp.pi), 3))
print(f"tiempo: {segundos:.3f} s")
```

2. Córrelo:

```
# Windows
python machin.py

# macOS y Linux
python3 machin.py
```

En esta máquina, la salida fue:

```
primeras cifras: 3.14159265358979323846264338327950288419716939937510
últimas cifras:  18577805321712268066130019278766111959092164201989
términos de arctan(1/5):   717  (1.39 decimales por término)
términos de arctan(1/239): 211  (4.74 decimales por término)
diferencia con mp.pi: 1.02e-1005
tiempo: 0.010 s
```

**Qué observar:** la serie de $\arctan\frac15$ necesitó 717 términos para mil decimales, $1{,}39$ por término, justo $\log_{10}25$; la de $\arctan\frac1{239}$, solo 211, con $4{,}74$ por término. La diferencia con `mp.pi`, del orden de $10^{-1005}$, está por debajo de los decimales pedidos gracias a las cifras de guarda. Prueba con `DECIMALES = 10000`: los términos se multiplican por diez, pero cada uno cuesta más, porque los números tienen diez veces más cifras.

Los récords modernos no usan Machin. La **fórmula de Chudnovsky** (*Chudnovsky formula*), publicada por los hermanos David y Gregory Chudnovsky en 1988 a partir de series de Ramanujan, es una serie para $1/\pi$ cuyos términos dividen el error por unos $1{,}5\cdot10^{14}$: cerca de **14 decimales por término**. Es la que usa `mpmath` para `mp.pi` y la que usa **y-cruncher**, el programa de Alexander Yee con el que se batieron todos los récords recientes; el último que registra su página es de 314 billones de cifras ($314\cdot10^{12}$), en noviembre de 2025. Para esos tamaños, lo difícil ya no es la serie sino multiplicar números gigantes (con la transformada rápida de Fourier) y guardar los resultados intermedios en disco.

*Diagrama: **Decimales por término.** Barras en escala logarítmica para seis series: Leibniz para $\pi/4$ (unos $6\cdot10^{-6}$, porque seis decimales piden del orden de $10^6$ términos), $\sum1/(k2^k)$ para $\ln2$ (0,3), $\arctan\frac15$ (1,4), la serie de factoriales para $e$ (unos 2,2 en promedio hasta mil cifras, y creciendo), $\arctan\frac1{239}$ (4,8) y Chudnovsky (14,2).* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-diagrama-9))

> **En la práctica.** **Cómo calcula `exp` una biblioteca.** La función `math.exp` de Python llama a la `libm` del sistema, que no suma la serie con $x$ grande. Primero **reduce el argumento** (*argument reduction*): escribe $x=k\ln2+r$ con $k$ entero y $|r|\le\frac12\ln2\approx0{,}347$, de modo que $e^x=2^k\,e^r$, y multiplicar por $2^k$ es solo cambiar el exponente del número de punto flotante. Después evalúa $e^r$ con un polinomio: con $|r|\le0{,}347$, el resto de Taylor baja de la precisión de un `double` ($2^{-53}\approx1{,}1\cdot10^{-16}$) con unos 13 términos, y las bibliotecas usan un polinomio ajustado de grado parecido. El seno hace lo mismo con múltiplos de $\pi/2$. `mpmath`, que trabaja con miles de cifras, reduce con $\ln2$, divide además el argumento por una potencia de $2$, suma la serie de Taylor y eleva al cuadrado tantas veces como dividió.

*Diagrama: **El camino de `exp(x)` dentro de una biblioteca.** Entra $x$. Se calcula $k=\operatorname{redondeo}(x/\ln2)$ y $r=x-k\ln2$, con $|r|\le0{,}347$. Se evalúa un polinomio $p(r)\approx e^r$ de unos 13 términos. Se arma el resultado $2^k\cdot p(r)$ cambiando el exponente binario. Ejemplo con $x=10$: $k=14$, $r=0{,}2959$, $e^{10}=16384\cdot1{,}34439=22026{,}47$.* ([ver el diagrama](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#10-diagrama-10))

## Las series de Fourier están en Ecuaciones en derivadas parciales; las series de potencias complejas, en Variable compleja

Una serie de Taylor escribe una función como suma de potencias; una **serie de Fourier** (*Fourier series*) la escribe como suma de senos y cosenos, y sirve para funciones que no son analíticas, ni siquiera continuas: se estudia en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/04-series-de-fourier.html). Las series de potencias con $x$ complejo, que explican los radios de convergencia y la fórmula $e^{ix}=\cos x+i\operatorname{sen}x$, son de [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html), y las soluciones de ecuaciones diferenciales por series, de [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html).

## Ejercicios

**Ejercicio 10.1** ★☆☆. Escribe la serie de Maclaurin de $e^{-x^2}$ y de $x\operatorname{sen}x$ sin calcular derivadas, y di dónde valen.

**Pista.** Reemplaza $x$ por $-x^2$ en la serie de $e^x$, y multiplica la del seno por $x$. La unicidad del [cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) garantiza que son las de Taylor.

**Solución.** $e^{-x^2}=\sum(-1)^n\frac{x^{2n}}{n!}=1-x^2+\frac{x^4}{2}-\cdots$ y $x\operatorname{sen}x=\sum(-1)^n\frac{x^{2n+2}}{(2n+1)!}=x^2-\frac{x^4}{6}+\cdots$, las dos en toda la recta.

**Ejercicio 10.2** ★☆☆. Escribe los primeros cuatro términos de $\dfrac{1}{\sqrt{1-x}}$ con la serie binomial.

**Pista.** $\alpha=-\frac12$ y $x$ cambiado por $-x$.

**Solución.** $\binom{-1/2}{n}(-1)^n$ da $1,\ \frac12,\ \frac38,\ \frac5{16}$: $\frac1{\sqrt{1-x}}=1+\frac x2+\frac{3x^2}{8}+\frac{5x^3}{16}+\cdots$ para $|x|<1$.

**Ejercicio 10.3** ★☆☆. ¿Cuántos términos de $\sum1/k!$ garantizan diez decimales de $e$ con la cota [(10.5)](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#eq:s10-resto-e)?

**Pista.** Busca el menor $n$ con $\frac{1}{n!\,n}<0{,}5\cdot10^{-10}$.

**Solución.** Con $n=13$, $\frac{1}{13!\cdot13}\approx1{,}2\cdot10^{-11}$; con $n=12$, $1{,}7\cdot10^{-10}$, no alcanza. Basta $n=13$: catorce términos, de $k=0$ a $k=13$.

**Ejercicio 10.4** ★★☆. Usa la serie de $\operatorname{sen}x$ para calcular $\displaystyle\lim_{x\to0}\frac{x-\operatorname{sen}x}{x^3}$ sin la regla de L'Hôpital.

**Pista.** $x-\operatorname{sen}x=\frac{x^3}{6}-\frac{x^5}{120}+\cdots$

**Solución.** $\frac{x-\operatorname{sen}x}{x^3}=\frac16-\frac{x^2}{120}+\cdots$, una serie de potencias, continua en $0$ ([cap. 9](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html)). El límite es su valor en $0$: $\frac16$.

**Ejercicio 10.5** ★★☆. (a) Prueba que $\ln\dfrac{1+x}{1-x}=2\Bigl(x+\dfrac{x^3}{3}+\dfrac{x^5}{5}+\cdots\Bigr)$ para $|x|<1$. (b) Con $x=\frac13$, obtén una serie para $\ln2$ y di cuántos decimales gana por término.

**Pista.** Resta las series de $\ln(1+x)$ y $\ln(1-x)$. Con $x=\frac13$, $\frac{1+x}{1-x}=2$.

**Solución.** (a) $\ln(1+x)-\ln(1-x)$: los términos pares se cancelan y los impares se duplican. (b) $\ln2=2\sum_{k\ge0}\frac{1}{(2k+1)3^{2k+1}}$. Cada término divide el siguiente por más de $9$: casi un decimal por término, mejor que los $0{,}3$ de $\sum1/(k2^k)$. Con 5 términos ya da $0{,}693146$.

**Ejercicio 10.6** ★★☆. Prueba que la función $g(x)=e^{-1/x}$ para $x>0$ y $g(x)=0$ para $x\le0$ tiene todas sus derivadas en $0$ iguales a $0$, y úsala para escribir una función de clase $C^\infty$ que valga $0$ fuera de $(-1,1)$ y sea positiva adentro.

**Pista.** Repite el argumento del [Proposición 10.12](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#s10-cauchy) con $p_n(1/x)e^{-1/x}$. Para la meseta, prueba $g(1-x^2)$.

**Solución.** Para $x>0$, $g^{(n)}(x)=q_n(1/x)e^{-1/x}$ con $q_n$ polinomio, y $t^ke^{-t}\to0$ cuando $t=1/x\to\infty$; las derivadas por la izquierda son $0$. La función $g(1-x^2)$ es composición de funciones $C^\infty$, positiva si $|x|<1$ y nula si $|x|\ge1$.

**Ejercicio 10.7** ★★★. Con la serie de $\arctan$ y la fórmula de Machin, ¿cuántos términos de cada arcotangente hacen falta para 50 decimales de $\pi$? Ten en cuenta que $\pi=16\arctan\frac15-4\arctan\frac1{239}$ multiplica los errores.

**Pista.** Pide que $16\cdot\frac{1}{(2N+1)5^{2N+1}}$ y $4\cdot\frac{1}{(2M+1)239^{2M+1}}$ sean menores que $0{,}25\cdot10^{-50}$ cada uno.

**Solución.** Para $q=5$: con $N=36$, $\frac{16}{73\cdot5^{73}}\approx2{,}1\cdot10^{-52}$, y con $N=35$, $\frac{16}{71\cdot5^{71}}\approx5{,}3\cdot10^{-51}$, que no alcanza. Para $q=239$: con $M=10$, $\frac{4}{21\cdot239^{21}}\approx2{,}2\cdot10^{-51}$, que ya alcanza, y con $M=9$, $\frac{4}{19\cdot239^{19}}\approx1{,}4\cdot10^{-46}$, que no. Bastan 36 y 10 términos.

**Ejercicio 10.8** ★★★. Demuestra que $e$ es irracional. Supón $e=p/q$ con $q\ge2$ y multiplica $e-\sum_{k=0}^{q}\frac1{k!}$ por $q!$.

**Pista.** El resultado es un entero, por ser $q!\,e$ y $q!/k!$ enteros, y la cota [(10.5)](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#eq:s10-resto-e) lo deja estrictamente entre $0$ y $1/q$.

**Solución.** $N=q!\bigl(e-\sum_{k=0}^{q}\frac1{k!}\bigr)$ es entero, porque $q!\,e=(q-1)!\,p$ y cada $q!/k!$ es entero. Por [(10.5)](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html#eq:s10-resto-e) con $n=q$, $0<N<\frac{q!}{q!\,q}=\frac1q\le\frac12$. No hay enteros entre $0$ y $\frac12$: contradicción. Es la demostración de Fourier (1815); otras pruebas de irracionalidad están en [Sistemas numéricos](https://aaramirez.github.io/mate-numeros/05-irracionales.html).

## Con la IA

### Prompt para la IA: ¿Es analítica?

```
Dame seis funciones, algunas analíticas en $0$ y otras no (incluye una con todas las derivadas nulas, una con radio de convergencia finito y una que no sea derivable). Para cada una pídeme que diga si su serie de Taylor en $0$ converge y si converge a la función, y que lo justifique con el resto o con una serie conocida. Corrige mis respuestas sin darme la solución de entrada.
```

### Prompt para la IA: Revisar mi cuenta de cifras

```
Voy a calcular cuántos términos de una serie hacen falta para $n$ decimales de una constante ($e$, $\pi$ con Machin o $\ln2$). Revisa que mi cota del resto sea válida, que tome en cuenta los factores que multiplican la serie, y que distinga entre «error menor que $10^{-n}$» y «$n$ decimales correctos».
```

## La idea clave

Una función analítica es su serie de Taylor; una función solo infinitamente derivable puede no serlo. La serie de Taylor da la función exactamente cuando el resto tiende a cero, y eso pasa en toda la recta para $e^x$, $\operatorname{sen}x$ y $\cos x$, cuyas derivadas están acotadas; para $\ln(1+x)$ y $\arctan x$ solo en su intervalo, que se obtiene integrando la geométrica; y para $(1+x)^\alpha$ en $(-1,1)$, por una ecuación diferencial. La función $e^{-1/x^2}$ muestra que la serie puede converger a otra cosa. Las series sirven también para definir: la exponencial y el coseno nacen de ellas, $\pi/2$ es el primer cero de una suma de potencias, y $e$, $\pi$ y $\ln2$ se calculan con tantas cifras como se quiera, sabiendo en cada caso cuántos términos cuesta cada decimal.

## Pruébate

### Pruébate

- **¿Qué tiene que tender a cero para que la serie de Taylor converja a la función?**
  Respuesta: El resto $R_n(x)=f(x)-P_n(x)$.
- **¿Por qué la serie de $e^x$ vale en toda la recta?**
  Respuesta: Porque en $[-|x|,|x|]$ todas las derivadas están acotadas por $e^{|x|}$ y $|x|^{n+1}/(n+1)!\to0$.
- **¿Dónde coincide $\ln(1+x)$ con su serie de Maclaurin?**
  Respuesta: En $(-1,1]$.
- **¿Cuándo la serie binomial es un polinomio?**
  Respuesta: Cuando $\alpha$ es un número natural.
- **¿Cuál es la serie de Maclaurin de $e^{-1/x^2}$ y qué muestra?**
  Respuesta: La serie nula; muestra que una función $C^\infty$ puede no ser analítica.
- **¿Cómo se define $\pi$ a partir de la serie del coseno?**
  Respuesta: Como el doble del primer cero positivo de $C(x)=\sum(-1)^nx^{2n}/(2n)!$.
- **¿Cuántos decimales gana por término la serie de $\arctan\frac15$?**
  Respuesta: Unos $1{,}4$, porque cada término divide el error por $25$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la división binaria (*binary splitting*) y por qué permite sumar millones de términos de la serie de Chudnovsky sin trabajar con fracciones enormes en cada paso?
   Pista: busca «binary splitting series evaluation».
2. ¿Qué es la constante de Gelfond, $e^\pi$, y por qué se sabe que es trascendente?
   Pista: busca «Gelfond-Schneider theorem e^pi».
3. ¿Cómo se demostró que $\pi$ es trascendente y qué consecuencia tiene para la cuadratura del círculo?
   Pista: busca «Lindemann 1882 transcendence of pi squaring the circle».
4. ¿Qué es la serie asintótica de Stirling y por qué una serie divergente puede dar aproximaciones excelentes?
   Pista: busca «asymptotic series divergent Stirling».
5. ¿Cómo comprueban y-cruncher y los récords de π que las cifras son correctas sin repetir todo el cálculo?
   Pista: la fórmula BBP (Bailey, Borwein y Plouffe) calcula cifras sueltas; busca «BBP formula verification pi record».

## Para saber más

### Para saber más

- [Taylor and Maclaurin Series (OpenStax Calculus 2)](https://openstax.org/books/calculus-volume-2/pages/6-3-taylor-and-maclaurin-series) · convergencia de la serie de Taylor con ejercicios, en inglés
- [Working with Taylor Series (OpenStax Calculus 2)](https://openstax.org/books/calculus-volume-2/pages/6-4-working-with-taylor-series) · la serie binomial y otras aplicaciones, en inglés
- [Taylor Series (Paul's Online Notes)](https://tutorial.math.lamar.edu/Classes/CalcII/TaylorSeries.aspx) · ejemplos resueltos paso a paso, en inglés
- [Non-analytic smooth function](https://en.wikipedia.org/wiki/Non-analytic_smooth_function) · la función de Cauchy y sus parientes, en inglés
- [Binomial series](https://en.wikipedia.org/wiki/Binomial_series) · la serie, su convergencia en los extremos y su historia, en inglés
- [Machin-like formula](https://en.wikipedia.org/wiki/Machin-like_formula) · la fórmula de Machin y sus variantes, en inglés
- [Chudnovsky algorithm](https://en.wikipedia.org/wiki/Chudnovsky_algorithm) · la serie de los récords de π, en inglés
- [y-cruncher](http://www.numberworld.org/y-cruncher/) · el programa de los récords de cifras y su lista de récords, en inglés
- [mpmath: constantes](https://mpmath.org/doc/current/functions/constants.html) · mp.pi, mp.e y cómo se calculan, en inglés
