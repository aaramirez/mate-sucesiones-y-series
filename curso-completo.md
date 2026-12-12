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
