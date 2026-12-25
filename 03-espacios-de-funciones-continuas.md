---
titulo: "Espacios de funciones continuas: Dini, Stone-Weierstrass y Arzelà-Ascoli"
curso: "Análisis funcional"
posicion: "Capítulo 03 de 11"
url: https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
