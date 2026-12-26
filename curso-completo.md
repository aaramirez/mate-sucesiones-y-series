# Sucesiones y series

> Sucesiones de números reales, series numéricas y sus criterios de convergencia, sucesiones y series de funciones con la convergencia uniforme, y series de potencias y de Taylor.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-sucesiones-y-series/

---

# Tabla de contenido

*Los 10 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sucesiones-y-series/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Sucesiones

Listas infinitas de números, cuándo se acercan a un valor y cómo saberlo sin conocer ese valor.

### 01. Sucesiones de números reales y su límite

La definición ε-N de convergencia, sus propiedades y el cálculo de límites de sucesiones.

- Sucesiones: fórmula, recurrencia, rango y subsucesión
- La definición de límite ε-N, como un juego
- Unicidad del límite y acotación de las convergentes
- Álgebra de límites: suma, producto y cociente, con demostración
- Límites infinitos y el teorema del sándwich
- Sucesiones y funciones: el límite de f(aₙ)

**Laboratorios**

- El juego ε-N: elige ε y busca el N a partir del cual todos los términos quedan en la franja
- Grafica los términos de (1 + 1/n)ⁿ, n^(1/n) y sen n / n y mira a qué se acerca cada una
- Define una sucesión por fórmula o por recurrencia y mira sus términos a la vez en la recta y en la gráfica (n, aₙ)
- Arrastra los límites de aₙ y bₙ y mira la sucesión producto acercarse a su producto, con la cota de la demostración dibujada
- Mira aₙ → a en el eje x y su imagen f(aₙ) en el eje y: con f continua llega a f(a), con una f con salto no

**Prácticas**

- Calcula en NumPy los primeros 10 000 términos de cinco sucesiones del capítulo y compara con `sympy.limit_seq`. Qué observar: cuáles convergen tan despacio que la tabla no basta para adivinar el límite

**La idea clave:** Una sucesión converge a L si, para cualquier tolerancia, desde algún término en adelante todos quedan así de cerca.

### 02. Sucesiones monótonas, subsucesiones y el número e

Probar que una sucesión converge sin conocer su límite: el teorema de la convergencia monótona y el de Bolzano-Weierstrass.

- Toda sucesión monótona y acotada converge (con el axioma del supremo)
- El número e como límite de (1 + 1/n)ⁿ
- Recurrencias: √2 por el método de Herón
- Subsucesiones y sus límites
- Toda sucesión tiene una subsucesión monótona
- Teorema de Bolzano-Weierstrass para sucesiones

**Laboratorios**

- La escalera de Herón: mueve el valor inicial y mira la sucesión bajar hacia √2
- Una sucesión acotada que no converge, y las subsucesiones que sí lo hacen, resaltadas en colores
- Demostración animada: expande (1 + 1/n)ⁿ con el binomio y compara cada término con el del n siguiente para ver que crece y no pasa de 3
- Lado a lado, (1 + 1/n)ⁿ, que sube, y (1 + 1/n)ⁿ⁺¹, que baja: mira el número e quedar atrapado entre las dos
- El algoritmo de los picos: término a término, mira marcarse los que solo ven valores menores a su derecha y salir la subsucesión monótona

**Prácticas**

- Itera en Python la recurrencia de Herón para √2 y para √10 y cuenta los decimales correctos por paso. Qué observar: que las cifras correctas se duplican en cada iteración

**La idea clave:** Monótona y acotada basta para converger: no hace falta saber hacia dónde.

### 03. Sucesiones de Cauchy, límite superior e inferior

Convergencia sin mencionar el límite, y los valores hacia los que oscila una sucesión que no converge.

- Sucesiones de Cauchy: los términos se acercan entre sí
- En ℝ, Cauchy equivale a convergente
- Por qué en los racionales no: una sucesión de Cauchy que busca √2
- Límite superior y límite inferior
- Puntos de acumulación de una sucesión
- Contracciones e iteración de punto fijo

**Laboratorios**

