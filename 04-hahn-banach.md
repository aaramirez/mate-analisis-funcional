---
titulo: "El teorema de Hahn-Banach"
curso: "Análisis funcional"
posicion: "Capítulo 04 de 11"
url: https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
