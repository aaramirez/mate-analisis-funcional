---
titulo: "Topologías débiles y el teorema de Banach-Alaoglu"
curso: "Análisis funcional"
posicion: "Capítulo 09 de 11"
url: https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
