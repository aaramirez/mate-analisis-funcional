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
- El teorema de Stone-Weierstrass, versión real y versión compleja (el caso de los polinomios con Bernstein está en Topología)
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
