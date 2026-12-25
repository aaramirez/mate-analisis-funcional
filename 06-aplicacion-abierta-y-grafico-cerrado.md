---
titulo: "La aplicación abierta y el gráfico cerrado"
curso: "Análisis funcional"
posicion: "Capítulo 06 de 11"
url: https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
