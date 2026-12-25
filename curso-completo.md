# Análisis funcional

> Álgebra lineal en dimensión infinita: espacios de Banach y de Hilbert, operadores acotados, los teoremas de Hahn-Banach, Baire, Banach-Steinhaus, la aplicación abierta y el gráfico cerrado, la dualidad, las bases de Schauder y las topologías débiles.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-analisis-funcional/

---

# Tabla de contenido

*Los 11 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Espacios normados y operadores

Vectores con longitud y aplicaciones lineales continuas: lo que se conserva y lo que se pierde al salir de la dimensión finita.

### 01. Espacios normados y espacios de Banach

La norma, la completitud y los ejemplos que recorren el curso: ℓᵖ, c, c₀, C[a, b] y Lᵖ.

- La norma y la distancia que induce
- Espacio de Banach: normado y completo
- Los ejemplos: ℓᵖₙ, ℓᵖ, c, c₀, ℓ^∞ y C[a, b] (los espacios Lᵖ y su completitud están en Teoría de la medida)
- Hölder y Minkowski aplicados a sucesiones
- Un criterio de completitud: toda serie absolutamente convergente converge
- Construcciones: el cociente por un subespacio cerrado y el producto de normados
- Un normado que no es completo: los polinomios con la norma del supremo

**Laboratorios**

- Una sucesión de funciones continuas que es de Cauchy en norma L¹ y cuyo límite es un escalón: mira cómo se escapa de C[0, 1]
- Las bolas unitarias de ℓᵖ en R³: mueve p y mira cómo cambia la forma y dónde están sus puntos extremos
- Hölder y Minkowski con números: escribe dos vectores de R⁵ y elige p; la calculadora muestra cada término de las dos desigualdades, la holgura que queda y el caso de igualdad
- Series absolutamente convergentes: suma en C[0, 1] una serie de funciones con normas sumables y mira las sumas parciales formar una sucesión de Cauchy; en los polinomios con el supremo, mira la serie de eˣ salirse del espacio

**Prácticas**

- Con NumPy, calcula la norma ℓᵖ de la sucesión 1/n truncada en N términos para p = 1, 1.5 y 2, y grafica contra N. Qué observar: que con p = 1 crece sin cota y con p > 1 se estabiliza, que es decidir si la sucesión está en ℓᵖ

**La idea clave:** Un espacio de Banach es un espacio vectorial donde las series que deberían converger convergen.

### 02. Aplicaciones lineales entre espacios normados

Continuo equivale a acotado, la norma de un operador y por qué en dimensión finita todo es más fácil.

- Las condiciones equivalentes de continuidad de una aplicación lineal
- El espacio L(X, Y) y la norma de operador
- L(X, Y) es de Banach si Y lo es
- Ejemplos: el desplazamiento, la multiplicación, el operador integral y la derivada, que no es acotada
- Homeomorfismos lineales y equivalencia de normas
- En dimensión finita todas las normas son equivalentes y toda lineal es continua
- El lema de Riesz y su consecuencia: la bola cerrada es compacta si y solo si la dimensión es finita

**Laboratorios**

- La norma de una matriz: mira la imagen del círculo unitario con la norma 1, 2 o ∞ y el estiramiento máximo que la define
- El lema de Riesz en acción: construye una sucesión en la bola unitaria con distancias mayores que 1/2 entre sí, sin fin
- La derivada no es acotada: toma sen(nx)/n en C[0, π], sube n y mira la norma de la función ir a cero mientras la de su derivada se queda en 1, con el cociente que crece sin cota
- El operador integral: elige un núcleo k(x, y), aplícalo a funciones de la bola unitaria de C[0, 1] y compara la cota sup ∫|k| con la norma que estima la página

**Prácticas**

- Con NumPy, discretiza el operador derivada en polinomios de grado n con la norma del supremo en [0, 1] y calcula su norma para n = 5, 10 y 20. Qué observar: que crece como n², así que en el límite la derivada no es acotada

**La idea clave:** Para un operador lineal, ser continuo y estirar la bola unitaria una cantidad finita es lo mismo.

### 03. Espacios de funciones continuas: Dini, Stone-Weierstrass y Arzelà-Ascoli

Cuándo una familia de funciones es densa y cuándo es relativamente compacta en C(K).

- El teorema de Dini sobre la convergencia uniforme
- Álgebras y subálgebras de C(K)
- El teorema de Stone-Weierstrass, versión real y versión compleja (el caso de los polinomios en [a, b], con la demostración de Bernstein, está en Sucesiones y series)
- Polinomios trigonométricos densos en las funciones periódicas continuas
- Equicontinuidad
- El teorema de Arzelà-Ascoli, demostrado
- Una aplicación: el teorema de existencia de Peano sin condición de Lipschitz (el caso de Lipschitz está en Ecuaciones diferenciales ordinarias)

**Laboratorios**

- Equicontinuidad: arrastra una familia de funciones y mira el δ común que existe, o el que se rompe con sen(nx)
- Stone-Weierstrass en el cuadrado: aproxima una superficie continua con polinomios en x e y y sube el grado
- Dini paso a paso: elige una sucesión monótona de funciones continuas en [0, 1] con límite continuo y mira el error del supremo bajar a cero; quita la monotonía o la continuidad del límite y mira qué hipótesis falla
- Arzelà-Ascoli: genera funciones al azar con una semilla y una cota de Lipschitz, y mira a la página extraer por el método diagonal una subsucesión que converge uniformemente

**Prácticas**

- Con NumPy, resuelve y' = 3y^(2/3) con poligonales de Euler de paso cada vez menor, desde y(0) = 0 y desde y(0) = 10⁻⁸, y grafícalas. Qué observar: que las primeras se quedan en 0 y las segundas se acercan a x³; Arzelà-Ascoli garantiza que hay límite, pero no que sea único

**La idea clave:** En C(K), denso lo decide el álgebra (separar puntos) y compacto lo decide la equicontinuidad.

## Parte 2 · Los grandes principios

Cuatro teoremas que sostienen el análisis funcional: uno se apoya en el lema de Zorn y los otros tres en la completitud.

### 04. El teorema de Hahn-Banach

Extender funcionales sin aumentar la norma y separar convexos con hiperplanos.

- El problema: extender una funcional lineal desde un subespacio
- La forma analítica real, con la demostración por el lema de Zorn
- La versión compleja y la versión para normados
- Consecuencias: el dual separa puntos y la norma se calcula con funcionales
- La forma geométrica: separar un convexo abierto de un punto con un hiperplano
- Una aplicación: límites de Banach en ℓ^∞

**Laboratorios**

- Separación de convexos: arrastra dos convexos del plano y mira el hiperplano que los separa, y cuándo deja de existir al tocarse
- Extiende una funcional de una recta a todo el plano manteniendo la norma: mira el abanico de extensiones posibles con cada norma
- La extensión dimensión por dimensión: extiende una funcional de una recta a R³ con una seminorma que eliges y mira, en cada paso, el intervalo de valores permitidos que nunca queda vacío
- La norma se calcula con funcionales: elige un vector x de R² y una norma, y mira la funcional de norma 1 con f(x) = ‖x‖ como la recta de soporte que toca la bola en x
- Límites de Banach: escribe una sucesión acotada como (−1)ⁿ y mira los promedios de Cesàro y el intervalo entre el límite inferior y el superior donde debe caer cualquier límite de Banach

**Prácticas**

- Con `scipy.optimize.linprog`, encuentra un hiperplano que separe dos nubes de puntos convexas en R² y grafícalo. Qué observar: que existe mientras las envolturas convexas no se cortan, que es la forma geométrica de Hahn-Banach en dimensión finita

**La idea clave:** Siempre hay suficientes funcionales continuas para distinguir puntos y separar convexos.

### 05. El teorema de Baire y el principio de acotación uniforme

Un espacio completo no es unión numerable de conjuntos flacos, y de ahí sale la acotación uniforme.

- Conjuntos densos en ninguna parte y de primera categoría
- El teorema de categoría de Baire, demostrado con bolas anidadas
- Una aplicación: casi toda función continua no es derivable en ningún punto
- El principio de acotación uniforme
- El teorema de Banach-Steinhaus y la convergencia de operadores
- Una aplicación: hay funciones continuas cuya serie de Fourier diverge en un punto (la convergencia de las series de Fourier suaves está en Ecuaciones en derivadas parciales)

**Laboratorios**

- Una función continua sin derivada en ningún punto: acércate con el zoom a la curva de Weierstrass y mira que nunca se alisa
- Los núcleos de Dirichlet: sube n y mira cómo crece su norma L¹, la razón de que existan series de Fourier divergentes
- Bolas anidadas de Baire: elige una sucesión de cerrados densos en ninguna parte y mira a la demostración elegir bolas cada vez más chicas que los esquivan uno a uno hasta un punto que no está en ninguno
- Banach-Steinhaus sin completitud: en las sucesiones finitas con la norma del supremo, mueve n y mira las funcionales fₙ(x) = n·xₙ acotadas en cada punto mientras sus normas crecen como n

**Prácticas**

- Con NumPy, calcula la constante de Lebesgue ‖Dₙ‖₁ del núcleo de Dirichlet para n hasta 1000 y grafícala contra log n. Qué observar: que crece como (4/π²) log n, sin cota, que es lo que Banach-Steinhaus convierte en una serie de Fourier divergente

**La idea clave:** En un espacio completo, acotado punto a punto implica acotado uniformemente.

### 06. La aplicación abierta y el gráfico cerrado

Una biyección lineal continua entre Banach tiene inversa continua, y un gráfico cerrado basta para la continuidad.

- El teorema de la aplicación abierta, demostrado con Baire
- El teorema de la inversa acotada
- Dos normas completas comparables son equivalentes
- El teorema del gráfico cerrado
- Una aplicación: los proyectores sobre subespacios complementados
- Por qué la completitud es imprescindible: contraejemplos en espacios no completos

**Laboratorios**

- El gráfico del operador derivada: mira por qué es cerrado aunque el operador no sea acotado, y qué hipótesis falla
- La imagen de la bola unitaria: aplica operadores sobreyectivos y no sobreyectivos de R² y mira cuándo la imagen contiene una bola
- Dos normas en C[0, 1]: compara la del supremo y la de L¹ y mira una sucesión que va a cero en una y no en la otra; la página señala la norma que no es completa
- Proyectores en R²: elige dos rectas complementarias y cierra el ángulo entre ellas; mira la norma del proyector crecer sin cota cuando las rectas casi coinciden

**Prácticas**

- Con NumPy, para una matriz invertible A cercana a singular, compara ‖A‖, ‖A⁻¹‖ y el número de condición mientras el determinante tiende a 0. Qué observar: que la inversa siempre es acotada en dimensión finita, pero su norma explota, que es lo que el teorema de la inversa acotada controla en dimensión infinita

**La idea clave:** Entre espacios de Banach, las biyecciones lineales continuas son homeomorfismos: la completitud da la continuidad de la inversa.

## Parte 3 · Dualidad, bases y topologías débiles

El espacio de las funcionales, las bases en dimensión infinita y las topologías más pobres donde la bola vuelve a ser compacta.

### 07. El espacio dual topológico

Quién es el dual de cada espacio de la lista, el bidual y los espacios reflexivos.

- El dual topológico frente al dual algebraico (este último está en Álgebra lineal avanzada)
- El dual de ℓᵖ es ℓ^q, con 1/p + 1/q = 1
- El dual de c₀ y el dual de c son ℓ¹
- El teorema de representación de Riesz para Lᵖ (usa el teorema de Radon-Nikodym de Teoría de la medida)
- El dual de ℓ^∞ no es ℓ¹
- El bidual, la inyección canónica y los espacios reflexivos

**Laboratorios**

- Funcionales en ℓᵖ: elige una sucesión y en ℓ^q y mira la funcional que define, su norma y el vector donde la alcanza
- Mapa de dualidades: toca un espacio y la página muestra su dual, si es reflexivo y si es separable
- ℓ¹ como dual de c₀: elige y en ℓ¹ y mira la funcional que define sobre c₀, con las sucesiones de signos truncadas que se acercan a su norma sin alcanzarla nunca
- La inyección en el bidual: en R² con la norma que eliges, mira la bola dual y el vector x actuando como funcional sobre ella, con ‖x‖ calculado como máximo sobre esa bola

**Prácticas**

- Con NumPy, para vectores al azar de R¹⁰⁰⁰ verifica numéricamente que sup |⟨x, y⟩| sobre ‖x‖ₚ ≤ 1 coincide con ‖y‖_q, construyendo el x que alcanza el supremo. Qué observar: que el x óptimo es |yᵢ|^(q−1) con el signo de yᵢ, que es la demostración de la dualidad

**La idea clave:** Cada espacio se entiende por sus funcionales continuas: el dual es la otra mitad del espacio.

### 08. Bases de Schauder

Bases para escribir cada vector como una serie convergente, sus ejemplos y el problema de la base.

- Base de Hamel frente a base de Schauder: combinaciones finitas o series
- Las bases canónicas de c₀ y de ℓᵖ con p finito
- El sistema de Faber-Schauder en C[0, 1]
- El sistema de Haar en Lᵖ[0, 1]
- Un espacio con base de Schauder es separable
- Los proyectores de la base son uniformemente acotados (con Banach-Steinhaus)
- El problema de la base y el contraejemplo de Enflo (1973)

**Laboratorios**

- Faber-Schauder: dibuja una función continua y mira cómo las tiendas de campaña la reconstruyen nivel por nivel
- El sistema de Haar: sube la resolución y mira cómo la aproximación de una función de L² se refina, con el error en norma
- Hamel contra Schauder: escribe un vector de ℓ² con infinitas coordenadas no nulas y mira que ninguna combinación finita de la base canónica lo alcanza, mientras la serie sí converge con un error que baja
- Las proyecciones de Haar promedian: elige p y una función, y mira cada Pₙf como el promedio en los intervalos diádicos, con ‖Pₙf‖ₚ que nunca supera a ‖f‖ₚ

**Prácticas**

- Con NumPy, calcula los coeficientes de Haar de una función con un salto y grafica el valor absoluto de los coeficientes por nivel. Qué observar: que solo los coeficientes de los intervalos que contienen el salto quedan grandes, la idea que usan las ondículas para comprimir

**La idea clave:** En dimensión infinita una base no da combinaciones finitas sino series, y la convergencia depende de la norma.

### 09. Topologías débiles y el teorema de Banach-Alaoglu

Convergencia débil y débil-*, y cómo la bola del dual recupera la compacidad perdida.

- La topología débil: la más pobre que deja continuas a las funcionales
- Convergencia débil: la base canónica de ℓ² converge débilmente a 0 sin converger en norma
- La topología débil-* en el dual
- El teorema de Tijonov, que se usa aquí (está en Topología)
- El teorema de Banach-Alaoglu, demostrado
- Los convexos cerrados son débilmente cerrados: el lema de Mazur
- En un espacio reflexivo, toda sucesión acotada tiene una subsucesión débilmente convergente

**Laboratorios**

- La base canónica de ℓ² y sen(nx) en L²: mira cómo todos los productos con un vector fijo van a cero mientras la norma se queda en 1
- El lema de Mazur: promedia una sucesión débilmente convergente y mira cómo los promedios sí convergen en norma
- Predice la convergencia: para eₙ/n, eₙ, eₙ + e₁ y n·eₙ en ℓ², apuesta si convergen en norma, débilmente o en ninguna, y la página lo comprueba con funcionales que eliges
- Banach-Alaoglu dentro de un cubo: mira la bola del dual como subconjunto del producto de intervalos [−‖x‖, ‖x‖], elige finitas coordenadas y mira los abiertos básicos de la topología débil-*

**Prácticas**

- Con `scipy.integrate.quad`, calcula ∫₀^π f(x) sen(nx) dx para varias f y n hasta 200, junto con la norma L² de sen(nx). Qué observar: que las integrales tienden a cero (convergencia débil, el lema de Riemann-Lebesgue) mientras la norma se mantiene constante

**La idea clave:** Si la bola no es compacta en norma, se debilita la topología hasta que lo sea.

## Parte 4 · Espacios de Hilbert

La geometría euclídea en dimensión infinita: ángulos, proyecciones, bases ortonormales y operadores que se diagonalizan.

### 10. Espacios de Hilbert

Producto interno completo, proyección ortogonal, representación de Riesz y bases ortonormales.

- Formas hermíticas y cuadráticas, formas positivas y Cauchy-Schwarz
- La ley del paralelogramo: cuándo una norma viene de un producto interno
- El teorema de la proyección sobre un convexo cerrado y la distancia mínima
- El teorema de representación de Riesz
- Conjuntos ortonormales y Gram-Schmidt numerable (el caso finito está en Álgebra lineal avanzada)
- La desigualdad de Bessel y la identidad de Parseval
- Bases hilbertianas: todo Hilbert separable es ℓ²
- El sistema trigonométrico como base de L²: la serie de Fourier como coordenadas

**Laboratorios**

- Proyección en L²: elige una función y un subespacio de polinomios de grado n, y mira la mejor aproximación y el error ortogonal
- Parseval: mira la suma de los cuadrados de los coeficientes de Fourier acercarse a la norma de la función, término a término
- La ley del paralelogramo: elige p entre 1 e ∞ y dos vectores del plano, y mira la diferencia entre ‖x + y‖² + ‖x − y‖² y 2‖x‖² + 2‖y‖², que solo se anula para p = 2
- Proyección sobre un convexo: arrastra un punto fuera de un convexo cerrado del plano y mira el punto más cercano con el ángulo obtuso que lo caracteriza; cambia a un conjunto no convexo y mira aparecer dos más cercanos

**Prácticas**

- Con NumPy y `numpy.polynomial.legendre`, ortonormaliza 1, x, x², … en L²[−1, 1] y compara con los polinomios de Legendre normalizados. Qué observar: que Gram-Schmidt devuelve exactamente los de Legendre, la base que aparece al resolver ecuaciones diferenciales

**La idea clave:** En un espacio de Hilbert la mejor aproximación es la proyección ortogonal, y las coordenadas de un vector son sus productos con una base ortonormal.

### 11. Operadores acotados en espacios de Hilbert

El adjunto, las clases de operadores, las tres topologías de L(H) y el teorema espectral de los operadores compactos autoadjuntos.

- El operador adjunto y sus propiedades
- Operadores hermíticos, normales, unitarios y proyecciones ortogonales
- El espacio L(H) y las topologías uniforme, fuerte y débil, comparadas
- El espectro de un operador: más que los valores propios
- Operadores compactos
- El teorema espectral para operadores compactos autoadjuntos, demostrado
- Hacia dónde sigue: los problemas de Sturm-Liouville (en Ecuaciones en derivadas parciales) son este teorema en acción

**Laboratorios**

- Convergencia fuerte sin convergencia uniforme: los proyectores sobre los primeros n vectores de la base, que tienden a la identidad punto a punto pero no en norma
- El espectro del desplazamiento: mueve un λ en el plano complejo y mira si S − λI es invertible
- El teorema espectral a la vista: arrastra las entradas de una matriz simétrica 2×2 y mira la imagen del círculo, una elipse con los ejes en los vectores propios; luego discretiza un operador integral y mira los valores propios acumularse en 0
- ¿Compacto o no? Elige las entradas λₙ de un operador diagonal en ℓ², predice si es compacto y mira si la imagen de la bola unitaria se aplana en las direcciones lejanas

**Prácticas**

- Con NumPy, discretiza el operador integral con núcleo min(x, y) en [0, 1] con n puntos y calcula sus valores propios para n = 50, 200 y 800. Qué observar: que se acercan a 1/((k − 1/2)²π²) y que los vectores propios son senos, el teorema espectral de un operador compacto visto en la pantalla

**La idea clave:** Un operador compacto autoadjunto se diagonaliza en una base ortonormal, como una matriz simétrica.

---

# Espacios normados y espacios de Banach

*En ℝⁿ medir la longitud de un vector es fácil y todas las maneras de medirla dan la misma noción de cercanía. Cuando los vectores son sucesiones o funciones, hay muchas maneras de medir, y de ellas depende todo: si la sucesión de funciones continuas que se aprietan converge o se escapa del espacio, si una serie que debería sumar suma. Este capítulo define la norma y la distancia que induce, el espacio de Banach (normado y completo) y la galería de espacios que recorre el curso: ℓᵖ, c, c₀, c₀₀, C[a, b] y los polinomios. Demuestra la completitud de casi todos, la desigualdad de Hölder y la de Minkowski sobre sucesiones, el criterio de las series absolutamente convergentes y que el cociente por un subespacio cerrado sigue siendo de Banach, y deja un ejemplo de normado que no es completo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html.

El material de Matemática está en proceso de curado: puede tener errores.

En $\mathbb R^n$ todo se porta bien: la longitud de un vector es la de siempre, toda sucesión que se aprieta tiene límite y la bola cerrada es **compacta** (*compact*: toda sucesión suya tiene una subsucesión convergente). El análisis funcional estudia qué sobrevive de eso cuando los vectores son sucesiones o funciones, y la respuesta es «casi todo, pero no todo». Este primer capítulo fija el lenguaje del curso: una **norma** (*norm*) pone longitud a los vectores, y un espacio donde las sucesiones de Cauchy convergen es un **espacio de Banach** (*Banach space*). Se supone lo de [Topología](https://aaramirez.github.io/mate-topologia/01-espacios-metricos.html) (espacios métricos y completitud: [cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html)) y los espacios $L^p$ de [Teoría de la medida](https://aaramirez.github.io/medida/08-espacios-lp.html). Los escalares son $\mathbb K=\mathbb R$ o $\mathbb C$.

## La norma y la distancia que induce

> **Imagínalo así.** Una regla de carpintero no mide «lo que es» una tabla, mide una cosa de ella: su largo. Se puede medir una tabla por su largo, por el mayor de sus lados o por la suma de sus tres medidas, y cada regla da una «longitud» distinta. Lo importante no es cuál usar, sino que cualquiera cumpla lo mínimo para ser una longitud: nunca es negativa, solo la tabla inexistente mide cero, una tabla el doble de larga mide el doble, y dos tablas puestas una tras otra no miden más que sus largos sumados.

**Definición 1.1** (norma). Sea $X$ un espacio vectorial sobre $\mathbb K$. Una **norma** (*norm*) es una función $\|\cdot\|:X\to[0,\infty)$ tal que, para todo $x,y\in X$ y $\lambda\in\mathbb K$:

(N1) $\|x\|=0$ si y solo si $x=0$; (N2) $\|\lambda x\|=|\lambda|\,\|x\|$; (N3) $\|x+y\|\le\|x\|+\|y\|$ (**desigualdad triangular**, *triangle inequality*).

Un **espacio normado** (*normed space*) es un par $(X,\|\cdot\|)$. Si solo se cumplen (N2) y (N3), se llama **seminorma** (*seminorm*).

En $\mathbb R^n$ hay tres normas que ya conoces: $\|x\|_1=\sum|x_i|$, $\|x\|_2=\sqrt{\sum x_i^2}$ y $\|x\|_\infty=\max|x_i|$. En $C[0,1]$, $\|f\|_\infty=\max|f|$ es una norma, y $f\mapsto|f(0)|$ es una seminorma que no es norma (vale cero en toda $f$ con $f(0)=0$). Una norma da una distancia, y esa distancia es especial.

**Proposición 1.2** (la distancia inducida). En un espacio normado, $d(x,y)=\|x-y\|$ es una métrica con dos propiedades más: $d(x+z,y+z)=d(x,y)$ (**invariante por traslaciones**, *translation invariant*: mover los dos puntos igual no cambia la distancia) y $d(\lambda x,\lambda y)=|\lambda|\,d(x,y)$ (**homogénea**, *homogeneous*: escalar los puntos escala la distancia). Al revés, una métrica en un espacio vectorial con esas dos propiedades viene de una única norma, $\|x\|=d(x,0)$.

**Demostración · [Proposición 1.2](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-distancia).** $d(x,y)=0$ si y solo si $x=y$ por (N1); $d(y,x)=\|(-1)(x-y)\|=d(x,y)$ por (N2); y $d(x,z)=\|(x-y)+(y-z)\|\le d(x,y)+d(y,z)$ por (N3). Las dos propiedades extra son evidentes porque $(x+z)-(y+z)=x-y$ y $\lambda x-\lambda y=\lambda(x-y)$.

Al revés, sea $d$ una métrica con las dos propiedades y $\|x\|:=d(x,0)$. (N1) es la de $d$. (N2): $d(\lambda x,0)=|\lambda|d(x,0)$. (N3): trasladando por $y$, $\|x+y\|=d(x+y,0)\le d(x+y,y)+d(y,0)=d(x,0)+d(y,0)$. Por la invariancia, $d(x,y)=d(x-y,0)=\|x-y\|$. $\blacksquare$

∎

No toda métrica viene de una norma: la métrica discreta ($d=1$ si $x\ne y$) no es homogénea, porque $d(2x,2y)=1$ y $2\,d(x,y)=2$. Todo lo métrico (convergencia, completitud, continuidad) se hereda.

**Proposición 1.3** (la norma y las operaciones son continuas). En un espacio normado, $\big|\|x\|-\|y\|\big|\le\|x-y\|$, así que la norma es continua. La suma $(x,y)\mapsto x+y$ y el producto por escalares $(\lambda,x)\mapsto\lambda x$ también lo son.

**Demostración · [Proposición 1.3](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-continuidad).** $\|x\|=\|(x-y)+y\|\le\|x-y\|+\|y\|$; intercambiando $x$ e $y$ queda la otra desigualdad. Para la suma, $\|(x+y)-(x_0+y_0)\|\le\|x-x_0\|+\|y-y_0\|$. Para el producto, $\|\lambda x-\lambda_0x_0\|\le|\lambda|\,\|x-x_0\|+|\lambda-\lambda_0|\,\|x_0\|$, que es chico si $x$ está cerca de $x_0$ y $\lambda$ de $\lambda_0$ (con $|\lambda|\le|\lambda_0|+1$). $\blacksquare$

∎

*Diagrama: **De la norma a la topología.** Cuatro cajas de izquierda a derecha unidas por flechas: la norma con sus tres axiomas, la distancia $d(x,y)=\|x-y\|$ (invariante y homogénea), las bolas $B(x,r)$ y la topología con la convergencia en norma y las sucesiones de Cauchy. Debajo, dos recuadros: la métrica discreta no viene de ninguna norma porque no es homogénea, y la norma es continua porque la desigualdad triangular da $|\|x\|-\|y\||\le\|x-y\|$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-diagrama-1))

Con la distancia vienen las ideas de siempre. $x_n\to x$ (**convergencia en norma**, *norm convergence*) significa $\|x_n-x\|\to0$, y $(x_n)$ es **de Cauchy** (*Cauchy sequence*) si $\|x_n-x_m\|\to0$ cuando $n,m\to\infty$. La **bola abierta** (*open ball*) es $B(x,r)=\{y:\|y-x\|<r\}$ y la **bola unitaria cerrada** (*closed unit ball*) es $B_X=\{x:\|x\|\le1\}$. Por la homogeneidad, $B(x,r)=x+rB(0,1)$: todas las bolas son copias trasladadas y escaladas de una sola, y la bola unitaria es **convexa** (*convex*: contiene el segmento entre dos de sus puntos) y **simétrica** (*symmetric*: $x\in B_X\Rightarrow-x\in B_X$): si $\|x\|,\|y\|\le1$ y $t\in[0,1]$, $\|tx+(1-t)y\|\le t+(1-t)=1$. Casi toda la geometría de un espacio normado está en la forma de su bola unitaria; el laboratorio 2 las dibuja.

## Espacio de Banach: normado y completo

**Definición 1.4** (espacio de Banach). Un espacio normado $X$ es **completo** (*complete*) si toda sucesión de Cauchy converge a un punto de $X$. Un espacio normado completo se llama **espacio de Banach** (*Banach space*), por Stefan Banach.

Toda sucesión convergente es de Cauchy: $\|x_n-x_m\|\le\|x_n-x\|+\|x-x_m\|$. La completitud pide la vuelta, y es una propiedad de la **norma**, no del conjunto: el mismo espacio vectorial puede ser completo con una norma y no con otra.

**Lema 1.5** (una subsucesión que converge). Si $(x_n)$ es de Cauchy y una subsucesión $(x_{n_k})$ converge a $x$, entonces $x_n\to x$.

**Demostración · [Lema 1.5](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-subsucesion).** Dado $\varepsilon>0$, sea $N$ con $\|x_n-x_m\|<\varepsilon/2$ si $n,m\ge N$, y sea $k$ con $n_k\ge N$ y $\|x_{n_k}-x\|<\varepsilon/2$. Para $n\ge N$, $\|x_n-x\|\le\|x_n-x_{n_k}\|+\|x_{n_k}-x\|<\varepsilon$. $\blacksquare$

∎

El primer ejemplo de la galería es el que enseña por qué importa la norma.

**Observación 1.6** (La galería). **Las rampas $f_n$** (entran aquí; vuelven en el [cap. 6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html)): $f_n(x)=0$ si $x\le\tfrac12$, $f_n(x)=n(x-\tfrac12)$ en $[\tfrac12,\tfrac12+\tfrac1n]$ y $f_n(x)=1$ después. Son continuas y suben de $0$ a $1$ en un tramo cada vez más corto.

**Ejemplo 1.7** (C[0, 1] con la norma L¹ no es completo). Sea $\|f\|_1=\int_0^1|f(x)|\,dx$ en $C[0,1]$. Es una norma: (N2) y (N3) vienen de las de la integral y, si $\|f\|_1=0$ con $f$ continua, $f=0$. Con las rampas $f_n$ de la galería, $\int_0^1f_n=\tfrac12-\tfrac1{2n}$ y $f_n\le f_m$ si $n<m$, así que

$$
\|f_n-f_m\|_1=\int_0^1(f_m-f_n)=\frac1{2n}-\frac1{2m}\qquad(n<m),\tag{1.1}
$$

que es menor que $1/(2n)$: la sucesión es de Cauchy en $\|\cdot\|_1$. Pero no converge en $C[0,1]$. Si $\|f_n-g\|_1\to0$ con $g$ continua, entonces $\int_0^{1/2}|g|=\int_0^{1/2}|f_n-g|\le\|f_n-g\|_1\to0$, así que $g=0$ en $[0,\tfrac12]$ (continua y no negativa con integral cero). Y para cada $\delta>0$, si $n>1/\delta$ se tiene $f_n=1$ en $[\tfrac12+\delta,1]$, y $\int_{1/2+\delta}^1|1-g|\le\|f_n-g\|_1\to0$ da $g=1$ en $[\tfrac12+\delta,1]$. Una $g$ que vale $0$ hasta $\tfrac12$ y $1$ después salta: no es continua. El «límite» natural es el escalón $u=\mathbb 1_{(1/2,1]}$, con $\|f_n-u\|_1=\tfrac1{2n}$, que se escapó de $C[0,1]$.

Con la **norma del supremo** (*supremum norm*, la del máximo de $|f|$) el mismo conjunto se porta distinto: $\|f_n-f_{2n}\|_\infty=\tfrac12$ para todo $n$ (la diferencia sube hasta $\tfrac12$ en $x=\tfrac12+\tfrac1{2n}$), así que las rampas ni siquiera son de Cauchy. El laboratorio muestra las dos normas lado a lado.

> **Laboratorio interactivo: Una sucesión de funciones continuas que es de Cauchy en la norma L¹ y cuyo límite es un escalón: mira cómo se escapa de C[0, 1]**
>
> Mueve $n$ y $m$ para elegir dos rampas $f_n$ y $f_m$. Con «Norma L¹» se sombrea el área entre sus gráficas, y la lectura da $\|f_n-f_m\|_1=\tfrac1{2n}-\tfrac1{2m}$ y $\|f_n-u\|_1=\tfrac1{2n}$, la distancia al escalón $u$ (en verde). Con «Norma del supremo» se marca la mayor altura entre las gráficas, $1-n/m$. La gráfica de abajo compara $\|f_n-f_{2n}\|_1=\tfrac1{4n}$, que baja a cero, con $\|f_n-f_{2n}\|_\infty=\tfrac12$, que no. El laboratorio arranca en $n=2$, $m=4$, donde la distancia $L^1$ vale $0{,}125$.
>
> Mueve n y m: las dos rampas se parecen cada vez más en L¹ aunque la mayor altura entre ellas no baje de 1/2 cuando m = 2n. Abajo, la distancia entre fₙ y f₂ₙ para cada n.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-lab-1

*Diagrama: **Las rampas y el escalón.** Las gráficas de $f_2$, $f_4$ y $f_8$ en $[0,1]$: cada una vale $0$ hasta $1/2$, sube en línea recta y vale $1$ desde $1/2+1/n$. En verde, el escalón $u$ que salta en $1/2$, con un círculo vacío en $(1/2,1)$. El área entre $f_4$ y el escalón, $1/8$, sombreada en naranja. A la derecha, tres cajas: en $L^1$ las rampas se juntan ($1/(2n)-1/(2m)$), en el supremo no ($1/2$), y la conclusión: $(C[0,1],\|\cdot\|_1)$ no es completo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-diagrama-2))

Hay dos reglas de lectura. Un subespacio de un Banach es de Banach exactamente cuando es cerrado, y todo normado se puede completar.

**Proposición 1.8** (subespacio completo y subespacio cerrado). Sea $Y$ un subespacio de un espacio normado $X$. (a) Si $X$ es de Banach e $Y$ es cerrado, $Y$ es de Banach. (b) Si $Y$ es completo (con la norma de $X$), $Y$ es cerrado en $X$.

**Demostración · [Proposición 1.8](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-cerrado).** (a) Una sucesión de Cauchy en $Y$ lo es en $X$, converge a un $x\in X$, y $x\in Y$ por ser $Y$ cerrado. (b) Si $y_n\in Y$ y $y_n\to x\in X$, $(y_n)$ es de Cauchy, converge a algún $y\in Y$ por completitud de $Y$, y por la unicidad del límite $x=y\in Y$. $\blacksquare$

∎

La **completación** (*completion*) de un normado $X$ es un Banach $\tilde X$ que contiene a $X$ como subespacio **denso** (*dense*: sus puntos se acercan tanto como se quiera a cualquiera de $\tilde X$); existe y es única salvo **isometría** (*isometry*: biyección lineal que conserva la norma; [Topología, cap. 2](https://aaramirez.github.io/mate-topologia/02-convergencia-y-completitud.html), con la norma extendida por continuidad). La de $(C[0,1],\|\cdot\|_1)$ es $L^1[0,1]$, el espacio de la integral de Lebesgue ([Teoría de la medida, cap. 8](https://aaramirez.github.io/medida/08-espacios-lp.html)): el escalón $u$ ya está ahí.

## Los ejemplos: ℓᵖₙ, ℓᵖ, c, c₀, ℓ^∞ y C[a, b] (los espacios Lᵖ y su completitud están en Teoría de la medida)

**Definición 1.9** (los espacios de sucesiones y de funciones). Para $1\le p<\infty$, $\ell^p_n$ es $\mathbb K^n$ con $\|x\|_p=\big(\sum_{i=1}^n|x_i|^p\big)^{1/p}$, y $\ell^\infty_n$ es $\mathbb K^n$ con $\|x\|_\infty=\max_i|x_i|$. Para sucesiones $x=(x_k)_{k\ge1}$:

- $\ell^p$ ($1\le p<\infty$) son las que cumplen $\sum_k|x_k|^p<\infty$, con $\|x\|_p=(\sum_k|x_k|^p)^{1/p}$.
- $\ell^\infty$ son las acotadas, con $\|x\|_\infty=\sup_k|x_k|$.
- $c$ son las convergentes y $c_0$ las que tienden a $0$, con $\|\cdot\|_\infty$.
- $c_{00}$ son las que tienen finitos términos distintos de cero, con $\|\cdot\|_\infty$.
- $C[a,b]$ (más en general $C(K)$, con $K$ compacto) son las funciones continuas con $\|f\|_\infty=\max|f|$.

Que $\|\cdot\|_p$ cumpla (N3) es la desigualdad de Minkowski (*Minkowski's inequality*) de la sección siguiente; las demás propiedades de norma son inmediatas. Los espacios $L^p[0,1]$ (clases de funciones con $\int|f|^p<\infty$) se nombran aquí y se usan desde el [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html); su definición y su completitud son de Teoría de la medida.

**Observación 1.10** (La galería). **Las piezas de este capítulo.** $\ell^p$ y $\ell^p_n$ (entran aquí): las sucesiones de potencia $p$ sumable, y $\mathbb R^n$ con la norma $p$. $c$, $c_0$, $c_{00}$ (entran aquí): convergentes, que tienden a $0$ y finitas; $c_{00}$ no es completo. $C[a,b]$ (entra aquí): continuas con el supremo. $L^p[0,1]$ (se nombra aquí; vuelve en el [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html)). **La base canónica $e_n$** (*canonical basis*; entra aquí): la sucesión con $1$ en el lugar $n$ y $0$ en los demás; está en todos los $\ell^p$, en $c_0$ y en $c_{00}$, y $\|e_n\|_p=1$.

Un par de cuentas cortas ordenan la lista. Si $x\in\ell^p$ y $p\le q<\infty$, la sucesión es acotada por $\|x\|_p$ y, para $\|x\|_p=1$, $|x_k|\le1$ da $|x_k|^q\le|x_k|^p$, de donde $\|x\|_q\le1$. Por homogeneidad:

**Proposición 1.11** (la cadena de inclusiones). Para $1\le p\le q<\infty$: $\|x\|_\infty\le\|x\|_q\le\|x\|_p$; y si $p<q$,

$$
c_{00}\subset\ell^1\subset\ell^p\subset\ell^q\subset c_0\subset c\subset\ell^\infty ,\tag{1.2}
$$

con todas las inclusiones estrictas. En $[0,1]$, con la medida de Lebesgue, la cadena de $L^p$ va al revés.

**Demostración · [Proposición 1.11](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-inclusiones).** Si $x\ne0$, $y=x/\|x\|_p$ cumple $\|y\|_p=1$, así que $|y_k|\le1$ y $|y_k|^q\le|y_k|^p$; sumando, $\|y\|_q^q\le1$, es decir $\|x\|_q\le\|x\|_p$. Cada $|x_k|\le\|x\|_q$, de donde $\|x\|_\infty\le\|x\|_q$. Si $x\in\ell^q$, $|x_k|^q\to0$ (término de una serie convergente), luego $x\in c_0$; $c_0\subset c\subset\ell^\infty$ porque una sucesión convergente está acotada. Estrictas: para $p<q$, $x_n=n^{-2/(p+q)}$ está en $\ell^q$ (porque $2q/(p+q)>1$) y no en $\ell^p$ (porque $2p/(p+q)<1$), por el criterio $\sum n^{-s}<\infty\iff s>1$ de la nota de abajo; $(1/n^2)\in\ell^1\setminus c_{00}$; $(1/\ln(n+1))$ está en $c_0$ y en ningún $\ell^p$; $(1,1,1,\dots)\in c\setminus c_0$ y $((-1)^n)\in\ell^\infty\setminus c$. $\blacksquare$

∎

La nota de la prueba: $\sum n^{-s}$ converge si y solo si $s>1$. Para $s>1$, $\sum_{n\ge2}n^{-s}\le\int_1^\infty t^{-s}dt=\frac1{s-1}$; para $s\le1$, $\sum_{n\le N}n^{-s}\ge\int_1^{N+1}t^{-s}dt\to\infty$. En particular $(1/n)\in\ell^p$ si y solo si $p>1$: es el ejemplo de sucesión que tiende a $0$ y no es sumable.

### Práctica (en la terminal): Cuándo la sucesión 1/n está en ℓᵖ: la norma truncada contra N

Vas a crear la carpeta de prácticas del curso, `funcional`, con su entorno virtual, y a calcular la norma $\ell^p$ de $(1,\tfrac12,\dots,\tfrac1N)$ para $p=1$, $1{,}5$ y $2$. Necesitas Python 3.10 o más reciente. Todas las prácticas del curso usan esta misma carpeta; estos comandos la crean e instalan NumPy, SciPy y Matplotlib.

```
# Windows
mkdir $HOME\funcional
cd $HOME\funcional
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy matplotlib

# macOS y Linux
mkdir -p ~/funcional
cd ~/funcional
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib
```

1. Guarda este programa como `normas_lp.py` dentro de `funcional` y ejecútalo con `python normas_lp.py`.

```
"""Norma ℓ^p de la sucesión (1/n) truncada en N términos, para p = 1, 1.5 y 2.

Uso: python normas_lp.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import zeta

def norma_truncada(p, N):
    """Norma ℓ^p de (1, 1/2, ..., 1/N)."""
    n = np.arange(1, N + 1, dtype=float)
    return np.sum(n ** -p) ** (1 / p)

Ns = np.unique(np.logspace(0, 5, 60).astype(int))
print("      N       p=1     p=1.5       p=2")
for N in (10, 100, 1000, 100_000):
    print(f"{N:>7}  {norma_truncada(1, N):9.6f}  {norma_truncada(1.5, N):9.6f}  {norma_truncada(2, N):9.6f}")

# Para p > 1 la norma sube hacia zeta(p)^(1/p); para p = 1 no tiene tope.
for p in (1.5, 2):
    print(f"límite para p = {p}: zeta({p})^(1/{p}) = {zeta(p) ** (1 / p):.6f}")

fig, ax = plt.subplots(figsize=(6.5, 4))
for p, color in ((1, "tab:red"), (1.5, "tab:blue"), (2, "tab:green")):
    ax.plot(Ns, [norma_truncada(p, N) for N in Ns], color=color, label=f"p = {p}")
    if p > 1:
        ax.axhline(zeta(p) ** (1 / p), color=color, ls="--", lw=0.8)
ax.set_xscale("log")
ax.set_xlabel("N (términos)")
ax.set_ylabel("norma ℓ^p de (1/n), n ≤ N")
ax.set_title("La sucesión (1/n) está en ℓ^p si y solo si p > 1")
ax.legend()
fig.tight_layout()
plt.savefig("normas_lp.png")
plt.show()
```

2. Cambia los exponentes en las dos listas del programa, `(1.5, 2)` en el bucle de los límites y `(1, 1.5, 2)` en el de la gráfica (prueba $p=1{,}1$ y $p=3$; en el de la gráfica cada $p$ lleva su color), y vuelve a correrlo. En esta máquina, con los exponentes originales, la salida fue:

```
      N       p=1     p=1.5       p=2
     10   2.928968   1.584932   1.244897
    100   5.187378   1.798967   1.278665
   1000   7.485471   1.866078   1.282160
 100000  12.090146   1.893747   1.282546
límite para p = 1.5: zeta(1.5)^(1/1.5) = 1.896810
límite para p = 2: zeta(2)^(1/2) = 1.282550
```

**Qué observar:** con $p=1$ la norma sigue subiendo (crece como $\ln N$: de $5{,}19$ con $N=100$ a $12{,}09$ con $N=10^5$) y no tiene cota: $(1/n)\notin\ell^1$. Con $p>1$ se estabiliza: para $p=1{,}5$ pasa de $1{,}8661$ ($N=1000$) a $1{,}8937$ ($N=10^5$), hacia $\zeta(1{,}5)^{2/3}=1{,}8968$; para $p=2$, de $1{,}2822$ a $1{,}2825$, hacia $\pi/\sqrt6=1{,}28255$. Que la sucesión esté o no en $\ell^p$ es decidir si ese número se estabiliza.

*Diagrama: **Mapa de inclusiones.** Una fila de seis cajas unidas por el signo ⊂: $\ell^1$, $\ell^2$, $\ell^p$ con $p$ grande, $c_0$, $c$ y $\ell^\infty$, con la desigualdad de normas $\|x\|_\infty\le\|x\|_q\le\|x\|_p\le\|x\|_1$ debajo. Más abajo, $c_{00}$ con flechas verdes de «denso» hacia $\ell^p$ y $c_0$ y flechas naranja discontinuas de «no denso» hacia $c$ y $\ell^\infty$. Al fondo, en $[0,1]$, la cadena contraria $C[0,1]\subset L^\infty\subset L^2\subset L^1$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-diagrama-3))

*Diagrama: **Las bolas unitarias de $\ell^p_2$.** En el plano, cinco curvas anidadas para $p=1$, $1{,}5$, $2$, $4$ e $\infty$: un rombo, una forma redondeada con picos, el círculo, un cuadrado de esquinas redondas y el cuadrado de lado $2$. A la derecha, una tabla con la norma del punto $(1,1)$ en cada caso, $2$; $1{,}5874$; $1{,}4142$; $1{,}1892$ y $1$, que baja al crecer $p$ porque las bolas se hinchan.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-diagrama-4))

La forma de la bola cuenta qué espacio es. Un **punto extremo** (*extreme point*) de un convexo $C$ es un punto que no es el punto medio de dos puntos distintos de $C$.

**Proposición 1.12** (puntos extremos de las bolas de ℓᵖₙ). Sea $B$ la bola unitaria cerrada de $\ell^p_n$ sobre $\mathbb R$ (sobre $\mathbb C$ los extremos son otros: en $\ell^1_n$ los $\lambda e_i$ con $|\lambda|=1$, y en $\ell^\infty_n$ hay infinitos). (a) Si $p=1$, sus puntos extremos son los $2n$ vértices $\pm e_i$. (b) Si $p=\infty$, son los $2^n$ vértices $(\pm1,\dots,\pm1)$. (c) Si $1<p<\infty$, **todos** los puntos de la superficie $\|x\|_p=1$ son extremos (la bola es estrictamente convexa).

**Demostración · [Proposición 1.12](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-bolas).** (a) Un $x$ con $\|x\|_1=1$ y dos coordenadas no nulas $x_i,x_j$ no es extremo: con $v=\operatorname{sgn}(x_i)e_i-\operatorname{sgn}(x_j)e_j$ y $0<t<\min(|x_i|,|x_j|)$, los puntos $x\pm tv$ siguen en la superficie ($|x_i|\pm t$ y $|x_j|\mp t$ suman lo mismo), son distintos y $x$ es su punto medio. Y $e_i=\frac12(u+w)$ con $\|u\|_1,\|w\|_1\le1$ obliga a $1=\frac12(u_i+w_i)\le\frac12(|u_i|+|w_i|)\le1$, luego $u_i=w_i=1$, y como $\sum_{j\ne i}|u_j|\le1-|u_i|=0$, $u=w=e_i$.

(b) Si $\|x\|_\infty=1$ y algún $|x_i|<1$, $x$ es el punto medio de $x\pm te_i$ para $t$ pequeño, ambos en la bola. Un vértice $v$ con $v_i=\pm1$ en todas las coordenadas es extremo: $v_i=\frac12(u_i+w_i)$ con $|u_i|,|w_i|\le1$ fuerza $u_i=w_i=v_i$.

(c) Sean $\|x\|_p=\|y\|_p=1$ con $x\ne y$. Como $t\mapsto|t|^p$ es estrictamente convexa en $\mathbb K$ para $p>1$, $\big|\frac{x_i+y_i}2\big|^p<\frac12(|x_i|^p+|y_i|^p)$ en toda coordenada con $x_i\ne y_i$ (hay alguna) y $\le$ en las demás. Sumando, $\|\frac{x+y}2\|_p^p<1$. Entonces un punto $z$ con $\|z\|_p=1$ no es el punto medio de dos puntos distintos de la bola: si lo fuera con alguno de norma menor que $1$, la desigualdad triangular daría $\|z\|_p<1$; y si los dos tuvieran norma $1$, acabamos de ver que $\|z\|_p<1$. $\blacksquare$

∎

Para $p<1$ la fórmula $(\sum|x_i|^p)^{1/p}$ no es una norma: la «bola» no es convexa (ejercicio 4) y falla (N3). Por eso el curso trabaja con $1\le p\le\infty$.

> **Laboratorio interactivo: Las bolas unitarias de ℓᵖ en R³: mueve p y mira cómo cambia la forma y dónde están sus puntos extremos**
>
> Mueve el deslizador de $p$ de $1$ a $\infty$ (recorre $1/p$ de $1$ a $0$) y gira la figura con el dedo. Con $p=1$ es un octaedro con 6 puntos extremos; al subir $p$ las caras se redondean, hasta $p=2$, la esfera, donde todos los puntos de la superficie son extremos; para $p$ grande se acerca al cubo, y con $p=\infty$ vuelve a tener 8 vértices. La lectura da $\|(1,1,1)\|_p=3^{1/p}$ y cuenta los puntos extremos. Los botones llevan a $p=1$, $1{,}5$, $2$, $4$ e $\infty$.
>
> Arrastra sobre la figura para girarla (también con el dedo) o usa los deslizadores. El deslizador de p recorre 1/p de 1 a 0: de p = 1 hasta p = ∞.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-lab-2

La completitud de la lista es el otro hecho que se necesita. Para no repetir pruebas, conviene hacerla en el espacio de las funciones acotadas sobre un conjunto cualquiera.

**Teorema 1.13** (ℓ∞, c, c₀ y C[a, b] son de Banach). Sea $S$ un conjunto y $B(S)$ el espacio de las funciones acotadas $S\to\mathbb K$ con $\|f\|_\infty=\sup_S|f|$. Entonces $B(S)$ es de Banach; en particular $\ell^\infty=B(\mathbb N)$. Además $c$ es cerrado en $\ell^\infty$, $c_0$ es cerrado en $c$, y si $K$ es un espacio métrico compacto, $C(K)$ es cerrado en $B(K)$. Por la [Proposición 1.8](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-cerrado), $c$, $c_0$ y $C[a,b]$ son de Banach.

**Demostración · [Teorema 1.13](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-completos).** *$B(S)$ es completo.* Sea $(f_n)$ de Cauchy. Para cada $s$, $|f_n(s)-f_m(s)|\le\|f_n-f_m\|_\infty$, así que $(f_n(s))$ es de Cauchy en $\mathbb K$ y converge a un $f(s)$. Dado $\varepsilon>0$ y $N$ con $\|f_n-f_m\|_\infty<\varepsilon$ si $n,m\ge N$, haciendo $m\to\infty$ en $|f_n(s)-f_m(s)|<\varepsilon$ queda $|f_n(s)-f(s)|\le\varepsilon$ para todo $s$ y $n\ge N$. Entonces $f$ es acotada ($|f|\le\|f_N\|_\infty+\varepsilon$) y $\|f_n-f\|_\infty\le\varepsilon$: $f_n\to f$ en $B(S)$.

*$c$ es cerrado en $\ell^\infty$.* Sean $x^{(n)}\in c$ con $\|x^{(n)}-x\|_\infty\to0$. Dado $\varepsilon>0$, elige $n$ con $\|x^{(n)}-x\|_\infty<\varepsilon/3$ y luego $K$ con $|x^{(n)}_j-x^{(n)}_k|<\varepsilon/3$ para $j,k\ge K$. Entonces $|x_j-x_k|\le|x_j-x^{(n)}_j|+|x^{(n)}_j-x^{(n)}_k|+|x^{(n)}_k-x_k|<\varepsilon$: $(x_k)$ es de Cauchy en $\mathbb K$ y converge.

*$c_0$ es cerrado en $c$.* Con las mismas $x^{(n)}\in c_0$ y $\|x^{(n)}-x\|_\infty\to0$: para cada $n$, $\limsup_k|x_k|\le\|x-x^{(n)}\|_\infty+\limsup_k|x^{(n)}_k|=\|x-x^{(n)}\|_\infty$, que tiende a $0$ con $n$; luego $x_k\to0$.

*$C(K)$ es cerrado en $B(K)$.* Una función continua en un compacto está acotada, y un límite uniforme de continuas es continuo (argumento de $\varepsilon/3$ del [cap. 10 de Topología](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html), donde también está la completitud de $C[a,b]$). $\blacksquare$

∎

## Hölder y Minkowski aplicados a sucesiones

Falta lo que sostiene a $\ell^p$: que $\|\cdot\|_p$ sea una norma y que $\ell^p$ sea completo. Todo sale de una desigualdad entre números, la de Young, y de dos consecuencias suyas: la desigualdad de Hölder (*Hölder's inequality*) y la de Minkowski.

**Lema 1.14** (desigualdad de Young). Sean $1<p<\infty$ y $q$ con $\frac1p+\frac1q=1$ (**exponentes conjugados**, *conjugate exponents*). Para $a,b\ge0$,

$$
ab\le\frac{a^p}p+\frac{b^q}q ,\tag{1.3}
$$

con igualdad si y solo si $a^p=b^q$.

**Demostración · [Lema 1.14](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-young).** Si $a=0$ o $b=0$ es trivial. Si no, el logaritmo es estrictamente cóncavo, y con los pesos $\frac1p$ y $\frac1q$ (que suman $1$): $\log\!\big(\frac1pa^p+\frac1qb^q\big)\ge\frac1p\log a^p+\frac1q\log b^q=\log a+\log b=\log(ab)$. La igualdad en una función estrictamente cóncava ocurre solo si los dos puntos coinciden: $a^p=b^q$. $\blacksquare$

∎

**Teorema 1.15** (desigualdad de Hölder para sucesiones). Sean $1\le p\le\infty$, $q$ el exponente conjugado ($q=\infty$ si $p=1$) y $x\in\ell^p$, $y\in\ell^q$. Entonces $\sum_k|x_ky_k|<\infty$ y

$$
\sum_{k}|x_ky_k|\le\|x\|_p\,\|y\|_q .\tag{1.4}
$$

Si $1<p<\infty$ y ninguno es cero, hay igualdad si y solo si $|x_k|^p/\|x\|_p^p=|y_k|^q/\|y\|_q^q$ para todo $k$. Con $p=q=2$ es la desigualdad de **Cauchy-Schwarz** (*Cauchy-Schwarz inequality*).

**Demostración · [Teorema 1.15](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-holder).** Para $p=1$: $\sum|x_ky_k|\le\sup_k|y_k|\sum|x_k|$ (y simétricamente para $p=\infty$). Sea $1<p<\infty$ y sean $x,y$ no nulos (si no, es trivial). Con $a_k=|x_k|/\|x\|_p$ y $b_k=|y_k|/\|y\|_q$, la desigualdad de Young da $a_kb_k\le a_k^p/p+b_k^q/q$ para cada $k$. Sumando, $\sum a_kb_k\le\frac1p\sum a_k^p+\frac1q\sum b_k^q=\frac1p+\frac1q=1$, y multiplicar por $\|x\|_p\|y\|_q$ es [(1.4)](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#eq:af01-holder). La igualdad exige igualdad en cada término de Young, es decir $a_k^p=b_k^q$. $\blacksquare$

∎

**Teorema 1.16** (desigualdad de Minkowski para sucesiones). Si $1\le p\le\infty$ y $x,y\in\ell^p$, entonces $x+y\in\ell^p$ y $\|x+y\|_p\le\|x\|_p+\|y\|_p$.

**Demostración · [Teorema 1.16](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-minkowski).** Para $p=1$ y $p=\infty$ sale de $|x_k+y_k|\le|x_k|+|y_k|$. Sea $1<p<\infty$, $q=p/(p-1)$ (así $(p-1)q=p$) y $s_k=|x_k+y_k|$. Con sumas hasta $N$:

$$
\sum_{k\le N}s_k^p\le\sum_{k\le N}|x_k|\,s_k^{p-1}+\sum_{k\le N}|y_k|\,s_k^{p-1}\le\big(\|x\|_p+\|y\|_p\big)\Big(\sum_{k\le N}s_k^{p}\Big)^{1/q},\tag{1.5}
$$

donde cada sumando usa Hölder con los exponentes $p$ y $q$ (y $\sum s_k^{(p-1)q}=\sum s_k^p$). Si la suma es $>0$, se divide por $(\sum_{k\le N}s_k^p)^{1/q}$ y queda $(\sum_{k\le N}s_k^p)^{1/p}\le\|x\|_p+\|y\|_p$. Como la cota no depende de $N$, la serie $\sum s_k^p$ converge y se pasa al límite. $\blacksquare$

∎

**Corolario 1.17** (ℓᵖ es un espacio normado). Para $1\le p\le\infty$, $\ell^p$ es un subespacio vectorial de $\mathbb K^{\mathbb N}$ y $\|\cdot\|_p$ es una norma: (N1) y (N2) son inmediatas, (N3) es la [Teorema 1.16](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-minkowski). Lo mismo vale para $\ell^p_n$.

**Observación 1.18** (los casos de igualdad). En Minkowski con $1<p<\infty$ hay igualdad solo si los pasos de [(1.5)](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#eq:af01-mink) son igualdades: la triangular de $\mathbb K$ y los dos Hölder, que piden $|x_k|^p$ y $|y_k|^p$ proporcionales a $s_k^p$. Entonces $x$ es un múltiplo no negativo de $y$ (o al revés). Con $p=1$ basta que $x_k$ e $y_k$ tengan el mismo signo en cada coordenada. El laboratorio lleva los vectores a cada caso.

> **Laboratorio interactivo: Hölder y Minkowski con números: escribe dos vectores de R⁵ y elige p; mira cada término de las dos desigualdades, la holgura que queda y el caso de igualdad**
>
> Escribe $x$ e $y$ (arrancan en $x=(3,-1,2,0,1)$, $y=(1,2,-2,4,1)$) y elige $p$ con el deslizador, o marca $p=\infty$. Las barras de arriba son la prueba de Hölder coordenada a coordenada: cada término $|x_iy_i|/(\|x\|_p\|y\|_q)$ queda por debajo de su cota de Young, y las cotas suman $1$. Abajo, $\|x+y\|_p$ contra $\|x\|_p+\|y\|_p$. La lectura da las dos holguras. Con $p=2$, $\sum|x_iy_i|=10$ frente a $19{,}7484$ y $\|x+y\|_2=6{,}0828$ frente a $8{,}9720$. Los botones llevan a los casos de igualdad.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-lab-3

*Diagrama: **De Young a la norma de ℓᵖ.** Tres cajas en fila unidas por flechas: Young ($ab\le a^p/p+b^q/q$), Hölder y Minkowski, esta última con la desigualdad triangular. Debajo de cada una, un recuadro: la igualdad en Young ($a^p=b^q$), Cauchy-Schwarz como Hölder con $p=q=2$, y «$\ell^p$ es normado». Abajo, en naranja, los casos de igualdad de Hölder ($|y_k|=c|x_k|^{p-1}$) y de Minkowski (una sucesión es múltiplo no negativo de la otra).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-diagrama-5))

Con Minkowski en la mano, la completitud de $\ell^p$ sigue el mismo guion que la de $B(S)$: coordenadas, candidato, y las sumas finitas hacen el trabajo.

**Teorema 1.19** (ℓᵖ es de Banach). Para $1\le p<\infty$, $\ell^p$ es un espacio de Banach.

**Demostración · [Teorema 1.19](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-lp-banach).** Sea $(x^{(n)})$ de Cauchy en $\ell^p$ y $\varepsilon>0$: hay $N$ con $\|x^{(n)}-x^{(m)}\|_p<\varepsilon$ si $n,m\ge N$. Para cada coordenada $k$, $|x^{(n)}_k-x^{(m)}_k|\le\|x^{(n)}-x^{(m)}\|_p$: $(x^{(n)}_k)_n$ es de Cauchy en $\mathbb K$ y converge a un $x_k$. Sea $x=(x_k)$. Para todo $K$ y $n,m\ge N$, $\sum_{k\le K}|x^{(n)}_k-x^{(m)}_k|^p<\varepsilon^p$; como es una suma **finita**, se puede hacer $m\to\infty$ término a término: $\sum_{k\le K}|x^{(n)}_k-x_k|^p\le\varepsilon^p$. La cota no depende de $K$; con $K\to\infty$, $x^{(n)}-x\in\ell^p$ y $\|x^{(n)}-x\|_p\le\varepsilon$ para $n\ge N$. Entonces $x=x^{(N)}-(x^{(N)}-x)\in\ell^p$ (Minkowski) y $x^{(n)}\to x$ en $\ell^p$. $\blacksquare$

∎

*Diagrama: **La demostración de que $\ell^p$ es completo.** Un diagrama de flujo de seis pasos en columna: una sucesión de Cauchy de vectores; cada coordenada es de Cauchy en $\mathbb K$ (porque una coordenada pesa menos que la norma); la completitud de $\mathbb K$ da el candidato límite $x$; las sumas finitas con $m\to\infty$ dan $\sum_{k\le K}|x^{(n)}_k-x_k|^p\le\varepsilon^p$; $K\to\infty$ da $\|x^{(n)}-x\|_p\le\varepsilon$ y, con Minkowski, $x\in\ell^p$; conclusión. A la derecha de cada paso, qué hipótesis se usa.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-diagrama-6))

Así se prueban todos los de la lista: coordenada a coordenada (o punto a punto) hay un límite, y la norma decide si ese límite pertenece al espacio y si la convergencia ocurre en norma.

## Un criterio de completitud: toda serie absolutamente convergente converge

Una **serie** $\sum x_k$ en un normado converge si lo hacen sus sumas parciales $S_N=\sum_{k\le N}x_k$, y es **absolutamente convergente** (*absolutely convergent*) si $\sum\|x_k\|<\infty$. En $\mathbb R$, absoluta implica convergente por la completitud. El criterio dice que eso caracteriza a los Banach.

**Teorema 1.20** (criterio de las series absolutamente convergentes). Un espacio normado $X$ es de Banach si y solo si toda serie absolutamente convergente en $X$ converge.

**Demostración · [Teorema 1.20](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-series).** (⇒) Sea $\sum\|x_k\|<\infty$. Para $N<M$, $\|S_M-S_N\|=\big\|\sum_{N<k\le M}x_k\big\|\le\sum_{N<k\le M}\|x_k\|$, que es chico para $N$ grande porque es un trozo de la cola de una serie convergente. Entonces $(S_N)$ es de Cauchy y converge por completitud.

(⇐) Sea $(x_n)$ de Cauchy. Elige $n_1<n_2<\cdots$ tales que $\|x_m-x_n\|<2^{-k}$ si $m,n\ge n_k$. Sean $y_1=x_{n_1}$ y $y_k=x_{n_k}-x_{n_{k-1}}$ para $k\ge2$. Como $n_k,n_{k-1}\ge n_{k-1}$, $\|y_k\|<2^{-(k-1)}$, y $\sum\|y_k\|\le\|x_{n_1}\|+\sum_{k\ge2}2^{-(k-1)}<\infty$. Por hipótesis $\sum y_k$ converge; sus sumas parciales son $y_1+\dots+y_k=x_{n_k}$ (se telescopan), así que $x_{n_k}\to x$ para algún $x$. Por el [Lema 1.5](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-subsucesion), toda la sucesión $x_n\to x$. $\blacksquare$

∎

*Diagrama: **Las dos direcciones del criterio.** Dos columnas de cuatro pasos. Izquierda, «Banach ⇒ las series absolutas convergen»: $\sum\|x_k\|<\infty$; $\|S_M-S_N\|\le\sum_{N<k\le M}\|x_k\|$; las sumas parciales son de Cauchy; $X$ completo, la serie converge. Derecha, «las series absolutas convergen ⇒ Banach»: de una sucesión de Cauchy se extrae una subsucesión con saltos menores que $2^{-k}$; la serie de saltos es absolutamente convergente; converge y sus sumas parciales son la subsucesión; Cauchy más subsucesión convergente da que toda la sucesión converge.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-diagrama-7))

El criterio sirve para probar completitud sin elegir candidato, como en el cociente de la sección siguiente, y al revés: en un espacio incompleto debe existir una serie absolutamente convergente que no suma.

> **Laboratorio interactivo: Series absolutamente convergentes: suma una serie en C[0, 1] y mira las sumas parciales formar una sucesión de Cauchy; en los polinomios con el supremo, mira la serie de eˣ salirse del espacio**
>
> Elige una serie y el número de términos $N$. Arriba, las sumas parciales (azul) y la suma (verde); abajo, las barras son las normas $\|x_k\|_\infty$ y la curva su suma acumulada, que se estabiliza cuando la serie es absolutamente convergente. Con $\sum x^k/k!$ en $C[0,1]$ el error $\|e^x-S_N\|_\infty$ vale $0{,}2183$ para $N=2$, $1{,}615\cdot10^{-3}$ para $N=5$ y $2{,}731\cdot10^{-8}$ para $N=10$. Cambia el espacio a los polinomios $\mathcal P[0,1]$: las sumas parciales siguen siendo de Cauchy, pero el límite $e^x$ ya no está en el espacio. La alternada y la armónica muestran dos fallos distintos.
>
> Arriba, las sumas parciales Sₙ y su límite. Abajo, las barras son ‖xₖ‖∞ y la curva es la suma acumulada ∑‖xₖ‖∞: si se estabiliza, la serie es absolutamente convergente y las sumas parciales forman una sucesión de Cauchy.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-lab-4

## Construcciones: el cociente por un subespacio cerrado y el producto de normados

Dos maneras de fabricar un Banach nuevo con uno viejo. La primera es la de «identificar los vectores que difieren en $M$».

Sea $M$ un subespacio de $X$. El **espacio cociente** (*quotient space*) $X/M$ es el conjunto de las clases $x+M=\{x+m:m\in M\}$, con la suma y el producto por escalares de siempre (el espacio vectorial cociente de Álgebra lineal). Su tamaño se mide por la distancia más corta desde el origen:

$$
\|x+M\|=\inf_{m\in M}\|x+m\|=\operatorname{dist}(x,M).\tag{1.6}
$$

**Teorema 1.21** (el cociente por un cerrado es de Banach). Si $M$ es un subespacio **cerrado** de un espacio normado $X$, [(1.6)](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#eq:af01-cociente) es una norma en $X/M$. Si además $X$ es de Banach, $X/M$ es de Banach.

**Demostración · [Teorema 1.21](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-cociente).** *Es una norma.* (N2): para $\lambda\ne0$, $\inf_m\|\lambda x+m\|=\inf_m|\lambda|\,\|x+m/\lambda\|=|\lambda|\,\|x+M\|$, y $\lambda=0$ es trivial. (N3): dados $\varepsilon>0$ y $m_1,m_2\in M$ con $\|x+m_1\|<\|x+M\|+\varepsilon$ y $\|y+m_2\|<\|y+M\|+\varepsilon$, $\|(x+y)+M\|\le\|x+y+m_1+m_2\|<\|x+M\|+\|y+M\|+2\varepsilon$. (N1): si $\|x+M\|=0$, hay $m_n\in M$ con $\|x+m_n\|\to0$, o sea $-m_n\to x$; como $M$ es cerrado, $x\in M$ y $x+M=M=0$ en el cociente. Aquí se usa que $M$ sea cerrado.

*Es completo.* Sea $\sum(x_n+M)$ absolutamente convergente, $\sum\|x_n+M\|<\infty$. Elige $m_n\in M$ con $\|x_n+m_n\|<\|x_n+M\|+2^{-n}$. Entonces $\sum\|x_n+m_n\|<\infty$, y por el [Teorema 1.20](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-series) la serie $\sum(x_n+m_n)$ converge en $X$ a un $s$. La aplicación $\pi(y)=y+M$ cumple $\|\pi(y)\|\le\|y\|$ y es lineal, así que $\big\|\sum_{n\le N}(x_n+M)-(s+M)\big\|=\|\pi(\sum_{n\le N}(x_n+m_n)-s)\|\le\|\sum_{n\le N}(x_n+m_n)-s\|\to0$. La serie del cociente converge a $s+M$, y el criterio da que $X/M$ es de Banach. $\blacksquare$

∎

**Ejemplo 1.22** (dos cocientes de la galería). (a) $C[0,1]/M$ con $M=\{f:f(0)=0\}$ (cerrado: la evaluación en $0$ es continua en el supremo). Para $f\in C[0,1]$, $\|f+M\|_\infty=|f(0)|$: si $g\in M$, $\|f-g\|_\infty\ge|f(0)-g(0)|=|f(0)|$, y la igualdad se alcanza con $g=f-f(0)$. Así el cociente es $\mathbb K$ con el valor absoluto.

(b) $c/c_0\cong\mathbb K$ con $\|x+c_0\|=|\lim x_k|$. Si $L=\lim x_k$ y $m\in c_0$, $\|x+m\|_\infty\ge\limsup_k|x_k+m_k|=|L|$; y $m_k=L-x_k\in c_0$ da $x+m=(L,L,\dots)$ de norma $|L|$. La norma del cociente es «el valor al que se estabiliza».

*Diagrama: **El cociente de ℝ² por una recta.** El plano con la recta $M$ generada por $(1,1)$ y la clase $x+M$ del punto $x=(1,0)$, una recta paralela. Tres bolas centradas en el origen tocan esa recta: el círculo de radio $0{,}7071$ (norma 2), el rombo de radio $1$ (norma 1, toca en $x$) y el cuadrado de radio $\tfrac12$ (norma $\infty$, toca en su esquina). A la derecha, tres cajas con esos valores de $\|x+M\|$ y una nota: la norma de la clase es la distancia del origen a ella.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-diagrama-8))

La segunda construcción es la suma directa. En $X\times Y$ (la suma coordenada a coordenada), $\|(x,y)\|_\infty=\max(\|x\|,\|y\|)$ es una norma y $(x_n,y_n)\to(x,y)$ si y solo si $x_n\to x$ e $y_n\to y$. Una sucesión de pares es de Cauchy si y solo si lo son las dos coordenadas, y entonces converge: si $X$ e $Y$ son de Banach, $X\times Y$ también.

## Un normado que no es completo: los polinomios con la norma del supremo

**Observación 1.23** (La galería). **Los polinomios $\mathcal P[0,1]$** (entran aquí; vuelven en el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html), con la derivada, y en el [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html)): las funciones $x\mapsto\sum_{k\le d}a_kx^k$ en $[0,1]$ con $\|p\|_\infty=\max_{[0,1]}|p|$.

**Teorema 1.24** (los polinomios no son completos con el supremo). $(\mathcal P[0,1],\|\cdot\|_\infty)$ no es un espacio de Banach.

**Demostración · [Teorema 1.24](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-polinomios).** Sean $p_N(x)=\sum_{k\le N}x^k/k!$. Para $N<M$, $\|p_M-p_N\|_\infty\le\sum_{N<k\le M}1/k!$ (porque $|x^k|\le1$ en $[0,1]$), que tiende a $0$: la sucesión es de Cauchy en $\mathcal P[0,1]$; es decir, la serie $\sum x^k/k!$ es absolutamente convergente. Converge en $C[0,1]$, que es de Banach, a una función $f$; veamos que $f=e^x$: por el desarrollo de Taylor con resto de Lagrange, $|e^x-p_N(x)|\le e^{\xi}x^{N+1}/(N+1)!\le e/(N+1)!\to0$ en $[0,1]$. Si $p_N\to q$ en $\mathcal P[0,1]$, también $p_N\to q$ en $C[0,1]$ y por la unicidad del límite $q=e^x$. Pero un polinomio de grado $d$ tiene derivada de orden $d+1$ igual a cero y la de $e^x$ no se anula nunca: $e^x$ no es un polinomio. La sucesión de Cauchy $(p_N)$ no tiene límite en $\mathcal P[0,1]$. $\blacksquare$

∎

Para el polinomio $p_N$ de grado $N$, $\|e^x-p_N\|_\infty=e-\sum_{k\le N}1/k!$ (el máximo está en $x=1$, donde todos los términos suman), que vale $0{,}2183$ para $N=2$, $1{,}615\cdot10^{-3}$ para $N=5$ y $2{,}731\cdot10^{-8}$ para $N=10$: cada polinomio está a una distancia diminuta de $e^x$, y $e^x$ sigue fuera. Hay una segunda explicación, geométrica: por el teorema de Weierstrass ([Topología, cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html)), $\mathcal P[0,1]$ es **denso** en $C[0,1]$ y distinto de él, y un subespacio denso propio de un Banach no puede ser cerrado, luego no es completo por la [Proposición 1.8](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-cerrado). Así $C[0,1]$ es la completación de $\mathcal P[0,1]$ con el supremo. En el [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html) se verá algo más fuerte: ninguna norma hace de $\mathcal P$ un Banach.

El mismo patrón explica a $c_{00}$.

**Proposición 1.25** (c₀₀: denso en unos, no en otros, y nunca completo). $c_{00}$ es denso en $\ell^p$ ($1\le p<\infty$) y en $c_0$, no es denso en $c$ ni en $\ell^\infty$, y con la norma del supremo no es completo: su completación es $c_0$.

**Demostración · [Proposición 1.25](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-c00).** Sea $P_Nx=(x_1,\dots,x_N,0,0,\dots)\in c_{00}$. Si $x\in\ell^p$, $\|x-P_Nx\|_p^p=\sum_{k>N}|x_k|^p\to0$. Si $x\in c_0$ y $\varepsilon>0$, $|x_k|<\varepsilon$ para $k>N$ grande, y $\|x-P_Nx\|_\infty\le\varepsilon$. En cambio, para $y\in c_{00}$ la sucesión $(1,1,\dots)$ cumple $\|(1,1,\dots)-y\|_\infty\ge1$ (donde $y_k=0$, la diferencia es $1$): la constante $1$ no está en la clausura de $c_{00}$ aunque esté en $c$ y en $\ell^\infty$. Como $c_{00}\subset c_0$ es denso y $c_0$ es de Banach, $c_{00}$ no es completo si $c_{00}\ne c_0$ (un completo es cerrado, [Proposición 1.8](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-cerrado)); y $(1/k)_k\in c_0\setminus c_{00}$. Concretamente, $x^{(n)}=(1,\tfrac12,\dots,\tfrac1n,0,\dots)$ es de Cauchy ($\|x^{(n)}-x^{(m)}\|_\infty=\frac1{n+1}$ para $n<m$) y su único límite posible es $(1/k)$. $\blacksquare$

∎

*Diagrama: **Quién es completo en la galería.** Una tabla de nueve filas con el espacio, su norma, si es completo y la razón. En verde (Banach): $\ell^p$ con $1\le p<\infty$, $\ell^\infty$, $c$, $c_0$, $C[a,b]$ con el supremo y $L^p[0,1]$. En naranja (no completos): $c_{00}$ con el supremo (la sucesión $(1,\tfrac12,\dots,\tfrac1n,0,\dots)$ se sale), $C[0,1]$ con la norma $L^1$ (las rampas) y los polinomios con el supremo (la serie de $e^x$). Una línea final: mismo conjunto, otra norma, otra respuesta.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-diagrama-9))

*Diagrama: **Cómo decidir si un normado es de Banach.** Un diagrama de flujo con preguntas en cajas: «¿es subespacio de un Banach conocido?» (si es cerrado, es de Banach; si no, hay que revisar); «¿es cociente por un cerrado o producto de Banach?»; «¿toda serie absolutamente convergente converge?»; si ninguna sirve, tomar una sucesión de Cauchy y buscar el candidato (¿existe? ¿pertenece al espacio? ¿converge en norma?). Dos salidas: «es de Banach» y «no es completo: exhibe una sucesión de Cauchy sin límite en el espacio».* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#01-diagrama-10))

> **En la práctica.** **Las normas se eligen según lo que se quiere penalizar.** `numpy.linalg.norm(x, ord=...)` calcula las normas $1$, $2$, $\infty$ y cualquier $p$ de un vector. En scikit-learn, `Ridge` (*ridge regression*) penaliza con $\|w\|_2^2$ (la esfera, sin vértices) y `Lasso` (*lasso*) con $\|w\|_1$ (el octaedro): como los puntos extremos de la bola $\ell^1$ tienen coordenadas nulas, el óptimo tiende a caer en un vértice y anula coeficientes, lo que se ve en el laboratorio 2. El error máximo de una aproximación se mide con $\|\cdot\|_\infty$ (en el algoritmo de Remez, *Remez algorithm*). Los elementos finitos (FEniCS, deal.II) trabajan en espacios de Sobolev (*Sobolev spaces*: funciones cuyas derivadas están en $L^p$), que son de Banach.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Calcula $\|x\|_1$, $\|x\|_2$ y $\|x\|_\infty$ para $x=(3,-1,2,0,1)$ y comprueba que $\|x\|_\infty\le\|x\|_2\le\|x\|_1$.

**Pista.** Son $\sum|x_i|$, $\sqrt{\sum x_i^2}$ y $\max|x_i|$.

**Solución.** $\|x\|_1=3+1+2+0+1=7$, $\|x\|_2=\sqrt{9+1+4+0+1}=\sqrt{15}\approx3{,}8730$ y $\|x\|_\infty=3$. Efectivamente $3\le3{,}8730\le7$.

**Ejercicio 1.2** ★☆☆. ¿Para qué $p$ está $(n^{-1/2})_{n\ge1}$ en $\ell^p$? ¿Está en $c_0$?

**Pista.** $\sum|x_n|^p=\sum n^{-p/2}$. Usa $\sum n^{-s}<\infty$ si y solo si $s>1$.

**Solución.** $\sum n^{-p/2}$ converge si y solo si $p/2>1$, es decir $p>2$. Así está en $\ell^p$ para todo $p>2$ (en $\ell^3$, no en $\ell^2$) y $n^{-1/2}\to0$, así que está en $c_0$. Es un ejemplo de $c_0\setminus\ell^2$.

**Ejercicio 1.3** ★★☆. Demuestra que si $x\in\ell^{p_0}$ para algún $p_0<\infty$, entonces $\|x\|_p\to\|x\|_\infty$ cuando $p\to\infty$.

**Pista.** Sea $M=\|x\|_\infty$. Acota $\|x\|_p$ por arriba con $\|x\|_{p_0}^{p_0}$ y $M^{p-p_0}$.

**Solución.** Por la cadena de inclusiones, $\|x\|_p\ge M$. Para $p>p_0$, $\sum|x_k|^p\le M^{p-p_0}\sum|x_k|^{p_0}=M^{p-p_0}\|x\|_{p_0}^{p_0}$, y entonces $\|x\|_p\le M^{1-p_0/p}\|x\|_{p_0}^{p_0/p}\to M$ cuando $p\to\infty$ (si $M>0$; si $M=0$ todo es cero). Por el sándwich, $\|x\|_p\to M$. En $\mathbb R^n$ basta $M\le\|x\|_p\le n^{1/p}M$.

**Ejercicio 1.4** ★★☆. Para $0<p<1$ sea $N_p(x)=\sum|x_i|^p$ en $\mathbb R^2$. Demuestra que el conjunto $\{N_p\le1\}$ no es convexo y que $(N_p)^{1/p}$ no cumple (N3).

**Pista.** Mira el punto medio de $(1,0)$ y $(0,1)$.

**Solución.** Los puntos $(1,0)$ y $(0,1)$ cumplen $N_p=1$. Su punto medio $(\tfrac12,\tfrac12)$ tiene $N_p=2\cdot2^{-p}=2^{1-p}>1$, porque $1-p>0$: el conjunto no es convexo, y la bola de una norma sí lo es. Directamente, con $\|x\|=(N_p(x))^{1/p}$: $\|(1,1)\|=2^{1/p}>2=\|(1,0)\|+\|(0,1)\|$ porque $1/p>1$.

**Ejercicio 1.5** ★★☆. Demuestra que $M=\{x\in\ell^1:\sum_kx_k=0\}$ es un espacio de Banach con la norma de $\ell^1$.

**Pista.** La función $x\mapsto\sum x_k$ es continua en $\ell^1$. Usa que un subespacio cerrado de un Banach es de Banach.

**Solución.** $|\sum x_k|\le\|x\|_1$, así que $\varphi(x)=\sum x_k$ es lineal y $|\varphi(x)-\varphi(y)|\le\|x-y\|_1$: es continua. Entonces $M=\varphi^{-1}(\{0\})$ es un subespacio cerrado de $\ell^1$, que es de Banach por la [Teorema 1.19](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-lp-banach), y $M$ lo es por la [Proposición 1.8](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html#af01-cerrado).

**Ejercicio 1.6** ★★☆. En $\mathbb R^3$ sea $M=\operatorname{gen}\{(1,1,1)\}$. Calcula la norma en $\mathbb R^3/M$ de la clase de $(1,0,0)$ con $\|\cdot\|_1$, $\|\cdot\|_2$ y $\|\cdot\|_\infty$.

**Pista.** Es $\min_t\|(1+t,t,t)\|$ sobre $t\in\mathbb R$.

**Solución.** Con $\|\cdot\|_1$: $g(t)=|1+t|+2|t|$ vale $1+3t$ si $t\ge0$, $1-t$ si $-1\le t\le0$ y $-1-3t$ si $t<-1$; el mínimo es $g(0)=1$. Con $\|\cdot\|_\infty$: $\max(|1+t|,|t|)$ es mínimo cuando $|1+t|=|t|$, en $t=-\tfrac12$, con valor $\tfrac12$. Con $\|\cdot\|_2$: $(1+t)^2+2t^2$ se minimiza en $t=-\tfrac13$ y vale $\tfrac23$, así que la norma es $\sqrt{2/3}\approx0{,}8165$ (la distancia de $(1,0,0)$ a la recta).

**Ejercicio 1.7** ★★☆. Demuestra que si $1\le p<q<\infty$, $\ell^p$ es un subespacio denso de $\ell^q$ y distinto de $\ell^q$; en particular no es cerrado en $\ell^q$.

**Pista.** $c_{00}\subset\ell^p\subset\ell^q$, y $c_{00}$ es denso en $\ell^q$. Para la desigualdad estricta usa $n^{-2/(p+q)}$.

**Solución.** Como $c_{00}\subset\ell^p$ y $c_{00}$ es denso en $\ell^q$ (proposición de $c_{00}$), $\ell^p$ es denso en $\ell^q$. Pero $x_n=n^{-2/(p+q)}$ está en $\ell^q$ ($2q/(p+q)>1$) y no en $\ell^p$ ($2p/(p+q)<1$): $\ell^p\ne\ell^q$. Un subespacio denso y distinto del total no es cerrado.

**Ejercicio 1.8** ★★★. Demuestra que un espacio normado $X$ es de Banach si y solo si su bola unitaria cerrada $B_X$ es completa como espacio métrico.

**Pista.** Una sucesión de Cauchy es acotada: reescálala para que entre en la bola.

**Solución.** (⇒) $B_X$ es cerrada en el completo $X$, luego completa. (⇐) Sea $(x_n)$ de Cauchy en $X$. Es acotada: con $N$ tal que $\|x_n-x_N\|<1$ para $n\ge N$, $\|x_n\|\le R:=1+\max(\|x_1\|,\dots,\|x_N\|)$. Entonces $(x_n/R)$ está en $B_X$ y es de Cauchy ($\|x_n/R-x_m/R\|=\|x_n-x_m\|/R$), así que converge en $B_X$ a un $y$, y $x_n\to Ry$ por la continuidad del producto por escalares.

**Ejercicio 1.9** ★★★. Demuestra que $\sum_ne_n/n$ converge en $\ell^2$ pero no es absolutamente convergente. ¿Contradice el criterio de las series? Calcula la norma de la suma.

**Pista.** Mira $\|\sum_{N<k\le M}e_k/k\|_2^2$. La suma es la sucesión $(1/n)$.

**Solución.** Los $e_k$ son ortogonales a efectos de la norma: $\|\sum_{N<k\le M}e_k/k\|_2^2=\sum_{N<k\le M}1/k^2\to0$, así que las sumas parciales son de Cauchy y convergen en el Banach $\ell^2$ a $(1/n)_n$. Pero $\sum\|e_n/n\|_2=\sum1/n=\infty$. No contradice el criterio: dice que toda serie absolutamente convergente converge, no que solo converjan esas. La norma de la suma es $\sqrt{\sum1/n^2}=\pi/\sqrt6\approx1{,}28255$, el valor al que se acercan las normas truncadas de la práctica.

## Con la IA

### Prompt para la IA: Ponme a prueba con normas y completitud

```
Dame un espacio de sucesiones o de funciones con una norma (por ejemplo, las sucesiones finitas con la norma $\ell^1$, o las continuas con la norma integral). Yo diré si es completo; si digo que no, daré una sucesión de Cauchy sin límite, y si digo que sí, esbozaré por qué (candidato, pertenencia al espacio y convergencia en norma). Corrige cada paso y señala cuál de los tres falla si me equivoco.
```

### Prompt para la IA: Revisa mi demostración de que un espacio es de Banach

```
Te voy a pasar una demostración de que un espacio concreto con cierta norma es completo. Revisa que el candidato a límite esté bien definido, que pertenezca al espacio y que la convergencia sea en la norma del espacio y no solo coordenada a coordenada. Señala el primer error sin darme la demostración correcta.
```

## La idea clave

Una norma da longitud, distancia y bolas; la norma elegida decide si las sucesiones de Cauchy tienen límite. En la galería, $\ell^p$, $c$, $c_0$, $\ell^\infty$ y $C[a,b]$ son completos y $c_{00}$, los polinomios con el supremo y $C[0,1]$ con la norma $L^1$ no lo son: a cada uno le falta un límite, y ese límite es un elemento de un espacio más grande ($c_0$, $C[0,1]$, $L^1$). El criterio de las series dice que ser completo es lo mismo que sumar todas las series absolutamente convergentes, y con él el cociente por un cerrado hereda la completitud. **Un espacio de Banach es un espacio vectorial donde las series que deberían converger convergen.**

## Pruébate

### Pruébate

- **¿Qué pide una norma, y cuál es la distancia que induce?**
  Respuesta: (N1) cero solo en el vector cero, (N2) $\|\lambda x\|=|\lambda|\|x\|$, (N3) la desigualdad triangular; la distancia es $d(x,y)=\|x-y\|$.
- **¿Por qué $C[0,1]$ con la norma $L^1$ no es completo?**
  Respuesta: Las rampas $f_n$ son de Cauchy, $\|f_n-f_m\|_1=\tfrac1{2n}-\tfrac1{2m}$, pero su límite es un escalón, que no es continuo.
- **¿Para qué $p$ está la sucesión $(1/n)$ en $\ell^p$?**
  Respuesta: Para $p>1$; con $p=1$ la serie armónica diverge.
- **¿Cuántos puntos extremos tiene la bola unitaria de $\ell^1_3$? ¿Y la de $\ell^\infty_3$?**
  Respuesta: Seis (los $\pm e_i$) y ocho (los vértices del cubo), sobre $\mathbb R$.
- **¿Qué dice el criterio de las series absolutamente convergentes?**
  Respuesta: Un normado es de Banach si y solo si toda serie con $\sum\|x_k\|<\infty$ converge.
- **¿Por qué los polinomios con la norma del supremo no son de Banach?**
  Respuesta: La serie $\sum x^k/k!$ es absolutamente convergente, y su suma $e^x$ no es un polinomio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se construye la completación de un espacio normado con clases de sucesiones de Cauchy, y por qué es única salvo isometría?
   Pista: busca «completion of a normed vector space Cauchy sequences equivalence classes».
2. Para $0<p<1$, $(\sum|x_i|^p)^{1/p}$ no es una norma: ¿qué propiedad sí cumple y cómo se llama?
   Pista: busca «quasi-norm l^p 0<p<1 quasi-Banach».
3. ¿Por qué $\ell^\infty$ no es separable?
   Pista: busca «l infinity is not separable» y piensa en las sucesiones de ceros y unos.
4. ¿Qué es el subgradiente del valor absoluto y cómo da la regla de umbral suave (*soft thresholding*) con la que Lasso anula coeficientes?
   Pista: busca «lasso soft thresholding subgradient l1 norm».
5. ¿Qué es un espacio de Sobolev $W^{1,p}$ y por qué es un Banach?
   Pista: busca «Sobolev space W^{1,p} Banach space weak derivative».

## Para saber más

### Para saber más

- [Banach space](https://en.wikipedia.org/wiki/Banach_space) · la definición, los ejemplos y la historia del espacio de Banach, en inglés
- [Normed vector space](https://en.wikipedia.org/wiki/Normed_vector_space) · normas, seminormas y topología inducida, en inglés
- [Lp space](https://en.wikipedia.org/wiki/Lp_space) · los espacios \ell^p y L^p y sus inclusiones, en inglés
- [Hölder's inequality](https://en.wikipedia.org/wiki/H%C3%B6lder%27s_inequality) · la desigualdad de Hölder con sus casos de igualdad, en inglés
- [Minkowski inequality](https://en.wikipedia.org/wiki/Minkowski_inequality) · la desigualdad de Minkowski y su relación con la de Hölder, en inglés
- [Quotient space (linear algebra)](https://en.wikipedia.org/wiki/Quotient_space_%28linear_algebra%29) · el espacio cociente y su norma, en inglés
- [numpy.linalg.norm](https://numpy.org/doc/stable/reference/generated/numpy.linalg.norm.html) · las normas de vectores y matrices en NumPy, en inglés
- [Stefan Banach en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Banach/) · la vida de Banach y el origen de los espacios que llevan su nombre, en inglés

---

# Aplicaciones lineales entre espacios normados

*Una aplicación lineal entre espacios de dimensión finita es siempre continua. Entre espacios de funciones, no: la derivada lleva funciones minúsculas, como sen(nx)/n, a funciones de tamaño 1. Este capítulo demuestra que, para una aplicación lineal, ser continua y estirar la bola unitaria una cantidad finita es lo mismo, define la norma de operador y prueba que L(X, Y) es de Banach si Y lo es. Recorre los operadores que acompañan al curso (los desplazamientos, la multiplicación, el operador integral y la derivada) y termina con lo que hace especial a la dimensión finita: todas las normas son equivalentes, toda lineal es continua y, por el lema de Riesz, solo ahí la bola cerrada es compacta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html) los vectores se volvieron funciones y sucesiones con una longitud. Falta decir qué aplicaciones entre ellos respetan esa estructura: las **lineales**, porque respetan la suma y el producto por escalares, y las **continuas**, porque respetan la norma. En $\mathbb R^n$ las dos condiciones se confunden, porque toda aplicación lineal es continua. En dimensión infinita no, y esa diferencia es la que da a luz al análisis funcional. Aquí $X$ e $Y$ son espacios normados sobre el mismo cuerpo $\mathbb K$ ($\mathbb R$ o $\mathbb C$).

## Las condiciones equivalentes de continuidad de una aplicación lineal

> **Imagínalo así.** Un amplificador de audio es lineal: si la señal de entrada se duplica, la de salida también. Tiene una ganancia máxima finita, o no la tiene. Si la tiene, ninguna señal de volumen 1 sale más fuerte que esa ganancia, y un ruido casi imperceptible produce una salida casi imperceptible. Si no la tiene, hay señales de volumen 1 que salen tan fuertes como se quiera. Para una lineal, «sin saltos» y «ganancia finita» son la misma cosa.

**Definición 2.1** (aplicación lineal acotada). Una aplicación lineal $T:X\to Y$ es **acotada** (*bounded*) si existe $M\ge0$ con

$$
\|Tx\|\le M\|x\|\quad\text{para todo }x\in X .\tag{2.1}
$$

«Acotada» no quiere decir que la imagen sea un conjunto acotado: una lineal no nula tiene imagen no acotada, porque $T(\lambda x)=\lambda Tx$. Quiere decir que **la imagen de un conjunto acotado es acotada**. Estas aplicaciones se llaman **operadores** (*operators*) cuando $X$ es un espacio de funciones o sucesiones.

**Teorema 2.2** (continuidad de una lineal). Sea $T:X\to Y$ lineal. Son equivalentes:

(a) $T$ es continua en todo $X$. (b) $T$ es continua en $0$. (c) $T$ es continua en algún punto de $X$. (d) $T$ es acotada: existe $M$ con $\|Tx\|\le M\|x\|$ para todo $x$. (e) La imagen de la bola unitaria cerrada $B_X=\{\|x\|\le1\}$ es un conjunto acotado de $Y$. (f) $T$ es **lipschitziana** (*Lipschitz*): $\|Tx-Ty\|\le M\|x-y\|$ para todo $x,y$.

*Diagrama: **Las condiciones de continuidad como un ciclo de implicaciones.** Cinco cajas en fila: (a) continua en todo $X$, (c) continua en un punto, (b) continua en $0$, (d) acotada, (f) lipschitziana, unidas por flechas de izquierda a derecha con la razón de cada paso, y una flecha larga de (f) a (a) por arriba. Debajo, la condición (e), la imagen de la bola unitaria es acotada, unida a (d) por una flecha doble.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-diagrama-1))

La demostración es un ciclo: se prueba (a)⇒(c)⇒(b)⇒(d)⇒(f)⇒(a), y después (d)⇔(e). Todo sale de la linealidad, que permite trasladar y reescalar.

**Demostración · [Teorema 2.2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-continuidad).** (a)⇒(c) es trivial.

(c)⇒(b). Sea $T$ continua en $x_0$ y $\varepsilon>0$. Hay $\delta>0$ con $\|Tx-Tx_0\|<\varepsilon$ si $\|x-x_0\|<\delta$. Si $\|h\|<\delta$, tomando $x=x_0+h$ queda $\|Th\|=\|Tx-Tx_0\|<\varepsilon$. Así $T$ es continua en $0$.

(b)⇒(d). Con $\varepsilon=1$ hay $\delta>0$ tal que $\|u\|<\delta$ implica $\|Tu\|<1$. Si $x\ne0$, el vector $u=\frac{\delta}{2\|x\|}x$ cumple $\|u\|=\delta/2<\delta$, luego $\frac{\delta}{2\|x\|}\|Tx\|=\|Tu\|<1$, es decir, $\|Tx\|<\frac2\delta\|x\|$. Sirve $M=2/\delta$ (y para $x=0$ la desigualdad es $0\le0$).

(d)⇒(f). $\|Tx-Ty\|=\|T(x-y)\|\le M\|x-y\|$.

(f)⇒(a). Dado $\varepsilon$, se toma $\delta=\varepsilon/(M+1)$.

(d)⇔(e). Si vale (d), $T(B_X)$ está en la bola de radio $M$. Si vale (e), hay $K$ con $\|Tu\|\le K$ para $\|u\|\le1$; para $x\ne0$, $u=x/\|x\|$ está en $B_X$ y $\|Tx\|=\|x\|\,\|Tu\|\le K\|x\|$. $\blacksquare$

∎

En la práctica, la condición (d) es la que se comprueba, y su negación da el criterio para mostrar que una lineal **no** es continua: basta una sucesión $x_n$ con $\|x_n\|=1$ y $\|Tx_n\|\to\infty$, o una $x_n\to0$ con $Tx_n\not\to0$.

**Ejemplo 2.3** (la identidad que no es continua). En el espacio vectorial $C[0,1]$ hay dos normas, $\|f\|_\infty=\max|f|$ y $\|f\|_1=\int_0^1|f|$. La identidad $I:(C[0,1],\|\cdot\|_1)\to(C[0,1],\|\cdot\|_\infty)$ es lineal y no es acotada: para $f_n(x)=x^n$ se tiene $\|f_n\|_1=\tfrac1{n+1}$ y $\|f_n\|_\infty=1$, de modo que $\|If_n\|_\infty/\|f_n\|_1=n+1$ crece sin cota. Cambiar de norma cambia la continuidad: la continuidad es una propiedad de la aplicación **y** de las dos normas.

## El espacio L(X, Y) y la norma de operador

Si $T$ es acotada, el conjunto de las constantes $M$ que sirven en la [(2.1)](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#eq:af02-acotada) no es vacío y tiene una menor.

**Definición 2.4** (norma de operador). La **norma de operador** (*operator norm*) de una lineal acotada $T:X\to Y$ es

$$
\|T\|=\sup\{\|Tx\|:\ \|x\|\le1\}.\tag{2.2}
$$

Se escribe $L(X,Y)$ al conjunto de las lineales acotadas $X\to Y$, y $L(X)=L(X,X)$.

**Proposición 2.5** (cuatro maneras de escribir ‖T‖). Si $X\ne\{0\}$ y $T\in L(X,Y)$,

$$
\|T\|=\sup_{\|x\|\le1}\|Tx\|=\sup_{\|x\|=1}\|Tx\|=\sup_{x\ne0}\frac{\|Tx\|}{\|x\|}=\min\{M\ge0:\ \|Tx\|\le M\|x\|\ \ \forall x\}.\tag{2.3}
$$

En particular $\|Tx\|\le\|T\|\,\|x\|$ para todo $x$.

**Demostración · [Proposición 2.5](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-formulas).** Para $x\ne0$, $\|Tx\|/\|x\|=\|T(x/\|x\|)\|$ y $x/\|x\|$ tiene norma 1: así el tercer supremo es igual al segundo. El primero es mayor o igual que el segundo (la esfera está en la bola) y no es mayor: si $0<\|x\|\le1$, $\|Tx\|\le\|Tx\|/\|x\|$. Para el último, $M$ sirve si y solo si $M\ge\|Tx\|/\|x\|$ para todo $x\ne0$, es decir, si y solo si $M\ge\sup\|Tx\|/\|x\|$; el menor $M$ es ese supremo, y se alcanza porque la desigualdad no es estricta. $\blacksquare$

∎

Con el tercer supremo, «$\|T\|$ es lo máximo que $T$ estira un vector». Para un funcional, es el estiramiento de la recta a la recta.

**Teorema 2.6** (L(X, Y) es un espacio normado). La [(2.2)](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#eq:af02-normaop) es una norma en $L(X,Y)$. Además, si $S\in L(Y,Z)$ y $T\in L(X,Y)$, entonces $ST\in L(X,Z)$ y $\|ST\|\le\|S\|\,\|T\|$.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-norma-es-norma).** Si $\|T\|=0$, $\|Tx\|\le0$ para todo $x$: $T=0$. Para escalares, $\|\alpha T\|=\sup\|\alpha Tx\|=|\alpha|\,\|T\|$. Para la suma, $\|(S+T)x\|\le\|Sx\|+\|Tx\|\le(\|S\|+\|T\|)\|x\|$, y la mejor constante es $\|S+T\|$. Para la composición, $\|STx\|\le\|S\|\,\|Tx\|\le\|S\|\,\|T\|\,\|x\|$. $\blacksquare$

∎

Un caso especial recibe nombre propio, y es el protagonista del [cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html) y del [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html).

**Definición 2.7** (funcional y dual). Una **funcional lineal** (*linear functional*) es una lineal $f:X\to\mathbb K$. El **dual** (*dual space*) de $X$ es $X^*=L(X,\mathbb K)$ con la norma de operador, $\|f\|=\sup_{\|x\|\le1}|f(x)|$. La acción de $f$ sobre $x$ se escribe $f(x)$ o $\langle x,f\rangle$. No hay que confundirlo con el dual algebraico de [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html), que incluye todas las funcionales, también las discontinuas.

El ejemplo con el que se estudian todas las ideas del capítulo es una matriz. Una matriz $A\in\mathbb R^{m\times n}$ es un operador de $\mathbb R^n$ en $\mathbb R^m$ y su norma depende de qué normas se pongan; para las tres usuales hay fórmulas.

**Proposición 2.8** (normas de una matriz). Para $A=(a_{ij})$, con las normas $\|\cdot\|_p$ en dominio y codominio:

- $\|A\|_1=\max_j\sum_i|a_{ij}|$ (la mayor suma de una columna).
- $\|A\|_\infty=\max_i\sum_j|a_{ij}|$ (la mayor suma de una fila).
- $\|A\|_2=\sigma_1=\sqrt{\lambda_{\max}(A^{\!\top}\!A)}$, el mayor **valor singular** (*singular value*).

**Demostración · [Proposición 2.8](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-matrices).** *Norma 1.* $\|Ax\|_1=\sum_i\bigl|\sum_ja_{ij}x_j\bigr|\le\sum_j|x_j|\sum_i|a_{ij}|\le\bigl(\max_j\sum_i|a_{ij}|\bigr)\|x\|_1$. La igualdad se alcanza en $x=e_{j^*}$, donde $j^*$ es la columna de mayor suma.

*Norma $\infty$.* $\|Ax\|_\infty=\max_i\bigl|\sum_ja_{ij}x_j\bigr|\le\max_i\sum_j|a_{ij}|\,\|x\|_\infty$. Si $i^*$ es la fila de mayor suma, el vector con $x_j=\operatorname{signo}(a_{i^*j})$ tiene norma 1 y da $(Ax)_{i^*}=\sum_j|a_{i^*j}|$.

*Norma 2.* $\|Ax\|_2^2=x^{\!\top}A^{\!\top}\!Ax$, y $A^{\!\top}\!A$ es simétrica semidefinida positiva. Por el teorema espectral en dimensión finita ([Álgebra lineal avanzada, cap. 9](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html)), $x^{\!\top}A^{\!\top}\!Ax\le\lambda_{\max}\|x\|_2^2$, con igualdad en un vector propio del mayor valor propio. Los valores singulares están en el [cap. 12 del mismo curso](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html). $\blacksquare$

∎

Para $A=\begin{pmatrix}2&1\\0&1\end{pmatrix}$, las columnas suman $2$ y $2$, las filas $3$ y $1$; y $A^{\!\top}\!A=\begin{pmatrix}4&2\\2&2\end{pmatrix}$ tiene valores propios $3\pm\sqrt5$. Por eso

$$
\|A\|_1=2,\qquad \|A\|_2=\sqrt{3+\sqrt5}=2{,}288246,\qquad \|A\|_\infty=3 .\tag{2.4}
$$

> **Laboratorio interactivo: La norma de una matriz: mira la imagen del círculo unitario con la norma 1, 2 o ∞ y el estiramiento máximo que la define**
>
> Arranca en la matriz $A=\begin{pmatrix}2&1\\0&1\end{pmatrix}$. A la izquierda está la esfera unitaria de $\mathbb R^2$ con la norma que elijas (un rombo, un círculo o un cuadrado), con un punto $x$ cuya dirección mueves; a la derecha, su imagen por $A$ y la bola cuyo radio es $\|A\|$, la menor que contiene a la imagen. El vector naranja es el que más se estira. Cambia las cuatro entradas de la matriz y mira cómo se deforma la imagen; la lectura da las tres normas $\|A\|_1$, $\|A\|_2$ y $\|A\|_\infty$ y el cociente de tu vector, que nunca pasa de la norma.
>
> Mueve el ángulo o cambia las entradas de la matriz. La esfera de la izquierda tiene radio 1; la bola verde de la derecha tiene radio ‖A‖ y es la menor que contiene a la imagen: ‖A‖ es lo que más se estira la esfera.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-lab-1

*Diagrama: **La norma 2 de una matriz como estiramiento máximo.** Dos paneles. A la izquierda, la circunferencia unitaria de $\mathbb R^2$ con el vector $v_1$ en naranja y $e_1$. A la derecha, su imagen por $A=\begin{pmatrix}2&1\\0&1\end{pmatrix}$, una elipse de semiejes $\sigma_1=2{,}2882$ y $\sigma_2=0{,}8740$, con $Av_1$ en naranja y una circunferencia verde discontinua de radio $\|A\|_2$ que toca la elipse en el extremo del semieje mayor.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-diagrama-2))

*Diagrama: **Una misma matriz, tres normas.** Tres paneles para la matriz $A$: con la norma 1, la esfera es un rombo y $\|A\|_1=2$; con la norma 2, un círculo y $\|A\|_2=2{,}2882$; con la norma $\infty$, un cuadrado y $\|A\|_\infty=3$. En cada panel, la imagen de la esfera en azul y la bola verde de radio $\|A\|$ que la rodea.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-diagrama-3))

Tres pasos permiten decidir, para cualquier operador, si es acotado y cuánto vale su norma. El procedimiento es el que se usará en toda la sección de ejemplos.

*Diagrama: **Cómo decidir si un operador lineal es acotado.** Un diagrama de flujo. Empieza en «operador lineal $T:X\to Y$». Primera pregunta: «¿$X$ tiene dimensión finita?»; si sí, acotado (la sección sexta). Si no, «¿hay $M$ con $\|Tx\|\le M\|x\|$ para todo $x$?» (con Hölder, $\sup\int|k|$ o $\|g\|_\infty$); si sí, acotado con $\|T\|\le M$, y para la norma exacta se busca un $x$ con igualdad. Si no, «busca $x_n$ con $\|x_n\|=1$ y $\|Tx_n\|\to\infty$»; si se encuentra, no acotado; si no, se vuelve a intentar con otra cota.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-diagrama-4))

## L(X, Y) es de Banach si Y lo es

**Teorema 2.9** (completitud de L(X, Y)). Si $Y$ es un espacio de Banach, entonces $L(X,Y)$ con la norma de operador es un espacio de Banach, para cualquier normado $X$.

La idea: una sucesión de Cauchy de operadores es de Cauchy en cada punto, la completitud de $Y$ da un límite punto a punto, y se verifica que ese límite es lineal, acotado y que la convergencia es en norma.

**Demostración · [Teorema 2.9](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-LXY-banach).** Sea $(T_n)$ de Cauchy en $L(X,Y)$.

*Límite puntual.* Para cada $x$, $\|T_nx-T_mx\|\le\|T_n-T_m\|\,\|x\|$, así que $(T_nx)$ es de Cauchy en $Y$ y converge, porque $Y$ es completo. Sea $Tx=\lim_nT_nx$.

*$T$ es lineal.* $T(\alpha x+\beta y)=\lim(\alpha T_nx+\beta T_ny)=\alpha Tx+\beta Ty$, porque la suma y el producto por escalares son continuos en $Y$.

*$T$ es acotada.* Una sucesión de Cauchy está acotada: $\|T_n\|\le C$ para todo $n$ ($\bigl|\|T_n\|-\|T_N\|\bigr|\le\|T_n-T_N\|<1$ a partir de un $N$). Entonces $\|Tx\|=\lim\|T_nx\|\le C\|x\|$.

*$T_n\to T$ en norma.* Dado $\varepsilon>0$, sea $N$ con $\|T_n-T_m\|<\varepsilon$ si $n,m\ge N$. Para $\|x\|\le1$ y $n\ge N$, $\|T_nx-T_mx\|<\varepsilon$ para todo $m\ge N$, y al hacer $m\to\infty$ queda $\|T_nx-Tx\|\le\varepsilon$. Tomando el supremo en $x$, $\|T_n-T\|\le\varepsilon$ para $n\ge N$. $\blacksquare$

∎

*Diagrama: **La demostración de que $L(X,Y)$ es de Banach.** Seis cajas verticales, unidas por flechas: «$(T_n)$ de Cauchy en la norma de operador» → «para cada $x$, $(T_nx)$ es de Cauchy en $Y$» → «$Y$ completo: existe $Tx=\lim T_nx$» → «$T$ es lineal» → «$T$ es acotada, porque $\sup\|T_n\|<\infty$» → «$\|T_n-T\|\to0$». A la derecha de cada caja, la razón en gris. En verde, la caja donde se usa la completitud de $Y$ y la caja final.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-diagrama-5))

**Corolario 2.10** (el dual es siempre completo). Para cualquier normado $X$, el dual $X^*=L(X,\mathbb K)$ es un espacio de Banach, porque $\mathbb K$ es completo. $X$ no necesita serlo.

Conviene distinguir los modos de convergencia en $L(X,Y)$. Que $T_n\to T$ **en norma** es que $T_n$ se acerca a $T$ a la vez en toda la bola unitaria; que $T_nx\to Tx$ para cada $x$ es la convergencia **puntual** (*pointwise*, también llamada convergencia fuerte de operadores, *strong operator convergence*), mucho más débil. El [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html) estudia qué se puede decir del límite puntual.

## Ejemplos: el desplazamiento, la multiplicación, el operador integral y la derivada, que no es acotada

Todos los ejemplos de esta sección siguen el procedimiento de la figura anterior: una cota $M$ y, si se puede, un vector donde se alcanza.

**Observación 2.11** (La galería: los desplazamientos (cap. 2)). Entran dos operadores en $\ell^p$, $1\le p\le\infty$: el **desplazamiento** (*shift*) derecho $S(x_1,x_2,\dots)=(0,x_1,x_2,\dots)$ y el izquierdo $T(x_1,x_2,\dots)=(x_2,x_3,\dots)$.

**Proposición 2.12** (los desplazamientos). En $\ell^p$, $1\le p\le\infty$: $\|Sx\|_p=\|x\|_p$ (es una **isometría**, *isometry*), $\|Tx\|_p\le\|x\|_p$ y $\|S\|=\|T\|=1$. Además $TS=I$, pero $ST\ne I$: $ST(x)=(0,x_2,x_3,\dots)$. $S$ es inyectivo y no sobreyectivo; $T$ es sobreyectivo y no inyectivo.

**Demostración · [Proposición 2.12](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-desplazamientos).** $Sx$ tiene los mismos términos que $x$ más un cero: misma norma $\ell^p$. $Tx$ pierde el término $x_1$: $\|Tx\|_p\le\|x\|_p$. Con $x=e_2$ se ve que $\|T\|\ge\|Te_2\|=\|e_1\|=1$, y $\|S\|\ge1$ por ser isometría. Las demás afirmaciones son cálculo directo: $T(Sx)=x$; $T(e_1)=0$; $e_1\notin\operatorname{im}S$ porque todo $Sx$ tiene primera coordenada $0$. $\blacksquare$

∎

*Diagrama: **Los dos desplazamientos.** Dos filas de casillas: arriba $(x_1,x_2,x_3,x_4,\dots)$ y debajo $Sx=(0,x_1,x_2,x_3,\dots)$ con flechas inclinadas a la derecha; más abajo, otra fila y $Tx=(x_2,x_3,x_4,x_5,\dots)$ con flechas inclinadas a la izquierda. A la derecha, tres cajas: ambos de norma 1; $TS=I$; $ST\ne I$ porque pierde $x_1$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-diagrama-6))

El desplazamiento da el primer ejemplo de algo que en dimensión finita no pasa: un operador **inyectivo y no sobreyectivo**. En $\mathbb R^n$, inyectivo implica sobreyectivo por el teorema de la dimensión. Y da otro ejemplo de las convergencias de la sección anterior: $T^nx=(x_{n+1},x_{n+2},\dots)$ cumple $T^nx\to0$ en $\ell^2$ para cada $x$ (es la cola de una serie convergente), pero $\|T^n\|=1$ para todo $n$, porque $\|T^ne_{n+1}\|=1$: $T^n\to0$ puntualmente y no en norma ([Ejercicio 2.3](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-ejr-3)).

**Observación 2.13** (La galería: la multiplicación (cap. 2)). Entra la **multiplicación** $M_g$ por una función acotada, $(M_gf)(x)=g(x)f(x)$, en $C[0,1]$ con la norma del supremo. El caso fijo es $g(x)=x$.

**Proposición 2.14** (norma de la multiplicación). Si $g\in C[0,1]$, $M_g$ es acotada en $(C[0,1],\|\cdot\|_\infty)$ y $\|M_g\|=\|g\|_\infty$. En particular $\|M_x\|=1$ para $g(x)=x$.

**Demostración · [Proposición 2.14](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-multiplicacion).** $\|gf\|_\infty\le\|g\|_\infty\|f\|_\infty$ da $\|M_g\|\le\|g\|_\infty$. Con $f\equiv1$, $\|M_g1\|_\infty=\|g\|_\infty$ y $\|1\|_\infty=1$: igualdad. $\blacksquare$

∎

Este operador, con $g(x)=x$, es muy educativo: $M_x$ no tiene valores propios (si $xf(x)=\lambda f(x)$, $f$ es $0$ salvo en $x=\lambda$, luego $f=0$ por continuidad) y su espectro será todo $[0,1]$. Eso es del [cap. 11](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html).

**Observación 2.15** (La galería: la diagonal (cap. 2)). Entra la **diagonal** $D_\lambda(x_n)=(\lambda_nx_n)$ en $\ell^2$, con $(\lambda_n)$ acotada. El caso fijo es $\lambda_n=1/n$.

**Proposición 2.16** (norma de la diagonal). $\|D_\lambda\|=\sup_n|\lambda_n|$. Para $\lambda_n=1/n$, $\|D_\lambda\|=1$, y se alcanza en $e_1$.

**Demostración · [Proposición 2.16](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-diagonal).** $\|D_\lambda x\|_2^2=\sum|\lambda_n|^2|x_n|^2\le(\sup|\lambda_n|)^2\|x\|_2^2$. Por otro lado $\|D_\lambda e_n\|=|\lambda_n|$ con $\|e_n\|=1$, así que $\|D_\lambda\|\ge|\lambda_n|$ para todo $n$. $\blacksquare$

∎

Falta el operador de las ecuaciones integrales. Una función $k:[0,1]^2\to\mathbb K$ continua, el **núcleo integral** (*integral kernel*, que no hay que confundir con el núcleo $\ker T$ de un operador), define

$$
(Kf)(x)=\int_0^1k(x,y)\,f(y)\,dy .\tag{2.5}
$$

**Observación 2.17** (La galería: el operador de núcleo mín(x, y) y el de Volterra (cap. 2)). Entra el operador $K$ con núcleo $\min(x,y)$, y el **operador de Volterra** $(Vf)(x)=\int_0^xf(t)\,dt$, que es el caso del núcleo discontinuo $1$ si $y\le x$ y $0$ si no. Los dos actúan en $C[0,1]$ con la norma del supremo; en el [cap. 11](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html) vuelven en $L^2[0,1]$.

**Teorema 2.18** (el operador integral de núcleo continuo). Si $k$ es continuo en $[0,1]^2$, la [(2.5)](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#eq:af02-integral) define un operador $K\in L(C[0,1])$ con la norma del supremo y

$$
\|K\|=\max_{x\in[0,1]}\Phi(x),\qquad \Phi(x)=\int_0^1|k(x,y)|\,dy .\tag{2.6}
$$

**Demostración · [Teorema 2.18](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-integral).** *$Kf$ es continua.* $k$ es uniformemente continuo en el compacto $[0,1]^2$: dado $\varepsilon$ hay $\delta$ con $|k(x,y)-k(x',y)|<\varepsilon$ si $|x-x'|<\delta$, para todo $y$. Entonces $|Kf(x)-Kf(x')|\le\varepsilon\|f\|_\infty$. La misma estimación muestra que $\Phi$ es continua, así que su máximo existe.

*Cota superior.* $|Kf(x)|\le\int|k(x,y)||f(y)|\,dy\le\Phi(x)\|f\|_\infty$, de modo que $\|K\|\le\max\Phi$.

*Cota inferior.* Sea $x_0$ donde $\Phi$ alcanza el máximo $B$, y $\delta>0$. Sea $h(y)=\dfrac{\overline{k(x_0,y)}}{|k(x_0,y)|+\delta}$ (si $\mathbb K=\mathbb R$, la conjugación no hace nada): es continua y $|h|<1$, luego $\|h\|_\infty\le1$. Como $\dfrac{|k|^2}{|k|+\delta}\ge|k|-\delta$ (equivale a $|k|^2\ge|k|^2-\delta^2$), se tiene $(Kh)(x_0)=\int\dfrac{|k(x_0,y)|^2}{|k(x_0,y)|+\delta}\,dy\ge B-\delta$. Entonces $\|K\|\ge B-\delta$ para todo $\delta>0$. $\blacksquare$

∎

La función $h$ de la demostración es la continuación suave del signo de $k(x_0,\cdot)$ (en el caso real, pone $+1$ donde el núcleo es positivo y $-1$ donde es negativo; en el complejo, la fase conjugada), para que ninguna contribución se cancele.

**Ejemplo 2.19** (el núcleo mín(x, y)). Para $k(x,y)=\min(x,y)$, $\Phi(x)=\int_0^x y\,dy+\int_x^1x\,dy=x-\tfrac{x^2}2$, que crece en $[0,1]$ y vale $\tfrac12$ en $x=1$. Así $\|K\|=\tfrac12$. Como el núcleo es positivo, la función $f\equiv1$ ya lo alcanza: $K1(x)=x-x^2/2$ tiene máximo $\tfrac12$.

**Ejemplo 2.20** (Volterra). $|Vf(x)|\le\int_0^x|f|\le x\|f\|_\infty\le\|f\|_\infty$, luego $\|V\|\le1$; y $V1(x)=x$ tiene norma $1$. Así $\|V\|=1$ en $C[0,1]$. (Este núcleo no es continuo, pero el cálculo directo es igual de corto.)

> **Laboratorio interactivo: El operador integral: elige un núcleo k(x, y), aplícalo a funciones de la bola unitaria de C[0, 1] y compara la cota sup ∫|k| con la norma que estima la página**
>
> Arranca con el núcleo $\min(x,y)$ y $f\equiv1$. Arriba ves el corte $k(x_0,\cdot)$ del núcleo y la función $f$ (siempre entre $-1$ y $1$); abajo, en verde, la función $\Phi(x)=\int|k(x,y)|\,dy$, cuyo máximo es la cota, y en azul $|Kf|$. Cambia el núcleo: con $\cos(2\pi(x-y))$ la cota es $2/\pi$ pero $f\equiv1$ da $0$, porque las contribuciones se cancelan, y solo la función adaptada al signo de $k(x_0,\cdot)$ se acerca a la cota. La lectura compara la cota con el cociente de tu $f$ y con la estimación de la página, que usa la $f$ adaptada con $\delta=0{,}01$.
>
> K f (x) = ∫₀¹ k(x, y) f(y) dy. Siempre ‖K f‖ ≤ (máx ∫|k|)·‖f‖. Con la función de la demostración (f = k(x₀, ·)/(|k(x₀, ·)| + δ), en continuo), el cociente se acerca a la cota cuando δ → 0.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-lab-2

Queda la derivada, que es el operador que más aparece en las ecuaciones diferenciales y que, como se va a ver, no es acotado.

**Observación 2.21** (La galería: la derivada (cap. 2)). Entra la **derivada** $Df=f'$, en $C^1[0,\pi]\subset C[0,\pi]$ con la norma del supremo, o en el espacio $\mathcal P[0,1]$ de los polinomios con $\|\cdot\|_\infty$ (el normado no completo del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html)).

**Proposición 2.22** (la derivada no es acotada). La derivada $D$ no es acotada con la norma del supremo: (a) en $C^1[0,\pi]$, $f_n(x)=\operatorname{sen}(nx)/n$ cumple $\|f_n\|_\infty=1/n$ y $\|Df_n\|_\infty=\|\cos(nx)\|_\infty=1$, de modo que $\|Df_n\|/\|f_n\|=n$; (b) en $\mathcal P[0,1]$, $\|x^n\|_\infty=1$ y $\|D(x^n)\|_\infty=n$. Más precisamente, si $D_n$ es la restricción de $D$ a los polinomios de grado $\le n$ en $[0,1]$, $\|D_n\|=2n^2$.

**Demostración · [Proposición 2.22](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-derivada).** (a) y (b) son los cálculos escritos. Para la última afirmación, la cota $\|p'\|_\infty\le2n^2\|p\|_\infty$ es la **desigualdad de Markov** (*Markov brothers' inequality*), que no se demuestra aquí (véase «Para saber más»): lo que se demuestra a continuación es $\|D_n\|\ge2n^2$, y la desigualdad contraria es el teorema de Markov. La igualdad se alcanza en $p(x)=T_n(2x-1)$, donde $T_n(\cos\theta)=\cos n\theta$ es el polinomio de Chebyshev. Se tiene $\|p\|_\infty=1$, y como $T_n'(\cos\theta)=n\operatorname{sen}(n\theta)/\operatorname{sen}\theta\to n^2$ cuando $\theta\to0$, resulta $p'(1)=2T_n'(1)=2n^2$. $\blacksquare$

∎

*Diagrama: **La derivada estira sin cota.** Tres paneles, para $n=1,3,9$, con $\operatorname{sen}(nx)/n$ en azul (cada vez más plana) y su derivada $\cos(nx)$ en naranja (siempre de altura $1$). Debajo de cada panel, el cociente de normas: $1$, $3$ y $9$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-diagrama-7))

> **Laboratorio interactivo: La derivada no es acotada: toma sen(nx)/n en C[0, π], sube n y mira la norma de la función ir a cero mientras la de su derivada se queda en 1, con el cociente que crece sin cota**
>
> Arranca con $f_n=\operatorname{sen}(nx)/n$ en $C^1[0,\pi]$. Las tres gráficas tienen escalas verticales distintas: arriba $f_n$, en medio $f_n'$ y abajo el cociente $\|f_n'\|/\|f_n\|$ en escala logarítmica. Sube $n$: la primera se aplasta y la segunda no. Cambia de familia a $x^n$ (cociente $n$) o al polinomio de Chebyshev desplazado $T_n(2x-1)$, cuyo cociente es $2n^2$ y es el peor posible en los polinomios de grado $\le n$: con $n=5,10,20$ da $50$, $200$ y $800$.
>
> Cada gráfica tiene su propia escala vertical: mira los números de los ejes. La derivada D f = f′ no es acotada si el cociente ‖f′‖/‖f‖ no tiene tope: para ‖·‖∞ y n creciente, crece como n (las dos primeras familias) o como 2n² (la tercera, la peor).
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-lab-3

Hay que mirar bien la lección. La derivada no es acotada **de $(C^1,\|\cdot\|_\infty)$ en $(C,\|\cdot\|_\infty)$**, pero con la norma $\|f\|_{C^1}=\|f\|_\infty+\|f'\|_\infty$ en el dominio, $\|Df\|_\infty\le\|f\|_{C^1}$ y $D$ es acotada de norma $1$. Esa es la idea de fondo de los espacios de Sobolev (los de [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html)): se agranda la norma del dominio para que la derivada sea acotada. En el [cap. 6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html) aparece el otro lado: $D$ con dominio $C^1[0,\pi]$ tiene gráfico cerrado en $C[0,\pi]\times C[0,\pi]$ y sin embargo no es acotada, porque el dominio no es completo con la norma del supremo.

### Práctica (en la terminal): La norma de la derivada en los polinomios de grado n

Vas a calcular $\|D_n\|$ para $n=5,10,20$ con la norma del supremo en $[0,1]$. Es un programa lineal: se maximiza $p'(x_0)$ sobre los polinomios con $|p(x)|\le1$ en una malla fina, escritos en la base de Chebyshev (`numpy.polynomial.chebyshev`) para que sea estable, con `scipy.optimize.linprog`. Trabaja en la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `derivada_polinomios.py` y ejecútalo con `python derivada_polinomios.py`.

```
"""Norma de la derivada en los polinomios de grado <= n con la norma del supremo en [0, 1].

Uso: python derivada_polinomios.py
"""
import numpy as np
import matplotlib.pyplot as plt
from numpy.polynomial import chebyshev as C
from scipy.optimize import linprog

def norma_derivada(n, puntos=8001):
    """Máximo de |p'(x0)| con |p(x)| <= 1 en una malla fina: un programa lineal en los coeficientes de Chebyshev."""
    x = np.linspace(0, 1, puntos)
    V = C.chebvander(2 * x - 1, n)                  # p(x) = sum c_k T_k(2 x - 1)
    restricciones = np.vstack([V, -V])
    cotas = np.ones(2 * puntos)
    mejor = 0.0
    for x0 in (0.0, 0.1, 0.25, 0.5):                # por simetría basta mirar [0, 1/2]
        # p'(x0) = 2 * sum c_k T_k'(2 x0 - 1)
        d = 2 * np.array([C.chebval(2 * x0 - 1, C.chebder(np.eye(n + 1)[k])) for k in range(n + 1)])
        r = linprog(-d, A_ub=restricciones, b_ub=cotas, bounds=[(None, None)] * (n + 1), method="highs")
        mejor = max(mejor, -r.fun)
    return mejor

grados = [5, 10, 20]
print("  n   norma de D (programa lineal)   2 n^2   cociente de x^n")
norms = []
for n in grados:
    v = norma_derivada(n)
    norms.append(v)
    print(f"{n:3d}   {v:24.2f}   {2 * n * n:6d}   {n:10d}")

ns = np.arange(1, 31)
fig, ax = plt.subplots(figsize=(6, 3.5))
ax.loglog(ns, 2 * ns**2, label="2 n^2 (Markov)")
ax.loglog(ns, ns, "--", label="n (el cociente de x^n)")
ax.loglog(grados, norms, "o", color="black", label="norma calculada")
ax.set_xlabel("grado n")
ax.set_ylabel("norma de D en los polinomios de grado <= n")
ax.legend()
fig.tight_layout()
plt.savefig("derivada_polinomios.png")
plt.show()
```

2. Cambia `grados` (prueba `[2, 4, 8, 16]`) y vuelve a correrlo. En esta máquina, la salida fue:

```
  n   norma de D (programa lineal)   2 n^2   cociente de x^n
  5                      50.00       50            5
 10                     200.00      200           10
 20                     800.01      800           20
```

**Qué observar:** la norma calculada coincide con $2n^2$ (el $800{,}01$ es el error de usar una malla en lugar de todo $[0,1]$) y es mucho mayor que el cociente $n$ de $x^n$: el peor polinomio no es $x^n$ sino $T_n(2x-1)$, que oscila entre $-1$ y $1$ con mucha rapidez. En la gráfica de ejes logarítmicos los puntos siguen una recta de pendiente $2$. Como $2n^2\to\infty$, en el límite la derivada no es acotada: ninguna constante $M$ sirve para todos los grados.

*Diagrama: **La galería de operadores del capítulo y sus normas.** Una tabla visual de seis filas: los desplazamientos $S$ y $T$ en $\ell^p$ (norma $1$), la multiplicación $M_x$ en $C[0,1]$ (norma $1$), la diagonal $D_\lambda$ con $\lambda_n=1/n$ en $\ell^2$ (norma $1$), el operador integral $K$ de núcleo $\min(x,y)$ en $C[0,1]$ (norma $1/2$), Volterra $V$ en $C[0,1]$ (norma $1$) y la derivada $D$ en $\mathcal P[0,1]$ (no acotada, $2n^2$ en grado $n$). Las acotadas en verde y la derivada en naranja.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-diagrama-8))

## Homeomorfismos lineales y equivalencia de normas

**Definición 2.23** (isomorfismo y normas equivalentes). Una lineal $T:X\to Y$ es un **homeomorfismo lineal** (*linear homeomorphism*, o isomorfismo de normados) si es biyectiva y tanto $T$ como $T^{-1}$ son continuas. Si además $\|Tx\|=\|x\|$ para todo $x$, es un **isomorfismo isométrico** (*isometric isomorphism*). Dos normas $\|\cdot\|_a$ y $\|\cdot\|_b$ sobre un mismo espacio vectorial son **equivalentes** (*equivalent*) si existen $m,M>0$ con

$$
m\|x\|_a\le\|x\|_b\le M\|x\|_a\quad\text{para todo }x .\tag{2.7}
$$

**Teorema 2.24** (caracterización de los isomorfismos). Una lineal biyectiva $T:X\to Y$ es un homeomorfismo si y solo si existen $0<m\le M$ con $m\|x\|\le\|Tx\|\le M\|x\|$ para todo $x$. Dos normas son equivalentes si y solo si la identidad entre los dos espacios normados es un homeomorfismo.

**Demostración · [Teorema 2.24](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-equivalencia).** Si $T$ y $T^{-1}$ son continuas, por el [Teorema 2.2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-continuidad) hay $M$ con $\|Tx\|\le M\|x\|$ y $C$ con $\|x\|=\|T^{-1}Tx\|\le C\|Tx\|$: sirve $m=1/C$. Al revés, la cota superior da $T$ acotada y la inferior, $\|T^{-1}y\|\le\frac1m\|y\|$, da $T^{-1}$ acotada. La segunda afirmación es el caso $T=I$. $\blacksquare$

∎

Cuatro cosas se conservan por normas equivalentes: los conjuntos abiertos, las sucesiones convergentes, las sucesiones de Cauchy y los conjuntos acotados. De ahí que **la completitud también**: si $\|\cdot\|_a$ y $\|\cdot\|_b$ son equivalentes, $(X,\|\cdot\|_a)$ es de Banach si y solo si $(X,\|\cdot\|_b)$ lo es. Pasar a una norma equivalente cambia las constantes, no la topología ni los teoremas.

**Ejemplo 2.25** (∞ y 1 en C[0, 1] no son equivalentes). Como $\|f\|_1\le\|f\|_\infty$, la desigualdad de un lado vale. Pero $\|x^n\|_\infty/\|x^n\|_1=n+1$ no tiene cota: el otro lado falla (es el [Ejemplo 2.3](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-ej-identidad)). Otra manera de verlo: $(C[0,1],\|\cdot\|_\infty)$ es completo y las rampas del cap. 1 muestran que $(C[0,1],\|\cdot\|_1)$ no lo es, y la completitud se conserva por equivalencia. El [cap. 6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html) demuestra el recíproco: dos normas completas y comparables siempre son equivalentes.

En $\mathbb R^n$ hay equivalencias explícitas, con constantes que dependen de $n$:

$$
\|x\|_\infty\le\|x\|_2\le\|x\|_1\le n\|x\|_\infty,\qquad \|x\|_1\le\sqrt n\,\|x\|_2 .\tag{2.8}
$$

*Diagrama: **Normas equivalentes en $\mathbb R^2$ como bolas anidadas.** Cinco figuras una dentro de otra: el rombo $B_1$ (naranja), el círculo $B_2$ (azul), el cuadrado $B_\infty$ (verde), el círculo de radio $\sqrt2$ y el rombo de radio $2$ (discontinuos): $B_1\subset B_2\subset B_\infty\subset\sqrt2B_2\subset2B_1$. A la derecha, las desigualdades de normas en $\mathbb R^2$ y en $\mathbb R^n$, y el aviso de que las constantes crecen con $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-diagrama-9))

## En dimensión finita todas las normas son equivalentes y toda lineal es continua

**Teorema 2.26** (normas en dimensión finita). En un espacio vectorial $X$ de dimensión finita $n$, todas las normas son equivalentes.

**Demostración · [Teorema 2.26](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-dimfin).** Sea $(e_1,\dots,e_n)$ una base y $\|x\|_1=\sum|x_i|$ para $x=\sum x_ie_i$; $(X,\|\cdot\|_1)$ es una copia de $\mathbb K^n$ con la norma $1$. Como la equivalencia es una relación simétrica y transitiva, basta ver que cualquier norma $\|\cdot\|$ es equivalente a $\|\cdot\|_1$.

*Cota superior.* $\|x\|\le\sum|x_i|\,\|e_i\|\le M\|x\|_1$, con $M=\max_i\|e_i\|$.

*Cota inferior.* De la cota superior, $\bigl|\|x\|-\|y\|\bigr|\le\|x-y\|\le M\|x-y\|_1$: la función $x\mapsto\|x\|$ es continua para $\|\cdot\|_1$. La esfera $S=\{x:\|x\|_1=1\}$ es cerrada y acotada en $\mathbb K^n$, luego compacta ([Topología, cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)), y la función continua $\|\cdot\|$ alcanza en ella un mínimo $m$. Como $0\notin S$ y $\|\cdot\|$ es norma, $m>0$. Para $x\ne0$, $x/\|x\|_1\in S$, así que $\|x\|\ge m\|x\|_1$. $\blacksquare$

∎

**Corolario 2.27** (consecuencias de la dimensión finita). (a) Toda lineal $T:X\to Y$ con $\dim X<\infty$ es continua, para cualquier norma de $Y$. (b) Todo espacio normado de dimensión finita es de Banach. (c) Todo subespacio de dimensión finita de un normado cualquiera es cerrado.

**Demostración · [Corolario 2.27](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-dimfin-consecuencias).** (a) Con la norma $\|\cdot\|_1$ de la demostración anterior, $\|Tx\|\le\sum|x_i|\,\|Te_i\|\le\max_i\|Te_i\|\,\|x\|_1$, y $\|\cdot\|_1$ es equivalente a la norma dada. (b) $\mathbb K^n$ con $\|\cdot\|_1$ es completo (una sucesión de Cauchy lo es coordenada a coordenada, y $\mathbb K$ es completo), y la completitud pasa por equivalencia. (c) Un subespacio $Y$ de dimensión finita es completo por (b); un subconjunto completo de un espacio métrico es cerrado. $\blacksquare$

∎

Dos advertencias. La primera: «todas equivalentes» no quiere decir «da igual». Las constantes de la [(2.8)](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#eq:af02-normas-rn) crecen con $n$, y en cálculo numérico, con matrices grandes, eso decide qué norma conviene. La segunda: la propiedad (a) es exclusiva de la dimensión finita.

**Observación 2.28** (La galería: c₀₀ vuelve (cap. 2)). El espacio $c_{00}$ de las sucesiones con finitos términos no nulos y la norma $\|\cdot\|_\infty$ (cap. 1) es el ejemplo más sencillo de que, en dimensión infinita, hay lineales discontinuas: $f(x)=\sum_nn\,x_n$ es una funcional lineal bien definida (la suma es finita) con $f(e_n)=n$ y $\|e_n\|_\infty=1$. Vuelve en el cap. 5 como $f_n(x)=n\,x_n$.

**Proposición 2.29** (funcionales discontinuas en dimensión infinita). Si $X$ es un normado de dimensión infinita, existe una funcional lineal $f:X\to\mathbb K$ que no es continua.

**Demostración · [Proposición 2.29](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-discontinua).** Por el lema de Zorn, $X$ tiene una **base de Hamel** (*Hamel basis*) $B$, un conjunto linealmente independiente que genera $X$ con combinaciones finitas ([Lógica y conjuntos, cap. 12](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)), que es infinita. Se eligen vectores distintos $b_1,b_2,\dots$ de $B$ y se define $f(b_n)=n\|b_n\|$ y $f(b)=0$ para el resto de los elementos de $B$; la extensión lineal queda bien definida. Entonces $|f(b_n)|/\|b_n\|=n$ no está acotado y $f$ no es acotada. $\blacksquare$

∎

Esa demostración usa el axioma de elección, y no es casual: en un espacio de Banach no se conoce ninguna construcción de una funcional discontinua que lo evite. Por eso, en análisis funcional, «lineal» casi siempre quiere decir «lineal y continua».

## El lema de Riesz y su consecuencia: la bola cerrada es compacta si y solo si la dimensión es finita

En $\mathbb R^n$, la bola cerrada es compacta (Heine-Borel). Es la propiedad que más se echa de menos en dimensión infinita, y el lema de Riesz dice por qué.

**Lema 2.30** (lema de Riesz (Riesz's lemma)). Sea $Y$ un subespacio cerrado y propio ($Y\ne X$) de un normado $X$, y $\theta\in(0,1)$. Existe $x\in X$ con $\|x\|=1$ y $d(x,Y)\ge\theta$.

**Demostración · [Lema 2.30](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-riesz).** Sea $z\in X\setminus Y$ y $d=d(z,Y)=\inf_{y\in Y}\|z-y\|$. Como $Y$ es cerrado, $d>0$ (si $d=0$, $z$ estaría en la clausura de $Y$). Como $d/\theta>d$, hay $y_0\in Y$ con $\|z-y_0\|\le d/\theta$. Sea $x=(z-y_0)/\|z-y_0\|$, de norma $1$. Para $y\in Y$, el vector $y_0+\|z-y_0\|\,y$ está en $Y$, luego

$$
\|x-y\|=\frac{\|z-(y_0+\|z-y_0\|\,y)\|}{\|z-y_0\|}\ge\frac d{\|z-y_0\|}\ge\theta .\qquad\blacksquare
$$

∎

*Diagrama: **El lema de Riesz y la sucesión que produce.** A la izquierda, en el plano: un subespacio $Y$ (una recta), un punto $z$ fuera, el punto $y_0$ de $Y$ a distancia $\le d/\theta$ de $z$ y el vector unitario $x=(z-y_0)/\|z-y_0\|$, cuya distancia a $Y$ es al menos $\theta$. A la derecha, la bola unitaria con cuatro puntos $x_1,\dots,x_4$ con una bolita alrededor de cada uno, sin tocarse, y la cadena $X_1\subset X_2\subset X_3$ con $d(x_{k+1},X_k)\ge1/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-diagrama-10))

**Teorema 2.31** (la bola cerrada es compacta si y solo si dim X < ∞). Sea $X$ un espacio normado. La bola unitaria cerrada $B_X$ es compacta si y solo si $X$ tiene dimensión finita.

**Demostración · [Teorema 2.31](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-bola-compacta).** (⇐) Si $\dim X=n$, la aplicación de coordenadas $\mathbb K^n\to X$ es un homeomorfismo con la norma $\|\cdot\|_1$ por el [Teorema 2.26](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-dimfin). $B_X$ es cerrada y acotada para esa norma (la norma de $X$ es continua y equivalente), luego compacta en $\mathbb K^n$ por Heine-Borel, y su imagen por el homeomorfismo inverso lo es en $X$.

(⇒) Se supone $\dim X=\infty$ y se construye una sucesión en $B_X$ sin subsucesión convergente. Sea $x_1$ de norma $1$ y $X_1=\operatorname{span}\{x_1\}$. Dados $x_1,\dots,x_k$, el subespacio $X_k=\operatorname{span}\{x_1,\dots,x_k\}$ tiene dimensión finita: es cerrado por el [Corolario 2.27](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-dimfin-consecuencias) y propio porque $\dim X=\infty$. Por el [Lema 2.30](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-riesz) con $\theta=\tfrac12$ hay $x_{k+1}$ de norma $1$ con $d(x_{k+1},X_k)\ge\tfrac12$. Para $m<n$, $x_m\in X_{n-1}$ y entonces $\|x_n-x_m\|\ge\tfrac12$. Ninguna subsucesión es de Cauchy, así que ninguna converge, y $B_X$ no es secuencialmente compacta; en un espacio métrico, eso es no compacta ([Topología, cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)). $\blacksquare$

∎

**Observación 2.32** (La galería: la base canónica vuelve (cap. 2)). En $\ell^p$ la sucesión $e_n$ está en la bola unitaria y $\|e_n-e_m\|_p=2^{1/p}$ para $n\ne m$ (y $1$ para $p=\infty$, también en $c_0$): ninguna subsucesión es de Cauchy. Es la sucesión de Riesz hecha a mano. En el cap. 9 se verá que $e_n\to0$ **débilmente**.

> **Laboratorio interactivo: El lema de Riesz en acción: construye una sucesión en la bola unitaria con distancias mayores que 1/2 entre sí, sin fin**
>
> En el plano (con la norma 1, 2 o $\infty$) pon puntos en la bola unitaria uno por uno, cada uno a distancia al menos $\theta$ de los anteriores, y cuenta cuántos caben: se llena, siempre. En $\ell^1$, $\ell^2$ y $\ell^\infty$ (dimensión infinita), el punto $k$ es el vector $e_k$ y la tabla de distancias muestra que todos están separados por la misma cantidad ($2$, $\sqrt2$ y $1$): la sucesión no se acaba. Sube $\theta$ y mira dónde dejan de bastar los $e_k$.
>
> En el plano, haz clic dentro de la bola para poner tú un punto (se rechaza si queda a distancia menor que θ de otro), o usa los botones. En los espacios de sucesiones, el punto k es el vector eₖ. Las bolas de radio θ/2 alrededor de los puntos no se tocan.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#02-lab-4

Tres consecuencias para lo que viene. Primera: **un conjunto compacto de un espacio de dimensión infinita tiene interior vacío**, porque si contuviera una bola, $B_X$ sería compacta ([Ejercicio 2.8](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-ejr-8)); en $\ell^2$, los compactos son «finos». Segunda: ninguna de las propiedades de «cerrado y acotado» sirve ya para decidir si un conjunto de funciones tiene límites de subsucesiones; en $C(K)$ el criterio es el de Arzelà-Ascoli del [cap. 3](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html). Tercera: se perdió la compacidad de la bola, pero se puede recuperar con una topología más pobre, la débil ([cap. 9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html)), y los operadores que sí mandan acotados en relativamente compactos, los **compactos**, son el centro del [cap. 11](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html).

> **En la práctica.** **El operador acotado es lo que se puede calcular.** En NumPy, `numpy.linalg.norm(A, 1)`, `(A, 2)` y `(A, np.inf)` calculan justo las tres normas de operador de esta página: máxima suma de columna, mayor valor singular y máxima suma de fila; `scipy.sparse.linalg.svds` obtiene el mayor valor singular de matrices grandes sin formarlas. La derivada discretizada lo muestra en el cálculo: las filas interiores de la matriz de diferencias centrales con paso $h$ suman $1/h$ en valor absoluto, de modo que su norma $\infty$ es al menos $1/h$ y crece sin cota al afinar la malla. Es la cara numérica de que $D$ no sea acotada, y una razón para preferir la formulación integral (la de Volterra de esta sección, acotada) a la diferencial. En los asistentes de demostración, Lean con mathlib tiene `ContinuousLinearMap.opNorm_le_bound` (la [(2.3)](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#eq:af02-formulas)), `LinearMap.continuous_of_finiteDimensional` (el corolario de dimensión finita) y `riesz_lemma`.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Calcula $\|B\|_1$, $\|B\|_\infty$ y una cota de $\|B\|_2$ para $B=\begin{pmatrix}1&-2\\3&4\end{pmatrix}$.

**Pista.** Suma los valores absolutos por columnas y por filas. Para la cota de $\|B\|_2$, usa que $\|B\|_2\le\sqrt{\|B\|_1\|B\|_\infty}$.

**Solución.** Las columnas suman $4$ y $6$: $\|B\|_1=6$. Las filas suman $3$ y $7$: $\|B\|_\infty=7$. La cota es $\|B\|_2\le\sqrt{42}\approx6{,}48$. El valor exacto es $\sqrt{15+5\sqrt5}\approx5{,}117$ (los valores propios de $B^{\!\top}\!B$ son $15\pm5\sqrt5$).

**Ejercicio 2.2** ★☆☆. En $C[0,1]$ con la norma del supremo, calcula la norma de las funcionales $\varphi(f)=\int_0^1t\,f(t)\,dt$ y $\delta(f)=f(\tfrac12)$.

**Pista.** Acota $|\varphi(f)|$ por $\|f\|_\infty\int_0^1t\,dt$ y busca una $f$ con $\|f\|_\infty=1$ donde se alcance.

**Solución.** $|\varphi(f)|\le\|f\|_\infty\int_0^1t\,dt=\tfrac12\|f\|_\infty$, con igualdad en $f\equiv1$: $\|\varphi\|=\tfrac12$. $|\delta(f)|\le\|f\|_\infty$ con igualdad en $f\equiv1$: $\|\delta\|=1$.

**Ejercicio 2.3** ★☆☆. Sea $T$ el desplazamiento izquierdo en $\ell^2$. Demuestra que $T^nx\to0$ para cada $x$ pero $\|T^n\|=1$ para todo $n$.

**Pista.** $\|T^nx\|_2^2$ es la cola de una serie convergente. Para la norma, evalúa en $e_{n+1}$.

**Solución.** $\|T^nx\|_2^2=\sum_{k>n}|x_k|^2\to0$ por ser la cola de $\sum|x_k|^2<\infty$. Como $T^ne_{n+1}=e_1$, $\|T^n\|\ge1$; y $\|T^n\|\le\|T\|^n=1$. Así $T^n\to0$ puntualmente pero no en la norma de operador.

**Ejercicio 2.4** ★★☆. Demuestra que $\|ST\|\le\|S\|\,\|T\|$ puede ser estricta: da $S,T\in L(\mathbb R^2)$ con $\|ST\|<\|S\|\|T\|$ y comprueba que $\|T^n\|\le\|T\|^n$.

**Pista.** Elige $S$ y $T$ que proyecten sobre ejes distintos.

**Solución.** Con $S=\begin{pmatrix}1&0\\0&0\end{pmatrix}$ y $T=\begin{pmatrix}0&0\\0&1\end{pmatrix}$, $ST=0$ y $\|S\|\|T\|=1$. Para las potencias, inducción: $\|T^{n+1}\|=\|T\,T^n\|\le\|T\|\,\|T^n\|\le\|T\|^{n+1}$.

**Ejercicio 2.5** ★★☆. Sea $\lambda_n=1-\tfrac1n$ y $D_\lambda$ en $\ell^2$. Demuestra que $\|D_\lambda\|=1$ pero que no existe $x\ne0$ con $\|D_\lambda x\|=\|x\|$.

**Pista.** Compara $\sum\lambda_n^2|x_n|^2$ con $\sum|x_n|^2$ término a término.

**Solución.** $\sup\lambda_n=1$, luego $\|D_\lambda\|=1$ por la [Proposición 2.16](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-diagonal). Si $x\ne0$, algún $x_m\ne0$, y $\lambda_n^2<1$ para todo $n$ hace $\sum\lambda_n^2|x_n|^2<\sum|x_n|^2$. La norma no se alcanza: en dimensión infinita, el supremo de $\|Tx\|$ sobre la esfera puede no ser un máximo (en dimensión finita siempre lo es, por compacidad).

**Ejercicio 2.6** ★★☆. Calcula $\|K\|$ para los núcleos $k(x,y)=x-y$ y $k(x,y)=\cos(2\pi(x-y))$ en $C[0,1]$, y describe una $f$ que se acerque a la norma en cada caso.

**Pista.** Calcula $\Phi(x)=\int|k(x,y)|\,dy$ y su máximo. Para el segundo, $\int_0^1|\cos 2\pi u|\,du$ es la misma para todo $x$ por periodicidad.

**Solución.** Para $x-y$: $\Phi(x)=\tfrac{x^2}2+\tfrac{(1-x)^2}2$, con máximo $\tfrac12$ en $x=0$ y $x=1$; $\|K\|=\tfrac12$. En $x_0=1$, $k(1,y)=1-y\ge0$, así que $f\equiv1$ ya sirve. Para el coseno, $\Phi(x)=\int_0^1|\cos2\pi u|\,du=\tfrac2\pi$ para todo $x$ y $\|K\|=\tfrac2\pi\approx0{,}637$; $f\equiv1$ da $K1=0$, pero $f(y)=\cos(2\pi(x_0-y))/(|\cos(2\pi(x_0-y))|+\delta)$ se acerca a la cota.

**Ejercicio 2.7** ★★★. Sea $V$ el operador de Volterra en $C[0,1]$. Demuestra que $\|V^n\|=\tfrac1{n!}$ y deduce que $\sum_nV^n$ converge en $L(C[0,1])$.

**Pista.** Por inducción, $|V^nf(x)|\le\dfrac{x^n}{n!}\|f\|_\infty$. Compara con $V^n1=x^n/n!$. La serie se compara con la de $e$.

**Solución.** Si $|V^nf(x)|\le\tfrac{x^n}{n!}\|f\|_\infty$, entonces $|V^{n+1}f(x)|\le\int_0^x\tfrac{t^n}{n!}\,dt\,\|f\|_\infty=\tfrac{x^{n+1}}{(n+1)!}\|f\|_\infty$. Así $\|V^n\|\le\tfrac1{n!}$, y como $V^n1=\tfrac{x^n}{n!}$ alcanza ese valor, $\|V^n\|=\tfrac1{n!}$. La serie $\sum\|V^n\|=\sum\tfrac1{n!}=e<\infty$ converge absolutamente en $L(C[0,1])$, que es de Banach por el [Teorema 2.9](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-LXY-banach). Su suma es $(I-V)^{-1}$, la solución de $f-Vf=g$ (lo que se llama **serie de Neumann**, *Neumann series*).

**Ejercicio 2.8** ★★★. Demuestra que en un normado $X$ de dimensión infinita todo subconjunto compacto tiene interior vacío, y que la esfera unitaria no es compacta.

**Pista.** Si un compacto contiene una bola, una bola cerrada más chica es compacta. Traslada y reescala hasta $B_X$.

**Solución.** Si $K$ es compacto y contiene la bola abierta $B(a,r)$, la bola cerrada $\bar B(a,r/2)\subseteq K$ es cerrada dentro de un compacto, luego compacta. La aplicación $x\mapsto(x-a)\cdot\tfrac2r$ es un homeomorfismo que la lleva a $B_X$, que sería compacta: contradice el [Teorema 2.31](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html#af02-bola-compacta). Para la esfera, la sucesión $x_n$ de la demostración del teorema tiene norma $1$ y no tiene subsucesión de Cauchy, así que la esfera no es secuencialmente compacta.

**Ejercicio 2.9** ★★☆. En $C^1[0,\pi]$ con $\|f\|_{C^1}=\|f\|_\infty+\|f'\|_\infty$, demuestra que $D:(C^1,\|\cdot\|_{C^1})\to(C,\|\cdot\|_\infty)$ es acotada, y que $(C^1,\|\cdot\|_\infty)$ y $(C^1,\|\cdot\|_{C^1})$ no tienen normas equivalentes.

**Pista.** Para lo segundo, usa $f_n=\operatorname{sen}(nx)/n$ y compara las dos normas.

**Solución.** $\|Df\|_\infty=\|f'\|_\infty\le\|f\|_{C^1}$: $\|D\|\le1$. Con $f_n=\operatorname{sen}(nx)/n$, $\|f_n\|_\infty=1/n$ y $\|f_n\|_{C^1}=1/n+1\ge1$: el cociente $\|f_n\|_{C^1}/\|f_n\|_\infty\ge n$ no tiene cota, luego no existe $M$ con $\|f\|_{C^1}\le M\|f\|_\infty$. Las normas no son equivalentes.

## Con la IA

### Prompt para la IA: Ponme a prueba con «¿acotado o no?»

```
Dame operadores lineales entre espacios de funciones o de sucesiones (con núcleos integrales, multiplicaciones, desplazamientos y derivadas). Yo digo si son acotados, calculo su norma con una cota y un vector donde se alcanza, o doy una sucesión $x_n$ de norma 1 con $\|Tx_n\|\to\infty$. Corrige cada paso y, si me equivoco, dime qué hipótesis olvidé.
```

### Prompt para la IA: Revisa mi demostración con el lema de Riesz

```
Te voy a pasar una demostración de que cierta bola o cierto conjunto de un espacio de funciones no es compacto, usando el lema de Riesz. Revisa que el subespacio sea cerrado y propio, que la constante $\theta$ esté en $(0,1)$, que cada vector nuevo tenga norma 1 y que la separación valga para todos los vectores anteriores y no solo el último. Señala el primer error sin darme la demostración correcta.
```

## La idea clave

Un operador lineal entre normados es continuo exactamente cuando es acotado, y su norma es lo máximo que estira la bola unitaria. Con esa norma, $L(X,Y)$ es de Banach si $Y$ lo es, y el dual $X^*$ lo es siempre. Los operadores del curso tienen norma que se calcula con una cota y un vector que la alcanza (los desplazamientos, la multiplicación, la diagonal y los operadores integrales), salvo la derivada, que no es acotada. En dimensión finita todo es más fácil: todas las normas son equivalentes, toda lineal es continua y la bola cerrada es compacta; el lema de Riesz muestra que esto último solo ocurre ahí. **Para un operador lineal, ser continuo y estirar la bola unitaria una cantidad finita es lo mismo.**

## Pruébate

### Pruébate

- **¿Qué condición de acotación pide la definición de operador lineal acotado?**
  Respuesta: Que exista $M$ con $\|Tx\|\le M\|x\|$ para todo $x$; no que la imagen sea acotada.
- **¿Cómo se prueba que una lineal no es continua?**
  Respuesta: Con una sucesión $x_n$ de norma $1$ y $\|Tx_n\|\to\infty$, o con $x_n\to0$ y $Tx_n\not\to0$.
- **¿Cuánto vale la norma de operador de $K$ con núcleo $\min(x,y)$ en $C[0,1]$?**
  Respuesta: $\tfrac12$, el máximo de $\int_0^1\min(x,y)\,dy=x-x^2/2$, en $x=1$.
- **¿Por qué $L(X,Y)$ es completo si $Y$ lo es, aunque $X$ no lo sea?**
  Respuesta: Porque una sucesión de Cauchy de operadores lo es en cada punto $x$, y el límite puntual está en $Y$.
- **¿En qué espacios toda aplicación lineal es continua?**
  Respuesta: En los de dimensión finita, y solo en ellos: en dimensión infinita hay funcionales lineales discontinuas.
- **¿Qué dice el lema de Riesz, en una frase?**
  Respuesta: Que dado un subespacio cerrado propio hay vectores unitarios tan lejos de él como se quiera, menos de $1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la norma de Frobenius de una matriz y por qué satisface $\|A\|_2\le\|A\|_F\le\sqrt n\,\|A\|_2$?
   Pista: busca «Frobenius norm vs spectral norm inequality».
2. ¿Cómo se demuestra la desigualdad de Markov, $\|p'\|_\infty\le2n^2\|p\|_\infty$ en $[0,1]$, que el capítulo usa sin demostrar?
   Pista: busca «Markov brothers inequality proof».
3. ¿Qué es la derivada débil y por qué el espacio de Sobolev $H^1$ es completo?
   Pista: busca «weak derivative Sobolev space H1 complete».
4. ¿Qué pasa con un operador integral cuyo núcleo está solo en $L^2([0,1]^2)$ y no es continuo?
   Pista: busca «Hilbert-Schmidt integral operator».
5. ¿Por qué el lema de Riesz no se puede enunciar con $\theta=1$ en todos los espacios normados?
   Pista: busca «Riesz lemma theta = 1 fails counterexample».

## Para saber más

### Para saber más

- [Bounded operator](https://en.wikipedia.org/wiki/Bounded_operator) · operadores acotados, continuidad y norma, en inglés
- [Operator norm](https://en.wikipedia.org/wiki/Operator_norm) · la norma de operador y sus propiedades, en inglés
- [Matrix norm](https://en.wikipedia.org/wiki/Matrix_norm) · las normas inducidas de matrices (1, 2, ∞) y sus fórmulas, en inglés
- [Riesz's lemma](https://en.wikipedia.org/wiki/Riesz%27s_lemma) · el lema, su demostración y su caso límite, en inglés
- [Discontinuous linear map](https://en.wikipedia.org/wiki/Discontinuous_linear_map) · lineales discontinuas en dimensión infinita, en inglés
- [Markov brothers' inequality](https://en.wikipedia.org/wiki/Markov_brothers%27_inequality) · la cota 2n^2 de la derivada de un polinomio, en inglés
- [Shift operator](https://en.wikipedia.org/wiki/Shift_operator) · los desplazamientos y sus variantes, en inglés
- [numpy.linalg.norm](https://numpy.org/doc/stable/reference/generated/numpy.linalg.norm.html) · las normas de matriz que calcula NumPy, en inglés
- [scipy.optimize.linprog](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linprog.html) · el programa lineal de la práctica, en inglés
- [BoundedLinearMaps en mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/Normed/Operator/BoundedLinearMaps.html) · operadores lineales acotados formalizados en Lean, en inglés

---

# Espacios de funciones continuas: Dini, Stone-Weierstrass y Arzelà-Ascoli

*El espacio $C(K)$ de las funciones continuas sobre un compacto es el ejemplo que sostiene todo el curso, y este capítulo responde en él dos preguntas. ¿Cuándo un conjunto de funciones es denso? La respuesta es un asunto de álgebra: si es un álgebra con las constantes que separa puntos, Stone-Weierstrass lo hace denso. ¿Cuándo es relativamente compacto? La respuesta es la equicontinuidad: Arzelà-Ascoli. En el camino, el teorema de Dini da la convergencia uniforme a partir de la monotonía, los polinomios trigonométricos resultan densos en las funciones periódicas, y el teorema de existencia de Peano muestra para qué sirve la compacidad que Arzelà-Ascoli recupera.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html) apareció $C[a,b]$ con la norma $\|f\|_\infty=\max|f|$, y vimos que es de Banach: un límite uniforme de continuas es continua (la prueba completa está en [Topología, cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html)). Este capítulo trabaja dentro de ese espacio con $K$ compacto cualquiera. Hay una pregunta de **tamaño** (¿qué familias son **densas** (*dense*), es decir, se acercan tanto como se quiera a cualquier función del espacio?) y una de **compacidad** (¿qué familias tienen subsucesiones convergentes?). En $\mathbb R^n$ la segunda se contesta con «cerrado y acotado»; en $C(K)$ hace falta algo más, y eso es lo que vamos a descubrir.

## El teorema de Dini sobre la convergencia uniforme

> **Imagínalo así.** Piensa en una lluvia que moja un campo. Cada minuto, la zona donde el suelo ya está «casi seco» (a menos de $\varepsilon$ de su estado final) solo puede crecer, y al final cubre cada punto. Si el campo es **acotado y cerrado**, bastan finitas de esas zonas para cubrirlo entero, y a partir de ahí todo el campo está casi seco a la vez. Eso es Dini: la monotonía hace que las zonas crezcan, y la compacidad convierte «cada punto, a su tiempo» en «todos los puntos, a la vez».

Recordamos que $f_n\to f$ **uniformemente** (*uniformly*) si $\|f_n-f\|_\infty\to0$, es decir, si converge en la norma de $C(K)$. La **convergencia puntual** (*pointwise convergence*: $f_n(x)\to f(x)$ en cada $x$ por separado) no basta. Dini explica cuándo sí.

**Observación 3.1** (La galería: C(K) y la función de prueba g). $C[a,b]$ y $C(K)$ entraron en el cap. 1 y este capítulo les saca todo el partido. Aquí entra una pieza nueva, la **función de prueba continua** $g(x)=\operatorname{sen}(2\pi x)+x$ en $[0,1]$, que volverá en el cap. 8 con la base de Faber-Schauder. Tiene $g(0)=0$, $g(1)=1$ y $|g'|\le2\pi+1\approx7{,}28$.

**Teorema 3.2** (Dini). Sea $K$ un espacio topológico compacto y sean $f_n,f:K\to\mathbb R$ **continuas** con $f_n(x)\downarrow f(x)$ para cada $x$ (es decir, $f_1\ge f_2\ge\cdots$ y $f_n(x)\to f(x)$). Entonces $f_n\to f$ uniformemente.

La idea: el conjunto donde $f_n$ ya está a menos de $\varepsilon$ de $f$ es abierto, crece con $n$ y termina cubriendo $K$; la compacidad dice que un solo $n$ basta.

**Demostración · [Teorema 3.2](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-dini).** Sea $g_n=f_n-f\ge0$, continua, con $g_n\downarrow0$ en cada punto. Fijado $\varepsilon>0$, sea $U_n=\{x\in K:\ g_n(x)<\varepsilon\}$. Cada $U_n$ es abierto, porque $g_n$ es continua. Además $U_n\subseteq U_{n+1}$, porque $g_{n+1}\le g_n$. Y $\bigcup_nU_n=K$, porque $g_n(x)\to0$ para cada $x$. Por compacidad, finitos $U_{n_1},\dots,U_{n_r}$ cubren $K$, y como crecen, $K=U_N$ con $N=\max n_i$. Entonces, para $n\ge N$ y todo $x$, $0\le g_n(x)\le g_N(x)<\varepsilon$, o sea $\|f_n-f\|_\infty<\varepsilon$ para $n\ge N$. $\blacksquare$

∎

La versión con $f_n\uparrow f$ sale aplicando el teorema a $-f_n$. El ejemplo que cumple todo es $f_n(x)=x/(1+nx)$ en $[0,1]$: decrece en $n$ y tiende a $0$, y su supremo se alcanza en $x=1$ porque $x/(1+nx)$ crece en $x$, así que $\|f_n\|_\infty=1/(1+n)$: vale $0{,}5$, $0{,}166667$, $0{,}047619$ y $0{,}009901$ para $n=1,5,20,100$. Cada hipótesis es necesaria; lo mostramos quitándolas una por una.

**Ejemplo 3.3** (Tres modos de fallar). **Límite discontinuo:** $x^n$ en $[0,1]$ decrece, pero su límite puntual vale $0$ en $[0,1)$ y $1$ en $x=1$; no es continuo y $\sup_{[0,1)}x^n=1$ para todo $n$. **Sin monotonía:** $f_n(x)=nx\,e^{-nx}$ en $[0,1]$ tiende a $0$ en cada punto, pero su joroba en $x=1/n$ mide $1/e\approx0{,}368$ siempre; los conjuntos $U_n$ no crecen. **Sin compacidad:** $1/(1+nx)$ en $(0,1]$ decrece a $0$ en cada punto, pero su supremo es $1$ (el punto donde se separa del límite escapa hacia $0$, que no está en el dominio).

*Diagrama: **Dini en una figura.** Las gráficas de $x/(1+nx)$ para $n=1,3,5,10$ bajando hacia $0$ dentro de la franja de alto $\varepsilon=0{,}15$. Debajo, las barras de $U_n=\{f_n<\varepsilon\}$, que miden $0{,}18$, $0{,}27$, $0{,}6$ y $1$: abiertos que crecen hasta cubrir $[0,1]$. A la derecha, los tres pasos de la demostración y la conclusión por compacidad.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-diagrama-1))

*Diagrama: **Tres hipótesis, tres fallos.** Tres paneles: $x^n$ (el límite discontinuo, con el punto $(1,1)$ y el círculo vacío en $(1,0)$), $nx\,e^{-nx}$ (jorobas de altura $1/e$ que se corren hacia $0$) y $1/(1+nx)$ en $(0,1]$ (curvas que nacen en $1$ cerca de $0$). Bajo cada panel, el motivo del fallo y la cota que el supremo no cruza.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-diagrama-2))

> **Laboratorio interactivo: Dini paso a paso: sube n en una sucesión monótona con límite continuo y mira el error del supremo bajar a cero, el conjunto Uₙ crecer y cubrirlo todo; quita una hipótesis y mira cuál falla**
>
> Elige la sucesión y sube $n$. La curva se pinta de azul donde $f_n$ está a menos de $\varepsilon$ del límite y de naranja donde no; la barra de abajo es el conjunto $U_n$. En $x/(1+nx)$, la barra crece y llega a ser todo $[0,1]$ cuando $n>1/\varepsilon-1$; la lectura da $\|f_n-f\|_\infty=1/(1+n)$. En las otras tres sucesiones, con $\varepsilon$ menor que $1/e\approx0{,}368$, la barra nunca llega a cubrir: la lectura dice cuál hipótesis de Dini se rompe.
>
> Sube n y mira dos cosas: la curva de fₙ contra la franja, y la barra de abajo, que es el conjunto Uₙ = {x : |fₙ(x) − f(x)| < ε}. Cambia de sucesión para quitar una hipótesis del teorema de Dini a la vez.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-lab-1

Dini no es solo un ejercicio de convergencia: en la sección siguiente es el motor que aproxima $|t|$ con polinomios.

## Álgebras y subálgebras de C(K)

Dentro de $C(K)$ hay una estructura más que la de espacio vectorial: se puede multiplicar. Una **subálgebra** (*subalgebra*) de $C(K)$ es un subespacio $A$ cerrado por productos: $f,g\in A\Rightarrow fg\in A$. Decimos que $A$ **separa puntos** (*separates points*) si para $x\neq y$ en $K$ hay $f\in A$ con $f(x)\neq f(y)$. Las dos condiciones que cuentan son: contener las constantes y separar puntos.

**Ejemplo 3.4** (Seis subálgebras). En $C[a,b]$, los polinomios: contienen las constantes y la función $x$ separa puntos. En $C([0,1]^2)$, los polinomios en $x,y$: separan puntos con las coordenadas. En $C[-1,1]$, las funciones pares: son álgebra con constantes, pero $f(x)=f(-x)$ para toda par: **no separan** $x$ de $-x$. En $C[0,1]$, las $f$ con $f(p)=0$: son álgebra, pero **sin constantes** (y todas valen $0$ en $p$). Los polinomios trigonométricos, que veremos en la cuarta sección. Y, en el caso complejo, los polinomios en $z$ sobre la circunferencia $|z|=1$: separan puntos y tienen constantes, pero les pasa algo más sutil que veremos en la tercera sección.

*Diagrama: **Las casillas de Stone-Weierstrass.** Una tabla de seis familias (polinomios en $[a,b]$; polinomios en $x,y$; polinomios trigonométricos; funciones pares; funciones con $f(p)=0$; polinomios en $z$ sobre $|z|=1$) y cinco columnas: álgebra, constantes, separa puntos, cerrada por conjugación (*closed under conjugation*: contiene el conjugado de cada una de sus funciones) y densa. Verde en las que cumplen, naranja en las que fallan: las tres primeras son densas y las otras tres no, cada una por una casilla distinta.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-diagrama-3))

**Proposición 3.5** (el cierre de una subálgebra es una subálgebra). Si $A\subseteq C(K)$ es una subálgebra, su cierre $\overline A$ también.

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-cierre-alg).** Sean $f,g\in\overline A$ y $f_n\to f$, $g_n\to g$ con $f_n,g_n\in A$. Las sucesiones $(f_n)$ y $(g_n)$ están acotadas en norma, digamos por $R$, y $\|f_ng_n-fg\|_\infty\le\|f_n\|\,\|g_n-g\|+\|g\|\,\|f_n-f\|\to0$. Como $f_ng_n\in A$, el producto $fg$ está en $\overline A$. La suma y el producto por escalares se heredan igual. $\blacksquare$

∎

La pieza técnica de Stone-Weierstrass es que una subálgebra cerrada contiene el **valor absoluto** de cada una de sus funciones, aunque en el álgebra solo se sepa sumar y multiplicar. Se obtiene aproximando $|t|$ con polinomios sin término constante, y la herramienta es Dini.

**Lema 3.6** (polinomios que suben hacia la raíz). Sean $q_0=0$ y $q_{n+1}(s)=q_n(s)+\tfrac12\bigl(s-q_n(s)^2\bigr)$. Cada $q_n$ es un polinomio en $s$ sin término constante, y $q_n(s)\uparrow\sqrt s$ uniformemente en $[0,1]$.

**Demostración · [Lema 3.6](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-raiz).** Por inducción, $0\le q_n(s)\le\sqrt s$ para $s\in[0,1]$. Para $n=0$ es evidente. Si vale para $n$, entonces

$$
\sqrt s-q_{n+1}(s)=\bigl(\sqrt s-q_n(s)\bigr)\Bigl(1-\tfrac{\sqrt s+q_n(s)}2\Bigr)\ge0,\tag{3.1}
$$

porque el primer factor es $\ge0$ y el segundo está en $[0,1]$ (pues $0\le\sqrt s+q_n\le2$). Así $q_{n+1}\le\sqrt s$; y $q_{n+1}-q_n=\tfrac12(s-q_n^2)\ge0$ porque $q_n\le\sqrt s$. Entonces $(q_n(s))$ crece y está acotada por $\sqrt s$: tiene un límite $q(s)$, que cumple $q=q+\tfrac12(s-q^2)$, es decir $q^2=s$ y $q=\sqrt s$. Las $q_n$ son continuas, crecen y su límite $\sqrt s$ es continuo en el compacto $[0,1]$: por Dini la convergencia es uniforme. Por inducción cada $q_n$ es un polinomio en $s$ y $q_n(0)=0$. $\blacksquare$

∎

*Diagrama: **Los polinomios $q_n(t^2)$ suben hacia $|t|$.** Las curvas $q_n(t^2)$ para $n=1,2,4,8,16$ en $[-1,1]$, todas por debajo de $|t|$ y pegadas al origen, cada vez más cerca. Una tabla con el error máximo de cada una: $0{,}5$, $0{,}259$, $0{,}134$, $0{,}068$ y $0{,}034$; baja como $0{,}56/n$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-diagrama-4))

**Corolario 3.7** (una subálgebra cerrada es un reticulado (lattice)). Sea $A\subseteq C(K)$ una subálgebra cerrada. Si $f,g\in A$, entonces $|f|$, $\max\{f,g\}$ y $\min\{f,g\}$ están en $A$.

**Demostración · [Corolario 3.7](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-reticulado).** Sea $M=\|f\|_\infty>0$ (si $f=0$ no hay nada que probar). Como $f^2/M^2$ toma valores en $[0,1]$, $q_n(f^2/M^2)\to\sqrt{f^2/M^2}=|f|/M$ uniformemente. Cada $q_n$ no tiene término constante, así que $q_n(f^2/M^2)$ es suma de potencias de $f^2$ y pertenece a $A$ aunque $A$ no tenga constantes. Como $A$ es cerrada, $|f|=M\lim q_n(f^2/M^2)\in A$. Las otras dos salen de $\max\{f,g\}=\tfrac12(f+g+|f-g|)$ y $\min\{f,g\}=\tfrac12(f+g-|f-g|)$. $\blacksquare$

∎

## El teorema de Stone-Weierstrass, versión real y versión compleja (el caso de los polinomios en [a, b], con la demostración de Bernstein, está en Sucesiones y series)

**Teorema 3.8** (Stone-Weierstrass, versión real). Sea $K$ un espacio compacto y $A\subseteq C(K,\mathbb R)$ una subálgebra que contiene las constantes y separa puntos. Entonces $A$ es densa en $C(K,\mathbb R)$ con la norma del supremo.

La idea: se «arma» una $F$ cualquiera con máximos y mínimos de funciones de $A$, que existen en el cierre por el [Corolario 3.7](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-reticulado). Primero, interpolar en dos puntos.

**Lema 3.9** (interpolar en dos puntos). Si $A$ contiene las constantes y separa puntos, para $x\neq y$ y reales $a,b$ hay $h\in A$ con $h(x)=a$ y $h(y)=b$.

**Demostración · [Lema 3.9](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-dos-puntos).** Sea $f\in A$ con $f(x)\neq f(y)$. Entonces $h=a+(b-a)\dfrac{f-f(x)}{f(y)-f(x)}$ está en $A$ (combinación de $f$ y constantes) y cumple $h(x)=a$, $h(y)=b$. $\blacksquare$

∎

**Demostración · [Teorema 3.8](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-sw-real).** Sea $B=\overline A$: una subálgebra cerrada (por la [Proposición 3.5](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-cierre-alg)) que contiene las constantes y es reticulado. Basta ver que toda $F\in C(K)$ está en $B$. Fijamos $F$ y $\varepsilon>0$.

*Paso 1: una función que coincide con $F$ en $x$ y queda por debajo de $F+\varepsilon$.* Sea $x\in K$. Para cada $y\neq x$ el lema da $h_y\in A$ con $h_y(x)=F(x)$ y $h_y(y)=F(y)$ (y si $y=x$, la constante $F(x)$). El conjunto $V_y=\{z:\ h_y(z)<F(z)+\varepsilon\}$ es abierto y contiene a $y$. Por compacidad, finitos $V_{y_1},\dots,V_{y_m}$ cubren $K$. Sea $g_x=\min\{h_{y_1},\dots,h_{y_m}\}\in B$. Entonces $g_x(x)=F(x)$ y $g_x<F+\varepsilon$ en todo $K$.

*Paso 2: subir hasta $F-\varepsilon$.* El conjunto $W_x=\{z:\ g_x(z)>F(z)-\varepsilon\}$ es abierto y contiene a $x$ (allí $g_x(x)=F(x)$). Por compacidad, finitos $W_{x_1},\dots,W_{x_l}$ cubren $K$. Sea $G=\max\{g_{x_1},\dots,g_{x_l}\}\in B$. En cada $z$, $G(z)>F(z)-\varepsilon$ (porque $z$ está en algún $W_{x_j}$) y $G(z)<F(z)+\varepsilon$ (porque cada $g_{x_j}<F+\varepsilon$). Así $\|F-G\|_\infty<\varepsilon$, con $G\in B$. Como $B$ es cerrado, $F\in B$; luego $B=C(K,\mathbb R)$ y $A$ es densa. $\blacksquare$

∎

*Diagrama: **Stone-Weierstrass real, paso a paso.** Cinco cajas de arriba abajo: (1) $|f|\in\overline A$ por los $q_n$ y Dini; (2) $\overline A$ es reticulado (máximos y mínimos); (3) interpolar en dos puntos; (4) fijado $x$, el mínimo $g_x$ de finitas $h_y$ coincide con $F$ en $x$ y queda debajo de $F+\varepsilon$ (compacidad); (5) el máximo $G$ de finitas $g_x$ queda entre $F-\varepsilon$ y $F+\varepsilon$ (compacidad otra vez).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-diagrama-5))

El caso de los polinomios es el teorema de aproximación de Weierstrass: en $[a,b]$ los polinomios contienen las constantes y la función $x$ separa puntos, así que son densos en $C[a,b]$. La prueba constructiva con los polinomios de Bernstein está en [Sucesiones y series, cap. 8](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html), y aquí la obtenemos de nuevo sin construir nada. Pero el teorema da más: sirve en cualquier compacto. En un compacto $K\subseteq\mathbb R^2$, los polinomios en $x,y$ separan puntos con las dos coordenadas y son densos.

**Observación 3.10** (La galería: P[0,1] es denso en C[0,1]). El normado no completo $\mathcal P[0,1]$ del cap. 1 queda ahora ubicado: es un subespacio **denso** de $C[0,1]$, que es su completación. La serie de $e^x$ se salía de $\mathcal P[0,1]$ porque su límite no es un polinomio, pero sí está en $C[0,1]$.

> **Laboratorio interactivo: Stone-Weierstrass en el cuadrado: aproxima una superficie continua con polinomios en x e y de grado total d y sube el grado**
>
> Elige la superficie y sube el grado total $d$. A la izquierda, el mapa del error $|F-p|$ en el cuadrado, donde $p$ es el polinomio de mínimos cuadrados en una malla de $101\times101$ puntos; a la derecha, un corte horizontal de $F$ y de $p$. Con $F(x,y)=|x-y|$ el error se pega a la diagonal, donde la función tiene una arruga, y baja despacio: $0{,}2575$, $0{,}1575$, $0{,}0792$ y $0{,}0459$ con grado total $2$, $4$, $8$ y $12$. Con las superficies lisas cae mucho más rápido: el teorema solo garantiza que el error tiende a $0$, no a qué velocidad.
>
> Arrastra sobre el mapa (con el ratón o el dedo) para mover el corte, o usa el deslizador. El polinomio es el de mínimos cuadrados en una malla de 101 × 101 puntos; el error es el máximo de |F − p| en esa malla.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-lab-2

*Diagrama: **El error de $|x-y|$ por polinomios de grado total $d$.** A la izquierda, el error máximo contra $d$ de $1$ a $16$, con los puntos de $d=2,4,8,12$ resaltados ($0{,}2575$; $0{,}1575$; $0{,}0792$; $0{,}0459$) y la curva $0{,}6/d$ de referencia. A la derecha, el mapa de color del error de grado $8$: una franja intensa a lo largo de la diagonal $x=y$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-diagrama-6))

Hay una versión para funciones con valores complejos, y ahí la condición sobre la conjugación no sobra.

**Teorema 3.11** (Stone-Weierstrass, versión compleja). Sea $K$ compacto y $A\subseteq C(K,\mathbb C)$ una subálgebra (compleja) que contiene las constantes, separa puntos y es **cerrada por conjugación** ($f\in A\Rightarrow\bar f\in A$). Entonces $A$ es densa en $C(K,\mathbb C)$.

**Demostración · [Teorema 3.11](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-sw-complejo).** Sea $A_{\mathbb R}=A\cap C(K,\mathbb R)$, una subálgebra real con las constantes. Para $f\in A$, $\operatorname{Re}f=\tfrac12(f+\bar f)$ e $\operatorname{Im}f=\tfrac1{2i}(f-\bar f)$ están en $A$, luego en $A_{\mathbb R}$. $A_{\mathbb R}$ separa puntos: si $f(x)\ne f(y)$, alguna de $\operatorname{Re}f$, $\operatorname{Im}f$ los separa. Por la versión real, $A_{\mathbb R}$ es densa en $C(K,\mathbb R)$. Dada $F=u+iv$ y $\varepsilon>0$, hay $a,b\in A_{\mathbb R}$ con $\|u-a\|<\varepsilon/2$ y $\|v-b\|<\varepsilon/2$; entonces $a+ib\in A$ y $\|F-(a+ib)\|<\varepsilon$. $\blacksquare$

∎

**Ejemplo 3.12** (sin la conjugación, falla). Sea $K=\{z\in\mathbb C:\ |z|=1\}$ y $A$ los polinomios en $z$: contienen las constantes y $z$ separa puntos, pero $\bar z\notin\overline A$. Si $p_n\to\bar z=1/z$ uniformemente en $K$, entonces $\oint p_n\,dz\to\oint z^{-1}dz=2\pi i$; pero $\oint p_n\,dz=0$ para todo polinomio. Contradicción. Los polinomios en $z$ no son densos en $C(K)$: su clausura uniforme es el conjunto de las restricciones a la circunferencia de las funciones continuas en el disco cerrado y analíticas por dentro (el **álgebra del disco**, *disc algebra*); de eso se encarga [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html).

## Polinomios trigonométricos densos en las funciones periódicas continuas

Una función continua $2\pi$-periódica es lo mismo que una continua en la circunferencia $S^1=\{(x,y):x^2+y^2=1\}$, vía $\theta\mapsto(\cos\theta,\operatorname{sen}\theta)$ (un **homeomorfismo** (*homeomorphism*: biyección continua con inversa continua) entre $\mathbb R/2\pi\mathbb Z$ y $S^1$). Un **polinomio trigonométrico** (*trigonometric polynomial*) es $T(\theta)=a_0+\sum_{k=1}^m(a_k\cos k\theta+b_k\operatorname{sen}k\theta)$.

**Teorema 3.13** (los polinomios trigonométricos son densos). Todo $f\in C(\mathbb R/2\pi\mathbb Z)$ es límite uniforme de polinomios trigonométricos.

**Demostración · [Teorema 3.13](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-trig).** Sea $A$ el conjunto de los polinomios trigonométricos, visto como funciones sobre $S^1$ (que es compacto). Es un subespacio, y es cerrado por productos: $\cos j\theta\cos k\theta=\tfrac12[\cos(j+k)\theta+\cos(j-k)\theta]$, y fórmulas parecidas para $\operatorname{sen}\operatorname{sen}$ y $\operatorname{sen}\cos$. Contiene las constantes. Separa puntos: $\cos\theta$ y $\operatorname{sen}\theta$ son las coordenadas $x$ e $y$, que separan los puntos de $S^1$. Por Stone-Weierstrass real, $A$ es densa. $\blacksquare$

∎

*Diagrama: **De las periódicas al círculo.** A la izquierda, una función continua en $[0,2\pi]$ con $f(0)=f(2\pi)$ (los dos extremos marcados). Una flecha la pega sobre el círculo $S^1$, donde cada ángulo $\theta$ es el punto $(\cos\theta,\operatorname{sen}\theta)$. A la derecha, tres cajas: $1,x,y$ separan puntos; $\cos k\theta$ y $\operatorname{sen}k\theta$ son polinomios en $x,y$; el álgebra resultante cumple Stone-Weierstrass. Abajo, la conclusión y la advertencia sobre la serie de Fourier (*Fourier series*: la suma de senos y cosenos con los coeficientes de la función).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-diagrama-7))

En forma compleja, $\{e^{ik\theta}\}_{k\in\mathbb Z}$ genera un álgebra cerrada por conjugación ($\overline{e^{ik\theta}}=e^{-ik\theta}$), y el [Teorema 3.11](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-sw-complejo) da lo mismo. La densidad no dice que la **serie de Fourier** de una $f$ converja a $f$: eso falla para algunas $f$ continuas, y lo demostramos en el [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html), con la serie divergente de Fourier como consecuencia de Banach-Steinhaus. Las **medias de Cesàro** (*Cesàro means*: promedios de las primeras sumas parciales) de la serie, que se escriben con el **núcleo de Fejér** (*Fejér kernel*), sí dan una prueba constructiva del teorema. Una consecuencia inmediata es la unicidad de los coeficientes.

**Proposición 3.14** (unicidad de los coeficientes). Si $f\in C(\mathbb R/2\pi\mathbb Z)$ cumple $\int_0^{2\pi}f(\theta)e^{-ik\theta}d\theta=0$ para todo $k\in\mathbb Z$, entonces $f=0$.

**Demostración · [Proposición 3.14](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-unicidad-fourier).** Por hipótesis $\int f\,\overline T=0$ para todo polinomio trigonométrico $T$ (combinación lineal de las $e^{ik\theta}$, y la conjugación los deja en la misma clase). Tomamos $T_j\to f$ uniformemente. Entonces $\bigl|\int|f|^2\bigr|=\bigl|\int f\,\overline{(f-T_j)}\bigr|\le2\pi\|f\|_\infty\|f-T_j\|_\infty\to0$. Luego $\int|f|^2=0$ y, por continuidad, $f=0$. $\blacksquare$

∎

## Equicontinuidad

Ahora la segunda pregunta. En $C(K)$ una sucesión acotada no tiene por qué tener una subsucesión convergente: $\operatorname{sen}(nx)$ en $[0,\pi]$ está acotada por $1$, pero $\int_0^\pi(\operatorname{sen}nx-\operatorname{sen}mx)^2dx=\pi$ si $n\neq m$, así que $\|\operatorname{sen}nx-\operatorname{sen}mx\|_\infty\ge1$ y ninguna subsucesión es de Cauchy. Lo que le falta a esa familia es que todas sus funciones varíen a la vez con la misma rapidez.

**Definición 3.15** (equicontinuidad). Sea $(K,d)$ un espacio métrico compacto y $\mathcal F\subseteq C(K)$. La familia $\mathcal F$ es **equicontinua** (*equicontinuous*) si para cada $x\in K$ y cada $\varepsilon>0$ hay $\delta>0$ tal que $d(x,y)<\delta\Rightarrow|f(y)-f(x)|<\varepsilon$ **para todas** las $f\in\mathcal F$. Es **uniformemente equicontinua** si el mismo $\delta$ sirve para todo $x$ y todas las $f$.

Cada $f$ por separado es continua y el $\delta$ depende de $f$; la equicontinuidad pide un $\delta$ común. Una familia finita siempre es equicontinua (el mínimo de finitos $\delta$). Una familia infinita puede serlo: si todas las $f\in\mathcal F$ son **lipschitzianas** (*Lipschitz*) con la misma constante $L$, entonces $\delta=\varepsilon/L$ sirve. Por ejemplo, $\{f\in C^1[a,b]:\ \|f'\|_\infty\le L\}$, por el teorema del valor medio, y $\{a\,g:\ |a|\le1\}$ con la $g$ de la galería, con $L=2\pi+1$.

**Proposición 3.16** (en un compacto, equicontinua es uniformemente equicontinua). Si $K$ es un métrico compacto, toda familia equicontinua $\mathcal F\subseteq C(K)$ es uniformemente equicontinua.

**Demostración · [Proposición 3.16](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-equi-uniforme).** Fijamos $\varepsilon>0$. Para cada $x\in K$ hay $\delta_x>0$ con $d(x,y)<\delta_x\Rightarrow|f(y)-f(x)|<\varepsilon/2$ para toda $f\in\mathcal F$. Las bolas $B(x,\delta_x/2)$ cubren $K$; por compacidad, finitas $B(x_i,\delta_{x_i}/2)$ también. Sea $\delta=\min_i\delta_{x_i}/2$. Si $d(y,z)<\delta$, con $y\in B(x_i,\delta_{x_i}/2)$ se tiene $d(z,x_i)<\delta_{x_i}$ y entonces $|f(y)-f(z)|\le|f(y)-f(x_i)|+|f(x_i)-f(z)|<\varepsilon$ para toda $f\in\mathcal F$. $\blacksquare$

∎

*Diagrama: **Un $\delta$ común, o ninguno.** A la izquierda, las funciones $a\,g$ para $a=1,\tfrac12,-\tfrac12,-1$ con una ventana vertical de ancho $\delta$: en ella ninguna cambia más de $L\delta$. A la derecha, $\operatorname{sen}(nx)$ para $n=1,4,12$ con una ventana igual: la de $n=12$ sube y baja casi dos unidades dentro de ella, y el cambio máximo en una ventana es $2\lvert\operatorname{sen}(n\delta/2)\rvert$, así que no hay un $\delta$ que sirva a todas.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-diagrama-8))

> **Laboratorio interactivo: Equicontinuidad: arrastra la ventana δ sobre una familia de funciones y mira el δ común que existe para las funciones lipschitzianas y el que se rompe con sen(nx)**
>
> Elige la familia (empieza con $\{a\,g\}$) y mueve la ventana. Un segmento por función une su valor al borde izquierdo con su valor al borde derecho: verde si cambia menos que $\varepsilon$, naranja si cambia $\varepsilon$ o más. La lectura da $\omega(\delta)$, el mayor cambio de **toda** la familia en una ventana de ese ancho, y el mayor $\delta$ que cumple $\omega(\delta)<\varepsilon$. Para $\{a\,g\}$ no depende de cuántas funciones haya; para $\operatorname{sen}(nx)$ y $x^n$ se achica sin parar al subir $N$.
>
> Arrastra la franja sobre la gráfica (o usa el deslizador de posición). La familia es equicontinua si, para cada ε, existe un δ que deja todos los segmentos en verde, en cualquier posición de la franja. Para la segunda y la tercera, sube N.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-lab-3

## El teorema de Arzelà-Ascoli, demostrado

**Teorema 3.17** (Arzelà-Ascoli). Sea $K$ un espacio métrico compacto y $\mathcal F\subseteq C(K)$ (real o complejo). Entonces $\mathcal F$ es **relativamente compacto** (*relatively compact*) en $C(K)$ (su cierre es compacto) si y solo si $\mathcal F$ está **acotado** (para alguna $R$, $\|f\|_\infty\le R$ para toda $f$) y es **equicontinuo**.

**Demostración · [Teorema 3.17](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-arzela-ascoli).** *($\Rightarrow$)* Si $\overline{\mathcal F}$ es compacto, es **totalmente acotado** (*totally bounded*: para cada $\varepsilon$ lo cubren finitas bolas de radio $\varepsilon$): dado $\varepsilon>0$ hay $f_1,\dots,f_m\in C(K)$ con $\mathcal F\subseteq\bigcup_iB(f_i,\varepsilon/3)$. Cada $f_i$ está acotada, y por tanto también $\mathcal F$. Cada $f_i$ es uniformemente continua ($K$ compacto), con un $\delta_i$ para $\varepsilon/3$; sea $\delta=\min\delta_i$. Si $f\in\mathcal F$ y $\|f-f_i\|<\varepsilon/3$, entonces para $d(x,y)<\delta$,

$$
|f(x)-f(y)|\le|f(x)-f_i(x)|+|f_i(x)-f_i(y)|+|f_i(y)-f(y)|<\varepsilon .\tag{3.2}
$$

Así $\mathcal F$ es equicontinua.

*($\Leftarrow$)* Sea $(f_n)$ una sucesión en $\mathcal F$. **Paso 1, el método diagonal** (*diagonal argument*). Un métrico compacto es **separable** (*separable*: tiene un subconjunto denso numerable): sea $\{q_1,q_2,\dots\}$ denso. Como $(f_n(q_1))$ está acotada, por Bolzano-Weierstrass hay una subsucesión $S_1$ de $(f_n)$ que converge en $q_1$. De $S_1$ se extrae una subsucesión $S_2$ que converge en $q_2$ (y sigue convergiendo en $q_1$); y así, $S_k\subseteq S_{k-1}$ converge en $q_1,\dots,q_k$. La **diagonal** $g_k=$ el $k$-ésimo término de $S_k$ es una subsucesión de $(f_n)$ y, desde el lugar $k$, es una subsucesión de cada $S_j$: converge en cada $q_j$.

**Paso 2, la diagonal es de Cauchy uniforme.** Sea $\varepsilon>0$. Por la [Proposición 3.16](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-equi-uniforme) hay $\delta$ con $d(x,y)<\delta\Rightarrow|f(x)-f(y)|<\varepsilon/3$ para toda $f\in\mathcal F$. Las bolas $B(q_j,\delta)$ cubren $K$ (el conjunto $\{q_j\}$ es denso); por compacidad, finitas $B(q_{j_1},\delta),\dots,B(q_{j_r},\delta)$ lo cubren. Como $g_k$ converge en cada $q_{j_i}$, hay $J$ con $|g_k(q_{j_i})-g_l(q_{j_i})|<\varepsilon/3$ para $k,l\ge J$ y $i=1,\dots,r$. Dado $x\in K$, elegimos $i$ con $x\in B(q_{j_i},\delta)$ y

$$
|g_k(x)-g_l(x)|\le|g_k(x)-g_k(q_{j_i})|+|g_k(q_{j_i})-g_l(q_{j_i})|+|g_l(q_{j_i})-g_l(x)|<\varepsilon\tag{3.3}
$$

para $k,l\ge J$. Es decir, $\|g_k-g_l\|_\infty\le\varepsilon$: $(g_k)$ es de Cauchy en $C(K)$, que es completo, y converge a una $g\in C(K)$.

**Paso 3, el cierre es compacto.** Toda sucesión de $\mathcal F$ tiene una subsucesión convergente en $C(K)$. Si $(h_n)$ está en $\overline{\mathcal F}$, elegimos $f_n\in\mathcal F$ con $\|h_n-f_n\|<1/n$; una subsucesión de $(f_n)$ converge a $g$ y la misma subsucesión de $(h_n)$ también. Así $\overline{\mathcal F}$ es secuencialmente compacto, y en un espacio métrico eso es compacto. $\blacksquare$

∎

*Diagrama: **El método diagonal.** A la izquierda, una matriz de $16$ funciones por cinco etapas: en cada etapa se conserva un subconjunto del anterior (casillas verdes), y un círculo marca la $k$-ésima función de la etapa $k$, que forma la diagonal. A la derecha, seis cajas encadenadas: conjunto denso numerable; etapa $k$ por Bolzano-Weierstrass; anidar los $S_k$; la diagonal converge en cada $q_k$; equicontinuidad y compacidad dan Cauchy uniforme; completitud de $C(K)$ da el límite.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-diagrama-9))

> **Laboratorio interactivo: Arzelà-Ascoli: genera funciones al azar con una semilla y una cota de Lipschitz, y mira a la página extraer por el método diagonal una subsucesión que converge uniformemente**
>
> Hay seiscientas funciones al azar, todas acotadas por $1$ y $L$-lipschitzianas (semilla inicial $2026$, y el botón «Otra semilla» la cambia). En la etapa $k$ se mira el valor en $q_k$ de las que sobreviven, se divide $[-1,1]$ en intervalos de ancho $2/(k+1)$ y se queda el grupo más numeroso (la caja naranja). Sube $k$: la banda verde que envuelve a las sobrevivientes se cierra, porque la equicontinuidad convierte «cerca en finitos puntos» en «cerca en todas partes». Sube $L$ y mira cómo la banda tarda más en cerrarse.
>
> En cada etapa k, del conjunto que queda se conserva el grupo grande de funciones cuyo valor en qₖ cae en un mismo intervalo de ancho 2/(k + 1) (la caja naranja). Sube k y mira cómo la banda verde que envuelve a las que quedan se cierra: la equicontinuidad convierte «los valores en finitos puntos están cerca» en «las funciones están cerca en todas partes».
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-lab-4

**Corolario 3.18** (los compactos de C(K)). Un subconjunto de $C(K)$ ($K$ compacto métrico) es compacto si y solo si es cerrado, acotado y equicontinuo. En particular, la bola unidad cerrada de $C(K)$ **no** es compacta si $K$ es infinito: hay puntos distintos $x_n\to x^*$ y picos $\varphi_n$ de altura $1$, con soportes disjuntos, que cumplen $\|\varphi_n-\varphi_m\|_\infty=1$ (no hay subsucesión de Cauchy) y no son equicontinuos en $x^*$.

Esto confirma, con una vía diferente, el lema de Riesz del [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html): en dimensión infinita acotado no basta. La equicontinuidad es la condición que se agrega. Una consecuencia que usaremos en el [cap. 11](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html): si $\mathcal F$ es un conjunto de funciones $C^1[0,1]$ con $\|f\|_\infty+\|f'\|_\infty\le1$, entonces es acotado y 1-lipschitziano, así que es relativamente compacto en $C[0,1]$.

## Una aplicación: el teorema de existencia de Peano sin condición de Lipschitz (el caso de Lipschitz está en Ecuaciones diferenciales ordinarias)

Una ecuación $y'=f(x,y)$ con $y(x_0)=y_0$. Si $f$ es lipschitziana en $y$, el método de Picard da existencia y **unicidad** (de eso se ocupa [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html), con punto fijo de Banach). Con $f$ solo continua, la unicidad se pierde: $y'=3y^{2/3}$, $y(0)=0$ tiene la solución $0$, la solución $x^3$ y, para cada $c\ge0$, la solución $(x-c)_+^3$ (que vale $0$ hasta $c$ y $(x-c)^3$ después; su derivada $3(x-c)_+^2$ es $3y^{2/3}$). La existencia sí sobrevive, y la demuestra Arzelà-Ascoli.

**Teorema 3.19** (Peano). Sea $f$ continua en el rectángulo $R=[x_0,x_0+a]\times[y_0-b,y_0+b]$, con $|f|\le M$ en $R$, y sea $h=\min\{a,\,b/M\}$. Entonces el problema $y'=f(x,y)$, $y(x_0)=y_0$ tiene al menos una solución de clase $C^1$ en $[x_0,x_0+h]$. (Hacia la izquierda es igual.)

La idea: construir soluciones aproximadas con poligonales de Euler, que son equicontinuas y acotadas; Arzelà-Ascoli extrae un límite, que resuelve la ecuación.

**Demostración · [Teorema 3.19](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-peano).** Para $n\ge1$ y $\tau=h/n$, sea $x_k=x_0+k\tau$. La **poligonal de Euler** (*Euler polygon*) $\varphi_n$ se define por $\varphi_n(x_0)=y_0$ y, en $[x_k,x_{k+1}]$, es el segmento de pendiente $f(x_k,\varphi_n(x_k))$. Por inducción en $k$ cada pendiente tiene módulo $\le M$ (porque $\varphi_n(x_k)$ queda en $[y_0-b,y_0+b]$: $|\varphi_n(x)-y_0|\le M(x-x_0)\le Mh\le b$). Entonces las $\varphi_n$ son $M$-lipschitzianas y $|\varphi_n-y_0|\le b$: son equicontinuas y acotadas en $C[x_0,x_0+h]$. Por [Teorema 3.17](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-arzela-ascoli), hay una subsucesión $\varphi_{n_j}\to\varphi$ uniformemente.

Ahora sea $\omega$ el **módulo de continuidad** (*modulus of continuity*: $\omega(s)$ es lo más que cambia $f$ cuando el punto se mueve a lo sumo $s$) de $f$ en $R$, que es uniformemente continua. Para $t\in[x_k,x_{k+1})$ se tiene $|t-x_k|\le\tau$ y $|\varphi_n(t)-\varphi_n(x_k)|\le M\tau$, luego

$$
\bigl|\varphi_n'(t)-f(t,\varphi_n(t))\bigr|=\bigl|f(x_k,\varphi_n(x_k))-f(t,\varphi_n(t))\bigr|\le\omega\bigl((1+M)\tau\bigr)=:\eta_n\to0 .\tag{3.4}
$$

Integrando, $\bigl|\varphi_n(x)-y_0-\int_{x_0}^xf(t,\varphi_n(t))\,dt\bigr|\le h\,\eta_n\to0$. Como $\varphi_{n_j}\to\varphi$ uniformemente y $f$ es uniformemente continua, $f(t,\varphi_{n_j}(t))\to f(t,\varphi(t))$ uniformemente. Pasando al límite en $j$,

$$
\varphi(x)=y_0+\int_{x_0}^xf\bigl(t,\varphi(t)\bigr)\,dt .\tag{3.5}
$$

El integrando es continuo, así que $\varphi$ es $C^1$, $\varphi'(x)=f(x,\varphi(x))$ y $\varphi(x_0)=y_0$. $\blacksquare$

∎

Nota la diferencia con Picard: aquí **no** converge toda la sucesión, solo una subsucesión, y subsucesiones distintas pueden dar límites distintos; Arzelà-Ascoli garantiza que hay límite, pero no que sea único. En dimensión infinita el teorema es falso en general: Dieudonné (1950) dio un contraejemplo en $c_0$ y Godunov (1975) mostró que ocurre en todo espacio de Banach de dimensión infinita. La razón es la de arriba: las bolas ya no son compactas, y la equicontinuidad no alcanza a reemplazar a la compacidad.

*Diagrama: **Peano.** A la izquierda, las soluciones de $y'=3y^{2/3}$, $y(0)=0$: $y=0$, $y=x^3$ y las que se quedan en $0$ hasta $c=0{,}3$ o $c=0{,}6$ y luego suben como $(x-c)^3$. A la derecha, seis cajas encadenadas: poligonales de Euler; $|\varphi_n'|\le M$; equicontinuas y acotadas, luego Arzelà-Ascoli; subsucesión uniforme; la ecuación integral con error $\eta_n\to0$; el límite resuelve la ecuación integral y es $C^1$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#03-diagrama-10))

### Práctica (en la terminal): Poligonales de Euler cuando la solución no es única

Vas a resolver $y'=3y^{2/3}$ con poligonales de Euler de paso $0{,}1$, $0{,}01$, $0{,}001$ y $0{,}0001$, desde $y(0)=0$ y desde $y(0)=10^{-8}$ (la constante `PERTURBACION`), y a medir su distancia a $x^3$ en $[0,1]$. Trabaja en la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `peano_euler.py` y ejecútalo con `python peano_euler.py`.

```
"""Peano sin unicidad: poligonales de Euler para y' = 3 y^(2/3) desde y(0) = 0 y desde y(0) = PERTURBACION (1e-8).

Uso: python peano_euler.py
"""
import numpy as np
import matplotlib.pyplot as plt

PERTURBACION = 1e-8  # condición inicial perturbada; prueba también 1e-12

def euler(y0, h, x_fin=1.0):
    """Poligonal de Euler de paso h para y' = 3 y^(2/3) en [0, x_fin]."""
    n = round(x_fin / h)
    x = np.linspace(0.0, x_fin, n + 1)
    y = np.empty(n + 1)
    y[0] = y0
    for k in range(n):
        y[k + 1] = y[k] + h * 3.0 * np.cbrt(y[k]) ** 2
    return x, y

malla = np.linspace(0, 1, 2001)
for y0 in (0.0, PERTURBACION):
    print(f"y(0) = {y0:g}")
    for h in (0.1, 0.01, 0.001, 0.0001):
        x, y = euler(y0, h)
        d_cubo = np.abs(np.interp(malla, x, y) - malla**3).max()
        print(f"  h = {h:<7g} y(1) = {y[-1]:.6f}   sup |poligonal - x^3| = {d_cubo:.5f}")

# la solución exacta desde y0 > 0 es (x + y0^(1/3))^3: se compara en x = 1
y0 = PERTURBACION
print(f"exacta desde {y0:g}: y(1) = {(1 + y0 ** (1 / 3)) ** 3:.6f}  (x^3 vale 1)")

fig, ax = plt.subplots(figsize=(6, 3.8))
ax.plot(malla, malla**3, "k", lw=2, label="x^3")
for h, estilo in ((0.1, "--"), (0.01, "-")):
    x, y = euler(PERTURBACION, h)
    ax.plot(x, y, estilo, lw=1.3, label=f"Euler desde {PERTURBACION:g}, h = {h}")
x, y = euler(0.0, 0.01)
ax.plot(x, y, "r", lw=2, label="Euler desde 0, h = 0,01")
ax.legend()
ax.set_title("y' = 3 y^(2/3): desde 0 se queda en 0")
fig.tight_layout()
plt.savefig("peano_euler.png")
plt.show()
```

2. Cambia la constante `PERTURBACION` a `1e-12` y vuelve a correrlo. La salida del paso 1, en esta máquina, fue:

```
y(0) = 0
  h = 0.1     y(1) = 0.000000   sup |poligonal - x^3| = 1.00000
  h = 0.01    y(1) = 0.000000   sup |poligonal - x^3| = 1.00000
  h = 0.001   y(1) = 0.000000   sup |poligonal - x^3| = 1.00000
  h = 0.0001  y(1) = 0.000000   sup |poligonal - x^3| = 1.00000
y(0) = 1e-08
  h = 0.1     y(1) = 0.196336   sup |poligonal - x^3| = 0.80366
  h = 0.01    y(1) = 0.846381   sup |poligonal - x^3| = 0.15362
  h = 0.001   y(1) = 0.988322   sup |poligonal - x^3| = 0.01168
  h = 0.0001  y(1) = 1.004630   sup |poligonal - x^3| = 0.00463
exacta desde 1e-08: y(1) = 1.006477  (x^3 vale 1)
```

**Qué observar:** desde $y(0)=0$ la poligonal es exactamente $0$ para todo paso, porque la pendiente $3\cdot0^{2/3}$ es $0$: Euler solo ve una de las soluciones. Desde $10^{-8}$, una perturbación minúscula, las poligonales despegan y se acercan a $x^3$: la distancia baja de $0{,}80$ a $0{,}0046$ al achicar el paso (el límite exacto es $(x+10^{-8/3})^3$, que en $x=1$ vale $1{,}006477$). Dos condiciones iniciales casi iguales dan soluciones a distancia $1$: no hay dependencia continua de los datos, y la causa es la falta de unicidad: desde $0$ hay varias soluciones y la perturbación elige entre ellas. Arzelà-Ascoli garantiza que alguna subsucesión converge; cuál es el límite depende de cómo se perturbe.

> **En la práctica.** **La aproximación de funciones y las ecuaciones sin solución cerrada.** Stone-Weierstrass está detrás de casi todo método que aproxima funciones con una familia sencilla: `numpy.polynomial` y el sistema Chebfun representan funciones por desarrollos de Chebyshev; la transformada rápida de Fourier (`numpy.fft`) trabaja con polinomios trigonométricos, que son densos por el [Teorema 3.13](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html#af03-trig). Una de las primeras demostraciones del teorema de aproximación universal de las redes neuronales (Hornik, Stinchcombe y White, 1989) se apoya en Stone-Weierstrass: cierta familia de funciones que producen las redes forma un álgebra que separa puntos. Arzelà-Ascoli es la herramienta con que se prueba que muchos problemas tienen solución sin calcularla: ecuaciones diferenciales con datos continuos (`scipy.integrate.solve_ivp` resuelve numéricamente, pero la existencia la da Peano), y el cálculo de variaciones. Los asistentes de demostración tienen todo esto: en Lean, mathlib tiene `polynomialFunctions_closure_eq_top` (Weierstrass), `ContinuousMap.subalgebra_topologicalClosure_eq_top_of_separatesPoints` (Stone-Weierstrass), `Monotone.tendstoUniformly_of_forall_tendsto` (Dini) y `BoundedContinuousFunction.arzela_ascoli`.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Con la función $g(x)=\operatorname{sen}(2\pi x)+x$ de la galería, ¿qué $\delta$ garantiza $|a\,g(x)-a\,g(y)|<0{,}1$ para toda $|a|\le1$ y $|x-y|<\delta$? ¿Es el mejor posible?

**Pista.** Usa $|g'|\le2\pi+1$ y el teorema del valor medio.

**Solución.** $|g(x)-g(y)|\le(2\pi+1)|x-y|$, así que $\delta=0{,}1/(2\pi+1)\approx0{,}0137$ sirve a toda la familia. No es el mejor: $|g'|$ alcanza $2\pi+1$ solo en $x=0$ y en $x=1$ y decrece a su alrededor, así que el cambio máximo en una ventana de ancho $\delta$ es algo menor que $(2\pi+1)\delta$ (el laboratorio 3 da $\omega(0{,}05)=0{,}359$, y $(2\pi+1)\cdot0{,}05=0{,}364$).

**Ejercicio 3.2** ★☆☆. Sea $f_n(x)=(1+x/n)^n$ en $[0,1]$. Demuestra que converge uniformemente a $e^x$ usando Dini.

**Pista.** Para ver que $f_n$ crece en $n$, aplica la desigualdad entre las medias aritmética y geométrica a $n$ copias de $1+x/n$ y un $1$.

**Solución.** Las medias de los $n+1$ números $1+\tfrac xn$ ($n$ veces) y $1$ dan $\Bigl(\tfrac{n+x+1}{n+1}\Bigr)^{n+1}\ge(1+\tfrac xn)^n$, es decir $f_{n+1}\ge f_n$. Cada $f_n$ es continua, $f_n(x)\to e^x$ en cada punto y $e^x$ es continua en el compacto $[0,1]$: por Dini (versión creciente), la convergencia es uniforme.

**Ejercicio 3.3** ★★☆. Decide si son densas en $C[0,1]$: (a) los polinomios en $x^2$; (b) los polinomios en $x(1-x)$. ¿Y en $C[-1,1]$?

**Pista.** Mira si la función generadora separa los puntos del intervalo.

**Solución.** (a) En $[0,1]$, $x\mapsto x^2$ es inyectiva, así que los polinomios en $x^2$ separan puntos y contienen constantes: son densos. En $[-1,1]$, $x^2$ no separa $x$ de $-x$: no son densos (toda función de ellos es par). (b) $x(1-x)$ toma el mismo valor en $x$ y en $1-x$: los polinomios en $x(1-x)$ no separan $0$ de $1$ y no son densos; todas sus funciones son simétricas respecto de $\tfrac12$, y el cierre contiene solo funciones simétricas. En $C[-1,1]$: la (a) ya se resolvió (no son densos), y la (b) tampoco, porque $x(1-x)$ toma el mismo valor en $x$ y en $1-x$ (por ejemplo, en $0$ y en $1$, que están en $[-1,1]$), no separa puntos y no es densa.

**Ejercicio 3.4** ★★☆. Demuestra que las funciones $\sum_{i=1}^ma_i(x)\,b_i(y)$, con $a_i,b_i\in C[0,1]$, son densas en $C([0,1]^2)$.

**Pista.** Comprueba que forman un álgebra con las constantes y separan puntos.

**Solución.** La suma y el producto $\bigl(\sum a_ib_i\bigr)\bigl(\sum a'_jb'_j\bigr)=\sum a_ia'_j\,b_ib'_j$ son del mismo tipo; las constantes son $a=c$, $b=1$. Separan puntos: $(x,y)\ne(x',y')$ difiere en una coordenada, y $a(x)=x$ o $b(y)=y$ lo detecta. El cuadrado es compacto: Stone-Weierstrass.

**Ejercicio 3.5** ★★☆. Demuestra que las funciones $\cos(kx)$, $k=0,1,2,\dots$, generan un subespacio denso de $C[0,\pi]$.

**Pista.** Mira el álgebra de los polinomios en $\cos x$ y recuerda que $\cos kx$ es un polinomio en $\cos x$ (Chebyshev).

**Solución.** $x\mapsto\cos x$ es inyectiva en $[0,\pi]$: los polinomios en $\cos x$ separan puntos, y son densos por Stone-Weierstrass. Además $\cos kx=T_k(\cos x)$ con $T_k$ un polinomio de grado $k$ (se prueba por inducción con $\cos(k+1)x+\cos(k-1)x=2\cos x\cos kx$), y recíprocamente $\cos^kx$ es combinación de $\cos jx$, $j\le k$. El subespacio generado por los cosenos es el mismo que el de los polinomios en $\cos x$.

**Ejercicio 3.6** ★★☆. Sea $\mathcal F\subseteq C(K)$ equicontinua ($K$ métrico compacto) y acotada en cada punto: $\sup_f|f(x)|<\infty$ para cada $x$. Demuestra que $\mathcal F$ está acotada en $C(K)$.

**Pista.** Cubre $K$ con finitas bolas de radio $\delta$, donde $\delta$ es el de la equicontinuidad para $\varepsilon=1$.

**Solución.** Sea $\delta$ con $d(x,y)<\delta\Rightarrow|f(x)-f(y)|<1$ para toda $f$ (uniformemente equicontinua, por la proposición). Finitas bolas $B(x_i,\delta)$ cubren $K$. Sea $R=\max_i\sup_f|f(x_i)|+1$. Para $x\in B(x_i,\delta)$ y $f\in\mathcal F$, $|f(x)|\le|f(x_i)|+1\le R$. Luego $\|f\|_\infty\le R$ para toda $f$.

**Ejercicio 3.7** ★★★. Sea $k:[0,1]^2\to\mathbb R$ continua y $(Tf)(x)=\int_0^1k(x,y)f(y)\,dy$. Demuestra que $T$ lleva la bola unidad de $C[0,1]$ en un conjunto relativamente compacto de $C[0,1]$. (Con $k(x,y)=\min(x,y)$ es el operador de la galería.)

**Pista.** Usa Arzelà-Ascoli: acota $\|Tf\|_\infty$ y estima $|Tf(x)-Tf(x')|$ con la continuidad uniforme de $k$.

**Solución.** Si $\|f\|_\infty\le1$, $|Tf(x)|\le\|k\|_\infty$, así que el conjunto es acotado. Como $k$ es uniformemente continua en el cuadrado, para $\varepsilon>0$ hay $\delta$ con $|x-x'|<\delta\Rightarrow|k(x,y)-k(x',y)|<\varepsilon$ para todo $y$, y entonces $|Tf(x)-Tf(x')|\le\int|k(x,y)-k(x',y)||f(y)|\,dy\le\varepsilon$ para toda $f$ de la bola. Es equicontinuo: Arzelà-Ascoli da la compacidad relativa. Que un operador lleve acotados en relativamente compactos es lo que se llama operador *compacto* (cap. 11).

**Ejercicio 3.8** ★★★. Demuestra que el conjunto $\mathcal L$ de las funciones $f:[0,1]\to\mathbb R$ con $f(0)=0$ y $|f(x)-f(y)|\le|x-y|$ es compacto en $C[0,1]$. Encuentra el máximo de $\int_0^1f$ sobre $\mathcal L$.

**Pista.** Cerrado, acotado, equicontinuo. Para el máximo, usa que $\int_0^1f$ es continua en la norma del supremo, y la cota $f(x)\le x$.

**Solución.** $\mathcal L$ es 1-lipschitziano (equicontinuo) y $|f(x)|\le x\le1$ (acotado). Es cerrado: si $f_n\to f$ uniformemente, $f(0)=0$ y $|f(x)-f(y)|=\lim|f_n(x)-f_n(y)|\le|x-y|$. Por Arzelà-Ascoli es compacto. La funcional $f\mapsto\int_0^1f$ es continua y alcanza su máximo en $\mathcal L$; como $f(x)\le x$, el máximo es $\int_0^1x\,dx=\tfrac12$, en $f(x)=x$.

**Ejercicio 3.9** ★★☆. Encuentra todas las soluciones de $y'=\sqrt{|y|}$, $y(0)=0$ para $x\ge0$. ¿Por qué Peano da existencia pero no unicidad?

**Pista.** Una solución puede quedarse en $0$ hasta un instante $c$ y despegar después. Para $y>0$ resuelve $y'=\sqrt y$.

**Solución.** Para $y>0$, $y'=\sqrt y$ da $\sqrt y=(x-c)/2$, es decir $y=(x-c)^2/4$. Para cada $c\ge0$, $y(x)=0$ si $x\le c$ y $(x-c)^2/4$ si $x\ge c$ es solución, y también $y\equiv0$ (el caso $c=\infty$). $f(y)=\sqrt{|y|}$ es continua, así que Peano da existencia; no es lipschitziana en $0$ (la pendiente de $\sqrt{|y|}$ crece sin cota allí), así que la unicidad se pierde.

## Con la IA

### Prompt para la IA: Ponme a prueba con Dini y Arzelà-Ascoli

```
Dame sucesiones de funciones en un intervalo compacto, de a una. Yo diré si el teorema de Dini aplica (monótona, límite continuo, dominio compacto) y, si no aplica, qué hipótesis falla y si la convergencia uniforme se pierde. Luego dame familias de funciones y yo decidiré si son equicontinuas y acotadas, y qué dice Arzelà-Ascoli. Corrige cada respuesta y, si me equivoco, muéstrame con un contraejemplo concreto.
```

### Prompt para la IA: Revisa mi uso de Stone-Weierstrass

```
Te voy a pasar un conjunto de funciones continuas sobre un compacto y mi argumento de que es denso (o de que no lo es). Revisa si es de verdad un álgebra, si contiene las constantes, si separa puntos y, en el caso complejo, si es cerrada por conjugación. Señala la primera condición que no verifiqué, sin darme la respuesta completa.
```

## La idea clave

En $C(K)$ se miden dos cosas. Lo **denso** lo decide el álgebra: un subconjunto cerrado por sumas y productos, con las constantes, que separa puntos, es denso (Stone-Weierstrass; con conjugación en el caso complejo), y de ahí salen Weierstrass y los polinomios trigonométricos. Lo **compacto** lo decide la equicontinuidad: una familia es relativamente compacta si y solo si está acotada y es equicontinua (Arzelà-Ascoli), lo que da existencia en Peano y la compacidad de los operadores integrales. Dini, en el medio, convierte monotonía y compacidad en convergencia uniforme. **En C(K), denso lo decide el álgebra (separar puntos) y compacto lo decide la equicontinuidad.**

## Pruébate

### Pruébate

- **¿Qué tres hipótesis tiene el teorema de Dini?**
  Respuesta: Las $f_n$ y el límite son continuos, la sucesión es monótona y el dominio es compacto. Cada una se necesita: $x^n$, $nx\,e^{-nx}$ y $1/(1+nx)$ en $(0,1]$ la rompen.
- **¿Qué dos condiciones, además de ser álgebra, hacen densa a una subálgebra de $C(K,\mathbb R)$?**
  Respuesta: Contener las constantes y separar puntos.
- **¿Por qué las funciones pares no son densas en $C[-1,1]$?**
  Respuesta: No separan $x$ de $-x$: todas toman el mismo valor en ambos.
- **¿Para qué sirve que $A$ cerrada sea reticulado en la prueba de Stone-Weierstrass?**
  Respuesta: Para formar máximos y mínimos de finitas funciones de $A$ y armar una que quede entre $F-\varepsilon$ y $F+\varepsilon$.
- **¿Qué le falta a la sucesión $\operatorname{sen}(nx)$ para tener una subsucesión uniformemente convergente?**
  Respuesta: Equicontinuidad: está acotada, pero no hay un $\delta$ común para todas sus funciones.
- **¿Qué garantiza Peano y qué no?**
  Respuesta: Existencia de una solución para $f$ continua; no su unicidad, como muestra $y'=3y^{2/3}$ con $y(0)=0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el módulo de continuidad de una función y qué dicen los teoremas de Jackson sobre la rapidez con que los polinomios aproximan a una función de $C[a,b]$?
   Pista: busca «modulus of continuity» y «Jackson's inequality».
2. ¿Qué es el núcleo de Fejér y por qué las medias de Cesàro de la serie de Fourier convergen uniformemente a una continua periódica?
   Pista: busca «Fejér kernel» y «Fejér's theorem».
3. ¿Qué es el teorema de Osgood y qué condición sobre $f$ es más débil que Lipschitz pero basta para la unicidad?
   Pista: busca «Osgood uniqueness theorem».
4. ¿Qué dice el teorema de Kolmogorov-Riesz sobre la compacidad en $L^p$ y en qué se parece a Arzelà-Ascoli?
   Pista: busca «Kolmogorov-Riesz compactness theorem».
5. ¿Qué son los polinomios de Chebyshev y por qué sus nodos evitan el fenómeno de Runge?
   Pista: busca «Chebyshev nodes Runge phenomenon».

## Para saber más

### Para saber más

- [Dini's theorem](https://en.wikipedia.org/wiki/Dini%27s_theorem) · el teorema de Dini y sus variantes, en inglés
- [Stone–Weierstrass theorem](https://en.wikipedia.org/wiki/Stone%E2%80%93Weierstrass_theorem) · las dos versiones, el caso de los reticulados y la historia, en inglés
- [Arzelà–Ascoli theorem](https://en.wikipedia.org/wiki/Arzel%C3%A0%E2%80%93Ascoli_theorem) · enunciado general y aplicaciones, en inglés
- [Peano existence theorem](https://en.wikipedia.org/wiki/Peano_existence_theorem) · el teorema de Peano y la no unicidad, en inglés
- [Equicontinuity](https://en.wikipedia.org/wiki/Equicontinuity) · las variantes de equicontinuidad, en inglés
- [Fejér's theorem](https://en.wikipedia.org/wiki/Fej%C3%A9r%27s_theorem) · la convergencia uniforme de las medias de Cesàro, en inglés
- [Chebfun](https://www.chebfun.org/) · aproximación de funciones con polinomios de Chebyshev, en inglés
- [numpy.polynomial.chebyshev](https://numpy.org/doc/stable/reference/routines.polynomials.chebyshev.html) · series de Chebyshev en NumPy, para aproximar funciones continuas, en inglés
- [Mathlib: Stone-Weierstrass](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Topology/ContinuousMap/StoneWeierstrass.html) · el teorema formalizado en Lean, en inglés

---

# El teorema de Hahn-Banach

*En un espacio de dimensión infinita no hay a priori ninguna funcional lineal continua no nula: podría ser que el dual fuera trivial y todo el curso quedara sin herramientas. Hahn-Banach lo impide. Una funcional definida en un subespacio, y acotada por una seminorma, se extiende a todo el espacio sin romper la cota; y en un normado, sin aumentar la norma. Este capítulo lo demuestra con el lema de Zorn, deduce que el dual separa puntos y que la norma de un vector es un máximo sobre funcionales, lo lleva a la geometría (separar un convexo abierto de un punto con un hiperplano) y lo usa para construir un objeto que no se puede escribir con una fórmula: un límite de Banach en ℓ∞.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta aquí el dual $X^*$ de un normado, que se definió en el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) como los operadores acotados $X\to\mathbb K$, ha sido solo una definición. Nada garantiza que contenga algo más que el cero: construir una funcional lineal continua sobre un espacio de funciones o de sucesiones no es evidente, porque la continuidad se pierde fácilmente en dimensión infinita. Este capítulo da la herramienta que lo resuelve. Se escribe $f(x)$ o $\langle x,f\rangle$ para la acción de $f\in X^*$ sobre $x\in X$.

## El problema: extender una funcional lineal desde un subespacio

> **Imagínalo así.** Conoces la altura de un camino recto que cruza una ladera, y quieres construir un plano inclinado sobre toda la ladera que pase por esa altura y que nunca suba por encima de un techo dado. Si el techo es muy bajo, sería imposible; si el camino ya cumple el techo, resulta que siempre se puede, y hasta queda margen para elegir. Hahn-Banach dice que ese margen nunca desaparece: el techo se respeta en el camino si y solo si se respeta en todo el terreno.

Sea $X$ un espacio vectorial real y $M\subseteq X$ un subespacio con una funcional lineal $g:M\to\mathbb R$. Sin ninguna condición, extender $g$ a todo $X$ es fácil: se completa una base de $M$ hasta una base de $X$ (una **base de Hamel**, *Hamel basis*: una base algebraica, donde cada vector es combinación de finitos elementos, que existe por el **lema de Zorn**, *Zorn's lemma*: si toda cadena tiene una cota superior, hay un elemento maximal, [Lógica y conjuntos, cap. 12](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)) y se le da a $g$ un valor arbitrario en cada vector nuevo. El problema es que esa extensión puede ser terrible: discontinua, o con una norma enorme. Lo que se quiere es extender **controlando** el tamaño.

El control se expresa con un funcional que mide tamaños sin ser todavía una norma.

**Definición 4.1** (funcional sublineal y seminorma). Una **funcional sublineal** (*sublinear functional*) en un espacio real $X$ es una $p:X\to\mathbb R$ con $p(x+y)\le p(x)+p(y)$ y $p(\lambda x)=\lambda p(x)$ para $\lambda\ge0$. Una **seminorma** (*seminorm*) cumple además $p(\lambda x)=|\lambda|p(x)$ para todo escalar $\lambda$ (real o complejo); es una norma si solo se anula en $0$.

Toda norma es una seminorma, y toda seminorma es sublineal. Pero la sublineal puede ser asimétrica: $p(x)=\|x\|_2+\tfrac12x_2$ en $\mathbb R^3$ cumple $p(e_2)=\tfrac32$ y $p(-e_2)=\tfrac12$. Esa libertad será útil para la geometría.

**Observación 4.2** (La galería: ℓᵖₙ (cap. 1)). $\mathbb R^n$ con la norma $\|\cdot\|_p$, $1\le p\le\infty$, entró en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html). En este capítulo se usa en $\mathbb R^2$ y $\mathbb R^3$ como terreno de pruebas: las bolas de $\ell^1$, $\ell^2$ y $\ell^\infty$ son un rombo, un disco y un cuadrado.

El ejemplo más pequeño muestra qué hay que decidir. Sea $X=\mathbb R^2$, $M=\{(t,0)\}$ y $g(t,0)=t$, con $\|g\|=1$. Toda extensión lineal es $f(x)=x_1+\beta x_2$ para algún $\beta\in\mathbb R$, uno por cada valor que se le dé a $f(e_2)$. Cuántas de ellas tienen norma $1$ depende de la norma de $X$.

**Ejemplo 4.3** (extensiones de norma 1 en R² con ℓ¹, ℓ² y ℓ∞). Con $\|x\|_1=|x_1|+|x_2|$:

$$
|x_1+\beta x_2|\le\max(1,|\beta|)\,\|x\|_1,
$$

con igualdad en $e_1$ o en $e_2$; luego $\|f\|=\max(1,|\beta|)$, y tiene norma $1$ para todo $\beta\in[-1,1]$: **infinitas** extensiones. Con $\|x\|_2$, la desigualdad de Cauchy-Schwarz da $\|f\|=\sqrt{1+\beta^2}$, que vale $1$ solo si $\beta=0$. Con $\|x\|_\infty$:

$$
|x_1+\beta x_2|\le(1+|\beta|)\,\|x\|_\infty,
$$

con igualdad en $(1,\operatorname{sgn}\beta)$, y $\|f\|=1+|\beta|$: de nuevo solo $\beta=0$. Siempre hay al menos una extensión de norma $1$, que es lo que afirma el teorema; cuántas hay lo decide la forma de la bola.

> **Laboratorio interactivo: Extiende una funcional de una recta a todo el plano manteniendo la norma: mira el abanico de extensiones posibles con cada norma**
>
> Elige la norma de $\mathbb R^2$ y gira la recta $M=\operatorname{span}(u)$, con $\|u\|=1$ y $g(tu)=t$. El panel de la derecha es el plano de las funcionales $f=(a,b)$: las extensiones son las que cumplen $f(u)=1$, una recta, y tienen norma $\le1$ (la **norma dual**, *dual norm*: la norma de $f$ como funcional) si caen dentro de la **bola dual** (*dual ball*: las funcionales de norma a lo más $1$). El trozo verde es el abanico de todas las extensiones de norma $1$. Con $\ell^1$ y $M$ sobre un eje el abanico es un segmento; con $\ell^2$ es un punto, siempre; con $\ell^\infty$ vuelve a ser un segmento solo cuando $M$ es la diagonal. Elige una extensión sobre el abanico y mira en el panel de la izquierda cómo su recta $\{f=1\}$ toca la bola exactamente en $u$.
>
> Arrastra sobre el panel de la izquierda para girar la recta M (también con el dedo), o sobre el de la derecha para elegir una extensión. Los deslizadores hacen lo mismo. La funcional de partida es g(tu) = t en M, con ‖u‖ = 1, así que ‖g‖ = 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-lab-1

*Diagrama: **El problema de la extensión.** A la izquierda, $X$ con su subespacio $M$ y la funcional $g$ con $g\le p$. La flecha discontinua pregunta si hay una $f$ definida en todo $X$ con $f|_M=g$ y $f\le p$. Abajo, los tres casos: sin cota siempre se puede (con una base de Hamel); con $g\le p$ y $p$ sublineal es el teorema de este capítulo; con $p=\|g\|\,\|\cdot\|$ la extensión conserva la norma.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-diagrama-1))

*Diagrama: **El abanico de extensiones en tres normas.** Tres paneles del plano de las funcionales $(a,b)$, con su bola dual: el cuadrado (dual de $\ell^1$), el círculo (dual de $\ell^2$) y el rombo (dual de $\ell^\infty$). En cada uno, la recta $a=1$ de las funcionales con $f(e_1)=1$. Toca al cuadrado a lo largo de un lado (infinitas extensiones de norma 1) y al círculo y al rombo en un solo punto (una extensión).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-diagrama-6))

## La forma analítica real, con la demostración por el lema de Zorn

El teorema se demuestra en dos pasos: extender a un solo vector nuevo, y repetir hasta agotar el espacio. El segundo paso repite infinitas veces, y para eso hace falta el lema de Zorn.

**Lema 4.4** (un paso de una dimensión). Sea $X$ un espacio real, $p$ sublineal, $M\subseteq X$ un subespacio, $g:M\to\mathbb R$ lineal con $g\le p$ en $M$, y $x_0\in X\setminus M$. Existe un intervalo $[a,b]$ no vacío, con

$$
a=\sup_{v\in M}\bigl[g(v)-p(v-x_0)\bigr],\qquad b=\inf_{u\in M}\bigl[p(u+x_0)-g(u)\bigr],\tag{4.1}
$$

tal que, para cada $\alpha\in[a,b]$, la función $f(m+tx_0)=g(m)+t\alpha$ es lineal en $M\oplus\mathbb Rx_0$, extiende a $g$ y cumple $f\le p$.

La idea: la única libertad de $f$ es el valor $\alpha=f(x_0)$, y la condición $f\le p$ es una desigualdad en $\alpha$ para cada vector nuevo. Hay que ver que todas las desigualdades caben a la vez.

**Demostración · [Lema 4.4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-paso).** Como $x_0\notin M$, cada vector de $M\oplus\mathbb Rx_0$ se escribe de una sola forma como $m+tx_0$, y $f$ está bien definida y es lineal. Falta $g(m)+t\alpha\le p(m+tx_0)$ para todo $m\in M$ y $t\in\mathbb R$.

Si $t=0$ es la hipótesis $g\le p$. Si $t>0$, dividir por $t$ (y poner $u=m/t$) la vuelve $\alpha\le p(u+x_0)-g(u)$, para todo $u\in M$. Si $t=-s<0$, dividir por $s$ (y poner $v=m/s$) la vuelve $g(v)-\alpha\le p(v-x_0)$, es decir, $\alpha\ge g(v)-p(v-x_0)$ para todo $v\in M$. Así $f\le p$ equivale a $a\le\alpha\le b$, con $a$ y $b$ de la [(4.1)](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#eq:af04-ab).

Falta ver $a\le b$. Para $u,v\in M$, la linealidad de $g$, la hipótesis y la subaditividad dan

$$
g(u)+g(v)=g(u+v)\le p(u+v)=p\bigl((u+x_0)+(v-x_0)\bigr)\le p(u+x_0)+p(v-x_0),\tag{4.2}
$$

es decir, $g(v)-p(v-x_0)\le p(u+x_0)-g(u)$. Toda cota inferior es menor que toda cota superior, así que el supremo $a$ no supera al ínfimo $b$ (y ambos son finitos, porque los conjuntos no son vacíos). $\blacksquare$

∎

*Diagrama: **La demostración del paso de una dimensión.** Un diagrama de flujo: de $g\le p$ en $M$ y $x_0\notin M$ se llega a dos familias de condiciones sobre $\alpha$ (cotas superiores para $t>0$, inferiores para $t<0$), la desigualdad clave [(4.2)](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#eq:af04-clave) las compara, y el intervalo $[a,b]$ resulta no vacío.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-diagrama-3))

*Diagrama: **Las dos cotas, dibujadas.** Con $p=1{,}5\,\|\cdot\|_2$ en $\mathbb R^2$, $M=\operatorname{span}(e_1)$ y $g(te_1)=t$: la curva convexa (*convex*: se curva hacia arriba; en naranja) es $p(te_1+e_2)-t$, la cóncava (verde) es $t-p(te_1-e_2)$. Una queda siempre por encima de la otra; la banda sombreada, entre el mínimo de la primera ($\sqrt{c^2-1}\approx1{,}118$) y el máximo de la segunda ($-1{,}118$), es el conjunto de valores permitidos para $f(e_2)$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-diagrama-4))

El laboratorio siguiente hace el paso del lema dos veces seguidas, de una recta a un plano y de un plano a $\mathbb R^3$, y deja elegir la seminorma.

> **Laboratorio interactivo: La extensión dimensión por dimensión: extiende una funcional de una recta a R³ con una seminorma que eliges y mira, en cada paso, el intervalo de valores permitidos que nunca queda vacío**
>
> Elige $p$ (una norma o una sublineal asimétrica), su escala $c$ y la pendiente de $g$ en la recta $\operatorname{span}(e_1)$. La gráfica de arriba muestra las dos cotas del lema en el paso $\operatorname{span}(e_1)\to\operatorname{span}(e_1,e_2)$; las rectas de abajo muestran el intervalo permitido para $\alpha=f(e_2)$ y, una vez elegido $\alpha$, el intervalo para $\beta=f(e_3)$ en el paso al espacio completo. Mueve $\alpha$ y $\beta$ dentro de sus intervalos: la función $f$ resultante cumple $f\le p$ en 4000 puntos al azar. Con $p=c\|\cdot\|_2$ y $c=1$ los intervalos se reducen a un punto; sube $c$ y se abre el margen.
>
> Arrastra los marcadores de las rectas de abajo (también con el dedo) o usa los deslizadores. En cada paso, cualquier valor del intervalo extiende la funcional sin romper f ≤ p.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-lab-2

Con el lema, el teorema sale por el lema de Zorn: si hubiera un subespacio maximal donde se puede extender y no fuera todo $X$, el lema lo ampliaría.

**Teorema 4.5** (Hahn-Banach, forma analítica real). Sea $X$ un espacio vectorial real, $p:X\to\mathbb R$ sublineal, $M\subseteq X$ un subespacio y $g:M\to\mathbb R$ lineal con $g\le p$ en $M$. Existe $f:X\to\mathbb R$ lineal con $f|_M=g$ y $f\le p$ en todo $X$.

**Demostración · [Teorema 4.5](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-real).** Sea $\mathcal P$ el conjunto de pares $(N,h)$ con $N$ subespacio, $M\subseteq N\subseteq X$, $h:N\to\mathbb R$ lineal, $h|_M=g$ y $h\le p$ en $N$. No es vacío: contiene a $(M,g)$. Se ordena por extensión: $(N,h)\preceq(N',h')$ si $N\subseteq N'$ y $h'|_N=h$.

Toda cadena $\{(N_i,h_i)\}$ tiene cota superior. Sea $N=\bigcup_iN_i$. Dos vectores de $N$ están en algún $N_i$ común, porque es una cadena, y por eso $N$ es un subespacio. Se define $h(x)=h_i(x)$ si $x\in N_i$, lo cual no depende de $i$ porque los $h_i$ son compatibles; $h$ es lineal, extiende a $g$ y cumple $h\le p$. Así $(N,h)\in\mathcal P$ es cota de la cadena.

Por el lema de Zorn, $\mathcal P$ tiene un elemento maximal $(N,f)$. Si $N\ne X$, hay $x_0\in X\setminus N$, y el [Lema 4.4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-paso) aplicado a $(N,f)$ produce $f'$ en $N\oplus\mathbb Rx_0$ con $(N,f)\prec(N\oplus\mathbb Rx_0,f')$ estrictamente, lo cual contradice la maximalidad. Por lo tanto $N=X$, y $f$ es la extensión buscada. $\blacksquare$

∎

*Diagrama: **La demostración por Zorn.** Una cadena de pares $(M,g)\preceq(N_1,h_1)\preceq(N_2,h_2)\preceq\cdots$ tiene cota superior (la unión de los $N_i$). Zorn da un par maximal $(N,h)$; si $N\neq X$, el paso de una dimensión da un par mayor, imposible; luego $N=X$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-diagrama-5))

El lema de Zorn es la única parte no constructiva. Para un normado separable y $p=\|g\|\,\|\cdot\|$ se puede evitar con una sucesión de pasos de una dimensión sobre un subconjunto denso numerable y una extensión final por continuidad; en general, sin alguna forma de elección no hay teorema, y ese precio reaparece en la última sección.

## La versión compleja y la versión para normados

Sobre $\mathbb C$ la sublinealidad no basta, porque la condición $f\le p$ no tiene sentido para valores complejos: la cota debe ser sobre el módulo, y la funcional se acopla con la multiplicación por $i$.

**Teorema 4.6** (Hahn-Banach, versión compleja). Sea $X$ un espacio vectorial complejo, $p$ una seminorma en $X$, $M\subseteq X$ un subespacio y $g:M\to\mathbb C$ lineal con $|g|\le p$ en $M$. Existe $f:X\to\mathbb C$ lineal con $f|_M=g$ y $|f|\le p$ en $X$.

La idea: una funcional compleja queda determinada por su parte real, $f(x)=F(x)-iF(ix)$ con $F=\operatorname{Re}f$. Se extiende la parte real con el teorema real y se reconstruye la compleja.

**Demostración · [Teorema 4.6](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-complejo).** Vista como espacio real, $X$ tiene $p$ sublineal, y $\operatorname{Re}g$ es $\mathbb R$-lineal en $M$ con $\operatorname{Re}g\le|g|\le p$. Por el [Teorema 4.5](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-real) hay $F:X\to\mathbb R$ $\mathbb R$-lineal con $F|_M=\operatorname{Re}g$ y $F\le p$. Se define

$$
f(x)=F(x)-iF(ix).\tag{4.3}
$$

*$f$ es $\mathbb C$-lineal.* Es $\mathbb R$-lineal, y $f(ix)=F(ix)-iF(-x)=F(ix)+iF(x)=i\bigl(F(x)-iF(ix)\bigr)=if(x)$.

*Extiende a $g$.* Para $m\in M$, $\operatorname{Im}g(m)=-\operatorname{Re}\bigl(ig(m)\bigr)=-\operatorname{Re}g(im)$, de modo que $g(m)=\operatorname{Re}g(m)-i\operatorname{Re}g(im)=F(m)-iF(im)=f(m)$.

*$|f|\le p$.* Dado $x$, se elige $\theta$ con $e^{i\theta}f(x)=|f(x)|$. Entonces $|f(x)|=f(e^{i\theta}x)$ es real, y es igual a su parte real $F(e^{i\theta}x)\le p(e^{i\theta}x)=p(x)$. $\blacksquare$

∎

Para los espacios normados se toma como cota la propia norma de $g$.

**Teorema 4.7** (Hahn-Banach para normados). Sea $X$ un espacio normado sobre $\mathbb K$, $M\subseteq X$ un subespacio y $g\in M^*$ (una funcional lineal continua en $M$). Existe $f\in X^*$ con $f|_M=g$ y $\|f\|=\|g\|$.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-normado).** La función $p(x)=\|g\|\,\|x\|$ es una seminorma en $X$, y $|g(m)|\le\|g\|\,\|m\|=p(m)$ en $M$. Por el [Teorema 4.5](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-real) (si $\mathbb K=\mathbb R$) o el [Teorema 4.6](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-complejo) (si $\mathbb K=\mathbb C$) hay una extensión lineal $f$ con $|f(x)|\le\|g\|\,\|x\|$; en particular $f$ es continua con $\|f\|\le\|g\|$. Como $f$ extiende a $g$, el supremo que define $\|f\|$ corre sobre un conjunto mayor que el de $\|g\|$, y $\|f\|\ge\|g\|$. $\blacksquare$

∎

**Observación 4.8** (la extensión existe, pero no es única). La unicidad falla ya en $\mathbb R^2$ con $\ell^1$: el [Ejemplo 4.3](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-ej-plano) da infinitas extensiones de norma $1$. Se tiene unicidad, por ejemplo, si el dual de $X$ es estrictamente convexo, es decir, si su bola es **convexa** (*convex*: contiene el segmento entre dos cualesquiera de sus puntos) y su borde no tiene tramos rectos (como en $\ell^2$); es una propiedad de la forma de la bola, no del teorema. Tampoco hace falta que $M$ sea cerrado: una funcional continua en un $M$ no cerrado se extiende a $\overline M$ por continuidad (en $\mathbb K$, completo), y de ahí a $X$ por el teorema.

*Diagrama: **Qué implica qué en este capítulo.** El lema de Zorn y el paso de una dimensión dan Hahn-Banach real. De él salen la versión compleja, la versión para normados y, con el funcional de Minkowski, la forma geométrica. De la versión para normados salen el dual que separa puntos, la norma como máximo de funcionales y los límites de Banach.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-diagrama-2))

## Consecuencias: el dual separa puntos y la norma se calcula con funcionales

La versión para normados convierte funcionales definidas en una recta en funcionales de todo el espacio. Aplicada a la recta que genera un vector, da el primer corolario.

**Corolario 4.9** (funcional que alcanza la norma). Sea $X$ normado y $x_0\in X$, $x_0\neq0$. Existe $f\in X^*$ con $\|f\|=1$ y $f(x_0)=\|x_0\|$.

**Demostración · [Corolario 4.9](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-soporte).** En $M=\mathbb Kx_0$ se define $g(tx_0)=t\|x_0\|$. Como $|g(tx_0)|=\|tx_0\|$, $\|g\|=1$. El [Teorema 4.7](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-normado) da $f\in X^*$ con $\|f\|=1$ que extiende a $g$, y $f(x_0)=g(x_0)=\|x_0\|$. $\blacksquare$

∎

**Corolario 4.10** (el dual separa puntos). Si $x\ne y$ en un normado $X$, existe $f\in X^*$ con $f(x)\ne f(y)$. En particular, $X\ne\{0\}$ implica $X^*\ne\{0\}$.

**Demostración · [Corolario 4.10](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-separa).** Se aplica el [Corolario 4.9](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-soporte) a $x_0=x-y\ne0$: $f(x)-f(y)=f(x-y)=\|x-y\|\ne0$. $\blacksquare$

∎

**Corolario 4.11** (la norma es un máximo sobre funcionales). Para todo $x\in X$ se cumple

$$
\|x\|=\max\{|f(x)|:\ f\in X^*,\ \|f\|\le1\},\tag{4.4}
$$

y el máximo se alcanza.

**Demostración · [Corolario 4.11](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-norma-max).** Para $\|f\|\le1$, $|f(x)|\le\|f\|\,\|x\|\le\|x\|$, así que el supremo no pasa de $\|x\|$. Si $x=0$ no hay nada más que ver; si no, la $f$ del [Corolario 4.9](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-soporte) da $|f(x)|=\|x\|$, y el supremo se alcanza. $\blacksquare$

∎

La [(4.4)](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#eq:af04-norma) es una simetría con la definición de la norma de un operador del [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html): $\|f\|=\sup_{\|x\|\le1}|f(x)|$ calcula la norma de la funcional con vectores, y ahora $\|x\|$ se calcula con funcionales. Dice que la **inyección canónica** (*canonical embedding*) $J:X\to X^{**}$, $(Jx)(f)=f(x)$, conserva la norma (es una **isometría**, *isometry*); es el tema del [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html). En un normado de dimensión finita, la [(4.4)](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#eq:af04-norma) es la fórmula de la norma por medio de su dual: la norma $\ell^1$ es el máximo de $|f(x)|$ sobre la bola de $\ell^\infty$, y viceversa.

**Ejemplo 4.12** (x = (3, −1) con tres normas). En $\mathbb R^2$ con $x=(3,-1)$ (los dos primeros términos del vector de prueba del cap. 1): $\|x\|_1=4$ se alcanza con $f=(1,-1)$, que tiene norma $\ell^\infty$ igual a $1$; $\|x\|_2=\sqrt{10}\approx3{,}162278$ con $f=(3,-1)/\sqrt{10}$, de norma $\ell^2$ igual a $1$; y $\|x\|_\infty=3$ con $f=(1,0)$, de norma $\ell^1$ igual a $1$.

> **Laboratorio interactivo: La norma se calcula con funcionales: elige un vector x de R² y una norma, y mira la funcional de norma 1 con f(x) = ‖x‖ como la recta de soporte (*supporting line*) que toca la bola en x**
>
> Arrastra $x$ (empieza en $(3,-1)$) y cambia la norma. A la izquierda, la bola de radio $\|x\|$ pasa por $x$, y la recta verde $\{f^*=\|x\|\}$ la toca exactamente ahí: es la recta de soporte: toca la bola en ese punto sin cruzarla. A la derecha se grafica $f_\varphi(x)$ para las funcionales de norma dual $1$ que recorre el ángulo $\varphi$: su máximo es $\|x\|$, y se alcanza en $f^*$. El deslizador del ángulo mueve la funcional de prueba $f_\varphi$ (naranja a la izquierda, punto en la curva a la derecha); nunca supera la recta verde. Pon $x$ sobre un eje con $\ell^1$ o en la diagonal con $\ell^\infty$ y la funcional deja de ser única.
>
> Arrastra el punto x en el panel de la izquierda (también con el dedo) o usa los deslizadores. Cada f_φ es una funcional de norma dual 1: (cos φ, sen φ) escalada hasta que ‖f_φ‖_q = 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-lab-3

*Diagrama: **La norma como máximo.** Para $x=(3,-1)$, el valor $f_\varphi(x)$ de la funcional de norma dual $1$ en el ángulo $\varphi$, con las tres normas. Cada curva alcanza su máximo exactamente en $\|x\|$: $4$ con $\ell^1$, $\sqrt{10}\approx3{,}162$ con $\ell^2$ y $3$ con $\ell^\infty$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-diagrama-7))

Un tercer corolario mide la distancia a un subespacio cerrado, y sirve para decidir cuándo un subespacio es denso.

**Corolario 4.13** (funcional que anula un subespacio). Sea $M$ un subespacio cerrado de un normado $X$, $x_0\notin M$ y $d=\operatorname{dist}(x_0,M)>0$. Existe $f\in X^*$ con $f|_M=0$, $\|f\|=1$ y $f(x_0)=d$.

**Demostración · [Corolario 4.13](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-distancia).** En $M\oplus\mathbb Kx_0$ se define $g(m+tx_0)=td$, que se anula en $M$. Para $t\ne0$, $\|m+tx_0\|=|t|\,\|x_0+m/t\|\ge|t|d=|g(m+tx_0)|$, y así $\|g\|\le1$. Si $m_k\in M$ con $\|x_0-m_k\|\to d$, entonces $|g(x_0-m_k)|=d$ da $\|g\|\ge d/\|x_0-m_k\|\to1$; luego $\|g\|=1$. El [Teorema 4.7](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-normado) extiende $g$ a $X$ con la misma norma. $\blacksquare$

∎

**Corolario 4.14** (criterio de densidad). Un subespacio $M$ de un normado $X$ es denso si y solo si la única $f\in X^*$ con $f|_M=0$ es $f=0$.

**Demostración · [Corolario 4.14](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-denso).** Si $M$ es denso y $f|_M=0$, por continuidad $f=0$ en $\overline M=X$. Si $M$ no es denso, $\overline M$ es un subespacio cerrado distinto de $X$; el [Corolario 4.13](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-distancia) aplicado a un $x_0\notin\overline M$ da una $f\ne0$ que se anula en $M$. $\blacksquare$

∎

El criterio es la herramienta habitual para probar densidad sin construir las aproximaciones: en vez de aproximar, se muestra que ninguna funcional las distingue de cero. Se usará en los capítulos 7 y 8.

## La forma geométrica: separar un convexo abierto de un punto con un hiperplano

La versión analítica tiene una cara geométrica. En $\mathbb R^2$, un punto fuera de un disco se separa del disco por una recta; esa recta es el conjunto de nivel de una funcional lineal. En un normado real, una recta se vuelve un hiperplano.

**Definición 4.15** (hiperplano y separación). Un **hiperplano** (*hyperplane*) cerrado en un normado real $X$ es un conjunto $\{f=\alpha\}$ con $f\in X^*$, $f\ne0$, $\alpha\in\mathbb R$. Separa a $A$ y $B$ si $f(a)\le\alpha\le f(b)$ para todo $a\in A$ y $b\in B$; los separa **estrictamente** (*strictly*) si existen $\alpha_1<\alpha_2$ con $f(a)\le\alpha_1$ y $f(b)\ge\alpha_2$.

Si el espacio es complejo se aplica todo a la estructura real de $X$ y se toma la parte real de las funcionales. Para pasar de lo analítico a lo geométrico hace falta una sublineal asociada a un convexo: la que mide cuánto hay que inflarlo para atrapar a un vector.

**Lema 4.16** (el funcional de Minkowski). Sea $C\subseteq X$ abierto, convexo y con $0\in C$. Su **funcional de Minkowski** (*Minkowski functional* o *gauge*) es $p_C(x)=\inf\{t>0:\ x/t\in C\}$. Entonces: (a) hay $r>0$ con $0\le p_C(x)\le\|x\|/r$; (b) $p_C$ es sublineal; (c) $C=\{x:\ p_C(x)<1\}$.

**Demostración · [Lema 4.16](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-minkowski).** (a) Sea $B(0,r)\subseteq C$. Si $t>\|x\|/r$, entonces $\|x/t\|<r$ y $x/t\in C$; por eso $p_C(x)\le\|x\|/r$.

Un dato previo: si $x/t\in C$ y $s>t$, entonces $x/s=\tfrac ts(x/t)+(1-\tfrac ts)0\in C$ por convexidad, de modo que los $t$ admisibles forman una semirrecta.

(b) La homogeneidad $p_C(\lambda x)=\lambda p_C(x)$, $\lambda>0$, sale del cambio $t\mapsto\lambda t$. Para la subaditividad, sean $x,y$ y $\varepsilon>0$, y $a=p_C(x)+\varepsilon$, $b=p_C(y)+\varepsilon$. Por el dato previo, $x/a\in C$ y $y/b\in C$, y por convexidad

$$
\frac{x+y}{a+b}=\frac a{a+b}\cdot\frac xa+\frac b{a+b}\cdot\frac yb\in C,\tag{4.5}
$$

de modo que $p_C(x+y)\le a+b=p_C(x)+p_C(y)+2\varepsilon$.

(c) Si $x\in C$, como $C$ es abierto hay $\delta>0$ con $(1+\delta)x\in C$, es decir $x/\tfrac1{1+\delta}\in C$ y $p_C(x)\le\tfrac1{1+\delta}<1$. Si $p_C(x)<1$, hay $t<1$ con $x/t\in C$, y $x=t(x/t)+(1-t)0\in C$. $\blacksquare$

∎

**Teorema 4.17** (Hahn-Banach, forma geométrica: abierto y punto). Sea $X$ un normado real, $C\subseteq X$ abierto, convexo y no vacío, y $x_0\notin C$. Existe $f\in X^*$ con $f(c)<f(x_0)$ para todo $c\in C$. En particular, el hiperplano $\{f=f(x_0)\}$ pasa por $x_0$ y deja a $C$ en un solo lado.

**Demostración · [Teorema 4.17](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-punto).** Se traslada: con $c_0\in C$, sean $D=C-c_0$ (abierto, convexo, con $0\in D$) y $y_0=x_0-c_0\notin D$. Sea $p=p_D$. Como $y_0\notin D$, el [Lema 4.16](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-minkowski) (c) da $p(y_0)\ge1$.

En $M=\mathbb Ry_0$ se define $g(ty_0)=t$. Si $t>0$, $g(ty_0)=t\le t\,p(y_0)=p(ty_0)$; si $t\le0$, $g(ty_0)=t\le0\le p(ty_0)$. Así $g\le p$ en $M$, y el [Teorema 4.5](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-real) da $f$ lineal con $f(y_0)=1$ y $f\le p$ en $X$.

*$f$ es continua.* Con $r$ de la parte (a), $f(x)\le p(x)\le\|x\|/r$ y $-f(x)=f(-x)\le\|x\|/r$, de modo que $|f(x)|\le\|x\|/r$.

*Separa.* Para $d\in D$, $f(d)\le p(d)<1=f(y_0)$ por (c). Entonces, para $c\in C$, $f(c)-f(c_0)=f(c-c_0)<f(y_0)=f(x_0)-f(c_0)$, que es $f(c)<f(x_0)$. $\blacksquare$

∎

*Diagrama: **La forma geométrica en una figura.** Un convexo abierto $C$ (la elipse) que contiene al origen, un punto $x_0$ fuera, y el funcional de Minkowski $p_C$ (menor que $1$ dentro, $1$ en la frontera, mayor que $1$ fuera). La funcional $f$ del teorema vale $1$ en $x_0$ y $f\le p_C<1$ en $C$: su hiperplano $\{f=1\}$ pasa por $x_0$ y deja a $C$ de un lado. Las dos tangentes desde $x_0$ (a trazos) son los casos extremos: hay infinitos hiperplanos entre ellas.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-diagrama-8))

De un punto se pasa a dos conjuntos con una resta.

**Corolario 4.18** (separación de dos convexos). Sea $A$ un convexo abierto no vacío y $B$ un convexo no vacío, con $A\cap B=\varnothing$. Existen $f\in X^*$, $f\ne0$, y $\alpha\in\mathbb R$ con $f(a)<\alpha\le f(b)$ para todo $a\in A$, $b\in B$.

**Demostración · [Corolario 4.18](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-sep-conjuntos).** $A-B=\bigcup_{b\in B}(A-b)$ es abierto (unión de abiertos) y convexo, y $0\notin A-B$ porque $A\cap B=\varnothing$. El [Teorema 4.17](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-punto) con $x_0=0$ da $f$ con $f(z)<f(0)=0$ para todo $z\in A-B$; en particular $f\ne0$ y $f(a)<f(b)$ para todo $a,b$. Sea $\alpha=\sup_Af\le\inf_Bf$. Como $A$ es abierto y $f\ne0$, $f(A)$ es un intervalo abierto de $\mathbb R$ y su supremo no se alcanza: $f(a)<\alpha$. $\blacksquare$

∎

**Corolario 4.19** (separación estricta). Sea $A$ un convexo cerrado y $K$ un convexo compacto, ambos no vacíos y disjuntos. Existen $f\in X^*$ y $\alpha_1<\alpha_2$ con $f(a)\le\alpha_1$ y $f(k)\ge\alpha_2$ para todo $a\in A$, $k\in K$.

**Demostración · [Corolario 4.19](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-sep-estricta).** La función $x\mapsto\operatorname{dist}(x,A)$ es continua y positiva en el compacto $K$ (porque $A$ es cerrado y $K\cap A=\varnothing$), luego tiene un mínimo $\delta>0$. El conjunto $A_\delta=A+B(0,\delta/2)$ es abierto, convexo y disjunto de $K$. Por el [Corolario 4.18](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-sep-conjuntos), $\sup_{A_\delta}f\le\inf_Kf$ con $f\ne0$. Pero $\sup_{A_\delta}f=\sup_Af+\tfrac\delta2\|f\|$, así que $\sup_Af+\tfrac\delta2\|f\|\le\inf_Kf$. Se toman $\alpha_1=\sup_Af$ y $\alpha_2=\inf_Kf$. $\blacksquare$

∎

> **Laboratorio interactivo: Separación de convexos: arrastra dos convexos del plano y mira el hiperplano que los separa, y cuándo deja de existir al tocarse**
>
> El disco $A$ y la figura $B$ se mueven con el dedo o con los deslizadores. Mientras no se toquen, la recta verde es la mediatriz del segmento más corto entre ellos, y el margen es esa distancia. Al tocarse queda una recta de apoyo sin margen; al solaparse no hay ninguna. Cambia $B$ a la media luna, que no es convexa: puedes meter el disco en su boca sin que se corten, y aun así ninguna recta los separa, porque la envoltura convexa de la media luna cubre al disco. La convexidad es una hipótesis del teorema, no un adorno.
>
> Arrastra el disco A o la figura B (también con el dedo) o usa los deslizadores. Prueba la media luna: métele el disco en la boca.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-lab-4

**Observación 4.20** (La galería: c₀ y c₀₀ (cap. 1)). $c_0$ son las sucesiones que tienden a $0$ y $c_{00}$ las que tienen finitos términos no nulos, ambos con $\|\cdot\|_\infty$; $c_{00}$ no es completo, pero sí denso en $c_0$. Entraron en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html).

**Observación 4.21** (qué hipótesis no se puede quitar). (1) **Cerrado y compacto** para la separación estricta: $A=\{(x,y):\ x>0,\ y\ge1/x\}$ y $B=\{y\le0\}$ son cerrados, convexos, disjuntos y están a distancia $0$; solo la recta $y=0$ los separa, y no estrictamente. (2) **Convexidad**: una media luna y un disco en su boca son disjuntos y no hay recta. (3) **Interior o compacidad**: sea $X=c_0$ con $\|\cdot\|_\infty$, $A=c_{00}$ (convexo y denso) y $x=(1/n)\in c_0\setminus c_{00}$. Una $f\in c_0^*$ con $f(a)\le f(x)$ para todo $a\in c_{00}$ vale $0$ en el subespacio $c_{00}$ (si $f(a)\neq0$, $f(-ta)$ sería arbitrariamente grande), y como es continua y $c_{00}$ es denso, $f=0$: ninguna funcional no nula separa. Sin interior no hay separación en general.

*Diagrama: **Dónde falla cada hipótesis.** Cuatro cuadros: dos convexos disjuntos, uno abierto (se separan); la región sobre la hipérbola frente al semiplano $y\le0$ (cerrados, a distancia $0$, solo separación débil); una media luna con un disco en su boca (no convexa, sin recta); y $c_{00}\subset c_0$ (convexo y denso, ninguna funcional continua separa).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-diagrama-9))

### Práctica (en la terminal): Separar dos nubes de puntos con programación lineal

Vas a encontrar, con `scipy.optimize.linprog` (**programación lineal**, *linear programming*: minimizar una función lineal bajo restricciones lineales), un hiperplano $w\cdot x+b=0$ que separe dos nubes de 30 puntos en $\mathbb R^2$, y a acercar las nubes hasta que deje de haberlo. Busca $w$ y $b$ con $w\cdot a+b\ge1$ en una nube y $w\cdot x+b\le-1$ en la otra, y entre todos los que sirven el de menor $\|w\|_\infty$ (equivale a maximizar la distancia $\ell^1$ entre las dos rectas de margen, $2/\|w\|_\infty$, por la dualidad $\ell^1$-$\ell^\infty$ de este capítulo). Trabaja en la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `separar_nubes.py` y ejecútalo con `python separar_nubes.py`.

```
"""Hahn-Banach en dimensión finita: separar dos nubes de puntos con un hiperplano por programación lineal.

Uso: python separar_nubes.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import linprog

rng = np.random.default_rng(2026)
A = rng.normal(loc=(-2.0, 0.0), scale=0.8, size=(30, 2))
B0 = rng.normal(loc=(2.0, 0.5), scale=0.8, size=(30, 2))

def separar(A, B):
    """Busca w, b con w.a + b >= 1 en A y w.x + b <= -1 en B, y la menor ||w||_inf posible.
    Variables: (w1, w2, b, t); se minimiza t con -t <= w_i <= t."""
    filas = np.vstack([np.column_stack([-A, -np.ones(len(A)), np.zeros(len(A))]),
                       np.column_stack([B, np.ones(len(B)), np.zeros(len(B))]),
                       [[1, 0, 0, -1], [-1, 0, 0, -1], [0, 1, 0, -1], [0, -1, 0, -1]]])
    cotas = np.concatenate([-np.ones(len(A)), -np.ones(len(B)), np.zeros(4)])
    r = linprog(c=[0, 0, 0, 1], A_ub=filas, b_ub=cotas, bounds=[(None, None)] * 3 + [(0, None)])
    return r

fig, ejes = plt.subplots(1, 3, figsize=(11, 3.6), sharex=True, sharey=True)
for ax, desplaza in zip(ejes, (0.0, -0.5, -1.0)):
    B = B0 + np.array([desplaza, 0.0])
    r = separar(A, B)
    ax.scatter(*A.T, color="tab:blue", s=14)
    ax.scatter(*B.T, color="tab:orange", s=14)
    if r.status == 0:
        w1, w2, b, t = r.x
        margen = 2 / t
        print(f"desplazamiento {desplaza:+.1f}: hay hiperplano, w = ({w1:.3f}, {w2:.3f}), b = {b:.3f}, margen en l1 = {margen:.3f}")
        xs = np.array([-6, 6])
        if abs(w2) > 1e-9:
            ax.plot(xs, -(w1 * xs + b) / w2, color="tab:green")
        else:
            ax.axvline(-b / w1, color="tab:green")
        ax.set_title(f"separables (desplazamiento {desplaza:+.1f})", fontsize=9)
    else:
        print(f"desplazamiento {desplaza:+.1f}: el programa es infactible (estado {r.status}): las envolturas se cortan")
        ax.set_title(f"no separables (desplazamiento {desplaza:+.1f})", fontsize=9)
    ax.set_xlim(-6, 6)
    ax.set_ylim(-3, 3.5)
fig.tight_layout()
plt.savefig("separar_nubes.png")
plt.show()
```

2. Cambia los tres desplazamientos de la línea `for ax, desplaza in zip(...)` o la semilla y vuelve a correrlo. En esta máquina, la salida fue:

```
desplazamiento +0.0: hay hiperplano, w = (-3.446, 0.327), b = 0.341, margen en l1 = 0.580
desplazamiento -0.5: hay hiperplano, w = (-24.899, 2.360), b = -3.764, margen en l1 = 0.080
desplazamiento -1.0: el programa es infactible (estado 2): las envolturas se cortan
```

**Qué observar:** con las nubes lejos, el programa lineal tiene solución y la recta verde las separa con un margen de unas $0{,}58$ unidades. Al acercar la nube naranja el margen se encoge (a $0{,}08$) hasta que el programa se vuelve **infactible**: no hay $w$ ni $b$, porque las envolturas convexas de las dos nubes ya se cortan. Es la forma geométrica de Hahn-Banach en dimensión finita: dos convexos disjuntos y compactos se separan, y dos que se cortan, no. El estado `2` de `linprog` significa que el problema es infactible, y el programa no puede dar un «casi separador».

> **En la práctica.** **Dónde vive esta idea hoy.** Una **máquina de vectores de soporte** (*support vector machine*, SVM) lineal busca el hiperplano de margen máximo entre dos clases; es el problema de la práctica con otra norma. `sklearn.svm.SVC(kernel="linear")` lo resuelve, y con **núcleos reproductores** (*reproducing kernels*: una manera de comparar datos que equivale a un producto interno en otro espacio) pasa a un espacio de Hilbert de dimensión infinita donde el mismo teorema separa. La **dualidad de la programación lineal** (*linear programming duality*) y el **lema de Farkas** (*Farkas' lemma*: un sistema de desigualdades lineales no tiene solución exactamente cuando otro, el dual, sí la tiene) son separación de convexos con otra ropa; `scipy.optimize.linprog` los usa por dentro. En el asistente de demostración Lean, la biblioteca mathlib tiene `exists_extension_norm_eq` (el teorema para normados), `exists_dual_vector` (la funcional que alcanza la norma) y `geometric_hahn_banach_open_point` (la forma geométrica con un punto).

## Una aplicación: límites de Banach en ℓ∞

La sucesión $x_n=(-1)^n$ no converge, pero su comportamiento promedio es claro: la mitad de las veces $1$, la mitad $-1$. Quizá se pueda asignar a *toda* sucesión acotada un «límite» que extienda al límite ordinario, sea lineal y no distinga una sucesión de su corrida un lugar. Es un problema de extensión: la funcional «límite» está definida en $c$ y se quiere en $\ell^\infty$.

**Observación 4.22** (La galería: ℓ∞, c, c₀ y el desplazamiento izquierdo (caps. 1 y 2)). $\ell^\infty$ son las sucesiones acotadas, $c$ las convergentes y $c_0$ las que tienden a $0$, con $\|\cdot\|_\infty$: $c_0\subset c\subset\ell^\infty$ (cap. 1). El desplazamiento izquierdo es $T(x_1,x_2,\dots)=(x_2,x_3,\dots)$ (cap. 2); aquí aparece como la operación «correr un lugar».

**Definición 4.23** (límite de Banach). Un **límite de Banach** (*Banach limit*) es una funcional lineal $L:\ell^\infty\to\mathbb R$ (sucesiones reales) con: (i) $L(x)\ge0$ si $x_n\ge0$ para todo $n$; (ii) $L(Tx)=L(x)$ (invariancia por desplazamiento); (iii) $L(1,1,1,\dots)=1$.

**Teorema 4.24** (existencia de límites de Banach). Existe un límite de Banach $L$. Además $L(x)=\lim x_n$ si $x\in c$, y para toda $x\in\ell^\infty$, con el **límite inferior** y el **límite superior** (*limit inferior* y *limit superior*: el menor y el mayor valor al que se acerca una subsucesión),

$$
\liminf_{n\to\infty}x_n\ \le\ L(x)\ \le\ \limsup_{n\to\infty}x_n .\tag{4.6}
$$

La idea: la sublineal $p$ es el mayor promedio de $N$ términos seguidos (en el peor sitio de la sucesión), cuando $N\to\infty$. En una sucesión convergente vale el límite; el promedio no distingue una sucesión de su desplazada; y Hahn-Banach da una extensión de $\lim$ debajo de $p$.

**Demostración · [Teorema 4.24](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-banach-existe).** Para $x\in\ell^\infty$ sea $s_N(x)=\sup_{n\ge0}\frac1N\sum_{k=1}^Nx_{n+k}$, que cumple $|s_N(x)|\le\|x\|_\infty$, y sea $p(x)=\limsup_{N\to\infty}s_N(x)$. Es sublineal: $s_N(x+y)\le s_N(x)+s_N(y)$, y el límite superior de una suma es a lo más la suma de los límites superiores; la homogeneidad positiva es inmediata.

*$p=\lim$ en $c$.* Sea $x\in c$ con límite $\ell$, $\varepsilon>0$ y $K$ con $|x_m-\ell|<\varepsilon$ para $m\ge K$. En un promedio de $N$ términos a lo más $K-1$ de ellos tienen índice menor que $K$, y cada uno difiere de $\ell$ en a lo más $2\|x\|_\infty$; por eso $\bigl|\frac1N\sum_{k=1}^Nx_{n+k}-\ell\bigr|\le\varepsilon+2K\|x\|_\infty/N$ para todo $n$. Se sigue que $s_N(x)\to\ell$ y $p(x)=\ell$.

*Existencia.* La funcional $g=\lim$ es lineal en el subespacio $c$ y $g=p$ en $c$. Por el [Teorema 4.5](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-hb-real) hay $L:\ell^\infty\to\mathbb R$ lineal con $L|_c=\lim$ y $L\le p$.

*Invariancia.* Los promedios de $Tx-x$ se telescopan: $\frac1N\sum_{k=1}^N(x_{n+k+1}-x_{n+k})=\frac{x_{n+N+1}-x_{n+1}}N$, de valor absoluto a lo más $2\|x\|_\infty/N$. Entonces $p(Tx-x)\le0$ y $p(x-Tx)\le0$, de modo que $L(Tx-x)\le0$ y $L(x-Tx)\le0$, y así $L(Tx)=L(x)$.

*Positividad.* Si $x\ge0$, todos los promedios de $-x$ son $\le0$ y $p(-x)\le0$; luego $L(-x)\le0$ y $L(x)\ge0$. Además $L(1,1,\dots)=\lim(1,1,\dots)=1$.

*La [(4.6)](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#eq:af04-banach-cota).* Sea $\ell=\limsup x_n$ y $\varepsilon>0$: hay $K$ con $x_m\le\ell+\varepsilon$ si $m\ge K$, y el mismo cálculo de arriba da $s_N(x)\le\ell+\varepsilon+2K\|x\|_\infty/N$, de modo que $L(x)\le p(x)\le\ell$. Aplicado a $-x$: $L(-x)\le\limsup(-x_n)=-\liminf x_n$, es decir $L(x)\ge\liminf x_n$. $\blacksquare$

∎

**Ejemplo 4.25** (L((−1)ⁿ) = 0 y L(1, 0, 1, 0, …) = 1/2). Sea $x_n=(-1)^n$: $Tx=-x$, y la invariancia da $L(x)=L(Tx)=-L(x)$, es decir $L(x)=0$. Para $y=(1,0,1,0,\dots)=\tfrac12\bigl(\mathbf 1-x'\bigr)$ con $x'_n=(-1)^n$, la linealidad da $L(y)=\tfrac12(1-0)=\tfrac12$. En ninguno de los dos casos hace falta una fórmula para $L$: basta que exista.

> **Laboratorio interactivo: Límites de Banach: escribe una sucesión acotada como (−1)ⁿ y mira los promedios de Cesàro (*Cesàro averages*: el promedio de los primeros $N$ términos) y el intervalo entre el límite inferior y el superior donde debe caer cualquier límite de Banach**
>
> Elige una sucesión o escribe una fórmula en $n$. El panel de arriba muestra los primeros $60$ términos con las rectas de $\liminf$ y $\limsup$ (el intervalo de la desigualdad $\liminf x_n\le L(x)\le\limsup x_n$); el de abajo, los promedios de Cesàro y una **banda** formada por el menor y el mayor de los promedios de $N$ términos seguidos. Sube $N$: para $(-1)^n$ la banda colapsa en $0$ (el valor de $L$ ya determinado por el ejemplo anterior); para $(0,0,1,0,0,1,\dots)$ colapsa en $1/3$; para los bloques de ceros y unos cada vez más largos, nunca se cierra, y ahí distintos límites de Banach dan valores distintos.
>
> Escribe una fórmula acotada en n (usa punto decimal; ^ para potencias; sin, cos, abs, floor, log, exp, sqrt) y pulsa «Usar esta fórmula». Sube N y mira la banda de los promedios deslizantes cerrarse.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-lab-5

Un límite de Banach no es único, y para saber qué valores puede tomar sobre una sucesión dada hay un resultado preciso: el teorema de Lorentz (1948, que aquí se cita sin demostrar) dice que los valores $L(x)$, al variar $L$, llenan exactamente el intervalo

$$
\Bigl[\lim_{N}\inf_n\tfrac1N\sum_{k=1}^Nx_{n+k},\ \lim_{N}\sup_n\tfrac1N\sum_{k=1}^Nx_{n+k}\Bigr]
$$

de los extremos de las bandas de las ventanas. Es lo que muestra el laboratorio: cuando la banda se cierra, hay un solo valor posible.

El límite de Banach no puede ser un objeto concreto. Si fuera $L(x)=\sum a_nx_n$ con $a\in\ell^1$, el vector $e_k\in c_0$ daría $a_k=L(e_k)=\lim e_k=0$ para todo $k$, así que $a=0$ y $L=0$, en contradicción con $L(1,1,\dots)=1$. Por lo tanto $L\in(\ell^\infty)^*$ **no viene de ninguna sucesión de $\ell^1$**: $\ell^1$ con su dualidad natural no agota $(\ell^\infty)^*$, que es lo que el [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html) precisa. Y, además, se sabe que la existencia de límites de Banach no se puede demostrar sin alguna forma del axioma de elección (un hecho de teoría de conjuntos que se cita, no se prueba aquí): el lema de Zorn del teorema no es un adorno.

*Diagrama: **Los límites de Banach.** $c_0\subset c\subset\ell^\infty$ con la funcional $\lim$ definida en $c$; Hahn-Banach, con la sublineal $p=\limsup_N\sup_n$ (promedios de ventanas), extiende $\lim$ a $\ell^\infty$. Abajo, la recta numérica con $\liminf$ y $\limsup$ de $((-1)^n)$ y el único valor posible, $0$, que impone la invariancia.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#04-diagrama-10))

## Ejercicios

**Ejercicio 4.1** ★☆☆. En $\mathbb R^2$ con la norma $\ell^1$, sea $g(t,0)=2t$ en $M=\mathbb R\times\{0\}$. Halla todas las extensiones $f(x)=2x_1+\beta x_2$ con $\|f\|=\|g\|$.

**Pista.** Calcula $\|f\|=\max(|2|,|\beta|)$ como en el [Ejemplo 4.3](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-ej-plano).

**Solución.** $\|g\|=2$ y $\|f\|=\max(2,|\beta|)$. Es igual a $2$ si y solo si $|\beta|\le2$: las extensiones de la misma norma son $f=2x_1+\beta x_2$ con $\beta\in[-2,2]$.

**Ejercicio 4.2** ★☆☆. Calcula $\|x\|_1$, $\|x\|_2$ y $\|x\|_\infty$ de $x=(3,-1)$ usando la [(4.4)](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#eq:af04-norma): da en cada caso una funcional de norma dual $1$ que alcanza la norma.

**Pista.** Para $\ell^p$ en $\mathbb R^2$, prueba $f=(\operatorname{sgn}x_1,\operatorname{sgn}x_2)$ con $\ell^1$ y la coordenada mayor con $\ell^\infty$.

**Solución.** Con $\ell^1$: $f=(1,-1)$, $\|f\|_\infty=1$, $f(x)=4$. Con $\ell^2$: $f=x/\|x\|_2$, $f(x)=\|x\|_2=\sqrt{10}$. Con $\ell^\infty$: $f=(1,0)$, $\|f\|_1=1$, $f(x)=3$.

**Ejercicio 4.3** ★★☆. Con $p(x)=\|x\|_2$ en $\mathbb R^2$, $M=\operatorname{span}(e_1)$ y $g(te_1)=t$, calcula $a$ y $b$ de la [(4.1)](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#eq:af04-ab) y concluye que la extensión es única. Repite con $p(x)=\|x\|_\infty$.

**Pista.** Con $\ell^2$, $a=\sup_t\bigl[t-\sqrt{t^2+1}\bigr]$ y $b=\inf_t\bigl[\sqrt{t^2+1}-t\bigr]$; los dos se acercan a $0$ cuando $t\to+\infty$.

**Solución.** $t-\sqrt{t^2+1}<0$ y tiende a $0$ cuando $t\to+\infty$: $a=0$. $\sqrt{t^2+1}-t>0$ y tiende a $0$: $b=0$. Intervalo $\{0\}$, $f=x_1$. Con $\ell^\infty$: $p(te_1\pm e_2)=\max(|t|,1)$, y $t-\max(|t|,1)\le0$ con $0$ para $t\ge1$, así que $a=0$; igual $b=0$. También única.

**Ejercicio 4.4** ★★☆. Sea $X$ normado y $J:X\to X^{**}$ dada por $(Jx)(f)=f(x)$. Prueba que $Jx$ es una funcional lineal continua sobre $X^*$ y que $\|Jx\|=\|x\|$: la inyección canónica es una isometría. (El [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html), dueño del bidual, retoma este hecho.)

**Pista.** $\|Jx\|=\sup_{\|f\|\le1}|f(x)|$; la desigualdad $\le\|x\|$ es inmediata y la otra es la [(4.4)](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#eq:af04-norma).

**Solución.** $Jx$ es lineal en $f$ y $|(Jx)(f)|=|f(x)|\le\|f\|\,\|x\|$, luego es continua con $\|Jx\|\le\|x\|$. Por la [(4.4)](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#eq:af04-norma), $\sup_{\|f\|\le1}|f(x)|=\|x\|$, es decir, $\|Jx\|\ge\|x\|$. En particular $J$ es inyectiva, y $X$ se ve como un subespacio de su bidual.

**Ejercicio 4.5** ★★☆. Sea $x=(1,1,0,0,1,1,0,0,\dots)$, de período $4$. Calcula $L(x)$ para cualquier límite de Banach.

**Pista.** Suma $x$ y sus cuatro desplazamientos $T^kx$.

**Solución.** $x+Tx+T^2x+T^3x$ vale $2$ en cada lugar: es $2\cdot(1,1,1,\dots)$. Por invariancia, $4L(x)=L(x)+L(Tx)+L(T^2x)+L(T^3x)=2$, y $L(x)=\tfrac12$.

**Ejercicio 4.6** ★★☆. Sea $L$ un límite de Banach. Prueba que $|L(x)|\le\|x\|_\infty$ y que $L$ es continua (de norma $1$).

**Pista.** Usa la [(4.6)](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#eq:af04-banach-cota): $-\|x\|_\infty\le\liminf x_n\le\limsup x_n\le\|x\|_\infty$.

**Solución.** Por la [(4.6)](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#eq:af04-banach-cota), $-\|x\|_\infty\le L(x)\le\|x\|_\infty$, luego $\|L\|\le1$; y $L(1,1,\dots)=1$ con $\|(1,1,\dots)\|_\infty=1$ da $\|L\|=1$.

**Ejercicio 4.7** ★★★. Prueba que un convexo cerrado $A$ de un normado real $X$ es la intersección de todos los semiespacios cerrados $\{f\le\alpha\}$ que lo contienen.

**Pista.** Si $x_0\notin A$, separa $\{x_0\}$ (compacto) de $A$ con el [Corolario 4.19](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-sep-estricta).

**Solución.** Todo semiespacio cerrado que contiene a $A$ lo contiene, así que la intersección contiene a $A$. Si $x_0\notin A$, el [Corolario 4.19](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-sep-estricta) con $K=\{x_0\}$ da $f$ y $\alpha_1<\alpha_2$ con $f\le\alpha_1$ en $A$ y $f(x_0)\ge\alpha_2>\alpha_1$. Entonces $\{f\le\alpha_1\}\supseteq A$ y no contiene a $x_0$: $x_0$ no está en la intersección.

**Ejercicio 4.8** ★★★. Prueba que todo espacio normado separable $X$ es isométricamente isomorfo a un subespacio de $\ell^\infty$.

**Pista.** Toma $(x_n)$ denso y, por el [Corolario 4.9](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html#af04-soporte), $f_n$ con $\|f_n\|=1$ y $f_n(x_n)=\|x_n\|$. Define $\Phi(x)=(f_n(x))_n$.

**Solución.** $\Phi$ es lineal, y $\|\Phi(x)\|_\infty=\sup_n|f_n(x)|\le\|x\|$. Para $\varepsilon>0$ elige $x_n$ con $\|x-x_n\|<\varepsilon$: $|f_n(x)|\ge|f_n(x_n)|-\varepsilon=\|x_n\|-\varepsilon\ge\|x\|-2\varepsilon$. Entonces $\|\Phi(x)\|_\infty=\|x\|$ para todo $x$, y $\Phi$ es una isometría lineal de $X$ en $\ell^\infty$.

## Con la IA

### Prompt para la IA: Ponme a prueba con el paso de una dimensión

```
Elige una norma o una sublineal $p$ en $\mathbb R^2$ o $\mathbb R^3$, una recta $M$ y una funcional $g$ con $g\le p$. Yo calcularé el intervalo $[a,b]$ del lema, y tú comprobarás mi cálculo numéricamente: dime un punto $(m,t)$ donde $f(m+tx_0)=g(m)+t\alpha\le p(m+tx_0)$ falle si me paso del intervalo.
```

### Prompt para la IA: Revisa mi separación

```
Te voy a pasar dos conjuntos convexos de $\mathbb R^2$ y una recta que creo que los separa. Dime si es una separación débil o estricta, qué hipótesis del teorema usé (abierto, cerrado y compacto, convexo) y construye un ejemplo parecido donde alguna hipótesis falle y no exista recta, sin darme la demostración.
```

## La idea clave

En un espacio de dimensión infinita no hay funcionales continuas gratis, y el teorema de Hahn-Banach es lo que las proporciona: una funcional acotada por una sublineal en un subespacio se extiende a todo el espacio sin romper la cota, y en un normado sin aumentar la norma. De ahí sale que el dual separa puntos, que $\|x\|=\max|f(x)|$ sobre la bola del dual, un criterio de densidad por funcionales, la separación de un convexo abierto y un punto con un hiperplano (por el funcional de Minkowski) y los límites de Banach. El precio es el lema de Zorn: la extensión existe, pero no tiene fórmula ni es única. **Siempre hay suficientes funcionales continuas para distinguir puntos y separar convexos.**

## Pruébate

### Pruébate

- **¿Qué pide el teorema de Hahn-Banach real a la funcional $g$ y a $p$?**
  Respuesta: Que $p$ sea sublineal, $g$ lineal en un subespacio y $g\le p$ allí; entonces hay una extensión lineal $f\le p$ en todo el espacio.
- **¿Por qué el intervalo $[a,b]$ del paso de una dimensión no es vacío?**
  Respuesta: Porque $g(u)+g(v)=g(u+v)\le p(u+v)\le p(u+x_0)+p(v-x_0)$, de modo que toda cota inferior es menor que toda cota superior.
- **¿Dónde se usa el lema de Zorn en la demostración?**
  Respuesta: Para pasar de un vector nuevo a todo el espacio: en el conjunto de extensiones parciales, toda cadena tiene cota superior, y el elemento maximal debe ser todo $X$.
- **¿Es única la extensión de norma $1$ de $g(t,0)=t$ a $(\mathbb R^2,\ell^1)$?**
  Respuesta: No: es $x_1+\beta x_2$ con $\beta\in[-1,1]$. Con $\ell^2$ y con $\ell^\infty$ sí es única.
- **¿Qué da el corolario de la funcional que alcanza la norma y qué fórmula implica?**
  Respuesta: Una $f$ de norma $1$ con $f(x_0)=\|x_0\|$, de donde $\|x\|=\max\{|f(x)|:\|f\|\le1\}$.
- **¿Por qué un convexo denso como $c_{00}\subset c_0$ no se puede separar de un punto fuera de él?**
  Respuesta: Una funcional continua acotada por arriba en un subespacio es $0$ en él, y por densidad es $0$ en todo el espacio.
- **¿Cuánto vale un límite de Banach en $(-1)^n$, y por qué?**
  Respuesta: $0$, porque $T x=-x$ y la invariancia da $L(x)=-L(x)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un ultrafiltro y cómo se usa para definir un límite de una sucesión acotada que extiende al límite ordinario?
   Pista: busca «ultrafilter limit bounded sequence».
2. ¿Qué dice el teorema de Bishop-Phelps sobre las funcionales que alcanzan su norma, y en qué completa al corolario de la funcional que alcanza la norma de un vector?
   Pista: busca «Bishop-Phelps theorem norm attaining functionals».
3. ¿Cómo se deduce el lema de Farkas de la separación estricta de un punto y un cono convexo cerrado, y por qué hay que probar antes que el cono generado por finitos vectores es cerrado?
   Pista: busca «Farkas lemma proof separation finitely generated cone closed».
4. ¿Qué es un espacio de Hilbert con núcleo reproductor y qué papel juega en una SVM no lineal?
   Pista: busca «reproducing kernel Hilbert space SVM kernel trick».
5. ¿Qué es un punto extremo de un convexo y qué afirma el teorema de Krein-Milman?
   Pista: busca «Krein-Milman theorem extreme points».

## Para saber más

### Para saber más

- [Hahn–Banach theorem](https://en.wikipedia.org/wiki/Hahn%E2%80%93Banach_theorem) · el teorema, sus versiones y su historia, en inglés
- [Hyperplane separation theorem](https://en.wikipedia.org/wiki/Hyperplane_separation_theorem) · separación de convexos y sus hipótesis, en inglés
- [Minkowski functional](https://en.wikipedia.org/wiki/Minkowski_functional) · el funcional de Minkowski de un convexo, en inglés
- [Banach limit](https://en.wikipedia.org/wiki/Banach_limit) · los límites de Banach y el teorema de Lorentz, en inglés
- [Supporting hyperplane](https://en.wikipedia.org/wiki/Supporting_hyperplane) · el hiperplano de soporte de un convexo, en inglés
- [Zorn's lemma](https://en.wikipedia.org/wiki/Zorn%27s_lemma) · el lema de Zorn y su relación con la elección, en inglés
- [scipy.optimize.linprog](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linprog.html) · el programa lineal que usa la práctica, en inglés
- [Máquinas de vectores de soporte en scikit-learn](https://scikit-learn.org/stable/modules/svm.html) · el hiperplano de margen máximo en la práctica, en inglés
- [Hahn-Banach en mathlib](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/Normed/Module/HahnBanach.html) · exists_extension_norm_eq y exists_dual_vector en Lean, en inglés
- [Stefan Banach en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Banach/) · el matemático que da nombre a los espacios y al teorema, en inglés

---

# El teorema de Baire y el principio de acotación uniforme

*En la recta cabe una infinidad numerable de puntos, pero ninguna colección numerable de puntos llena la recta. El teorema de Baire dice lo mismo en cualquier espacio completo: no se puede recubrir con una cantidad numerable de conjuntos flacos. Con esa sola idea se demuestran dos cosas que parecen no tener relación: que casi toda función continua no es derivable en ningún punto, y que un conjunto de operadores acotado punto a punto lo está en norma. De la segunda sale una función continua cuya serie de Fourier diverge.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hasta aquí la completitud sirvió para que las series absolutamente convergentes converjan ([cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html)) y para que $L(X,Y)$ sea de Banach ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)). Este capítulo le saca más: de ella sale un argumento de «tamaño» que reaparece en los otros dos grandes teoremas ([cap. 6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html)). El argumento se llama **categoría de Baire** (*Baire category*), y la pregunta que responde es qué conjuntos son «pequeños» aunque sean infinitos, e incluso densos.

## Conjuntos densos en ninguna parte y de primera categoría

> **Imagínalo así.** Piensa en pintar una pared con un pincel finísimo. Un punto, una raya o cien rayas no la cubren: siempre queda un trozo de pared, tan grande como quieras, sin una sola mancha. Si el pincel pudiera dar infinitos trazos, uno por cada número natural, ¿cubriría la pared? El teorema de Baire dice que no, siempre que la pared sea un espacio «completo» y cada trazo sea de los que no llenan ningún trocito.

**Definición 5.1** (denso en ninguna parte). Un subconjunto $A$ de un espacio métrico $X$ es **denso en ninguna parte** (*nowhere dense*) si su clausura no contiene ningún abierto no vacío: $\operatorname{int}\overline A=\varnothing$.

Un conjunto cerrado $F$ es denso en ninguna parte si y solo si no contiene ninguna bola, es decir, si su complemento es **abierto y denso**: toda bola, por chica que sea, se sale de $F$. La recta $\{y=0\}$ en $\mathbb R^2$ y el conjunto $\mathbb Z\subset\mathbb R$ son ejemplos. En cambio $\mathbb Q$ no lo es: es denso, así que su clausura es toda la recta.

**Definición 5.2** (primera y segunda categoría). Un conjunto es de **primera categoría** o **flaco** (*meager, of the first category*) si es unión numerable de conjuntos densos en ninguna parte. Si no lo es, es de **segunda categoría**. El complemento de un conjunto flaco se llama **residual** (*residual, comeager*): los puntos «típicos» del espacio.

La idea es una escala de tamaños topológicos. Que un conjunto sea numerable lo hace flaco en $\mathbb R$: $\mathbb Q=\bigcup_q\{q\}$, unión numerable de puntos, y cada punto es denso en ninguna parte. Así que $\mathbb Q$ es flaco aunque sea denso: la categoría mide otra cosa que la densidad.

*Diagrama: **La escala de tamaños.** Un mapa con cuatro cajas: «denso en ninguna parte» (la clausura no tiene interior), «de primera categoría o flaco» (unión numerable de los anteriores), «de segunda categoría» (no es flaco) y «residual» (el complemento de un flaco). Flechas «⇒» de la primera a la segunda; «complemento» entre flaco y residual. Con ejemplos en cada caja: $\mathbb Z$ y el conjunto de Cantor, $\mathbb Q$ y $c_{00}$, $\mathbb R$ y todo Banach, los irracionales.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-diagrama-1))

**Proposición 5.3** (lo que se hereda y lo que se junta). (a) Un subconjunto de un conjunto denso en ninguna parte lo es. (b) La unión de dos conjuntos densos en ninguna parte lo es. (c) Un subconjunto de un conjunto flaco es flaco, y una unión numerable de conjuntos flacos es flaca. (d) Un cerrado $F$ es denso en ninguna parte si y solo si $X\setminus F$ es denso.

**Demostración · [Proposición 5.3](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-prop-estab).** (a) Si $A\subseteq B$, entonces $\overline A\subseteq\overline B$ y el interior de la primera está en el de la segunda. (b) Supón que un abierto no vacío $U$ cumple $U\subseteq\overline A\cup\overline B$. Como $\operatorname{int}\overline B=\varnothing$, $U\not\subseteq\overline B$, y $U\setminus\overline B$ es un abierto no vacío contenido en $\overline A$: contradicción. (c) El subconjunto de una unión numerable $\bigcup A_n$ es la unión de sus intersecciones con cada $A_n$, densas en ninguna parte por (a); y una unión numerable de uniones numerables es numerable. (d) $X\setminus F$ es denso si y solo si todo abierto no vacío lo corta, es decir, si ningún abierto no vacío cabe en $F$. $\blacksquare$

∎

*Diagrama: **Cuatro conjuntos, cuatro tamaños.** Cuatro paneles. (1) En la recta, un conjunto de Cantor en el nivel 4 con 16 trocitos: cerrado y sin interior. (2) Los racionales, como una nube de puntos densa en un segmento: flaco pero denso. (3) Un intervalo: tiene interior. (4) En el cuadrado, unas pocas rectas verticales y horizontales: cerrado y denso en ninguna parte.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-diagrama-2))

Los subespacios dan los ejemplos que importan en este curso.

**Proposición 5.4** (un subespacio propio no tiene interior). Si $M$ es un subespacio vectorial propio de un normado $X$, entonces $\operatorname{int}M=\varnothing$. Si además $M$ es cerrado (por ejemplo, si tiene dimensión finita, por el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)), es denso en ninguna parte.

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-prop-subesp).** Si $M$ contuviera una bola $B(x,r)$, contendría $B(0,r)=B(x,r)-x$, porque $M$ es un subespacio. Todo $y\in X$ cumple $\tfrac{r}{2\|y\|+1}\,y\in B(0,r)\subseteq M$, y al multiplicar por un escalar queda $y\in M$: $M=X$. El caso cerrado es la [Proposición 5.3](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-prop-estab), parte (d), con la clausura igual al propio $M$. $\blacksquare$

∎

**Observación 5.5** (La galería). Las dos piezas no completas del curso entraron en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html): $c_{00}$ (sucesiones con finitos términos no nulos, con $\|\cdot\|_\infty$) y $\mathcal P[0,1]$ (polinomios con la norma del supremo). Ambas son flacas dentro de sí mismas: $c_{00}=\bigcup_NF_N$ con $F_N=\{x:\ x_k=0\text{ para }k>N\}$, y $\mathcal P[0,1]=\bigcup_n\mathcal P_n$ con $\mathcal P_n$ los de grado $\le n$. Cada $F_N$ y cada $\mathcal P_n$ es un subespacio cerrado y propio de dimensión finita: denso en ninguna parte. Un espacio que es flaco en sí mismo no puede ser completo, como se verá en la sección siguiente.

## El teorema de categoría de Baire, demostrado con bolas anidadas

**Teorema 5.6** (categoría de Baire). Sea $X$ un espacio métrico completo y $(U_n)_{n\ge1}$ una sucesión de abiertos densos. Entonces $\bigcap_nU_n$ es denso en $X$. En particular, si $X\neq\varnothing$, la intersección no es vacía.

La idea: se construye una cadena de bolas cerradas $\overline B_1\supset\overline B_2\supset\cdots$ con radios que tienden a $0$, de modo que la $n$-ésima esquiva el cerrado $X\setminus U_n$. Los centros forman una sucesión de Cauchy, la completitud da el límite y ese límite está en todas las bolas, y por tanto en todos los $U_n$.

*Diagrama: **La demostración por bolas anidadas, paso a paso.** Un diagrama de flujo vertical: elegir un abierto $V$ no vacío, escoger $\overline B(x_1,r_1)\subset V\cap U_1$ con $r_1<1$, escoger $\overline B(x_{n+1},r_{n+1})\subset B(x_n,r_n)\cap U_{n+1}$ con $r_{n+1}<1/(n+1)$, ver que $(x_n)$ es de Cauchy, usar la completitud para el límite $x^*$ y concluir que $x^*\in V\cap\bigcap_nU_n$. A un costado, dónde se usa cada hipótesis: abiertos densos en la elección, completitud en el límite.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-diagrama-3))

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-baire).** Sea $V$ un abierto no vacío; hay que hallar un punto de $V\cap\bigcap_nU_n$. Como $U_1$ es denso, $V\cap U_1$ es un abierto no vacío y contiene una bola cerrada $\overline B(x_1,r_1)$ con $0<r_1<1$. Supón elegida $\overline B(x_n,r_n)$. El abierto $B(x_n,r_n)$ es no vacío y $U_{n+1}$ es denso, así que $B(x_n,r_n)\cap U_{n+1}$ es un abierto no vacío, y contiene una bola cerrada $\overline B(x_{n+1},r_{n+1})$ con $0<r_{n+1}<\tfrac1{n+1}$.

Para $m\ge n$ se tiene $x_m\in\overline B(x_m,r_m)\subseteq\overline B(x_n,r_n)$, luego $d(x_n,x_m)\le r_n<\tfrac1n$. Por tanto $(x_n)$ es de Cauchy, y converge a algún $x^*$ por la completitud. Fijado $n$, todos los $x_m$ con $m\ge n$ están en el cerrado $\overline B(x_n,r_n)$, así que $x^*\in\overline B(x_n,r_n)$. Esa bola está en $U_n$ (y la primera, en $V$). Entonces $x^*\in V\cap\bigcap_nU_n$. $\blacksquare$

∎

Pasando a complementos, el teorema dice que una unión numerable de cerrados sin interior no tiene interior. Esa es la forma que se usa en la práctica.

**Corolario 5.7** (forma de uso). Sea $X\neq\varnothing$ un espacio métrico completo. (a) Si $X=\bigcup_nF_n$ con cada $F_n$ cerrado, algún $F_n$ contiene una bola. (b) $X$ es de segunda categoría en sí mismo, y el complemento de un conjunto flaco es denso.

**Demostración · [Corolario 5.7](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-baire-uso).** (a) Si ningún $F_n$ contuviera una bola, los $U_n=X\setminus F_n$ serían abiertos densos por la [Proposición 5.3](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-prop-estab) (d), y $\bigcap_nU_n=X\setminus\bigcup_nF_n=\varnothing$ contradiría el [Teorema 5.6](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-baire). (b) Un conjunto flaco está en una unión $\bigcup_nF_n$ de cerrados densos en ninguna parte (las clausuras); su complemento contiene $\bigcap_n(X\setminus F_n)$, denso por el teorema. Así $X$ no es flaco. $\blacksquare$

∎

Dos consecuencias confirman lo que anunció la galería y dan un resultado nuevo.

**Corolario 5.8** (no completos y bases de Hamel). (a) $c_{00}$ y $\mathcal P[0,1]$, con sus normas, no son completos. (b) Un espacio de Banach de dimensión infinita no tiene una base de Hamel numerable.

**Demostración · [Corolario 5.8](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-hamel).** (a) Cada uno es unión numerable de subespacios cerrados y propios de dimensión finita ([Observación 5.5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-gal-c00)), todos sin interior por la [Proposición 5.4](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-prop-subesp). Si fueran completos, el [Corolario 5.7](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-baire-uso) (a) daría un $F_N$ con interior: absurdo. (b) Si $(e_n)$ fuera una base de Hamel numerable de $X$, $E_N=\operatorname{span}\{e_1,\dots,e_N\}$ sería un subespacio cerrado, de dimensión finita y propio (porque $\dim X=\infty$), y $X=\bigcup_NE_N$ contradiría el mismo corolario. $\blacksquare$

∎

Por eso la base canónica de $\ell^2$ no es una base de Hamel: sus combinaciones finitas son $c_{00}$, y le faltan casi todas las sucesiones de $\ell^2$. La base de Hamel de un Banach de dimensión infinita existe (lema de Zorn, [Lógica y conjuntos](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)) y es no numerable. El [cap. 8](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html) cambia de idea de base para poder usar series.

> **Laboratorio interactivo: Bolas anidadas de Baire: elige una familia de cerrados densos en ninguna parte y la bola inicial, y mira la demostración elegir bolas cada vez más chicas que esquivan a cada cerrado hasta un punto que no está en ninguno**
>
> El cuadrado $[0,1]^2$ es completo. Elige una familia: rectas $x=i/(k+1)$ e $y=j/(k+1)$, circunferencias concéntricas o puntos de una rejilla. El cerrado $F_k$ de la familia es el del paso $k$. Mueve el centro y el radio de la bola inicial $B_0$ y sube el paso $k$: la página busca en la bola anterior el punto más lejos de $F_k$ y de su borde, y dibuja la bola cerrada $\overline B(x_k,r_k)$ con radio la mitad de esa holgura. Las bolas se encogen al menos a la mitad en cada paso y los centros se amontonan. La lectura da $r_k$, la distancia del centro actual a cada $F_j$ y el punto límite estimado $x^*$ con 14 pasos, que queda a distancia positiva de todos los $F_j$.
>
> Arrastra el centro de la bola inicial sobre la figura (también con el dedo) o usa los deslizadores. Cada bola se elige con una cuadrícula de 41 × 41 puntos dentro de la anterior.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-lab-1

*Diagrama: **Las bolas de Baire.** En el plano, una bola grande $B_0$ atravesada por una recta vertical $F_1$. Dentro, una bola cerrada $\overline B_1$ que esquiva $F_1$; una recta horizontal $F_2$ que corta a $\overline B_1$; dentro, otra bola $\overline B_2$ más chica que esquiva $F_2$; una tercera recta $F_3$ y una bola $\overline B_3$ diminuta. Los centros $x_1,x_2,x_3$ marcados, acercándose a un punto $x^*$ que está en todas las bolas y en ningún $F_k$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-diagrama-4))

## Una aplicación: casi toda función continua no es derivable en ningún punto

Weierstrass construyó en 1872 una función continua sin derivada en ningún punto y asombró a sus contemporáneos, que creían que una curva continua tenía tangente casi siempre. Baire da una vista opuesta: esas funciones no son la rareza, son la regla.

**Teorema 5.9** (Banach y Mazurkiewicz, 1931). En $C[0,1]$ con la norma del supremo, el conjunto de funciones $f$ que tienen derivada finita en algún punto (por la derecha en un punto de $[0,1)$, o por la izquierda en un punto de $(0,1]$) es de primera categoría. Por tanto, el conjunto de funciones continuas sin derivada en ningún punto de $[0,1]$ es residual, y en particular denso y no vacío.

La idea: para cada $n$, se separan las funciones que «en algún sitio no crecen más rápido que $n$», que son pocas, porque cerca de cualquier continua hay una función de dientes de sierra empinadísimos. Una función derivable en un punto está en alguno de esos conjuntos. Como $C[0,1]$ es completo, su unión es flaca.

Para $n\ge1$ sea $A_n$ el conjunto de las $f\in C[0,1]$ para las que existe $x\in[0,1-\tfrac1n]$ con

$$
|f(x+h)-f(x)|\le n\,h\qquad\text{para todo }h\in(0,\tfrac1n).\tag{5.1}
$$

**Lema 5.10** ($A_n$ es cerrado y sin interior). Para cada $n$, $A_n$ es cerrado en $C[0,1]$ y su complemento es denso.

**Demostración · [Lema 5.10](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-lema-An).** *Cerrado.* Sean $f_k\in A_n$ con $f_k\to f$ uniformemente, y $x_k\in[0,1-\tfrac1n]$ los puntos de la [(5.1)](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#eq:af05-An). Por Bolzano-Weierstrass hay una subsucesión con $x_k\to x\in[0,1-\tfrac1n]$. Para $h\in(0,\tfrac1n)$ fijo, $f_k(x_k+h)\to f(x+h)$, porque $|f_k(x_k+h)-f(x+h)|\le\|f_k-f\|_\infty+|f(x_k+h)-f(x+h)|\to0$ por la convergencia uniforme y la continuidad de $f$; igual $f_k(x_k)\to f(x)$. Pasando al límite en $|f_k(x_k+h)-f_k(x_k)|\le nh$ queda $|f(x+h)-f(x)|\le nh$. Luego $f\in A_n$.

*Complemento denso.* Sean $f\in C[0,1]$ y $\varepsilon>0$. Por Weierstrass ([Topología, cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html)) hay un polinomio $p$ con $\|f-p\|_\infty<\varepsilon/2$; sea $M=\max|p'|$. Sea $s$ una onda triangular continua, lineal a trozos, con valores en $[0,\varepsilon/2]$ y pendientes $\pm m$, con $m>n+M$. Entonces $g=p+s$ cumple $\|f-g\|_\infty<\varepsilon$. En cada $x\in[0,1)$, $g$ tiene derivada por la derecha con $|g'_+(x)|\ge m-M>n$, así que existe $h\in(0,\tfrac1n)$ con $|g(x+h)-g(x)|>nh$: $g\notin A_n$. $\blacksquare$

∎

**Demostración · [Teorema 5.9](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-nada-derivable).** Si $f$ tiene derivada por la derecha finita $f'_+(x_0)$ en algún $x_0\in[0,1)$, hay $\delta>0$ con $|f(x_0+h)-f(x_0)|\le(|f'_+(x_0)|+1)\,h$ para $0<h<\delta$. Elige un entero $n$ con $n\ge|f'_+(x_0)|+1$, $n\ge 2\|f\|_\infty/\delta$ y $n\ge1/(1-x_0)$. Para $h<\delta$ vale la desigualdad $\le nh$; para $\delta\le h<\tfrac1n$, $|f(x_0+h)-f(x_0)|\le2\|f\|_\infty\le n\delta\le nh$. Luego $f\in A_n$. Así el conjunto del enunciado está en $\bigcup_nA_n$, que por el lema es unión numerable de cerrados sin interior: de primera categoría. Como $C[0,1]$ es completo ([cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html)), el [Corolario 5.7](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-baire-uso) (b) da que el complemento es denso, y no vacío. Queda el otro extremo: la reflexión $(Rf)(x)=f(1-x)$ es una isometría de $C[0,1]$ sobre sí mismo que lleva las derivadas por la izquierda en derivadas por la derecha, así que el conjunto de las $f$ con derivada por la izquierda en algún punto de $(0,1]$ es $R$ del anterior, también flaco. La unión de dos conjuntos flacos es flaca, y su complemento (continuas sin derivada, ni lateral, en ningún punto de $[0,1]$) es residual. $\blacksquare$

∎

*Diagrama: **Por qué el complemento de $A_n$ es denso.** Una curva suave $p$ en azul; sobre ella, la misma curva más una onda triangular de amplitud pequeña, en naranja, con pendientes $\pm m$ mucho mayores que $n$. En un punto $x$, una recta punteada de pendiente $n$ que sale hacia la derecha: la gráfica naranja la cruza enseguida, antes de $x+1/n$. Debajo, la banda $\varepsilon/2$ que mantiene a $g$ cerca de $f$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-diagrama-5))

**Observación 5.11** (La galería). La pieza que entra aquí es la **curva de Weierstrass** $W(x)=\sum_{n\ge0}(\tfrac12)^n\cos(13^n\pi x)$. La serie converge uniformemente por el **criterio M de Weierstrass** (*Weierstrass M-test*; suma de $2^{-n}$), así que $W$ es continua. Weierstrass probó que si $0<a<1$ y $b$ es un entero impar con $ab>1+\tfrac{3\pi}2$, la función $\sum a^n\cos(b^n\pi x)$ no es derivable en ningún punto. Aquí $ab=6{,}5>1+\tfrac{3\pi}2\approx5{,}712$. Hardy demostró en 1916 que basta $ab\ge1$ con $b>1$. El teorema de Baire no la construye, pero dice que no es una rareza.

El teorema de Baire es *no constructivo*: afirma que las funciones sin derivada son residuales sin dar una sola. $W$ es una. Al acercarse a ella, el cociente $|W(x+h)-W(x)|/h$ crece sin cota cuando $h\to0$: en $x=0{,}3$ vale $9{,}78$, $19{,}8$, $172$, $949$ y $7507$ con $h=10^{-1},\dots,10^{-5}$ (cálculo propio con 11 términos de la serie).

> **Laboratorio interactivo: Una función continua sin derivada en ningún punto: acércate con el zoom a la curva de Weierstrass y mira que nunca se alisa**
>
> La curva $W$ de la galería arranca en el intervalo completo $[0,1]$. Mueve el centro $x_0$ y baja el ancho de la ventana, en potencias de 10, hasta $10^{-4}$. En una función derivable, el zoom endereza la curva hasta confundirla con su tangente (elige $\operatorname{sen}(2\pi x)$ y compruébalo). En $W$, cada ampliación muestra la misma clase de dientes. La lectura da el cociente $|W(x_0+h)-W(x_0)|/h$ con $h$ la mitad del ancho: crece sin cota al achicar $h$, y por eso no hay derivada. También se puede arrastrar sobre la gráfica para mover la ventana.
>
> Arrastra sobre la gráfica para mover la ventana, o usa los deslizadores. Se dibujan los términos de la serie que la pantalla puede resolver (cada vez más al acercarte); la lectura usa 11 términos.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-lab-2

## El principio de acotación uniforme

Sea $(T_i)_{i\in I}$ una familia de operadores acotados de $X$ en $Y$, con $I$ un conjunto de índices cualquiera, incluso no numerable. Se dice que la familia está **acotada puntualmente** (*pointwise bounded*) si para cada $x$ el conjunto $\{T_ix:\ i\in I\}$ es acotado, y **uniformemente acotada** (*uniformly bounded*) si $\sup_i\|T_i\|<\infty$. Lo segundo implica lo primero, porque $\|T_ix\|\le\|T_i\|\|x\|$. La vuelta no es trivial: cada $x$ puede tener su propia cota y nada obliga a que esas cotas se sostengan juntas.

**Teorema 5.12** (principio de acotación uniforme). Sean $X$ un espacio de Banach, $Y$ un normado y $(T_i)_{i\in I}\subseteq L(X,Y)$. Si $\sup_{i}\|T_ix\|<\infty$ para cada $x\in X$, entonces $\sup_i\|T_i\|<\infty$.

La idea: se parte $X$ en los cerrados $A_n=\{x:\ \|T_ix\|\le n\ \forall i\}$. Como la familia está acotada punto a punto, esos cerrados recubren $X$. Baire dice que uno de ellos contiene una bola, y en una bola la cota local se vuelve cota de la norma.

*Diagrama: **La demostración de la acotación uniforme.** Cinco pasos en columna: «$A_n=\{x:\ \|T_ix\|\le n\ \forall i\}$ es cerrado (intersección de cerrados $\|T_i\cdot\|^{-1}[0,n]$)», «$X=\bigcup A_n$ por la acotación puntual», «Baire: algún $A_n\supseteq B(x_0,r)$», «para $\|u\|<r$: $\|T_iu\|\le\|T_i(x_0+u)\|+\|T_ix_0\|\le2n$», «$\|T_i\|\le4n/r$ para todo $i$». Al costado: la completitud se usa en el tercer paso; la linealidad, en el cuarto.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-diagrama-6))

**Demostración · [Teorema 5.12](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-acotacion).** Para $n\ge1$ sea $A_n=\bigcap_{i\in I}\{x\in X:\ \|T_ix\|\le n\}$. Cada $x\mapsto\|T_ix\|$ es continua, y una intersección de cerrados es cerrada: $A_n$ es cerrado. Por hipótesis, todo $x$ está en algún $A_n$, y $X=\bigcup_nA_n$. Como $X$ es completo, el [Corolario 5.7](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-baire-uso) (a) da un $A_n$ que contiene una bola $B(x_0,r)$.

Sea $\|u\|<r$. Entonces $x_0+u$ y $x_0$ están en $A_n$, y por la linealidad $\|T_iu\|\le\|T_i(x_0+u)\|+\|T_ix_0\|\le2n$ para todo $i$. Dado $v$ con $\|v\|=1$, $u=\tfrac r2v$ cumple $\|u\|<r$, luego $\|T_iv\|\le\tfrac2r\cdot2n=\tfrac{4n}r$. Entonces $\|T_i\|\le4n/r$ para todo $i$. $\blacksquare$

∎

Se puede decir más: lo que falla cuando la familia no es acotada no es un punto raro, sino casi todos.

**Teorema 5.13** (condensación de singularidades). Es la **condensación de singularidades** (*condensation of singularities*). En las condiciones anteriores, si $\sup_i\|T_i\|=\infty$, el conjunto $R=\{x\in X:\ \sup_i\|T_ix\|=\infty\}$ es residual: su complemento es de primera categoría. En particular $R$ es denso (y no vacío).

**Demostración · [Teorema 5.13](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-condensacion).** Con los $A_n$ de arriba, $X\setminus R=\bigcup_nA_n$. Si algún $A_n$ contuviera una bola $B(x_0,r)$, el cálculo de la demostración anterior daría $\|T_i\|\le4n/r$ para todo $i$, contra $\sup_i\|T_i\|=\infty$. Así cada $A_n$ es cerrado sin interior, y $X\setminus R$ es de primera categoría. El resto es el [Corolario 5.7](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-baire-uso) (b). $\blacksquare$

∎

Una aplicación inmediata justifica una idea que el [cap. 9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html) necesita: basta mirar un conjunto a través de las funcionales para saber si es acotado.

**Corolario 5.14** (débilmente acotado implica acotado). Sea $X$ un normado y $B\subseteq X$ tal que $\sup_{b\in B}|f(b)|<\infty$ para cada $f\in X^*$. Entonces $B$ es acotado en norma.

**Demostración · [Corolario 5.14](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-debil-acotado).** El dual $X^*=L(X,\mathbb K)$ es de Banach ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)). Cada $b\in B$ define $J_b\in L(X^*,\mathbb K)$, $J_b(f)=f(b)$. Por hipótesis, $\sup_b|J_b(f)|<\infty$ para cada $f\in X^*$, y el [Teorema 5.12](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-acotacion) da $\sup_b\|J_b\|<\infty$. Por Hahn-Banach ([cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html)), $\|J_b\|=\|b\|$. Luego $\sup_{b\in B}\|b\|<\infty$. $\blacksquare$

∎

La completitud usada es la de $X^*$, no la de $X$: por eso el resultado vale para cualquier normado. Los conjuntos acotados de un espacio y los débilmente acotados coinciden.

*Diagrama: **La escalera de los grandes teoremas.** Un mapa por pisos. Abajo, «espacio métrico completo» como cimiento. Encima, «teorema de Baire» (este capítulo). De él salen tres flechas: «acotación uniforme» y «Banach-Steinhaus» (este capítulo), y «aplicación abierta ⇒ inversa acotada ⇒ gráfico cerrado» (cap. 6). Aparte, a la izquierda y sin flecha desde Baire, «Hahn-Banach» (lema de Zorn, cap. 4). Notas: «series de Fourier divergentes» cuelga de Banach-Steinhaus y «funciones sin derivada» cuelga de Baire.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-diagrama-7))

## El teorema de Banach-Steinhaus y la convergencia de operadores

La versión más usada del principio habla de sucesiones que convergen. **Convergencia fuerte** (*strong convergence*) de operadores es $T_nx\to Tx$ para cada $x$, sin exigir nada uniforme.

**Teorema 5.15** (Banach-Steinhaus). Sean $X$ de Banach, $Y$ normado y $T_n\in L(X,Y)$ tales que para cada $x$ la sucesión $(T_nx)$ converge. Entonces $\sup_n\|T_n\|<\infty$, el límite $Tx=\lim_nT_nx$ define un operador lineal acotado $T\in L(X,Y)$ y $\|T\|\le\liminf_n\|T_n\|$.

**Demostración · [Teorema 5.15](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-bs).** Una sucesión convergente es acotada, así que $\sup_n\|T_nx\|<\infty$ para cada $x$ y el [Teorema 5.12](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-acotacion) da $M=\sup_n\|T_n\|<\infty$. La linealidad de $T$ sale de la de los $T_n$ al pasar al límite. Para todo $x$, $\|Tx\|=\lim_n\|T_nx\|\le\liminf_n\|T_n\|\,\|x\|$. $\blacksquare$

∎

Dos cosas conviene notar. El límite punto a punto de operadores acotados es acotado, algo que sin completitud no se asegura. Y la convergencia fuerte no es la de $L(X,Y)$ en su norma: los desplazamientos de la galería lo muestran. El izquierdo $T(x_1,x_2,\dots)=(x_2,x_3,\dots)$ cumple $\|T^nx\|_2^2=\sum_{k>n}|x_k|^2\to0$ para cada $x\in\ell^2$ (cola de una serie convergente), así que $T^n\to0$ fuertemente; pero $T^ne_{n+1}=e_1$ y $\|T^n\|=1$, luego $T^n\not\to0$ en norma. Algo parecido ocurre con los proyectores $P_N(x)=(x_1,\dots,x_N,0,\dots)$, que tienden a $I$ fuertemente y con $\|I-P_N\|=1$ siempre.

Para comprobar convergencia fuerte no hace falta mirar todos los vectores.

**Proposición 5.16** (convergencia fuerte en un conjunto denso). Sean $X$ de Banach, $T_n,T\in L(X,Y)$ y $D\subseteq X$ con $\operatorname{span}D$ denso. Entonces $T_nx\to Tx$ para todo $x\in X$ si y solo si (a) $\sup_n\|T_n\|<\infty$ y (b) $T_nd\to Td$ para cada $d\in D$.

**Demostración · [Proposición 5.16](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-conv-densa).** (⇒) La (b) es obvia y la (a) es el [Teorema 5.15](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-bs). (⇐) Por linealidad, $T_nd\to Td$ en $\operatorname{span}D$. Sea $M\ge\sup_n\|T_n\|$ y $M\ge\|T\|$ ($T$ es acotado por hipótesis). Dados $x$ y $\varepsilon>0$, elige $d\in\operatorname{span}D$ con $\|x-d\|<\varepsilon/3M$ y luego $N$ con $\|T_nd-Td\|<\varepsilon/3$ para $n\ge N$. Entonces $\|T_nx-Tx\|\le\|T_n(x-d)\|+\|T_nd-Td\|+\|T(d-x)\|<\varepsilon$. $\blacksquare$

∎

**Ejemplo 5.17** (cuadratura: cuándo converge una regla de integración). Una **regla de cuadratura** (*quadrature rule*) es $Q_nf=\sum_{k}w_{n,k}f(x_{n,k})$, con nodos distintos $x_{n,k}\in[0,1]$ y pesos $w_{n,k}$, que aproxima $\int_0^1f$. Cada $Q_n$ es una funcional en $C[0,1]$ y $\|Q_n\|=\sum_k|w_{n,k}|$: la cota $\le$ es inmediata y se alcanza con una $f$ lineal a trozos con $\|f\|_\infty=1$ y $f(x_{n,k})=\operatorname{sgn}w_{n,k}$. Los polinomios son densos ([Topología, cap. 10](https://aaramirez.github.io/mate-topologia/10-espacios-de-funciones.html)), así que la [Proposición 5.16](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-conv-densa) da el teorema de Pólya: $Q_nf\to\int_0^1f$ para toda continua si y solo si ocurre con los polinomios y $\sup_n\sum_k|w_{n,k}|<\infty$.

Las reglas de Gauss-Legendre tienen pesos positivos y son exactas para polinomios de grado hasta $2n-1$; como la regla integra bien la constante $1$, $\sum_k|w_{n,k}|=\sum_kw_{n,k}=1$ y convergen para toda $f$ continua. Con nodos equiespaciados, en cambio, los pesos de Newton-Cotes cerrados tienen pesos negativos ya con 8 intervalos. En $[0,1]$ la suma $\sum|w|$ vale $1{,}451$ con 8 intervalos, $3{,}065$ con 10, $58{,}46$ con 16, $544{,}2$ con 20 y $211964$ con 30 (cálculo exacto con fracciones). Que esta suma no tiene cota cuando $n\to\infty$ es un resultado clásico, y con él Banach-Steinhaus da una función continua para la que Newton-Cotes no converge.

La completitud es lo que da la fuerza: en un espacio no completo, el mismo enunciado es falso.

> **Laboratorio interactivo: Banach-Steinhaus sin completitud: en las sucesiones finitas con la norma del supremo, mueve n y mira las funcionales fₙ(x) = n·xₙ acotadas en cada punto mientras sus normas crecen como n**
>
> Trabaja en $c_{00}$ de la galería, que no es completo. Las funcionales $f_n(x)=n\,x_n$ cumplen $\|f_n\|=n$, porque $f_n(e_n)=n$. Cambia las primeras entradas de $x$ con los deslizadores, o elige $x^{(M)}=(k^{-1/2})_{k\le M}$, y sube $M$. Para cada $x\in c_{00}$ la gráfica de $|f_n(x)|=n|x_n|$ se apaga a partir del último índice no nulo, así que $\sup_n|f_n(x)|$ es finito, aunque la altura $n$ de la barra de la norma crece sin cota. La lectura compara las dos cantidades; con $x^{(M)}$ el supremo vale $\sqrt M$: finito para cada $M$ y no acotado cuando $M\to\infty$, porque el límite $(k^{-1/2})$ vive en $c_0$ y no en $c_{00}$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-lab-3

Los conjuntos $A_N=\{x\in c_{00}:\ \sup_n|f_n(x)|\le N\}$ son cerrados y recubren $c_{00}$, pero ninguno contiene una bola: el teorema de Baire falla en $c_{00}$ ([Corolario 5.8](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-hamel)), y con él el principio de acotación uniforme.

*Diagrama: **Cómo decidir si una familia de operadores es uniformemente acotada.** Un diagrama de flujo con rombos de decisión. Entrada: una familia $(T_i)$ en $L(X,Y)$. Rombo 1: «¿$X$ es de Banach?». Si no: «no hay teorema; busca un contraejemplo como $n\,x_n$ en $c_{00}$». Si sí, rombo 2: «¿$\sup_i\|T_ix\|<\infty$ para cada $x$?». Si no, la familia no está acotada punto a punto y menos uniformemente. Si sí: «por Banach-Steinhaus $\sup_i\|T_i\|<\infty$». Una rama aparte: «si calculas $\|T_i\|\to\infty$, entonces existe $x$ con $\sup\|T_ix\|=\infty$, y son casi todos».* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-diagrama-8))

## Una aplicación: hay funciones continuas cuya serie de Fourier diverge en un punto (la convergencia de las series de Fourier suaves está en Ecuaciones en derivadas parciales)

Sea $C_{2\pi}$ el espacio de funciones continuas $f:\mathbb R\to\mathbb C$ de período $2\pi$ con $\|f\|_\infty=\max|f|$. Es de Banach: equivale a las $f\in C[-\pi,\pi]$ con $f(-\pi)=f(\pi)$, un subespacio cerrado de un completo ([cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html)). La **serie de Fourier** (*Fourier series*) de $f$ tiene **sumas parciales** (*partial sums*)

$$
S_nf(x)=\sum_{k=-n}^{n}\hat f(k)\,e^{ikx},\qquad \hat f(k)=\frac1{2\pi}\int_{-\pi}^{\pi}f(t)\,e^{-ikt}\,dt .\tag{5.2}
$$

Sustituyendo $\hat f(k)$ y sumando la geometría finita $D_n(t)=\sum_{k=-n}^ne^{ikt}=\dfrac{\operatorname{sen}((n+\frac12)t)}{\operatorname{sen}(t/2)}$ (el **núcleo de Dirichlet**, *Dirichlet kernel*), queda $S_nf(x)=\frac1{2\pi}\int_{-\pi}^{\pi}f(x-t)D_n(t)\,dt$. En $x=0$, y como $D_n$ es par,

$$
\varphi_n(f)=S_nf(0)=\frac1{2\pi}\int_{-\pi}^{\pi}f(t)\,D_n(t)\,dt .\tag{5.3}
$$

> **Laboratorio interactivo: Los núcleos de Dirichlet: sube n y mira cómo crece su norma L¹, la razón de que existan series de Fourier divergentes**
>
> El laboratorio dibuja $D_n$ en $[-\pi,\pi]$ con el área de $|D_n|$ sombreada, y debajo los valores de $L_n$ contra $n$ en escala logarítmica. Sube $n$ con el deslizador logarítmico, de 1 a 1000: $D_n$ se vuelve un pico cada vez más alto en $0$ (vale $2n+1$) con colas que oscilan sin apagarse deprisa, y el área de $|D_n|$ no se queda quieta. La lectura da $L_n=\frac1\pi\int_0^\pi|D_n|$, la cota inferior $\frac4{\pi^2}\ln(n+1)$ de abajo y la diferencia $L_n-\frac4{\pi^2}\ln n$, que se acerca a $1{,}2704$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-lab-4

*Diagrama: **Dos núcleos de Dirichlet.** Dos paneles con $t\in[-\pi,\pi]$: $D_5$ a la izquierda y $D_{20}$ a la derecha, cada uno con su gráfica en azul, la envolvente punteada $\pm1/\operatorname{sen}(t/2)$ en gris y el área de $|D_n|$ sombreada en naranja. El pico central de altura $2n+1$ marcado: $11$ y $41$. Debajo de cada panel el valor $L_n$: $1{,}961$ y $2{,}494$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-diagrama-9))

**Lema 5.18** (la norma de $\varphi_n$ es la constante de Lebesgue). $\varphi_n\in L(C_{2\pi},\mathbb C)$ y $\|\varphi_n\|=L_n:=\dfrac1{2\pi}\displaystyle\int_{-\pi}^{\pi}|D_n(t)|\,dt=\dfrac1\pi\int_0^\pi|D_n(t)|\,dt$, la **constante de Lebesgue** (*Lebesgue constant*).

**Demostración · [Lema 5.18](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-norma-phin).** De [(5.3)](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#eq:af05-phin), $|\varphi_n(f)|\le\|f\|_\infty\cdot\frac1{2\pi}\int|D_n|$: $\varphi_n$ es lineal y acotada con $\|\varphi_n\|\le L_n$. Para la desigualdad contraria, $D_n$ es real y tiene $2n$ ceros en un período, así que $\operatorname{sgn}D_n$ es continua salvo en esos puntos. Dado $\delta>0$, hay una $g$ continua y periódica con $|g|\le1$ que coincide con $\operatorname{sgn}D_n$ salvo en un conjunto de medida menor que $\delta$ (se redondean las esquinas en torno a los ceros). Como $|D_n|\le2n+1$, $\bigl|\int gD_n-\int|D_n|\bigr|\le2(2n+1)\delta$, y $\|\varphi_n\|\ge|\varphi_n(g)|\ge L_n-\frac{(2n+1)\delta}\pi$. Haciendo $\delta\to0$, $\|\varphi_n\|\ge L_n$. $\blacksquare$

∎

**Proposición 5.19** (el orden de crecimiento de $L_n$). Para todo $n\ge1$,

$$
\frac4{\pi^2}\ln(n+1)\ \le\ L_n\ \le\ 1+\ln(2n+1).\tag{5.4}
$$

En particular $L_n\to\infty$.

**Demostración · [Proposición 5.19](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-cota-Ln).** *Cota inferior.* Como $\operatorname{sen}(t/2)\le t/2$ en $[0,\pi]$, $L_n\ge\frac2\pi\int_0^\pi\frac{|\operatorname{sen}((n+\frac12)t)|}{t}\,dt=\frac2\pi\int_0^{(n+\frac12)\pi}\frac{|\operatorname{sen}u|}u\,du$ (con $u=(n+\tfrac12)t$). Esa integral cubre los intervalos $[(k-1)\pi,k\pi]$ para $k=1,\dots,n$, y en cada uno $\frac1u\ge\frac1{k\pi}$ y $\int|\operatorname{sen}u|\,du=2$. Entonces $L_n\ge\frac2\pi\sum_{k=1}^n\frac2{k\pi}=\frac4{\pi^2}\sum_{k=1}^n\frac1k\ge\frac4{\pi^2}\ln(n+1)$, porque $\sum_{k\le n}1/k\ge\int_1^{n+1}dx/x$.

*Cota superior.* En $[0,\pi]$, $\operatorname{sen}(t/2)\ge t/\pi$, y por tanto $|D_n(t)|\le\pi/t$; además $|D_n(t)|\le2n+1$. Partiendo en $t_0=\pi/(2n+1)$: $\int_0^\pi|D_n|\le\int_0^{t_0}(2n+1)\,dt+\int_{t_0}^\pi\frac\pi t\,dt=\pi+\pi\ln(2n+1)$. Dividiendo por $\pi$ queda la cota. $\blacksquare$

∎

Con los valores de la práctica: $L_{10}=2{,}223357$ cae entre $0{,}9718$ y $4{,}0445$, y $L_{1000}=4{,}070164$ entre $2{,}800$ y $8{,}601$. El crecimiento es de verdad logarítmico: $L_n-\frac4{\pi^2}\ln n\to1{,}2704$ (hecho numérico que aquí no se demuestra).

*Diagrama: **La constante de Lebesgue contra $\log_{10}n$.** Ejes: $n$ de $1$ a $1000$ en escala logarítmica, y $L_n$ de $0$ a $9$. Cuatro puntos marcados con su valor, $L_1=1{,}436$, $L_{10}=2{,}223$, $L_{100}=3{,}139$ y $L_{1000}=4{,}070$, sobre una curva que sube casi recta. Una banda sombreada entre la cota inferior $\frac4{\pi^2}\ln(n+1)$ y la superior $1+\ln(2n+1)$, y una recta punteada $\frac4{\pi^2}\ln n+1{,}2704$ que pasa por los puntos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#05-diagrama-10))

**Teorema 5.20** (series de Fourier que divergen). Existe $f\in C_{2\pi}$ cuya sucesión de sumas parciales en el origen no está acotada: $\sup_n|S_nf(0)|=\infty$. Más aún, esas funciones forman un subconjunto residual de $C_{2\pi}$.

**Demostración · [Teorema 5.20](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-fourier-diverge).** Los $\varphi_n=S_n(\cdot)(0)$ son funcionales acotadas en el Banach $C_{2\pi}$, con $\|\varphi_n\|=L_n\ge\frac4{\pi^2}\ln(n+1)\to\infty$ por el [Lema 5.18](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-norma-phin) y la [Proposición 5.19](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-cota-Ln). Así $\sup_n\|\varphi_n\|=\infty$, y la [Teorema 5.13](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-condensacion) da que $\{f:\ \sup_n|\varphi_n(f)|=\infty\}$ es residual. $\blacksquare$

∎

**Corolario 5.21** (divergencia en un conjunto numerable). Dado un conjunto numerable $Q\subseteq\mathbb R$ (por ejemplo, los racionales), existe $f\in C_{2\pi}$ cuya serie de Fourier tiene sumas parciales no acotadas, y por tanto diverge, en cada punto de $Q$.

**Demostración · [Corolario 5.21](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-fourier-numerable).** Para $q\in Q$, la traslación $\tau_qf(x)=f(x+q)$ es una isometría lineal sobre $C_{2\pi}$, un homeomorfismo, y $S_nf(q)=S_n(\tau_qf)(0)$. Entonces $R_q=\{f:\ \sup_n|S_nf(q)|=\infty\}=\tau_q^{-1}(R_0)$ es residual si $R_0$ lo es. Una intersección numerable de residuales es residual (su complemento es unión numerable de flacos), y no vacía por el [Corolario 5.7](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-baire-uso) (b). $\blacksquare$

∎

Du Bois-Reymond dio en 1873 el primer ejemplo explícito; este argumento prescinde de construirlo. La culpa es del núcleo, que oscila y cambia de signo: Fejér mostró en 1904 que los **promedios de Cesàro** (*Cesàro means*) de las sumas parciales, que usan un núcleo positivo de integral 1, convergen uniformemente para toda $f\in C_{2\pi}$. Para funciones suaves, las propias sumas parciales convergen: eso está en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html). Y entre las dos cosas, Kolmogorov dio en 1923 una $f\in L^1$ cuya serie de Fourier diverge en casi todo punto, mientras que Carleson probó en 1966 que para $f\in L^2$ la serie converge en casi todo punto.

### Práctica (en la terminal): Calcula la constante de Lebesgue y mira que no tiene cota

Vas a calcular $L_n=\frac1\pi\int_0^\pi|D_n|$ para $n$ de 1 a 1000 con la regla del punto medio y a graficarla contra $\log_{10}n$ junto con $\frac4{\pi^2}\ln n+1{,}2704$. Trabaja en la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `lebesgue_dirichlet.py` y ejecútalo con `python lebesgue_dirichlet.py`.

```
"""Constante de Lebesgue L_n = (1/pi) * integral de 0 a pi de |D_n(t)| dt, con D_n(t) = sen((n + 1/2) t) / sen(t / 2).

Uso: python lebesgue_dirichlet.py
"""
import numpy as np
import matplotlib.pyplot as plt

def lebesgue(n, puntos_por_oscilacion=4000):
    """Regla del punto medio con muchos puntos por oscilación (el integrando oscila n veces)."""
    m = puntos_por_oscilacion * (n + 1)
    t = (np.arange(m) + 0.5) * np.pi / m          # puntos medios: nunca cae en t = 0
    d = np.sin((n + 0.5) * t) / np.sin(t / 2)
    return np.abs(d).sum() * (np.pi / m) / np.pi

ns = np.unique(np.round(np.logspace(0, 3, 25)).astype(int))
L = np.array([lebesgue(n) for n in ns])

for n in (1, 10, 100, 1000):
    Ln = lebesgue(n)
    print(f"n = {n:4d}   L_n = {Ln:.6f}   L_n - (4/pi^2) ln n = {Ln - 4 / np.pi**2 * np.log(n):.4f}")

fig, ax = plt.subplots(figsize=(6, 3.8))
ax.plot(np.log10(ns), L, "o-", label="L_n calculada")
ax.plot(np.log10(ns), 4 / np.pi**2 * np.log(ns) + 1.2704, "--", label="(4/pi^2) ln n + 1,2704")
ax.set_xlabel("log10 n")
ax.set_ylabel("L_n")
ax.legend()
fig.tight_layout()
plt.savefig("lebesgue_dirichlet.png")
plt.show()
```

2. Cambia `puntos_por_oscilacion` a 50 y mira cuántas cifras se pierden (con 50 salen $L_{1000}=4{,}070295$, distinto en la quinta cifra decimal). Con el valor del programa, en esta máquina, la salida fue:

```
n =    1   L_n = 1.435991   L_n - (4/pi^2) ln n = 1.4360
n =   10   L_n = 2.223357   L_n - (4/pi^2) ln n = 1.2902
n =  100   L_n = 3.138780   L_n - (4/pi^2) ln n = 1.2724
n = 1000   L_n = 4.070164   L_n - (4/pi^2) ln n = 1.2706
```

**Qué observar:** que $L_n$ pasa de $1{,}44$ a $4{,}07$ al multiplicar $n$ por mil y que cada vez que $n$ se multiplica por 10 sube casi lo mismo, $\frac4{\pi^2}\ln10\approx0{,}933$: crece como $\log n$, sin cota. Esa norma de $S_n(\cdot)(0)$ es la que el principio de acotación uniforme convierte en una función continua cuya serie de Fourier diverge en $0$.

> **En la práctica.** **Estabilidad y consistencia: el mismo argumento en el cálculo numérico.** Banach-Steinhaus es la forma abstracta de una regla que usa quien programa métodos numéricos: un método converge solo si es consistente y su familia de operadores es estable, es decir, uniformemente acotada. El teorema de equivalencia de Lax, que gobierna los esquemas de diferencias finitas para ecuaciones en derivadas parciales, dice esto mismo. Las reglas de Gauss-Legendre (`numpy.polynomial.legendre.leggauss`, `scipy.integrate.fixed_quad`) convergen para toda $f$ continua porque sus pesos son positivos y suman 1 en $[0,1]$; las de Newton-Cotes de grado alto no. En procesamiento de señales, las **ventanas** (*window functions*; `scipy.signal.windows.hann`, `hamming`) multiplican la señal para que el núcleo efectivo sea positivo y no oscile, a costa de resolución: es la idea de Fejér, y esa oscilación del núcleo de Dirichlet es el fenómeno de Gibbs que se ve al truncar una serie de Fourier. En Lean, mathlib tiene `banach_steinhaus` (Banach-Steinhaus) y la clase `BaireSpace` con la categoría de Baire.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Decide, justificando, cuáles de estos subconjuntos de $\mathbb R$ son densos en ninguna parte y cuáles de primera categoría: $\mathbb Z$, $\mathbb Q$, el conjunto de Cantor, $[0,1]\cap\mathbb Q$ y $\mathbb R$.

**Pista.** Mira la clausura de cada uno y si contiene un intervalo. Un conjunto numerable es unión numerable de puntos.

**Solución.** $\mathbb Z$ y el conjunto de Cantor son cerrados sin interior: densos en ninguna parte. $\mathbb Q$ y $[0,1]\cap\mathbb Q$ tienen clausura $\mathbb R$ y $[0,1]$, con interior: no son densos en ninguna parte, pero son de primera categoría (numerables). $\mathbb R$ tiene interior y, por el [Corolario 5.7](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-baire-uso) (b), es de segunda categoría.

**Ejercicio 5.2** ★☆☆. Con $a=\tfrac12$, comprueba si el criterio de Weierstrass $ab>1+\tfrac{3\pi}2$ se cumple para $b=11$ y para $b=13$. ¿Qué dice Hardy sobre $b=11$?

**Pista.** Calcula $ab$ y compara con $1+3\pi/2\approx5{,}712$.

**Solución.** Con $b=13$, $ab=6{,}5>5{,}712$: se cumple. Con $b=11$, $ab=5{,}5<5{,}712$: el criterio original no lo cubre. Hardy (1916) demostró que $\sum a^n\cos(b^n\pi x)$ no es derivable en ningún punto si $0<a<1$, $b>1$ y $ab\ge1$, así que $b=11$ también da una función sin derivada en ningún punto.

**Ejercicio 5.3** ★★☆. Demuestra que $\mathbb Q$ no es una intersección numerable de abiertos de $\mathbb R$.

**Pista.** Si $\mathbb Q=\bigcap U_n$, cada $U_n$ es abierto y denso. Quita los racionales uno a uno.

**Solución.** Supón $\mathbb Q=\bigcap_nU_n$ con $U_n$ abiertos; cada uno contiene a $\mathbb Q$, luego es denso. Enumera $\mathbb Q=\{q_1,q_2,\dots\}$ y sea $V_k=\mathbb R\setminus\{q_k\}$, abierto y denso. La familia numerable $\{U_n\}\cup\{V_k\}$ es de abiertos densos, y su intersección es $\mathbb Q\setminus\mathbb Q=\varnothing$. Pero por el [Teorema 5.6](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-baire) debería ser densa en $\mathbb R$. Contradicción.

**Ejercicio 5.4** ★★☆. En $c_{00}$, sea $f_n(x)=n\,x_n$. (a) Demuestra que $\sup_n|f_n(x)|<\infty$ para cada $x\in c_{00}$. (b) Calcula $\|f_n\|$. (c) ¿Qué hipótesis del [Teorema 5.12](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-acotacion) falla y qué consecuencia del [Corolario 5.8](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-hamel) está relacionada?

**Pista.** Para (a), $x$ tiene finitas entradas no nulas. Para (b), evalúa $f_n$ en $e_n$.

**Solución.** (a) Si $x_k=0$ para $k>K$, entonces $\sup_n|f_n(x)|=\max_{n\le K}n|x_n|\le K\|x\|_\infty$. (b) $|f_n(x)|\le n\|x\|_\infty$ y $f_n(e_n)=n$ con $\|e_n\|_\infty=1$: $\|f_n\|=n$. (c) Falla que $c_{00}$ sea de Banach. Es consecuencia de que $c_{00}$ es unión numerable de los subespacios cerrados $F_N$ sin interior, y por eso no es completo.

**Ejercicio 5.5** ★★☆. Sea $P_N(x)=(x_1,\dots,x_N,0,\dots)$ en $\ell^2$ y $x=(1/n)_{n\ge1}$. Calcula $\|x-P_Nx\|_2$ para $N=10,100,1000$ y compara con $1/\sqrt N$. ¿Por qué $P_N\to I$ fuertemente pero $\|I-P_N\|=1$ para todo $N$?

**Pista.** $\|x-P_Nx\|_2^2=\sum_{n>N}1/n^2\approx1/N$. Para la norma del operador, evalúa $I-P_N$ en $e_{N+1}$.

**Solución.** Los valores son $0{,}308490$, $0{,}099751$ y $0{,}031615$, y $1/\sqrt N=0{,}3162$; $0{,}1$; $0{,}0316$: la cola de la serie $\sum1/n^2$ es casi $1/N$. Va a $0$ para cada $x\in\ell^2$, que es la convergencia fuerte, pero $(I-P_N)e_{N+1}=e_{N+1}$ tiene norma $1$ y entonces $\|I-P_N\|=1$: no se acerca a $0$ en la norma de $L(\ell^2)$.

**Ejercicio 5.6** ★★☆. Usa $L_{10}=2{,}223357$ y la [(5.4)](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#eq:af05-cotas) para comprobar la desigualdad con $n=10$. ¿Cuánto vale $\frac4{\pi^2}\ln11$ y cuánto $1+\ln21$?

**Pista.** Calcula $\ln11\approx2{,}3979$ y $\ln21\approx3{,}0445$.

**Solución.** $\frac4{\pi^2}\ln11\approx0{,}4053\cdot2{,}3979\approx0{,}9718$ y $1+\ln21\approx4{,}0445$. Como $0{,}9718\le2{,}223357\le4{,}0445$, la desigualdad se cumple, y el valor real queda mucho más cerca de la cota inferior que de la superior.

**Ejercicio 5.7** ★★★. Sea $x=(x_n)$ una sucesión de escalares tal que $\sum_nx_ny_n$ converge para toda $y\in c_0$. Demuestra que $x\in\ell^1$.

**Pista.** Considera $g_N(y)=\sum_{n\le N}x_ny_n$ en $c_0$ con la norma $\|\cdot\|_\infty$. Calcula $\|g_N\|$ con $y$ de signos $\operatorname{sgn}x_n$ y usa Banach-Steinhaus.

**Solución.** $g_N\in L(c_0,\mathbb K)$ y $c_0$ es de Banach ([cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html)). Para cada $y$, $g_N(y)$ converge, así que el [Teorema 5.15](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-bs) da $M=\sup_N\|g_N\|<\infty$. Tomando $y^{(N)}=(\overline{\operatorname{sgn}x_1},\dots,\overline{\operatorname{sgn}x_N},0,\dots)\in c_0$ con $\|y^{(N)}\|_\infty\le1$, $g_N(y^{(N)})=\sum_{n\le N}|x_n|$. Entonces $\sum_{n\le N}|x_n|\le M$ para todo $N$ y $x\in\ell^1$. Es el primer paso hacia $c_0^*=\ell^1$ del [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html).

**Ejercicio 5.8** ★★★. Demuestra que el conjunto $\mathcal D$ de las funciones de $C[0,1]$ derivables en al menos un punto de $[0,1)$ no contiene ninguna bola, y que sin embargo es denso en $C[0,1]$.

**Pista.** Para lo primero, el [Teorema 5.9](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-nada-derivable). Para lo segundo, los polinomios están en $\mathcal D$ y son densos.

**Solución.** Por el [Teorema 5.9](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-nada-derivable), $\mathcal D$ está contenido en un conjunto flaco, y una bola de $C[0,1]$ no es flaca ([Corolario 5.7](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html#af05-baire-uso) (b), porque la bola cerrada es completa): $\mathcal D$ no contiene ninguna bola. Pero cada polinomio es derivable en todos los puntos y los polinomios son densos (Weierstrass), así que $\mathcal D$ es denso. Es un conjunto denso, sin interior y flaco: «denso» y «grande» no son lo mismo.

## Con la IA

### Prompt para la IA: Ponme a prueba con categorías

```
Dame subconjuntos de $\mathbb R$ o de $\mathbb R^2$ (uniones de rectas, racionales, conjuntos de Cantor, intervalos con puntos quitados). Yo diré si cada uno es denso en ninguna parte, de primera categoría o de segunda, con la definición. Corrige cada paso y, si me equivoco, dame un abierto que contenga o no contenga el conjunto para ver el error.
```

### Prompt para la IA: Revisa mi demostración de Banach-Steinhaus

```
Te voy a pasar mi demostración del principio de acotación uniforme. Revisa que los conjuntos $A_n$ sean cerrados y no solo medibles, que cubran el espacio, que la bola venga del teorema de Baire y que de la acotación en la bola yo saque la cota de la norma usando la linealidad. Señala el primer paso débil sin darme la demostración correcta.
```

## La idea clave

La completitud tiene un efecto de tamaño: en un espacio métrico completo, una unión numerable de conjuntos sin interior sigue sin tenerlo, así que el espacio no es flaco. De ahí sale que las funciones continuas sin derivada son lo típico, y que si una familia de operadores acotados está acotada en cada punto, lo está en norma: la cota local sobre una bola se vuelve cota de la norma. La convergencia fuerte de operadores se reduce entonces a un conjunto denso más una cota uniforme, y las series de Fourier divergentes aparecen porque las constantes de Lebesgue crecen como $\log n$. **En un espacio completo, acotado punto a punto implica acotado uniformemente.**

## Pruébate

### Pruébate

- **¿Qué es un conjunto denso en ninguna parte?**
  Respuesta: Uno cuya clausura no contiene ningún abierto no vacío.
- **¿Es $\mathbb Q$ denso en ninguna parte en $\mathbb R$? ¿Es flaco?**
  Respuesta: No es denso en ninguna parte (es denso), pero es flaco (unión numerable de puntos).
- **¿Qué dice el teorema de Baire?**
  Respuesta: En un espacio métrico completo, una intersección numerable de abiertos densos es densa; equivalentemente, una unión numerable de cerrados sin interior no tiene interior.
- **¿Por qué $c_{00}$ no es completo según Baire?**
  Respuesta: Porque es unión numerable de los subespacios cerrados propios de dimensión finita $F_N$, sin interior.
- **¿Qué afirma el principio de acotación uniforme?**
  Respuesta: Si $X$ es de Banach y $\sup_i\|T_ix\|<\infty$ para cada $x$, entonces $\sup_i\|T_i\|<\infty$.
- **¿Qué crece como $\frac4{\pi^2}\ln n$ y qué consecuencia tiene?**
  Respuesta: La constante de Lebesgue $L_n=\|S_n(\cdot)(0)\|$; hay funciones continuas con la serie de Fourier divergente en un punto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se relaciona el conjunto de funciones continuas sin derivada, residual por Baire, con la medida de Wiener sobre trayectorias del movimiento browniano?
   Pista: busca «Brownian motion paths nowhere differentiable almost surely».
2. ¿Puede un conjunto residual de la recta tener medida de Lebesgue cero? ¿Y uno flaco, medida total?
   Pista: busca «meager set of full measure» y «comeager null set».
3. ¿Qué es un espacio de Baire y por qué un espacio de Hausdorff localmente compacto lo es sin ser métrico?
   Pista: busca «Baire space locally compact Hausdorff».
4. ¿Cómo se construye el ejemplo de Kolmogorov de 1923, y por qué la prueba de Carleson de 1966 para $L^2$ es tan difícil?
   Pista: busca «Kolmogorov divergent Fourier series construction» y «Carleson theorem proof».
5. ¿Cómo se demuestra el teorema de equivalencia de Lax (consistencia más estabilidad equivale a convergencia) para un problema de valores iniciales lineal?
   Pista: busca «Lax equivalence theorem proof uniform boundedness».

## Para saber más

### Para saber más

- [Baire category theorem](https://en.wikipedia.org/wiki/Baire_category_theorem) · el teorema, sus versiones y aplicaciones, en inglés
- [Uniform boundedness principle](https://en.wikipedia.org/wiki/Uniform_boundedness_principle) · el principio y sus corolarios, en inglés
- [Weierstrass function](https://en.wikipedia.org/wiki/Weierstrass_function) · la curva, el criterio de Weierstrass y el de Hardy, en inglés
- [Dirichlet kernel](https://en.wikipedia.org/wiki/Dirichlet_kernel) · el núcleo y la constante de Lebesgue, en inglés
- [Gibbs phenomenon](https://en.wikipedia.org/wiki/Gibbs_phenomenon) · el rebasamiento de las sumas parciales de Fourier, en inglés
- [Newton–Cotes formulas](https://en.wikipedia.org/wiki/Newton%E2%80%93Cotes_formulas) · las reglas con nodos equiespaciados y sus pesos negativos, en inglés
- [Lax equivalence theorem](https://en.wikipedia.org/wiki/Lax_equivalence_theorem) · consistencia más estabilidad, en inglés
- [Mathlib: Banach-Steinhaus](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/Normed/Operator/BanachSteinhaus.html) · el teorema en Lean, en inglés
- [René-Louis Baire en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Baire/) · el matemático de la categoría, en inglés

---

# La aplicación abierta y el gráfico cerrado

*Un sistema de ecuaciones Ax = y con A invertible siempre tiene solución, y si A está cerca de ser singular, la solución se dispara al mover un poco y. En dimensión infinita puede pasar algo peor: una biyección lineal y continua cuya inversa no es continua. Este capítulo demuestra que entre espacios de Banach eso no ocurre. Con el teorema de Baire del capítulo anterior se prueba el teorema de la aplicación abierta y, de él, la inversa acotada, la equivalencia de dos normas completas comparables y el teorema del gráfico cerrado, que permite probar que un operador es continuo sin estimarlo. Los contraejemplos con la derivada, las sucesiones finitas y C[0, 1] con la norma de L¹ muestran que sin completitud los tres teoremas fallan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html) el teorema de Baire dio la acotación uniforme: un espacio completo no se puede escribir como unión numerable de conjuntos «flacos». Este capítulo usa la misma idea tres veces más. Primero para decir que un operador sobre es **abierto** (*open*): lleva abiertos en abiertos. De ahí salen la continuidad de la inversa, la rigidez de las normas completas y un criterio cómodo para saber si un operador es acotado. La hipótesis que se repite es siempre la misma, que los dos espacios sean completos, y la última sección muestra qué se rompe cuando no lo son.

## El teorema de la aplicación abierta, demostrado con Baire

> **Imagínalo así.** Una fotocopiadora que reduce a la mitad no pierde nada de lo esencial: el papel grande se convierte en uno chico, y cada hoja chica viene de alguna hoja grande. Un operador sobre entre espacios completos se comporta igual: la imagen de una bola, por pequeña que sea, siempre cubre una bola alrededor del origen. Lo que el teorema excluye es una fotocopiadora que, aunque cubra todo el papel, lo haga con hojas cada vez más desproporcionadas para parecerse a la original.

Una **aplicación abierta** (*open mapping*) es una función $T:X\to Y$ tal que $T(U)$ es abierto en $Y$ siempre que $U$ es abierto en $X$. Una función continua no tiene por qué serlo: $x\mapsto0$ de $\mathbb R$ en $\mathbb R$ es continua y no es abierta. Para un operador lineal sobre, la apertura equivale a que la imagen de la bola unidad contenga alguna bola alrededor de 0.

**Observación 6.1** (La galería: los desplazamientos). Los dos desplazamientos entraron en el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html): el derecho $S(x_1,x_2,\dots)=(0,x_1,x_2,\dots)$ y el izquierdo $T(x_1,x_2,\dots)=(x_2,x_3,\dots)$, ambos en $\ell^2$ (o en cualquier $\ell^p$). En este capítulo $T$ es el ejemplo de operador sobre con núcleo no trivial, y $S$ es una inversa por la derecha suya, $TS=I$.

En este capítulo $X$ e $Y$ son espacios de Banach, $T\in L(X,Y)$ y $U_X=B(0,1)=\{x:\|x\|<1\}$ es la **bola unitaria abierta**; $B(0,r)=rU_X$. Para tener una imagen concreta, el laboratorio muestra qué le pasa a la bola unidad de $\mathbb R^2$ bajo una matriz.

> **Laboratorio interactivo: La imagen de la bola unitaria: aplica operadores sobreyectivos y no sobreyectivos de R² y mira cuándo la imagen contiene una bola**
>
> Elige una matriz $A$, o mueve sus cuatro coeficientes, y arrastra el punto $x$ de la circunferencia: el panel derecho muestra la imagen $A(B_X)$, una elipse, y el punto $Ax$ sobre ella. El disco verde es el mayor disco centrado en 0 que cabe dentro de la imagen y tiene radio $\sigma_2=1/\|A^{-1}\|_2$, el menor **valor singular** (*singular value*) de $A$. Con $A=\begin{pmatrix}2&1\\0&1\end{pmatrix}$ (la matriz del capítulo 2) vale $0{,}8740$. Prueba la matriz singular $\begin{pmatrix}1&1\\1&1\end{pmatrix}$: la imagen se aplasta en un segmento y ya no cabe ninguna bola. Con la casi singular $A_\varepsilon=\begin{pmatrix}1&1\\1&1+\varepsilon\end{pmatrix}$ (por ejemplo, $\varepsilon=0{,}01$) el disco es diminuto: la bola existe, pero su radio es $1/\|A_\varepsilon^{-1}\|_2$.
>
> Arrastra el punto del panel izquierdo (con el dedo o el ratón) o usa el deslizador del ángulo; cambia la matriz con la lista o con a, b, c y d.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-lab-1

*Diagrama: **La imagen de la bola unidad por dos matrices de $\mathbb R^2$.** A la izquierda, $A=\begin{pmatrix}2&1\\0&1\end{pmatrix}$, que es sobre: la imagen es una elipse llena que contiene el disco de radio $\sigma_2=0{,}8740=1/\|A^{-1}\|_2$ y cabe en uno de radio $\|A\|_2=2{,}2882$. A la derecha, $B=\begin{pmatrix}1&1\\1&1\end{pmatrix}$, que no es sobre: la imagen es un segmento de la diagonal y no contiene ninguna bola.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-diagrama-1))

**Teorema 6.2** (de la aplicación abierta (Banach, Schauder)). Sean $X$ e $Y$ espacios de Banach y $T\in L(X,Y)$ sobreyectivo. Entonces $T$ es una aplicación abierta. De hecho, hay $\delta>0$ con

$$
B_Y(0,\delta)\subseteq T(U_X).\tag{6.1}
$$

La demostración tiene dos pasos. Primero Baire da una bola dentro de la **clausura** de $T(U_X)$. Después un argumento de aproximaciones sucesivas, que usa la completitud de $X$, quita la clausura.

**Demostración · [Teorema 6.2](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-aplicacion-abierta).** *Paso 1: la clausura de $T(U_X)$ contiene una bola.* Como $T$ es sobre y $X=\bigcup_kkU_X$, se tiene $Y=\bigcup_{k\ge1}T(kU_X)=\bigcup_{k\ge1}k\,T(U_X)$, y entonces $Y=\bigcup_{k\ge1}k\,\overline{T(U_X)}$. Es una unión numerable de cerrados en el espacio completo $Y$. Por el teorema de Baire ([cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html)), alguno de ellos tiene interior no vacío; como $y\mapsto ky$ es un homeomorfismo de $Y$, el cerrado $K=\overline{T(U_X)}$ contiene una bola $B(y_0,\rho)$.

$K$ es convexo (la clausura de un convexo es convexa, y $T(U_X)$ es convexo porque $T$ es lineal y $U_X$ es convexo) y simétrico ($K=-K$ porque $U_X=-U_X$). Si $\|y\|<\rho$, tanto $y_0+y$ como $y_0-y$ están en $K$, y por la simetría $-y_0+y\in K$. Entonces

$$
y=\tfrac12(y_0+y)+\tfrac12(-y_0+y)\in K,\tag{6.2}
$$

por la convexidad. Así $B_Y(0,\varepsilon)\subseteq\overline{T(U_X)}$ con $\varepsilon=\rho$, y por homogeneidad $B_Y(0,\varepsilon r)\subseteq\overline{T(B(0,r))}$ para todo $r>0$.

*Paso 2: la clausura sobra para la mitad de la bola.* Sea $\|y\|<\varepsilon/2$. Como $y\in B_Y(0,\varepsilon\cdot\tfrac12)\subseteq\overline{T(B(0,\tfrac12))}$, hay $x_1$ con $\|x_1\|<\tfrac12$ y $\|y-Tx_1\|<\varepsilon/4$. Entonces $y-Tx_1\in B_Y(0,\varepsilon/4)\subseteq\overline{T(B(0,\tfrac14))}$, y hay $x_2$ con $\|x_2\|<\tfrac14$ y $\|y-Tx_1-Tx_2\|<\varepsilon/8$. Se sigue así: se obtienen $x_k$ con

$$
\|x_k\|<2^{-k},\qquad \Bigl\|y-T\bigl(x_1+\dots+x_k\bigr)\Bigr\|<\varepsilon\,2^{-(k+1)}.\tag{6.3}
$$

La serie $\sum x_k$ es absolutamente convergente, con $\sum\|x_k\|<\tfrac12+\tfrac12=1$ (la primera desigualdad es estricta). Como $X$ es de Banach, toda serie absolutamente convergente converge ([cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html)): existe $x=\sum x_k$ y $\|x\|\le\sum\|x_k\|<1$, es decir, $x\in U_X$. Como $T$ es continua, $Tx=\lim_kT(x_1+\dots+x_k)=y$ por la [(6.3)](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#eq:af06-iteracion). Así $B_Y(0,\varepsilon/2)\subseteq T(U_X)$, que es la [(6.1)](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#eq:af06-bola) con $\delta=\varepsilon/2$.

*Paso 3: $T$ es abierta.* Sea $U\subseteq X$ abierto y $x\in U$, con $B(x,r)\subseteq U$. Entonces $T(U)\supseteq Tx+T(B(0,r))=Tx+rT(U_X)\supseteq B_Y(Tx,r\delta)$. Cada punto de $T(U)$ tiene una bola dentro de $T(U)$, y $T(U)$ es abierto. $\blacksquare$

∎

*Diagrama: **La demostración de la aplicación abierta.** Seis pasos de arriba abajo: $T$ lineal, acotada y sobre; $Y$ es unión de las clausuras $\overline{T(kU_X)}$ y Baire da una con interior; por convexidad y simetría $\overline{T(U_X)}$ contiene una bola $B(0,\varepsilon)$; para cada $y$ de norma menor que $\varepsilon/2$ se eligen $x_1,x_2,\dots$ de norma menor que $2^{-k}$ que aproximan a $y$; la serie converge porque $X$ es completo y $Tx=y$ con $\|x\|<1$; así $B(0,\varepsilon/2)\subseteq T(U_X)$. Al costado, en gris, la hipótesis que usa cada paso: la completitud de $Y$ en el primero y la de $X$ en el cuarto.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-diagrama-2))

**Corolario 6.3** (preimágenes de tamaño controlado). Con las hipótesis del teorema, hay $M>0$ (basta $M=2/\delta$, con el $\delta$ del teorema) tal que para todo $y\in Y$ existe $x\in X$ con $Tx=y$ y $\|x\|\le M\|y\|$.

**Demostración · [Corolario 6.3](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-preimagen-acotada).** Si $y=0$, sirve $x=0$. Si $y\neq0$, sea $y'=\dfrac{\delta}{2\|y\|}\,y$, de norma $\delta/2<\delta$. Por el teorema hay $x'$ con $Tx'=y'$ y $\|x'\|<1$. Entonces $x=\dfrac{2\|y\|}{\delta}\,x'$ cumple $Tx=y$ y $\|x\|<\dfrac2\delta\|y\|$. $\blacksquare$

∎

**Ejemplo 6.4** (el desplazamiento izquierdo en ℓ²). El desplazamiento izquierdo $T$ es acotado y sobre: dado $y\in\ell^2$, el vector $x=(0,y_1,y_2,\dots)=Sy$ cumple $Tx=y$. Aquí la preimagen no solo es de tamaño controlado, sino que $\|Sy\|=\|y\|$: sirve $M=1$. La aplicación abierta dice que la imagen de $U_X$ contiene a $U_Y$, y en este caso es igual a ella. No hay una inversa: $T$ no es inyectivo, porque $T e_1=0$. Pero $S$ es una inversa por la derecha acotada, $TS=I$, y eso se usará en la sección 5.

## El teorema de la inversa acotada

Una biyección lineal siempre tiene una inversa lineal. Lo que no está garantizado, en dimensión infinita, es que esa inversa sea continua. El teorema de la aplicación abierta lo asegura entre espacios de Banach.

**Teorema 6.5** (de la inversa acotada). Sean $X$ e $Y$ espacios de Banach y $T\in L(X,Y)$ biyectivo. Entonces $T^{-1}\in L(Y,X)$: es acotado, y hay $M$ con $\|T^{-1}y\|\le M\|y\|$ para todo $y$.

**Demostración · [Teorema 6.5](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-inversa-acotada).** $T^{-1}$ es lineal. Dado $y$, el [Corolario 6.3](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-preimagen-acotada) da un $x$ con $Tx=y$ y $\|x\|\le M\|y\|$; por la inyectividad ese $x$ es $T^{-1}y$. Así $\|T^{-1}y\|\le M\|y\|$. $\blacksquare$

∎

Otra forma de decirlo es que $T$ es un **homeomorfismo** (*homeomorphism*): una biyección continua con inversa continua. Entre espacios de Banach, las biyecciones lineales continuas son isomorfismos de espacios normados. La mejor constante $M$ es $\|T^{-1}\|$, y mide cuánto puede amplificar la inversa los errores de $y$.

**Corolario 6.6** (operadores acotados inferiormente). Sean $X$ e $Y$ de Banach y $T\in L(X,Y)$ inyectivo. Son equivalentes: (a) la imagen $\operatorname{im}T$ es cerrada; (b) existe $c>0$ con $\|Tx\|\ge c\|x\|$ para todo $x$ (se dice que $T$ está **acotado inferiormente**, *bounded below*).

**Demostración · [Corolario 6.6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-acotado-inferior).** (a)⇒(b): $\operatorname{im}T$, cerrado en un Banach, es de Banach, y $T:X\to\operatorname{im}T$ es una biyección. Por el [Teorema 6.5](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-inversa-acotada), $\|x\|=\|T^{-1}Tx\|\le M\|Tx\|$; sirve $c=1/M$. (b)⇒(a): sea $Tx_n\to y$. Entonces $\|x_n-x_m\|\le c^{-1}\|Tx_n-Tx_m\|$, y $(x_n)$ es de Cauchy; converge a algún $x$, y por la continuidad $Tx=y$. $\blacksquare$

∎

En dimensión finita, todo operador inyectivo está acotado inferiormente y toda inversa es acotada, pero la constante $\|A^{-1}\|$ puede ser enorme. Es la misma cantidad que el teorema controla en dimensión infinita, y la práctica la mide.

### Práctica (en la terminal): La inversa siempre es acotada en dimensión finita, pero su norma explota

Vas a calcular $\|A\|_2$, $\|A^{-1}\|_2$ y el **número de condición** (*condition number*, el producto $\|A\|\|A^{-1}\|$) de $A_\varepsilon=\begin{pmatrix}1&1\\1&1+\varepsilon\end{pmatrix}$ al hacer $\varepsilon\to0$, y de los truncados $T_N=\operatorname{diag}(1,\tfrac12,\dots,\tfrac1N)$ del operador $x\mapsto(x_n/n)$. En la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `condicion.py` y ejecútalo con `python condicion.py`.

```
"""Inversa acotada en dimensión finita: la norma de A^-1 explota cuando el determinante tiende a 0.

Uso: python condicion.py
"""
import numpy as np
import matplotlib.pyplot as plt

print("A_eps = [[1, 1], [1, 1 + eps]]")
epsilons = [1, 0.1, 0.01, 0.001, 0.0001]
condiciones = []
for eps in epsilons:
    A = np.array([[1.0, 1.0], [1.0, 1.0 + eps]])
    inv = np.linalg.inv(A)
    nA = np.linalg.norm(A, 2)
    nI = np.linalg.norm(inv, 2)
    condiciones.append(nA * nI)
    print(f"eps={eps:<7} det={np.linalg.det(A):.4f}  ||A||={nA:.4f}  ||A^-1||={nI:.4f}  cond={nA * nI:.4f}")

print("T_N = diag(1, 1/2, ..., 1/N), el truncado de x -> (x_n / n)")
for N in (10, 100, 1000):
    T = np.diag(1.0 / np.arange(1, N + 1))
    print(f"N={N:<5} ||T_N||={np.linalg.norm(T, 2):.4f}  ||T_N^-1||={np.linalg.norm(np.linalg.inv(T), 2):.1f}")

fig, ax = plt.subplots(figsize=(6, 3.5))
ax.loglog(epsilons, condiciones, "o-", label="cond(A_eps)")
ax.loglog(epsilons, [4 / e for e in epsilons], "--", label="4/eps")
ax.set_xlabel("eps (el determinante)")
ax.set_ylabel("número de condición")
ax.legend()
fig.tight_layout()
plt.savefig("condicion.png")
plt.show()
```

2. Prueba otros valores de `epsilons` o una matriz de tu elección. En esta máquina, la salida fue:

```
A_eps = [[1, 1], [1, 1 + eps]]
eps=1       det=1.0000  ||A||=2.6180  ||A^-1||=2.6180  cond=6.8541
eps=0.1     det=0.1000  ||A||=2.0512  ||A^-1||=20.5125  cond=42.0762
eps=0.01    det=0.0100  ||A||=2.0050  ||A^-1||=200.5012  cond=402.0075
eps=0.001   det=0.0010  ||A||=2.0005  ||A^-1||=2000.5001  cond=4002.0008
eps=0.0001  det=0.0001  ||A||=2.0001  ||A^-1||=20000.5000  cond=40002.0001
T_N = diag(1, 1/2, ..., 1/N), el truncado de x -> (x_n / n)
N=10    ||T_N||=1.0000  ||T_N^-1||=10.0
N=100   ||T_N||=1.0000  ||T_N^-1||=100.0
N=1000  ||T_N||=1.0000  ||T_N^-1||=1000.0
```

**Qué observar:** $\|A_\varepsilon\|_2$ casi no se mueve, pero $\|A_\varepsilon^{-1}\|_2\approx2/\varepsilon$ crece sin cota al bajar el determinante, y el número de condición, que es el producto de las dos, crece como $4/\varepsilon$. La inversa de cada $A_\varepsilon$ está acotada, como en toda dimensión finita, pero no hay una cota común. En los truncados de $x\mapsto(x_n/n)$ ocurre lo mismo con $\|T_N^{-1}\|=N$: cada uno es invertible y su norma crece con la dimensión. En dimensión infinita esa cota que explota es el operador $T^{-1}$ sin acotar. El teorema de la inversa acotada dice cuándo no puede pasar: si $T$ es biyectivo entre espacios de Banach, hay una cota.

## Dos normas completas comparables son equivalentes

Dos normas $\|\cdot\|_1$ y $\|\cdot\|_2$ en un espacio $X$ son **equivalentes** (*equivalent*, como en el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)) si hay constantes $0<c\le C$ con $c\|x\|_1\le\|x\|_2\le C\|x\|_1$: definen las mismas sucesiones convergentes, las mismas de Cauchy y los mismos abiertos. En dimensión finita todas lo son ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)). En dimensión infinita no, pero la inversa acotada da una rigidez: si una norma es completa, no se puede cambiar por otra más débil sin perder la completitud.

**Proposición 6.7** (dos normas completas comparables). Sea $X$ un espacio vectorial con dos normas $\|\cdot\|_1$ y $\|\cdot\|_2$, ambas completas, y supón que existe $C$ con $\|x\|_2\le C\|x\|_1$ para todo $x$. Entonces las dos normas son equivalentes.

**Demostración · [Proposición 6.7](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-normas-comparables).** La identidad $I:(X,\|\cdot\|_1)\to(X,\|\cdot\|_2)$ es lineal, biyectiva y acotada, con $\|I\|\le C$. Los dos espacios son de Banach, así que por el [Teorema 6.5](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-inversa-acotada) su inversa también es acotada: hay $M$ con $\|x\|_1\le M\|x\|_2$. Juntas, $M^{-1}\|x\|_1\le\|x\|_2\le C\|x\|_1$. $\blacksquare$

∎

El enunciado se usa casi siempre al revés: si una norma es completa y otra más chica **no** es equivalente, esta última no es completa.

**Observación 6.8** (La galería: C[0,1] y las rampas). $C[0,1]$ con $\|f\|_\infty=\max|f|$ entró en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html) como el espacio de Banach de las continuas. Las rampas $f_n$ del mismo capítulo valen 0 hasta $\tfrac12$, suben en línea recta hasta 1 en el tramo de largo $1/n$ y valen 1 después. Allí se vio que son de Cauchy para la norma $\|f\|_1=\int_0^1|f|$ y que su límite en $L^1$ es el escalón $\mathbb 1_{(1/2,1]}$.

> **Laboratorio interactivo: Dos normas en C[0, 1]: compara la del supremo y la de L¹ y mira una sucesión que va a cero en una y no en la otra; la página señala la norma que no es completa**
>
> Elige las rampas $f_n$, las potencias $x^n$ o unos picos triangulares y sube $n$. El área naranja es $\|f_n\|_1$; el punto más alto es $\|f_n\|_\infty$. Las rampas arrancan en $n=2$ con $\|f_2-f_4\|_1=0{,}1250$, y el escalón verde es su límite en $L^1$: no es continuo, así que $(C[0,1],\|\cdot\|_1)$ no es completo. Con $x^n$ y con los picos, $\|f_n\|_1\to0$ mientras $\|f_n\|_\infty=1$: ninguna constante $c$ cumple $c\|f\|_\infty\le\|f\|_1$, y la lectura señala cuál de ellas no puede ser completa.
>
> Sube n y compara las dos normas: la del supremo mira el punto más alto; la de L¹ mira el área. La última línea de la lectura dice si la sucesión es de Cauchy en cada norma.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-lab-2

**Corolario 6.9** (C[0, 1] con la norma de L¹ no es completo). La norma $\|f\|_1=\int_0^1|f|$ cumple $\|f\|_1\le\|f\|_\infty$, y no es equivalente a $\|\cdot\|_\infty$. Como $(C[0,1],\|\cdot\|_\infty)$ es completo, $(C[0,1],\|\cdot\|_1)$ no lo es.

**Demostración · [Corolario 6.9](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-l1-no-completo).** La desigualdad es inmediata. Para ver que las normas no son equivalentes basta $f_n(x)=x^n$: $\|f_n\|_1=\tfrac1{n+1}\to0$, pero $\|f_n\|_\infty=1$, así que ninguna constante $c>0$ cumple $c\|f\|_\infty\le\|f\|_1$. Si la norma $\|\cdot\|_1$ fuera completa, la [Proposición 6.7](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-normas-comparables) (con $\|\cdot\|_\infty$ en el papel de la primera norma y $\|\cdot\|_1$ en el de la segunda) obligaría a la equivalencia. $\blacksquare$

∎

Es la misma conclusión del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), que se vio con las rampas a mano, pero sin construir la sucesión de Cauchy: basta comparar con una sucesión como $x^n$. Completar $C[0,1]$ con la norma $\|\cdot\|_1$ da el espacio $L^1$ ([Teoría de la medida, cap. 8](https://aaramirez.github.io/medida/08-espacios-lp.html)).

*Diagrama: **Las potencias $x^n$ en $C[0,1]$ con dos normas.** Las gráficas de $x$, $x^3$, $x^{10}$ y $x^{30}$ en $[0,1]$: todas pasan por $(1,1)$, así que $\|x^n\|_\infty=1$ para cada $n$. El área bajo $x^{10}$ está sombreada: vale $\|x^{10}\|_1=\tfrac1{11}\approx0{,}0909$. A la derecha, la tabla de $\|x^n\|_1=\tfrac1{n+1}$: $0{,}5000$, $0{,}2500$, $0{,}0909$ y $0{,}0323$ para $n=1,3,10,30$. La sucesión va a 0 en la norma de $L^1$ y no en la del supremo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-diagrama-3))

*Diagrama: **Las rampas en $C[0,1]$.** Las rampas $f_n$ para $n=2,5,20$, que valen 0 hasta $1/2$, suben en línea recta hasta 1 y valen 1 después. En verde, su límite en $L^1$: el escalón con un círculo vacío en $(1/2,1)$, que no es una función continua. A la derecha, las dos distancias: en $L^1$, $\|f_n-\mathbb 1\|_1=1/(2n)$ baja a $0{,}25$, $0{,}10$ y $0{,}025$; en el supremo, $\|f_n-f_{2n}\|_\infty=\tfrac12$ no baja nunca.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-diagrama-4))

## El teorema del gráfico cerrado

A veces probar que un operador es acotado es difícil, porque habría que estimar $\|Tx\|$ en términos de $\|x\|$ sin saber siquiera si $Tx_n$ converge cuando $x_n$ converge. El teorema del gráfico cerrado dice que, entre Banach, es suficiente comprobar algo más débil.

El **gráfico** (*graph*) de $T:X\to Y$ lineal es $G(T)=\{(x,Tx):x\in X\}\subseteq X\times Y$, un subespacio. En $X\times Y$ se usa la norma $\|(x,y)\|=\|x\|+\|y\|$, cuya convergencia es la de las dos coordenadas. Se dice que $T$ es un **operador cerrado** (*closed operator*) si $G(T)$ es cerrado, es decir, si

$$
x_n\to x\quad\text{y}\quad Tx_n\to y\qquad\Longrightarrow\qquad y=Tx.\tag{6.4}
$$

Cuando $T$ es continua, $y=\lim Tx_n=Tx$ y el gráfico es cerrado. Lo no trivial es la vuelta, y lo que la hace posible es que la [(6.4)](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#eq:af06-cerrado) tiene como hipótesis que $Tx_n$ converge: no hay que probarlo, se supone.

**Lema 6.10** (el producto). Si $X$ e $Y$ son de Banach, $X\times Y$ con $\|(x,y)\|=\|x\|+\|y\|$ es de Banach.

**Demostración · [Lema 6.10](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-producto-banach).** Es una norma (la suma de dos seminormas, que se anula solo en $(0,0)$). Si $((x_n,y_n))$ es de Cauchy, $\|x_n-x_m\|\le\|(x_n,y_n)-(x_m,y_m)\|$ y lo mismo en $y$, así que $(x_n)$ y $(y_n)$ son de Cauchy, y convergen a $x$ e $y$. Entonces $\|(x_n,y_n)-(x,y)\|=\|x_n-x\|+\|y_n-y\|\to0$. $\blacksquare$

∎

> **Laboratorio interactivo: El gráfico del operador derivada: mira por qué es cerrado aunque el operador no sea acotado, y qué hipótesis falla**
>
> Elige una sucesión $f_n$ en el dominio $C^1[0,\pi]$ y sube $n$. A la izquierda, $f_n$ y su límite; a la derecha, la derivada $f_n'=Df_n$. Con $\operatorname{sen}(nx)/n$ el cociente $\|Df_n\|_\infty/\|f_n\|_\infty$ crece como $n$ (la derivada no es acotada) y no hay punto del gráfico adonde ir. Con $\operatorname{sen}(nx)/n^2$ y con las sumas de $e^x$ el par $(f_n,Df_n)$ converge, y su límite cae dentro del gráfico: esto es que $D$ es cerrado. Con $\sqrt{(x-\pi/2)^2+1/n}$, $f_n$ es de Cauchy y su límite $|x-\pi/2|$ se sale de $C^1$: la hipótesis que falla es que el dominio no es completo.
>
> Mueve n y compara los dos paneles con las normas de la lectura: el gráfico de D es cerrado cuando fₙ → f y fₙ′ → g fuerzan g = f′.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-lab-3

**Teorema 6.11** (del gráfico cerrado). Sean $X$ e $Y$ espacios de Banach y $T:X\to Y$ lineal con gráfico cerrado. Entonces $T$ es acotado.

**Demostración · [Teorema 6.11](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-grafico-cerrado).** Por el [Lema 6.10](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-producto-banach), $X\times Y$ es de Banach, y $G(T)$, cerrado, también lo es. Considera $\pi_1:G(T)\to X$, $\pi_1(x,Tx)=x$. Es lineal, biyectiva (a cada $x$ le corresponde el único punto $(x,Tx)$) y acotada: $\|\pi_1(x,Tx)\|=\|x\|\le\|x\|+\|Tx\|$. Por el [Teorema 6.5](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-inversa-acotada), $\pi_1^{-1}:x\mapsto(x,Tx)$ es acotada: hay $C$ con $\|x\|+\|Tx\|\le C\|x\|$. En particular $\|Tx\|\le C\|x\|$. $\blacksquare$

∎

*Diagrama: **La demostración del gráfico cerrado.** Cinco pasos de arriba abajo: el gráfico $G(T)$ es cerrado en $X\times Y$; con la norma suma, $X\times Y$ y $G(T)$ son de Banach; la proyección $\pi_1(x,Tx)=x$ es lineal, acotada y biyectiva; por la inversa acotada $\pi_1^{-1}$ es acotada, lo que da $\|x\|+\|Tx\|\le C\|x\|$; por tanto $\|Tx\|\le C\|x\|$. A la derecha, el plano $X\times Y$ con el gráfico como una recta, un punto $(x,Tx)$ de ella y su proyección sobre el eje $X$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-diagrama-5))

Los tres teoremas, aplicación abierta, inversa acotada y gráfico cerrado, son el mismo resultado visto desde tres lugares.

**Proposición 6.12** (los tres teoremas son equivalentes). Cada uno de los tres enunciados (aplicación abierta, inversa acotada, gráfico cerrado, entre espacios de Banach) implica a los otros dos.

**Demostración · [Proposición 6.12](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-equivalencia).** Ya se probó que la aplicación abierta da la inversa acotada ([Teorema 6.5](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-inversa-acotada)) y que la inversa acotada da el gráfico cerrado (demostración de [Teorema 6.11](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-grafico-cerrado)). Faltan dos pasos que cierran el ciclo.

*Gráfico cerrado ⇒ inversa acotada.* Sea $T\in L(X,Y)$ biyectivo. Entonces $G(T^{-1})=\{(Tx,x)\}$ es el gráfico de $T$ con las coordenadas cambiadas: cerrado, porque $T$ es continua. El gráfico cerrado aplicado a $T^{-1}$ lo hace acotado.

*Inversa acotada ⇒ aplicación abierta.* Sea $T\in L(X,Y)$ sobre y $N=\ker T$, cerrado. El cociente $X/N$ es de Banach ([cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html)) y $\tilde T:X/N\to Y$, $\tilde T(x+N)=Tx$, es lineal, acotado y biyectivo. Por la inversa acotada, $\tilde T$ es un homeomorfismo y, en particular, abierto. La proyección canónica $\pi:X\to X/N$ es abierta: con la norma cociente, $\pi(B(x,r))=B(\pi(x),r)$, porque $\|\pi(y)-\pi(x)\|\le\|y-x\|$ y, si $\|\pi(z)-\pi(x)\|<r$, hay $n\in N$ con $\|(z-n)-x\|<r$, de modo que $\pi(z)=\pi(z-n)$ con $z-n\in B(x,r)$. Así $\pi$ lleva bolas en bolas y abiertos (uniones de bolas) en abiertos. Entonces $T=\tilde T\circ\pi$ es abierto. $\blacksquare$

∎

En la práctica, el criterio se usa así: para demostrar que $T$ es acotada basta tomar $x_n\to x$ **tal que $Tx_n$ converge a algún $y$** y comprobar que $y=Tx$. Es mucho más fácil que estimar $\|Tx\|$.

**Observación 6.13** (La galería: la derivada D y P[0,1]). La derivada $D f=f'$ entró en el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) como el ejemplo de operador no acotado: en $C^1[0,\pi]\subset C[0,\pi]$ con $\|\cdot\|_\infty$, $\|\operatorname{sen}(nx)\|_\infty=1$ y $\|D\operatorname{sen}(nx)\|_\infty=n$. $\mathcal P[0,1]$, los polinomios con $\|\cdot\|_\infty$, es el normado no completo del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html).

**Proposición 6.14** (la derivada es cerrada y no acotada). Sea $D:C^1[0,\pi]\to C[0,\pi]$, $Df=f'$, con $C^1[0,\pi]$ visto como subespacio de $(C[0,\pi],\|\cdot\|_\infty)$. Entonces $D$ tiene gráfico cerrado y no es acotado.

**Demostración · [Proposición 6.14](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-D-cerrado).** Sean $f_n\in C^1[0,\pi]$ con $f_n\to f$ y $f_n'\to g$, ambas uniformes. Por el teorema fundamental del cálculo, $f_n(x)=f_n(0)+\int_0^xf_n'(t)\,dt$. Al pasar al límite (la convergencia uniforme permite pasar el límite dentro de la integral), $f(x)=f(0)+\int_0^xg(t)\,dt$. Como $g$ es continua (límite uniforme de continuas, [cap. 3](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html)), $f$ es de clase $C^1$ con $f'=g$. Así el gráfico es cerrado. Pero $D$ no es acotado: $\|\operatorname{sen}(nx)\|_\infty=1$ y $\|D\operatorname{sen}(nx)\|_\infty=n$. $\blacksquare$

∎

No hay contradicción con el teorema porque no se cumple su hipótesis: el dominio $(C^1[0,\pi],\|\cdot\|_\infty)$ **no es completo**. En el laboratorio, $f_n=\sqrt{(x-\pi/2)^2+1/n}$ cumple $\|f_n-|x-\pi/2|\|_\infty=1/\sqrt n$, es de Cauchy y su límite tiene una esquina. Si se le da a $C^1[0,\pi]$ su norma natural $\|f\|_{C^1}=\|f\|_\infty+\|f'\|_\infty$, el espacio es completo y $D$ es acotado, de norma 1. En $\mathcal P[0,1]$ el gráfico de $D$ ni siquiera es cerrado: las sumas parciales $f_n$ de $e^x$ cumplen $f_n\to e^x$ y $f_n'\to e^x$, pero $e^x$ no es un polinomio.

*Diagrama: **La escalera de los grandes teoremas.** Arriba, Baire. De él salen dos ramas: a la izquierda, la acotación uniforme (cap. 5); a la derecha, una cadena vertical con la aplicación abierta, la inversa acotada y el gráfico cerrado, que son equivalentes entre sí: una flecha naranja lleva del gráfico cerrado de vuelta a la aplicación abierta, como se probó en la [Proposición 6.12](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-equivalencia). Una nota a la izquierda recuerda que en dimensión finita nada de esto necesita Baire.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-diagrama-6))

*Diagrama: **Qué teorema usar.** Primera pregunta: ¿$X$ e $Y$ son de Banach? Si no, los teoremas no se aplican y hay que buscar un contraejemplo. Si sí, se mira qué se sabe de $T$: si es acotada y sobre, es abierta; si es acotada y biyectiva, su inversa es acotada; si su gráfico es cerrado (si $x_n\to x$ y $Tx_n\to y$ fuerzan $y=Tx$), es acotada. Abajo, una nota: los tres resultados son equivalentes entre sí.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-diagrama-7))

## Una aplicación: los proyectores sobre subespacios complementados

Un **proyector** (*projection*) es un operador $P\in L(X)$ con $P^2=P$. Dos subespacios $M$ y $N$ de $X$ son **complementarios** (*complementary*) si $X=M\oplus N$ como **suma directa** (*direct sum*) algebraica: todo $x$ se escribe de una sola manera como $x=m+n$ con $m\in M$, $n\in N$. En ese caso $Px=m$ define un proyector con $\operatorname{im}P=M$ y $\ker P=N$. Lo que importa en análisis es que además la descomposición sea estable: que $\|m\|$ y $\|n\|$ no se disparen cuando $\|x\|$ es chico. Un subespacio cerrado $M$ es **complementado** (*complemented*) si tiene un complementario cerrado.

> **Laboratorio interactivo: Proyectores en R²: elige dos rectas complementarias y cierra el ángulo entre ellas; mira la norma del proyector crecer sin cota cuando las rectas casi coinciden**
>
> $M$ es la recta azul y $N$ la naranja, con ángulo $\theta$ entre ellas. El proyector $P$ lleva $x$ a su parte en $M$ a lo largo de $N$. Arrastra $x$ sobre la circunferencia o usa el deslizador, y mira el segmento verde, que es $P(B_X)$: su semilongitud es $\|P\|_2=1/\operatorname{sen}\theta$. Con $\theta=45^\circ$ vale $1{,}4142$, y con $\theta=1^\circ$, $57{,}30$. El botón «Poner $x$ donde $\|Px\|$ es máxima» lleva el vector al lugar donde $P$ amplifica lo más posible.
>
> Arrastra el extremo de x por la circunferencia, o cambia su ángulo con el deslizador. Cierra θ y mira crecer el segmento verde.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-lab-4

*Diagrama: **Un proyector de $\mathbb R^2$ y su descomposición.** La recta $M$ (horizontal, azul), la recta $N$ (naranja, a $45^\circ$ de $M$) y un vector $x$ en verde que es la diagonal de un paralelogramo: sus lados son $Px\in M$ y $x-Px\in N$. A la derecha, la tabla de $\|P\|_2=1/\operatorname{sen}\theta$: $1$ a $90^\circ$, $1{,}4142$ a $45^\circ$, $5{,}7588$ a $10^\circ$ y $57{,}30$ a $1^\circ$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-diagrama-8))

**Teorema 6.15** (el proyector de una descomposición cerrada es acotado). Sea $X$ un espacio de Banach y $M,N$ subespacios cerrados con $X=M\oplus N$. Entonces el proyector $P$ sobre $M$ a lo largo de $N$ es acotado. Recíprocamente, si $P\in L(X)$ cumple $P^2=P$, entonces $\operatorname{im}P$ y $\ker P$ son cerrados y complementarios.

**Demostración · [Teorema 6.15](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-proyector).** Se aplica el gráfico cerrado a $P:X\to X$, que es lineal. Sea $x_n\to x$ con $Px_n\to y$. Como $Px_n\in M$ y $M$ es cerrado, $y\in M$. Como $x_n-Px_n\in N$ y $x_n-Px_n\to x-y$, y $N$ es cerrado, $x-y\in N$. Entonces $x=y+(x-y)$ con $y\in M$ y $x-y\in N$; por la unicidad de la descomposición, $Px=y$. El gráfico es cerrado y $P$ es acotado.

Recíprocamente, $\ker P$ es cerrado por la continuidad de $P$, e $\operatorname{im}P=\ker(I-P)$ (si $x=Py$, entonces $Px=P^2y=x$; y si $Px=x$, $x\in\operatorname{im}P$), que también es cerrado. Y $x=Px+(x-Px)$ da $X=\operatorname{im}P\oplus\ker P$, con $\operatorname{im}P\cap\ker P=\{0\}$ ya que $Px=x$ y $Px=0$ dan $x=0$. $\blacksquare$

∎

**Corolario 6.16** (la descomposición es estable). Con las hipótesis del teorema, para todo $x=m+n$ con $m\in M$, $n\in N$: $\|m\|\le\|P\|\,\|x\|$ y $\|n\|\le(1+\|P\|)\|x\|$.

La demostración es $m=Px$ y $n=x-Px=(I-P)x$. El número $\|P\|$ es la constante de estabilidad, y el siguiente cálculo muestra que puede ser tan grande como se quiera.

**Proposición 6.17** (la norma de un proyector de R²). Sean $M$ y $N$ dos rectas de $\mathbb R^2$ por el origen que forman un ángulo $\theta\in(0,\pi)$. Entonces el proyector $P$ sobre $M$ a lo largo de $N$ cumple $\|P\|_2=1/\operatorname{sen}\theta$.

**Demostración · [Proposición 6.17](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-norma-proyector).** Gira el plano para que $M$ sea el eje horizontal: $u=(1,0)$ y $N$ está generada por $v=(\cos\theta,\operatorname{sen}\theta)$. Si $x=(x_1,x_2)=au+bv$, entonces $x_2=b\operatorname{sen}\theta$ y $x_1=a+b\cos\theta$, así que $a=x_1-x_2\cot\theta$. Entonces $Px=au=(x_1-x_2\cot\theta,\,0)$: la matriz de $P$ tiene una sola fila no nula, $(1,-\cot\theta)$. La norma espectral de una matriz con una sola fila no nula es la norma euclídea de esa fila: $\|P\|_2=\sqrt{1+\cot^2\theta}=1/\operatorname{sen}\theta$. $\blacksquare$

∎

Con $\theta=\pi/2$, $\|P\|=1$: la proyección ortogonal no amplifica nada. Cuando $\theta\to0$, $\|P\|\to\infty$: las rectas casi coinciden y un vector chico puede tener una parte en $M$ enorme, compensada por otra en $N$.

*Diagrama: **La norma del proyector contra el ángulo.** La curva $\|P\|_2=1/\operatorname{sen}\theta$ para $\theta\in(0^\circ,90^\circ]$, con los puntos $(90^\circ;1)$, $(45^\circ;1{,}4142)$, $(10^\circ;5{,}7588)$ y $(1^\circ;57{,}30)$. Sube sin cota al acercarse al eje vertical: en el límite, las rectas coinciden y ya no son complementarias.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-diagrama-9))

**Ejemplo 6.18** (subespacios que sí están complementados). (1) En el desplazamiento izquierdo $T$ de $\ell^2$, $\ker T=\operatorname{span}(e_1)$ y $\operatorname{im}S$ son complementarios: $Px=x_1e_1=(I-ST)x$ es un proyector de norma 1, porque $ST x=(0,x_2,x_3,\dots)$. (2) Si $M$ es cerrado y de **codimensión finita** (*finite codimension*: $X/M$ tiene dimensión finita), cualquier complemento algebraico $N$ tiene dimensión finita, y un subespacio de dimensión finita es siempre cerrado ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)); por el [Teorema 6.15](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-proyector), $P$ es acotado. (3) Si $M$ tiene dimensión finita, con base $e_1,\dots,e_k$ y funcionales coordenadas $f_i$, el teorema de Hahn-Banach ([cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html)) extiende cada $f_i$ a todo $X$ y $Px=\sum f_i(x)e_i$ es un proyector acotado sobre $M$. (4) En un espacio de Hilbert, todo subespacio cerrado está complementado por su ortogonal, con $\|P\|=1$ ([cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html)).

Fuera de esos casos, la pregunta es delicada. Un teorema de Phillips (1940) dice que $c_0$ no está complementado en $\ell^\infty$, y uno de Lindenstrauss y Tzafriri (1971) dice que un espacio de Banach donde todo subespacio cerrado está complementado es isomorfo a un Hilbert. Ninguno de los dos se demuestra aquí.

## Por qué la completitud es imprescindible: contraejemplos en espacios no completos

Cada teorema del capítulo supone que $X$ e $Y$ son completos. Los contraejemplos de abajo quitan, uno por uno, esa hipótesis, o la sobreyectividad, y muestran que la conclusión falla.

**Observación 6.19** (La galería: c₀₀ y la diagonal). $c_{00}$, las sucesiones con finitos términos no nulos y la norma $\|\cdot\|_\infty$, entró en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html) como el espacio que no es completo, y en el cap. 5 es donde falla Banach-Steinhaus. La diagonal $D_\lambda(x_n)=(\lambda_nx_n)$ en $\ell^2$ entró en el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html), con $\|D_\lambda\|=\sup|\lambda_n|$. Aquí se usa la de $\lambda_n=1/n$.

**Ejemplo 6.20** (una biyección acotada de c₀₀ cuya inversa no lo es). Sea $T:c_{00}\to c_{00}$, $Tx=(x_n/n)_n$, con la norma del supremo. $T$ es lineal, biyectivo (su inverso es $T^{-1}x=(nx_n)_n$, que también deja a $c_{00}$ dentro de $c_{00}$) y $\|Tx\|_\infty\le\|x\|_\infty$. Pero $T^{-1}e_n=ne_n$ con $\|e_n\|_\infty=1$: $T^{-1}$ no es acotado. Falla la inversa acotada porque ni el dominio ni el codominio son completos. Además $T^{-1}$ es un operador definido en todo $c_{00}$, lineal, no acotado y de **gráfico cerrado**, porque su gráfico es el de $T$ con las coordenadas cambiadas y $T$ es continua: falla el teorema del gráfico cerrado porque el dominio no es completo.

**Ejemplo 6.21** (la identidad de C[0, 1] en C[0, 1] con otra norma). La identidad $I:(C[0,1],\|\cdot\|_\infty)\to(C[0,1],\|\cdot\|_1)$ es lineal, biyectiva y acotada, porque $\|f\|_1\le\|f\|_\infty$. Su inversa no es acotada: $\|x^n\|_1=\tfrac1{n+1}\to0$ y $\|x^n\|_\infty=1$. El dominio es completo y el espacio de llegada no: la parte del teorema de la aplicación abierta que usa Baire sobre $Y$ falla. La identidad es sobre, pero no es una aplicación abierta.

**Ejemplo 6.22** (sin sobreyectividad no hay inversa acotada). En $\ell^2$, completo, sea $D=D_\lambda$ con $\lambda_n=1/n$: $Dx=(x_n/n)$. Es acotado ($\|D\|=1$) e inyectivo. Su imagen contiene a $c_{00}$, así que es densa, pero no es todo $\ell^2$: $y=(1/n)_n\in\ell^2$ solo vendría de $x=(1,1,1,\dots)\notin\ell^2$. $D$ no es sobre, y su inversa en la imagen no es acotada, porque $D^{-1}e_n=ne_n$. Por el [Corolario 6.6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-acotado-inferior), la imagen de $D$ no puede ser cerrada: si lo fuera, $D$ estaría acotado inferiormente. Con $X$ e $Y$ completos, se perdió la hipótesis «sobre». En la misma situación están el operador de Volterra $V$ y el desplazamiento derecho $S$, que son inyectivos y no sobre (a continuación).

**Ejemplo 6.23** (Volterra: inyectivo, imagen no cerrada, inversa no acotada). El operador de Volterra $(Vf)(x)=\int_0^xf$ del [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) es acotado en $C[0,1]$ ($\|V\|=1$) e inyectivo: si $Vf=0$, al derivar queda $f=0$. Su imagen es $\{g\in C^1[0,1]:\ g(0)=0\}$, que es densa en $\{g\in C[0,1]:\ g(0)=0\}$ (por Weierstrass) pero no es todo ese subespacio, porque hay continuas que se anulan en 0 y no son derivables; luego no es cerrada. La inversa, definida en la imagen, **es la derivada**, y no es acotada: $f_n=\cos(nx)$ cumple $\|f_n\|_\infty=1$ y $\|Vf_n\|_\infty=\|\operatorname{sen}(nx)/n\|_\infty\le1/n$. Por el [Corolario 6.6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-acotado-inferior), $V$ no está acotado inferiormente: otra vez los dos espacios son completos y falla la hipótesis «sobre». Es la derivada de la sección siguiente, vista desde el otro lado.

**Ejemplo 6.24** (el desplazamiento derecho: inyectivo, no sobre, con inversa acotada en la imagen). El desplazamiento derecho $S$ de $\ell^2$ (cap. 2) es inyectivo y no sobre ($e_1\notin\operatorname{im}S$), pero es una isometría, $\|Sx\|=\|x\|$: está acotado inferiormente con $c=1$, su imagen $\{x:\ x_1=0\}$ es cerrada y la inversa $S^{-1}:\operatorname{im}S\to\ell^2$ (el desplazamiento izquierdo restringido) es acotada, de norma 1. Contrasta con $D_\lambda$ y con $V$: ser inyectivo y no sobre no basta para que falle la inversa acotada; hace falta que la imagen no sea cerrada.

**Ejemplo 6.25** (la derivada en C¹[0, π]). Es la [Proposición 6.14](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-D-cerrado): gráfico cerrado, no acotada, dominio no completo con $\|\cdot\|_\infty$.

*Diagrama: **Contraejemplos sin completitud.** Una tabla con cuatro filas. Primera: $Tx=(x_n/n)$ en $c_{00}$ con el supremo, donde ni el dominio ni el codominio son completos, y la inversa no es acotada. Segunda: la identidad de $C[0,1]$ con el supremo en $C[0,1]$ con la norma de $L^1$, donde el codominio no es completo, y la inversa no es acotada. Tercera: $D$ en $C^1[0,\pi]$ con el supremo, con gráfico cerrado y no acotada porque el dominio no es completo. Cuarta: la diagonal $D_\lambda$ en $\ell^2$, donde los dos espacios son completos, pero $D_\lambda$ no es sobre y su inversa no es acotada.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#06-diagrama-10))

Una advertencia final. El axioma de elección da, en todo espacio normado de dimensión infinita, funcionales lineales no acotadas, definidas en todo el espacio (con una base de Hamel, [Lógica y conjuntos, cap. 12](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)). Si el espacio es de Banach, el teorema del gráfico cerrado dice que el gráfico de una tal funcional **no** es cerrado (un operador lineal definido en todo un Banach con gráfico cerrado es acotado): son funcionales que nadie puede escribir con una fórmula. Por eso en la práctica casi todos los operadores «no acotados» que aparecen, como la derivada, están definidos solo en un subespacio denso, que no es completo.

> **En la práctica.** **La inversa de un operador es lo que se calcula, y su norma es lo que importa.** Resolver $Ax=y$ con `numpy.linalg.solve` o `scipy.linalg.solve` tiene un error relativo que, en el peor caso, se multiplica por el número de condición $\|A\|\|A^{-1}\|$ (`numpy.linalg.cond`), que se calcula con los valores singulares ([Álgebra lineal avanzada, cap. 12](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html)). El teorema de la inversa acotada es la versión de dimensión infinita: si un problema $Tx=y$ tiene solución única entre espacios de Banach, la solución depende continuamente del dato, un requisito de problema **bien planteado en el sentido de Hadamard** (*well-posed*: hay solución, es única y depende continuamente del dato). Los métodos de elementos finitos (FEniCS, deal.II) prueban ese tipo de estimación en espacios de Sobolev con el teorema de Lax-Milgram, cuya conclusión es justamente una inversa acotada. En mecánica cuántica, la posición y el momento son operadores cerrados y no acotados, definidos solo en un subespacio denso de $L^2$: un operador cerrado definido en todo $L^2$ sería acotado, por el teorema del gráfico cerrado. En el asistente de demostración Lean, mathlib tiene el teorema de la aplicación abierta (`ContinuousLinearMap.isOpenMap`), la equivalencia que da la inversa (`ContinuousLinearEquiv.ofBijective`) y el del gráfico cerrado (`LinearMap.continuous_of_isClosed_graph`).

## Ejercicios

**Ejercicio 6.1** ★☆☆. Sea $T:c_{00}\to c_{00}$, $Tx=(x_n/n)$, con $\|\cdot\|_\infty$. Demuestra que es biyectivo y acotado con $\|T\|=1$, y que $T^{-1}$ no es acotado. ¿Qué hipótesis del teorema de la inversa acotada falla?

**Pista.** Para $\|T\|\ge1$, evalúa en $e_1$. Para $T^{-1}$, evalúa en $e_n$.

**Solución.** $\|Tx\|_\infty=\sup|x_n|/n\le\|x\|_\infty$, y $Te_1=e_1$, así que $\|T\|=1$. Es inyectivo ($x_n/n=0$ implica $x_n=0$) y sobre: dado $y\in c_{00}$, $x=(ny_n)$ tiene finitos términos no nulos y $Tx=y$. $T^{-1}e_n=ne_n$, de norma $n$ para $\|e_n\|=1$: $T^{-1}$ no es acotado. Faltan las dos completitudes: $c_{00}$ no es completo, ni como dominio ni como codominio.

**Ejercicio 6.2** ★☆☆. Calcula $\|P\|_2$ para el proyector de $\mathbb R^2$ sobre la recta $M=\{(t,0)\}$ a lo largo de $N=\{(t,t\sqrt3)\}$, que forma un ángulo de $60^\circ$ con $M$, y compara con la fórmula $1/\operatorname{sen}\theta$. ¿Qué ángulo $\theta$ da $\|P\|=10$?

**Pista.** Escribe $x=a(1,0)+b(1,\sqrt3)$ y despeja $a$ en términos de $x_1,x_2$.

**Solución.** $x_2=b\sqrt3$ y $x_1=a+b$, así que $a=x_1-x_2/\sqrt3$ y $P=\begin{pmatrix}1&-1/\sqrt3\\0&0\end{pmatrix}$. La norma es la de la fila: $\sqrt{1+1/3}=2/\sqrt3=1{,}1547$, y $1/\operatorname{sen}60^\circ=2/\sqrt3$. Para $\|P\|=10$: $\operatorname{sen}\theta=0{,}1$, $\theta=\arcsin0{,}1\approx5{,}74^\circ$.

**Ejercicio 6.3** ★☆☆. Para $A_\varepsilon=\begin{pmatrix}1&1\\1&1+\varepsilon\end{pmatrix}$, calcula $\det A_\varepsilon$ y $A_\varepsilon^{-1}$, y demuestra que $\|A_\varepsilon^{-1}\|_2=\|A_\varepsilon\|_2/\varepsilon$. Verifícalo con $\varepsilon=0{,}01$, donde la práctica da $\|A_\varepsilon\|_2=2{,}0050$ y $\|A_\varepsilon^{-1}\|_2=200{,}50$.

**Pista.** Los valores singulares $\sigma_1\ge\sigma_2$ de una matriz $2\times2$ cumplen $\sigma_1\sigma_2=|\det|$, con $\|A\|_2=\sigma_1$ y $\|A^{-1}\|_2=1/\sigma_2$.

**Solución.** $\det A_\varepsilon=(1+\varepsilon)-1=\varepsilon$ y $A_\varepsilon^{-1}=\frac1\varepsilon\begin{pmatrix}1+\varepsilon&-1\\-1&1\end{pmatrix}$. Como $\sigma_2=\varepsilon/\sigma_1$, resulta $\|A_\varepsilon^{-1}\|_2=1/\sigma_2=\sigma_1/\varepsilon=\|A_\varepsilon\|_2/\varepsilon$. Con $\varepsilon=0{,}01$: $2{,}0050/0{,}01=200{,}50$. Como $\|A_\varepsilon\|_2\to2$, $\|A_\varepsilon^{-1}\|_2\approx2/\varepsilon$ y el número de condición es $\approx4/\varepsilon$.

**Ejercicio 6.4** ★★☆. Demuestra que $\ell^1$ con $\|\cdot\|_1$ y con $\|\cdot\|_\infty$ da dos normas no equivalentes, y explica por qué esto no contradice la [Proposición 6.7](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-normas-comparables), que se aplica a dos normas completas comparables.

**Pista.** $\|x\|_\infty\le\|x\|_1$. Prueba con $x=(1,\dots,1,0,\dots)$ con $n$ unos. ¿Es completo $(\ell^1,\|\cdot\|_\infty)$? Piensa en $c_{00}\subset\ell^1$.

**Solución.** Las normas son comparables ($\|x\|_\infty\le\|x\|_1$) y no equivalentes: con $n$ unos, $\|x\|_1=n$ y $\|x\|_\infty=1$. Como $(\ell^1,\|\cdot\|_1)$ es completo, la proposición implica que $(\ell^1,\|\cdot\|_\infty)$ no lo es. Se ve directamente: $x^{(k)}=(1,\tfrac12,\dots,\tfrac1k,0,\dots)\in\ell^1$ cumple $\|x^{(k)}-x^{(m)}\|_\infty\le\tfrac1{k+1}$ para $m>k$, es de Cauchy para $\|\cdot\|_\infty$ y converge a $(1/n)_n\notin\ell^1$. No hay contradicción: la proposición pide las dos normas completas.

**Ejercicio 6.5** ★★☆. Sea $D$ la derivada en $C^1[0,\pi]$ con $\|\cdot\|_\infty$ (la [Proposición 6.14](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-D-cerrado)). Demuestra que con la norma $\|f\|_{C^1}=\|f\|_\infty+\|f'\|_\infty$ el espacio es completo y $D$ es acotado, de norma 1.

**Pista.** Una sucesión de Cauchy para $\|\cdot\|_{C^1}$ lo es para $f_n$ y para $f_n'$. Usa la completitud de $C[0,\pi]$ y el argumento de la demostración de la proposición.

**Solución.** Si $(f_n)$ es de Cauchy en $\|\cdot\|_{C^1}$, también lo son $(f_n)$ y $(f_n')$ en $C[0,\pi]$, y convergen uniformemente a $f$ y $g$. Por el argumento de la proposición, $f\in C^1$ y $f'=g$, y entonces $\|f_n-f\|_{C^1}=\|f_n-f\|_\infty+\|f_n'-g\|_\infty\to0$: el espacio es completo. Además $\|Df\|_\infty=\|f'\|_\infty\le\|f\|_{C^1}$, así que $\|D\|\le1$. Con $f_k=\operatorname{sen}(kx)/k$ se tiene $\|f_k'\|_\infty=1$ y $\|f_k\|_{C^1}=1+\tfrac1k$, de modo que el cociente tiende a 1 y $\|D\|=1$.

**Ejercicio 6.6** ★★☆. Sea $X$ de Banach, $M,N$ subespacios cerrados con $X=M\oplus N$. Demuestra que existe $c>0$ con $\|m+n\|\ge c\,\|m\|$ para todo $m\in M$ y $n\in N$. Interprétalo para dos rectas de $\mathbb R^2$ con ángulo $\theta$.

**Pista.** $m=P(m+n)$.

**Solución.** Por el [Teorema 6.15](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-proyector), $P$ es acotado y $m=P(m+n)$ da $\|m\|\le\|P\|\|m+n\|$; sirve $c=1/\|P\|$. En $\mathbb R^2$, $c=\operatorname{sen}\theta$: la suma de dos vectores de $M$ y $N$ no puede ser mucho más corta que el de $M$, pero con $\theta$ chico puede serlo por un factor $\operatorname{sen}\theta$.

**Ejercicio 6.7** ★★★. Sea $T:X\to Y$ lineal entre espacios de Banach tal que $f\circ T$ es continua para toda $f\in Y^*$. Demuestra que $T$ es acotado.

**Pista.** Gráfico cerrado. Para identificar $y$ con $Tx$ usa que el dual separa puntos (Hahn-Banach, [cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html)).

**Solución.** Sea $x_n\to x$ y $Tx_n\to y$. Para $f\in Y^*$, $f(Tx_n)\to f(y)$ por la continuidad de $f$, y $f(Tx_n)\to f(Tx)$ por la continuidad de $f\circ T$. Entonces $f(y-Tx)=0$ para toda $f\in Y^*$, y por Hahn-Banach $y=Tx$. El gráfico es cerrado, y el [Teorema 6.11](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-grafico-cerrado) hace a $T$ acotado.

**Ejercicio 6.8** ★★★. Demuestra que en $\ell^2$ el operador $D=D_\lambda$ con $\lambda_n=1/n$ tiene imagen densa y no cerrada, y que la inversa $D^{-1}:\operatorname{im}D\to\ell^2$ tiene gráfico cerrado pero no es acotada. ¿Por qué no contradice el teorema del gráfico cerrado?

**Pista.** $c_{00}\subseteq\operatorname{im}D$. Para el gráfico: es el gráfico de $D$ con las coordenadas cambiadas.

**Solución.** $c_{00}\subseteq\operatorname{im}D$ y $c_{00}$ es denso en $\ell^2$, así que la imagen es densa; no es todo $\ell^2$ (por el [Ejemplo 6.22](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html#af06-ce-Dlambda)) y entonces no es cerrada. $D^{-1}y=(ny_n)$ en $\operatorname{im}D$ tiene gráfico $\{(Dx,x)\}$, cerrado porque $D$ es continua; no es acotado porque $D^{-1}e_n=ne_n$. El teorema exige que el dominio, aquí $\operatorname{im}D$, sea de Banach, y no lo es (un subespacio denso propio de un Banach nunca es completo).

## Con la IA

### Prompt para la IA: Ponme a prueba con operadores inversos

```
Dame un operador lineal entre espacios de sucesiones o de funciones (diagonales, desplazamientos, integrales, la derivada, con la norma que tú elijas). Yo diré si es inyectivo, sobre, acotado, y si su inversa es acotada, y qué teorema del capítulo uso o qué hipótesis falla. Corrige cada paso y, si me equivoco, dame una sucesión concreta que muestre el error.
```

### Prompt para la IA: Revisa mi demostración con el gráfico cerrado

```
Te voy a pasar una demostración de que un operador entre espacios de Banach es acotado usando el teorema del gráfico cerrado. Revisa que los dos espacios sean completos, que yo haya supuesto que $Tx_n$ converge antes de concluir que el límite es $Tx$, y que no use la continuidad del operador, que es lo que quiero probar. Señala el primer error sin darme la demostración correcta.
```

## La idea clave

La aplicación abierta es Baire aplicado a la imagen de una bola: si el operador es sobre y los dos espacios son completos, la imagen de la bola unidad contiene una bola alrededor del 0. De ahí se obtiene que la inversa de una biyección continua es continua, que dos normas completas comparables son equivalentes, y que para probar la continuidad de un operador basta ver que su gráfico es cerrado, con lo cual solo hay que comprobar el límite cuando $Tx_n$ ya converge. Sin completitud, las biyecciones de $c_{00}$ y de $C[0,1]$ con otra norma, o la derivada con la norma del supremo, rompen los tres. **Entre espacios de Banach, las biyecciones lineales continuas son homeomorfismos: la completitud da la continuidad de la inversa.**

## Pruébate

### Pruébate

- **¿Qué dice el teorema de la aplicación abierta?**
  Respuesta: Si $T\in L(X,Y)$ es sobre y $X$, $Y$ son de Banach, $T$ lleva abiertos en abiertos; la imagen de la bola unidad contiene una bola alrededor de 0.
- **¿Qué teorema de este capítulo usa Baire y cuál usa la completitud de $X$ para sumar una serie?**
  Respuesta: El de la aplicación abierta usa los dos: Baire con $Y$ completo y la serie $\sum x_k$ con $X$ completo.
- **¿Por qué la identidad de $(C[0,1],\|\cdot\|_\infty)$ en $(C[0,1],\|\cdot\|_1)$ no tiene inversa acotada?**
  Respuesta: Porque $\|x^n\|_1=1/(n+1)\to0$ y $\|x^n\|_\infty=1$; el espacio de llegada no es completo.
- **¿Por qué la derivada en $C^1[0,\pi]$ con $\|\cdot\|_\infty$ tiene gráfico cerrado y no es acotada, sin contradecir el teorema?**
  Respuesta: Porque el dominio $(C^1,\|\cdot\|_\infty)$ no es completo.
- **¿Cuánto vale la norma del proyector de $\mathbb R^2$ sobre una recta a lo largo de otra con ángulo $\theta$?**
  Respuesta: $1/\operatorname{sen}\theta$: $1{,}4142$ a $45^\circ$ y $57{,}30$ a $1^\circ$.
- **¿Qué pasa con el número de condición de $A_\varepsilon$ cuando $\varepsilon\to0$?**
  Respuesta: Crece como $4/\varepsilon$: cada inversa está acotada, pero no hay una cota común.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un operador cerrado y densamente definido, y por qué la posición y el momento de la mecánica cuántica son de ese tipo y no acotados?
   Pista: busca «closed densely defined operator quantum mechanics unbounded observable».
2. ¿Qué enuncia el teorema de Lax-Milgram y cómo se apoya en la inversa acotada para resolver ecuaciones en derivadas parciales?
   Pista: busca «Lax-Milgram theorem weak formulation bounded inverse».
3. ¿Cómo se demuestra que $c_0$ no está complementado en $\ell^\infty$ (Phillips, 1940)?
   Pista: busca «c_0 not complemented in l infinity Phillips theorem».
4. ¿Existen espacios de Banach con muy pocos subespacios complementados (indescomponibles), en el otro extremo del teorema de Lindenstrauss y Tzafriri?
   Pista: busca «hereditarily indecomposable Banach space Gowers Maurey».
5. ¿Existe un modelo de ZF (*Zermelo-Fraenkel*, la teoría de conjuntos sin el axioma de elección), en el que toda funcional lineal sobre un espacio de Banach sea continua?
   Pista: busca «Solovay model all linear functionals continuous Banach space».

## Para saber más

### Para saber más

- [Open mapping theorem (functional analysis)](https://en.wikipedia.org/wiki/Open_mapping_theorem_%28functional_analysis%29) · el teorema de la aplicación abierta y sus variantes, en inglés
- [Closed graph theorem](https://en.wikipedia.org/wiki/Closed_graph_theorem) · el teorema del gráfico cerrado y sus generalizaciones, en inglés
- [Bounded inverse theorem](https://en.wikipedia.org/wiki/Bounded_inverse_theorem) · la inversa acotada, en inglés
- [Complemented subspace](https://en.wikipedia.org/wiki/Complemented_subspace) · subespacios complementados y proyectores, en inglés
- [Banach–Schauder theorem](https://en.wikipedia.org/wiki/Banach%E2%80%93Schauder_theorem) · el nombre con que se conoce a la aplicación abierta, en inglés
- [Condition number](https://en.wikipedia.org/wiki/Condition_number) · el número de condición de una matriz, en inglés
- [numpy.linalg.cond](https://numpy.org/doc/stable/reference/generated/numpy.linalg.cond.html) · la función de NumPy que calcula el número de condición, en inglés
- [Mathlib: Banach](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/Normed/Operator/Banach.html) · los teoremas de la aplicación abierta y del gráfico cerrado en Lean, en inglés

---

# El espacio dual topológico

*Una funcional es una regla que mide un vector con un número. En dimensión finita, las reglas lineales son todas continuas y el dual de ℝⁿ vuelve a ser ℝⁿ. En dimensión infinita hay lineales que no se pueden usar, y el dual topológico se calcula espacio por espacio: el de ℓᵖ es ℓ^q, el de c₀ y el de c son ℓ¹, el de Lᵖ es L^q, y el de ℓ^∞ es algo mayor que ℓ¹. Este capítulo lo demuestra, define el bidual y la inyección canónica, y separa a los espacios reflexivos, donde el dual del dual es el espacio mismo, de los que no lo son.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) apareció un caso particular de operador: los que llegan al cuerpo de escalares. Este capítulo se dedica a ellos. Dar un vector de un espacio normado es dar sus infinitas «medidas»: los números que le asignan todas las reglas lineales y continuas. Cuáles son esas reglas, para cada espacio de la galería, y qué pasa si se vuelve a medir las reglas (el bidual), es el tema de lo que sigue. La pregunta de fondo es siempre la del curso: qué cosa de $\mathbb R^n$ sobrevive, qué hipótesis nueva hace falta y qué contraejemplo aparece si se quita.

## El dual topológico frente al dual algebraico (este último está en Álgebra lineal avanzada)

> **Imagínalo así.** Una funcional es una regla de medir: a cada vector le da un número, y respeta las sumas y los múltiplos. Una regla **continua** es una regla de la que uno se puede fiar: si dos vectores casi coinciden, sus medidas casi coinciden. El dual algebraico reúne todas las reglas que respetan la suma; el dual topológico, solo las que además no se disparan. En $\mathbb R^3$ todas se portan bien. En un espacio de funciones, una regla puede dar la medida «mil» a un vector de longitud uno.

Sea $X$ un espacio normado sobre $\mathbb K=\mathbb R$ o $\mathbb C$. Una **funcional** (*functional*) es una aplicación lineal $f:X\to\mathbb K$. Su valor en $x$ se escribe $f(x)$ o también $\langle x,f\rangle$, con el vector primero: es el emparejamiento (*pairing*) entre el espacio y su dual.

**Definición 7.1** (dual algebraico y dual topológico). El **dual algebraico** (*algebraic dual*) de $X$ es el espacio de todas las funcionales lineales $X\to\mathbb K$, sin ninguna condición más; se estudia en [Álgebra lineal avanzada, cap. 1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html). El **dual topológico** (*topological dual*, o simplemente dual) es

$$
X^*=L(X,\mathbb K)=\{f:X\to\mathbb K\ \text{lineal y continua}\},\qquad \|f\|=\sup\{|f(x)|:\ \|x\|\le1\},\tag{7.1}
$$

con la norma de operador del [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html). Por «continua» se entiende acotada: ambas cosas son lo mismo para una lineal, como se vio allí. En este curso $X^*$ es siempre el topológico, y $X'$ no se usa.

Como $\mathbb K$ es completo, el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) da de regalo que **$X^*$ es de Banach aunque $X$ no lo sea**. Que no haya más funcionales que las continuas es un fenómeno de dimensión finita.

*Diagrama: **Dos duales, uno dentro del otro.** Un rectángulo grande, «dual algebraico: todas las funcionales lineales», y dentro de él un rectángulo azul, «dual topológico $X^*$: las lineales y continuas». En el azul, dos ejemplos: $f(x)=\sum x_n/2^n$ en $c_0$ y la evaluación de la primera coordenada. Fuera del azul y dentro del grande, un punto naranja: $f(x)=\sum n\,x_n$ en las sucesiones finitas con el supremo, con $f(e_n)=n$ y $\|e_n\|=1$: es lineal y no acotada. A la derecha, tres recuadros: en dimensión finita los dos duales coinciden, en dimensión infinita la inclusión es estricta, y para $f\ne0$ ser continua equivale a tener núcleo cerrado.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-1))

**Proposición 7.2** (una funcional es continua si y solo si su núcleo es cerrado). Sea $f:X\to\mathbb K$ lineal y no nula. Entonces $f$ es continua si y solo si $\ker f$ es cerrado.

**Demostración · [Proposición 7.2](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-nucleo-cerrado).** (⇒) $\ker f=f^{-1}(\{0\})$ es la preimagen de un cerrado por una continua. (⇐) Sea $x_0$ con $f(x_0)=1$ (existe, escalando). Como $x_0\notin\ker f$, que es cerrado, hay $r>0$ con $B(x_0,r)\cap\ker f=\varnothing$. Afirmo que $|f(u)|<1$ si $\|u\|<r$. Si no, hay $u$ con $\|u\|<r$ y $|f(u)|\ge1$; el vector $v=x_0-u/f(u)$ cumple $f(v)=1-1=0$, o sea $v\in\ker f$, y $\|x_0-v\|=\|u\|/|f(u)|<r$: contradice $B(x_0,r)\cap\ker f=\varnothing$. Luego $|f(u)|<1$ en la bola de radio $r$ y, por homogeneidad, $|f(x)|\le\|x\|/r$ para todo $x$: $f$ es acotada. $\blacksquare$

∎

Dimensión finita: si $\dim X=n$, el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) demostró que toda lineal es continua, así que los dos duales coinciden, y para $\ell^p_n$ ($\mathbb R^n$ con la norma $p$) la igualdad de Hölder del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html) dice que $(\ell^p_n)^*=\ell^q_n$ con $\tfrac1p+\tfrac1q=1$. En dimensión infinita, la inclusión es estricta.

**Observación 7.3** (en dimensión infinita el dual algebraico es estrictamente mayor). Sea $X$ normado de dimensión infinita. Por el lema de Zorn ([Lógica y conjuntos, cap. 12](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)) tiene una base de Hamel (*Hamel basis*: una base algebraica, con combinaciones finitas); dividiendo cada elemento por su norma, una base de vectores unitarios. Elige $b_1,b_2,\dots$ distintos de ella y define $f(b_n)=n$ y $f=0$ en el resto de la base, extendida linealmente. Entonces $|f(b_n)|=n$ con $\|b_n\|=1$, y $f$ no está acotada. Sin Zorn se ve en un caso concreto: en $c_{00}$ con el supremo, $f(x)=\sum n\,x_n$ da $f(e_n)=n$. El [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html) vuelve sobre $c_{00}$: las funcionales $f_n(x)=n\,x_n$ están acotadas en cada punto y no uniformemente, porque falta la completitud.

Que el dual topológico no sea vacío ni trivial, y que baste para distinguir vectores, es el contenido de Hahn-Banach: para cada $x\ne0$ hay $f\in X^*$ con $\|f\|=1$ y $f(x)=\|x\|$ ([cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html)). Todo lo que sigue es calcular $X^*$ para los espacios de la galería.

## El dual de ℓᵖ es ℓ^q, con 1/p + 1/q = 1

**Observación 7.4** (La galería). $\ell^p$ ($1\le p\le\infty$) son las sucesiones con $\sum|x_n|^p<\infty$, y $\ell^\infty$ las acotadas; entraron en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html). Aquí vuelven como protagonistas: cada $\ell^p$ con $p<\infty$ tiene por dual otro $\ell^q$.

Cada sucesión $y$ define una regla sobre las sucesiones $x$: sumar los productos coordenada a coordenada. El teorema dice que, para $p$ finito, no hay más reglas.

**Teorema 7.5** (el dual de ℓᵖ). Sea $1\le p<\infty$ y $q$ el exponente conjugado ($q=\infty$ si $p=1$). Para cada $y\in\ell^q$,

$$
f_y(x)=\sum_{n=1}^\infty x_n\,y_n\tag{7.2}
$$

define $f_y\in(\ell^p)^*$ con $\|f_y\|=\|y\|_q$, y toda $f\in(\ell^p)^*$ es de esta forma, con un único $y$. Es decir, $(\ell^p)^*=\ell^q$ isométricamente (*isometrically*: por una biyección lineal que conserva la norma), y $y_n=f(e_n)$.

La demostración tiene tres pasos, que se repetirán en el capítulo: la desigualdad que prueba que $f_y$ está bien definida y es continua, el vector que la alcanza y da la igualdad de normas, y la lectura de las coordenadas de una $f$ cualquiera para ver que viene de un $y$.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-lp).** *Cota.* Por la desigualdad de Hölder del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), $\sum|x_ny_n|\le\|x\|_p\|y\|_q$: la serie [(7.2)](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#eq:af07-fy) converge absolutamente, $f_y$ es lineal y $\|f_y\|\le\|y\|_q$. La aplicación $y\mapsto f_y$ es lineal.

*Igualdad de normas.* Si $p=1$, $|y_n|=|f_y(e_n)|\le\|f_y\|$ para cada $n$, así que $\|y\|_\infty\le\|f_y\|$. Si $1<p<\infty$ y $y\ne0$, sea $x_n=|y_n|^{q-1}\operatorname{sgn}y_n$. Como $(q-1)p=q$, $\sum|x_n|^p=\sum|y_n|^q=\|y\|_q^q$: $x\in\ell^p$ con $\|x\|_p=\|y\|_q^{q/p}$, y $f_y(x)=\sum|y_n|^q=\|y\|_q^q$. Entonces $\|f_y\|\ge\|y\|_q^q/\|y\|_q^{q/p}=\|y\|_q^{q-q/p}=\|y\|_q$, pues $q-q/p=q(1-1/p)=1$.

*Todo viene de un $y$.* Sea $f\in(\ell^p)^*$ y $y_n=f(e_n)$. Primero, $y\in\ell^q$ con $\|y\|_q\le\|f\|$. Si $p=1$ es $|y_n|\le\|f\|\,\|e_n\|_1=\|f\|$. Si $1<p<\infty$, sea $x^N$ el vector con $x^N_n=|y_n|^{q-1}\operatorname{sgn}y_n$ para $n\le N$ y $0$ después. Por linealidad, $f(x^N)=\sum_{n\le N}y_n x^N_n=\sum_{n\le N}|y_n|^q$, y por continuidad

$$
\sum_{n\le N}|y_n|^q=f(x^N)\le\|f\|\,\|x^N\|_p=\|f\|\Big(\sum_{n\le N}|y_n|^q\Big)^{1/p}.\tag{7.3}
$$

Dividiendo (si la suma no es cero), $\big(\sum_{n\le N}|y_n|^q\big)^{1/q}\le\|f\|$ para todo $N$, y al hacer $N\to\infty$, $\|y\|_q\le\|f\|$.

Ahora $f$ y $f_y$ coinciden en cada $e_n$ y por linealidad en $c_{00}$, las sucesiones finitas. Ese subespacio es denso en $\ell^p$ cuando $p<\infty$: $\|x-(x_1,\dots,x_N,0,\dots)\|_p^p=\sum_{n>N}|x_n|^p\to0$. Dos funciones continuas que coinciden en un denso son iguales: $f=f_y$. La unicidad de $y$ viene de $y_n=f(e_n)$. $\blacksquare$

∎

En el caso complejo la misma prueba vale con el emparejamiento bilineal $\sum x_ny_n$ y el vector $x_n=|y_n|^{q-1}\overline{\operatorname{sgn}y_n}$, donde $\operatorname{sgn}z=z/|z|$. La hipótesis $p<\infty$ se usó una sola vez, en la densidad de $c_{00}$, y es la que falla para $\ell^\infty$ (sección 5). Con $p=q=2$ se recupera lo esperable: $\ell^2$ es su propio dual, lo que en el [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html) será el teorema de Riesz-Fréchet.

> **Laboratorio interactivo: Funcionales en ℓᵖ: elige una sucesión y en ℓ^q y mira la funcional que define, su norma y el vector donde la alcanza**
>
> Los diez primeros términos de $y=(1/n)$ definen $f_y$ sobre $\ell^p$ (aquí $\mathbb R^{10}$ con la norma $p$). Arrastra las barras azules para cambiar $y$ o elige la coordenada y su valor con los deslizadores, y mueve el exponente $p$ entre $1$ e $\infty$. La barra verde es el vector $x^*$ de norma $1$ donde $f_y$ alcanza su norma, y debajo se ven los productos $x_iy_i$, que suman $\|y\|_q$. Pulsa «Otro x al azar» para comparar con un vector cualquiera de norma $1$, que siempre da menos. Con $p=2$ la lectura da $\|y\|_2=1{,}244897$.
>
> Arrastra las barras azules hacia arriba o hacia abajo (también con el dedo), o elige la coordenada y su valor con los deslizadores. Aquí ℓ^p se corta en diez coordenadas: es ℝ¹⁰ con la norma p.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-lab-1

*Diagrama: **La demostración de que el dual de $\ell^p$ es $\ell^q$.** Seis casillas verticales unidas por flechas. «Cada $y\in\ell^q$ define $f_y(x)=\sum x_ny_n$»; «Hölder: $|f_y(x)|\le\|y\|_q\|x\|_p$, luego $\|f_y\|\le\|y\|_q$»; «el $x_n=|y_n|^{q-1}\operatorname{sgn}y_n$ normalizado da igualdad»; «dada $f$, $y_n=f(e_n)$ y los $x^N$ truncados dan $y\in\ell^q$»; «$f=f_y$ en $c_{00}$, denso si $p<\infty$»; «$\Phi$ es isometría sobreyectiva». Al costado, en gris, el nombre de cada paso, con «la densidad pide $p$ finito».* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-2))

*Diagrama: **El vector que alcanza la norma de la funcional.** Tres paneles para $y=(1/n)_{n\le10}$ y $p=1{,}5$, $2$ y $4$. En cada uno, diez pares de barras: la azul es $y_n$ y la verde es $x^*_n$, proporcional a $y_n^{q-1}$ y de norma $p$ igual a $1$. Debajo, $\langle x^*,y\rangle=\|y\|_q$: $1{,}0619$, $1{,}2449$ y $1{,}8256$. Con $p$ chico, $x^*$ se concentra en las primeras coordenadas; con $p$ grande se parece más a $y$ entero.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-3))

La geometría detrás del teorema se ve ya en el plano. La bola unitaria de $\ell^q_2$ es la «bola dual» de la de $\ell^p_2$: una funcional de norma $1$ es un punto de esa bola, y $\|x\|_p=\max\{f(x):\ \|f\|_q\le1\}$ es el valor donde la recta $f(x)=c$ deja de cortar la bola dual. Los lados planos de una bola son vértices de la otra.

*Diagrama: **Bolas duales en el plano.** Tres filas, cada una con la bola unitaria de $\ell^p_2$ a la izquierda y la de $\ell^q_2$ a la derecha: el rombo y el cuadrado ($p=1$, $q=\infty$), el círculo y el círculo ($p=2$), el cuadrado y el rombo ($p=\infty$, $q=1$). En cada una, un vector $x$ sobre el borde izquierdo y, a la derecha, la recta de soporte $\langle x,f\rangle=\|x\|$ que toca la bola dual en la funcional $f^*$ que alcanza la norma: un vértice cuando $x$ está en un lado plano, un punto único cuando la bola es redonda.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-4))

### Práctica (en la terminal): Una funcional alcanza su norma en un vector que se calcula

Vas a construir, en $\mathbb R^{1000}$, el vector $x^*$ de la demostración, comprobar que $\langle x^*,y\rangle=\|y\|_q$ con $\|x^*\|_p=1$ y compararlo con cinco mil vectores unitarios al azar. Trabaja en la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `dualidad_lp.py` y ejecútalo con `python dualidad_lp.py`.

```
"""Dualidad en l^p: sup |<x, y>| sobre ||x||_p <= 1 coincide con ||y||_q.

Uso: python dualidad_lp.py
"""
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(2026)
n = 1000
y = rng.standard_normal(n)

def norma(v, p):
    return np.abs(v).max() if np.isinf(p) else (np.abs(v) ** p).sum() ** (1 / p)

def x_optimo(y, p):
    """El vector de norma p igual a 1 que alcanza el supremo."""
    if p == 1:
        x = np.zeros_like(y)
        i = np.abs(y).argmax()
        x[i] = np.sign(y[i])
        return x
    if np.isinf(p):
        return np.sign(y)
    q = p / (p - 1)
    x = np.sign(y) * np.abs(y) ** (q - 1)
    return x / norma(x, p)

print(f"{'p':>5} {'q':>6} {'||y||_q':>10} {'<x*,y>':>10} {'||x*||_p':>9} {'mejor al azar':>14}")
fig, ejes = plt.subplots(1, 3, figsize=(9, 3), sharey=True)
for eje, p in zip(ejes, (1.5, 2.0, 4.0)):
    q = p / (p - 1)
    xs = rng.standard_normal((5000, n))
    xs /= np.linalg.norm(xs, ord=p, axis=1)[:, None]
    valores = xs @ y
    xo = x_optimo(y, p)
    print(f"{p:5.1f} {q:6.3f} {norma(y, q):10.4f} {xo @ y:10.4f} {norma(xo, p):9.4f} {np.abs(valores).max():14.4f}")
    eje.hist(valores, bins=60, color="tab:blue", alpha=0.7)
    eje.axvline(norma(y, q), color="tab:green", lw=2, label="||y||_q")
    eje.set_title(f"p = {p}, q = {q:.2f}")
    eje.set_xlabel("<x, y> con ||x||_p = 1")
ejes[0].legend()
fig.tight_layout()
plt.savefig("dualidad_lp.png")
plt.show()

for p in (1.0, np.inf):
    q = np.inf if p == 1 else 1.0
    xo = x_optimo(y, p)
    print(f"p = {p}: ||y||_q = {norma(y, q):.4f}, <x*,y> = {xo @ y:.4f}, ||x*||_p = {norma(xo, p):.4f}")
```

2. Cambia la lista de exponentes o el tamaño `n` y vuelve a correrlo. En esta máquina, la salida fue:

```
    p      q    ||y||_q     <x*,y>  ||x*||_p  mejor al azar
  1.5  3.000    12.1080    12.1080    1.0000         1.3856
  2.0  2.000    32.5927    32.5927    1.0000         3.9077
  4.0  1.333   158.8609   158.8609    1.0000        16.9761
p = 1.0: ||y||_q = 3.7474, <x*,y> = 3.7474, ||x*||_p = 1.0000
p = inf: ||y||_q = 817.3474, <x*,y> = 817.3474, ||x*||_p = 1.0000
```

**Qué observar:** el $x^*$ construido con la fórmula de la demostración, $|y_n|^{q-1}$ con el signo de $y_n$, alcanza exactamente la norma $\|y\|_q$ con $\|x^*\|_p=1$ para cada $p$, incluidos los extremos $p=1$ (un solo vector canónico) y $p=\infty$ (el vector de signos). Entre cinco mil vectores unitarios al azar, el mejor queda muy por debajo: en $\mathbb R^{1000}$ una dirección al azar es casi ortogonal a $y$, y por eso el máximo hay que construirlo y no buscarlo.

## El dual de c₀ y el dual de c son ℓ¹

**Observación 7.6** (La galería). $c$ y $c_0$ son las sucesiones convergentes y las que van a $0$, con $\|\cdot\|_\infty$; entraron en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html) como los espacios de Banach intermedios entre $\ell^p$ y $\ell^\infty$. $c_{00}$, las que tienen finitos términos no nulos, es su subespacio denso no completo: aquí es el lugar donde se comparan $f$ y $f_y$.

El paso de densidad del teorema anterior pide $p<\infty$ y falla para $\ell^\infty$; se verá cuánto en la sección 5. Antes, los dos espacios que viven dentro de $\ell^\infty$ y donde sí funciona, con un dual de exponente $q=1$.

**Teorema 7.7** (el dual de c₀). La aplicación $y\mapsto f_y$, $f_y(x)=\sum x_ny_n$, es una isometría de $\ell^1$ sobre $c_0^*$. Es decir, $c_0^*=\ell^1$.

**Demostración · [Teorema 7.7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-c0).** *Cota.* Para $y\in\ell^1$ y $x\in c_0$, $|f_y(x)|\le\sum|x_n||y_n|\le\|x\|_\infty\|y\|_1$: $f_y\in c_0^*$ con $\|f_y\|\le\|y\|_1$.

*Igualdad.* Sea $x^N=(\operatorname{sgn}y_1,\dots,\operatorname{sgn}y_N,0,0,\dots)$, que está en $c_0$ con $\|x^N\|_\infty\le1$. Entonces $f_y(x^N)=\sum_{n\le N}|y_n|$, que tiende a $\|y\|_1$ cuando $N\to\infty$: $\|f_y\|\ge\|y\|_1$.

*Sobre.* Sea $f\in c_0^*$ y $y_n=f(e_n)$. Con los mismos $x^N$, $\sum_{n\le N}|y_n|=f(x^N)\le\|f\|$ para todo $N$, así que $y\in\ell^1$ con $\|y\|_1\le\|f\|$. Las funcionales $f$ y $f_y$ coinciden en $c_{00}$, que es denso en $c_0$: la cola $\sup_{n>N}|x_n|$ de una sucesión que va a $0$ tiende a $0$. Por continuidad, $f=f_y$. $\blacksquare$

∎

*Diagrama: **La demostración de que el dual de $c_0$ es $\ell^1$.** Seis casillas verticales. «$y\in\ell^1$ define $f_y$ y $|f_y(x)|\le\|x\|_\infty\|y\|_1$»; «los vectores de signos truncados $x^N\in c_0$ dan $f_y(x^N)=\sum_{n\le N}|y_n|\to\|y\|_1$»; «dada $f$, $y_n=f(e_n)$ y $\sum_{n\le N}|y_n|=f(x^N)\le\|f\|$, luego $y\in\ell^1$»; «$f=f_y$ en $c_{00}$, denso en $c_0$»; «$c_0^*=\ell^1$»; y, enlazada, «como $(\ell^1)^*=\ell^\infty$, $c_0^{**}=\ell^\infty$». Al costado, «se alcanza solo en el límite» y «las colas van a $0$: eso es $c_0$».* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-5))

> **Laboratorio interactivo: ℓ¹ como dual de c₀: elige y en ℓ¹ y mira la funcional que define sobre c₀, con las sucesiones de signos truncadas que se acercan a su norma sin alcanzarla nunca**
>
> Elige una sucesión $y$ de $\ell^1$ (por defecto $y_n=1/n^2$, de suma $\pi^2/6=1{,}644934$), con su signo, y sube $N$. Arriba, los puntos verdes son el vector $x^N$ de signos truncado en $N$, que está en $c_0$ y tiene norma $1$. Abajo, los puntos azules son las sumas parciales $\sum_{n\le N}|y_n|=f_y(x^N)$, que suben hacia la recta verde $\|y\|_1$ y dejan un hueco naranja. Con infinitos términos no nulos el hueco nunca se cierra: ningún vector de $c_0$ alcanza la norma. Elige la sucesión finita y el hueco se anula en $N=5$.
>
> El vector xᴺ = (sgn y₁, …, sgn y_N, 0, 0, …) está en c₀ y tiene norma 1. Sube N: f_y(xᴺ) es la suma parcial, que se acerca a la norma de la funcional pero, si y tiene infinitos términos no nulos, nunca la alcanza.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-lab-2

Ahora $c$, el espacio de las sucesiones convergentes. Es de dimensión «uno más» que $c_0$: toda $x\in c$ es una constante, su límite, más una sucesión de $c_0$.

**Teorema 7.8** (el dual de c). Para $y\in\ell^1$ sea

$$
g_y(x)=y_1\lim_{n}x_n+\sum_{n=1}^\infty y_{n+1}\,x_n,\qquad x\in c.\tag{7.4}
$$

Entonces $y\mapsto g_y$ es una isometría de $\ell^1$ sobre $c^*$. Es decir, $c^*=\ell^1$, con el límite como una coordenada más.

**Demostración · [Teorema 7.8](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-c).** *Cota.* Sea $L=\lim x_n$. Como $|L|\le\|x\|_\infty$ y $|x_n|\le\|x\|_\infty$, $|g_y(x)|\le\big(|y_1|+\sum|y_{n+1}|\big)\|x\|_\infty=\|y\|_1\|x\|_\infty$.

*Igualdad.* Para $N$ dado, sea $x^N_n=\operatorname{sgn}y_{n+1}$ si $n\le N$ y $x^N_n=\operatorname{sgn}y_1$ si $n>N$. Es convergente con límite $\operatorname{sgn}y_1$ y norma $\le1$, y $g_y(x^N)=|y_1|+\sum_{n\le N}|y_{n+1}|+\operatorname{sgn}y_1\sum_{n>N}y_{n+1}$. El último término tiende a $0$ y la suma a $\|y\|_1$: $\|g_y\|=\|y\|_1$.

*Sobre.* Sea $f\in c^*$ y $\mathbb 1=(1,1,1,\dots)\in c$. La restricción de $f$ a $c_0$ está en $c_0^*=\ell^1$, así que $\sum|f(e_n)|<\infty$ y $f(z)=\sum f(e_n)z_n$ para $z\in c_0$. Pon $y_{n+1}=f(e_n)$ y $y_1=f(\mathbb 1)-\sum_nf(e_n)$, de modo que $y\in\ell^1$. Para $x\in c$ con límite $L$, $x-L\mathbb 1\in c_0$ y $f(x-L\mathbb 1)=\sum f(e_n)(x_n-L)$. Entonces

$$
f(x)=Lf(\mathbb 1)+\sum_nf(e_n)(x_n-L)=L\Big(f(\mathbb 1)-\sum_nf(e_n)\Big)+\sum_nf(e_n)x_n=g_y(x).\tag{7.5}
$$

Así $f=g_y$, y $\|f\|=\|g_y\|=\|y\|_1$ por la igualdad ya probada. $\blacksquare$

∎

*Diagrama: **El dual de $c$ en una figura.** A la izquierda, una sucesión convergente como puntos que oscilan alrededor de su límite $L$, con segmentos naranjas verticales que miden $x_n-L\to0$. A la derecha, tres recuadros: «$x=L\mathbb 1+(x-L\mathbb 1)$: constante más sucesión de $c_0$», «toda $f\in c^*$ es $y_1\lim x+\sum y_{n+1}x_n$ con $y_1=f(\mathbb 1)-\sum f(e_n)$» y «$\|f\|=\|y\|_1$». Debajo, dos observaciones: el límite es una coordenada más, y $c\ne c_0$ aunque tengan el mismo dual, porque $\lim$ se anula en todos los $e_n$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-6))

Dos espacios distintos, $c_0\subset c$, con el mismo dual: sumar una dimensión no cambia el dual como espacio de sucesiones, porque el límite se cuenta como una coordenada más. Como $(\ell^1)^*=\ell^\infty$ (caso $p=1$ de la sección anterior), el bidual de $c_0$ y el de $c$ es $\ell^\infty$, que tiene más elementos que ellos: es la entrada a la sección 6.

## El teorema de representación de Riesz para Lᵖ (usa el teorema de Radon-Nikodym de Teoría de la medida)

**Observación 7.9** (La galería). $L^p[0,1]$ son las clases de funciones medibles con $\int|f|^p<\infty$; se nombraron en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html) y su completitud es el teorema de Riesz-Fischer de [Teoría de la medida, cap. 8](https://aaramirez.github.io/medida/08-espacios-lp.html). Vuelven aquí con la misma pregunta que $\ell^p$, y la misma respuesta.

La integral hace el papel de la suma: una $g$ define $h\mapsto\int hg$. El teorema es el de la sección 2, con una medida en lugar del conteo, y el paso que falta (de dónde sale la $g$) lo da Radon-Nikodym ([Teoría de la medida, cap. 9](https://aaramirez.github.io/medida/09-derivar-e-integrar.html)).

**Teorema 7.10** (representación de Riesz para Lᵖ). Sea $(X,\Sigma,\mu)$ un espacio de medida finita (por ejemplo $[0,1]$ con Lebesgue), $1\le p<\infty$ y $q$ el conjugado ($q=\infty$ si $p=1$), con escalares reales. Para cada $g\in L^q$, $f_g(h)=\int hg\,d\mu$ es una funcional con $\|f_g\|=\|g\|_q$, y toda $f\in(L^p)^*$ es de esa forma. Es decir, $(L^p)^*=L^q$ isométricamente.

**Demostración · [Teorema 7.10](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-riesz-lp).** Sea $f\in(L^p)^*$. Hay que hallar $g$.

*Paso 1: una medida con signo.* Una medida con signo (*signed measure*) es una medida que puede tomar valores negativos. Sea $\nu(E)=f(\mathbb 1_E)$. Si $E=\bigsqcup_kE_k$, entonces $\mathbb 1_E-\sum_{k\le n}\mathbb 1_{E_k}=\mathbb 1_{\bigcup_{k>n}E_k}$ tiene norma $\mu\big(\bigcup_{k>n}E_k\big)^{1/p}\to0$ (la medida es finita), así que $\nu(E)=\sum_k\nu(E_k)$: $\nu$ es una medida con signo finita. Si $\mu(E)=0$, $\mathbb 1_E=0$ en $L^p$ y $\nu(E)=0$: $\nu\ll\mu$. Por Radon-Nikodym hay $g\in L^1(\mu)$ con $f(\mathbb 1_E)=\int_Eg\,d\mu$ para todo $E$.

*Paso 2: de los indicadores a las acotadas.* Por linealidad, $f(s)=\int sg$ para toda simple $s$. Si $h$ es medible y acotada, hay simples $s_k\to h$ uniformemente, y $\|s_k-h\|_p\le\|s_k-h\|_\infty\mu(X)^{1/p}\to0$, de modo que $f(s_k)\to f(h)$; además $\int s_kg\to\int hg$ porque $g\in L^1$. Así $f(h)=\int hg$ para toda $h$ acotada.

*Paso 3: $g\in L^q$ con $\|g\|_q\le\|f\|$.* Si $p=1$, sea $E=\{|g|>\|f\|+\varepsilon\}$ y $h=\mathbb 1_E\operatorname{sgn}g$: $(\|f\|+\varepsilon)\mu(E)\le\int_E|g|=f(h)\le\|f\|\mu(E)$, luego $\mu(E)=0$ para todo $\varepsilon$ y $\|g\|_\infty\le\|f\|$. Si $1<p<\infty$, sea $E_n=\{|g|\le n\}$ y $h_n=\mathbb 1_{E_n}|g|^{q-1}\operatorname{sgn}g$, acotada. Entonces

$$
\int_{E_n}|g|^q=f(h_n)\le\|f\|\,\|h_n\|_p=\|f\|\Big(\int_{E_n}|g|^q\Big)^{1/p},\tag{7.6}
$$

y como $\int_{E_n}|g|^q<\infty$, $\big(\int_{E_n}|g|^q\big)^{1/q}\le\|f\|$. Por convergencia monótona, $\|g\|_q\le\|f\|$.

*Paso 4: cierre.* Las acotadas son densas en $L^p$ si $p<\infty$, y $f$ y $f_g$ son continuas ($|f_g(h)|\le\|g\|_q\|h\|_p$ por Hölder) y coinciden en ellas: $f=f_g$. Y $\|g\|_q\le\|f\|=\|f_g\|\le\|g\|_q$ da la igualdad de normas. Como $f_g$ es lineal e isométrica en $g$, $g$ es única. $\blacksquare$

∎

Para escalares complejos se aplica lo mismo a las partes real e imaginaria. Para $\mu$ solo $\sigma$-finita ($\mathbb R$ con Lebesgue, o el conteo de $\mathbb N$) se agota el espacio con conjuntos de medida finita, y para $\ell^p$ se recupera la sección 2. Dos observaciones:

- La demostración usó $p<\infty$ solo en el paso 4. Para $p=1$ el teorema dice $(L^1)^*=L^\infty$, y el recíproco falla: $(L^\infty)^*$ es estrictamente mayor que $L^1$, igual que $(\ell^\infty)^*\supsetneq\ell^1$ en la sección 5.
- Otro espacio de la galería, $C[a,b]$, tiene un dual del mismo tipo: el **teorema de Riesz-Markov** (*Riesz-Markov-Kakutani*) dice que $C[a,b]^*$ son las medidas de Borel con signo y de variación total (*total variation*: la medida del conjunto, contando los signos en valor absoluto) finita, y la norma de la funcional es esa variación total. Se enuncia sin demostrar: pide construir la medida desde la funcional.

## El dual de ℓ^∞ no es ℓ¹

La sección 2 dejó fuera $p=\infty$, y con razón: $c_{00}$ no es denso en $\ell^\infty$. Su clausura es $c_0$, y la sucesión constante $\mathbb 1=(1,1,1,\dots)$ está a distancia $1$ de cualquier sucesión finita. Cada $y\in\ell^1$ define una funcional sobre $\ell^\infty$, y el dual de $\ell^\infty$ las contiene a todas, y algo más.

**Teorema 7.11** (el dual de ℓ∞ contiene propiamente a ℓ¹). La aplicación $y\mapsto f_y$, $f_y(x)=\sum x_ny_n$, es una isometría de $\ell^1$ en $(\ell^\infty)^*$, y no es sobreyectiva: existe $f\in(\ell^\infty)^*$ con $\|f\|=1$, $f(e_n)=0$ para todo $n$ y $f(\mathbb 1)=1$.

**Demostración · [Teorema 7.11](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-linf).** *Isometría.* Hölder con $p=\infty$, $q=1$ da $|f_y(x)|\le\|x\|_\infty\|y\|_1$, y $x=(\operatorname{sgn}y_n)$ da igualdad: $\|f_y\|=\|y\|_1$.

*Una funcional que no es de ese tipo.* En el subespacio $c\subset\ell^\infty$ de las convergentes, el límite $\lim:c\to\mathbb K$ es lineal con $|\lim x|\le\|x\|_\infty$ y $\lim\mathbb 1=1$, de modo que tiene norma $1$. Por Hahn-Banach ([cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html), versión para normados) se extiende a una $f\in(\ell^\infty)^*$ con $\|f\|=1$. Entonces $f(e_n)=\lim e_n=0$ para todo $n$ y $f(\mathbb 1)=1$.

*No es sobre.* Si $f=f_y$ con $y\in\ell^1$, entonces $y_n=f_y(e_n)=f(e_n)=0$ para todo $n$, o sea $y=0$ y $f=0$, en contradicción con $f(\mathbb 1)=1$. $\blacksquare$

∎

Una funcional como esa, que extiende el límite a todas las sucesiones acotadas, no mira ninguna coordenada: mira «el infinito». Por eso se escapa de $\ell^1$. Los **límites de Banach** (*Banach limits*) del [cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html), que además respetan el desplazamiento, son de esta clase. No tiene una fórmula: su existencia es Hahn-Banach, es decir, el lema de Zorn.

*Diagrama: **Por qué $\ell^1$ no alcanza.** A la izquierda, tres cajas anidadas: $c_0$ (verde) dentro de $c$ (azul) dentro de $\ell^\infty$ (naranja), con $e_n$ y $(1/n)$ en la verde, $\mathbb 1$ en la azul y $(-1)^n$ solo en la naranja. Una flecha «Hahn-Banach» lleva el recuadro «$\lim:c\to\mathbb K$, de norma 1, con $\lim e_n=0$ y $\lim\mathbb 1=1$» al recuadro «extensión $f\in(\ell^\infty)^*$ con $f(e_n)=0$ y $f(\mathbb 1)=1$». Dentro, la contradicción: si $f=f_y$, entonces $y_n=f(e_n)=0$ y $f=0$. Debajo, dos líneas: $(\ell^\infty)^*$ contiene a $\ell^1$, las funcionales que miran coordenadas, y algo más, las que miran el infinito.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-7))

Lo anterior dice que $y\mapsto f_y$ no es sobre. Falta decir que **ningún** isomorfismo entre $\ell^1$ y $(\ell^\infty)^*$ existe, y eso se hace con un invariante, la separabilidad: un espacio es **separable** (*separable*) si tiene un subconjunto denso y numerable, como $\mathbb Q^n$ en $\mathbb R^n$.

**Lema 7.12** (dual separable implica espacio separable). Si $X^*$ es separable, $X$ es separable.

**Demostración · [Lema 7.12](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-sep).** Sea $\{f_n\}$ denso en la esfera unitaria de $X^*$. Por la definición de norma, hay $x_n\in X$ con $\|x_n\|=1$ y $|f_n(x_n)|>\tfrac12$. Sea $M$ la clausura del subespacio generado por los $x_n$. Si $M\ne X$, hay $f\in X^*$ con $\|f\|=1$ y $f|_M=0$: se toma $x_0\notin M$ y $d=\operatorname{dist}(x_0,M)>0$, se define $f(m+tx_0)=td$ en $M\oplus\mathbb Kx_0$, que cumple $|f|\le\|\cdot\|$ porque $\|m+tx_0\|=|t|\,\|x_0+m/t\|\ge|t|d$, se extiende por Hahn-Banach y se normaliza. Elige $n$ con $\|f-f_n\|<\tfrac14$. Como $f(x_n)=0$, $|f_n(x_n)|=|(f_n-f)(x_n)|<\tfrac14$, que contradice $|f_n(x_n)|>\tfrac12$. Así $M=X$, y las combinaciones lineales de los $x_n$ con coeficientes racionales (numerables) son densas. $\blacksquare$

∎

**Corolario 7.13** (ℓ¹ no es el dual de ℓ∞, ni siquiera salvo isomorfismo). $\ell^\infty$ no es separable, así que $(\ell^\infty)^*$ no es separable y no es isomorfo a $\ell^1$, que sí lo es.

**Demostración · [Corolario 7.13](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-linf-no-l1).** Para $A\subseteq\mathbb N$, $\mathbb 1_A\in\ell^\infty$, y $\|\mathbb 1_A-\mathbb 1_B\|_\infty=1$ si $A\ne B$. Las bolas $B(\mathbb 1_A,\tfrac12)$ son disjuntas y hay tantas como subconjuntos de $\mathbb N$, una cantidad no numerable; un conjunto denso tiene un punto en cada una. Luego $\ell^\infty$ no es separable. Si $(\ell^\infty)^*$ fuera separable, el [Lema 7.12](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-sep) daría $\ell^\infty$ separable; no lo es. $\ell^1$ es separable (las sucesiones finitas con coeficientes racionales son densas), y un isomorfismo lineal continuo conserva la separabilidad. $\blacksquare$

∎

Con esto se tiene el método. La figura lo resume como un diagrama de flujo: es el procedimiento que se siguió para $\ell^p$, $c_0$, $c$ y $L^p$, y la casilla de la densidad es la que $\ell^\infty$ no pasa.

*Diagrama: **Cómo calcular el dual de un espacio.** Cuatro casillas en columna: «propón el candidato $Y$ y la fórmula $f_y$», «¿está bien definida y es continua? una cota (Hölder)», «¿se alcanza la cota? busca el $x$ de norma $1$: signos y potencias $q-1$», «dada $f$, lee sus coordenadas $y_n=f(e_n)$ o $\nu(E)=f(\mathbb 1_E)$ y prueba que $y\in Y$ con truncados». Después un rombo: «¿hay un subespacio denso donde $f$ y $f_y$ coinciden?». Rama «sí»: «$X^*=Y$ isométricamente» ($\ell^p$ con $p<\infty$, $c_0$, $c$, $L^p$ con $p<\infty$). Rama «no»: «aparecen funcionales de más: $\ell^\infty$, los límites de Banach».* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-8))

## El bidual, la inyección canónica y los espacios reflexivos

Como $X^*$ es un espacio normado, tiene a su vez un dual, el **bidual** (*bidual*) $X^{**}=(X^*)^*$, y es de Banach. Cada vector $x\in X$ actúa sobre $X^*$ evaluando: $f\mapsto f(x)$. Es una funcional sobre $X^*$, acotada por $\|x\|$.

**Definición 7.14** (la inyección canónica J). La **inyección canónica** (*canonical embedding*) $J:X\to X^{**}$ es

$$
(Jx)(f)=f(x),\qquad x\in X,\ f\in X^*.\tag{7.7}
$$

El espacio $X$ es **reflexivo** (*reflexive*) si $J$ es sobreyectiva, es decir, si $X^{**}=J(X)$.

**Proposición 7.15** (J es una isometría). $J$ es lineal y $\|Jx\|=\|x\|$ para todo $x$. En particular es inyectiva, y $J(X)$ es una copia de $X$ dentro de $X^{**}$.

**Demostración · [Proposición 7.15](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-J-isometria).** Linealidad: $(J(x+\lambda z))(f)=f(x)+\lambda f(z)$. Cota: $|(Jx)(f)|=|f(x)|\le\|f\|\|x\|$, luego $\|Jx\|\le\|x\|$. Igualdad: para $x\ne0$, Hahn-Banach ([cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html)) da $f\in X^*$ con $\|f\|=1$ y $f(x)=\|x\|$; entonces $\|Jx\|\ge|(Jx)(f)|=\|x\|$. $\blacksquare$

∎

Hay dos consecuencias inmediatas. Si $X$ es reflexivo, $X\cong X^{**}$ es de Banach, así que **un reflexivo es completo**. Y si $\dim X=n$, $\dim X^*=n$ y $\dim X^{**}=n$: $J$ es inyectiva entre dos espacios de la misma dimensión finita, luego sobre. **Todo espacio de dimensión finita es reflexivo**: el dual del dual de $\mathbb R^n$ es $\mathbb R^n$.

*Diagrama: **La inyección canónica y dos torres de duales.** Arriba, un recuadro con la definición $(Jx)(f)=f(x)$, la isometría $\|Jx\|=\|x\|$ (Hahn-Banach) y «reflexivo si y solo si $J$ es sobre». Abajo, dos filas de tres cajas con flechas de dualidad. La primera, $\ell^p\to\ell^q\to\ell^p$, con un arco verde «$J$ = identidad: reflexivo». La segunda, $c_0\to\ell^1\to\ell^\infty$, con un arco naranja «$J$ = inclusión $c_0\subset\ell^\infty$: no es sobre». Debajo, la sucesión constante $\mathbb 1$ como elemento que sobra.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-9))

Dos de los espacios de la galería se resuelven ya con los teoremas de este capítulo, uno de cada lado.

**Teorema 7.16** (ℓᵖ es reflexivo si 1 < p < ∞). Para $1<p<\infty$, $J:\ell^p\to(\ell^p)^{**}$ es sobreyectiva. El mismo argumento, con el teorema de Riesz, da la reflexividad de $L^p$.

**Demostración · [Teorema 7.16](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-lp-reflexivo).** Sea $\xi\in(\ell^p)^{**}$. Se define $g:\ell^q\to\mathbb K$ por $g(y)=\xi(f_y)$, donde $f_y\in(\ell^p)^*$ es la funcional del [Teorema 7.5](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-lp). Es lineal y $|g(y)|\le\|\xi\|\|f_y\|=\|\xi\|\|y\|_q$: $g\in(\ell^q)^*$. Como $1<q<\infty$, el mismo teorema aplicado a $q$ da $x\in\ell^p$ con $g(y)=\sum x_ny_n$ para todo $y$. Entonces, para todo $y$,

$$
\xi(f_y)=\sum x_ny_n=f_y(x)=(Jx)(f_y).\tag{7.8}
$$

Como todas las funcionales de $\ell^p$ son de la forma $f_y$, $\xi=Jx$. $\blacksquare$

∎

Del otro lado quedan los que no son reflexivos, donde el bidual es estrictamente mayor.

**Proposición 7.17** (ℓ¹ y c₀ no son reflexivos). Ni $\ell^1$ ni $c_0$ son reflexivos.

**Demostración · [Proposición 7.17](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-no-reflexivos).** *$c_0$.* Por el [Teorema 7.7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-c0), $c_0^*=\ell^1$, y por la sección 2, $(\ell^1)^*=\ell^\infty$ con $z\in\ell^\infty$ actuando por $y\mapsto\sum z_ny_n$. Para $x\in c_0$, $(Jx)(f_y)=f_y(x)=\sum x_ny_n$: bajo estas identificaciones $Jx$ es la propia sucesión $x\in\ell^\infty$. Así $J(c_0)=c_0\subsetneq\ell^\infty=c_0^{**}$: la constante $\mathbb 1$ no es de la forma $Jx$.

*$\ell^1$.* Es separable, y su dual $(\ell^1)^*=\ell^\infty$ no lo es (corolario de la sección 5). Si $\ell^1$ fuera reflexivo, $(\ell^1)^{**}\cong\ell^1$ sería separable, y el [Lema 7.12](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-sep) aplicado a $X=(\ell^1)^*$ daría $(\ell^1)^*$ separable: contradicción. $\blacksquare$

∎

Tampoco son reflexivos $\ell^\infty$, $c$, $L^1$, $L^\infty$ ni $C[0,1]$. Para $c$ y $L^1$ vale el mismo tipo de argumento, y la prueba general es una caracterización por compacidad débil que se verá en el [cap. 9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html); mientras tanto, el mapa de los espacios los marca. El laboratorio muestra, para cada espacio, la cadena $X\to X^*\to X^{**}$ y el comportamiento de $J$.

> **Laboratorio interactivo: Mapa de dualidades: toca un espacio y la página muestra su dual, si es reflexivo y si es separable**
>
> Toca uno de los nueve espacios (por defecto $c_0$). La cadena de tres cajas es $X\to X^*\to X^{**}$ y el arco punteado es $J$: verde si es sobre, naranja si no. Para $\ell^p$ y $L^p$ mueve $p$ y mira cómo cambia $q$. La lectura nombra el dual y el bidual y da la razón: separabilidad del dual, la inclusión $c_0\subset\ell^\infty$, los límites de Banach. Sirve de repaso de las secciones 2 a 5.
>
> Cada botón es un espacio de la lista; el borde verde marca los reflexivos y el naranja los que no lo son. La flecha punteada es la inyección canónica J: X → X**.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-lab-3

*Diagrama: **Tabla visual de los duales.** Nueve filas, una por espacio, y cinco columnas: espacio, dual, reflexivo (verde o naranja), separable (verde o naranja) y dónde se ve. $\ell^1$: dual $\ell^\infty$, no reflexivo, separable. $\ell^p$ con $1<p<\infty$: $\ell^q$, reflexivo, separable. $c_0$ y $c$: $\ell^1$, no reflexivos, separables. $\ell^\infty$: $\mathrm{ba}(\mathbb N)\supsetneq\ell^1$, no reflexivo, no separable. $L^1$: $L^\infty$, no reflexivo, separable. $L^p$: $L^q$, reflexivo, separable. $L^\infty$: medidas aditivas $\supsetneq L^1$, no reflexivo, no separable. $C[0,1]$: medidas con signo, no reflexivo, separable. Debajo: un separable con dual no separable no puede ser reflexivo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-10))

La definición de reflexivo exige que $J$, y no cualquier isomorfismo, sea sobre. La distinción no es un detalle:

**Observación 7.18** (isométrico a su bidual no es reflexivo). R. C. James construyó en 1951 un espacio de Banach isométricamente isomorfo a su bidual, pero no por $J$: $J(X)$ tiene codimensión $1$ en $X^{**}$. Es el ejemplo de que «$X\cong X^{**}$» no basta para ser reflexivo. Por eso la definición pide que *la inyección canónica* sea sobre.

> **Laboratorio interactivo: La inyección en el bidual: en ℝ² con la norma que eliges, mira la bola dual y el vector x actuando como funcional sobre ella, con ‖x‖ calculado como máximo sobre esa bola**
>
> Arrastra el vector $x$ en el plano de la izquierda (con el dedo o con los deslizadores) y elige la norma $p$. A la derecha está la bola unitaria del dual, de exponente $q$, con las rectas $f(x)=c$ paralelas entre sí: $x$ actúa sobre el dual como la funcional $f\mapsto f(x)$. La recta verde es la de valor máximo, tangente a la bola dual en $f^*$, y su valor es $\|x\|$. Con $p=2$ y $x=(3,-1)$ da $\sqrt{10}=3{,}162278$. Si la bola dual tiene un lado plano ($p=1$ o $p=\infty$), $f^*$ puede no ser única.
>
> Mover x en X cambia el reparto de rectas en X*: x es la funcional f ↦ f(x) sobre el dual. Su valor máximo sobre la bola dual es ‖x‖.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-lab-4

> **En la práctica.** **La norma dual ya está en el código que usas.** En el aprendizaje automático, el **lasso** penaliza con la norma $\ell^1$ y su norma dual es $\ell^\infty$: con datos centrados, el menor parámetro de regularización que anula todos los coeficientes es $\|X^\top y\|_\infty$ dividido por el número de datos, que es el valor de `alpha` por encima del cual `Lasso` de `scikit-learn` devuelve solo ceros. En NumPy, `numpy.linalg.norm(x, ord=p)` calcula las normas $p$ de este capítulo, con `ord=1`, `ord=2` y `ord=numpy.inf`, y el par $(p,q)$ es el que intercambia la regularización por la restricción. En ecuaciones en derivadas parciales, los métodos de elementos finitos (FEniCS, deal.II) plantean el problema en forma débil: el lado derecho es un elemento del dual del espacio de funciones de prueba, y el delta de Dirac, que no es una función, es una funcional continua sobre $C$. En mecánica cuántica, los «bras» $\langle\varphi|$ son elementos del dual de $L^2$ (que, por Riesz-Fréchet del [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html), es $L^2$ mismo). Y el asistente de demostración Lean, en su biblioteca mathlib, llama `StrongDual` al dual topológico y define la inyección canónica `NormedSpace.inclusionInDoubleDual`, con el teorema `NormedSpace.inclusionInDoubleDual_norm_eq`: que $J$ conserva la norma.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Sea $f(x)=x_1+2x_2-x_3$ en $\mathbb R^3$. Calcula $\|f\|$ cuando $\mathbb R^3$ tiene la norma $\ell^1$, la $\ell^2$ y la $\ell^\infty$.

**Pista.** $f=f_y$ con $y=(1,2,-1)$. Con la norma $p$ en $x$, la norma de $f$ es $\|y\|_q$.

**Solución.** Con $\ell^1$ ($q=\infty$): $\|y\|_\infty=2$. Con $\ell^2$ ($q=2$): $\sqrt{1+4+1}=\sqrt6=2{,}449490$. Con $\ell^\infty$ ($q=1$): $|1|+|2|+|-1|=4$. Se alcanzan en $x=(0,1,0)$, en $x=y/\|y\|_2$ y en $x=(1,1,-1)$.

**Ejercicio 7.2** ★☆☆. Sea $y=(1/n)_{n\ge1}$. ¿Para qué $p\in[1,\infty)$ es $f_y(x)=\sum x_n/n$ una funcional continua en $\ell^p$? Calcula $\|f_y\|$ para $p=2$ y $p=1$. ¿Y en $c_0$?

**Pista.** $y\in\ell^q$ para todo $q>1$, y $y\in\ell^\infty$; pero $y\notin\ell^1$. Para $c_0$, prueba $x_n=1/\ln(n+1)$.

**Solución.** $f_y$ es continua en $\ell^p$ si y solo si $y\in\ell^q$, y $(1/n)\in\ell^q$ para todo $q>1$, es decir, para todo $p<\infty$. Con $p=2$, $\|f_y\|=\|y\|_2=\pi/\sqrt6=1{,}282550$; con $p=1$, $\|f_y\|=\|y\|_\infty=1$. En $c_0$ el dual es $\ell^1$ y $y\notin\ell^1$: $f_y$ ni siquiera converge, porque $x_n=1/\ln(n+1)\to0$ pero $\sum\dfrac1{n\ln(n+1)}$ diverge (comparación con $\int\frac{dt}{t\ln t}=\ln\ln t$). El mismo $y$ da una funcional en $\ell^2$ y ninguna en $c_0$.

**Ejercicio 7.3** ★★☆. En $c$ sea $f(x)=x_1-\lim x$. Halla el $y\in\ell^1$ con $f=g_y$ ([(7.4)](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#eq:af07-gy)) y calcula $\|f\|$.

**Pista.** $y_{n+1}=f(e_n)$ y $y_1=f(\mathbb 1)-\sum f(e_n)$.

**Solución.** $f(e_1)=1-0=1$, $f(e_n)=0$ si $n\ge2$ y $f(\mathbb 1)=1-1=0$. Entonces $y_2=1$, $y_{n+1}=0$ para $n\ge2$ e $y_1=0-1=-1$: $y=(-1,1,0,0,\dots)$ y $g_y(x)=-\lim x+x_1=f(x)$. Así $\|f\|=\|y\|_1=2$, que se alcanza en $x=(-1,1,1,1,\dots)\in c$: $f(x)=-1-1=-2$.

**Ejercicio 7.4** ★★☆. En $\ell^1$ sea $y_n=1-1/n$, que está en $\ell^\infty$. Demuestra que $\|f_y\|=1$ y que no hay $x\in\ell^1$ con $\|x\|_1=1$ y $|f_y(x)|=1$. ¿Qué pasa en $\ell^p$ con $1<p<\infty$?

**Pista.** $\|f_y\|=\|y\|_\infty=\sup|y_n|=1$. Para $x\ne0$, $|f_y(x)|\le\sum|x_n|(1-1/n)$.

**Solución.** $\|f_y\|=\sup|y_n|=1$, no alcanzado por ningún $n$. Si $\|x\|_1=1$, $|f_y(x)|\le\sum|x_n|(1-1/n)<\sum|x_n|=1$, porque algún $x_n\ne0$ y $1-1/n<1$. La funcional no alcanza su norma. En $\ell^p$ con $1<p<\infty$ toda funcional la alcanza, en el $x^*$ de la demostración del [Teorema 7.5](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-lp).

**Ejercicio 7.5** ★★☆. Demuestra directamente, sin separabilidad, que $\ell^1$ no es reflexivo: exhibe un elemento de $(\ell^1)^{**}$ que no es de la forma $Jx$.

**Pista.** $(\ell^1)^*=\ell^\infty$. Usa la funcional $f\in(\ell^\infty)^*$ del [Teorema 7.11](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-linf) y evalúa en los $e_n\in\ell^\infty$.

**Solución.** Sea $f\in(\ell^\infty)^*=(\ell^1)^{**}$ con $f(e_n)=0$ y $f(\mathbb 1)=1$. Si $f=Jx$ con $x\in\ell^1$, entonces para todo $z\in\ell^\infty$, $f(z)=(Jx)(z)=\sum x_nz_n$. Con $z=e_n$, $0=f(e_n)=x_n$ para todo $n$, así que $x=0$ y $f=0$, pero $f(\mathbb 1)=1$. Absurdo.

**Ejercicio 7.6** ★★★. Sea $M\subset X$ un subespacio cerrado. Demuestra que $(X/M)^*$ es isométricamente isomorfo al anulador (*annihilator*) $M^\perp=\{f\in X^*:\ f|_M=0\}$.

**Pista.** Sea $\pi:X\to X/M$ la proyección. Manda $f\in(X/M)^*$ a $f\circ\pi$. Para la sobreyectividad, una $g\in M^\perp$ define $f([x])=g(x)$.

**Solución.** Sea $\Phi(f)=f\circ\pi$. Como $\|\pi\|\le1$, $\|f\circ\pi\|\le\|f\|$, y se anula en $M$. Recíprocamente, si $\|[x]\|<1$ hay un representante con $\|x\|<1$, y $|f([x])|=|(f\circ\pi)(x)|\le\|f\circ\pi\|$; tomando el supremo, $\|f\|\le\|f\circ\pi\|$. Luego $\Phi$ es una isometría. Es sobre: dada $g\in M^\perp$, $f([x])=g(x)$ está bien definida (si $x-x'\in M$, $g(x)=g(x')$), es lineal y $|f([x])|=|g(x+m)|\le\|g\|\|x+m\|$ para todo $m\in M$; el ínfimo en $m$ da $|f([x])|\le\|g\|\|[x]\|$. Así $f\in(X/M)^*$ con $\Phi(f)=g$.

**Ejercicio 7.7** ★☆☆. Demuestra que $\mathbb R^n$ con cualquier norma es reflexivo.

**Pista.** Dimensiones: $\dim X=\dim X^*=\dim X^{**}$.

**Solución.** Toda lineal sobre $\mathbb R^n$ es continua ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)), así que $X^*$ es el dual algebraico, de dimensión $n$, y lo mismo $X^{**}$. $J$ es inyectiva (isometría) entre espacios de dimensión $n$, luego sobreyectiva.

**Ejercicio 7.8** ★★☆. Sea $f(g)=\int_0^1x\,g(x)\,dx$. Calcula $\|f\|$ como funcional en $C[0,1]$ con el supremo, en $L^2[0,1]$ y en $L^1[0,1]$.

**Pista.** En $C[0,1]$ pesa $\int_0^1x\,dx$; en $L^2$, la norma de $x$ en $L^2$; en $L^1$, el supremo de $x$.

**Solución.** En $C[0,1]$: $|f(g)|\le\|g\|_\infty\int_0^1x\,dx=\tfrac12\|g\|_\infty$, con igualdad en $g=1$: $\|f\|=\tfrac12$ (la variación total de la medida $x\,dx$). En $L^2$, por Riesz, $\|f\|=\|x\|_{L^2}=\big(\int_0^1x^2\big)^{1/2}=1/\sqrt3=0{,}577350$. En $L^1$, $\|f\|=\|x\|_{L^\infty}=1$. Tres normas para la misma $g\mapsto\int xg$: $0{,}5<0{,}5774<1$.

## Con la IA

### Prompt para la IA: Ponme a prueba con duales

```
Elige un espacio de sucesiones o de funciones (por ejemplo ℓ de exponente 3/2, c₀, c, L⁴[0,1] o ℓ¹) y pídeme su dual. Yo propondré el candidato y la fórmula de la funcional, y tú me pides, en este orden, la cota, el vector que alcanza la norma, la lectura de las coordenadas de una funcional arbitraria y el subespacio denso donde coinciden. Si mi respuesta falla en la densidad, dime qué funcional de más aparece.
```

### Prompt para la IA: Revisa mi demostración de que un espacio no es reflexivo

```
Te voy a pasar una demostración de que ℓ¹, c₀ o C[0,1] no es reflexivo. Comprueba que identifica bien el dual X* y el bidual X**, que diga cuál es la inyección J bajo esas identificaciones y que exhiba un elemento del bidual fuera de J(X) (o un invariante, como la separabilidad, que lo impida). Señala el primer paso que no se justifica, sin darme la demostración correcta.
```

## La idea clave

El dual topológico $X^*$ es el espacio de las reglas lineales y continuas que miden los vectores, y es siempre de Banach. Se calcula espacio por espacio con el mismo método: una cota (Hölder), el vector que la alcanza, la lectura de las coordenadas de una funcional y un subespacio denso donde coincide con el candidato. Así $(\ell^p)^*=\ell^q$ y $(L^p)^*=L^q$ para $p<\infty$, $c_0^*=c^*=\ell^1$, y falla en $\ell^\infty$, donde el dual contiene a $\ell^1$ y los límites de Banach. La inyección $J:X\to X^{**}$ es siempre una isometría, y los espacios donde es sobre son los reflexivos: $\ell^p$ y $L^p$ con $1<p<\infty$ lo son, $\ell^1$, $c_0$ y $\ell^\infty$ no. **Cada espacio se entiende por sus funcionales continuas: el dual es la otra mitad del espacio.**

## Pruébate

### Pruébate

- **¿Cuándo una funcional lineal no nula es continua, en términos de su núcleo?**
  Respuesta: Cuando su núcleo es cerrado.
- **¿Quién es el dual de $\ell^p$ si $1<p<\infty$, y quién el de $\ell^1$?**
  Respuesta: $\ell^q$ con $\tfrac1p+\tfrac1q=1$, y $\ell^\infty$.
- **¿Qué vector alcanza la norma de $f_y$ en $\ell^p$?**
  Respuesta: $x_n=|y_n|^{q-1}\operatorname{sgn}y_n$, dividido por su norma $p$ (para $1<p<\infty$).
- **¿Por qué el dual de $c_0$ es $\ell^1$ y no $\ell^\infty$?**
  Respuesta: Porque las sucesiones de signos truncadas están en $c_0$ y dan $\sum|y_n|\le\|f\|$; hace falta $y\in\ell^1$.
- **¿Qué sale mal en $\ell^\infty$ con la demostración de $\ell^p$?**
  Respuesta: Que las sucesiones finitas no son densas, así que una $f$ puede anularse en todos los $e_n$ y no ser cero: el límite de Banach.
- **¿Qué es la inyección canónica y cuándo es sobreyectiva?**
  Respuesta: $(Jx)(f)=f(x)$, siempre isométrica; es sobre exactamente en los espacios reflexivos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es $\mathrm{ba}(\mathbb N)$, el espacio de las medidas finitamente aditivas, y por qué contiene a los límites de Banach?
   Pista: busca «ba(N) finitely additive measures dual of l infinity».
2. ¿Qué es un ultrafiltro y cómo se obtiene con él un límite de Banach?
   Pista: busca «ultrafilter Banach limit».
3. ¿Qué es una medida regular, y cómo se enuncia el teorema de Riesz-Markov para un espacio compacto de Hausdorff cualquiera y no solo para $[a,b]$?
   Pista: busca «Riesz-Markov-Kakutani representation theorem».
4. ¿Cómo se define el espacio de James con sucesiones de variación cuadrática acotada?
   Pista: busca «James space quadratic variation sequences».
5. ¿Qué es un espacio predual y cómo se prueba que $c_0$ no es el dual de ningún espacio?
   Pista: busca «predual Banach space c_0 not a dual space».

## Para saber más

### Para saber más

- [Dual space](https://en.wikipedia.org/wiki/Dual_space) · el dual algebraico y el topológico, en inglés
- [Reflexive space](https://en.wikipedia.org/wiki/Reflexive_space) · los espacios reflexivos y sus ejemplos, en inglés
- [Riesz representation theorem](https://en.wikipedia.org/wiki/Riesz_representation_theorem) · los teoremas de Riesz para Hilbert, para L^p y para medidas, en inglés
- [Banach limit](https://en.wikipedia.org/wiki/Banach_limit) · el límite de Banach y su dependencia de Hahn-Banach, en inglés
- [Lp space](https://en.wikipedia.org/wiki/Lp_space) · los espacios \ell^p y L^p y sus duales, en inglés
- [numpy.linalg.norm](https://numpy.org/doc/stable/reference/generated/numpy.linalg.norm.html) · las normas de vector con ord, en inglés
- [sklearn.linear_model.Lasso](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Lasso.html) · el lasso, regularización con la norma \ell^1, en inglés
- [Mathlib: Analysis.Normed.Module.DoubleDual](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/Normed/Module/DoubleDual.html) · la inyección en el bidual formalizada en Lean, en inglés

---

# Bases de Schauder

*En ℝⁿ todo vector es una combinación finita de n vectores fijos. En ℓ² o en C[0, 1] no hay combinaciones finitas que lleguen a todos los vectores, pero sí series: se puede escribir cada vector como una suma infinita que converge en norma. Este capítulo define la base de Schauder, la compara con la de Hamel, demuestra que la canónica lo es en c₀ y en ℓᵖ con p finito, y construye las dos bases clásicas de las funciones: la de Faber-Schauder en C[0, 1], hecha de tiendas de campaña, y la de Haar en Lᵖ[0, 1], hecha de promedios. Prueba que un espacio con base es separable, que los proyectores de la base están acotados todos por una misma constante (con Banach-Steinhaus) y cuenta cómo Per Enflo respondió en 1973 el problema de si todo espacio de Banach separable tiene base.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html) cada espacio quedó descrito por sus funcionales. Este capítulo describe cada espacio por sus **coordenadas**: una lista de vectores $e_1,e_2,\dots$ tal que cada $x$ se escribe, de una sola manera, como $\sum a_ne_n$. En dimensión finita eso es una base y no hay nada nuevo. En dimensión infinita una suma infinita necesita una norma que diga qué significa «converger», y por eso la noción correcta depende del espacio.

## Base de Hamel frente a base de Schauder: combinaciones finitas o series

> **Imagínalo así.** El número $\pi=3{,}14159\ldots$ no es una suma finita de décimos, centésimos y milésimos: ninguna lista corta de cifras lo alcanza. Pero sí es una serie, $3+\tfrac1{10}+\tfrac4{100}+\cdots$, cuyas sumas parciales se acercan tanto como se quiera. Una base de Hamel exige la lista corta; una de Schauder acepta la serie que converge.

**Definición 8.1** (base de Hamel). Una **base de Hamel** (*Hamel basis*) de un espacio vectorial $X$ es un conjunto linealmente independiente $H$ tal que todo $x\in X$ es una combinación lineal **finita** de elementos de $H$.

**Definición 8.2** (base de Schauder). Una **base de Schauder** (*Schauder basis*) de un espacio normado $X$ es una **sucesión** $(e_n)_{n\ge1}$ en $X$ tal que cada $x\in X$ se escribe de una única manera como una serie convergente en norma,

$$
x=\sum_{n=1}^\infty a_n e_n ,\qquad\text{es decir}\qquad \Big\|x-\sum_{n=1}^N a_ne_n\Big\|\xrightarrow[N\to\infty]{}0 .\tag{8.1}
$$

Los escalares $a_n=e_n^*(x)$ son las **coordenadas** de $x$, las funciones $e_n^*:X\to\mathbb K$ son los **funcionales coordenados** (*coordinate functionals*) y las sumas parciales $P_Nx=\sum_{n\le N}e_n^*(x)\,e_n$ definen los **proyectores** de la base (*partial-sum projections*).

*Diagrama: **Hamel frente a Schauder.** Dos paneles. A la izquierda, la base de Hamel: $x=a_1e_1+a_2e_2+a_3e_3$, una suma de finitos términos, y el aviso de que en un espacio de Banach de dimensión infinita toda base de Hamel es no numerable. A la derecha, la de Schauder: $x=\sum a_ne_n$, con las sumas parciales $P_1x,P_2x,\dots$ acercándose a $x$ sobre un eje y $\|x-P_Nx\|\to0$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-diagrama-1))

La base de Schauder es una sucesión **ordenada**: el orden de los términos entra en la definición de la serie. En $\mathbb R^n$ las dos nociones coinciden, porque toda serie con finitos términos no nulos es una combinación finita.

**Observación 8.3** (La galería). Desde este capítulo la base canónica $e_n$ (con $1$ en el lugar $n$) de $\ell^p$, $c_0$ y $c_{00}$ es un protagonista: entró en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), junto con $c_{00}$, las sucesiones con finitos términos no nulos y norma del supremo, que no es completo. El vector de prueba es $x=(1/n)\in\ell^2$, de norma $\pi/\sqrt6$.

**Lema 8.4** (las coordenadas son lineales). Si $(e_n)$ es una base de Schauder, los $e_n^*$ y los $P_N$ son lineales, $e_n^*(e_m)=\delta_{nm}$ y $P_NP_M=P_{\min(N,M)}$.

**Demostración · [Lema 8.4](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-coordenadas).** Si $x=\sum a_ne_n$ e $y=\sum b_ne_n$, entonces $\alpha x+\beta y=\sum(\alpha a_n+\beta b_n)e_n$, porque el límite de sumas parciales es lineal. Por la unicidad, $e_n^*(\alpha x+\beta y)=\alpha a_n+\beta b_n$. El vector $e_m$ se escribe como la serie con un solo término $1\cdot e_m$ y, por la unicidad, esa es su expansión: $e_n^*(e_m)=\delta_{nm}$. Los proyectores son lineales por serlo los $e_n^*$, y $P_N$ no cambia los $n\le N$ ni toca la suma de los demás, así que $P_NP_M=P_{\min(N,M)}$. $\blacksquare$

∎

> **Laboratorio interactivo: Hamel contra Schauder: elige un vector de ℓ² con infinitas coordenadas no nulas y mira que ninguna combinación finita de la base canónica lo alcanza, mientras la serie converge con un error que baja**
>
> Elige un vector de $\ell^2$ y el número $N$ de términos de la suma parcial $P_Nx$ (el deslizador va de $1$ a $1000$ en escala logarítmica). Las barras muestran las primeras coordenadas: azules las que conserva $P_Nx$, naranjas las que deja fuera. La gráfica de abajo, en escala logarítmica, es el error $\|x-P_Nx\|_2$ contra $N$. Con los vectores de infinitas coordenadas no nulas el error es positivo para todo $N$ (ninguna combinación finita lo alcanza) y aun así baja hacia $0$. El último vector de la lista, de $c_{00}$, sí se alcanza desde $N=3$.
>
> El deslizador es logarítmico: N va de 1 a 1000. Las barras muestran solo las 60 primeras coordenadas.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-lab-1

Entre las dos nociones hay una diferencia de fondo. Si el espacio es completo, una base de Hamel numerable es imposible.

**Proposición 8.5** (Hamel y completitud). Un espacio de Banach de dimensión infinita no tiene ninguna base de Hamel numerable.

**Demostración · [Proposición 8.5](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-hamel-no-numerable).** Es el corolario (b) de la sección de Baire del [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html), con la misma idea: $X=\bigcup_nF_n$ con $F_n=\operatorname{span}(h_1,\dots,h_n)$, cada $F_n$ cerrado por tener dimensión finita ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)) y sin interior por ser propio, lo que prohíbe el teorema de Baire. $\blacksquare$

∎

Por eso $c_{00}$, que sí tiene una base de Hamel numerable $(e_n)$, no es completo. En $\ell^2$ hay bases de Hamel, pero salen del lema de Zorn ([Lógica y conjuntos, cap. 12](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)): son no numerables y nadie puede escribir una. La base de Schauder es la noción útil: numerable, explícita y adaptada a la norma. Cuesta un precio, que la veremos pagar en la sección 6: la serie debe converger en un orden fijo y los proyectores deben quedar acotados.

## Las bases canónicas de c₀ y de ℓᵖ con p finito

El primer ejemplo es el más natural: la base canónica $e_n$ de la galería.

**Teorema 8.6** (la base canónica). La sucesión $(e_n)$ es una base de Schauder de $c_0$ y de $\ell^p$ para $1\le p<\infty$, con $e_n^*(x)=x_n$ y $\|P_N\|=1$.

La idea: $x-P_Nx$ es la cola de $x$, la misma sucesión con los primeros $N$ términos cambiados por ceros, y las colas de un vector del espacio son chicas porque el espacio se define por una condición de cola.

**Demostración · [Teorema 8.6](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-canonica).** *Convergencia.* Sea $x\in\ell^p$ con $p<\infty$. Entonces $x-P_Nx=(0,\dots,0,x_{N+1},x_{N+2},\dots)$ y

$$
\|x-P_Nx\|_p^p=\sum_{n>N}|x_n|^p\xrightarrow[N\to\infty]{}0 ,\tag{8.2}
$$

porque es el resto de una serie convergente. Si $x\in c_0$, $\|x-P_Nx\|_\infty=\sup_{n>N}|x_n|\to0$, que es exactamente la definición de $x_n\to0$.

*Unicidad.* En ambos espacios $|y_m|\le\|y\|$ para toda coordenada $m$, así que $y\mapsto y_m$ es continua. Si $x=\sum a_ne_n$ converge en norma, la coordenada $m$ de las sumas parciales, que vale $a_m$ en cuanto $N\ge m$, converge a la de $x$: $a_m=x_m$.

*Norma.* $\|P_Nx\|$ es la norma de un trozo de $x$, así que $\|P_Nx\|\le\|x\|$ y la igualdad se da en $e_1$. $\blacksquare$

∎

*Diagrama: **El vector $x=(1/n)$ de $\ell^2$ y sus sumas parciales.** A la izquierda, las treinta primeras coordenadas como barras: azules las diez que conserva $P_{10}x$, naranjas las demás. A la derecha, en escala logarítmica, el error $\|x-P_Nx\|_2$ contra $N$, con los valores de la galería: $0{,}308490$ para $N=10$, $0{,}099751$ para $100$ y $0{,}031615$ para $1000$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-diagrama-2))

Con $x=(1/n)$ el error se calcula con la fórmula [(8.2)](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#eq:af08-cola) y con $\sum_{n\ge1}n^{-2}=\pi^2/6$ ([Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/temario.html)): $\|x-P_Nx\|_2^2=\pi^2/6-\sum_{n\le N}1/n^2$. Para $N=10$, $100$ y $1000$ da $0{,}308490$, $0{,}099751$ y $0{,}031615$: cada vez que $N$ se multiplica por 10, el error se divide por $\sqrt{10}\approx3{,}16$, porque la cola de $\sum1/n^2$ vale casi $1/N$ (ejercicio 1).

La hipótesis «$p$ finito» no se puede quitar.

**Ejemplo 8.7** (la canónica no es base de ℓ^∞). Sea $x=(1,1,1,\dots)\in\ell^\infty$. Para todo $N$, $\|x-P_Nx\|_\infty=\sup_{n>N}1=1$, que no tiende a $0$. Los vectores que una serie $\sum a_ne_n$ puede alcanzar en $\ell^\infty$ son los de $c_0$: no hay más. En $c$, el espacio de las sucesiones convergentes, la canónica tampoco basta, pero la sucesión $(\mathbf 1,e_1,e_2,\dots)$, con el vector de unos al principio, sí es una base (ejercicio 3).

## El sistema de Faber-Schauder en C[0, 1]

Para las funciones continuas no hay una base «canónica» natural, y se necesita otra idea: construir una función **nivel por nivel**, de lo grueso a lo fino, como se dibuja un paisaje, primero las montañas y luego los detalles.

**Definición 8.8** (sistema de Faber-Schauder). Sea $\Lambda(t)=1-|2t-1|$ para $t\in[0,1]$ y $\Lambda(t)=0$ fuera: una **tienda de campaña** (*hat function*) de altura $1$. Para $j\ge0$ y $0\le k<2^j$ sea

$$
s_{j,k}(x)=\Lambda(2^jx-k),\tag{8.3}
$$

la tienda con base en $[k2^{-j},(k+1)2^{-j}]$ y vértice en el punto medio. El **sistema de Faber-Schauder** (*Faber–Schauder system*) es la sucesión

$$
1,\ x,\ s_{0,0},\ s_{1,0},\ s_{1,1},\ s_{2,0},\ s_{2,1},\ s_{2,2},\ s_{2,3},\ s_{3,0},\dots
$$

ordenada por nivel $j$ y, dentro de cada nivel, por $k$.

*Diagrama: **Las tiendas de los primeros niveles.** En la fila de arriba, la constante $1$ y la recta $x$ (nivel $-1$). Debajo, la tienda $s_{0,0}$, con vértice en $1/2$, las dos del nivel 1, con vértices en $1/4$ y $3/4$, y las cuatro del nivel 2. Cada tienda vale $0$ en todos los nodos de los niveles anteriores.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-diagrama-3))

La clave es la poligonal que interpola a $f$ en los nodos **diádicos** (*dyadic*: los de la forma $k2^{-j}$).

**Definición 8.9** (interpolante diádica). Para $f\in C[0,1]$ y $j\ge0$, $I_jf$ es la función continua, lineal en cada $[k2^{-j},(k+1)2^{-j}]$, que coincide con $f$ en los nodos $k2^{-j}$, $0\le k\le2^j$.

**Lema 8.10** (la interpolante y las tiendas). (a) $I_{j+1}f-I_jf=\sum_{k=0}^{2^j-1}c_{j,k}(f)\,s_{j,k}$, con

$$
c_{j,k}(f)=f(m)-\frac{f(a)+f(b)}2 ,\qquad a=k2^{-j},\ m=a+2^{-j-1},\ b=a+2^{-j}.\tag{8.4}
$$

(b) $I_0f=f(0)\cdot1+(f(1)-f(0))\,x$. (c) $\|f-I_jf\|_\infty\le\omega_f(2^{-j})$, donde $\omega_f(\delta)=\sup\{|f(x)-f(y)|:|x-y|\le\delta\}$ es el **módulo de continuidad** (*modulus of continuity*).

**Demostración · [Lema 8.10](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-interp-lema).** (a) La diferencia $D=I_{j+1}f-I_jf$ es continua y lineal en cada mitad de cada celda $[a,b]$ de largo $2^{-j}$. En los extremos $a,b$ vale $0$ (ambas interpolantes valen $f$ allí), y en el punto medio vale $f(m)-I_jf(m)=f(m)-\tfrac{f(a)+f(b)}2=c_{j,k}$. Una función lineal a trozos con esos tres valores es $c_{j,k}\,s_{j,k}$ sobre la celda. (b) es la recta por $(0,f(0))$ y $(1,f(1))$. (c) Para $x\in[a,b]$, $I_jf(x)$ es un promedio ponderado de $f(a)$ y $f(b)$, y ambos distan de $f(x)$ a lo más $\omega_f(2^{-j})$. $\blacksquare$

∎

**Teorema 8.11** (Faber-Schauder). El sistema de Faber-Schauder es una base de Schauder de $C[0,1]$. Su serie es

$$
f=f(0)\cdot1+\big(f(1)-f(0)\big)\,x+\sum_{j\ge0}\sum_{k=0}^{2^j-1}c_{j,k}(f)\,s_{j,k},\tag{8.5}
$$

y todas sus sumas parciales tienen norma $\le1$ como operadores de $C[0,1]$.

La idea: cada nivel agrega una tienda por celda, que corrige la poligonal justo en el punto medio, y la poligonal, al subir el nivel, se pega a cualquier función continua.

**Demostración · [Teorema 8.11](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-faber-schauder).** *Las sumas parciales.* Por el [Lema 8.10](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-interp-lema), la suma de los términos hasta el final del nivel $j-1$ es $I_jf$. Una suma parcial intermedia, que ya incluye las tiendas $s_{j,0},\dots,s_{j,K}$ del nivel $j$ y no las demás, vale $I_{j+1}f$ en las primeras celdas (porque las tiendas de una celda solo viven en esa celda) y $I_jf$ en el resto. Así, en cada celda es $I_jf$ o $I_{j+1}f$.

*Convergencia.* Por la parte (c), en cada celda la diferencia con $f$ es a lo más $\max(\|f-I_jf\|_\infty,\|f-I_{j+1}f\|_\infty)\le\omega_f(2^{-j})$. Como $f$ es uniformemente continua en el compacto $[0,1]$ ([Topología, cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)), $\omega_f(\delta)\to0$ cuando $\delta\to0$, y la serie converge a $f$ uniformemente.

*Unicidad.* Supongamos $f=a_0\cdot1+a_1x+\sum_{j,k}a_{j,k}s_{j,k}$ con convergencia uniforme, en particular puntual. Las tiendas valen $0$ en $0$ y en $1$: evaluando, $a_0=f(0)$ y $a_0+a_1=f(1)$. Sea $m$ el punto medio de una celda del nivel $j$, es decir, un nodo de $I_{j+1}$ que no es de $I_j$. Todas las tiendas de niveles $j'>j$ valen $0$ en $m$, porque $m$ es un múltiplo de $2^{-j'}$ y esas tiendas se anulan en todos los puntos $k2^{-j'}$ (su vértice está en un múltiplo impar de $2^{-j'-1}$); y de las del nivel $j$, solo $s_{j,k}$ vale algo en $m$, y vale $1$. Entonces $f(m)=(\text{lo ya determinado por los niveles}<j)+a_{j,k}$, de donde $a_{j,k}$ queda determinado por $f$ y por los coeficientes de niveles menores. Por inducción, $a_{j,k}=c_{j,k}(f)$.

*Norma.* Cada valor de $I_jf$ en una celda es un promedio de valores de $f$, así que $|I_jf|\le\|f\|_\infty$; lo mismo para $I_{j+1}f$, y por tanto para toda suma parcial intermedia. Las dos primeras, $f(0)\cdot1$ e $I_0f$, también cumplen $\|\cdot\|\le\|f\|_\infty$. $\blacksquare$

∎

> **Laboratorio interactivo: Faber-Schauder: dibuja una función continua y mira cómo las tiendas de campaña la reconstruyen nivel por nivel**
>
> Dibuja con el dedo o el ratón una curva continua sobre $[0,1]$, de izquierda a derecha, o elige una de las funciones de ejemplo: $g(x)=\operatorname{sen}(2\pi x)+x$ es la de prueba continua de la galería. Sube el nivel $j$: la poligonal azul $I_jf$ interpola a $f$ en los nodos $k/2^j$ y las tiendas grises son las del último nivel, cada una con altura igual a su coeficiente $c_{j,k}$. La marca naranja señala el punto donde la poligonal se separa más de $f$, y la gráfica de abajo, el error del supremo contra el nivel. Con $g$ el error vale $0{,}2105$ en el nivel $2$ y $0{,}0704$ en el $3$.
>
> Arrastra sobre la gráfica de arriba, de izquierda a derecha, para dibujar tu propia función (también con el dedo); si no, usa el selector y el deslizador del nivel.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-lab-2

**Observación 8.12** (La galería). La función de prueba continua $g(x)=\operatorname{sen}(2\pi x)+x$ de $C[0,1]$ entró en el [cap. 3](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html). Sus primeros coeficientes son $g(0)=0$ y $g(1)-g(0)=1$ para $1$ y $x$; $c_{0,0}=0$; $c_{1,0}=1$, $c_{1,1}=-1$; en el nivel 2, $0{,}207107$ y $-0{,}207107$ repetidos dos veces cada uno. El error del supremo de $I_j g$ baja así: $0{,}210514$ ($j=2$), $0{,}070378$ ($j=3$), $0{,}018846$ ($j=4$), $0{,}004792$ ($j=5$) y $0{,}001203$ ($j=6$).

Las cifras de la galería muestran un factor cercano a $1/4$ por nivel. No es casualidad: si $f$ es dos veces derivable, la cota clásica del error de la interpolación lineal en una celda de largo $h$ es $\tfrac18h^2\|f''\|_\infty$. Para $g$, $\|g''\|_\infty=4\pi^2$ y $h=2^{-j}$: la cota $\pi^2/2\cdot4^{-j}\approx4{,}93\cdot4^{-j}$ da $0{,}0193$ para $j=4$, y el error real es $0{,}0188$. Con una esquina, como en $|x-1/3|$, el error se queda en una celda y baja solo como $2^{-j}$ ahí.

*Diagrama: **La función $g$ y sus poligonales de Faber-Schauder.** Cuatro paneles, para $j=0,1,2,3$: la curva $g$ en verde y la poligonal $I_jg$ en azul con sus nodos. Debajo de cada panel, el error del supremo: $1$, $1$, $0{,}2105$ y $0{,}0704$. Los dos primeros niveles coinciden porque $c_{0,0}(g)=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-diagrama-4))

## El sistema de Haar en Lᵖ[0, 1]

En $L^p$ las funciones no son continuas y los valores en un punto no significan nada. El análogo de «interpolar» es **promediar**.

**Definición 8.13** (sistema de Haar). Para $j\ge0$ y $0\le k<2^j$, la **función de Haar** (*Haar function*) es

$$
\psi_{j,k}=2^{j/2}\Big(\mathbb 1_{[k2^{-j},\,(k+\frac12)2^{-j})}-\mathbb 1_{[(k+\frac12)2^{-j},\,(k+1)2^{-j})}\Big),\tag{8.6}
$$

un escalón con $+$ en la mitad izquierda y $-$ en la derecha de un intervalo diádico. El **sistema de Haar** (*Haar system*) es $1,\psi_{0,0},\psi_{1,0},\psi_{1,1},\psi_{2,0},\dots$ ordenado por nivel y por $k$. Es ortonormal en $L^2[0,1]$.

La ortonormalidad se comprueba así. $\|\psi_{j,k}\|_2^2=2^j\cdot2^{-j}=1$. Dos funciones de Haar distintas tienen soportes (intervalos diádicos) disjuntos o anidados. Si son disjuntos, el producto es $0$. Si el de $\psi_{j,k}$ está dentro del de $\psi_{j',k'}$ con $j'<j$, entonces $\psi_{j',k'}$ es constante en cada mitad del intervalo del nivel $j'$, y el intervalo de $\psi_{j,k}$ cae dentro de una de esas mitades, así que $\langle\psi_{j,k},\psi_{j',k'}\rangle=c\int\psi_{j,k}=0$. Con la constante $1$ pasa igual, porque $\int\psi_{j,k}=0$.

*Diagrama: **Las funciones de Haar de los primeros niveles.** La constante $1$; $\psi_{0,0}$, que vale $1$ y $-1$ en las dos mitades de $[0,1]$; las dos del nivel 1, con altura $\sqrt2$, y las cuatro del nivel 2, con altura $2$. Cada una vale cero fuera de su intervalo y tiene integral $0$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-diagrama-5))

Sea $E_jf$ el **promedio diádico** (*dyadic average*) de $f\in L^1[0,1]$: la función que en cada intervalo $[k2^{-j},(k+1)2^{-j})$ vale el promedio de $f$ sobre él, $E_jf=\sum_k2^j\Big(\int_{I_{j,k}}f\Big)\mathbb 1_{I_{j,k}}$.

**Lema 8.14** (los promedios y Haar). (a) $E_{j+1}f-E_jf=\sum_k\langle f,\psi_{j,k}\rangle\psi_{j,k}$, con $\langle f,\psi\rangle=\int_0^1f\psi$, y $E_0f=\int_0^1f$. (b) $\|E_jf\|_p\le\|f\|_p$ para $1\le p\le\infty$. (c) $E_jf\to f$ en $L^p$ para $1\le p<\infty$.

**Demostración · [Lema 8.14](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-promedios).** (a) En un intervalo $I=I_{j,k}$ de largo $\ell=2^{-j}$, sean $\alpha_L$ y $\alpha_R$ los promedios de $f$ en sus mitades. Entonces $E_jf=\tfrac{\alpha_L+\alpha_R}2$ en $I$ y $E_{j+1}f=\alpha_L,\alpha_R$ en cada mitad: la diferencia vale $\tfrac{\alpha_L-\alpha_R}2$ a la izquierda y el opuesto a la derecha. Por otro lado $\langle f,\psi_{j,k}\rangle=2^{j/2}\big(\int_L f-\int_Rf\big)=2^{j/2}\tfrac\ell2(\alpha_L-\alpha_R)$, y como $\psi_{j,k}=\pm2^{j/2}$ en las mitades, el producto $\langle f,\psi_{j,k}\rangle\psi_{j,k}$ vale $\tfrac{\alpha_L-\alpha_R}2$ a la izquierda y el opuesto a la derecha: es la misma función.

(b) Por la desigualdad de Jensen, $|E_jf|^p\le E_j(|f|^p)$ en cada punto, y $\int E_j(|f|^p)=\int|f|^p$. Para $p=\infty$, un promedio no excede el supremo esencial.

(c) Si $g$ es continua, en cada intervalo diádico $|g-E_jg|\le\omega_g(2^{-j})$, así que $E_jg\to g$ uniformemente y por tanto en $L^p$. Para $f\in L^p$ cualquiera y $\varepsilon>0$ se toma una continua $g$ con $\|f-g\|_p<\varepsilon$ (densidad de las continuas, [Teoría de la medida, cap. 8](https://aaramirez.github.io/medida/08-espacios-lp.html)). Entonces

$$
\|f-E_jf\|_p\le\|f-g\|_p+\|g-E_jg\|_p+\|E_j(g-f)\|_p\le2\varepsilon+\|g-E_jg\|_p,\tag{8.7}
$$

que es menor que $3\varepsilon$ para $j$ grande. $\blacksquare$

∎

> **Laboratorio interactivo: Los promedios diádicos: elige p y una función, y mira cada Eⱼf como el promedio en los intervalos diádicos, con ‖Eⱼf‖ₚ que nunca supera a ‖f‖ₚ**
>
> Elige el exponente $p$ (de $1$ a $\infty$), una función y la resolución $j$. La escalera azul es $E_jf$, el promedio de $f$ en los intervalos de largo $2^{-j}$. Las tres barras comparan $\|f\|_p$, $\|E_jf\|_p$ y el error $\|f-E_jf\|_p$, con una marca en $\|f\|_p$: la barra del promedio nunca la pasa, sea cual sea $p$. (En la notación de las sumas parciales de la base, $E_jf=P_{2^j}f$: el promedio es la suma de Haar hasta el nivel $j-1$.) Con el salto $h$ y $p$ finito el error baja a cero; con $p=\infty$, no. Mira también el pico, donde el promedio reduce mucho la norma.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-lab-3

**Teorema 8.15** (Haar es base de Lᵖ[0, 1]). Para $1\le p<\infty$, el sistema de Haar es una base de Schauder de $L^p[0,1]$, con coordenadas $\langle f,\psi_{j,k}\rangle$ y $\langle f,1\rangle$, y todas sus sumas parciales tienen norma $\le1$. Para $p=\infty$ no lo es.

**Demostración · [Teorema 8.15](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-haar-base).** *Sumas parciales.* Por el [Lema 8.14](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-promedios), $E_jf$ es la suma de los términos hasta el nivel $j-1$. Una suma parcial intermedia $S$, que incluye $\psi_{j,0},\dots,\psi_{j,K}$ y no las demás del nivel $j$, vale $E_{j+1}f$ sobre la unión $A$ de los primeros intervalos del nivel $j$ y $E_jf$ fuera de $A$: $f-S=(f-E_{j+1}f)\mathbb 1_A+(f-E_jf)\mathbb 1_{A^c}$, de modo que $\|f-S\|_p\le\|f-E_{j+1}f\|_p+\|f-E_jf\|_p\to0$. Así la serie converge a $f$ en $L^p$. La norma de $S$ es $\le\|f\|_p$: $A$ es unión de intervalos del nivel $j+1$ y $A^c$ de intervalos del nivel $j$, y la desigualdad de Jensen, aplicada en cada uno de esos intervalos como en la parte (b) del [Lema 8.14](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-promedios), da $\int_I|E_{j+1}f|^p\le\int_I|f|^p$ en los de $A$ y $\int_J|E_jf|^p\le\int_J|f|^p$ en los de $A^c$; sumando, $\|S\|_p^p\le\|f\|_p^p$ (para $p=\infty$ se acota igual por el supremo esencial).

*Unicidad.* Si $f=\sum a_{j,k}\psi_{j,k}+a\cdot1$ converge en $L^p$, entonces converge contra la función acotada $\psi_{j,k}$, que está en $L^q$ (Hölder): $\langle S_n,\psi_{j,k}\rangle\to\langle f,\psi_{j,k}\rangle$. Pero para $n$ grande, $\langle S_n,\psi_{j,k}\rangle=a_{j,k}$ por la ortonormalidad. Así $a_{j,k}=\langle f,\psi_{j,k}\rangle$, e igual para $a$.

*$p=\infty$.* Sea $h=\mathbb 1_{[1/3,1]}$. En cada nivel, el intervalo diádico que contiene a $1/3$ (que no es diádico) tiene un promedio estrictamente entre $0$ y $1$, y en él $|h-E_jh|$ vale al menos $1/2$ en uno de los dos lados del salto. Entonces $\|h-E_jh\|_\infty\ge\tfrac12$ para todo $j$, y las sumas parciales no convergen a $h$ en $L^\infty$. $\blacksquare$

∎

**Observación 8.16** (La galería). La función de prueba con salto $h=\mathbb 1_{[1/3,1]}$ entró en esta sección; $1/3=0{,}010101\ldots_2$ no es diádico y por eso el salto no coincide nunca con un borde de intervalo.

**Proposición 8.17** (los coeficientes de Haar del salto). El coeficiente de escala de $h$ es $\langle h,1\rangle=2/3$. En cada nivel $j\ge0$, un único coeficiente es no nulo, el del intervalo que contiene a $1/3$, es decir $k=\lfloor2^j/3\rfloor$, y vale $-2^{-j/2}/3$: $-0{,}333333$, $-0{,}235702$, $-0{,}166667$, $-0{,}117851$, $-0{,}083333$ para $j=0,\dots,4$. En particular $\|h-E_jh\|_2=\tfrac{\sqrt2}3\,2^{-j/2}$.

**Demostración · [Proposición 8.17](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-haar-salto).** Si $I_{j,k}$ no contiene a $1/3$ en su interior, $h$ es constante en él y $\alpha_L=\alpha_R$, por lo que el coeficiente es $0$. En el intervalo que contiene a $1/3$, sea $\theta$ la fracción del intervalo que queda a la izquierda de $1/3$. En el nivel 0, $\theta=1/3$. Si $\theta<\tfrac12$ el salto cae en la mitad izquierda, que se reescala a $[0,1]$ con $\theta'=2\theta$; si $\theta>\tfrac12$ cae en la derecha y $\theta'=2\theta-1$: de $\tfrac13$ se pasa a $\tfrac23$ y de $\tfrac23$ a $\tfrac13$, alternando. Con $\theta=\tfrac13$, la mitad izquierda tiene promedio $\alpha_L=1-2\theta=\tfrac13$ y la derecha, $\alpha_R=1$. Con $\theta=\tfrac23$, $\alpha_L=0$ y $\alpha_R=\tfrac23$. En los dos casos $\alpha_L-\alpha_R=-\tfrac23$, y por la demostración del [Lema 8.14](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-promedios), parte (a), el coeficiente es $2^{j/2}\tfrac{\ell}2(\alpha_L-\alpha_R)=-2^{-j/2}/3$ con $\ell=2^{-j}$. La norma sale de que $\|h-E_jh\|_2^2=\sum_{i\ge j}c_i^2=\tfrac19\sum_{i\ge j}2^{-i}=\tfrac29\,2^{-j}$. Con $j=0$ es $\|h\|_2^2-\langle h,1\rangle^2=\tfrac23-\tfrac49$, que coincide. $\blacksquare$

∎

> **Laboratorio interactivo: El sistema de Haar: sube la resolución y mira cómo la aproximación de una función de L² se refina, con el error en norma**
>
> Elige una función y sube la resolución $j$: la escalera azul es el promedio $E_jf$ en los intervalos de largo $2^{-j}$ y la zona naranja entre las curvas es el error. Debajo, un mapa con los coeficientes de Haar: una fila por nivel, una casilla por función de Haar, pintada con intensidad proporcional a su valor absoluto; los niveles que todavía no se suman se ven atenuados. Con el salto en $t=1/3$ cada fila tiene una sola casilla encendida; mueve $t$ a $1/2$ y casi todo se apaga. La lectura da el error $\|f-E_jf\|_2$.
>
> El deslizador de t se pega a 1/3 y a 1/2. Solo importa para la función con salto. Con t = 1/3 hay un solo coeficiente no nulo por nivel; con t = 1/2, solo uno en total.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-lab-4

*Diagrama: **El intervalo que contiene al salto, nivel por nivel.** Cinco filas de casillas, los intervalos diádicos de los niveles 0 a 4, y una línea vertical en $x=1/3$. En cada nivel solo la casilla que contiene a $1/3$ es no nula, con los coeficientes $-0{,}3333$, $-0{,}2357$, $-0{,}1667$, $-0{,}1179$ y $-0{,}0833$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-diagrama-6))

Las dos bases se parecen: una tienda de Faber-Schauder es la integral de una función de Haar.

**Observación 8.18** (Faber-Schauder es la integral de Haar). Para todo $j,k$, $s_{j,k}(x)=2^{j/2+1}\int_0^x\psi_{j,k}(t)\,dt$: la integral de un escalón $+/-$ de altura $2^{j/2}$ sobre dos mitades de largo $2^{-j-1}$ sube linealmente hasta $2^{j/2}2^{-j-1}$ y baja de vuelta a $0$, una tienda de altura $2^{-j/2-1}$. Por eso, si $f(x)=\int_0^xg$, los coeficientes cumplen $c_{j,k}(f)=2^{-j/2-1}\langle g,\psi_{j,k}\rangle$: los de Faber-Schauder de $f$ son los de Haar de $f'$, reescalados. La diferencia es de espacios: Haar es base de $L^p$ y Faber-Schauder, de $C[0,1]$.

*Diagrama: **La tienda es la integral de la función de Haar.** A la izquierda, $\psi_{1,0}$, que vale $\sqrt2$ en $[0,1/4)$ y $-\sqrt2$ en $[1/4,1/2)$. Una flecha «integrar» lleva a la derecha, donde $\int_0^x\psi_{1,0}$ es una tienda de altura $\sqrt2/4$ con vértice en $1/4$. Debajo, la relación entre los coeficientes de Faber-Schauder y los de Haar.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-diagrama-7))

### Práctica (en la terminal): Los coeficientes de Haar de una función con un salto

Vas a calcular con NumPy todos los coeficientes de Haar de los niveles $0$ a $8$ de $h=\mathbb 1_{[1/3,1]}$ y de $\operatorname{sen}(2\pi x)$, y a graficar su valor absoluto por nivel. Trabaja en la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `haar_salto.py` y ejecútalo con `python haar_salto.py`.

```
"""Coeficientes de Haar de una función con un salto: solo los intervalos que contienen al salto quedan grandes.

Uso: python haar_salto.py
"""
import numpy as np
import matplotlib.pyplot as plt

NIVELES = 9                      # niveles 0..8: 511 funciones de Haar
M = 3 * 2**12                    # celdas; 1/3 cae justo en el borde de una celda
x = (np.arange(M) + 0.5) / M

def promedios(valores_por_celda, j):
    """Promedio de la función en cada intervalo diádico de largo 2**-j."""
    return valores_por_celda.reshape(2**j, -1).mean(axis=1)

def coeficientes_haar(valores_por_celda, nivel):
    """<f, psi_{nivel,k}> = 2**(nivel/2) * (integral izquierda - integral derecha) de cada intervalo diádico."""
    prom = promedios(valores_por_celda, nivel + 1)
    izq, der = prom[0::2], prom[1::2]
    return 2 ** (nivel / 2) * (izq - der) / 2 ** (nivel + 1)

salto = (x >= 1 / 3).astype(float)       # h = 1 en [1/3, 1]
suave = np.sin(2 * np.pi * x)            # una función suave, para comparar

print(f"coeficiente de escala <h, 1> = {salto.mean():.6f}")
UMBRAL = 1e-12
for nombre, f in (("h (salto en 1/3)", salto), ("sen(2 pi x)", suave)):
    print(nombre)
    todos = []
    for nivel in range(NIVELES):
        c = coeficientes_haar(f, nivel)
        todos.append(c)
        print(f"  nivel {nivel}: {len(c):3d} coeficientes, max |c| = {np.abs(c).max():.6f}, no nulos: {int(np.sum(np.abs(c) > UMBRAL))}")
    total = int(np.sum(np.abs(np.concatenate(todos)) > UMBRAL))
    print(f"  en total, {total} coeficientes no nulos de {sum(len(c) for c in todos)}")

fig, ejes = plt.subplots(1, 2, figsize=(9, 3.6))
for ax, (nombre, f) in zip(ejes, (("salto en 1/3", salto), ("sen(2πx)", suave))):
    for nivel in range(NIVELES):
        c = np.abs(coeficientes_haar(f, nivel))
        ax.scatter(np.full(len(c), nivel), np.maximum(c, 1e-17), s=6, color="tab:blue", alpha=0.5)
        ax.scatter([nivel], [c.max()], s=24, color="tab:red")
    ax.set_yscale("log")
    ax.set_ylim(1e-6, 1)
    ax.set_xlabel("nivel j")
    ax.set_ylabel("|coeficiente de Haar|")
    ax.set_title(nombre)
fig.tight_layout()
plt.savefig("haar_salto.png")
plt.show()
```

2. Cambia la posición del salto (prueba `x >= 0.5`, que es diádico) y vuelve a correrlo. En esta máquina, la salida fue:

```
coeficiente de escala <h, 1> = 0.666667
h (salto en 1/3)
  nivel 0:   1 coeficientes, max |c| = 0.333333, no nulos: 1
  nivel 1:   2 coeficientes, max |c| = 0.235702, no nulos: 1
  nivel 2:   4 coeficientes, max |c| = 0.166667, no nulos: 1
  nivel 3:   8 coeficientes, max |c| = 0.117851, no nulos: 1
  nivel 4:  16 coeficientes, max |c| = 0.083333, no nulos: 1
  nivel 5:  32 coeficientes, max |c| = 0.058926, no nulos: 1
  nivel 6:  64 coeficientes, max |c| = 0.041667, no nulos: 1
  nivel 7: 128 coeficientes, max |c| = 0.029463, no nulos: 1
  nivel 8: 256 coeficientes, max |c| = 0.020833, no nulos: 1
  en total, 9 coeficientes no nulos de 511
sen(2 pi x)
  nivel 0:   1 coeficientes, max |c| = 0.636620, no nulos: 1
  nivel 1:   2 coeficientes, max |c| = 0.000000, no nulos: 0
  nivel 2:   4 coeficientes, max |c| = 0.131848, no nulos: 4
  nivel 3:   8 coeficientes, max |c| = 0.063316, no nulos: 8
  nivel 4:  16 coeficientes, max |c| = 0.023995, no nulos: 16
  nivel 5:  32 coeficientes, max |c| = 0.008629, no nulos: 32
  nivel 6:  64 coeficientes, max |c| = 0.003064, no nulos: 64
  nivel 7: 128 coeficientes, max |c| = 0.001084, no nulos: 128
  nivel 8: 256 coeficientes, max |c| = 0.000383, no nulos: 256
  en total, 509 coeficientes no nulos de 511
```

**Qué observar:** para el salto, solo un coeficiente por nivel es distinto de cero, el del intervalo que contiene a $1/3$, y valen $-2^{-j/2}/3$ (el $0{,}333333$, $0{,}235702$, $0{,}166667$… de la tabla), de modo que $9$ coeficientes de $511$ describen la función entera hasta el nivel $8$. Para $\operatorname{sen}(2\pi x)$, en cambio, casi todos son no nulos, pero bajan como $2^{-3j/2}$ (cada nivel, a $0{,}35$ del anterior) y los de los niveles finos son diminutos. Esa es la idea de las **ondículas** (*wavelets*) para comprimir: guardar solo los coeficientes grandes, que están donde la función cambia.

## Un espacio con base de Schauder es separable

**Teorema 8.19** (base implica separable). Si un espacio normado $X$ tiene una base de Schauder, es separable.

La idea: las combinaciones finitas con coeficientes racionales son numerables, y bastan para acercarse a cualquier vector.

**Demostración · [Teorema 8.19](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-separable).** Sea $D$ el conjunto de las combinaciones $\sum_{n\le N}r_ne_n$ con $N\ge1$ y $r_n\in\mathbb Q$ (o en $\mathbb Q+i\mathbb Q$ si $\mathbb K=\mathbb C$). Es numerable: es una unión numerable, sobre $N$, de conjuntos en biyección con $\mathbb Q^N$. Sea $x=\sum a_ne_n$ y $\varepsilon>0$. Elige $N$ con $\|x-P_Nx\|<\varepsilon/2$, y racionales $r_n$ con $|a_n-r_n|\,\|e_n\|<\varepsilon/(2N)$ para $n\le N$. Entonces

$$
\Big\|x-\sum_{n\le N}r_ne_n\Big\|\le\|x-P_Nx\|+\sum_{n\le N}|a_n-r_n|\,\|e_n\|<\tfrac\varepsilon2+\tfrac\varepsilon2=\varepsilon .\tag{8.8}
$$

Así $D$ es denso. $\blacksquare$

∎

Un recíproco más fuerte sirve de criterio negativo: un espacio no separable no puede tener ninguna base.

**Ejemplo 8.20** (ℓ^∞ y L^∞ no tienen base). Para cada $A\subseteq\mathbb N$ sea $\mathbb 1_A\in\ell^\infty$. Si $A\ne B$, $\|\mathbb 1_A-\mathbb 1_B\|_\infty=1$. Las bolas abiertas de radio $\tfrac12$ centradas en los $\mathbb 1_A$ son disjuntas y no numerables (hay $2^{\aleph_0}$ subconjuntos), y un conjunto denso tiene un punto en cada una, así que no puede ser numerable: $\ell^\infty$ no es separable. Del mismo modo, las $\mathbb 1_{[0,t]}$, con $t\in[0,1]$, están a distancia $1$ entre sí en $L^\infty[0,1]$. Por el [Teorema 8.19](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-separable), ninguno de los dos tiene base de Schauder.

*Diagrama: **Quién tiene base y cuál.** Una tabla con una fila por espacio: $\ell^p$ ($1\le p<\infty$) y $c_0$, con la canónica; $c$, con la canónica precedida por el vector de unos; $C[0,1]$, con Faber-Schauder; $L^p[0,1]$ ($1\le p<\infty$), con Haar; $\ell^\infty$ y $L^\infty[0,1]$, no separables y sin base; $c_{00}$, no completo, con la canónica como base de Hamel numerable. En verde los que tienen base, en naranja los que no.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-diagrama-8))

La implicación inversa, «separable ⇒ tiene base», es el problema de la sección 7.

## Los proyectores de la base son uniformemente acotados (con Banach-Steinhaus)

Hasta aquí las coordenadas $e_n^*$ y los proyectores $P_N$ son solo lineales. En un espacio de Banach, el hecho de que $P_Nx$ converge para cada $x$ obliga a algo mucho más fuerte, que usa dos teoremas de la parte 2 del curso: la completitud y la inversa acotada ([cap. 6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html)).

**Lema 8.21** (la norma que mira todas las sumas parciales). Sea $(e_n)$ una base de un espacio de Banach $X$. Entonces $|||x|||=\sup_N\|P_Nx\|$ es una norma en $X$ con $\|x\|\le|||x|||<\infty$, y $(X,|||\cdot|||)$ es completo.

**Demostración · [Lema 8.21](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-norma-triple).** Es finita porque $(P_Nx)$ converge, y por tanto está acotada; es una norma porque cada $P_N$ es lineal y $\|x\|=\lim\|P_Nx\|\le|||x|||$ fuerza $|||x|||=0\Rightarrow x=0$. Sea $(x^{(m)})$ de Cauchy para $|||\cdot|||$, y $\varepsilon>0$ con $|||x^{(m)}-x^{(l)}|||<\varepsilon$ para $m,l\ge m_0$.

Para cada $N$, $(P_Nx^{(m)})_m$ es de Cauchy en $X$ (pues $\|P_N(\cdot)\|\le|||\cdot|||$). Está en $\operatorname{span}(e_1,\dots,e_N)$, de dimensión finita, así que converge a un $y_N$ de ese subespacio, y por la equivalencia de normas en dimensión finita ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)) sus coordenadas convergen: para cada $n$, $e_n^*(x^{(m)})\to a_n$, y $y_N=\sum_{n\le N}a_ne_n$ (las coordenadas $n\le N$ de $P_Nx^{(m)}$ no dependen de $N$). Haciendo $l\to\infty$ en $\|P_Nx^{(m)}-P_Nx^{(l)}\|<\varepsilon$:

$$
\|P_Nx^{(m)}-y_N\|\le\varepsilon\qquad\text{para todo }N\text{ y todo }m\ge m_0.\tag{8.9}
$$

Las $y_N$ son de Cauchy: $\|y_N-y_{N'}\|\le2\varepsilon+\|P_Nx^{(m)}-P_{N'}x^{(m)}\|$, y el último término tiende a $0$ con $N,N'$ porque la serie de $x^{(m)}$ converge. Como $X$ es completo, $y_N\to x$, y entonces $x=\sum a_ne_n$ es un vector de $X$ con $P_Nx=y_N$. Por la [(8.9)](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#eq:af08-unif), $|||x^{(m)}-x|||\le\varepsilon$ para $m\ge m_0$. $\blacksquare$

∎

**Teorema 8.22** (los proyectores de una base están uniformemente acotados). Si $(e_n)$ es una base de un espacio de Banach $X$, existe $K\ge1$ con $\|P_N\|\le K$ para todo $N$. En particular cada $e_n^*$ es continua, con $\|e_n^*\|\,\|e_n\|\le2K$.

La constante $K=\sup_N\|P_N\|$ es la **constante de la base** (*basis constant*); si $K=1$ la base es **monótona** (*monotone*).

**Demostración · [Teorema 8.22](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-acotados).** La identidad $I:(X,|||\cdot|||)\to(X,\|\cdot\|)$ es lineal, biyectiva y continua, porque $\|x\|\le|||x|||$; los dos espacios son de Banach (el primero por el [Lema 8.21](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-norma-triple)). Por el teorema de la inversa acotada ([cap. 6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html)), $I^{-1}$ es continua: existe $K$ con $|||x|||\le K\|x\|$. Entonces $\|P_Nx\|\le|||x|||\le K\|x\|$. Además $e_n^*(x)e_n=P_nx-P_{n-1}x$, así que $|e_n^*(x)|\,\|e_n\|\le2K\|x\|$. $\blacksquare$

∎

**Observación 8.23** (por qué Banach-Steinhaus no basta por sí solo). El título de la sección dice «con Banach-Steinhaus» porque el [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html) y el [cap. 6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html) salen del mismo teorema de Baire, y la demostración de arriba usa su versión de la inversa acotada. Hay una tentación que es circular: «$(P_Nx)_N$ converge para cada $x$ y los $P_N$ son continuos, luego Banach-Steinhaus da $\sup_N\|P_N\|<\infty$». El paso «cada $P_N$ es continuo» es justo lo que no se tiene todavía: $P_N=\sum_{n\le N}e_n^*(\cdot)\,e_n$ es continuo para $\|\cdot\|$ si y solo si lo son las coordenadas $e_n^*$, y eso solo se sabe tras comparar $|||\cdot|||$ con $\|\cdot\|$, que ya entrega la constante $K$. Lo que sí es gratis es que cada $P_N$ es continuo para $|||\cdot|||$ con norma $\le1$, porque $|||P_Nx|||=\sup_M\|P_{\min(M,N)}x\|\le|||x|||$; pero pasar de $|||\cdot|||$ a $\|\cdot\|$ es la inversa acotada.

*Diagrama: **La demostración de que los proyectores están acotados.** Seis cajas en columna: $X$ de Banach con base; la norma $|||x|||=\sup_N\|P_Nx\|$; completitud de $(X,|||\cdot|||)$; la identidad continua y biyectiva; la inversa acotada del cap. 6 con $|||x|||\le K\|x\|$; la conclusión $\|P_N\|\le K$ y $|e_n^*(x)|\,\|e_n\|\le2K\|x\|$. Al costado, el teorema que justifica cada paso.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-diagrama-9))

Para las bases de las secciones anteriores la constante es $1$: la canónica de $c_0$ y $\ell^p$ (el [Teorema 8.6](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-canonica)), la de Faber-Schauder ([Teorema 8.11](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-faber-schauder)) y la de Haar ([Teorema 8.15](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-haar-base)). El [Teorema 8.22](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-acotados) también funciona como criterio negativo, y el [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html) ya dio el dato:

**Ejemplo 8.24** (el sistema trigonométrico no es base de C₂π). En $C[-\pi,\pi]$ el sistema $1,\cos x,\operatorname{sen}x,\cos2x,\dots$ ni siquiera genera: sus combinaciones son periódicas y no todas las continuas lo son. El argumento vale en $C_{2\pi}$, el espacio de continuas $2\pi$-periódicas del [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html). Las sumas parciales de Fourier $S_n$ son los proyectores del sistema en $C_{2\pi}$. Como $|S_nf(0)|=|\varphi_n(f)|$ y $\|\varphi_n\|=L_n$ (la constante de Lebesgue del cap. 5), $\|S_n\|\ge L_n$, que vale $1{,}435991$ ($n=1$), $2{,}223357$ ($10$), $3{,}138780$ ($100$) y $4{,}070164$ ($1000$): crece como $\tfrac4{\pi^2}\ln n$. Si fuera una base, el [Teorema 8.22](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-acotados) la acotaría. No lo es. En $L^2$ es otra historia: ahí es una base ortonormal ([cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html)).

## El problema de la base y el contraejemplo de Enflo (1973)

Los espacios clásicos tienen bases: la canónica en $c_0$ y $\ell^p$ (con $p<\infty$), Faber-Schauder (Faber, 1910; Schauder, 1927) en $C[0,1]$, Haar (1909-1910) en $L^p[0,1]$. Eso sugiere la pregunta que Banach dejó en su libro de 1932: ¿tiene base **todo** espacio de Banach separable? Stanisław Mazur ofreció por ella, en 1936, un ganso vivo.

Para ver por qué la respuesta es no, hace falta una propiedad que una base obliga a cumplir.

**Definición 8.25** (propiedad de aproximación). Un espacio de Banach $X$ tiene la **propiedad de aproximación** (*approximation property*) si para todo compacto $C\subseteq X$ y todo $\varepsilon>0$ hay un operador acotado $T:X\to X$ de **rango finito** (*finite rank*: imagen de dimensión finita) con $\|Tx-x\|<\varepsilon$ para todo $x\in C$.

**Proposición 8.26** (base implica aproximación). Todo espacio de Banach con base de Schauder tiene la propiedad de aproximación.

**Demostración · [Proposición 8.26](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-base-pa).** Sean $C$ compacto, $\varepsilon>0$, y $K$ la constante de la base ([Teorema 8.22](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-acotados)). Como $C$ es **totalmente acotado** (*totally bounded*: para cada $\delta>0$ lo cubren finitas bolas de radio $\delta$), hay puntos $x_1,\dots,x_m\in C$ tales que todo $x\in C$ queda a distancia menor que $\delta=\varepsilon/(3(K+1))$ de algún $x_i$. Elige $N$ con $\|P_Nx_i-x_i\|<\varepsilon/3$ para $i\le m$ (son finitos). Para $x\in C$ y $x_i$ cercano,

$$
\|P_Nx-x\|\le\|P_N(x-x_i)\|+\|P_Nx_i-x_i\|+\|x_i-x\|\le K\delta+\tfrac\varepsilon3+\delta<\varepsilon .\tag{8.10}
$$

Y $P_N$ tiene rango $N$. $\blacksquare$

∎

**Teorema 8.27** (Enflo, 1973). Existe un espacio de Banach separable sin la propiedad de aproximación. Por la [Proposición 8.26](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-base-pa), no tiene base de Schauder.

El teorema se **enuncia con referencia** y no se demuestra aquí: la construcción de Per Enflo, publicada en nueve páginas de *Acta Mathematica* 130 (1973), es una construcción combinatoria delicada que ocupa por sí sola un curso. Resuelve el problema de la base y el de la aproximación (planteado por Grothendieck en 1955) a la vez. Mazur había prometido el ganso en 1936 y, según se cuenta, lo entregó en 1972. Después aparecieron ejemplos más cercanos a los espacios de operadores: el de los operadores acotados de $\ell^2$ en sí mismo tampoco tiene la propiedad de aproximación (Szankowski, 1981).

*Diagrama: **¿Tiene una base un espacio de Banach $X$?** Un diagrama de flujo. Primera pregunta: ¿$X$ es separable? Si no, no tiene base ($\ell^\infty$, $L^\infty$). Si sí: ¿se conoce un sistema con envolvente densa y proyectores acotados? Si sí, es una base. Si no: ¿tiene la propiedad de aproximación? Si no, no tiene base (Enflo, 1973); si sí, ningún criterio general decide y hay que construir la base.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#08-diagrama-10))

> **En la práctica.** **Las ondículas son bases de Schauder con ventanas.** La compresión de imágenes y de señales guarda solo los coeficientes grandes de un desarrollo en una base de ondículas, el sistema de Haar y sus parientes más suaves. La biblioteca `PyWavelets` (`pywt.wavedec` con la ondícula `'haar'`) calcula los coeficientes por niveles como los de la práctica; JPEG 2000 (*Joint Photographic Experts Group*, grupo conjunto de expertos en fotografía) usa otras ondículas, no las de Haar, pero con la misma idea de niveles. En elementos finitos y en las mallas dispersas (*sparse grids*), la **base jerárquica** de funciones sombrero es, en una variable, el sistema de Faber-Schauder: al refinar la malla solo se agregan las tiendas del nivel nuevo, y su coeficiente mide cuánto se equivocaba el nivel anterior. Un asistente de demostración como Lean con su biblioteca `mathlib` formaliza estos espacios con `NormedSpace` y `ContinuousLinearMap`.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Demuestra que para $x=(1/n)\in\ell^2$, $\|x-P_Nx\|_2<1/\sqrt N$, y compara con $\|x-P_{10}x\|_2=0{,}308490$.

**Pista.** Compara $\sum_{n>N}1/n^2$ con $\sum_{n>N}\big(\tfrac1{n-1}-\tfrac1n\big)$.

**Solución.** Para $n\ge2$, $\tfrac1{n^2}<\tfrac1{n(n-1)}=\tfrac1{n-1}-\tfrac1n$. Sumando desde $N+1$ la serie telescópica da $\tfrac1N$, así que $\|x-P_Nx\|_2^2<\tfrac1N$. Con $N=10$, $1/\sqrt{10}=0{,}3162>0{,}3085$: la cota es buena.

**Ejercicio 8.2** ★☆☆. Calcula los coeficientes de Faber-Schauder de $f(x)=x^2$ y el error $\|x^2-I_jx^2\|_\infty$.

**Pista.** $c_{j,k}=f(m)-\tfrac{f(a)+f(b)}2$ con $m=\tfrac{a+b}2$ y $b-a=2^{-j}$.

**Solución.** Para $x^2$, $m^2-\tfrac{a^2+b^2}2=-\tfrac{(b-a)^2}4=-4^{-j-1}$: todos los coeficientes del nivel $j$ valen $-4^{-j-1}$ ($-0{,}25$, $-0{,}0625$, $-0{,}015625$, …). La poligonal $I_jx^2$ queda por encima de la parábola, y el error máximo es el del punto medio de una celda: $\|x^2-I_jx^2\|_\infty=4^{-j-1}$.

**Ejercicio 8.3** ★★☆. Demuestra que $(\mathbf 1,e_1,e_2,\dots)$ es una base de Schauder de $c$, donde $\mathbf 1=(1,1,1,\dots)$.

**Pista.** Si $x_n\to L$, escribe $x=L\mathbf 1+\sum(x_n-L)e_n$.

**Solución.** Sea $x\in c$ con límite $L$. Entonces $x-L\mathbf 1\in c_0$, y por el [Teorema 8.6](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-canonica) es la serie $\sum(x_n-L)e_n$, que converge en $\|\cdot\|_\infty$. Así $x=L\mathbf 1+\sum(x_n-L)e_n$. Unicidad: si $x=b\mathbf 1+\sum a_ne_n$ converge en norma, tomando el límite de las coordenadas ($a_n\to0$ porque las sumas parciales convergen) queda $L=b$, y luego $a_n=x_n-L$ coordenada a coordenada.

**Ejercicio 8.4** ★★☆. Sea $E_j$ el promedio diádico. Demuestra que $E_j$ es positivo ($f\ge0\Rightarrow E_jf\ge0$), que $\|E_jf\|_1=\|f\|_1$ si $f\ge0$, y que $\|E_j\|=1$ en $L^p$ para todo $1\le p\le\infty$.

**Pista.** El promedio de una función no negativa es no negativo. Para la norma, evalúa en $f=\mathbb 1$.

**Solución.** Un promedio de valores $\ge0$ es $\ge0$. Si $f\ge0$, $\int E_jf=\sum_k2^j\int_{I_{j,k}}f\cdot2^{-j}=\int f$, que es la igualdad en $L^1$. Por el [Lema 8.14](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-promedios), parte (b), $\|E_j\|\le1$; con $f=\mathbb 1$, $E_j\mathbb 1=\mathbb 1$ y se alcanza la igualdad.

**Ejercicio 8.5** ★★☆. Comprueba con los coeficientes de la galería que $\|h\|_2^2=\langle h,1\rangle^2+\sum_{j\ge0}c_j^2$, con $h=\mathbb 1_{[1/3,1]}$.

**Pista.** $c_j=-2^{-j/2}/3$, así que $c_j^2=\tfrac19\,2^{-j}$.

**Solución.** $\|h\|_2^2=\int_{1/3}^11=\tfrac23$. $\langle h,1\rangle^2=\tfrac49$. $\sum_jc_j^2=\tfrac19\sum_{j\ge0}2^{-j}=\tfrac29$. Suman $\tfrac49+\tfrac29=\tfrac23$. Es la identidad de Parseval para el sistema de Haar, que el [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html) demuestra en general.

**Ejercicio 8.6** ★★☆. Demuestra que $\ell^1$ tiene base de Schauder pero su dual $(\ell^1)^*=\ell^\infty$ no. ¿Qué dice eso de pasar a duales?

**Pista.** Mira el [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html) para $(\ell^1)^*$ y el ejemplo de la sección 5 para $\ell^\infty$.

**Solución.** La canónica es base de $\ell^1$ ([Teorema 8.6](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-canonica)). Por el [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html), $(\ell^1)^*=\ell^\infty$, que no es separable, así que no tiene base por el [Teorema 8.19](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-separable). Tener base no se hereda al dual.

**Ejercicio 8.7** ★★★. Demuestra que los monomios $1,x,x^2,\dots$ no son una base de Schauder de $C[0,1]$.

**Pista.** Si lo fueran, el [Teorema 8.22](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html#af08-acotados) daría $\|e_n^*\|\le2K$. Usa el polinomio de Chebyshev trasladado $T_n(2x-1)$, de norma $1$ en $[0,1]$.

**Solución.** Si $(x^n)_{n\ge0}$ fuera una base, $\|e_n^*\|\,\|x^n\|\le2K$ con $\|x^n\|_\infty=1$, así que $\|e_n^*\|\le2K$ para todo $n$. Para el polinomio $p=T_n(2x-1)$, que es una combinación finita de monomios, el coeficiente de $x^n$ es $e_n^*(p)=2^{2n-1}$ (el coeficiente principal de $T_n(2x-1)$), y $\|p\|_\infty=1$. Entonces $\|e_n^*\|\ge2^{2n-1}$, que no está acotado. Contradicción.

**Ejercicio 8.8** ★★★. Demuestra que si $(e_n)$ es una base de un espacio de Banach $X$ y $x^*\in X^*$, entonces $x^*(x)=\sum e_n^*(x)\,x^*(e_n)$ para todo $x\in X$.

**Pista.** Aplica $x^*$, que es continua, a $P_Nx$ y pasa al límite.

**Solución.** $P_Nx\to x$ en norma y $x^*$ es continua, así que $x^*(x)=\lim x^*(P_Nx)=\lim\sum_{n\le N}e_n^*(x)x^*(e_n)$ por la linealidad. Es la serie que dice que $x^*$ queda determinada por sus valores $x^*(e_n)$ en la base.

## Con la IA

### Prompt para la IA: Ponme a prueba con bases

```
Dame un espacio de sucesiones o de funciones (con una norma) y un sistema candidato $(e_n)$. Yo diré si es base de Schauder, calculando $\|x-P_Nx\|$ para un vector concreto y decidiendo si converge, si hay unicidad y si los proyectores están acotados. Corrige cada paso, y si me equivoco, dame un vector para el que falle.
```

### Prompt para la IA: Revisa mi demostración de que Haar es base

```
Te voy a pasar mi demostración de que el sistema de Haar es una base de $L^p[0,1]$. Revisa que use la desigualdad de Jensen para acotar $E_j$, que la convergencia de $E_jf$ pase de las continuas a toda $f$ con el argumento de las tres $\varepsilon$ y que trate las sumas parciales intermedias de un nivel. Señala el primer error sin darme la demostración correcta.
```

## La idea clave

Una base de Schauder escribe cada vector como una serie que converge en norma, de una sola manera, y sus proyectores quedan todos acotados por una constante. La canónica lo es en $c_0$ y en $\ell^p$ con $p<\infty$ (y no en $\ell^\infty$); Faber-Schauder, hecha de tiendas de campaña, lo es en $C[0,1]$; Haar, hecha de promedios diádicos, lo es en $L^p[0,1]$ con $p<\infty$. Un espacio con base es separable, pero Enflo mostró en 1973 que el recíproco falla. **En dimensión infinita una base no da combinaciones finitas sino series, y la convergencia depende de la norma.**

## Pruébate

### Pruébate

- **¿Qué diferencia a una base de Hamel de una de Schauder?**
  Respuesta: La de Hamel pide combinaciones finitas; la de Schauder, series que convergen en norma.
- **¿Por qué un espacio de Banach de dimensión infinita no tiene base de Hamel numerable?**
  Respuesta: Sería unión numerable de subespacios finitos, cerrados y sin interior, lo que prohíbe el teorema de Baire.
- **¿Es la base canónica una base de $\ell^\infty$?**
  Respuesta: No: para $x=(1,1,1,\dots)$, $\|x-P_Nx\|_\infty=1$ para todo $N$.
- **¿Por qué los proyectores de Haar tienen norma $\le1$ en $L^p$?**
  Respuesta: Porque $P_jf$ es un promedio en intervalos diádicos y, por Jensen, un promedio no aumenta la norma.
- **¿Qué dice Banach-Steinhaus de los proyectores de una base?**
  Respuesta: Que $\sup_N\|P_N\|<\infty$, porque $P_Nx$ converge, y por tanto está acotada, para cada $x$.
- **¿Qué probó Enflo en 1973?**
  Respuesta: Que hay un espacio de Banach separable sin la propiedad de aproximación, y por tanto sin base de Schauder.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una base incondicional de Schauder y por qué la canónica de $\ell^p$ lo es pero Faber-Schauder en $C[0,1]$ no?
   Pista: busca «unconditional basis Schauder».
2. ¿Qué es el sistema de Franklin y por qué es una base ortonormal de $C[0,1]$ y de $L^2[0,1]$?
   Pista: busca «Franklin system orthonormalization Faber Schauder».
3. ¿Qué son las ondículas de Daubechies y en qué se parecen a Haar y en qué la mejoran?
   Pista: busca «Daubechies wavelets compact support smoothness».
4. ¿Qué es una base de Markushevich y por qué todo espacio separable tiene una?
   Pista: busca «Markushevich basis separable Banach space».
5. ¿Qué es la propiedad de aproximación métrica y por qué la propiedad de aproximación no implica la acotada (Figiel y Johnson, 1973)?
   Pista: busca «metric approximation property Figiel Johnson».

## Para saber más

### Para saber más

- [Schauder basis](https://en.wikipedia.org/wiki/Schauder_basis) · la definición, los ejemplos clásicos y el problema de la base con el ganso de Mazur, en inglés
- [Faber–Schauder system](https://en.wikipedia.org/wiki/Faber%E2%80%93Schauder_system) · el sistema de tiendas de campaña en C[0,1], en inglés
- [Haar wavelet](https://en.wikipedia.org/wiki/Haar_wavelet) · el sistema de Haar y su uso en compresión, en inglés
- [Approximation property](https://en.wikipedia.org/wiki/Approximation_property) · la propiedad de aproximación y su relación con las bases, en inglés
- [Per Enflo](https://en.wikipedia.org/wiki/Per_Enflo) · el matemático que resolvió el problema de la base, en inglés
- [The Scottish Book](https://en.wikipedia.org/wiki/Scottish_Book) · el cuaderno de problemas del café escocés de Lwów, donde Mazur propuso el suyo, en inglés
- [PyWavelets](https://pywavelets.readthedocs.io/en/latest/) · ondículas en Python, con la de Haar, en inglés
- [Hamel basis](https://en.wikipedia.org/wiki/Hamel_basis) · la base de Hamel y su existencia por el lema de Zorn, en inglés

---

# Topologías débiles y el teorema de Banach-Alaoglu

*En dimensión infinita la bola cerrada deja de ser compacta (cap. 2), y sin compacidad se pierden las subsucesiones convergentes y los mínimos. Este capítulo cambia la pregunta: en lugar de pedir que dos vectores estén cerca en norma, pide que todas las funcionales continuas les den valores cercanos. Esa topología, la débil, tiene menos abiertos y por tanto más compactos; su gemela en el dual, la débil-estrella, hace compacta la bola de X*, que es el teorema de Banach-Alaoglu, demostrado aquí con el teorema de Tijonov (Tychonoff). Después, el lema de Mazur dice qué sobrevive de la norma (los convexos cerrados), y en un espacio reflexivo toda sucesión acotada tiene una subsucesión débilmente convergente, con la consecuencia práctica de que una función convexa continua alcanza su mínimo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) se demostró lo que más se echa de menos al salir de $\mathbb R^n$: la bola cerrada de un espacio normado es compacta solo si la dimensión es finita. Sin eso no hay teorema de Bolzano-Weierstrass, y sin Bolzano-Weierstrass no hay manera de probar que un problema de minimizar tiene solución.

La salida es una idea de la topología: **compacto significa que hay pocos abiertos**. Si se quitan abiertos, cada recubrimiento tiene menos maneras de ser un recubrimiento, y los compactos aumentan. Se trata de quitar los abiertos justos: los que sobran para seguir viendo todas las funcionales continuas, que son las «medidas» con las que el [cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html) mostró que se distinguen los vectores.

## La topología débil: la más pobre que deja continuas a las funcionales

> **Imagínalo así.** Un objeto que solo conoces por sus sombras. Dos objetos con las mismas tres sombras, sobre el suelo y sobre dos paredes, «parecen» iguales aunque difieran por detrás; con las sombras en todas las direcciones, no. La topología débil dice que dos vectores están cerca cuando sus sombras sobre finitas funcionales están cerca.

**Definición 9.1** (topología débil). Sea $X$ un espacio normado sobre $\mathbb K$. La **topología débil** (*weak topology*) $\sigma(X,X^*)$ es la que tiene por entornos básicos de $x_0\in X$ los conjuntos

$$
V(x_0;f_1,\dots,f_n;\varepsilon)=\{x\in X:\ |f_i(x-x_0)|<\varepsilon,\ i=1,\dots,n\},\qquad f_i\in X^*,\ \varepsilon>0 .\tag{9.1}
$$

Un conjunto es **débilmente abierto** si contiene un entorno de este tipo de cada uno de sus puntos.

Un entorno débil impone finitas condiciones, cada una sobre una funcional, y deja libre todo lo demás. La figura lo contrasta con un entorno de la norma.

*Diagrama: **Entornos de la norma y de la topología débil.** Dos paneles que representan un espacio normado. A la izquierda, un entorno de la norma: un disco acotado de radio $\varepsilon$ alrededor de $x_0$. A la derecha, entornos de la topología débil: una franja $\{|f_1(x-x_0)|<\varepsilon\}$, que no está acotada, y una segunda franja $\{|f_2(x-x_0)|<\varepsilon\}$ que la cruza. La nota explica que en dimensión infinita, finitas franjas dejan libre un subespacio entero.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-diagrama-1))

**Proposición 9.2** (propiedades de la topología débil). Sea $X$ un espacio normado.

(a) $\sigma(X,X^*)$ es la topología más pobre (con menos abiertos) para la cual toda $f\in X^*$ es continua.

(b) Es de Hausdorff y más pobre que la topología de la norma: todo débilmente abierto es abierto en norma.

(c) Todo entorno débil $V(x_0;f_1,\dots,f_n;\varepsilon)$ contiene el subespacio afín $x_0+M$ con $M=\bigcap_i\ker f_i$. Si $\dim X=\infty$, $M\ne\{0\}$, y por tanto **ningún conjunto débilmente abierto y no vacío es acotado en norma**.

(d) Si $\dim X<\infty$, la topología débil coincide con la de la norma.

**Demostración · [Proposición 9.2](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-debil-prop).** (a) Sea $\tau$ la topología generada por los $f^{-1}(U)$, con $f\in X^*$ y $U\subseteq\mathbb K$ abierto. Toda topología que haga continuas a las funcionales contiene a $\tau$. Y $\tau=\sigma(X,X^*)$: un entorno básico $V(x_0;f_i;\varepsilon)=\bigcap_if_i^{-1}\big(B(f_i(x_0),\varepsilon)\big)$ es una intersección finita de elementos de $\tau$, y si $x_0\in\bigcap_if_i^{-1}(U_i)$, con $\varepsilon$ tal que $B(f_i(x_0),\varepsilon)\subseteq U_i$ el entorno $V(x_0;f_i;\varepsilon)$ queda dentro.

(b) Cada $f$ es continua en norma, así que cada $f^{-1}(U)$ es abierto en norma, y las intersecciones finitas también. Si $x\ne y$, el [cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html) da $f\in X^*$ con $f(x)\ne f(y)$; los entornos $\{|f(\cdot)-f(x)|<\delta\}$ y $\{|f(\cdot)-f(y)|<\delta\}$, con $\delta=|f(x)-f(y)|/2$, son disjuntos.

(c) Si $x\in x_0+M$, todas las $f_i(x-x_0)$ valen $0<\varepsilon$. La aplicación lineal $T:X\to\mathbb K^n$, $Tx=(f_1(x),\dots,f_n(x))$, tiene núcleo $M$. Si $\dim X=\infty$, $T$ no puede ser inyectiva (la imagen tiene dimensión $\le n$), y hay $v\ne0$ en $M$. Entonces $x_0+tv$, $t\in\mathbb K$, está en el entorno y $\|x_0+tv\|\to\infty$. Todo abierto débil no vacío contiene un entorno de uno de sus puntos, y no es acotado.

(d) Sea $b_1,\dots,b_n$ una base y $b_i^*$ sus funcionales coordenadas, continuas porque $\dim X<\infty$ ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)). La norma $\|x\|'=\sum|b_i^*(x)|$ es equivalente a $\|\cdot\|$: $\|x\|\le C\|x\|'$. Para $\varepsilon>0$, el entorno débil $V(0;b_1^*,\dots,b_n^*;\varepsilon/(nC))$ está dentro de $B(0,\varepsilon)$: si $|b_i^*(x)|<\varepsilon/(nC)$ para todo $i$, entonces $\|x\|\le C\|x\|'<\varepsilon$. Así, toda bola contiene un entorno débil de su centro y todo abierto de norma es débilmente abierto. $\blacksquare$

∎

**Corolario 9.3** (en dimensión infinita, las bolas no son entornos débiles). Si $\dim X=\infty$, ninguna bola $B(x_0,r)$ contiene un entorno débil de $x_0$. La norma $x\mapsto\|x\|$ es continua para la topología de la norma, pero no para la débil.

## Convergencia débil: la base canónica de ℓ² converge débilmente a 0 sin converger en norma

**Definición 9.4** (convergencia débil). Una sucesión $(x_n)$ de $X$ **converge débilmente** (*converges weakly*) a $x$, y se escribe $x_n\rightharpoonup x$, si $f(x_n)\to f(x)$ para toda $f\in X^*$. Es exactamente la convergencia de $(x_n)$ en la topología $\sigma(X,X^*)$, porque los entornos básicos [(9.1)](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#eq:af09-entorno) piden finitas desigualdades $|f_i(x_n-x)|<\varepsilon$ para $n$ grande.

Cada espacio de la galería ya conoce su dual: en $\ell^2$ las funcionales son los productos $x\mapsto\langle x,y\rangle$ con $y\in\ell^2$, así que $x_n\rightharpoonup x$ significa $\langle x_n,y\rangle\to\langle x,y\rangle$ para todo $y\in\ell^2$ ([cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html)). Antes de buscar teoremas, conviene apostar. El laboratorio da ocho sucesiones de $\ell^2$ de aspecto parecido; para cada una, ¿converge en norma, solo débilmente, o de ninguna de las dos maneras?

**Observación 9.5** (La galería). Vuelven la base canónica $e_n$ de $\ell^p$ (entró en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html); su dual, en el [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html)) y los espacios $L^p$ de Teoría de la medida, ahora con $L^2[0,\pi]$ y la sucesión $\operatorname{sen}(nx)$. Más adelante entran $c_0$, $\ell^1$ y $\ell^\infty$ (cap. 1), $C[0,1]$ ([cap. 3](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html)) y el desplazamiento derecho de $\ell^2$ ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)).

> **Laboratorio interactivo: Predice la convergencia: para eₙ/n, eₙ, eₙ + e₁ y n·eₙ en ℓ² (y otras cuatro), apuesta si convergen en norma, solo débilmente o en ninguna, y la página lo comprueba con las funcionales que eliges**
>
> Elige una sucesión $(x_n)$ de $\ell^2$ y apuesta con uno de los tres botones. Hasta que apuestes, las gráficas están vacías. Después aparecen la distancia en norma $\|x_n-L\|_2$ a un candidato a límite $L$ y el producto $\langle x_n-L,y\rangle$ con la funcional $y$ que elijas en la lista. El deslizador llega hasta $n=300$. Una funcional sola no demuestra convergencia débil, pero una que no converge la refuta: prueba con varias $y$. La lectura dice si acertaste y por qué. Ocho sucesiones, tres respuestas posibles.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-lab-1

Detrás de los números hay cinco hechos.

**Proposición 9.6** (primeras propiedades de la convergencia débil). Sean $x_n\rightharpoonup x$ en un normado $X$.

(a) Si $x_n\to x$ en norma, entonces $x_n\rightharpoonup x$.

(b) El límite débil es único.

(c) La sucesión está **acotada**: $\sup_n\|x_n\|<\infty$.

(d) $\|x\|\le\liminf_n\|x_n\|$.

(e) Si además $f_n\to f$ en norma en $X^*$, entonces $f_n(x_n)\to f(x)$.

**Demostración · [Proposición 9.6](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-conv-prop).** (a) $|f(x_n)-f(x)|\le\|f\|\,\|x_n-x\|\to0$ para cada $f\in X^*$.

(b) Si $x_n\rightharpoonup x$ y $x_n\rightharpoonup y$, $f(x)=f(y)$ para toda $f$, y $x=y$ porque el dual separa puntos ([cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html)).

(c) Sea $J:X\to X^{**}$ la inyección canónica. Para cada $f\in X^*$, $(Jx_n)(f)=f(x_n)$ converge, y por tanto está acotada. El dual $X^*$ es de Banach y los $Jx_n$ son funcionales continuas sobre él, así que el [principio de acotación uniforme](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html) da $\sup_n\|Jx_n\|<\infty$; y $\|Jx_n\|=\|x_n\|$ porque $J$ es una isometría ([cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html)).

(d) Si $x\ne0$, existe $f\in X^*$ con $\|f\|=1$ y $f(x)=\|x\|$ ([cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html)). Entonces $\|x\|=\lim|f(x_n)|\le\liminf\|x_n\|$.

(e) Por (c), $M=\sup\|x_n\|<\infty$, y

$$
|f_n(x_n)-f(x)|\le\|f_n-f\|\,\|x_n\|+|f(x_n)-f(x)|\le M\|f_n-f\|+|f(x_n)-f(x)|\to0 .\qquad\blacksquare\tag{9.2}
$$

∎

La parte (d) dice que la norma «solo puede bajar» en el límite débil: la masa se puede escapar, pero no aparecer.

En los espacios $\ell^p$ la convergencia débil se decide coordenada a coordenada, con una sola condición extra.

**Teorema 9.7** (convergencia débil en ℓᵖ, 1 < p < ∞). Sean $x_n,x\in\ell^p$ con $1<p<\infty$. Entonces $x_n\rightharpoonup x$ si y solo si (i) $\sup_n\|x_n\|_p<\infty$ y (ii) $x_n(k)\to x(k)$ para cada coordenada $k$.

La idea: se corta $y$ en una parte finita, donde vale (ii), y una cola pequeña, donde vale (i).

**Demostración · [Teorema 9.7](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-debil-lp).** ($\Rightarrow$) La condición (i) es la parte (c) de la proposición anterior. La coordenada $k$, $x\mapsto x(k)$, es una funcional de norma $1$, y da (ii).

($\Leftarrow$) Sea $M=\sup_n\|x_n\|_p$, $y\in\ell^q=(\ell^p)^*$ con $\tfrac1p+\tfrac1q=1$ ([cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html)) y $\varepsilon>0$. Como $q<\infty$, existe $K$ con $\big(\sum_{k>K}|y_k|^q\big)^{1/q}<\varepsilon$. Por la desigualdad de Hölder en la cola,

$$
\Big|\sum_ky_k\big(x_n(k)-x(k)\big)\Big|\le\sum_{k\le K}|y_k|\,|x_n(k)-x(k)|+\Big(\sum_{k>K}|y_k|^q\Big)^{1/q}\|x_n-x\|_p ,\tag{9.3}
$$

y el primer término tiende a $0$ por (ii), porque es una suma finita. El segundo es a lo más $\varepsilon(M+\|x\|_p)$. Así $\limsup_n|\langle x_n-x,y\rangle|\le\varepsilon(M+\|x\|_p)$ para todo $\varepsilon$, y el límite es $0$. $\blacksquare$

∎

Para $p=1$ el argumento falla (el dual es $\ell^\infty$, sin colas pequeñas), y con razón: por el teorema de Schur, que se enuncia sin demostración, **toda sucesión débilmente convergente de $\ell^1$ converge en norma**, aunque las topologías sean distintas.

Con el [Teorema 9.7](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-debil-lp) y la [Proposición 9.6](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-conv-prop) se resuelve el laboratorio. En $\ell^2$:

**Ejemplo 9.8** (las ocho sucesiones del laboratorio). **$e_n$.** Acotada y con cada coordenada $e_n(k)=0$ para $n>k$: por el teorema, $e_n\rightharpoonup0$. Pero $\|e_n-e_m\|_2=\sqrt2$ si $n\ne m$: no es de Cauchy y no converge en norma.

**$e_n/n$.** $\|e_n/n\|=1/n\to0$: converge en norma, y por tanto débilmente, a $0$.

**$e_n+e_1$.** Es $e_1$ más la anterior: $e_n+e_1\rightharpoonup e_1$, y $\|(e_n+e_1)-e_1\|=1$.

**$n\,e_n$.** Su norma $n$ no está acotada: por la [Proposición 9.6](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-conv-prop), (c), no converge débilmente. Con $y=(1/k)$ el producto vale $1$ para todo $n$ y engaña; con $y_k=k^{-0{,}6}\in\ell^2$ vale $n^{0{,}4}\to\infty$.

**$(e_1+\dots+e_n)/n$.** $\|x_n\|_2=1/\sqrt n$ ($1$; $0{,}5$; $0{,}316228$; $0{,}1$ para $n=1,4,10,100$): converge en norma a $0$.

**$(-1)^ne_1$.** Con $y=e_1$ el producto vale $(-1)^n$: no converge débilmente aunque esté acotada.

**$e_n-e_{n+1}$ y $(e_1+\dots+e_n)/\sqrt n$.** Acotadas ($\|x_n\|=\sqrt2$ y $1$) y con coordenadas que se anulan: convergen débilmente a $0$, sin converger en norma.

El caso de $e_n$ es el ejemplo central: $\langle e_n,y\rangle=1/n$ se apaga mientras la norma no se mueve.

*Diagrama: **La base canónica de $\ell^2$ frente a un vector fijo.** A la izquierda, tres filas con las barras de $y=(1/k)$ en azul y el vector $e_n$ en naranja, para $n=3,10$ y $30$, con los productos $\langle e_n,y\rangle=1/3,1/10$ y $1/30$. A la derecha, el producto $1/n$ bajando hacia $0$, la norma $\|e_n\|=1$ como recta horizontal y la distancia $\sqrt2$ entre términos distintos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-diagrama-2))

> **Laboratorio interactivo: La base canónica de ℓ² y sen(nx) en L²: mira cómo todos los productos con un vector fijo van a cero mientras la norma se queda en 1**
>
> Elige el espacio, el vector fijo y el índice $n$ (hasta $200$). En $\ell^2$, el vector $e_n$ se desplaza por las coordenadas y su producto con $y$ es $y_n$; en $L^2[0,\pi]$, la onda $\operatorname{sen}(nx)$ se aprieta y su producto con $f$ es el coeficiente de Fourier de $f$. A la derecha, el producto contra $n$ (azul, con un punto verde en el $n$ elegido) y la norma (naranja, recta horizontal). Con $\ell^2$ y $y=(1/k)$ el valor inicial es $\langle e_{10},y\rangle=0{,}1$ y $\|e_{10}\|=1$; al pasar a $L^2[0,\pi]$ la norma es $\sqrt{\pi/2}=1{,}253314$. La lectura da la distancia entre términos distintos: $\sqrt2$ y $\sqrt\pi$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-lab-2

La misma sucesión «que se escapa» existe en los espacios de funciones.

**Proposición 9.9** (sen(nx) converge débilmente a 0 en L²[0, π]). Para todo $f\in L^2[0,\pi]$, $\displaystyle\int_0^\pi f(x)\operatorname{sen}(nx)\,dx\to0$. Es decir, $\operatorname{sen}(nx)\rightharpoonup0$ en $L^2[0,\pi]$, aunque $\|\operatorname{sen}(nx)\|_2=\sqrt{\pi/2}=1{,}253314$ para todo $n$ y $\|\operatorname{sen}(nx)-\operatorname{sen}(mx)\|_2=\sqrt\pi$ si $n\ne m$.

**Demostración · [Proposición 9.9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-riemann-lebesgue).** *Las normas.* $\operatorname{sen}^2(nx)=\tfrac12\big(1-\cos(2nx)\big)$ integra $\pi/2$ en $[0,\pi]$. Si $n\ne m$, $\int_0^\pi\operatorname{sen}(nx)\operatorname{sen}(mx)\,dx=\tfrac12\int_0^\pi\big(\cos((n-m)x)-\cos((n+m)x)\big)dx=0$, y entonces $\|\operatorname{sen}(nx)-\operatorname{sen}(mx)\|_2^2=\pi/2+\pi/2=\pi$.

*La convergencia.* Todas las funcionales de $L^2[0,\pi]$ son $g\mapsto\int fg$, con $f\in L^2$ (Riesz, [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html)). Si $f=\mathbb 1_{[a,b]}$, entonces

$$
\int_a^b\operatorname{sen}(nx)\,dx=\frac{\cos(na)-\cos(nb)}{n},\qquad\Big|\int_a^b\operatorname{sen}(nx)\,dx\Big|\le\frac2n\to0 ,\tag{9.4}
$$

y por linealidad también para las funciones escalonadas. Estas son densas en $L^2[0,\pi]$ ([Teoría de la medida, cap. 8](https://aaramirez.github.io/medida/08-espacios-lp.html)). Dado $f\in L^2$ y $\varepsilon>0$, se toma una escalonada $g$ con $\|f-g\|_2<\varepsilon$ y, por Cauchy-Schwarz,

$$
\Big|\int f\operatorname{sen}(nx)\Big|\le\Big|\int g\operatorname{sen}(nx)\Big|+\|f-g\|_2\sqrt{\pi/2}<\Big|\int g\operatorname{sen}(nx)\Big|+1{,}2534\,\varepsilon .\tag{9.5}
$$

El primer término tiende a $0$, así que $\limsup_n|\int f\operatorname{sen}(nx)|\le1{,}2534\,\varepsilon$ para todo $\varepsilon$. $\blacksquare$

∎

Es el **lema de Riemann-Lebesgue** (*Riemann–Lebesgue lemma*) en $L^2$: los coeficientes de Fourier tienden a $0$ porque las ondas, al oscilar más rápido, se compensan al integrar contra cualquier función fija.

*Diagrama: **El producto interno de $\operatorname{sen}(nx)$ con $f(x)=x$ en $[0,\pi]$.** Tres columnas, $n=1,4,16$. Arriba, $f$ en azul y la onda en naranja. Abajo, el producto $x\operatorname{sen}(nx)$ con las áreas positivas en verde y las negativas en rojo, que se compensan casi del todo. Los productos internos son $\pi(-1)^{n+1}/n$: $3{,}141593$, $-0{,}785398$ y $-0{,}196350$, y la norma de la onda queda en $\sqrt{\pi/2}=1{,}253314$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-diagrama-3))

### Práctica (en la terminal): Riemann-Lebesgue con scipy.integrate.quad

Vas a calcular $\int_0^\pi f(x)\operatorname{sen}(nx)\,dx$ para cuatro funciones $f$ y para $n$ hasta $200$, y la norma de $\operatorname{sen}(nx)$ en $L^2[0,\pi]$. Trabaja en la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `riemann_lebesgue.py` y ejecútalo con `python riemann_lebesgue.py`.

```
"""Riemann-Lebesgue con scipy.integrate.quad: las integrales de f(x) sen(nx) en [0, pi] tienden a cero
mientras la norma L2 de sen(nx) se queda en sqrt(pi/2).

Uso: python riemann_lebesgue.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

NS = [1, 2, 5, 10, 20, 50, 100, 200]
# nombre: (f, extremo izquierdo, extremo derecho) del intervalo donde f no es cero
FUNCIONES = {
    "x": (lambda x: x, 0, np.pi),
    "1 en [1, 2]": (lambda x: 1.0, 1, 2),
    "x^2 (pi - x)": (lambda x: x ** 2 * (np.pi - x), 0, np.pi),
    "raiz(x)": (lambda x: np.sqrt(x), 0, np.pi),
}

def integral(f, a, b, n):
    """Integral de f(x) sen(nx) entre a y b; weight='sin' usa la regla para integrandos oscilantes."""
    valor, _ = quad(f, a, b, weight="sin", wvar=n, limit=400)
    return valor

def norma_l2(n):
    """Norma de sen(nx) en L2[0, pi]."""
    valor, _ = quad(lambda x: np.sin(n * x) ** 2, 0, np.pi, limit=800)
    return np.sqrt(valor)

print("norma de sen(nx) en L2[0, pi], y raiz(pi/2) =", f"{np.sqrt(np.pi / 2):.6f}")
for n in (1, 10, 100, 200):
    print(f"  n = {n:3d}: {norma_l2(n):.6f}")

tabla = {}
print()
print("integral de f(x) sen(nx) en [0, pi]")
print("n".rjust(5), *[nombre.rjust(14) for nombre in FUNCIONES])
for n in NS:
    fila = [integral(f, a, b, n) for f, a, b in FUNCIONES.values()]
    for nombre, v in zip(FUNCIONES, fila):
        tabla.setdefault(nombre, []).append(v)
    print(str(n).rjust(5), *[f"{v:14.6f}" for v in fila])

fig, ejes = plt.subplots(1, 2, figsize=(9.5, 3.8))
for nombre, vals in tabla.items():
    ejes[0].loglog(NS, np.abs(vals), "o-", label=nombre)
ejes[0].loglog(NS, [np.pi / n for n in NS], "k--", lw=0.8, label="pi/n")
ejes[0].set_xlabel("n")
ejes[0].set_ylabel("|integral de f sen(nx)|")
ejes[0].legend(fontsize=8)
ns = np.arange(1, 201)
ejes[1].plot(ns, [norma_l2(n) for n in ns], color="tab:red")
ejes[1].axhline(np.sqrt(np.pi / 2), color="gray", ls="--", lw=0.8)
ejes[1].set_ylim(0, 1.6)
ejes[1].set_xlabel("n")
ejes[1].set_ylabel("norma L2 de sen(nx)")
fig.tight_layout()
plt.savefig("riemann_lebesgue.png")
plt.show()
```

2. Cambia una función de `FUNCIONES` (por ejemplo `lambda x: np.abs(x - 1)`) y vuelve a correrlo. En esta máquina, la salida fue:

```
norma de sen(nx) en L2[0, pi], y raiz(pi/2) = 1.253314
  n =   1: 1.253314
  n =  10: 1.253314
  n = 100: 1.253314
  n = 200: 1.253314

integral de f(x) sen(nx) en [0, pi]
    n              x    1 en [1, 2]   x^2 (pi - x)        raiz(x)
    1       3.141593       0.956449       6.283185       2.435321
    2      -1.570796       0.118748      -2.356194      -0.669875
    5       0.628319       0.224547       0.050265       0.410895
   10      -0.314159      -0.124715      -0.018850      -0.157473
   20      -0.157080       0.053751      -0.002356      -0.081622
   50      -0.062832       0.002053      -0.000151      -0.033677
  100      -0.031416       0.003751      -0.000019      -0.017098
  200      -0.015708       0.005062      -0.000002      -0.008641
```

**Qué observar:** la norma de $\operatorname{sen}(nx)$ vale $1{,}253314=\sqrt{\pi/2}$ para todo $n$, mientras las cuatro columnas de integrales tienden a $0$: esa es la convergencia débil. La rapidez depende de la función: para $f(x)=x$ es exactamente $\pi(-1)^{n+1}/n$ ($-0{,}015708$ para $n=200$), para $\sqrt x$ baja como $1/n$ porque $f(\pi)\ne0$ y el borde aporta $\pm f(\pi)/n$, y para $x^2(\pi-x)$, que se anula en los extremos, como $1/n^3$. Cuanto más suave la función, más rápido se compensan las oscilaciones.

La figura resume cómo decidir cada caso.

*Diagrama: **Cómo decidir cómo converge una sucesión $(x_n)$ a un candidato $L$.** Primera pregunta: ¿$\|x_n-L\|\to0$? Si sí, converge en norma, y por tanto débilmente. Si no, ¿está acotada? Si no, no converge débilmente (acotación uniforme). Si sí, ¿$f(x_n)\to f(L)$ para toda $f\in X^*$ (en $\ell^p$, con $1<p<\infty$: acotada y coordenada a coordenada)? Si sí, converge débilmente pero no en norma; si una funcional falla, no converge débilmente a $L$. Al pie, la observación de que una sucesión de norma $1$ no puede converger en norma a $0$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-diagrama-4))

## La topología débil-* en el dual

El dual $X^*$ es un espacio normado y tiene su propia topología débil, la $\sigma(X^*,X^{**})$, que usa todas las funcionales sobre $X^*$. Pero $X^*$ tiene una familia más pequeña y más natural de funcionales sobre sí mismo: las evaluaciones $f\mapsto f(x)$, una por cada vector $x\in X$ (son los $Jx$ de la inyección canónica).

**Definición 9.10** (topología débil-*). La **topología débil-estrella** (*weak-star topology*) $\sigma(X^*,X)$ en $X^*$ tiene por entornos básicos de $f_0$ los conjuntos

$$
V(f_0;x_1,\dots,x_n;\varepsilon)=\{f\in X^*:\ |f(x_i)-f_0(x_i)|<\varepsilon,\ i=1,\dots,n\},\qquad x_i\in X .\tag{9.6}
$$

Una sucesión $f_n$ converge **débil-estrella** a $f$, y se escribe $f_n\xrightarrow{w^*}f$, si $f_n(x)\to f(x)$ para cada $x\in X$.

La convergencia débil-* es la **convergencia puntual** (*pointwise convergence*) de las funcionales como funciones sobre $X$. Para ella no hace falta tener ninguna idea del bidual.

**Proposición 9.11** (propiedades de la topología débil-*). Sea $X$ normado.

(a) $\sigma(X^*,X)$ es la topología más pobre para la cual todas las evaluaciones $f\mapsto f(x)$ son continuas. Es de Hausdorff y más pobre que $\sigma(X^*,X^{**})$, que a su vez es más pobre que la norma.

(b) Si $X$ es reflexivo, $\sigma(X^*,X)=\sigma(X^*,X^{**})$.

(c) Si $X$ es de Banach y $(f_n)$ es una sucesión de $X^*$ tal que $f_n(x)$ converge para cada $x$, entonces $f(x)=\lim f_n(x)$ define un elemento $f\in X^*$, con $f_n\xrightarrow{w^*}f$, $\sup_n\|f_n\|<\infty$ y $\|f\|\le\liminf\|f_n\|$. En particular, toda sucesión débil-* convergente de un dual de Banach está acotada.

(d) La bola cerrada $B_{X^*}=\{f:\|f\|\le1\}$ es débil-* cerrada.

**Demostración · [Proposición 9.11](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-ws-prop).** (a) La primera frase es la demostración del [Proposición 9.2](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-debil-prop), con las evaluaciones en el lugar de las funcionales. Si $f\ne g$, existe $x$ con $f(x)\ne g(x)$ y dos entornos de la forma $\{|{\cdot}(x)-f(x)|<\delta\}$ los separan. Como $Jx\in X^{**}$ para todo $x$, las evaluaciones están entre las funcionales de $\sigma(X^*,X^{**})$, que tiene más entornos básicos; y la norma, aún más.

(b) Si $J(X)=X^{**}$, las dos familias de funcionales son la misma, y las topologías coinciden.

(c) Es exactamente el [teorema de Banach-Steinhaus](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html) con $T_n=f_n:X\to\mathbb K$.

(d) $B_{X^*}=\bigcap_{\|x\|\le1}\{f:\ |f(x)|\le1\}$ es una intersección de cerrados, porque cada $f\mapsto f(x)$ es débil-* continua. $\blacksquare$

∎

Tres ejemplos muestran cómo se ve la convergencia débil-* y que puede salirse de lo esperado.

**Ejemplo 9.12** (tres límites débil-*). *Deltas de Dirac.* En $C[0,1]^*$ sea $\delta_t(g)=g(t)$, de norma $1$. Si $t_n\to t$, entonces $\delta_{t_n}(g)=g(t_n)\to g(t)$ para toda $g$ continua: $\delta_{t_n}\xrightarrow{w^*}\delta_t$. Pero $\|\delta_a-\delta_b\|=2$ si $a\ne b$ (se toma $g$ continua con $g(a)=1$, $g(b)=-1$ y $\|g\|=1$): la sucesión no converge en norma.

*La canónica de $\ell^1=c_0^*$.* Para $x\in c_0$, $\langle e_n,x\rangle=x_n\to0$: $e_n\xrightarrow{w^*}0$. Pero no converge débilmente a $0$: la funcional $\mathbf 1=(1,1,1,\dots)\in\ell^\infty=(\ell^1)^*$ da $\langle e_n,\mathbf 1\rangle=1$ para todo $n$. El ejemplo muestra que $\sigma(\ell^1,c_0)$ y $\sigma(\ell^1,\ell^\infty)$ son distintas, coherente con que $c_0$ no sea reflexivo ([cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html)).

*Una aproximación de la delta.* Sea $\varphi_n=n\,\mathbb 1_{[0,1/n]}$ en $L^1[0,1]\subset C[0,1]^*$ (por $g\mapsto\int g\,\varphi_n$). Su integral es $1$ y $\int g\varphi_n\to g(0)$ para toda $g$ continua: $\varphi_n\xrightarrow{w^*}\delta_0$. El límite **no** es una función de $L^1$: si $\int g\varphi=g(0)$ para toda $g$ continua, $g_k(x)=\max(0,1-kx)$ da $1=\int g_k\varphi\le\int_0^{1/k}|\varphi|\to0$, absurdo.

*Diagrama: **Tres ejemplos de convergencia débil-estrella.** Tres paneles. En el primero, las deltas $\delta_{t_n}$ con $t_n\to t$ en $C[0,1]^*$: flechas verticales que se acercan, con $\|\delta_a-\delta_b\|=2$. En el segundo, $e_4$ y $e_{11}$ en $\ell^1=c_0^*$: tienden a $0$ débil-* pero no débilmente, porque $\mathbf1\in\ell^\infty$ las distingue. En el tercero, los rectángulos de área $1$ sobre $[0,1/n]$ que se acercan a la delta en $0$, que no es una función de $L^1$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-diagrama-5))

*Diagrama: **Topologías y convergencias.** A la izquierda, tres cajas apiladas: la topología de la norma (la más fina), la débil $\sigma(X,X^*)$ y, para el dual, la débil-* $\sigma(X^*,X)$, con la nota de que la bola de $X^*$ solo es compacta en la última. A la derecha, la cadena de implicaciones: convergencia en norma implica convergencia débil, que implica la débil-* en el dual. Al pie: el recíproco falla en dimensión infinita, débil y débil-* coinciden si $X$ es reflexivo, las tres coinciden en dimensión finita y en $\ell^1$ la convergencia débil de sucesiones es la de norma (Schur) aunque las topologías sean distintas.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-diagrama-6))

## El teorema de Tijonov, que se usa aquí (está en Topología)

El teorema de Banach-Alaoglu se reduce al teorema de Tijonov (*Tychonoff*), de topología general, que no se demuestra en este curso.

**Teorema 9.13** (Tijonov, 1930). Todo producto $\prod_{i\in I}K_i$ de espacios compactos, con la topología producto, es compacto, cualquiera que sea el conjunto de índices $I$.

La demostración está en [Topología, cap. 8](https://aaramirez.github.io/mate-topologia/08-compacidad.html) (y es equivalente al axioma de elección). Aquí solo hace falta la **topología producto** (*product topology*): la de abiertos básicos $\prod U_i$ con $U_i$ abierto y $U_i=K_i$ salvo para finitos índices, o sea la de la **convergencia puntual**. Compárese con [(9.6)](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#eq:af09-entorno-ws): un entorno débil-* también fija finitas coordenadas y deja libres las demás.

*Diagrama: **La bola dual dentro de un producto de intervalos.** A la izquierda, un cubo cuyos ejes son $f(x_1),f(x_2),f(x_3)$, cada uno en $[-\|x_i\|,\|x_i\|]$, y dentro la imagen de la bola de $X^*$, una región plana y cerrada. A la derecha, el esquema de la demostración que viene: $\Phi(f)=(f(x))_{x\in X}$ lleva la bola en un producto de discos; la imagen son las listas aditivas y homogéneas, que se definen por igualdades cerradas, y un cerrado dentro de un producto compacto es compacto.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-diagrama-7))

Tijonov da compacidad, no compacidad secuencial:

**Ejemplo 9.14** ([0,1]^[0,1] es compacto y no secuencialmente compacto). El espacio $P=[0,1]^{[0,1]}$ es compacto por Tijonov. Sea $f_n\in P$ la función que a cada $x\in[0,1]$ le asigna su $n$-ésimo dígito binario $f_n(x)\in\{0,1\}$ (con una elección fija para los diádicos). Dada cualquier subsucesión $n_1<n_2<\cdots$, se toma el $x$ cuyos dígitos en las posiciones $n_k$ son $k\bmod2$ y cero en las demás. Entonces $f_{n_k}(x)=k\bmod2$ **no converge**, y ninguna subsucesión de $(f_n)$ converge puntualmente. Compacto no implica que toda sucesión tenga una subsucesión convergente cuando el espacio no es metrizable.

## El teorema de Banach-Alaoglu, demostrado

**Teorema 9.15** (Banach-Alaoglu). Si $X$ es un espacio normado, la bola cerrada $B_{X^*}=\{f\in X^*:\|f\|\le1\}$ es compacta en la topología débil-* $\sigma(X^*,X)$.

La idea: mirar una funcional de la bola como la **lista** de sus valores $(f(x))_{x\in X}$. Cada valor está acotado por $\|x\|$, así que la lista vive en un producto de discos, compacto por Tijonov. Las listas que vienen de funcionales son las que cumplen las leyes de la linealidad, y cada ley es una igualdad que mira finitas coordenadas, por lo que define un cerrado.

**Demostración · [Teorema 9.15](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-alaoglu).** Para cada $x\in X$ sea $D_x=\{\lambda\in\mathbb K:\ |\lambda|\le\|x\|\}$, un disco (o intervalo) compacto, y sea $P=\prod_{x\in X}D_x$, compacto por el [Teorema 9.13](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-tijonov). Se define

$$
\Phi:B_{X^*}\to P,\qquad \Phi(f)=\big(f(x)\big)_{x\in X} ,\tag{9.7}
$$

que está bien definida porque $|f(x)|\le\|f\|\,\|x\|\le\|x\|$.

*$\Phi$ es un homeomorfismo sobre su imagen.* Es inyectiva: si $f(x)=g(x)$ para todo $x$, $f=g$. Un abierto básico de la topología producto, restringido a la imagen, es $\{\varphi:\ \varphi(x_i)\in U_i,\ i=1,\dots,n\}$, y su preimagen es $\{f\in B_{X^*}:\ f(x_i)\in U_i\}$, un abierto básico débil-* de la bola; y recíprocamente. Las dos topologías coinciden.

*La imagen es cerrada en $P$.* Sea $A$ el conjunto de las $\varphi\in P$ que cumplen, para todos $x,y\in X$ y $\lambda\in\mathbb K$,

$$
\varphi(x+y)=\varphi(x)+\varphi(y),\qquad \varphi(\lambda x)=\lambda\,\varphi(x) .\tag{9.8}
$$

Cada una de estas igualdades es de la forma $h(\varphi)=0$ con $h$ continua en la topología producto (depende de tres o dos coordenadas, que son continuas), así que define un cerrado, y $A$, una intersección de cerrados, es cerrado. Se ve que $A=\Phi(B_{X^*})$. Si $f\in B_{X^*}$, $\Phi(f)\in A$ porque $f$ es lineal. Si $\varphi\in A$, la aplicación $f(x)=\varphi(x)$ es lineal por [(9.8)](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#eq:af09-lineal) y cumple $|f(x)|\le\|x\|$, luego es continua con $\|f\|\le1$ y $\Phi(f)=\varphi$.

*Conclusión.* $A$ es un cerrado de un compacto, luego compacto, y $\Phi$ es un homeomorfismo de $B_{X^*}$ sobre $A$. $\blacksquare$

∎

**Observación 9.16** (las topologías de verdad son distintas). Si $\dim X=\infty$, entonces $\dim X^*=\infty$: si $X^*$ tuviera dimensión finita, también $X^{**}$ ([cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html)), y como $J$ es inyectiva, $X$ también. Por el lema de Riesz ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)) la bola de $X^*$ no es compacta en norma. Como sí lo es para $\sigma(X^*,X)$, **la topología débil-* es estrictamente más pobre que la de la norma**.

*Diagrama: **La demostración del teorema de Banach-Alaoglu.** Seis cajas en columna, cada una con su justificación debajo: la lista $\Phi(f)=(f(x))_x$ en el producto de discos $D_x$; $\Phi$ es inyectiva y homeomorfismo sobre su imagen; el producto es compacto por Tijonov; la imagen son las listas aditivas y homogéneas, un cerrado; un cerrado de un compacto es compacto; y la conclusión, la bola de $X^*$ es débil-* compacta.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-diagrama-8))

> **Laboratorio interactivo: Banach-Alaoglu dentro de un cubo: mira la bola del dual como subconjunto del producto de intervalos [−‖x‖, ‖x‖], elige finitas coordenadas y mira los abiertos básicos de la topología débil-***
>
> Sea $X=\mathbb R^2$ con la norma $\ell^p$ que elijas, y los tres vectores $x_1=(1,0)$, $x_2=(0,1)$, $x_3=(1,1)$. A la izquierda, el cubo $\prod[-\|x_i\|,\|x_i\|]$ con la imagen de la bola dual, que es plana, y la caja del abierto básico que determinan las coordenadas marcadas, con centro $f_0$ y radio $\varepsilon$ (gira el cubo con el deslizador). A la derecha, el plano de las funcionales $(a,b)$ con la bola, las franjas y, en verde, la parte de la bola dentro del abierto, con su porcentaje en la lectura. Con una sola coordenada fijada queda una franja entera; con dos, un paralelogramo (en dimensión finita). El punto $P=(u,v,w)$ del cubo es la imagen de una funcional de la bola solo si cumple $w=u+v$ y $\|(u,v)\|_q\le1$: esas son las condiciones cerradas de la demostración.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-lab-3

Si $X$ es separable, la bola de $X^*$ es además compacta por sucesiones, con un método diagonal (*diagonal method*) que no necesita a Tijonov.

**Corolario 9.17** (Banach-Alaoglu para sucesiones). Si $X$ es un espacio normado **separable**, toda sucesión acotada $(f_n)$ de $X^*$ tiene una subsucesión débil-* convergente a un elemento de $X^*$.

**Demostración · [Corolario 9.17](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-alaoglu-sec).** Sea $M=\sup\|f_n\|$ y $\{x_k\}$ denso en $X$. La sucesión $(f_n(x_1))_n$ está acotada por $M\|x_1\|$ en $\mathbb K$, así que tiene una subsucesión convergente (Bolzano-Weierstrass). De ella se extrae otra con $f_n(x_2)$ convergente, y así sucesivamente. La subsucesión diagonal $(g_j)$, formada por el $j$-ésimo término de la $j$-ésima subsucesión, cumple que $g_j(x_k)$ converge para cada $k$.

Sea $x\in X$ y $\varepsilon>0$. Elige $x_k$ con $\|x-x_k\|<\varepsilon$. Entonces

$$
|g_j(x)-g_i(x)|\le|g_j(x)-g_j(x_k)|+|g_j(x_k)-g_i(x_k)|+|g_i(x_k)-g_i(x)|\le2M\varepsilon+|g_j(x_k)-g_i(x_k)| ,\tag{9.9}
$$

y el último término es $<\varepsilon$ para $i,j$ grandes: $(g_j(x))_j$ es de Cauchy y converge. El límite $g(x)=\lim g_j(x)$ es lineal en $x$ y cumple $|g(x)|\le M\|x\|$, así que $g\in X^*$ y $g_j\xrightarrow{w^*}g$. $\blacksquare$

∎

La hipótesis de separabilidad no se puede quitar.

**Ejemplo 9.18** (una bola compacta sin subsucesiones convergentes). En $\ell^\infty$, las evaluaciones $\delta_n(x)=x_n$ son funcionales de norma $1$ en $(\ell^\infty)^*$. Dada cualquier subsucesión $n_1<n_2<\cdots$, sea $x\in\ell^\infty$ con $x_{n_k}=(-1)^k$ y las demás coordenadas $0$. Entonces $\delta_{n_k}(x)=(-1)^k$ no converge, y **ninguna subsucesión de $(\delta_n)$ converge débil-***, aunque la bola de $(\ell^\infty)^*$ es débil-* compacta. Es el ejemplo anterior con funcionales; y como $\ell^\infty$ no es separable ([cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html)), no contradice el corolario.

## Los convexos cerrados son débilmente cerrados: el lema de Mazur

La topología débil tiene menos abiertos y, por tanto, menos cerrados que la de la norma. Hay una familia de conjuntos para los que no se pierde nada: los convexos.

**Teorema 9.19** (Mazur). Un conjunto convexo $C\subseteq X$ es cerrado en norma si y solo si es débilmente cerrado.

La idea: el [cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html) separa $x_0\notin C$ de $C$ con un hiperplano, y el semiespacio del lado de $x_0$ es un abierto débil que no toca a $C$.

**Demostración · [Teorema 9.19](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-mazur).** ($\Leftarrow$) Un débilmente cerrado es cerrado en norma, por el [Proposición 9.2](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-debil-prop), (b).

($\Rightarrow$) Sea $C$ convexo y cerrado en norma, y $x_0\notin C$. Se toma $\mathbb K=\mathbb R$. El conjunto $\{x_0\}$ es convexo y compacto, y $C$ es convexo y cerrado; por la separación estricta del [cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html) existen $f\in X^*$ y $\alpha_1<\alpha_2$ con $f(c)\le\alpha_1$ para todo $c\in C$ y $f(x_0)\ge\alpha_2$. El conjunto $U=\{x:\ f(x)>\alpha_1\}=f^{-1}(\alpha_1,\infty)$ es débilmente abierto, contiene a $x_0$ y no corta a $C$. Entonces $X\setminus C$ es débilmente abierto.

Si $\mathbb K=\mathbb C$, se aplica lo anterior al espacio real subyacente: la funcional real $f$ es la parte real de una funcional compleja continua $g(x)=f(x)-i\,f(ix)$, y $U=\{x:\ \operatorname{Re}g(x)>\alpha_1\}$ es débilmente abierto. $\blacksquare$

∎

*Diagrama: **El lema de Mazur.** A la izquierda, un convexo cerrado $C$ y un punto $x_0$ fuera, con la recta $f=\alpha_1$ que deja a $C$ del lado $f\le\alpha_1$ y la franja abierta $\{f>\alpha_1\}$ alrededor de $x_0$, un entorno débil que no toca a $C$. A la derecha, el enunciado: $C$ es débilmente cerrado; y la consecuencia para sucesiones, que las combinaciones convexas de las colas de una sucesión débilmente convergente convergen en norma.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-diagrama-9))

La forma práctica del teorema, que da el nombre al lema, es esta.

**Corolario 9.20** (lema de Mazur: promedios que convergen en norma). Si $x_n\rightharpoonup x$ en un normado $X$, para cada $n$ existe una combinación convexa (*convex combination*: pesos no negativos que suman $1$) $y_n$ de los vectores $x_n,x_{n+1},\dots$ (finita) tal que $\|y_n-x\|<1/n$. En particular, $y_n\to x$ en norma.

**Demostración · [Corolario 9.20](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-mazur-sec).** Sea $C_n$ la clausura en norma de la envoltura convexa (*convex hull*: todas las combinaciones convexas) de $\{x_k:\ k\ge n\}$. Es convexo y cerrado en norma, luego débilmente cerrado por el [Teorema 9.19](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-mazur). Todo entorno débil de $x$ contiene a $x_k$ para $k$ grande, porque $x_k\rightharpoonup x$; así, $x$ está en la clausura débil de $\{x_k:k\ge n\}$, que está dentro de $C_n$. Por tanto $x\in C_n$: hay un punto de la envoltura convexa, es decir, una combinación convexa finita, a distancia menor que $1/n$ de $x$. $\blacksquare$

∎

Dos consecuencias: un subespacio es cerrado si y solo si es débilmente cerrado, y los conjuntos de nivel $\{\varphi\le t\}$ de una función convexa continua son convexos y cerrados, luego débilmente cerrados: **una función convexa y continua es semicontinua inferiormente** (*lower semicontinuous*: el valor en el límite no supera el límite inferior de los valores) **para la topología débil**.

> **Laboratorio interactivo: El lema de Mazur: promedia una sucesión débilmente convergente y mira cómo los promedios sí convergen en norma**
>
> Elige una sucesión débilmente convergente (la base canónica de $\ell^2$, las ondas $\operatorname{sen}(nx)$ o $e_1+e_n$), el número $N$ de términos y el primer término $n_0$, y el tipo de pesos de la combinación convexa. A la izquierda, el promedio: barras en $\ell^2$ o la función suma de senos en $L^2[0,\pi]$. A la derecha, la distancia al límite contra $N$ para los tres tipos de pesos, y la recta gris de un término suelto, que no baja. Con $e_n$, pesos uniformes y $n_0=1$ el valor es $\|(e_1+\dots+e_N)/N\|=1/\sqrt N$: $1$; $0{,}5$; $0{,}316228$ y $0{,}1$ para $N=1,4,10,100$. Con $\operatorname{sen}(nx)$, $\sqrt{\pi/(2N)}$. Los pesos geométricos de razón $0{,}8$ no logran acercarse: casi todo el peso queda en los primeros términos.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-lab-4

## En un espacio reflexivo, toda sucesión acotada tiene una subsucesión débilmente convergente

Banach-Alaoglu da compacidad en el dual. Para volver a $X$ hace falta que $X$ sea su propio bidual.

**Lema 9.21** (un subespacio cerrado de un reflexivo es reflexivo). Si $X$ es reflexivo e $Y\subseteq X$ es un subespacio cerrado, $Y$ es reflexivo.

**Demostración · [Lema 9.21](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-subespacio-reflexivo).** Sea $\xi\in Y^{**}$. Se define $\eta\in X^{**}$ por $\eta(g)=\xi(g|_Y)$ para $g\in X^*$, que es lineal y acotada ($\|g|_Y\|\le\|g\|$). Como $X$ es reflexivo, $\eta=Jx$ para algún $x\in X$.

*El punto $x$ está en $Y$.* Si no, el [cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html) da $g\in X^*$ con $g|_Y=0$ y $g(x)\ne0$; pero $g(x)=\eta(g)=\xi(0)=0$.

*$\xi=J_Yx$.* Dada $f\in Y^*$, se extiende por Hahn-Banach a $g\in X^*$ con $g|_Y=f$. Entonces $\xi(f)=\xi(g|_Y)=\eta(g)=g(x)=f(x)=(J_Yx)(f)$. $\blacksquare$

∎

**Lema 9.22** (reflexivo y separable implica dual separable). Si $Y$ es reflexivo y separable, $Y^*$ es separable.

**Demostración · [Lema 9.22](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-reflexivo-separable).** $Y^{**}=J(Y)$ es isométrico a $Y$, y por tanto separable. Aplicando el lema del [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html) («si el dual de un espacio es separable, el espacio lo es») al espacio $Y^*$, cuyo dual es $Y^{**}$, resulta que $Y^*$ es separable. $\blacksquare$

∎

**Teorema 9.23** (compacidad débil secuencial en un reflexivo). Si $X$ es un espacio de Banach reflexivo, toda sucesión acotada $(x_n)$ de $X$ tiene una subsucesión que converge débilmente a un elemento de $X$.

**Demostración · [Teorema 9.23](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-reflexivo-sec).** Sea $M=\sup\|x_n\|$, e $Y$ la clausura del subespacio generado por los $x_n$. Es separable (las combinaciones con coeficientes racionales son densas) y es reflexivo por el [Lema 9.21](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-subespacio-reflexivo). Por el [Lema 9.22](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-reflexivo-separable), $Y^*$ tiene una sucesión densa $(f_k)$.

*Método diagonal.* La sucesión $(f_1(x_n))_n$ está acotada por $M\|f_1\|$, y tiene una subsucesión convergente; de ella se extrae una con $f_2(x_n)$ convergente, y así sucesivamente. La subsucesión diagonal $(x_{n_j})$ cumple que $f_k(x_{n_j})$ converge para cada $k$.

*Converge para toda $f\in Y^*$.* Dados $f\in Y^*$ y $\varepsilon>0$, se elige $f_k$ con $\|f-f_k\|<\varepsilon$. Entonces $|f(x_{n_i})-f(x_{n_j})|\le2M\varepsilon+|f_k(x_{n_i})-f_k(x_{n_j})|$, y el último término es $<\varepsilon$ para $i,j$ grandes: la sucesión es de Cauchy. Sea $\varphi(f)=\lim_jf(x_{n_j})$. Es lineal y $|\varphi(f)|\le M\|f\|$, o sea $\varphi\in Y^{**}$.

*El límite es un vector.* Como $Y$ es reflexivo, $\varphi=J_Yy$ para algún $y\in Y$: $f(x_{n_j})\to f(y)$ para toda $f\in Y^*$. Si $g\in X^*$, su restricción $g|_Y$ está en $Y^*$ y los $x_{n_j}$ están en $Y$: $g(x_{n_j})\to g(y)$. Es decir, $x_{n_j}\rightharpoonup y$ en $X$. $\blacksquare$

∎

*Diagrama: **Una sucesión acotada de un reflexivo tiene una subsucesión débilmente convergente.** Seis cajas en columna: la sucesión acotada y la clausura $Y$ de su span, separable y reflexivo; $Y^{**}=J(Y)$ separable y por tanto $Y^*$ separable; la sucesión densa $(f_k)$ y el método diagonal; la convergencia para toda $f\in Y^*$ con el argumento de las tres $\varepsilon$; el elemento $\varphi\in Y^{**}=J(Y)$ que es un $y$; la conclusión $x_{n_j}\rightharpoonup y$. Debajo, una tabla del método diagonal: cada fila es una subsucesión de la anterior y la diagonal sirve para todas.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#09-diagrama-10))

Los recíprocos son ciertos y se enuncian sin demostración: un espacio de Banach es reflexivo si y solo si su bola cerrada es débilmente compacta (**Kakutani**, con el lema de Goldstine) si y solo si toda sucesión acotada tiene una subsucesión débilmente convergente (**Eberlein-Šmulian**). La ida de Kakutani sale de lo anterior: si $J$ es sobre, lleva la bola de $X$ sobre la de $X^{**}$, y es un homeomorfismo de la topología débil de $X$ en la débil-* de $X^{**}$ (porque $|f(x-x_0)|=|(Jx-Jx_0)(f)|$), donde la bola es compacta por Banach-Alaoglu.

Con el teorema se descarta la reflexividad de dos espacios del [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html) sin calcular biduales.

**Ejemplo 9.24** (c₀ y ℓ¹ no son reflexivos). *$c_0$.* Sea $x_n=e_1+\dots+e_n\in c_0$, de norma $1$. Si una subsucesión $x_{n_j}\rightharpoonup x$ en $c_0$, aplicando las coordenadas, que son funcionales continuas, cada $x(k)=\lim_jx_{n_j}(k)=1$: $x=(1,1,1,\dots)\notin c_0$. Absurdo. Por el [Teorema 9.23](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-reflexivo-sec), $c_0$ no es reflexivo.

*$\ell^1$.* La sucesión $(e_n)$ es acotada. Si $e_{n_k}\rightharpoonup x$ en $\ell^1$, las coordenadas dan $x=0$. Pero la funcional $y\in\ell^\infty=(\ell^1)^*$ con $y_{n_k}=(-1)^k$ da $\langle e_{n_k},y\rangle=(-1)^k\not\to0$. Absurdo.

La razón de ser del teorema aparece al buscar mínimos: es el **método directo** (*direct method*) del cálculo de variaciones (*calculus of variations*).

**Teorema 9.25** (los convexos continuos alcanzan el mínimo). Sean $X$ un espacio de Banach reflexivo, $C\subseteq X$ un convexo cerrado, no vacío y acotado, y $\varphi:C\to\mathbb R$ convexa y continua. Entonces existe $x_*\in C$ con $\varphi(x_*)=\inf_C\varphi$.

**Demostración · [Teorema 9.25](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-minimo).** Sea $m=\inf_C\varphi\in[-\infty,\infty)$ y $(x_n)$ en $C$ con $\varphi(x_n)\to m$. Está acotada, porque $C$ lo está; por el [Teorema 9.23](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-reflexivo-sec) hay una subsucesión $x_{n_k}\rightharpoonup x_*$. Como $C$ es convexo y cerrado, es débilmente cerrado (el [Teorema 9.19](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-mazur)) y $x_*\in C$. Para cada $t>m$, los conjuntos de nivel $S_t=\{x\in C:\ \varphi(x)\le t\}$ son convexos (por la convexidad de $\varphi$) y cerrados en norma (por la continuidad), luego débilmente cerrados. Para $k$ grande, $x_{n_k}\in S_t$, y por tanto $x_*\in S_t$. Así $\varphi(x_*)\le t$ para todo $t>m$, o sea $\varphi(x_*)\le m$. Como $\varphi$ toma valores reales, $m>-\infty$ y $\varphi(x_*)=m$. $\blacksquare$

∎

Sin reflexividad, el teorema es falso.

**Ejemplo 9.26** (un mínimo que no se alcanza en c₀). Sea $f(x)=\sum_n2^{-n}x_n$ en $c_0$: $|f(x)|\le\|x\|_\infty$, y $f$ es una funcional de norma $1$. El conjunto $C=\{x\in c_0:\ f(x)=1,\ \|x\|_\infty\le2\}$ es convexo, cerrado y acotado, y la norma $\varphi(x)=\|x\|_\infty$ es convexa y continua. Para $x\in C$, $1=f(x)\le\|x\|_\infty$, así que $\inf_C\|x\|\ge1$. Si $\|x\|_\infty=1$ con $f(x)=1$, la igualdad $\sum2^{-n}x_n=\sum2^{-n}$ con $|x_n|\le1$ fuerza $x_n=1$ para todo $n$, y $x\notin c_0$. Así que el ínfimo es $1$ (se acerca con los truncados $x^N/(1-2^{-N})$, donde $x^N=e_1+\dots+e_N$) y **no se alcanza**. En $c_0$, que no es reflexivo, la bola cerrada no es débilmente compacta (el [Ejemplo 9.24](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-no-reflexivos)).

> **En la práctica.** **La compacidad débil sostiene el cálculo de variaciones y los elementos finitos.** Que «minimizar la energía de una membrana» tenga solución es el [Teorema 9.25](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-minimo): una sucesión minimizante acotada en un espacio de Sobolev (*Sobolev space*, de funciones con derivadas débiles; reflexivo) tiene una subsucesión débilmente convergente, y la energía, convexa y continua, es semicontinua inferiormente para la topología débil. FEniCS y deal.II resuelven la versión discreta de la ecuación variacional cuya solución débil garantiza el teorema de Lax-Milgram. En el aprendizaje automático, el mismo argumento asegura que la regresión regularizada en un espacio de Hilbert con núcleo (las máquinas de vectores de soporte, *support vector machines*, de `scikit-learn`) tiene minimizador. En probabilidad, la convergencia en distribución es una convergencia débil-* de medidas. `scipy.integrate.quad` con `weight='sin'` usa la regla QAWO de QUADPACK (*weighted oscillatory*, de peso oscilatorio), la de la práctica; y Lean con `mathlib` incluye Banach-Alaoglu.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Demuestra que $x_n=(e_1+\dots+e_n)/\sqrt n$ converge débilmente a $0$ en $\ell^2$ pero no en norma, calculando $\|x_n\|_2$ y $\langle x_n,y\rangle$ para $y=(1/k)$ con $n=1,4,100$.

**Pista.** Usa el [Teorema 9.7](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-debil-lp): acotada y cada coordenada $1/\sqrt n\to0$. Para $y=(1/k)$, $\langle x_n,y\rangle=\tfrac1{\sqrt n}\sum_{k\le n}\tfrac1k$.

**Solución.** $\|x_n\|_2^2=n\cdot\tfrac1n=1$ para todo $n$, y la coordenada $k$ de $x_n$ es $1/\sqrt n\to0$ si $n\to\infty$ con $k$ fijo. Por el teorema, $x_n\rightharpoonup0$. No converge en norma a $0$ porque $\|x_n\|=1$. Con $y=(1/k)$: $\langle x_n,y\rangle=H_n/\sqrt n$, con $H_n=\sum_{k\le n}1/k$ el $n$-ésimo número armónico; $1$, $1{,}041667$ y $0{,}518738$ para $n=1,4,100$, y tiende a $0$ porque $H_n\sim\ln n$.

**Ejercicio 9.2** ★☆☆. Demuestra que la norma es débilmente semicontinua inferiormente: los conjuntos $\{x:\ \|x\|\le t\}$ son débilmente cerrados. Da un ejemplo donde $\|x\|<\liminf\|x_n\|$ con $x_n\rightharpoonup x$.

**Pista.** Una bola cerrada es convexa y cerrada en norma. Para el ejemplo, la base canónica.

**Solución.** $\{\|x\|\le t\}$ es convexo y cerrado en norma, luego débilmente cerrado por Mazur. Si $x_n\rightharpoonup x$ y $\liminf\|x_n\|<t$, infinitos $x_n$ están en la bola de radio $t$, y su límite débil también: $\|x\|\le t$. Con $e_n\rightharpoonup0$ en $\ell^2$: $\|0\|=0<1=\liminf\|e_n\|$.

**Ejercicio 9.3** ★★☆. Demuestra que si $x_n\rightharpoonup x$ en $X$ y $T\in L(X,Y)$, entonces $Tx_n\rightharpoonup Tx$ en $Y$. ¿Qué dice para el desplazamiento derecho $S$ de $\ell^2$ aplicado a $e_n$?

**Pista.** Para $g\in Y^*$, la composición $g\circ T$ está en $X^*$.

**Solución.** Para $g\in Y^*$, $g\circ T\in X^*$ (lineal, y continua porque $|g(Tx)|\le\|g\|\|T\|\|x\|$). Entonces $g(Tx_n)=(g\circ T)(x_n)\to(g\circ T)(x)=g(Tx)$. Con $S(x_1,x_2,\dots)=(0,x_1,x_2,\dots)$ de la galería, $Se_n=e_{n+1}$: la sucesión $e_{n+1}\rightharpoonup0$ y $S$ conserva la norma ($\|Se_n\|=1$): un operador acotado manda convergencia débil en convergencia débil, pero no baja normas.

**Ejercicio 9.4** ★★☆. En un espacio de Hilbert, demuestra que si $x_n\rightharpoonup x$ y $\|x_n\|\to\|x\|$, entonces $x_n\to x$ en norma. ¿Qué falla con $e_n$?

**Pista.** Expande $\|x_n-x\|^2$ con el producto interno. La funcional $z\mapsto\langle z,x\rangle$ es continua.

**Solución.** $\|x_n-x\|^2=\|x_n\|^2-2\operatorname{Re}\langle x_n,x\rangle+\|x\|^2$. Como $x_n\rightharpoonup x$, $\langle x_n,x\rangle\to\|x\|^2$, y el total tiende a $\|x\|^2-2\|x\|^2+\|x\|^2=0$. Con $e_n\rightharpoonup0$, $\|e_n\|=1\not\to0=\|0\|$: falta la hipótesis de las normas.

**Ejercicio 9.5** ★★☆. Calcula $\big\|\tfrac1N\sum_{k=1}^N\operatorname{sen}(kx)\big\|_{L^2[0,\pi]}$ y compara con la norma de un término.

**Pista.** Las ondas son ortogonales en $L^2[0,\pi]$ de norma al cuadrado $\pi/2$.

**Solución.** Por la ortogonalidad, la norma al cuadrado es $\tfrac1{N^2}\cdot N\cdot\tfrac\pi2=\tfrac\pi{2N}$: $\sqrt{\pi/(2N)}$, que vale $1{,}253314$ para $N=1$, $0{,}396333$ para $N=10$ y $0{,}125331$ para $N=100$. Un término suelto mide siempre $1{,}253314$. Es el lema de Mazur con pesos uniformes.

**Ejercicio 9.6** ★★★. **Banach-Saks en $\ell^2$.** Sea $x_n\rightharpoonup0$ en un espacio de Hilbert, con $\|x_n\|\le M$. Demuestra que hay una subsucesión $(x_{n_k})$ con $\tfrac1N\sum_{k\le N}x_{n_k}\to0$ en norma.

**Pista.** Elige $n_k$ con $|\langle x_{n_k},x_{n_j}\rangle|<1/k$ para $j<k$ (finitas condiciones). Expande el cuadrado de la norma de la suma.

**Solución.** Se toma $n_1=1$. Dados $n_1<\dots<n_{k-1}$, como $x_n\rightharpoonup0$, $\langle x_n,x_{n_j}\rangle\to0$ para cada $j<k$: existe $n_k>n_{k-1}$ con $|\langle x_{n_k},x_{n_j}\rangle|<1/k$ para todo $j<k$. Entonces

$$
\Big\|\sum_{k\le N}x_{n_k}\Big\|^2=\sum_k\|x_{n_k}\|^2+2\operatorname{Re}\sum_{j<k}\langle x_{n_k},x_{n_j}\rangle\le NM^2+2\sum_{k\le N}\frac{k-1}k\le N(M^2+2),
$$

y $\big\|\tfrac1N\sum_{k\le N}x_{n_k}\big\|^2\le(M^2+2)/N\to0$.

**Ejercicio 9.7** ★★★. Demuestra que si $\dim X=\infty$, la esfera unitaria $S=\{x:\|x\|=1\}$ es débilmente densa en la bola cerrada $B_X$: su clausura débil es $B_X$.

**Pista.** Sea $\|x_0\|<1$. Un entorno débil de $x_0$ contiene una recta $x_0+tv$ por la parte (c) del [Proposición 9.2](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-debil-prop). La función $t\mapsto\|x_0+tv\|$ es continua.

**Solución.** La bola cerrada es convexa y cerrada en norma, luego débilmente cerrada ([Teorema 9.19](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html#af09-mazur)): la clausura débil de $S$ está dentro de $B_X$. Recíprocamente, sea $\|x_0\|<1$ y $V$ un entorno débil de $x_0$. Por (c), $V$ contiene $x_0+tv$ para todo escalar $t$, con $v\ne0$. La función $t\mapsto\|x_0+tv\|$ es continua, vale $\|x_0\|<1$ en $t=0$ y tiende a infinito, así que vale $1$ en algún $t$: $V$ corta a $S$. Los puntos de norma $1$ ya están en $S$.

## Con la IA

### Prompt para la IA: Ponme a prueba con convergencia débil

```
Dame una sucesión de $\ell^2$, de $L^2[0,\pi]$ o de $c_0$ (por ejemplo $e_n+e_{2n}$ o $\operatorname{sen}(nx)/\sqrt n$). Yo diré si converge en norma, débilmente o de ninguna manera, justificando con la acotación y las funcionales que pruebo. Si afirmo convergencia débil con una sola funcional, dame una que la refute.
```

### Prompt para la IA: Revisa mi demostración de Banach-Alaoglu

```
Te voy a pasar mi demostración de Banach-Alaoglu con Tijonov. Comprueba que los discos $D_x$ tengan radio $\|x\|$, que la topología producto coincida con la débil-* en la bola y que la imagen se muestre cerrada con las igualdades de la linealidad. Señala el primer paso que no se justifica sin darme la demostración correcta.
```

## La idea clave

La norma tiene demasiados abiertos para que la bola sea compacta en dimensión infinita. La topología débil, la más pobre que deja continuas a las funcionales, y la débil-* del dual tienen menos: $e_n$ en $\ell^2$ y $\operatorname{sen}(nx)$ en $L^2$ van a $0$ con norma constante, la bola de $X^*$ es débil-* compacta (Banach-Alaoglu, por Tijonov), los convexos cerrados siguen cerrados (Mazur) y en un reflexivo toda sucesión acotada tiene una subsucesión débilmente convergente, de donde una función convexa continua alcanza su mínimo. **Si la bola no es compacta en norma, se debilita la topología hasta que lo sea.**

## Pruébate

### Pruébate

- **¿Por qué $e_n\rightharpoonup0$ en $\ell^2$ y no en norma?**
  Respuesta: Es acotada con coordenadas que se anulan, y $\langle e_n,y\rangle=y_n\to0$; pero $\|e_n\|=1$.
- **¿Por qué una sucesión débilmente convergente está acotada?**
  Respuesta: Los $Jx_n$ están puntualmente acotados sobre el Banach $X^*$, y la acotación uniforme los acota.
- **¿Qué dice Banach-Alaoglu y qué usa?**
  Respuesta: Que la bola de $X^*$ es débil-* compacta; usa Tijonov sobre el producto de discos de radio $\|x\|$.
- **¿Qué afirma el lema de Mazur sobre $x_n\rightharpoonup x$?**
  Respuesta: Que hay combinaciones convexas de los $x_k$, $k\ge n$, que convergen a $x$ en norma.
- **¿Por qué $c_0$ no es reflexivo según este capítulo?**
  Respuesta: Porque $e_1+\dots+e_n$ es acotada y su único límite débil posible, $(1,1,\dots)$, no está en $c_0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se demuestra el teorema de Eberlein-Šmulian y por qué la compacidad débil y la secuencial coinciden?
   Pista: busca «Eberlein–Šmulian theorem proof weakly compact sequentially».
2. ¿Cómo se demuestra el teorema de Schur para $\ell^1$?
   Pista: busca «Schur property ell^1 weak convergence norm convergence proof».
3. ¿Qué dice el teorema de Krein-Milman sobre los puntos extremos de la bola débil-* compacta?
   Pista: busca «Krein–Milman theorem weak-star compact convex set extreme points».
4. ¿Qué afirma el teorema de James sobre funcionales que alcanzan su norma?
   Pista: busca «James theorem reflexive norm attaining functionals».
5. ¿Qué es el lema de Goldstine y por qué da el recíproco de Kakutani?
   Pista: busca «Goldstine theorem weak-star density unit ball bidual».

## Para saber más

### Para saber más

- [Weak topology](https://en.wikipedia.org/wiki/Weak_topology) · la topología débil y su relación con las funcionales continuas, en inglés
- [Banach–Alaoglu theorem](https://en.wikipedia.org/wiki/Banach%E2%80%93Alaoglu_theorem) · enunciado, demostración con Tijonov y la versión secuencial, en inglés
- [Mazur's lemma](https://en.wikipedia.org/wiki/Mazur%27s_lemma) · combinaciones convexas que convergen en norma, en inglés
- [Reflexive space](https://en.wikipedia.org/wiki/Reflexive_space) · la caracterización por compacidad débil de la bola, en inglés
- [Riemann–Lebesgue lemma](https://en.wikipedia.org/wiki/Riemann%E2%80%93Lebesgue_lemma) · los coeficientes de Fourier tienden a cero, en inglés
- [Tychonoff's theorem](https://en.wikipedia.org/wiki/Tychonoff%27s_theorem) · el teorema de producto de compactos y su equivalencia con el axioma de elección, en inglés
- [scipy.integrate.quad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html) · la integración con peso 'sin' para integrandos oscilantes, en inglés

---

# Espacios de Hilbert

*Un espacio de Banach sabe medir distancias; un espacio de Hilbert sabe además medir ángulos. Con un producto interno que no deja escapar ningún límite se recupera casi toda la geometría de la escuela: perpendiculares, proyecciones, el teorema de Pitágoras, coordenadas con respecto a ejes ortogonales. Este capítulo parte del producto interno y de la desigualdad de Cauchy-Schwarz, caracteriza con la ley del paralelogramo (parallelogram law) las normas que vienen de un producto interno (Jordan y von Neumann), demuestra que se puede proyectar sobre cualquier convexo cerrado (teorema de la proyección, projection theorem), que todo funcional continuo es un producto interno con un vector (Riesz), y construye las bases ortonormales: la desigualdad de Bessel (Bessel's inequality), la identidad de Parseval (Parseval's identity) y el hecho de que todo Hilbert separable (con un denso numerable) es ℓ². La serie de Fourier (Fourier series) resulta ser la lista de coordenadas de una función en la base trigonométrica de L².*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html.

El material de Matemática está en proceso de curado: puede tener errores.

En los [capítulos anteriores](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html) un vector se describía por su norma y por sus coordenadas. Falta una herramienta que el curso de Álgebra lineal usaba sin pensarlo: el **ángulo**. El [capítulo 14 de Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/14-espacios-de-hilbert.html) presentó $\ell^2$, $L^2$ y la proyección con ejemplos; aquí se demuestra todo en general y se prepara el [cap. 11](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html).

## Formas hermíticas y cuadráticas, formas positivas y Cauchy-Schwarz

> **Imagínalo así.** En el plano, el producto punto $\mathbf x\cdot\mathbf y$ dice cuánto apunta $\mathbf x$ en la dirección de $\mathbf y$: vale cero si son perpendiculares y es máximo si apuntan igual. De él salen todas las medidas, la longitud $\sqrt{\mathbf x\cdot\mathbf x}$ y el ángulo. Con infinitas coordenadas hay que pedir que la receta siga valiendo, y eso es un producto interno.

**Definición 10.1** (forma sesquilineal, hermítica y cuadrática). Sea $X$ un espacio vectorial sobre $\mathbb K=\mathbb R$ o $\mathbb C$. Una **forma sesquilineal** (*sesquilinear form*) es una función $B:X\times X\to\mathbb K$ lineal en la primera variable y conjugado-lineal en la segunda: $B(\alpha x+\beta x',y)=\alpha B(x,y)+\beta B(x',y)$ y $B(x,\alpha y+\beta y')=\bar\alpha B(x,y)+\bar\beta B(x,y')$. Es **hermítica** (*Hermitian*) si $B(y,x)=\overline{B(x,y)}$. Su **forma cuadrática** (*quadratic form*) es $q(x)=B(x,x)$, real si $B$ es hermítica. La forma es **positiva** (*positive*) si $q(x)\ge0$ para todo $x$, y **definida positiva** si además $q(x)=0$ solo para $x=0$.

**Definición 10.2** (producto interno y espacio de Hilbert). Un **producto interno** (*inner product*) $\langle x,y\rangle$ es una forma sesquilineal hermítica y definida positiva, y $\|x\|=\sqrt{\langle x,x\rangle}$ es su **norma**. Un espacio con producto interno es un **espacio prehilbertiano** (*pre-Hilbert space*). Si además es completo para esa norma, es un **espacio de Hilbert** (*Hilbert space*), y se escribe $H$. Dos vectores son **ortogonales** (*orthogonal*), $x\perp y$, si $\langle x,y\rangle=0$.

**Observación 10.3** (La galería). Los espacios de Hilbert de la galería son $\ell^2$, con $\langle x,y\rangle=\sum x_n\bar y_n$, y $L^2$ de un intervalo, con $\langle f,g\rangle=\int f\bar g$. Entraron en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html) como $\ell^p$ y $L^p$ con $p=2$, y su completitud es la de $\ell^p$ (cap. 1) y el teorema de Riesz-Fischer ([Teoría de la medida, cap. 8](https://aaramirez.github.io/medida/08-espacios-lp.html)). En este capítulo los protagonistas son $\ell^2$ con el vector $x=(1/n)$ (norma $\pi/\sqrt6$), $L^2[-1,1]$ con $\lvert x\rvert$ y $L^2[-\pi,\pi]$ con $f(x)=x$.

*Diagrama: **Dónde viven los espacios de Hilbert.** Dentro de los espacios normados hay dos óvalos que se cruzan: el de los espacios de Banach (los completos) y el de los espacios con producto interno. Su intersección, en verde, son los espacios de Hilbert: $\mathbb R^n$, $\ell^2$, $L^2$. Solo de Banach: $\ell^p$ con $p\ne2$, $c_0$, $C[0,1]$. Solo con producto interno: $c_{00}$ con el producto de $\ell^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-diagrama-1))

La norma de un producto interno se recupera del producto con una **fórmula de polarización** (*polarization identity*): el producto se lee en las normas.

**Proposición 10.4** (identidad de polarización). Si $\|\cdot\|$ viene de un producto interno, entonces $\|x+\lambda y\|^2=\|x\|^2+|\lambda|^2\|y\|^2+2\operatorname{Re}(\bar\lambda\langle x,y\rangle)$ y, en el caso complejo,

$$
\langle x,y\rangle=\tfrac14\sum_{k=0}^{3}i^k\,\|x+i^ky\|^2 ,\tag{10.1}
$$

mientras que en el caso real $\langle x,y\rangle=\tfrac14\big(\|x+y\|^2-\|x-y\|^2\big)$.

**Demostración · [Proposición 10.4](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-polarizacion).** La primera igualdad sale de desarrollar $\langle x+\lambda y,x+\lambda y\rangle$ con la sesquilinealidad: $\|x\|^2+\bar\lambda\langle x,y\rangle+\lambda\langle y,x\rangle+|\lambda|^2\|y\|^2$, y $\bar\lambda\langle x,y\rangle+\lambda\langle y,x\rangle=2\operatorname{Re}(\bar\lambda\langle x,y\rangle)$. Con $\lambda=i^k$ y multiplicando por $i^k$, la suma sobre $k=0,\dots,3$ es $(\|x\|^2+\|y\|^2)\sum i^k+4\langle x,y\rangle+\langle y,x\rangle\sum i^{2k}$. Como $\sum_k i^k=0$ y $\sum_k i^{2k}=1-1+1-1=0$, queda $4\langle x,y\rangle$. El caso real es el mismo con $\lambda=\pm1$. $\blacksquare$

∎

El resultado que sostiene todo el capítulo vale para cualquier forma positiva, definida o no.

**Teorema 10.5** (desigualdad de Cauchy-Schwarz). Si $B$ es una forma sesquilineal hermítica y positiva, con forma cuadrática $q$, entonces

$$
|B(x,y)|^2\le q(x)\,q(y)\qquad\text{para todo }x,y\in X .\tag{10.2}
$$

Si $B$ es un producto interno, la igualdad se da si y solo si $x$ e $y$ son linealmente dependientes.

La idea: $x$ menos su proyección sobre $y$ tiene «longitud» no negativa, y esa cuenta contiene la desigualdad.

**Demostración · [Teorema 10.5](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-cs).** Si $B(x,y)=0$ no hay nada que probar. Si no, sea $\lambda$ con $|\lambda|=1$ tal que $B(x,\lambda y)=\bar\lambda B(x,y)=|B(x,y)|$, y reemplaza $y$ por $\lambda y$, que no cambia $q(y)$ ni $|B(x,y)|$. Entonces $B(x,y)=|B(x,y)|\ge0$ es real, y para todo $t\in\mathbb R$,

$$
0\le q(x-ty)=q(x)-2t\,|B(x,y)|+t^2q(y).\tag{10.3}
$$

Si $q(y)=0$, un polinomio de grado $\le1$ en $t$ que nunca es negativo es constante, así que $|B(x,y)|=0$, contra la suposición. Si $q(y)>0$, un polinomio cuadrático no negativo tiene discriminante $\le0$: $4|B(x,y)|^2-4q(x)q(y)\le0$. Para la igualdad, con un producto interno y $y\ne0$, en $t_0=|B(x,y)|/q(y)$ el polinomio [(10.3)](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#eq:af10-cuad) vale $q(x)-|B(x,y)|^2/q(y)$, que se anula exactamente cuando se da la igualdad; entonces $q(x-t_0y)=0$, es decir $x=t_0y$. El recíproco es un cálculo directo. $\blacksquare$

∎

*Diagrama: **Cauchy-Schwarz con un dibujo.** Dos vectores $x$ e $y$ desde el origen, la proyección $p=(\langle x,y\rangle/\|y\|^2)\,y$ de $x$ sobre $y$ y el resto $r=x-p$, perpendicular a $y$ con su marca de ángulo recto. A la derecha, la cuenta: Pitágoras da $\|x\|^2=\|p\|^2+\|r\|^2$, de donde $|\langle x,y\rangle|^2\le\|x\|^2\|y\|^2$ con igualdad solo si $r=0$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-diagrama-2))

**Corolario 10.6** (la norma del producto interno). En un espacio con producto interno, $\|x\|=\sqrt{\langle x,x\rangle}$ es una norma, el producto es continuo, y $x\perp y$ implica $\|x+y\|^2=\|x\|^2+\|y\|^2$ (**Pitágoras**).

**Demostración · [Corolario 10.6](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-norma).** La homogeneidad y la definición positiva vienen de la forma. Para la desigualdad triangular, $\|x+y\|^2=\|x\|^2+2\operatorname{Re}\langle x,y\rangle+\|y\|^2\le\|x\|^2+2\|x\|\|y\|+\|y\|^2=(\|x\|+\|y\|)^2$ por [(10.2)](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#eq:af10-cs). Para la continuidad, $|\langle x,y\rangle-\langle x',y'\rangle|\le|\langle x-x',y\rangle|+|\langle x',y-y'\rangle|\le\|x-x'\|\|y\|+\|x'\|\|y-y'\|$. Pitágoras es el desarrollo de la primera igualdad de la polarización con $\langle x,y\rangle=0$. $\blacksquare$

∎

## La ley del paralelogramo: cuándo una norma viene de un producto interno

La pregunta natural es inversa: dada una norma, ¿hay un producto interno detrás? La respuesta es la **ley del paralelogramo** (*parallelogram law*), que sirve de prueba rápida.

**Proposición 10.7** (ley del paralelogramo). En un espacio con producto interno, $\|x+y\|^2+\|x-y\|^2=2\|x\|^2+2\|y\|^2$ para todo $x,y$.

**Demostración · [Proposición 10.7](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-paralelogramo).** Por la primera igualdad de la [Proposición 10.4](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-polarizacion) con $\lambda=1$ y $\lambda=-1$, $\|x\pm y\|^2=\|x\|^2+\|y\|^2\pm2\operatorname{Re}\langle x,y\rangle$. Al sumar, los términos con $\operatorname{Re}\langle x,y\rangle$ se cancelan. $\blacksquare$

∎

Se llama así porque, en el plano, las diagonales de un paralelogramo de lados $x$ e $y$ son $x+y$ y $x-y$. Sirve para descartar espacios.

**Ejemplo 10.8** (ℓᵖ con p ≠ 2 no es de Hilbert). Sean $x=e_1$, $y=e_2$ en $\ell^p$. Entonces $\|x\pm y\|_p=2^{1/p}$ y $\|x\|_p=\|y\|_p=1$, así que el lado izquierdo de la ley vale $2\cdot2^{2/p}$ y el derecho, $4$. Son iguales solo si $2^{2/p}=2$, es decir, $p=2$. Para $p=1$ el desequilibrio es $4$; para $p=\infty$, $-2$. En $C[0,1]$, $f=1$ y $g=x$ dan $5\ne4$ (ejercicio 3).

*Diagrama: **La ley del paralelogramo y su defecto.** A la izquierda, un paralelogramo de lados $x$, $y$ con sus dos diagonales $x+y$ y $x-y$ y la fórmula de la ley. A la derecha, barras con el defecto $\|x+y\|^2+\|x-y\|^2-2\|x\|^2-2\|y\|^2$ de $x=(1,0)$, $y=(0,1)$ en $\ell^p$: $4$ con $p=1$, $1{,}039684$ con $p=1{,}5$, $0$ con $p=2$ y $-0{,}825198$ con $p=3$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-diagrama-3))

> **Laboratorio interactivo: La ley del paralelogramo: elige p entre 1 e ∞ y dos vectores del plano, y mira la diferencia entre ‖x + y‖² + ‖x − y‖² y 2‖x‖² + 2‖y‖², que solo se anula para p = 2**
>
> Elige la norma $\ell^p$ de $\mathbb R^2$ con el deslizador de $p$ (de $1$ a $10$, o la casilla $\infty$) y arrastra las puntas de $x$ e $y$. El panel izquierdo muestra la bola unidad, el paralelogramo y sus diagonales; el derecho, las dos cantidades de la ley como barras. El defecto es la diferencia, y con $x=(1,0)$, $y=(0,1)$ vale $4$ ($p=1$), $1{,}039684$ ($p=1{,}5$), $0$ ($p=2$) y $-0{,}825198$ ($p=3$). Con $p\ne2$ busca una posición en la que se anule y otra en la que no.
>
> Arrastra la punta de x (azul) o la de y (verde) en el panel izquierdo, también con el dedo; los deslizadores hacen lo mismo. Los valores van de −1,5 a 1,5.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-lab-1

La recíproca es el teorema de Jordan y von Neumann (1935): la ley del paralelogramo no es solo una consecuencia, sino la **única** condición.

**Teorema 10.9** (Jordan-von Neumann). Una norma $\|\cdot\|$ en un espacio $X$ viene de un producto interno si y solo si cumple la ley del paralelogramo. En ese caso el producto es el de la polarización [(10.1)](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#eq:af10-polar).

La idea: se define el producto con la fórmula de polarización y se comprueba una propiedad tras otra; el paralelogramo da la aditividad y la continuidad de la norma, la homogeneidad.

**Demostración · [Teorema 10.9](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-jvn).** Una dirección es la [Proposición 10.7](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-paralelogramo). Para la otra, supón la ley.

*Caso real.* Sea $B(x,y)=\tfrac14(\|x+y\|^2-\|x-y\|^2)$. Es simétrica, $B(x,x)=\tfrac14\|2x\|^2=\|x\|^2$, $B(0,y)=0$ y $B(-x,y)=-B(x,y)$. *Aditividad.* Para $x,z,y$ cualesquiera, por la ley aplicada a $x+y$ y $z$, y luego a $x-y$ y $z$,

$$
4\big[B(x+z,y)+B(x-z,y)\big]=\big(\|x+y+z\|^2+\|x+y-z\|^2\big)-\big(\|x-y+z\|^2+\|x-y-z\|^2\big)=2\|x+y\|^2-2\|x-y\|^2=8B(x,y).\tag{10.4}
$$

Así $B(x+z,y)+B(x-z,y)=2B(x,y)$. Con $x=\tfrac{a+b}2$ y $z=\tfrac{a-b}2$ se obtiene $B(a,y)+B(b,y)=2B\big(\tfrac{a+b}2,y\big)$, y con $b=0$, $B(a,y)=2B(a/2,y)$. Entonces $B(a,y)+B(b,y)=B(a+b,y)$. *Racionales.* De la aditividad, $B(nx,y)=nB(x,y)$ para $n\in\mathbb N$, y con $B(-x,y)=-B(x,y)$ vale para $n\in\mathbb Z$. Si $q=n/m$, $mB(qx,y)=B(nx,y)=nB(x,y)$, así que $B(qx,y)=qB(x,y)$. *Reales.* Como la norma es continua, $t\mapsto B(tx,y)$ es continua y coincide con $t\,B(x,y)$ en $\mathbb Q$, luego en $\mathbb R$. Así $B$ es bilineal simétrica y positiva definida: es un producto interno con $B(x,x)=\|x\|^2$.

*Caso complejo.* Sea $B$ la misma función (la parte real de la polarización) y define $\langle x,y\rangle=B(x,y)+i\,B(x,iy)$, que es la [(10.1)](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#eq:af10-polar). Como $\|ix\|=\|x\|$, $B(ix,iy)=B(x,y)$. Es real-lineal en cada variable porque $B$ lo es (y la conjugación-linealidad en $y$ saldrá del carácter hermítico). Para $\langle ix,y\rangle=i\langle x,y\rangle$: $\langle ix,y\rangle=B(ix,y)+iB(ix,iy)=B(ix,y)+iB(x,y)$ y $i\langle x,y\rangle=iB(x,y)-B(x,iy)$; basta $B(ix,y)=-B(x,iy)$, que sale de $B(ix,y)=B(i\cdot ix,iy)=B(-x,iy)$. Para el carácter hermítico: $B(y,ix)=B(iy,i\cdot ix)=-B(iy,x)=-B(x,iy)$, luego $\langle y,x\rangle=B(x,y)-iB(x,iy)=\overline{\langle x,y\rangle}$. Y $\langle x,x\rangle=\|x\|^2+iB(x,ix)$, con $B(x,ix)=B(ix,-x)=-B(x,ix)$ por simetría, o sea $0$. $\blacksquare$

∎

*Diagrama: **La demostración de Jordan-von Neumann.** Siete cajas en columna: la norma con la ley; la forma $B$ definida por polarización; la aditividad (que usa el paralelogramo); la homogeneidad racional; la continuidad que la lleva a $\mathbb R$; el caso complejo con $\langle x,y\rangle=B(x,y)+iB(x,iy)$; y la conclusión $\langle x,x\rangle=\|x\|^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-diagrama-4))

## El teorema de la proyección sobre un convexo cerrado y la distancia mínima

En el plano, el punto de una recta más cercano a $x$ es el pie de la perpendicular. El **teorema de la proyección** (*projection theorem*) dice que eso sigue valiendo en dimensión infinita y que la recta puede ser cualquier conjunto convexo cerrado.

**Teorema 10.10** (teorema de la proyección). Sea $H$ un espacio de Hilbert, $C\subseteq H$ **convexo** (*convex*: contiene el segmento entre dos puntos suyos), **cerrado** y no vacío, y $x\in H$. Existe un único $y\in C$ con $\|x-y\|=d(x,C)=\inf_{z\in C}\|x-z\|$. Además, $y$ es el único punto de $C$ que cumple

$$
\operatorname{Re}\langle x-y,\,z-y\rangle\le0\qquad\text{para todo }z\in C .\tag{10.5}
$$

La idea: la ley del paralelogramo hace que dos puntos de $C$ casi óptimos estén cerca entre sí, y la completitud da el límite.

**Demostración · [Teorema 10.10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-proyeccion).** Sea $d=d(x,C)$ y $z_n\in C$ con $\|x-z_n\|\to d$. Aplica la ley del paralelogramo a $u=x-z_n$ y $v=x-z_m$, cuya diferencia es $z_m-z_n$ y cuya suma es $2x-z_n-z_m$:

$$
\|z_n-z_m\|^2=2\|x-z_n\|^2+2\|x-z_m\|^2-4\Big\|x-\tfrac{z_n+z_m}2\Big\|^2 .\tag{10.6}
$$

El punto medio $\tfrac{z_n+z_m}2$ está en $C$ por la convexidad, así que $\|x-\tfrac{z_n+z_m}2\|\ge d$ y $\|z_n-z_m\|^2\le2\|x-z_n\|^2+2\|x-z_m\|^2-4d^2\to0$. La sucesión es de Cauchy; por la completitud converge a un $y$, que está en $C$ por ser cerrado, y $\|x-y\|=d$ por la continuidad de la norma.

*Unicidad.* Si $y,y'\in C$ cumplen $\|x-y\|=\|x-y'\|=d$, la cuenta [(10.6)](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#eq:af10-cauchy) con $z_n=y$, $z_m=y'$ da $\|y-y'\|^2\le2d^2+2d^2-4d^2=0$.

*Caracterización.* Si $y$ es el más cercano y $z\in C$, el punto $z_t=y+t(z-y)$ está en $C$ para $0\le t\le1$ y $\|x-z_t\|^2=\|x-y\|^2-2t\operatorname{Re}\langle x-y,z-y\rangle+t^2\|z-y\|^2\ge\|x-y\|^2$. Entonces $-2\operatorname{Re}\langle x-y,z-y\rangle+t\|z-y\|^2\ge0$, y al hacer $t\to0^+$ sale [(10.5)](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#eq:af10-obtuso). Recíprocamente, si $y\in C$ cumple [(10.5)](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#eq:af10-obtuso), para $z\in C$, $\|x-z\|^2=\|x-y\|^2-2\operatorname{Re}\langle x-y,z-y\rangle+\|z-y\|^2\ge\|x-y\|^2$. $\blacksquare$

∎

La condición [(10.5)](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#eq:af10-obtuso) se lee como una **geometría**: el ángulo en $y$ entre $x-y$ y cualquier $z-y$ es obtuso (o recto). Todo $C$ queda del lado opuesto a $x$ de la recta perpendicular a $x-y$ por $y$.

*Diagrama: **Convexo y no convexo.** A la izquierda, un convexo cerrado $C$, un punto $x$, su más cercano $y$, la recta perpendicular a $x-y$ por $y$ y un $z\in C$: el ángulo entre $x-y$ y $z-y$ es obtuso. A la derecha, dos discos (no convexo) y un punto $x$ sobre el eje de simetría: hay dos puntos igual de cercanos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-diagrama-5))

> **Laboratorio interactivo: Proyección sobre un convexo: arrastra un punto fuera de un convexo cerrado del plano y mira el punto más cercano con el ángulo obtuso que lo caracteriza; cambia a un conjunto no convexo y mira aparecer dos más cercanos**
>
> Elige un conjunto $C$ y arrastra $x$. El punto verde $y$ es el más cercano de $C$; la recta punteada pasa por $y$ y es perpendicular a $x-y$. La lectura da el menor ángulo entre $x-y$ y $z-y$ al recorrer $C$, que en un convexo nunca baja de $90^\circ$. En los conjuntos no convexos, el botón lleva $x$ al eje de simetría y aparecen dos puntos más cercanos.
>
> Arrastra el punto x (negro) con el ratón o el dedo, o usa los deslizadores. El punto verde es y, el más cercano a x en C; la recta punteada pasa por y y es perpendicular a x − y.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-lab-2

*Diagrama: **La demostración del teorema de la proyección.** Siete cajas: la sucesión minimizante; el paralelogramo con $u=x-z_n$, $v=x-z_m$; la fórmula de $\|z_n-z_m\|^2$; la cota con $d$ (aquí se usa la convexidad); Cauchy, completitud y cerrado (aquí se usan la completitud y que $C$ es cerrado); unicidad; y la caracterización con el ángulo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-diagrama-6))

El caso más importante es el de un subespacio, donde el ángulo obtuso se vuelve recto.

**Corolario 10.11** (descomposición ortogonal). Si $M$ es un subespacio cerrado de $H$, cada $x\in H$ se escribe de una sola manera como $x=y+w$ con $y\in M$ y $w\in M^\perp=\{w:\langle w,m\rangle=0\ \forall m\in M\}$. La función $P_M:x\mapsto y$ (la **proyección ortogonal**, *orthogonal projection*) es lineal, $P_M^2=P_M$, $\|x\|^2=\|P_Mx\|^2+\|x-P_Mx\|^2$ y $\|P_M\|\le1$. Además $M^\perp$ es cerrado, $(M^\perp)^\perp=M$, y $M$ es denso en $H$ si y solo si $M^\perp=\{0\}$.

**Demostración · [Corolario 10.11](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-ortogonal).** Sea $y=P_Mx$ el más cercano de $M$ a $x$. Para $m\in M$ y $t\in\mathbb K$, $y+tm\in M$, y [(10.5)](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#eq:af10-obtuso) da $\operatorname{Re}\big(\bar t\langle x-y,m\rangle\big)\le0$ para todo $t$. Con $t=\langle x-y,m\rangle$ queda $|\langle x-y,m\rangle|^2\le0$: $x-y\in M^\perp$. Si $x=y'+w'$ es otra descomposición, $y-y'=w'-w\in M\cap M^\perp=\{0\}$, pues $\|v\|^2=\langle v,v\rangle=0$ si $v$ está en los dos. La unicidad da la linealidad: $\alpha y_1+\beta y_2+(\alpha w_1+\beta w_2)$ descompone a $\alpha x_1+\beta x_2$. El teorema de Pitágoras da la identidad de normas y $\|P_M\|\le1$. $M^\perp=\bigcap_{m\in M}\ker\langle\cdot,m\rangle$ es una intersección de núcleos de funcionales continuos, luego cerrado. Siempre $M\subseteq(M^\perp)^\perp$; si $x\in(M^\perp)^\perp$, entonces $x-P_Mx\in M^\perp$ y a la vez es $x$ menos algo de $M\subseteq(M^\perp)^\perp$, así que está en $(M^\perp)^\perp\cap M^\perp=\{0\}$. Por último, $M^\perp=\overline M^{\perp}$ por continuidad del producto, y si $M^\perp=\{0\}$ entonces $\overline M=\overline M^{\perp\perp}=H$; la otra dirección es inmediata, porque $H^\perp=\{0\}$. $\blacksquare$

∎

La completitud no es un adorno.

**Ejemplo 10.12** (sin completitud, el corolario falla). En $c_{00}$ con el producto de $\ell^2$, sea $M=\{x:\sum x_k/k=0\}$, el núcleo de un funcional continuo (por Cauchy-Schwarz, pues $(1/k)\in\ell^2$) que no se anula en $e_1$: $M$ es cerrado y propio. Pero $M^\perp=\{0\}$: los vectores $v_{nm}=ne_n-me_m$ están en $M$, y si $y\perp v_{nm}$ entonces $ny_n=my_m$ para todo $n,m$, es decir $y_n=c/n$, que solo está en $c_{00}$ si $c=0$. No hay descomposición $e_1=y+w$ con $w\in M^\perp$.

## El teorema de representación de Riesz

En el [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html) el dual de cada espacio costaba un teorema. En un Hilbert cuesta una línea: cada funcional es «multiplicar por un vector».

**Teorema 10.13** (representación de Riesz-Fréchet). Sea $H$ de Hilbert y $f\in H^*$. Existe un único $y\in H$ tal que $f(x)=\langle x,y\rangle$ para todo $x$, y $\|f\|=\|y\|$.

La idea: el núcleo de $f$ es un hiperplano; el vector $y$ es perpendicular a él.

**Demostración · [Teorema 10.13](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-riesz).** Si $f=0$, $y=0$. Si no, $\ker f$ es un subespacio cerrado y propio, así que por el [Corolario 10.11](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-ortogonal) existe $z_0\in(\ker f)^\perp$ con $z_0\ne0$. Para cualquier $x$, el vector $f(x)z_0-f(z_0)x$ está en $\ker f$ (aplicar $f$ da $0$), luego es ortogonal a $z_0$:

$$
f(x)\|z_0\|^2=f(z_0)\langle x,z_0\rangle=\Big\langle x,\ \overline{f(z_0)}\,z_0\Big\rangle ,\tag{10.7}
$$

y $y=\overline{f(z_0)}\,z_0/\|z_0\|^2$ sirve. Unicidad: si $\langle x,y\rangle=\langle x,y'\rangle$ para todo $x$, con $x=y-y'$ se obtiene $\|y-y'\|^2=0$. Normas: $|f(x)|\le\|x\|\|y\|$ por Cauchy-Schwarz, y $f(y)=\|y\|^2$ da $\|f\|\ge\|y\|$. $\blacksquare$

∎

*Diagrama: **El vector de Riesz.** Un plano con el núcleo de $f$ como recta, el vector $z_0$ perpendicular a ella y un $x$ descompuesto en su parte en $\ker f$ más un múltiplo de $z_0$. Debajo, $y=\overline{f(z_0)}z_0/\|z_0\|^2$. A la derecha, dos ejemplos: en $\ell^2$, $f(x)=\sum x_n/n$ se representa con $y=(1/n)$ y $\|f\|=\pi/\sqrt6=1{,}282550$; en $L^2[0,1]$, $f(h)=\int_0^1th(t)\,dt$ se representa con $y(t)=t$ y $\|f\|=1/\sqrt3=0{,}577350$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-diagrama-7))

La correspondencia $y\mapsto\langle\cdot,y\rangle$ es una biyección isométrica $H\to H^*$, conjugado-lineal ($\langle x,\alpha y\rangle=\bar\alpha\langle x,y\rangle$): en un Hilbert, el dual **es** el espacio. Para $\ell^2$ es el caso $p=2$ del [cap. 7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html), $(\ell^p)^*=\ell^q$; para $L^2$, el caso $p=2$ de Riesz en $L^p$. Por eso $H$ es reflexivo, propiedad que el [cap. 9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html) aplica a los espacios reflexivos: basta aplicar Riesz dos veces, y la composición de dos aplicaciones conjugado-lineales es lineal y coincide con $J$.

**Ejemplo 10.14** (los vectores de Riesz de la galería). En $\ell^2$, $f(x)=\sum x_n/n$ es continuo porque $|f(x)|\le\|x\|_2\|(1/n)\|_2$ y $\|(1/n)\|_2=\pi/\sqrt6=1{,}282550$; el representante es $y=(1/n)$ y la desigualdad es exacta ahí: $f(y)=\sum1/n^2=\pi^2/6=\|y\|^2$. En $L^2[0,1]$, $f(h)=\int_0^1t\,h(t)\,dt$ se representa con $y(t)=t$ y $\|f\|=\|y\|_2=1/\sqrt3=0{,}577350$ (ejercicio 8 con otro peso). Evaluar en un punto, $h\mapsto h(0)$, no es un funcional de $L^2$ (las clases de funciones no tienen valor en un punto), y en $C[0,1]$, que no es de Hilbert, es continuo pero **no** es $\int hg$ para ninguna $g$: es la delta de Dirac (ejemplos del [cap. 9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html)).

## Conjuntos ortonormales y Gram-Schmidt numerable (el caso finito está en Álgebra lineal avanzada)

**Definición 10.15** (familia ortonormal). Una familia $(e_i)$ en $H$ es **ortonormal** (*orthonormal*) si $\langle e_i,e_j\rangle=\delta_{ij}$, es decir, $\|e_i\|=1$ y $e_i\perp e_j$ si $i\ne j$.

Una familia ortonormal es linealmente independiente: si $\sum_{k\le n}c_ke_k=0$, el producto con $e_j$ da $c_j=0$. Más aún, las coordenadas se calculan con un producto: si $x=\sum_{k\le n}c_ke_k$, entonces $c_k=\langle x,e_k\rangle$. Y la proyección sobre el subespacio que generan es explícita.

**Proposición 10.16** (proyección sobre un subespacio de dimensión finita). Si $e_1,\dots,e_N$ es ortonormal y $M=\operatorname{gen}(e_1,\dots,e_N)$, entonces $P_Mx=\sum_{k\le N}\langle x,e_k\rangle e_k$ y $\|x-P_Mx\|^2=\|x\|^2-\sum_{k\le N}|\langle x,e_k\rangle|^2$.

**Demostración · [Proposición 10.16](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-proy-finita).** $M$ tiene dimensión finita, así que es cerrado. Sea $y=\sum\langle x,e_k\rangle e_k\in M$. Entonces $\langle x-y,e_j\rangle=\langle x,e_j\rangle-\langle x,e_j\rangle=0$ para cada $j$, luego $x-y\in M^\perp$ y, por la unicidad del [Corolario 10.11](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-ortogonal), $y=P_Mx$. La norma sale de Pitágoras: $\|x\|^2=\|y\|^2+\|x-y\|^2$ y $\|y\|^2=\sum|\langle x,e_k\rangle|^2$. $\blacksquare$

∎

Lo que sigue es el procedimiento clásico para fabricar una familia ortonormal, ahora para sucesiones infinitas.

**Teorema 10.17** (Gram-Schmidt numerable). Si $(x_n)_{n\ge1}$ es una sucesión linealmente independiente en un espacio con producto interno, existe una sucesión ortonormal $(e_n)$ con $\operatorname{gen}(e_1,\dots,e_n)=\operatorname{gen}(x_1,\dots,x_n)$ para todo $n$.

**Demostración · [Teorema 10.17](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-gs).** Por inducción sobre $n$. Con $n=1$, $e_1=x_1/\|x_1\|$ ($x_1\ne0$ por la independencia). Supón construidos $e_1,\dots,e_{n-1}$ ortonormales con el mismo generado $M_{n-1}$ que $x_1,\dots,x_{n-1}$. Sea $v_n=x_n-\sum_{k<n}\langle x_n,e_k\rangle e_k$. Es $x_n$ menos su proyección sobre $M_{n-1}$ ([Proposición 10.16](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-proy-finita)), luego $v_n\perp e_k$ para $k<n$; y $v_n\ne0$, porque si no $x_n\in M_{n-1}=\operatorname{gen}(x_1,\dots,x_{n-1})$. Se toma $e_n=v_n/\|v_n\|$. Los $e_1,\dots,e_n$ son ortonormales y $e_n\in\operatorname{gen}(x_1,\dots,x_n)$ con coeficiente de $x_n$ distinto de cero, así que los dos generados coinciden. $\blacksquare$

∎

*Diagrama: **Gram-Schmidt sobre una sucesión.** Entrada: $x_1,x_2,\dots$ independientes. Ciclo: $v_n=x_n-\sum_{k<n}\langle x_n,e_k\rangle e_k$; $e_n=v_n/\|v_n\|$; $n\to n+1$. Salida: $e_1,e_2,\dots$ ortonormales con el mismo generado en cada paso. Abajo, el ejemplo de la práctica: $1,x,x^2$ en $L^2[-1,1]$ dan $e_0=1/\sqrt2$, $e_1=\sqrt{3/2}\,x$ y $e_2=\sqrt{5/2}\,(3x^2-1)/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-diagrama-8))

**Observación 10.18** (La galería). Con $1,x,x^2,\dots$ en $L^2[-1,1]$ ($\langle f,g\rangle=\int_{-1}^1fg$), Gram-Schmidt devuelve los **polinomios de Legendre** (*Legendre polynomials*) normalizados, $e_k=\sqrt{(2k+1)/2}\,P_k$, y $P_nf=\sum_{k\le n}\langle f,e_k\rangle e_k$ es el polinomio de grado $\le n$ más cercano a $f$ en $L^2$ (la regresión por mínimos cuadrados de funciones). Para $f=\lvert x\rvert$ de la galería, el error $\|f-P_nf\|_2=\sqrt{\|f\|^2-\sum_{k\le n}|\langle f,e_k\rangle|^2}$ vale $0{,}408248$ con $n=0$, $0{,}102062$ con $n=2$, $0{,}051031$ con $4$, $0{,}022326$ con $8$ y $0{,}008908$ con $16$.

Con $n=0$, el único término es $\langle\lvert x\rvert,1/\sqrt2\rangle=1/\sqrt2$, de cuadrado $\tfrac12$, y $\|\lvert x\rvert\|^2=\tfrac23$: el error es $\sqrt{\tfrac23-\tfrac12}=1/\sqrt6=0{,}408248$. Con $n=2$ se suma $|\langle\lvert x\rvert,e_2\rangle|^2=\tfrac5{32}$ y el error baja a $\sqrt{\tfrac16-\tfrac5{32}}=0{,}102062$.

> **Laboratorio interactivo: Proyección en L²: elige una función y un subespacio de polinomios de grado n, y mira la mejor aproximación y el error ortogonal**
>
> Elige $f$ en $L^2[-1,1]$ y el grado $n$ (de $0$ a $16$). La curva azul es $P_nf$, la mejor aproximación por polinomios de grado $\le n$ en la norma $L^2$; la zona naranja entre las dos curvas es el error $f-P_nf$. La gráfica de abajo, en escala logarítmica, es $\|f-P_nf\|_2$ contra $n$. La lectura comprueba la ortogonalidad: el error es perpendicular a $1,x,\dots,x^n$.
>
> El deslizador va del grado 0 (solo constantes) al 16. La proyección es Pₙf = Σ ⟨f, eₖ⟩ eₖ con los eₖ de Legendre normalizados.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-lab-3

### Práctica (en la terminal): Gram-Schmidt sobre los monomios y los polinomios de Legendre

Vas a ortonormalizar $1,x,x^2,\dots,x^8$ en $L^2[-1,1]$ con NumPy y a comparar el resultado con los polinomios de Legendre normalizados de `numpy.polynomial.legendre`. Trabaja en la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `legendre_gs.py` y ejecútalo con `python legendre_gs.py`.

```
"""Gram-Schmidt en L²[-1, 1] sobre 1, x, x², …: sale exactamente la base de Legendre normalizada.

Uso: python legendre_gs.py
"""
import numpy as np
import matplotlib.pyplot as plt
from numpy.polynomial import Polynomial, legendre

N = 8                                         # se ortonormalizan 1, x, …, x^8

def producto(p, q):
    """<p, q> = integral de p·q en [-1, 1]; p y q son polinomios exactos."""
    F = (p * q).integ()
    return F(1.0) - F(-1.0)

base = []
for k in range(N + 1):
    v = Polynomial.basis(k)                   # x^k
    for e in base:
        v = v - producto(v, e) * e            # quita la componente sobre e
    base.append(v / np.sqrt(producto(v, v)))  # normaliza

print("k   max |coeficiente de Gram-Schmidt - coeficiente de Legendre normalizado|")
for k, e in enumerate(base):
    leg = np.sqrt((2 * k + 1) / 2) * Polynomial(legendre.leg2poly([0] * k + [1]))
    print(f"{k}   {np.max(np.abs(e.coef - leg.coef)):.2e}")

G = np.array([[producto(a, b) for b in base] for a in base])
print(f"desviación de la matriz de Gram respecto de la identidad: {np.max(np.abs(G - np.eye(N + 1))):.2e}")
print("e_2 =", np.round(base[2].coef, 6), " (esperado: sqrt(5/2)*(3x^2-1)/2 =", np.round(np.sqrt(2.5) * np.array([-0.5, 0, 1.5]), 6), ")")

x = np.linspace(-1, 1, 400)
for k in range(5):
    plt.plot(x, base[k](x), label=f"e_{k}")
plt.title("Gram-Schmidt sobre 1, x, x², … en L²[-1, 1]")
plt.legend()
plt.savefig("legendre_gs.png")
plt.show()
```

2. Cambia `N` a `12` y vuelve a correrlo. En esta máquina, con `N = 8`, la salida fue:

```
k   max |coeficiente de Gram-Schmidt - coeficiente de Legendre normalizado|
0   1.11e-16
1   0.00e+00
2   2.22e-16
3   4.44e-16
4   2.31e-14
5   5.68e-14
6   2.70e-13
7   4.42e-11
8   6.07e-10
desviación de la matriz de Gram respecto de la identidad: 6.58e-12
e_2 = [-0.790569  0.        2.371708]  (esperado: sqrt(5/2)*(3x^2-1)/2 = [-0.790569  0.        2.371708] )
```

**Qué observar:** Gram-Schmidt sobre los monomios reproduce los polinomios de Legendre normalizados: $e_2=\sqrt{5/2}\,(3x^2-1)/2$ da $-0{,}790569+2{,}371708x^2$ en las dos columnas. Las diferencias son de redondeo, pero crecen con $k$ (de $10^{-16}$ a $6\cdot10^{-10}$ con $N=8$; con $N=12$ el último llega a $1{,}6\cdot10^{-5}$): los monomios son casi dependientes en $[-1,1]$ y la versión «clásica» del proceso pierde cifras. Por eso las bibliotecas usan la recurrencia de Legendre y no Gram-Schmidt.

## La desigualdad de Bessel y la identidad de Parseval

¿Cuánto de $x$ queda recogido por sus coordenadas respecto de una familia ortonormal infinita? Nunca más que todo $x$: es la **desigualdad de Bessel** (*Bessel's inequality*).

**Teorema 10.19** (desigualdad de Bessel). Si $(e_n)_{n\ge1}$ es ortonormal en $H$ y $x\in H$, entonces

$$
\sum_{n=1}^\infty|\langle x,e_n\rangle|^2\le\|x\|^2 .\tag{10.8}
$$

En particular, $\langle x,e_n\rangle\to0$.

**Demostración · [Teorema 10.19](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-bessel).** Por la [Proposición 10.16](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-proy-finita), para cada $N$, $0\le\|x-P_Nx\|^2=\|x\|^2-\sum_{n\le N}|\langle x,e_n\rangle|^2$, con $P_Nx=\sum_{n\le N}\langle x,e_n\rangle e_n$. Las sumas parciales de una serie de términos no negativos están acotadas por $\|x\|^2$, así que la serie converge y cumple [(10.8)](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#eq:af10-bessel); el término general de una serie convergente tiende a $0$. $\blacksquare$

∎

La segunda parte es el lema de Riemann-Lebesgue en $L^2$, que el [cap. 9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html) prueba con otro método: $\int f(x)\operatorname{sen}(nx)\,dx\to0$. Falta la pregunta inversa: dados los números $c_n$, ¿hay un vector con esas coordenadas?

**Lema 10.20** (la serie de una sucesión de ℓ²). Si $(e_n)$ es ortonormal en $H$ y $(c_n)\in\ell^2$, la serie $\sum c_ne_n$ converge en $H$, su suma $s$ cumple $\langle s,e_n\rangle=c_n$ y $\|s\|^2=\sum|c_n|^2$. Recíprocamente, si $\sum c_ne_n$ converge, entonces $(c_n)\in\ell^2$.

**Demostración · [Lema 10.20](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-riesz-fischer).** Sea $S_N=\sum_{n\le N}c_ne_n$. Para $N<M$, por Pitágoras, $\|S_M-S_N\|^2=\sum_{N<n\le M}|c_n|^2$, que tiende a $0$ porque $\sum|c_n|^2<\infty$: la sucesión $(S_N)$ es de Cauchy y converge a un $s$ por la completitud. Por la continuidad del producto, $\langle s,e_n\rangle=\lim_N\langle S_N,e_n\rangle=c_n$ y $\|s\|^2=\lim\|S_N\|^2=\sum|c_n|^2$. Para el recíproco, $\sum_{n\le N}|c_n|^2=\|S_N\|^2$ está acotado porque $S_N$ converge. $\blacksquare$

∎

Por Bessel, un vector $x$ siempre determina la suma $s=\sum\langle x,e_n\rangle e_n$. La pregunta es si $s=x$, y la respuesta se lee en las normas.

**Teorema 10.21** (identidad de Parseval). Sea $(e_n)$ ortonormal en $H$ y $x\in H$. Son equivalentes: (i) $x=\sum\langle x,e_n\rangle e_n$ en norma; (ii) $\|x\|^2=\sum|\langle x,e_n\rangle|^2$ (**identidad de Parseval**, *Parseval's identity*).

**Demostración · [Teorema 10.21](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-parseval).** Por la [Proposición 10.16](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-proy-finita), $\|x-P_Nx\|^2=\|x\|^2-\sum_{n\le N}|\langle x,e_n\rangle|^2$. La serie converge a $x$ si y solo si el lado izquierdo tiende a $0$, y eso ocurre si y solo si la suma completa vale $\|x\|^2$. $\blacksquare$

∎

Es el teorema de Pitágoras con infinitas coordenadas: el cuadrado de la longitud es la suma de los cuadrados de las coordenadas, siempre que la familia no deje direcciones sin cubrir.

**Observación 10.22** (La galería). La función $f(x)=x$ de $L^2[-\pi,\pi]$ entra aquí como ejemplo de Parseval. Con el sistema $\operatorname{sen}(nx)/\sqrt\pi$, $\cos(nx)/\sqrt\pi$ y $1/\sqrt{2\pi}$, sus coordenadas con coseno y con constante son $0$ (es impar) y, con seno, $\int_{-\pi}^{\pi}x\operatorname{sen}(nx)\,dx=2\pi(-1)^{n+1}/n$; es decir $b_n=2(-1)^{n+1}/n$ si se escribe $f=\sum b_n\operatorname{sen}(nx)$, y cada coordenada aporta $\pi b_n^2=4\pi/n^2$ a la suma de cuadrados. La norma es $\|f\|^2=\int_{-\pi}^\pi x^2=2\pi^3/3=20{,}670851$. Con $N=1,5,10,100$ términos, la suma $\pi\sum_{n\le N}b_n^2$ acumula el $60{,}79\,\%$, el $88{,}98\,\%$, el $94{,}21\,\%$ y el $99{,}40\,\%$ de esa norma.

> **Laboratorio interactivo: Parseval: mira la suma de los cuadrados de los coeficientes de Fourier acercarse a la norma de la función, término a término**
>
> Elige una función de $L^2[-\pi,\pi]$ y el número $N$ de términos (el deslizador va de $1$ a $200$ en escala logarítmica). La gráfica de arriba es $f$ con su suma parcial de Fourier y el error sombreado; la de abajo es la energía acumulada, $\pi a_0^2/2+\pi\sum_{n\le N}(a_n^2+b_n^2)$ dividida entre $\|f\|^2$. Lo que falta para $100\,\%$ es el cuadrado de la norma del error.
>
> El deslizador es logarítmico: N va de 1 a 200. La segunda gráfica es la suma de los cuadrados de los coeficientes (con su peso) dividida entre ‖f‖².
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-lab-4

Bessel solo dice «a lo más»: que la suma llegue a $\|f\|^2$ depende de que el sistema trigonométrico no deje direcciones sin cubrir, y eso se demuestra en la sección 8. Un caso ya conocido sí cumple la identidad.

**Ejemplo 10.23** (Parseval para Haar). El sistema de Haar del [cap. 8](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html) es ortonormal en $L^2[0,1]$ y es una base de Schauder de $L^2$, así que cada $f$ es la serie de sus coeficientes y se cumple la identidad (i) del teorema. Para $h=\mathbb 1_{[1/3,1]}$: $\langle h,1\rangle^2+\sum_jc_j^2=\tfrac49+\tfrac19\sum_{j\ge0}2^{-j}=\tfrac49+\tfrac29=\tfrac23=\|h\|^2$, con $c_j=-2^{-j/2}/3$.

## Bases hilbertianas: todo Hilbert separable es ℓ²

**Definición 10.24** (base hilbertiana). Una sucesión ortonormal $(e_n)$ en $H$ es una **base hilbertiana** o **base ortonormal** (*Hilbert basis*, *orthonormal basis*) si cumple cualquiera de las condiciones equivalentes del teorema siguiente.

**Teorema 10.25** (caracterización de las bases hilbertianas). Para una sucesión ortonormal $(e_n)$ en un espacio de Hilbert $H$ son equivalentes: (a) si $\langle x,e_n\rangle=0$ para todo $n$, entonces $x=0$; (b) $\operatorname{gen}\{e_n\}$ es denso en $H$; (c) $x=\sum\langle x,e_n\rangle e_n$ para todo $x\in H$; (d) $\|x\|^2=\sum|\langle x,e_n\rangle|^2$ para todo $x\in H$. Entonces también $\langle x,y\rangle=\sum\langle x,e_n\rangle\overline{\langle y,e_n\rangle}$.

La idea es un ciclo de implicaciones: (a) ⇒ (b) ⇒ (c) ⇒ (d) ⇒ (a).

**Demostración · [Teorema 10.25](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-caracterizacion).** (a) ⇒ (b): sea $M$ la clausura de $\operatorname{gen}\{e_n\}$. Si $M\ne H$, existe $x\notin M$ y $x-P_Mx\ne0$ está en $M^\perp$, así que es ortogonal a todos los $e_n$, contra (a). (b) ⇒ (c): sea $x\in H$ y $\varepsilon>0$; existe una combinación $u=\sum_{n\le N_0}c_ne_n$ con $\|x-u\|<\varepsilon$. Para $N\ge N_0$, $P_Nx$ es la mejor aproximación de $x$ en $\operatorname{gen}(e_1,\dots,e_N)\ni u$ ([Proposición 10.16](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-proy-finita)), así que $\|x-P_Nx\|\le\|x-u\|<\varepsilon$. (c) ⇒ (d) es la [Teorema 10.21](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-parseval). (d) ⇒ (a): si $\langle x,e_n\rangle=0$ para todo $n$, $\|x\|^2=0$. La última identidad es la continuidad del producto aplicada a $P_Nx\to x$ y $P_Ny\to y$, con $\langle P_Nx,P_Ny\rangle=\sum_{n\le N}\langle x,e_n\rangle\overline{\langle y,e_n\rangle}$. $\blacksquare$

∎

*Diagrama: **Las cuatro condiciones y el isomorfismo con $\ell^2$.** Cuatro cajas en ciclo, (a) a (d), con flechas que van de (a) a (b) a (c) a (d) y vuelven a (a), cada una con la razón de la implicación. Abajo, la aplicación $U:H\to\ell^2$, $Ux=(\langle x,e_n\rangle)_n$, con su inversa $U^{-1}c=\sum c_ne_n$, lineal, biyectiva y que conserva la norma y el producto interno.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-diagrama-9))

Hay espacios de Hilbert con bases hilbertianas de cualquier tamaño, pero basta con los **separables** (*separable*: con un denso numerable).

**Teorema 10.26** (todo Hilbert separable es ℓ²). Un espacio de Hilbert separable de dimensión infinita tiene una base hilbertiana numerable $(e_n)$, y $U:H\to\ell^2$, $Ux=(\langle x,e_n\rangle)_n$, es una biyección lineal con $\|Ux\|_2=\|x\|$ y $\langle Ux,Uy\rangle=\langle x,y\rangle$. En particular, todos son isométricamente isomorfos a $\ell^2$.

**Demostración · [Teorema 10.26](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-separable-l2).** Sea $(d_k)$ densa en $H$. Se descartan los $d_k$ que son combinación lineal de los anteriores: queda una sucesión linealmente independiente $(x_n)$ con el mismo generado, que es denso. Por el [Teorema 10.17](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-gs) se obtiene una sucesión ortonormal $(e_n)$ con $\operatorname{gen}\{e_n\}=\operatorname{gen}\{x_n\}$ denso: es una base hilbertiana por la condición (b). Por Bessel, $Ux\in\ell^2$; $U$ es lineal; por la condición (d), $\|Ux\|_2=\|x\|$ (y de ahí es inyectiva); por el [Lema 10.20](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-riesz-fischer), todo $c\in\ell^2$ es $Ux$ para $x=\sum c_ne_n$, así que es sobreyectiva. Que conserve el producto interno es la última identidad del [Teorema 10.25](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-caracterizacion). $\blacksquare$

∎

Sin separabilidad hay un resultado análogo: el lema de Zorn ([Lógica y conjuntos, cap. 12](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)) da una base ortonormal de cualquier tamaño y el espacio es $\ell^2(I)$ para un conjunto $I$; se enuncia sin demostrar. Lo que dice el caso separable: $L^2[0,1]$, $L^2[-\pi,\pi]$ y $\ell^2$ son **el mismo espacio** con coordenadas distintas, aunque uno se escriba con sucesiones y otro con funciones. Además, una base hilbertiana no es una base de Hamel (*Hamel basis*, algebraica). En $\ell^2$ las combinaciones *finitas* de la canónica son $c_{00}$, un subespacio denso pero propio, y el vector $(1/n)$ solo es una serie. Tampoco toda sucesión ortonormal es una base: $e_2,e_3,\dots$ es ortonormal en $\ell^2$ y deja fuera a $e_1$, así que falla (a).

**Observación 10.27** (La galería). La base canónica $e_n$ de $\ell^2$ es una base hilbertiana: si $\langle x,e_n\rangle=x_n=0$ para todo $n$, $x=0$. Con $x=(1/n)$ la identidad (d) dice $\sum1/n^2=\pi^2/6$, y $\|x-P_Nx\|_2^2=\pi^2/6-\sum_{n\le N}1/n^2$ es el cuadrado del error del [cap. 8](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html): $0{,}308490$ con $N=10$, $0{,}099751$ con $100$ y $0{,}031615$ con $1000$. Es la forma ortonormal de la serie de ese capítulo, ahora con constante de base $1$ y sin necesidad de Banach-Steinhaus.

## El sistema trigonométrico como base de L²: la serie de Fourier como coordenadas

En $L^2[-\pi,\pi]$ con $\langle f,g\rangle=\int_{-\pi}^\pi f\bar g$, las funciones

$$
e_n(x)=\frac{e^{inx}}{\sqrt{2\pi}},\qquad n\in\mathbb Z ,\tag{10.9}
$$

son ortonormales: $\int e^{i(n-m)x}dx=2\pi\delta_{nm}$. En forma real son $\tfrac1{\sqrt{2\pi}}$, $\tfrac{\cos nx}{\sqrt\pi}$ y $\tfrac{\operatorname{sen}nx}{\sqrt\pi}$ para $n\ge1$. Se indexa por $\mathbb Z$ en lugar de $\mathbb N$, lo que no cambia nada (se reordena como $0,1,-1,2,-2,\dots$).

**Teorema 10.28** (el sistema trigonométrico es una base hilbertiana de L²). $\{e_n\}_{n\in\mathbb Z}$ es una base hilbertiana de $L^2[-\pi,\pi]$. Para cada $f\in L^2$ la **serie de Fourier** (*Fourier series*) $f=\sum_n\hat f(n)\,e_n$, con $\hat f(n)=\langle f,e_n\rangle$, converge a $f$ en la norma de $L^2$, y se cumple Parseval, $\int|f|^2=\sum|\hat f(n)|^2$.

La idea: los polinomios trigonométricos son densos para la norma del supremo ([cap. 3](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html)), y la norma de $L^2$ es más débil, así que lo son también ahí.

**Demostración · [Teorema 10.28](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-trig-base).** Por la condición (b) del [Teorema 10.25](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-caracterizacion), hay que probar que el generado es denso en $L^2$. Sea $f\in L^2$ y $\varepsilon>0$. Las funciones continuas con soporte compacto dentro de $(-\pi,\pi)$ son densas en $L^2$ ([Teoría de la medida, cap. 8](https://aaramirez.github.io/medida/08-espacios-lp.html)): existe una $g$ así con $\|f-g\|_2<\varepsilon$. Como se anula cerca de $\pm\pi$, su extensión $2\pi$-periódica es continua. Por el teorema de los polinomios trigonométricos del [cap. 3](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html), existe un polinomio trigonométrico $T$ con $\|g-T\|_\infty<\varepsilon/\sqrt{2\pi}$, y entonces $\|g-T\|_2\le\sqrt{2\pi}\,\|g-T\|_\infty<\varepsilon$. Así $\|f-T\|_2<2\varepsilon$ con $T\in\operatorname{gen}\{e_n\}$. Los demás enunciados son las condiciones (c) y (d). $\blacksquare$

∎

*Diagrama: **La serie de Fourier de $f(x)=x$.** A la izquierda, $f$ en $[-\pi,\pi]$ con sus sumas parciales $S_1$, $S_3$ y $S_9$: se pegan a $f$ en el interior y oscilan cerca de $\pm\pi$. A la derecha, la energía acumulada como porcentaje de $\|f\|^2=2\pi^3/3$: $60{,}79\,\%$ con $N=1$, $88{,}98\,\%$ con $5$, $94{,}21\,\%$ con $10$ y $99{,}40\,\%$ con $100$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#10-diagrama-10))

Dos consecuencias. La primera es una suma famosa: la identidad de Parseval para $f(x)=x$ dice $\tfrac{2\pi^3}3=\sum_{n\ge1}\tfrac{4\pi}{n^2}$, es decir $\sum_{n\ge1}1/n^2=\pi^2/6$, el problema de Basilea. La segunda es el tamaño del error: $\|f-S_Nf\|_2^2=\tfrac{2\pi^3}3-4\pi\sum_{n\le N}1/n^2\approx4\pi/N$, de modo que $\|f-S_Nf\|_2$ vale $1{,}093570$ con $N=10$ y $0{,}353606$ con $N=100$, muy cerca de $\sqrt{4\pi/N}$ ($1{,}120998$ y $0{,}354491$).

La serie de Fourier de $f\in L^2$ converge **en norma $L^2$**, siempre. La convergencia puntual es otro asunto: el [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html) probó que hay funciones continuas cuya serie diverge en un punto (porque $L_n\to\infty$), y para $f\in L^2$ Carleson probó en 1966 que converge en casi todo punto, un teorema muy difícil que no se demuestra aquí. Con $f(x)=x$, las sumas parciales oscilan junto a $\pm\pi$ sin llegar a converger uniformemente (el fenómeno de Gibbs), y aun así el error en $L^2$ baja a $0$. Elegir la norma es elegir qué tipo de convergencia se quiere. La aplicación $f\mapsto(\hat f(n))_n$ es el isomorfismo $U$ del teorema anterior entre $L^2[-\pi,\pi]$ y $\ell^2(\mathbb Z)$: **las coordenadas de una función en la base trigonométrica son sus coeficientes de Fourier**.

> **En la práctica.** **Las bases ortonormales hacen el trabajo en cientos de sistemas.** La transformada rápida de Fourier de `numpy.fft` calcula las coordenadas de una señal muestreada en la base de exponenciales; con `norm="ortho"` es una aplicación unitaria, así que conserva la norma (Parseval), y la energía de una señal se puede medir en el tiempo o en frecuencia. Los métodos de núcleos del aprendizaje automático (las máquinas de vectores de soporte de `scikit-learn`, los procesos gaussianos) trabajan en espacios de Hilbert de funciones donde evaluar en un punto es continuo y el teorema de Riesz da la representación; los **espacios con núcleo reproductor** (*reproducing kernel Hilbert spaces*) son esos. En elementos finitos (FEniCS, deal.II), el teorema de Lax-Milgram generaliza Riesz a formas no simétricas: da la solución débil de una ecuación en derivadas parciales como un vector de un Hilbert. En la mecánica cuántica, el estado es un vector unitario de $L^2$ y las probabilidades son $|\langle\psi,e_n\rangle|^2$ respecto de una base ortonormal. `numpy.polynomial.legendre` y `leggauss` son los polinomios de la sección 5 y la cuadratura que se construye con ellos. Y el asistente de demostración Lean, en su biblioteca `mathlib`, formaliza estos espacios con `InnerProductSpace`, `HilbertBasis` y la proyección ortogonal.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Calcula la distancia en $L^2[-1,1]$ de $f(x)=x^2$ al subespacio de las funciones constantes.

**Pista.** La proyección sobre las constantes es la media de $f$; el error es $\|f-\text{media}\|_2$.

**Solución.** La constante más cercana es $c=\tfrac12\int_{-1}^1x^2=\tfrac13$ (proyección sobre $e_0=1/\sqrt2$: $\langle f,e_0\rangle e_0=\tfrac13$). El error es $\|x^2-\tfrac13\|^2=\int_{-1}^1(x^4-\tfrac23x^2+\tfrac19)dx=\tfrac25-\tfrac49+\tfrac29=\tfrac8{45}$, de modo que la distancia vale $\sqrt{8/45}=0{,}421637$.

**Ejercicio 10.2** ★☆☆. Usa Parseval con $f(x)=\operatorname{sgn}(x)$ en $[-\pi,\pi]$ (coeficientes $b_n=4/(n\pi)$ para $n$ impar, $0$ para $n$ par) para calcular $\sum_{n\ \text{impar}}1/n^2$.

**Pista.** $\|f\|^2=2\pi$ y la energía es $\pi\sum b_n^2$.

**Solución.** $2\pi=\pi\sum_{n\text{ impar}}\tfrac{16}{n^2\pi^2}=\tfrac{16}\pi\sum_{n\text{ impar}}\tfrac1{n^2}$. Entonces $\sum_{n\text{ impar}}1/n^2=\tfrac{2\pi^2}{16}=\tfrac{\pi^2}8=1{,}233701$. (Concuerda con $\pi^2/6\cdot(1-\tfrac14)=\pi^2/8$.)

**Ejercicio 10.3** ★☆☆. Demuestra que la norma del supremo de $C[0,1]$ no viene de un producto interno.

**Pista.** Toma $f=1$ y $g(x)=x$ y mira la ley del paralelogramo.

**Solución.** $\|f+g\|_\infty=2$, $\|f-g\|_\infty=1$, $\|f\|_\infty=\|g\|_\infty=1$. El lado izquierdo vale $4+1=5$ y el derecho $2+2=4$. Por el [Proposición 10.7](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-paralelogramo), no hay producto interno.

**Ejercicio 10.4** ★★☆. En un espacio con producto interno, demuestra que $\|x+y\|=\|x\|+\|y\|$ si y solo si uno de los dos es un múltiplo no negativo del otro.

**Pista.** Eleva al cuadrado: la igualdad equivale a $\operatorname{Re}\langle x,y\rangle=\|x\|\|y\|$. Usa el caso de igualdad de Cauchy-Schwarz.

**Solución.** $\|x+y\|^2=\|x\|^2+2\operatorname{Re}\langle x,y\rangle+\|y\|^2$ y $(\|x\|+\|y\|)^2$ difieren en $2\big(\|x\|\|y\|-\operatorname{Re}\langle x,y\rangle\big)$. Como $\operatorname{Re}\langle x,y\rangle\le|\langle x,y\rangle|\le\|x\|\|y\|$, la igualdad pide $|\langle x,y\rangle|=\|x\|\|y\|$ (luego $x=ty$ si $y\ne0$) y que $\langle x,y\rangle$ sea real y no negativo: $t=\langle x,y\rangle/\|y\|^2\ge0$. Recíprocamente, si $x=ty$ con $t\ge0$, ambos lados valen $(1+t)\|y\|$.

**Ejercicio 10.5** ★★☆. Demuestra la **convexidad uniforme** (*uniform convexity*) de un Hilbert: si $\|x\|,\|y\|\le1$ y $\|x-y\|\ge\varepsilon$, entonces $\big\|\tfrac{x+y}2\big\|\le\sqrt{1-\varepsilon^2/4}$.

**Pista.** Ley del paralelogramo.

**Solución.** $\|x+y\|^2=2\|x\|^2+2\|y\|^2-\|x-y\|^2\le4-\varepsilon^2$, y se divide entre $4$. Así el punto medio de dos puntos de la bola a distancia $\varepsilon$ está estrictamente dentro de ella. $\ell^1$ no lo cumple: $e_1$ y $e_2$ están a distancia $2$ y su punto medio tiene norma $1$. Tampoco $\ell^\infty$: $x=(1,0)$ e $y=(1,1)$ están a distancia $1$ y su punto medio $(1,\tfrac12)$ tiene norma $1$.

**Ejercicio 10.6** ★★☆. Sea $B$ la bola cerrada unidad de $H$. Demuestra que la proyección sobre $B$ es $x\mapsto x$ si $\|x\|\le1$ y $x\mapsto x/\|x\|$ si $\|x\|>1$.

**Pista.** Verifica la condición [(10.5)](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#eq:af10-obtuso) con $y=x/\|x\|$.

**Solución.** Si $\|x\|\le1$, $x\in B$ y es el más cercano. Si $\|x\|>1$, sea $y=x/\|x\|\in B$; entonces $x-y=(\|x\|-1)y$ y, para $z\in B$, $\operatorname{Re}\langle x-y,z-y\rangle=(\|x\|-1)\big(\operatorname{Re}\langle y,z\rangle-1\big)\le0$ porque $\operatorname{Re}\langle y,z\rangle\le\|y\|\|z\|\le1$. Por el [Teorema 10.10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-proyeccion) $y$ es el único más cercano.

**Ejercicio 10.7** ★★☆. Demuestra que para $f\in L^2[-\pi,\pi]$, $\int_{-\pi}^\pi f(x)\operatorname{sen}(nx)\,dx\to0$ cuando $n\to\infty$ (lema de Riemann-Lebesgue en $L^2$).

**Pista.** Es el coeficiente de $f$ respecto de una familia ortonormal.

**Solución.** $\operatorname{sen}(nx)/\sqrt\pi$ es ortonormal en $L^2[-\pi,\pi]$, y por la desigualdad de Bessel $\sum_n|\langle f,\operatorname{sen}(nx)/\sqrt\pi\rangle|^2\le\|f\|^2<\infty$. El término general de una serie convergente tiende a $0$, y $\int f\operatorname{sen}(nx)=\sqrt\pi\,\langle f,\operatorname{sen}(nx)/\sqrt\pi\rangle$.

**Ejercicio 10.8** ★★☆. Calcula el vector de Riesz y la norma del funcional $f(h)=\int_0^1\sqrt t\,h(t)\,dt$ en $L^2[0,1]$.

**Pista.** El representante es $y(t)=\sqrt t$; la norma es $\|y\|_2$.

**Solución.** $f(h)=\langle h,y\rangle$ con $y(t)=\sqrt t$ (real, no hace falta conjugar). Por el [Teorema 10.13](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-riesz), $\|f\|=\|y\|_2=\big(\int_0^1t\,dt\big)^{1/2}=1/\sqrt2=0{,}707107$, y se alcanza en $h=y$: $f(y)=\int t=\tfrac12=\|y\|^2$.

**Ejercicio 10.9** ★★★. Demuestra que para cualquier subespacio $M$ de un Hilbert $H$ (no necesariamente cerrado), $(M^\perp)^\perp=\overline M$.

**Pista.** $M^\perp=\overline M^{\perp}$ por continuidad del producto, y $\overline M$ es cerrado.

**Solución.** Si $x\perp m$ para todo $m\in M$, por continuidad del producto $x\perp m'$ para todo $m'$ en la clausura, así que $M^\perp=(\overline M)^\perp$. Entonces $(M^\perp)^\perp=((\overline M)^\perp)^\perp=\overline M$, por el [Corolario 10.11](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html#af10-ortogonal) aplicado al subespacio cerrado $\overline M$.

**Ejercicio 10.10** ★★★. Usa la identidad de Parseval para $f(x)=x^2$ en $[-\pi,\pi]$ (coeficientes $a_0=2\pi^2/3$, $a_n=4(-1)^n/n^2$, $b_n=0$) para calcular $\sum1/n^4$. En la forma real, $\|f\|^2=\tfrac\pi2a_0^2+\pi\sum(a_n^2+b_n^2)$.

**Pista.** $\|f\|^2=\int_{-\pi}^\pi x^4=2\pi^5/5$ y $\tfrac\pi2a_0^2=2\pi^5/9$.

**Solución.** $\pi\sum16/n^4=\tfrac{2\pi^5}5-\tfrac{2\pi^5}9=\tfrac{8\pi^5}{45}$, de donde $\sum_{n\ge1}1/n^4=\tfrac{8\pi^4}{45\cdot16}=\tfrac{\pi^4}{90}=1{,}082323$. El laboratorio 4 con $f=x^2$ muestra la energía acumulada hacia ese $\|f\|^2=122{,}4$.

## Con la IA

### Prompt para la IA: Ponme a prueba con Hilbert

```
Dame una norma en un espacio concreto (una $\ell^p$, $C[0,1]$, una norma ponderada) y yo decidiré si viene de un producto interno, con la ley del paralelogramo y un par de vectores. Corrige cada paso y, si digo que sí, pídeme el producto interno con la polarización.
```

### Prompt para la IA: Revisa mi demostración del teorema de la proyección

```
Te voy a pasar mi demostración de que existe el punto más cercano en un convexo cerrado. Revisa que use la ley del paralelogramo con el punto medio, que diga dónde entran la convexidad y la completitud y que pruebe la unicidad. Señala el primer error sin darme la demostración.
```

## La idea clave

Un espacio de Hilbert es un espacio de Banach cuya norma viene de un producto interno, lo que equivale a la ley del paralelogramo. Con ángulos se puede proyectar: la mejor aproximación de $x$ en un convexo cerrado es el punto más cercano, y en un subespacio cerrado es la proyección ortogonal, de donde sale que todo funcional continuo es $\langle\cdot,y\rangle$. Una base ortonormal reduce el espacio a coordenadas: la norma al cuadrado es la suma de los cuadrados de ellas (Parseval) y todo Hilbert separable es $\ell^2$. **En un espacio de Hilbert la mejor aproximación es la proyección ortogonal, y las coordenadas de un vector son sus productos con una base ortonormal.**

## Pruébate

### Pruébate

- **¿Qué dice la ley del paralelogramo y para qué sirve?**
  Respuesta: Que $\|x+y\|^2+\|x-y\|^2=2\|x\|^2+2\|y\|^2$; una norma viene de un producto interno si y solo si la cumple, y sirve para descartar espacios como $\ell^p$ con $p\ne2$.
- **¿Dónde se usan la convexidad y la completitud en el teorema de la proyección?**
  Respuesta: La convexidad, en que el punto medio de dos puntos de $C$ sigue en $C$ (da la cota $\ge d$); la completitud, en que la sucesión de Cauchy tiene límite.
- **¿Qué dice el teorema de Riesz-Fréchet?**
  Respuesta: Que todo funcional continuo en un Hilbert es $x\mapsto\langle x,y\rangle$ para un único $y$, con $\|f\|=\|y\|$.
- **¿Qué afirma la desigualdad de Bessel y qué la hace una igualdad?**
  Respuesta: Que $\sum|\langle x,e_n\rangle|^2\le\|x\|^2$; es igualdad para todo $x$ exactamente cuando la familia es una base hilbertiana.
- **¿Por qué todo Hilbert separable de dimensión infinita es isométrico a $\ell^2$?**
  Respuesta: Se ortonormaliza una sucesión densa (Gram-Schmidt) y $x\mapsto(\langle x,e_n\rangle)$ es una biyección que conserva la norma por Parseval.
- **¿En qué sentido converge la serie de Fourier de una $f\in L^2$?**
  Respuesta: En la norma de $L^2$, siempre; la convergencia puntual o uniforme necesita más hipótesis.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se construye un espacio con núcleo reproductor a partir de un núcleo (Moore-Aronszajn)?
   Pista: busca «Moore-Aronszajn theorem reproducing kernel».
2. ¿Qué es el fenómeno de Gibbs y por qué las sumas de Fourier de un salto sobrepasan en alrededor de un 9 % la altura del salto?
   Pista: busca «Gibbs phenomenon Fourier series overshoot».
3. ¿Por qué la demostración de Carleson es tan difícil y qué extendió Hunt a $L^p$?
   Pista: busca «Carleson Hunt theorem almost everywhere convergence L^p».
4. ¿Qué es la transformada de Fourier en $L^2(\mathbb R)$ y qué dice el teorema de Plancherel?
   Pista: busca «Plancherel theorem Fourier transform unitary».
5. ¿Qué son los polinomios ortogonales con peso (Chebyshev, Hermite, Laguerre) y en qué espacio $L^2$ ponderado son bases?
   Pista: busca «orthogonal polynomials weight function Hermite Chebyshev Laguerre».
6. ¿Qué son los espacios de Sobolev (*Sobolev spaces*) $H^1$ y cómo se deduce la formulación débil de una ecuación?
   Pista: busca «weak formulation Sobolev H1 Poisson equation».

## Para saber más

### Para saber más

- [Hilbert space](https://en.wikipedia.org/wiki/Hilbert_space) · definición, ejemplos y las bases ortonormales, en inglés
- [Hilbert projection theorem](https://en.wikipedia.org/wiki/Hilbert_projection_theorem) · el teorema de la proyección sobre un convexo cerrado, en inglés
- [Riesz representation theorem](https://en.wikipedia.org/wiki/Riesz_representation_theorem) · el teorema de representación en espacios de Hilbert y sus variantes, en inglés
- [Parseval's identity](https://en.wikipedia.org/wiki/Parseval%27s_identity) · la identidad de Parseval y la desigualdad de Bessel, en inglés
- [Gram–Schmidt process](https://en.wikipedia.org/wiki/Gram%E2%80%93Schmidt_process) · el proceso de ortogonalización, en inglés
- [Legendre polynomials](https://en.wikipedia.org/wiki/Legendre_polynomials) · los polinomios que salen de ortonormalizar los monomios, en inglés
- [Parallelogram law](https://en.wikipedia.org/wiki/Parallelogram_law) · la ley del paralelogramo y el teorema de Jordan-von Neumann, en inglés
- [numpy.fft](https://numpy.org/doc/stable/reference/routines.fft.html) · la transformada rápida de Fourier y su normalización ortogonal, en inglés
- [numpy.polynomial.legendre](https://numpy.org/doc/stable/reference/routines.polynomials.legendre.html) · los polinomios de Legendre en NumPy, en inglés

---

# Operadores acotados en espacios de Hilbert

*En un espacio de Hilbert cada operador tiene un compañero, el adjunto, que mira la misma relación desde el otro lado, como la traspuesta conjugada de una matriz. Con él se separan las clases que importan (hermíticos, normales, unitarios, proyecciones), se comparan tres maneras de decir que una sucesión de operadores converge (en norma, fuerte y débil) y se ve que el espectro es más que los valores propios: el desplazamiento derecho tiene un disco entero de espectro sin un solo valor propio. Los operadores compactos son los que se parecen a una matriz, y su teorema espectral dice que un compacto autoadjunto se diagonaliza en una base ortonormal, como una matriz simétrica. Se demuestra completo y se usa con el operador integral de núcleo min(x, y), cuyos valores propios salen en el papel y en la pantalla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una matriz simétrica real se diagonaliza: hay una base ortonormal de vectores propios y, en ella, la matriz solo estira cada eje. Aquí se busca en dimensión infinita. No vale para todos los operadores (el desplazamiento derecho $S$ y la multiplicación por $x$ no tienen ni un valor propio), pero sí para los **compactos autoadjuntos** (*compact self-adjoint operators*), y la demostración usa la geometría del [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html), la compacidad del [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) y, más adelante, Banach-Steinhaus del [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html).

Sea $H$ un espacio de Hilbert **complejo**, con producto interno lineal en la primera variable y conjugado-lineal en la segunda, como en el [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html). $L(H)=L(H,H)$ es el espacio de operadores acotados con la norma de operador ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)). Para los autoadjuntos todo vale también en el caso real.

## El operador adjunto y sus propiedades

> **Imagínalo así.** Piensa en una conversación entre dos personas, $x$ e $y$, con un traductor $T$ en medio. Que $Tx$ «coincida» con $y$ es una relación entre los dos. El adjunto $T^*$ es el traductor que da la misma relación cuando se la mira desde $y$: el grado de coincidencia entre $Tx$ e $y$ es el mismo que entre $x$ y $T^*y$. En una matriz compleja, $T^*$ es la traspuesta conjugada.

**Teorema 11.1** (existencia del adjunto). Para cada $T\in L(H)$ existe un único $T^*\in L(H)$, el **adjunto** (*adjoint*) de $T$, tal que

$$
\langle Tx,y\rangle=\langle x,T^*y\rangle\qquad\text{para todo }x,y\in H .\tag{11.1}
$$

Además $\|T^*\|\le\|T\|$.

**Demostración · [Teorema 11.1](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-adjunto).** Fija $y\in H$. La función $x\mapsto\langle Tx,y\rangle$ es lineal y $|\langle Tx,y\rangle|\le\|T\|\|y\|\|x\|$ por Cauchy-Schwarz, así que es una funcional acotada de norma a lo más $\|T\|\|y\|$. Por el teorema de Riesz-Fréchet del [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html) hay un único vector $z$ con $\langle Tx,y\rangle=\langle x,z\rangle$ para todo $x$, y $\|z\|\le\|T\|\|y\|$. Se define $T^*y=z$.

Es lineal: $\langle x,T^*(\alpha y+\beta y')\rangle=\langle Tx,\alpha y+\beta y'\rangle=\bar\alpha\langle Tx,y\rangle+\bar\beta\langle Tx,y'\rangle=\langle x,\alpha T^*y+\beta T^*y'\rangle$ para todo $x$. $\blacksquare$

∎

**Observación 11.2** (La galería). Las piezas de la galería viven ahora en $\ell^2$ y $L^2[0,1]$: los desplazamientos $S$ y $T$, la multiplicación $M_x$, la diagonal $D_\lambda$ con $\lambda_n=1/n$, el operador $K$ de núcleo integral (*integral kernel*) $\min(x,y)$ y el de Volterra $V$ (todos del [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)), y los proyectores $P_N(x)=(x_1,\dots,x_N,0,\dots)$ que anticipó el [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html).

El adjunto se comporta como la traspuesta conjugada, y además cierra la cuenta de dos subespacios.

**Proposición 11.3** (propiedades del adjunto). Para $S,T\in L(H)$ y $\alpha,\beta\in\mathbb C$:

- (a) $(\alpha S+\beta T)^*=\bar\alpha S^*+\bar\beta T^*$ y $(ST)^*=T^*S^*$;
- (b) $T^{**}=T$ y $\|T^*\|=\|T\|$;
- (c) $\|T^*T\|=\|T\|^2$;
- (d) $\ker T^*=(\operatorname{im}T)^\perp$ y $\overline{\operatorname{im}T}=(\ker T^*)^\perp$;
- (e) $T$ es invertible en $L(H)$ si y solo si $T^*$ lo es, y entonces $(T^*)^{-1}=(T^{-1})^*$.

**Demostración · [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto).** (a) $\langle STx,y\rangle=\langle Tx,S^*y\rangle=\langle x,T^*S^*y\rangle$, y la linealidad conjugada sale igual que en la demostración anterior.

(b) $\langle T^*x,y\rangle=\overline{\langle y,T^*x\rangle}=\overline{\langle Ty,x\rangle}=\langle x,Ty\rangle$ dice que $(T^*)^*=T$. Entonces $\|T\|=\|T^{**}\|\le\|T^*\|\le\|T\|$.

(c) $\|T^*T\|\le\|T^*\|\|T\|=\|T\|^2$. Y $\|Tx\|^2=\langle T^*Tx,x\rangle\le\|T^*T\|\|x\|^2$, de donde $\|T\|^2\le\|T^*T\|$.

(d) $y\in\ker T^*$ si y solo si $\langle x,T^*y\rangle=\langle Tx,y\rangle=0$ para todo $x$, es decir, $y\perp\operatorname{im}T$. Al tomar ortogonales y usar $(M^\perp)^\perp=\overline M$ (que sale de $H=\overline M\oplus M^\perp$, [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html)) sale la segunda igualdad.

(e) Si $TU=UT=I$, entonces $U^*T^*=T^*U^*=I$ por (a). La recíproca sigue de $T^{**}=T$. $\blacksquare$

∎

La parte (d) es la igualdad $\operatorname{im}A=(\ker A^*)^\perp$ de la dimensión finita, con una clausura: en dimensión infinita la imagen puede no ser cerrada.

*Diagrama: **El adjunto y los dos subespacios.** A la izquierda, el cuadro de la definición: $x$ va a $Tx$ por $T$, $y$ va a $T^*y$ por $T^*$, y el mismo número $\langle Tx,y\rangle=\langle x,T^*y\rangle$ une los dos pares. A la derecha, el espacio $H$ descompuesto dos veces: arriba, $H=\overline{\operatorname{im}T}\oplus\ker T^*$; abajo, $H=\overline{\operatorname{im}T^*}\oplus\ker T$, con las flechas de $T$ y de $T^*$ entre las partes.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-1))

Calcular un adjunto es buscar el operador que pasa de un lado al otro del producto interno.

**Proposición 11.4** (adjuntos de la galería). En $\ell^2$: $S^*=T$ y $T^*=S$, $D_\lambda^*=D_{\bar\lambda}$. En $L^2[0,1]$: $M_g^*=M_{\bar g}$; si $(Kf)(x)=\int_0^1k(x,y)f(y)\,dy$ con $k\in L^2([0,1]^2)$, entonces $K^*$ tiene núcleo integral $\overline{k(y,x)}$. En particular, $K$ de núcleo integral $\min(x,y)$ cumple $K^*=K$ y $V^*g(y)=\int_y^1g(x)\,dx$.

**Demostración · [Proposición 11.4](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-adjuntos-galeria).** $\langle Sx,y\rangle=\sum_{n\ge1}x_n\overline{y_{n+1}}=\langle x,Ty\rangle$, así que $S^*=T$, y entonces $T^*=(S^*)^*=S$ por la parte (b). Para la diagonal, $\langle D_\lambda x,y\rangle=\sum\lambda_nx_n\bar y_n=\sum x_n\overline{\bar\lambda_ny_n}$. Para $M_g$, $\int gf\bar h=\int f\,\overline{\bar gh}$. Para el núcleo, por Fubini,

$$
\langle Kf,h\rangle=\iint k(x,y)f(y)\overline{h(x)}\,dy\,dx=\int f(y)\,\overline{\Big(\int\overline{k(x,y)}\,h(x)\,dx\Big)}\,dy .
$$

Con $k=\min(x,y)$, real y simétrico, $K^*=K$. El núcleo de $V$ es $\mathbb 1_{y\le x}$, y su traspuesto conjugado, $\mathbb 1_{x\le y}$, da $V^*g(y)=\int_y^1g$. $\blacksquare$

∎

Una relación que usaremos: $VV^*=K$. En efecto, $(VV^*g)(x)=\int_0^x\!\int_y^1g(t)\,dt\,dy=\int_0^1g(t)\min(x,t)\,dt$, porque para cada $t$ el conjunto de $y$ con $y\le x$ e $y\le t$ mide $\min(x,t)$.

## Operadores hermíticos, normales, unitarios y proyecciones ortogonales

El adjunto sirve para clasificar. Cada clase es una propiedad de $T$ frente a $T^*$.

**Definición 11.5** (clases de operadores). Un $T\in L(H)$ es **autoadjunto** o **hermítico** (*Hermitian*) si $T=T^*$; **normal** (*normal*) si $TT^*=T^*T$; **unitario** (*unitary*) si $T^*T=TT^*=I$; y es una **proyección ortogonal** (*orthogonal projection*) si $T=T^2=T^*$.

Todo autoadjunto y todo unitario es normal. En matrices son las hermíticas, las unitarias y las que cumplen $A^2=A=A^*$.

**Lema 11.6** (polarización). Si $S\in L(H)$ y $\langle Sx,x\rangle=0$ para todo $x$, entonces $S=0$. Esto es falso en un espacio real.

**Demostración · [Lema 11.6](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-polarizacion).** Es la identidad de polarización (*polarization identity*) del [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html). Desarrolla $0=\langle S(x+y),x+y\rangle=\langle Sx,y\rangle+\langle Sy,x\rangle$. Cambia $y$ por $iy$: $-i\langle Sx,y\rangle+i\langle Sy,x\rangle=0$. Las dos ecuaciones dan $\langle Sx,y\rangle=0$ para todo $x,y$, y con $y=Sx$ queda $Sx=0$. En $\mathbb R^2$ la rotación de $90^\circ$ cumple $\langle Sx,x\rangle=0$ y no es cero: la segunda ecuación no existe sin $i$. $\blacksquare$

∎

**Proposición 11.7** (caracterizaciones)

- (a) $T$ es autoadjunto si y solo si $\langle Tx,x\rangle\in\mathbb R$ para todo $x$.
- (b) $T$ es normal si y solo si $\|Tx\|=\|T^*x\|$ para todo $x$.
- (c) $U$ es unitario si y solo si es sobreyectivo y $\langle Ux,Uy\rangle=\langle x,y\rangle$ para todo $x,y$ (una isometría, *isometry*, que además es sobre).
- (d) $P$ es la proyección ortogonal sobre un subespacio cerrado $M$ (es decir, $Px$ es el punto de $M$ más cercano a $x$) si y solo si $P=P^2=P^*$; entonces $M=\operatorname{im}P$ y $\|P\|\le1$.

**Demostración · [Proposición 11.7](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-carac).** (a) Si $T=T^*$, $\langle Tx,x\rangle=\langle x,Tx\rangle=\overline{\langle Tx,x\rangle}$ es real. Recíprocamente, $\langle(T-T^*)x,x\rangle=\langle Tx,x\rangle-\overline{\langle Tx,x\rangle}=0$ y el [Lema 11.6](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-polarizacion) da $T=T^*$.

(b) $\|Tx\|^2-\|T^*x\|^2=\langle(T^*T-TT^*)x,x\rangle$, y $T^*T-TT^*$ se anula si y solo si esa forma es nula, por el [Lema 11.6](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-polarizacion).

(c) Si $U^*U=I$, $\langle Ux,Uy\rangle=\langle U^*Ux,y\rangle=\langle x,y\rangle$, y $UU^*=I$ da que $U$ es sobre. Al revés, la conservación del producto da $U^*U=I$; $U$ es inyectiva y sobre, y $U^*=U^*(UU^{-1})=(U^*U)U^{-1}=U^{-1}$.

(d) Si $P=P_M$, $Px\in M$ y $x-Px\perp M$ (cap. 10), luego $P^2=P$ y $\langle Px,y\rangle=\langle Px,Py\rangle=\langle x,Py\rangle$. Recíprocamente, sea $M=\operatorname{im}P=\ker(I-P)$, cerrado. Para $x$ y $z$, $\langle x-Px,Pz\rangle=\langle P(x-Px),z\rangle=\langle Px-P^2x,z\rangle=0$: $x-Px\perp M$ y $Px\in M$, que caracteriza a $P_M$. Por Pitágoras, $\|Px\|\le\|x\|$. $\blacksquare$

∎

Para un operador autoadjunto la norma se lee en el producto interno.

**Proposición 11.8** (la norma de un autoadjunto). Si $T=T^*$, entonces $\|T\|=\sup_{\|x\|=1}|\langle Tx,x\rangle|$.

**Demostración · [Proposición 11.8](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-radio-num).** Sea $m$ el supremo; $m\le\|T\|$ por Cauchy-Schwarz. Para $\|x\|=\|y\|=1$, la autoadjunción da $\langle T(x+y),x+y\rangle-\langle T(x-y),x-y\rangle=2\langle Tx,y\rangle+2\langle Ty,x\rangle=4\operatorname{Re}\langle Tx,y\rangle$, y

$$
4\operatorname{Re}\langle Tx,y\rangle\le m\big(\|x+y\|^2+\|x-y\|^2\big)=4m
$$

por la ley del paralelogramo. Si $Tx\neq0$, toma $y=Tx/\|Tx\|$: queda $\|Tx\|\le m$. $\blacksquare$

∎

**Ejemplo 11.9** (la galería por clases). $P_N$ es una proyección ortogonal (sobre $\operatorname{span}(e_1,\dots,e_N)$). $D_\lambda$ es autoadjunto si los $\lambda_n$ son reales (caso $\lambda_n=1/n$) y normal siempre. $M_g$ es normal, y autoadjunto solo si $g$ es real; con $g(x)=x$ es autoadjunto. $K$ es autoadjunto, de núcleo simétrico real. En cambio $S$ **no es normal**: $S^*S=I$ pero $SS^*(x)=(0,x_2,x_3,\dots)=x-\langle x,e_1\rangle e_1$, la proyección sobre $\{e_1\}^\perp$, luego $SS^*\ne S^*S$. Es una isometría que no es sobre, y por (c) no es unitaria. El operador de Volterra tampoco es normal: $VV^*=K$ tiene núcleo $\min(x,y)$, y $V^*V$ tiene núcleo $1-\max(x,y)$ (la misma cuenta). Un unitario típico es la transformada de Fourier $L^2[-\pi,\pi]\to\ell^2$ del [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html), unitaria por Parseval.

*Diagrama: **Mapa de las clases de operadores en $L(H)$.** Una región grande, los normales ($TT^*=T^*T$), con dentro los autoadjuntos ($T=T^*$), los unitarios ($T^*T=TT^*=I$) y, dentro de los autoadjuntos, las proyecciones ortogonales ($T=T^2=T^*$). Fuera de los normales, dos puntos de la galería: $S$ (isométrico, no normal) y $V$ (no normal). Cada región lleva un ejemplo: $D_\lambda$ con $\lambda_n=1/n$, $M_x$, $P_N$ y la transformada de Fourier.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-2))

*Diagrama: **La galería por clases.** Una tabla de siete filas, $S$, $T$, $M_x$, $D_\lambda$, $K$, $V$ y $P_N$. Cada fila trae el espacio, el adjunto y la clase (autoadjunto, normal, isométrico, proyección o ninguna).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-3))

Todo operador se parte en dos autoadjuntos, como un complejo en parte real e imaginaria: $T=A+iB$ con $A=\tfrac12(T+T^*)$ y $B=\tfrac1{2i}(T-T^*)$; es normal si y solo si $A$ y $B$ conmutan (ejercicio 4).

## El espacio L(H) y las topologías uniforme, fuerte y débil, comparadas

Una sucesión de números converge de una sola manera. Una sucesión de operadores $T_n$ puede acercarse a $T$ de tres maneras, de la más exigente a la más débil.

**Definición 11.10** (tres convergencias en L(H)). Sean $T_n,T\in L(H)$. Se dice que $T_n\to T$:

- **uniformemente** o **en norma** (*in norm*), si $\|T_n-T\|\to0$;
- **fuertemente** (*strongly*), $T_n\xrightarrow{s}T$, si $T_nx\to Tx$ en norma para cada $x\in H$;
- **débilmente** (*weakly*), $T_n\xrightarrow{w}T$, si $\langle T_nx,y\rangle\to\langle Tx,y\rangle$ para cada $x,y\in H$.

Se cumple una cadena de implicaciones.

**Proposición 11.11** (la escalera de convergencias). Si $T_n\to T$ uniformemente, entonces $T_n\xrightarrow{s}T$, y si $T_n\xrightarrow{s}T$, entonces $T_n\xrightarrow{w}T$.

**Demostración · [Proposición 11.11](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-escalera).** $\|T_nx-Tx\|\le\|T_n-T\|\|x\|$, y $|\langle(T_n-T)x,y\rangle|\le\|(T_n-T)x\|\|y\|$. $\blacksquare$

∎

Las flechas no se invierten, y los contraejemplos están en la galería. Antes de leerlos, míralos: elige una de las tres familias y un vector de $\ell^2$, y compara qué errores bajan.

> **Laboratorio interactivo: Tres maneras de converger: elige Pₙ, Tⁿ o Sⁿ y un vector, sube N y mira cuál de los tres errores (en norma de operador, fuerte, débil) baja a 0**
>
> Elige una familia de operadores en $\ell^2$ y un vector $x$; $N$ va de $1$ a $1000$ en escala logarítmica. La gráfica en escala logarítmica tiene tres curvas: el error en norma de operador $\|A_N-A\|$ (naranja), el error fuerte $\|(A_N-A)x\|$ (azul) y el error débil $|\langle(A_N-A)x,x\rangle|$ (verde). Las barras muestran el vector $x$ y la imagen $A_Nx$. Cambia de familia y observa qué curva baja y cuál no.
>
> A es el límite: I para Pₙ y 0 para Tⁿ y Sⁿ. El deslizador es logarítmico: N va de 1 a 1000. Las barras muestran solo las 40 primeras coordenadas.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-lab-1

**Ejemplo 11.12** (tres contraejemplos). (a) **$P_N\to I$ fuertemente, no en norma.** Para $x\in\ell^2$, $\|x-P_Nx\|_2^2=\sum_{n>N}|x_n|^2\to0$, la cola de una serie convergente. Pero $(I-P_N)e_{N+1}=e_{N+1}$ y $\|I-P_N\|=1$ para todo $N$. Con $x=(1/n)$, los errores $0{,}308490$, $0{,}099751$ y $0{,}031615$ para $N=10,100,1000$ (los del [cap. 8](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html)) bajan para cada $x$, pero no de manera uniforme: para $e_{N+1}$ el error vale $1$. Lo anticipó el [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html).

(b) **$T^N\to0$ fuertemente, no en norma.** $\|T^Nx\|^2=\sum_{n>N}|x_n|^2$, igual que en (a), pero $T^Ne_{N+1}=e_1$ y $\|T^N\|=1$.

(c) **$S^N\to0$ débilmente, no fuertemente.** $\|S^Nx\|=\|x\|$ para todo $N$: el desplazamiento es una isometría y no encoge nada. Pero $\langle S^Nx,y\rangle=\langle x,T^Ny\rangle$ y $|\langle x,T^Ny\rangle|\le\|x\|\|T^Ny\|\to0$ por (b). Con $x=y=(1/n)$ se calcula $\langle S^Nx,x\rangle=\sum_k\frac1{k(k+N)}=\frac{H_N}N$, donde $H_N=\sum_{k\le N}1/k$ es el número armónico: $0{,}292897$, $0{,}051874$ y $0{,}007485$ para $N=10,100,1000$, mientras $\|S^Nx\|=\pi/\sqrt6=1{,}282550$ no se mueve.

*Diagrama: **La escalera de las tres convergencias.** Tres escalones de arriba abajo: en norma, fuerte y débil, con flechas $\Rightarrow$ entre ellos. Al lado de cada flecha, el contraejemplo de la galería que impide invertirla: $P_N\xrightarrow{s}I$ sin converger en norma (y $T^N$), y $S^N\xrightarrow{w}0$ sin ser fuerte. A la derecha, una cuadrícula de tres operaciones (adjunto, producto, suma) y qué escalones las respetan.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-4))

Las operaciones de $L(H)$ no respetan los tres peldaños por igual.

**Proposición 11.13** (el adjunto y el producto)

- (a) La adjunción es continua para la norma y para la convergencia débil, pero **no** para la fuerte.
- (b) Si $R_n\xrightarrow{s}R$ y $Q_n\xrightarrow{s}Q$, el producto $R_nQ_n\xrightarrow{s}RQ$.
- (c) El producto no es continuo para la convergencia débil: puede ser $R_n\xrightarrow{w}0$, $Q_n\xrightarrow{s}0$ y $Q_nR_n=I$.

**Demostración · [Proposición 11.13](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-operaciones).** (a) $\|T_n^*-T^*\|=\|T_n-T\|$ por la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto). Con $\langle T_n^*x,y\rangle=\overline{\langle T_ny,x\rangle}$ la convergencia débil pasa a los adjuntos. Pero $T^N\xrightarrow{s}0$ y $(T^N)^*=S^N$ no tiende a $0$ fuertemente, por el ejemplo (c).

(b) Un límite fuerte de operadores es acotado y las normas $\|R_n\|\le M$ están acotadas ([cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html), Banach-Steinhaus). Entonces

$$
\|R_nQ_nx-RQx\|\le\|R_n(Q_n-Q)x\|+\|(R_n-R)Qx\|\le M\|Q_nx-Qx\|+\|(R_n-R)(Qx)\|\to0 .
$$

(c) Con $R_n=S^n\xrightarrow{w}0$ y $Q_n=T^n\xrightarrow{s}0$ se tiene $T^nS^n=I$, que no tiende a $0$. $\blacksquare$

∎

La moraleja: «el límite del producto es el producto de los límites» exige convergencia fuerte (con normas acotadas) o en norma, y «el adjunto del límite es el límite de los adjuntos» exige la débil o la de norma. Al demostrar algo sobre operadores hay que decir con cuál de las tres se trabaja.

## El espectro de un operador: más que los valores propios

En dimensión finita, $T-\lambda I$ falla en ser invertible exactamente cuando tiene núcleo no trivial (*kernel*, los $x$ con $Tx=0$): $\lambda$ es valor propio. En dimensión infinita hay tres maneras de fallar.

**Definición 11.14** (resolvente y espectro). Para $T\in L(H)$, el **resolvente** (*resolvent set*) $\rho(T)$ es el conjunto de $\lambda\in\mathbb C$ tales que $T-\lambda I$ es invertible en $L(H)$ (biyectivo, con inversa acotada). El **espectro** (*spectrum*) es $\sigma(T)=\mathbb C\setminus\rho(T)$. Un $\lambda$ es **valor propio** (*eigenvalue*) si $\ker(T-\lambda I)\ne\{0\}$, con **vectores propios** (*eigenvectors*) los vectores no nulos de ese núcleo; el conjunto de valores propios es $\sigma_p(T)\subseteq\sigma(T)$, el **espectro puntual** (*point spectrum*). Si $T-\lambda I$ es inyectivo, $\lambda$ está en el **espectro residual** (*residual spectrum*) si su imagen no es densa y en el **espectro continuo** (*continuous spectrum*) si su imagen es densa pero no es todo $H$.

Por la aplicación abierta ([cap. 6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html)), un acotado biyectivo ya tiene inversa acotada. Clasificar un $\lambda$ es una cadena de tres preguntas.

*Diagrama: **Cómo se clasifica un $\lambda$.** Un diagrama de flujo. «¿$T-\lambda I$ es inyectivo?»: no, entonces $\lambda$ es valor propio (espectro puntual). Sí, entonces «¿su imagen es densa?»: no, espectro residual. Sí, entonces «¿es sobre?»: no, espectro continuo (la inversa existe en un conjunto denso pero no es acotada); sí, $\lambda\in\rho(T)$. En la caja del residual, el aviso: en ese caso $\bar\lambda$ es valor propio de $T^*$, porque $\ker(T^*-\bar\lambda I)=(\operatorname{im}(T-\lambda I))^\perp\neq0$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-5))

Mueve un $\lambda$ y mira qué le pasa a los desplazamientos.

> **Laboratorio interactivo: El espectro del desplazamiento: arrastra un λ por el plano complejo y mira si S − λI es invertible, si falla por no ser inyectivo o por no ser sobre**
>
> Elige $S$ (derecho) o $T$ (izquierdo) y arrastra el punto $\lambda$ por el plano (o usa los deslizadores de la parte real e imaginaria). El panel de la derecha muestra, para $T$ con $|\lambda|<1$, las primeras coordenadas del vector propio $(1,\lambda,\lambda^2,\dots)$; con $|\lambda|=1$, un vector aproximado de $N$ términos que casi es propio (el deslizador de $N$).
>
> Arrastra el punto con el ratón o el dedo, o usa los deslizadores. Sobre la circunferencia (|λ| = 1, con tolerancia 0,01) se activa el deslizador de N.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-lab-2

Los resultados de la galería son estos.

**Teorema 11.15** (el espectro es compacto). Para todo $T\in L(H)$, $\sigma(T)$ es un subconjunto compacto de $\mathbb C$ contenido en $\{|\lambda|\le\|T\|\}$, y no es vacío. Si $|\lambda|>\|T\|$, $(T-\lambda I)^{-1}=-\sum_{n\ge0}T^n/\lambda^{n+1}$.

**Demostración · [Teorema 11.15](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectro-compacto).** Si $\|A\|<1$, la serie de Neumann (*Neumann series*) $\sum A^n$ converge en $L(H)$ (que es de Banach, [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)) y es la inversa de $I-A$, porque $(I-A)\sum_{n\le N}A^n=I-A^{N+1}\to I$. Si $|\lambda|>\|T\|$, $T-\lambda I=-\lambda(I-T/\lambda)$ es invertible, con la serie del enunciado: $\sigma(T)$ está acotado. Para ver que $\rho(T)$ es abierto, sea $T-\lambda_0I$ invertible y $|\lambda-\lambda_0|<1/\|(T-\lambda_0I)^{-1}\|$: entonces $T-\lambda I=(T-\lambda_0I)\big(I-(\lambda-\lambda_0)(T-\lambda_0I)^{-1}\big)$ es invertible. Así $\sigma(T)$ es cerrado y acotado. Que no es vacío se enuncia aquí: si lo fuera, $\lambda\mapsto\langle(T-\lambda I)^{-1}x,y\rangle$ sería una función entera acotada y que tiende a $0$ en el infinito (porque $\|(T-\lambda I)^{-1}\|\le\sum_n\|T\|^n/|\lambda|^{n+1}=1/(|\lambda|-\|T\|)\to0$ cuando $|\lambda|\to\infty$), y el teorema de Liouville, de [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html), la haría cero, lo que es imposible. $\blacksquare$

∎

**Proposición 11.16** (el espectro de los desplazamientos). En $\ell^2$: $\sigma(S)=\sigma(T)=\{|\lambda|\le1\}$, el disco cerrado. $S$ no tiene valores propios; $\sigma_p(T)=\{|\lambda|<1\}$, con vector propio $(1,\lambda,\lambda^2,\dots)$. Para $S$, el disco abierto es espectro residual y la circunferencia, espectro continuo; para $T$, el disco abierto es puntual y la circunferencia, continuo.

**Demostración · [Proposición 11.16](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectros-desplazamientos).** $\|S\|=\|T\|=1$, y por el [Teorema 11.15](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectro-compacto) el espectro está en el disco cerrado.

*Valores propios.* $Sx=\lambda x$ da $0=\lambda x_1$ y $x_n=\lambda x_{n+1}$: si $\lambda\neq0$ todo $x_n$ es $0$, y si $\lambda=0$, $x=0$ porque $S$ es isometría. $Tx=\lambda x$ da $x_{n+1}=\lambda x_n$, es decir, $x=x_1(1,\lambda,\lambda^2,\dots)$, que está en $\ell^2$ si y solo si $|\lambda|<1$, con norma$^2$ $1/(1-|\lambda|^2)$.

*El disco abierto.* Para $|\lambda|<1$, $T-\lambda I$ no es inyectivo, luego $\lambda\in\sigma(T)$. Para $S$: $S-\lambda I$ es inyectivo (no hay valores propios) y, por la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)(d), $\overline{\operatorname{im}(S-\lambda I)}=(\ker(T-\bar\lambda I))^\perp\ne H$, porque $\bar\lambda$ es valor propio de $T$: la imagen no es densa y $\lambda$ es espectro residual.

*La circunferencia.* El espectro es cerrado y contiene el disco abierto, luego la circunferencia. Si $|\lambda|=1$, no hay vector propio ($|x_n|$ sería constante), así que $\ker(S^*-\bar\lambda I)=\ker(T-\bar\lambda I)=0$ y la imagen de $S-\lambda I$ es densa por la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)(d); igual para $T$. No son sobre, porque están en el espectro. $\blacksquare$

∎

*Diagrama: **El espectro de $S$ y el de $T$ en el plano complejo.** Dos paneles con el plano $\mathbb C$ y el disco unidad. A la izquierda, $S$: disco abierto en naranja (residual, sin valores propios) y circunferencia punteada (continuo), con un punto $\lambda$ afuera que está en el resolvente. A la derecha, $T$: disco abierto en azul (valores propios, con el vector $(1,\lambda,\lambda^2,\dots)$ dibujado como barras) y circunferencia punteada (continuo).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-6))

Son adjuntos entre sí y $\sigma(T^*)=\{\bar\lambda:\lambda\in\sigma(T)\}$ (parte (e) de la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)), pero lo residual de uno es puntual del otro. La multiplicación $M_x$ enseña el tercer caso.

**Ejemplo 11.17** (la multiplicación por x: espectro continuo). Sea $M_x$ en $L^2[0,1]$ y $\lambda\in[0,1]$. $(x-\lambda)f=0$ casi en todas partes obliga a $f=0$: no hay valores propios. La imagen es densa, porque $M_x-\lambda$ es autoadjunto de núcleo $0$ ([Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)(d)). Pero no es sobre: la constante $1$ no está en la imagen, porque $1/(x-\lambda)$ no es de cuadrado integrable. Si $\lambda\notin[0,1]$, $M_{1/(x-\lambda)}$ es una inversa acotada. Así $\sigma(M_x)=[0,1]$, todo continuo, y $\sigma_p(M_x)=\varnothing$. Aquí $\|M_x\|=1$ es el máximo del espectro, y el espectro tiene infinitos puntos sin un solo vector propio.

Para un autoadjunto el espectro es real, está entre dos números que se leen en el producto interno y determina la norma.

**Teorema 11.18** (el espectro de un autoadjunto). Si $T=T^*$, sean $m=\inf_{\|x\|=1}\langle Tx,x\rangle$ y $M=\sup_{\|x\|=1}\langle Tx,x\rangle$. Entonces $\sigma(T)\subseteq[m,M]$, con $m,M\in\sigma(T)$, y $\|T\|=\max\{|m|,|M|\}$ es el radio del espectro. Los valores propios de un autoadjunto son reales, y vectores propios de valores propios distintos son ortogonales.

**Demostración · [Teorema 11.18](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-esp-autoadjunto).** *Fuera de $[m,M]$ no hay espectro.* Sea $d=\operatorname{dist}(\lambda,[m,M])>0$. Para $\|x\|=1$, $\langle Tx,x\rangle\in[m,M]$, luego $\|(T-\lambda)x\|\ge|\langle Tx,x\rangle-\lambda|\ge d$: $T-\lambda I$ es inyectivo y de imagen cerrada (acotado inferiormente). Su adjunto $T-\bar\lambda I$ cumple la misma cota y es inyectivo, así que por la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)(d) la imagen es densa y cerrada: es sobre. Así $\lambda\in\rho(T)$.

*$M$ está en el espectro.* Sea $A=M I-T$. Para todo $x$, $\langle Ax,x\rangle\ge0$ y existen $\|x_n\|=1$ con $\langle Ax_n,x_n\rangle\to0$. La forma $[x,y]=\langle Ax,y\rangle$ es hermítica no negativa, y verifica Cauchy-Schwarz, $|[x,y]|^2\le[x,x][y,y]$. Con $y=Ax$: $\|Ax\|^4=[x,Ax]^2\le[x,x]\,[Ax,Ax]=\langle Ax,x\rangle\langle A^2x,Ax\rangle\le\langle Ax,x\rangle\|A\|\|Ax\|^2$, es decir, $\|Ax\|^2\le\|A\|\langle Ax,x\rangle$. Entonces $Ax_n\to0$ y $A$ no está acotado inferiormente: no es invertible, $M\in\sigma(T)$. Igual con $m$ y $T-mI$.

*Norma y radio.* Se cumple $\|T\|=\sup|\langle Tx,x\rangle|=\max\{|m|,|M|\}$ por la [Proposición 11.8](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-radio-num). *Reales y ortogonales.* $Tx=\lambda x$ da $\lambda\|x\|^2=\langle Tx,x\rangle\in\mathbb R$; y si $Tx=\lambda x$, $Ty=\mu y$ con $\lambda\ne\mu$, $\lambda\langle x,y\rangle=\langle Tx,y\rangle=\langle x,Ty\rangle=\mu\langle x,y\rangle$. $\blacksquare$

∎

Sin autoadjunción el espectro no controla la norma: el Volterra, en la sección 6, tiene espectro $\{0\}$ y norma $2/\pi$.

## Operadores compactos

> **Imagínalo así.** Una matriz $n\times n$ manda la bola unidad a un ovoide con a lo más $n$ ejes. Un operador de rango finito hace lo mismo. Un operador **compacto** es uno que, aunque viva en dimensión infinita, se deja aproximar tanto como se quiera por esos de rango finito: casi todo su efecto ocurre en una cantidad finita de direcciones.

**Definición 11.19** (operador compacto). Un $T\in L(H)$ es **compacto** (*compact*) si la imagen $T(B_H)$ de la bola unitaria es relativamente compacta (tiene clausura compacta). Equivale a que toda sucesión acotada $(x_n)$ tenga una subsucesión con $(Tx_n)$ convergente en norma. Se escribe $\mathcal K(H)$ al conjunto de compactos.

Un operador de **rango finito** (*finite rank*), $Tx=\sum_{i\le r}\langle x,u_i\rangle v_i$, es compacto: $T(B_H)$ es un acotado de dimensión finita. Se describen por aproximación.

**Proposición 11.20** (los compactos de Hilbert)

- (a) $\mathcal K(H)$ es un subespacio cerrado de $L(H)$ para la norma.
- (b) Si $T$ es compacto y $A,B\in L(H)$, $ATB$ es compacto.
- (c) $T$ es compacto si y solo si es límite en norma de operadores de rango finito.
- (d) Si $T$ es compacto y $x_n\rightharpoonup x$ débilmente, entonces $Tx_n\to Tx$ en norma.

**Demostración · [Proposición 11.20](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-ideal).** En un espacio completo, relativamente compacto equivale a totalmente acotado (*totally bounded*): finitas bolas de radio $\varepsilon$ lo cubren para cada $\varepsilon$, y sus centros forman una **red de $\varepsilon$** (*$\varepsilon$-net*) ([Topología, cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)).

(a) La suma y el producto por un escalar de compactos son compactos, por subsucesiones sucesivas. Sea $T_n\to T$ en norma con $T_n$ compactos y $\varepsilon>0$. Elige $n$ con $\|T-T_n\|<\varepsilon/3$ y una red finita de $\varepsilon/3$ para $T_n(B_H)$. Entonces esos mismos puntos forman una red de $\varepsilon$ para $T(B_H)$: $T(B_H)$ es totalmente acotado.

(b) $ATB(B_H)\subseteq A\,T(\|B\|B_H)$, y la imagen continua de un conjunto relativamente compacto lo es.

(c) ($\Rightarrow$) Con $\varepsilon>0$, sea $y_1,\dots,y_m$ una red de $\varepsilon$ para $T(B_H)$, $Q$ la proyección ortogonal sobre $\operatorname{span}\{y_i\}$. Para $\|x\|\le1$, $\|Tx-QTx\|=\operatorname{dist}(Tx,\operatorname{span}\{y_i\})\le\min_i\|Tx-y_i\|<\varepsilon$. Luego $\|T-QT\|\le\varepsilon$ y $QT$ tiene rango finito. ($\Leftarrow$) es (a) más que el rango finito es compacto.

(d) Una sucesión débilmente convergente está acotada (Banach-Steinhaus; [cap. 9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html)), digamos por $M$. Si $Tx_n\not\to Tx$, hay $\varepsilon>0$ y una subsucesión con $\|Tx_{n_k}-Tx\|\ge\varepsilon$; por compacidad, otra subsucesión con $Tx_{n_k}\to y$ en norma. Pero también $Tx_{n_k}\rightharpoonup Tx$ (pues $\langle Tx_n,z\rangle=\langle x_n,T^*z\rangle\to\langle x,T^*z\rangle$), luego $y=Tx$ y $\|Tx_{n_k}-Tx\|\to0$: contradicción. $\blacksquare$

∎

Un laboratorio donde se apuesta. El operador diagonal $D_\lambda(x_n)=(\lambda_nx_n)$ tiene $\|D_\lambda\|=\sup|\lambda_n|$ (cap. 2). Elige una sucesión $\lambda_n$ y predice si $D_\lambda$ es compacto.

> **Laboratorio interactivo: ¿Compacto o no? Elige las entradas λₙ de un operador diagonal en ℓ², predice si es compacto y mira si la imagen de la bola unitaria se aplana en las direcciones lejanas**
>
> Elige una sucesión $(\lambda_n)$ (o la familia $\lambda_n=n^{-a}$ con $a$ del deslizador) y apuesta: «compacto» o «no compacto». Antes de apostar solo se ve la lista de las entradas. Después aparecen la imagen de la bola unitaria $D_\lambda(B)$ en el plano de las direcciones $e_1$ y $e_m$ (el deslizador de $m$ lo lleva de $2$ a $1000$) y la distancia $\sup_{\|x\|\le1}\|D_\lambda x-P_ND_\lambda x\|$ de $D_\lambda$ a los operadores de rango $N$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-lab-3

**Teorema 11.21** (los diagonales compactos). $D_\lambda$ es compacto si y solo si $\lambda_n\to0$. Entonces $\|D_\lambda-P_ND_\lambda\|=\sup_{n>N}|\lambda_n|\to0$.

**Demostración · [Teorema 11.21](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-diag-compacto).** Si $\lambda_n\to0$: $P_ND_\lambda$ tiene rango $N$ y $\|(D_\lambda-P_ND_\lambda)x\|^2=\sum_{n>N}|\lambda_n|^2|x_n|^2\le\sup_{n>N}|\lambda_n|^2\|x\|^2$, con igualdad aproximada en $e_n$. Esa cantidad tiende a $0$, y $D_\lambda$ es límite de rango finito: compacto por la [Proposición 11.20](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-ideal)(c). Recíprocamente, si $\lambda_n\not\to0$ hay $\varepsilon>0$ y una subsucesión con $|\lambda_{n_k}|\ge\varepsilon$. Los $D_\lambda e_{n_k}=\lambda_{n_k}e_{n_k}$ cumplen $\|D_\lambda e_{n_k}-D_\lambda e_{n_l}\|^2=|\lambda_{n_k}|^2+|\lambda_{n_l}|^2\ge2\varepsilon^2$: la imagen de una sucesión acotada no tiene subsucesión de Cauchy. $\blacksquare$

∎

La imagen de la bola es un elipsoide con semiejes $|\lambda_n|$. Con $\lambda_n=1/n$ (el caso fijo de la galería) los semiejes $1,\tfrac12,\tfrac13,\dots$ se achatan sin límite: eso es ser compacto. Con $\lambda_n=1$ es la bola entera, y por eso la identidad no es compacta (lema de Riesz, [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)).

*Diagrama: **La imagen de la bola, achatada o no.** Dos paneles. A la izquierda, $D_\lambda$ con $\lambda_n=1/n$: barras con los semiejes $1,\tfrac12,\tfrac13,\dots,\tfrac1{12}$, y debajo la elipse de la imagen de la bola en el plano $(e_1,e_m)$ para $m=2$, $4$ y $12$, cada vez más plana. A la derecha, $\lambda_n=1$ (la identidad) y $\lambda_n=1-1/n$: las barras no bajan, y la elipse en el plano $(e_1,e_m)$ sigue siendo un círculo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-7))

Entre los operadores que más aparecen en el análisis, los integrales son compactos.

**Proposición 11.22** (operadores integrales con núcleo de cuadrado integrable). Si $k\in L^2([0,1]^2)$, el operador $(Kf)(x)=\int_0^1k(x,y)f(y)\,dy$ es compacto en $L^2[0,1]$ y $\|K\|\le\|k\|_{L^2}$.

**Demostración · [Proposición 11.22](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-hs).** Por Cauchy-Schwarz, $|Kf(x)|^2\le\int|k(x,y)|^2\,dy\,\|f\|^2$; al integrar en $x$, $\|Kf\|^2\le\|k\|_{L^2}^2\|f\|^2$. Las funciones $\sum_ia_i\mathbb 1_{A_i}(x)\mathbb 1_{B_i}(y)$, con $A_i,B_i$ intervalos, son densas en $L^2([0,1]^2)$ ([Teoría de la medida](https://aaramirez.github.io/medida/08-espacios-lp.html)), y su operador, $f\mapsto\sum a_i\langle f,\mathbb 1_{B_i}\rangle\mathbb 1_{A_i}$, tiene rango finito. La cota aplicada a $k-k_\varepsilon$ da $\|K-K_\varepsilon\|<\varepsilon$, y $K$ es compacto por la [Proposición 11.20](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-ideal)(c). $\blacksquare$

∎

Así son compactos $K$ de núcleo $\min(x,y)$ y $V$ de núcleo $\mathbb 1_{y\le x}$, ambos acotados. En $C[0,1]$ hay otra explicación: $K$ y $V$ llevan funciones de sup a lo más $1$ a funciones lipschitzianas (derivada acotada por $\|f\|_\infty$), y el criterio de Arzelà-Ascoli del [cap. 3](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html) las manda a un conjunto relativamente compacto.

## El teorema espectral para operadores compactos autoadjuntos, demostrado

El teorema se apoya en un solo lema.

**Lema 11.23** (el primer valor propio). Si $T\neq0$ es compacto y autoadjunto, entonces $\|T\|$ o $-\|T\|$ es valor propio de $T$.

**Demostración · [Lema 11.23](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-lema-vp).** Por la [Proposición 11.8](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-radio-num) hay $\|x_n\|=1$ con $|\langle Tx_n,x_n\rangle|\to\|T\|$; los números $\langle Tx_n,x_n\rangle$ son reales, y pasando a una subsucesión, $\langle Tx_n,x_n\rangle\to\lambda$ con $|\lambda|=\|T\|$. Entonces

$$
\|Tx_n-\lambda x_n\|^2=\|Tx_n\|^2-2\lambda\langle Tx_n,x_n\rangle+\lambda^2\le2\lambda^2-2\lambda\langle Tx_n,x_n\rangle\longrightarrow0 ,
$$

porque $\|Tx_n\|\le\|T\|=|\lambda|$. Por compacidad, otra subsucesión cumple $Tx_n\to y$. Entonces $\lambda x_n=Tx_n-(Tx_n-\lambda x_n)\to y$, y como $\lambda\ne0$, $x_n\to x:=y/\lambda$, con $\|x\|=1$. Por continuidad, $Tx=\lim Tx_n=y=\lambda x$. $\blacksquare$

∎

**Teorema 11.24** (teorema espectral de los operadores compactos autoadjuntos). Sea $T$ un operador compacto autoadjunto en $H$. Existe una sucesión finita o infinita de valores propios reales no nulos $|\lambda_1|\ge|\lambda_2|\ge\cdots$, repetidos según su multiplicidad, con $\lambda_n\to0$ si es infinita, y vectores propios ortonormales $e_n$ ($Te_n=\lambda_ne_n$), tales que

$$
Tx=\sum_n\lambda_n\langle x,e_n\rangle\,e_n\qquad\text{para todo }x\in H ,\tag{11.2}
$$

con la serie convergente en la norma de operador: $\big\|T-\sum_{n\le N}\lambda_n\langle\cdot,e_n\rangle e_n\big\|=|\lambda_{N+1}|\to0$. Además $\ker T=\{e_n\}^\perp$, de modo que $H=\ker T\oplus\overline{\operatorname{span}}\{e_n\}$; los $\lambda_n$ de módulo positivo son todos los puntos de $\sigma(T)\setminus\{0\}$; cada uno tiene espacio propio de dimensión finita; y si $\dim H=\infty$, $0\in\sigma(T)$.

*Diagrama: **Cómo se demuestra el teorema espectral.** Un diagrama de flujo de cinco cajas. Paso 1: $H_0=H$; ¿$T|_{H_{n-1}}=0$? sí, se detiene y la suma es finita. Paso 2: no, entonces el lema da $\lambda_n$ con $|\lambda_n|=\|T|_{H_{n-1}}\|$ y $e_n$ unitario. Paso 3: $H_n=\{e_1,\dots,e_n\}^\perp$ es invariante (porque $T$ es autoadjunto). Vuelta al paso 1. Final: $|\lambda_n|\downarrow$, $\lambda_n\to0$ por compacidad, y $\|T y_N\|\le|\lambda_{N+1}|\|x\|$ da la serie.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-8))

**Demostración · [Teorema 11.24](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectral).** *Construcción.* Sea $H_0=H$. Si $T|_{H_{n-1}}\neq0$, esa restricción es compacta y autoadjunta en el espacio de Hilbert $H_{n-1}$, y el [Lema 11.23](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-lema-vp) da $e_n\in H_{n-1}$ unitario y $\lambda_n$ con $Te_n=\lambda_ne_n$ y $|\lambda_n|=\|T|_{H_{n-1}}\|$. Sea $H_n=\{e_1,\dots,e_n\}^\perp$. Es invariante: si $x\in H_n$, $\langle Tx,e_k\rangle=\langle x,Te_k\rangle=\lambda_k\langle x,e_k\rangle=0$. Si $T|_{H_{n-1}}=0$ el proceso se detiene. Los $e_n$ son ortonormales y $|\lambda_n|$ no crece, porque $H_n\subseteq H_{n-1}$.

*$\lambda_n\to0$.* Si la sucesión es infinita y $|\lambda_n|\ge\varepsilon$ para todo $n$, $\|Te_n-Te_m\|^2=\lambda_n^2+\lambda_m^2\ge2\varepsilon^2$: $(Te_n)$ no tiene subsucesión de Cauchy y $T$ no sería compacto. Como $|\lambda_n|$ decrece, tiende a $0$.

*La serie.* Para $x\in H$ sea $y_N=x-\sum_{n\le N}\langle x,e_n\rangle e_n$. Es ortogonal a $e_1,\dots,e_N$, es decir, está en $H_N$, y $\|y_N\|\le\|x\|$. Entonces $\|Ty_N\|\le\|T|_{H_N}\|\|y_N\|=|\lambda_{N+1}|\|y_N\|\le|\lambda_{N+1}|\|x\|$ (y $Ty_N=0$ si el proceso paró en $N$). Pero $Ty_N=Tx-\sum_{n\le N}\lambda_n\langle x,e_n\rangle e_n$. Eso es [(11.2)](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#eq:af11-espectral) y la cota de la norma.

*El núcleo.* Si $x\perp$ todos los $e_n$, la serie da $Tx=0$. Si $Tx=0$, $\langle x,e_n\rangle=\lambda_n^{-1}\langle x,Te_n\rangle=\lambda_n^{-1}\langle Tx,e_n\rangle=0$. Así $\ker T=\{e_n\}^\perp$, y $H=\ker T\oplus\overline{\operatorname{span}}\{e_n\}$ por el [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html).

*El espectro.* Si $\lambda\notin\{\lambda_n\}\cup\{0\}$, la distancia $\delta=\operatorname{dist}(\lambda,\{\lambda_n\}\cup\{0\})$ es positiva porque $\lambda_n\to0$ (ese conjunto es cerrado). Para $y\in H$ se resuelve $(T-\lambda I)x=y$ con $x=-\lambda^{-1}y_0+\sum_n\frac{\langle y,e_n\rangle}{\lambda_n-\lambda}e_n$, donde $y_0$ es la proyección de $y$ sobre $\ker T$; la serie converge porque $|\lambda_n-\lambda|\ge\delta$, y $\|x\|\le\max(1/|\lambda|,1/\delta)\|y\|$. Esa fórmula define un operador acotado $R$ con $(T-\lambda I)R=I$, y el mismo cálculo sobre $x$ da $R(T-\lambda I)=I$. Así $T-\lambda I$ es invertible y $\lambda\in\rho(T)$. Los $\lambda_n$ son valores propios, luego espectro. Si $\dim H=\infty$ y $0\in\rho(T)$, $I=T^{-1}T$ sería compacto por la [Proposición 11.20](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-ideal)(b), contradicción con el cap. 2.

*Multiplicidad finita.* Sea $Tx=\lambda x$ con $\lambda\ne0$. Para cada $n$, $\lambda\langle x,e_n\rangle=\langle Tx,e_n\rangle=\lambda_n\langle x,e_n\rangle$, así que $\langle x,e_n\rangle=0$ si $\lambda_n\ne\lambda$. Y $x\perp\ker T$ ($\langle x,z\rangle=\lambda^{-1}\langle x,Tz\rangle=0$). Luego $x$ es combinación de los $e_n$ con $\lambda_n=\lambda$, que son finitos porque $\lambda_n\to0$, y ese número coincide con la dimensión del espacio propio. $\blacksquare$

∎

En dimensión finita todo operador es compacto y sale el teorema de [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html). Sin compacidad no hay base de vectores propios ($M_x$ no tiene ni uno); ahí vale un teorema con medidas espectrales, fuera de este curso.

Sobre la ecuación $Tx=y$: por [(11.2)](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#eq:af11-espectral), $y$ está en la imagen si y solo si $y\perp\ker T$ y $\sum|\langle y,e_n\rangle|^2/\lambda_n^2<\infty$ (la **condición de Picard**, *Picard condition*), y entonces $x=\sum\lambda_n^{-1}\langle y,e_n\rangle e_n$. Como $\lambda_n\to0$, dividir amplifica el ruido de $y$: así un problema inverso es mal planteado (*ill-posed*).

**Ejemplo 11.25** (el operador integral de núcleo min(x, y)). Sea $K$ el operador de núcleo $\min(x,y)$ en $L^2[0,1]$, autoadjunto y compacto por las dos proposiciones anteriores, con $VV^*=K$ (sección 1). Es positivo, $\langle Kf,f\rangle=\|V^*f\|^2\ge0$, así que sus valores propios son $\ge0$. Busquemos los no nulos. Si $Kf=\lambda f$, entonces $f=\lambda^{-1}Kf$ es continua y, como

$$
(Kf)(x)=\int_0^xy\,f(y)\,dy+x\int_x^1f(y)\,dy ,\qquad (Kf)'(x)=\int_x^1f(y)\,dy ,
$$

$f$ es de clase $C^2$ y cumple $\lambda f''=-f$, $f(0)=0$ (de la primera fórmula, en $x=0$) y $f'(1)=0$. Con $\omega=\lambda^{-1/2}$, las soluciones con $f(0)=0$ son $f=c\operatorname{sen}(\omega x)$, y $f'(1)=0$ pide $\cos\omega=0$, es decir, $\omega=(k-\tfrac12)\pi$ con $k=1,2,\dots$ Entonces

$$
\lambda_k=\frac1{(k-\frac12)^2\pi^2},\qquad e_k(x)=\sqrt2\operatorname{sen}\big((k-\tfrac12)\pi x\big) .\tag{11.3}
$$

Numéricamente, $\lambda_1=0{,}405285$, $\lambda_2=0{,}045032$, $\lambda_3=0{,}016211$ y $\lambda_4=0{,}008271$, todos simples. $K$ es inyectivo: $Kf=0$ obliga a $\int_x^1f=0$ para todo $x$, así que $f=0$ casi en todas partes. Recíprocamente, esos $e_k$ cumplen $Ke_k=\lambda_ke_k$: $g=Ke_k$ resuelve $-g''=e_k$ con $g(0)=0$, $g'(1)=0$, igual que $\lambda_ke_k$, y el problema tiene solución única (la diferencia $u$ cumple $u''=0$, $u(0)=0$, $u'(1)=0$, luego $u=0$). Por el [Teorema 11.24](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectral), $\ker K=0$ significa que las funciones $\sqrt2\operatorname{sen}((k-\tfrac12)\pi x)$ forman una **base ortonormal de $L^2[0,1]$**. Además $\|K\|=\lambda_1=4/\pi^2$ y, como $\|V\|^2=\|VV^*\|=\|K\|$, el operador de Volterra tiene $\|V\|=2/\pi=0{,}636620$.

El Volterra es el contraejemplo prometido.

**Proposición 11.26** (el espectro de Volterra). En $L^2[0,1]$, $\sigma(V)=\{0\}$, sin valores propios, y sin embargo $\|V\|=2/\pi>0$.

**Demostración · [Proposición 11.26](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-volterra).** Por inducción, $V^nf(x)=\int_0^x\frac{(x-t)^{n-1}}{(n-1)!}f(t)\,dt$: un núcleo de cuadrado integrable con $\iint|k_n|^2=\frac1{((n-1)!)^2(2n-1)(2n)}$, y la [Proposición 11.22](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-hs) da $\|V^n\|\le1/(n-1)!$. Para $\lambda\ne0$ la serie $-\sum_{n\ge0}V^n/\lambda^{n+1}$ converge en $L(H)$ y es la inversa de $V-\lambda I$ (como en el [Teorema 11.15](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectro-compacto)): $\sigma(V)\subseteq\{0\}$. Como el espectro no es vacío, $\sigma(V)=\{0\}$. No hay valores propios, ni siquiera $0$: $Vf=0$ da $\int_0^xf=0$ para todo $x$, luego $f=0$. $\blacksquare$

∎

*Diagrama: **Los valores propios de $K$ con núcleo $\min(x,y)$.** A la izquierda, en escala logarítmica, los primeros $20$ valores propios exactos $1/((k-\tfrac12)^2\pi^2)$ como puntos y los de la discretización con $n=50$ como cruces, casi encima de los exactos ($0{,}405285$, $0{,}045032$ y $0{,}016211$ para $k=1,2,3$). A la derecha, las tres primeras funciones propias $\sqrt2\operatorname{sen}((k-\tfrac12)\pi x)$ sobre $[0,1]$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-9))

> **Laboratorio interactivo: El teorema espectral a la vista: arrastra las entradas de una matriz simétrica 2×2 y mira la imagen del círculo, una elipse con los ejes en los vectores propios; luego discretiza un operador integral y mira los valores propios acumularse en 0**
>
> En la parte de arriba, arrastra las entradas $a$, $b$, $d$ de $\begin{pmatrix}a&b\\b&d\end{pmatrix}$: el círculo unidad se va a una elipse cuyos semiejes son los $|\lambda|$ y están sobre los vectores propios. En la parte de abajo, elige un núcleo simétrico (arranca en $\min(x,y)$), el número de puntos $n$ y mira los valores propios de la matriz discretizada contra los exactos.
>
> Arrastra el punto del círculo (ratón o dedo) o usa los deslizadores de la matriz. Los ejes de la elipse coinciden con los vectores propios y los semiejes miden |λ₁| y |λ₂|.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-lab-4

Se reemplaza $K$ por la matriz simétrica $K_n=h\,[\min(x_i,x_j)]$ con $x_i=(i-\tfrac12)h$ y $h=1/n$ (punto medio). Con $n=50$ sus valores propios son $0{,}405318$, $0{,}045065$ y $0{,}016245$; con $n=800$ coinciden con los exactos en seis cifras.

### Práctica (en la terminal): Los valores propios de min(x, y) en la pantalla

Vas a discretizar el operador de núcleo $\min(x,y)$ con $n=50,200,800$ puntos y comparar sus valores propios y vectores propios con las fórmulas del ejemplo. Trabaja en la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `nucleo_min.py` y ejecútalo con `python nucleo_min.py`.

```
"""Valores propios del operador integral con núcleo min(x, y) en [0, 1], discretizado con n puntos.

Uso: python nucleo_min.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import eigh

def discretizar(n):
    """Regla del punto medio: (Kf)(x_i) ~ sum_j min(x_i, x_j) f(x_j) h."""
    h = 1.0 / n
    x = (np.arange(n) + 0.5) * h
    return x, np.minimum.outer(x, x) * h

exactos = [1 / ((k - 0.5) ** 2 * np.pi ** 2) for k in (1, 2, 3)]
print("exactos 1/((k-1/2)^2 pi^2):", " ".join(f"{v:.6f}" for v in exactos))

for n in (50, 200, 800):
    x, A = discretizar(n)
    valores, vectores = eigh(A)                       # A es simétrica: valores en orden creciente
    valores, vectores = valores[::-1], vectores[:, ::-1]
    errores = [abs(valores[k] - exactos[k]) for k in range(3)]
    print(f"n = {n:3d}:", " ".join(f"{v:.6f}" for v in valores[:3]),
          f"| error máximo {max(errores):.1e} | suma de todos = {valores.sum():.6f}")

# vectores propios del caso n = 800 contra las funciones sqrt(2) sen((k-1/2) pi x)
x, A = discretizar(800)
valores, vectores = eigh(A)
vectores = vectores[:, ::-1]
fig, ejes = plt.subplots(1, 2, figsize=(9, 3.6))
for k in (1, 2, 3):
    v = vectores[:, k - 1] * np.sqrt(800)             # normaliza a norma 1 en L2[0,1]
    f = np.sqrt(2) * np.sin((k - 0.5) * np.pi * x)
    if np.dot(v, f) < 0:
        v = -v                                        # el signo de un vector propio es arbitrario
    ejes[0].plot(x, v, label=f"k = {k}")
    ejes[0].plot(x, f, "k--", linewidth=0.8)
    print(f"vector propio {k}: diferencia máxima con sqrt(2) sen((k-1/2) pi x) = {np.abs(v - f).max():.1e}")
ejes[0].set_title("vectores propios (n = 800) y senos")
ejes[0].legend()
ns = np.arange(1, 41)
ejes[1].semilogy(ns, [1 / ((k - 0.5) ** 2 * np.pi ** 2) for k in ns], "o", label="exactos")
ejes[1].semilogy(ns, np.sort(eigh(discretizar(50)[1])[0])[::-1][:40], "x", label="n = 50")
ejes[1].set_title("los valores propios se acumulan en 0")
ejes[1].legend()
fig.tight_layout()
plt.savefig("nucleo_min.png")
plt.show()
```

2. Cambia el núcleo por `np.exp(-np.abs(np.subtract.outer(x, x))) * h` y vuelve a correrlo: los valores propios siguen bajando a $0$, pero ya no son los de la fórmula. La salida con el núcleo original fue:

```
exactos 1/((k-1/2)^2 pi^2): 0.405285 0.045032 0.016211
n =  50: 0.405318 0.045065 0.016245 | error máximo 3.3e-05 | suma de todos = 0.500000
n = 200: 0.405287 0.045034 0.016213 | error máximo 2.1e-06 | suma de todos = 0.500000
n = 800: 0.405285 0.045032 0.016212 | error máximo 1.3e-07 | suma de todos = 0.500000
vector propio 1: diferencia máxima con sqrt(2) sen((k-1/2) pi x) = 1.1e-13
vector propio 2: diferencia máxima con sqrt(2) sen((k-1/2) pi x) = 6.4e-15
vector propio 3: diferencia máxima con sqrt(2) sen((k-1/2) pi x) = 4.5e-14
```

**Qué observar:** los tres primeros valores propios se acercan a $1/((k-\tfrac12)^2\pi^2)$ y el error baja unas $16$ veces cuando $n$ se cuadruplica (como $1/n^2$). La suma de todos es $0{,}5=\int_0^1\min(x,x)\,dx$, la traza (*trace*). Los vectores propios son los senos $\sqrt2\operatorname{sen}((k-\tfrac12)\pi x)$ (la coincidencia hasta $10^{-13}$ es propia de este núcleo con el punto medio). Es el teorema espectral de un compacto visto en la pantalla.

> **En la práctica.** **Los compactos autoadjuntos están en el código del aprendizaje automático.** Un **núcleo** (*kernel*) simétrico y positivo, como el gaussiano de las máquinas de vectores de soporte de `scikit-learn` o de los procesos gaussianos, define un operador integral compacto autoadjunto, y `sklearn.decomposition.KernelPCA` calcula los vectores propios de su matriz de Gram, como $K_n$ aquí. `scipy.linalg.eigh` diagonaliza matrices simétricas densas y `scipy.sparse.linalg.eigsh` calcula solo los mayores valores propios de matrices enormes. En mecánica cuántica, los observables son operadores autoadjuntos en $L^2$ y los niveles de energía de un sistema confinado forman un espectro discreto, como el de $K$.

## Hacia dónde sigue: los problemas de Sturm-Liouville (en Ecuaciones en derivadas parciales) son este teorema en acción

El operador $K$ tiene una historia escondida. Si $g\in L^2[0,1]$ y $f=Kg$, entonces $f(0)=0$, $f'(1)=0$ y $-f''=g$: $K$ es la **inversa** del operador diferencial $L=-\dfrac{d^2}{dx^2}$ con las condiciones de borde $f(0)=0$ y $f'(1)=0$. Ese $L$ no está definido en todo $L^2$ y no es acotado (como la derivada del [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)). Pero su inversa $K$ sí es compacta y autoadjunta, y el teorema espectral se aplica a $K$ y se traduce a $L$: $Lf=\mu f$ con $\mu_k=1/\lambda_k=(k-\tfrac12)^2\pi^2\to\infty$ y las mismas funciones propias.

*Diagrama: **El truco de la inversa.** De izquierda a derecha: el problema $-f''=\mu f$ con $f(0)=0$ y $f'(1)=0$ (operador $L$ no acotado, sin teorema espectral directo); la función de Green (*Green's function*) $G(x,y)=\min(x,y)$ y su operador integral $K=L^{-1}$ (compacto, autoadjunto); el teorema espectral de $K$ (valores propios $\lambda_k\to0$ y base ortonormal); y de vuelta, los valores propios de $L$, $\mu_k=1/\lambda_k$, con las mismas funciones propias, que dan el desarrollo $f=\sum c_k\sqrt2\operatorname{sen}((k-\tfrac12)\pi x)$ de cualquier $f\in L^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-10))

Para $-(pu')'+qu=\mu wu$ con condiciones de borde, la función de Green es simétrica y de cuadrado integrable, el mismo argumento da valores propios $\mu_k\to\infty$ y funciones propias que son base de $L^2$: senos, cosenos o polinomios de Legendre según el problema. Los detalles (regularidad, qué series convergen puntualmente, el fenómeno de Gibbs) están en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html), que usa este teorema como herramienta.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Con $x=(1/n)\in\ell^2$ y $y=(1/n)$, calcula $\langle S^Nx,y\rangle$ y comprueba que tiende a $0$ más rápido que $\|T^Nx\|$.

**Pista.** $\langle S^Nx,y\rangle=\sum_k\frac1{k(k+N)}$. Usa $\frac1{k(k+N)}=\frac1N\big(\frac1k-\frac1{k+N}\big)$.

**Solución.** La suma telescópica da $H_N/N$ con $H_N=\sum_{k\le N}1/k$: $0{,}292897$, $0{,}051874$ y $0{,}007485$ para $N=10,100,1000$. La cota $\|x\|\|T^Ny\|$ da $0{,}3957$, $0{,}1279$ y $0{,}0405$: la débil baja como $\ln N/N$, más rápido que la cota, que baja como $1/\sqrt N$.

**Ejercicio 11.2** ★☆☆. Calcula el adjunto de $A=\begin{pmatrix}2&1\\0&1\end{pmatrix}$ (como operador en $\mathbb C^2$) y de $M_g$ con $g(x)=x+ix$ en $L^2[0,1]$. Decide si son autoadjuntos o normales.

**Pista.** La traspuesta conjugada; y $M_g^*=M_{\bar g}$.

**Solución.** $A^*=\begin{pmatrix}2&0\\1&1\end{pmatrix}$, y $AA^*=\begin{pmatrix}5&1\\1&1\end{pmatrix}\ne A^*A=\begin{pmatrix}4&2\\2&2\end{pmatrix}$: ni autoadjunta ni normal. $M_g^*=M_{x-ix}$, $M_gM_g^*=M_{|g|^2}=M_g^*M_g$: normal, y no autoadjunto porque $g$ no es real. Su espectro es el segmento de $0$ a $1+i$ (el rango de $g$), todo continuo.

**Ejercicio 11.3** ★★☆. Demuestra que $\ker T=\ker T^*$ si $T$ es normal, y que vectores propios de valores propios distintos de un normal son ortogonales.

**Pista.** Usa $\|Tx\|=\|T^*x\|$ para $T-\lambda I$, que también es normal.

**Solución.** $T-\lambda I$ es normal con adjunto $T^*-\bar\lambda I$, y $\|(T-\lambda I)x\|=\|(T^*-\bar\lambda I)x\|$. Con $\lambda=0$ da $\ker T=\ker T^*$, y en general $Tx=\lambda x$ equivale a $T^*x=\bar\lambda x$. Si $Tx=\lambda x$, $Ty=\mu y$, $\lambda\ne\mu$: $\lambda\langle x,y\rangle=\langle Tx,y\rangle=\langle x,T^*y\rangle=\langle x,\bar\mu y\rangle=\mu\langle x,y\rangle$, luego $\langle x,y\rangle=0$.

**Ejercicio 11.4** ★★☆. Sea $T=A+iB$ con $A,B$ autoadjuntos. Demuestra que $T$ es normal si y solo si $AB=BA$, y que si $T$ es normal entonces $\|T^2\|=\|T\|^2$.

**Pista.** $T^*=A-iB$. Para lo segundo, $\|T^2x\|=\|T^*Tx\|$ por la [Proposición 11.7](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-carac)(b).

**Solución.** $TT^*-T^*T=(A+iB)(A-iB)-(A-iB)(A+iB)=-2i(AB-BA)$. Para normal, $\|T^2x\|=\|T^*(Tx)\|$ por (b), así que $\|T^2\|=\|T^*T\|=\|T\|^2$ por la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)(c).

**Ejercicio 11.5** ★★☆. Calcula el espectro de $D_\lambda$ con $\lambda_n=1/n$. ¿Cuáles de sus puntos son valores propios, y de qué clase es el resto?

**Pista.** $D_\lambda$ es autoadjunto: la imagen es densa cuando el núcleo es $0$.

**Solución.** $D_\lambda e_n=\frac1ne_n$: $\{1/n\}\subseteq\sigma_p$. Si $\mu\ne1/n$ para todo $n$ y $\mu\ne0$, la inversa $D_{1/(\lambda_n-\mu)}$ es acotada (los $|\lambda_n-\mu|$ están separados de $0$): $\mu\in\rho$. En $\mu=0$, $D_\lambda$ es inyectivo y autoadjunto (imagen densa) pero no sobre ($(1/n)\in\ell^2$ viene de $(1,1,1,\dots)\notin\ell^2$). Así $\sigma=\{1/n\}\cup\{0\}$ y $0$ es espectro continuo. Coincide con el [Teorema 11.24](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectral): el operador es compacto autoadjunto y su espectro es la sucesión de valores propios más el $0$.

**Ejercicio 11.6** ★★★. Con $\lambda_k=1/((k-\tfrac12)^2\pi^2)$, comprueba $\sum_k\lambda_k=\tfrac12$ (la traza, $\int_0^1\min(x,x)\,dx$) y $\sum_k\lambda_k^2=\tfrac16=\iint\min(x,y)^2\,dx\,dy$.

**Pista.** Usa $\sum_{k\ge1}\frac1{(2k-1)^2}=\frac{\pi^2}8$ y $\sum_{k\ge1}\frac1{(2k-1)^4}=\frac{\pi^4}{96}$.

**Solución.** $\lambda_k=\frac4{\pi^2(2k-1)^2}$, luego $\sum\lambda_k=\frac4{\pi^2}\cdot\frac{\pi^2}8=\frac12$ y $\sum\lambda_k^2=\frac{16}{\pi^4}\cdot\frac{\pi^4}{96}=\frac16$. Del otro lado, $\int_0^1x\,dx=\frac12$ y $\iint\min^2=2\int_0^1\!\int_0^xy^2\,dy\,dx=2\int_0^1\frac{x^3}3dx=\frac16$. Que las dos sumas coincidan con las integrales es la identidad de Hilbert-Schmidt: la suma de los cuadrados de los valores propios es $\|k\|_{L^2}^2$.

**Ejercicio 11.7** ★★★. Demuestra que un $T\in L(H)$ envía sucesiones débilmente convergentes en sucesiones convergentes en norma si y solo si es compacto.

**Pista.** Para la vuelta, el teorema de la sucesión acotada con subsucesión débilmente convergente ([cap. 9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html)).

**Solución.** ($\Leftarrow$) es la [Proposición 11.20](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-ideal)(d). ($\Rightarrow$) Sea $(x_n)$ acotada. Por el cap. 9, tiene una subsucesión $x_{n_k}\rightharpoonup x$. Por hipótesis $Tx_{n_k}\to Tx$ en norma: una subsucesión convergente de $(Tx_n)$, luego $T$ es compacto.

## Con la IA

### Prompt para la IA: Ponme a prueba con operadores

```
Dame un operador concreto en $\ell^2$ o $L^2[0,1]$. Yo diré su adjunto, su clase (autoadjunto, normal, unitario, proyección, ninguna), si es compacto y su espectro, separando valores propios y resto. Corrige cada paso y, si me equivoco, dame un vector que lo muestre.
```

### Prompt para la IA: Revisa mi demostración del teorema espectral

```
Te voy a pasar mi demostración del teorema espectral para un compacto autoadjunto. Revisa que el primer valor propio salga de una sucesión que maximiza $|\langle Tx,x\rangle|$ y de la compacidad, que el complemento ortogonal sea invariante, que $\lambda_n\to0$ use compacidad y que la serie converja con la norma de $T$ restringido. Señala el primer error sin darme la demostración correcta.
```

## La idea clave

El adjunto $T^*$ cumple $\langle Tx,y\rangle=\langle x,T^*y\rangle$ y separa los operadores en clases (autoadjuntos, normales, unitarios, proyecciones). Hay tres maneras de converger en $L(H)$ (norma, fuerte, débil) y $P_N\to I$ ya muestra que no coinciden. El espectro de un operador puede ser un disco entero sin un solo valor propio, como el del desplazamiento. Los compactos son los límites en norma de rango finito, y para ellos hay una diagonalización. **Un operador compacto autoadjunto se diagonaliza en una base ortonormal, como una matriz simétrica.**

## Pruébate

### Pruébate

- **¿Qué es el adjunto de $T$ en un espacio de Hilbert?**
  Respuesta: El único operador con $\langle Tx,y\rangle=\langle x,T^*y\rangle$ para todo $x,y$; sale del teorema de Riesz-Fréchet.
- **¿Por qué el desplazamiento derecho $S$ no es normal?**
  Respuesta: Porque $S^*S=I$ pero $SS^*$ es la proyección sobre $\{e_1\}^\perp$, que es distinta.
- **¿Qué implicaciones hay entre convergencia en norma, fuerte y débil de operadores?**
  Respuesta: En norma implica fuerte y fuerte implica débil; $P_N\to I$ es fuerte y no en norma, y $S^N\to0$ es débil y no fuerte.
- **¿Cuál es el espectro del desplazamiento derecho y cuántos valores propios tiene?**
  Respuesta: El disco cerrado unidad, y ningún valor propio.
- **¿Cuándo es compacto un operador diagonal?**
  Respuesta: Si y solo si sus entradas $\lambda_n$ tienden a $0$.
- **¿Qué dice el teorema espectral de un compacto autoadjunto?**
  Respuesta: Que $Tx=\sum\lambda_n\langle x,e_n\rangle e_n$ con $e_n$ ortonormales, $\lambda_n$ reales no nulos y $\lambda_n\to0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los operadores de clase traza y de Hilbert-Schmidt en general, y las clases de Schatten que los incluyen?
   Pista: busca «Schatten class operator trace class».
2. ¿Cómo se define $f(T)$ para un autoadjunto, como $\sqrt T$ o $e^{itT}$ (cálculo funcional)?
   Pista: busca «continuous functional calculus self-adjoint operator».
3. ¿Qué dice la alternativa de Fredholm para $T-\lambda I$ con $T$ compacto?
   Pista: busca «Fredholm alternative compact operator».
4. ¿Qué es la descomposición en valores singulares de un operador compacto, y cómo se relaciona con la de una matriz?
   Pista: busca «singular value decomposition compact operator».

## Para saber más

### Para saber más

- [Compact operator on Hilbert space](https://en.wikipedia.org/wiki/Compact_operator_on_Hilbert_space) · los compactos de Hilbert y su teorema espectral, en inglés
- [Spectral theory of compact operators](https://en.wikipedia.org/wiki/Spectral_theory_of_compact_operators) · valores propios, alternativa de Fredholm y el caso autoadjunto, en inglés
- [Hermitian adjoint](https://en.wikipedia.org/wiki/Hermitian_adjoint) · el adjunto y sus propiedades, en inglés
- [Spectrum (functional analysis)](https://en.wikipedia.org/wiki/Spectrum_%28functional_analysis%29) · el espectro y sus partes, con ejemplos de desplazamientos, en inglés
- [Sturm–Liouville theory](https://en.wikipedia.org/wiki/Sturm%E2%80%93Liouville_theory) · el problema de valores propios de este capítulo, en inglés
- [scipy.linalg.eigh](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.eigh.html) · valores propios de matrices simétricas con SciPy, en inglés
- [scipy.sparse.linalg.eigsh](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.linalg.eigsh.html) · los mayores valores propios de matrices simétricas grandes, en inglés
- [KernelPCA en scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.KernelPCA.html) · el análisis de componentes principales con núcleos, en inglés
