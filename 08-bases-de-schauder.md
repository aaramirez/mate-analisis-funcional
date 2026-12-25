---
titulo: "Bases de Schauder"
curso: "Análisis funcional"
posicion: "Capítulo 08 de 11"
url: https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
