---
titulo: "Espacios de Hilbert"
curso: "Análisis funcional"
posicion: "Capítulo 10 de 11"
url: https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
