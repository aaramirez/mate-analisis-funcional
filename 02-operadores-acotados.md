---
titulo: "Aplicaciones lineales entre espacios normados"
curso: "Análisis funcional"
posicion: "Capítulo 02 de 11"
url: https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