- Mueve el término n de una sucesión oscilante y mira las envolventes sup y inf de la cola cerrarse sobre lim sup y lim inf
- Itera cos x desde cualquier punto y mira la telaraña converger al punto fijo
- Elige ε y mira una franja de ancho ε deslizarse con la cola de la sucesión hasta contenerla entera, sin conocer el límite
- Con semilla, grafica sen n para n hasta 5000 y mira el histograma llenar todo [−1, 1]: cada punto es de acumulación
- Predice si la iteración de g(x) = kx + 1 converge para el k que elijas, y compruébalo contando los pasos hasta seis decimales

**Prácticas**

- En Python, calcula los sup e inf de las colas de (−1)ⁿ (1 + 1/n) y grafícalos. Qué observar: que las dos curvas son monótonas y convergen a 1 y a −1

**La idea clave:** Una sucesión de números reales converge si y solo si sus términos terminan arbitrariamente cerca unos de otros.

## Parte 2 · Series numéricas

Sumar infinitos números: cuándo la suma existe, cómo probarlo y qué pasa al cambiar el orden.

### 04. Series: sumas parciales y suma

Una serie es la sucesión de sus sumas parciales: la geométrica, la armónica y la telescópica.

- Zenón y la flecha que nunca llega
- Sumas parciales y la suma de una serie
- La serie geométrica y su fórmula
- Series telescópicas
- La serie armónica diverge: la demostración de Oresme
- La condición necesaria: el término general tiende a cero, y por qué no basta
- Linealidad y el criterio de Cauchy para series

**Laboratorios**

- Suma términos uno a uno de la geométrica y de la armónica y mira la suma parcial estabilizarse o seguir subiendo
- Mueve la razón r de la serie geométrica y mira cuándo converge y a qué valor
- La flecha de Zenón: cada salto recorre la mitad de lo que falta; mira los segmentos llenar el intervalo y las sumas parciales acercarse a 1
- Telescópica: mira cancelarse término a término 1/n − 1/(n + 1) hasta quedar solo el primero y el último
- La demostración de Oresme: agrupa los términos de la armónica en bloques que suman al menos 1/2 y mira crecer la cota sin fin

**Prácticas**

- Calcula con `numpy.cumsum` las sumas parciales de la serie armónica hasta un millón y compáralas con ln n. Qué observar: que la diferencia se estabiliza cerca de 0,5772, la constante de Euler-Mascheroni

**La idea clave:** Una serie converge si converge la sucesión de sus sumas parciales; que los términos se achiquen no alcanza.

### 05. Criterios para series de términos positivos

Comparación, comparación por límite, integral, razón y raíz, con la serie p como regla de medir.

