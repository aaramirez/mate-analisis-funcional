---
titulo: "El teorema de Baire y el principio de acotación uniforme"
curso: "Análisis funcional"
posicion: "Capítulo 05 de 11"
url: https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
