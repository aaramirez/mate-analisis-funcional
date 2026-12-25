---
titulo: "Espacios normados y espacios de Banach"
curso: "Análisis funcional"
posicion: "Capítulo 01 de 11"
url: https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