- Series de términos positivos: convergen si y solo si sus sumas están acotadas
- Criterio de comparación y de comparación por límite
- Criterio de la integral y la serie p
- Criterio de la razón (D'Alembert) y de la raíz (Cauchy)
- Cuándo los criterios no deciden
- Fórmula de Stirling y producto de Wallis
- Estimar el resto: cuántos términos hacen falta para cada decimal

**Laboratorios**

- Mueve p en la serie Σ 1/nᵖ y mira el área de la integral encerrar la suma por arriba y por abajo
- Compara n! con la aproximación de Stirling al subir n y mira el error relativo bajar
- Elige una serie y una de referencia y mira el cociente aₙ/bₙ estabilizarse en un número positivo: la comparación por límite
- Calculadora de la razón y la raíz: escribe aₙ y mira, paso a paso, aₙ₊₁/aₙ y ⁿ√aₙ decidir o quedarse en 1
- Elige cuántos decimales quieres de Σ 1/n² y mira la cota integral del resto decir cuántos términos hay que sumar

**Prácticas**

- Usa `sympy.Sum(...).is_convergent()` en diez series del capítulo y decide tú el criterio adecuado para cada una. Qué observar: en qué series SymPy no puede decidir y qué criterio lo resuelve

**La idea clave:** Para decidir si una serie converge, se compara con una que ya se conoce.

### 06. Convergencia absoluta, condicional y reordenamientos

Series con signos alternados, el criterio de Leibniz, el teorema de Riemann y el producto de series.

- Series alternadas y el criterio de Leibniz
- ln 2 = 1 − 1/2 + 1/3 − … y la cota del error
- Convergencia absoluta implica convergencia
- Convergencia condicional
- Teorema de Riemann: reordenar una serie condicional para que sume lo que quieras
- Las absolutamente convergentes se reordenan sin cambiar su suma
- Producto de Cauchy de series y el teorema de Mertens
- Criterios de Dirichlet y de Abel

**Laboratorios**

- El reordenamiento de Riemann: elige un número objetivo y mira cómo se reordena la armónica alternada para alcanzarlo
- Suma la serie de Leibniz para π/4 y mira las sumas parciales saltar alrededor del valor
- Predice cuántos términos de 1 − 1/2 + 1/3 − … hacen falta para tres decimales de ln 2, y compruébalo con la cota del primer término omitido
- Reordena a mano Σ (−1)ⁿ/n² arrastrando términos y mira que la suma no se mueve, al contrario que en la armónica alternada
- Producto de Cauchy: multiplica dos series en una tabla y mira sumarse las diagonales para formar los términos del producto

**Prácticas**

- Programa en Python el reordenamiento de Riemann que hace sumar 1,5 a la armónica alternada. Qué observar: cuántos términos positivos y negativos toma en cada tramo y qué tan lento llega

**La idea clave:** Solo las series absolutamente convergentes se comportan como sumas finitas: el orden no importa.

## Parte 3 · Sucesiones y series de funciones

Cuando cada término es una función, aparecen dos maneras de converger, y solo una conserva lo bueno.

### 07. Convergencia puntual y convergencia uniforme

Una sucesión de funciones continuas puede converger a una discontinua; la convergencia uniforme lo impide.

- Sucesiones de funciones y convergencia puntual
- xⁿ en [0, 1]: funciones continuas con límite discontinuo
- Convergencia uniforme: la banda de ancho ε
- El criterio de Cauchy uniforme
- Series de funciones y el criterio M de Weierstrass
- El límite uniforme de funciones continuas es continuo, con demostración

**Laboratorios**

- Mueve n en xⁿ y en x/(1 + nx²) y mira si la gráfica cabe entera en la banda de ancho ε alrededor del límite
- Las funciones que se escapan: elige ε y mira en qué punto la convergencia deja de ser uniforme
- Mapa de calor de la distancia máxima entre fₙ y fₘ sobre la cuadrícula (n, m): mira si se apaga en la esquina, el criterio de Cauchy uniforme
- Criterio M de Weierstrass: coloca las cotas Mₙ sobre los términos de una serie de funciones y mira si Σ Mₙ converge
- Demostración animada del ε/3: tres segmentos que suman menos que ε prueban que el límite uniforme de continuas es continuo

**Prácticas**

- Calcula en NumPy el supremo de |fₙ(x) − f(x)| sobre una malla fina para tres sucesiones del capítulo. Qué observar: que tiende a cero solo en las que convergen uniformemente

**La idea clave:** Converger uniformemente es acercarse a la vez en todos los puntos, con la misma tolerancia.

### 08. Integrar y derivar término a término; el teorema de Weierstrass

Cuándo se puede intercambiar el límite con la integral o con la derivada, y aproximar cualquier función continua por polinomios.

- El límite de las integrales y la integral del límite
- Integración término a término bajo convergencia uniforme
- Derivación término a término: la hipótesis sobre las derivadas
- Una función continua que no es derivable en ningún punto (Weierstrass)
- Teorema de aproximación de Weierstrass
- La demostración con los polinomios de Bernstein

**Laboratorios**

- Suma términos de la función de Weierstrass y haz zoom: la gráfica nunca se alisa
- Polinomios de Bernstein: sube el grado y mira cómo aproximan una función continua que tú dibujas
- La joroba que se escapa: n x (1 − x²)ⁿ tiende a 0 en cada punto, pero mira su área quedarse cerca de 1/2 al subir n
- Achica h en la función de Weierstrass y mira el cociente incremental crecer sin control en el punto que elijas
- Bernstein con monedas: con semilla, lanza n monedas de probabilidad x, promedia f(k/n) en muchas repeticiones y mira aparecer Bₙf(x)

**Prácticas**

- Construye en NumPy los polinomios de Bernstein de |x − 1/2| y grafica el error máximo contra el grado. Qué observar: que el error baja, pero despacio, como 1/√n

**La idea clave:** La convergencia uniforme es la licencia para intercambiar límites con integrales; con derivadas hace falta más.

## Parte 4 · Series de potencias

Los polinomios infinitos: dónde convergen, cómo se manipulan y qué funciones representan.

### 09. Series de potencias y su radio de convergencia

Σ aₙ(x − a)ⁿ converge en un intervalo, y dentro de él se deriva e integra como un polinomio.

- Series de potencias e intervalo de convergencia
- El radio de convergencia: fórmula de Cauchy-Hadamard y criterio de la razón
- Qué pasa en los extremos del intervalo
- Convergencia uniforme en subintervalos cerrados
- Derivar e integrar término a término
- El teorema de Abel y la suma de ln 2

**Laboratorios**

- Mueve el centro y los coeficientes de una serie de potencias y mira el intervalo de convergencia cambiar
- Sumas parciales de 1/(1 − x): mira cómo se despegan cerca de x = 1 y fuera del intervalo
- Calculadora de Cauchy-Hadamard: escribe los coeficientes y mira, paso a paso, ⁿ√|aₙ|, su límite superior y el radio
- Lado a lado, Σ xⁿ/n en x = 1 y en x = −1: mira una suma crecer sin fin y la otra estabilizarse
- Acerca x a 1 por la izquierda en Σ (−1)ⁿ⁺¹ xⁿ/n y mira el valor de la función acercarse a ln 2: el teorema de Abel

**Prácticas**

- Con SymPy calcula el radio de convergencia de cinco series del capítulo y verifica los extremos sumando numéricamente. Qué observar: que en un mismo radio una serie puede converger en un extremo y divergir en el otro

**La idea clave:** Dentro de su radio de convergencia, una serie de potencias se trata como un polinomio.

### 10. Series de Taylor: las funciones como polinomios infinitos

Cuándo la serie de Taylor representa a la función, y las series de eˣ, sen x, cos x, ln(1 + x) y la binomial.

- De la fórmula de Taylor a la serie: cuándo el resto tiende a cero
- Las series de eˣ, sen x, cos x, ln(1 + x) y arctan x
- La serie binomial (1 + x)ᵅ
- Una función que no es su serie de Taylor: e^(−1/x²)
- Definir la exponencial y las funciones trigonométricas con series
- Calcular π y e con muchas cifras
- Las series de Fourier están en Ecuaciones en derivadas parciales; las series de potencias complejas, en Variable compleja

**Laboratorios**

- Sube el grado de la serie de Taylor de ln(1 + x) y mira que más allá de x = 1 no la alcanza nunca
- La función e^(−1/x²) y su serie de Taylor en cero, que es la función nula: haz zoom en el origen
- Elige x y mira la cota del resto de eˣ subir primero y luego caer a cero al crecer n
- Mueve el exponente α de la serie binomial y mira cuándo se corta en un polinomio y cuándo solo converge en (−1, 1)
- Suma términos de la serie de cos x y mira dónde cruza cero por primera vez: π/2 sale de la serie, sin geometría

**Prácticas**

- Calcula 1000 decimales de π con la fórmula de Machin y `mpmath` (incluido en SymPy). Qué observar: cuántos términos de la serie de arctan hacen falta por cada decimal

**La idea clave:** Una función analítica es su serie de Taylor; una función solo infinitamente derivable puede no serlo.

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
