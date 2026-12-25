---
titulo: "El espacio dual topológico"
curso: "Análisis funcional"
posicion: "Capítulo 07 de 11"
url: https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El espacio dual topológico

*Una funcional es una regla que mide un vector con un número. En dimensión finita, las reglas lineales son todas continuas y el dual de ℝⁿ vuelve a ser ℝⁿ. En dimensión infinita hay lineales que no se pueden usar, y el dual topológico se calcula espacio por espacio: el de ℓᵖ es ℓ^q, el de c₀ y el de c son ℓ¹, el de Lᵖ es L^q, y el de ℓ^∞ es algo mayor que ℓ¹. Este capítulo lo demuestra, define el bidual y la inyección canónica, y separa a los espacios reflexivos, donde el dual del dual es el espacio mismo, de los que no lo son.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html.

El material de Matemática está en proceso de curado: puede tener errores.

En el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) apareció un caso particular de operador: los que llegan al cuerpo de escalares. Este capítulo se dedica a ellos. Dar un vector de un espacio normado es dar sus infinitas «medidas»: los números que le asignan todas las reglas lineales y continuas. Cuáles son esas reglas, para cada espacio de la galería, y qué pasa si se vuelve a medir las reglas (el bidual), es el tema de lo que sigue. La pregunta de fondo es siempre la del curso: qué cosa de $\mathbb R^n$ sobrevive, qué hipótesis nueva hace falta y qué contraejemplo aparece si se quita.

## El dual topológico frente al dual algebraico (este último está en Álgebra lineal avanzada)

> **Imagínalo así.** Una funcional es una regla de medir: a cada vector le da un número, y respeta las sumas y los múltiplos. Una regla **continua** es una regla de la que uno se puede fiar: si dos vectores casi coinciden, sus medidas casi coinciden. El dual algebraico reúne todas las reglas que respetan la suma; el dual topológico, solo las que además no se disparan. En $\mathbb R^3$ todas se portan bien. En un espacio de funciones, una regla puede dar la medida «mil» a un vector de longitud uno.

Sea $X$ un espacio normado sobre $\mathbb K=\mathbb R$ o $\mathbb C$. Una **funcional** (*functional*) es una aplicación lineal $f:X\to\mathbb K$. Su valor en $x$ se escribe $f(x)$ o también $\langle x,f\rangle$, con el vector primero: es el emparejamiento (*pairing*) entre el espacio y su dual.

**Definición 7.1** (dual algebraico y dual topológico). El **dual algebraico** (*algebraic dual*) de $X$ es el espacio de todas las funcionales lineales $X\to\mathbb K$, sin ninguna condición más; se estudia en [Álgebra lineal avanzada, cap. 1](https://aaramirez.github.io/mate-algebra-lineal-avanzada/01-espacio-dual.html). El **dual topológico** (*topological dual*, o simplemente dual) es

$$
X^*=L(X,\mathbb K)=\{f:X\to\mathbb K\ \text{lineal y continua}\},\qquad \|f\|=\sup\{|f(x)|:\ \|x\|\le1\},\tag{7.1}
$$

con la norma de operador del [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html). Por «continua» se entiende acotada: ambas cosas son lo mismo para una lineal, como se vio allí. En este curso $X^*$ es siempre el topológico, y $X'$ no se usa.

Como $\mathbb K$ es completo, el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) da de regalo que **$X^*$ es de Banach aunque $X$ no lo sea**. Que no haya más funcionales que las continuas es un fenómeno de dimensión finita.

*Diagrama: **Dos duales, uno dentro del otro.** Un rectángulo grande, «dual algebraico: todas las funcionales lineales», y dentro de él un rectángulo azul, «dual topológico $X^*$: las lineales y continuas». En el azul, dos ejemplos: $f(x)=\sum x_n/2^n$ en $c_0$ y la evaluación de la primera coordenada. Fuera del azul y dentro del grande, un punto naranja: $f(x)=\sum n\,x_n$ en las sucesiones finitas con el supremo, con $f(e_n)=n$ y $\|e_n\|=1$: es lineal y no acotada. A la derecha, tres recuadros: en dimensión finita los dos duales coinciden, en dimensión infinita la inclusión es estricta, y para $f\ne0$ ser continua equivale a tener núcleo cerrado.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-1))

**Proposición 7.2** (una funcional es continua si y solo si su núcleo es cerrado). Sea $f:X\to\mathbb K$ lineal y no nula. Entonces $f$ es continua si y solo si $\ker f$ es cerrado.

**Demostración · [Proposición 7.2](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-nucleo-cerrado).** (⇒) $\ker f=f^{-1}(\{0\})$ es la preimagen de un cerrado por una continua. (⇐) Sea $x_0$ con $f(x_0)=1$ (existe, escalando). Como $x_0\notin\ker f$, que es cerrado, hay $r>0$ con $B(x_0,r)\cap\ker f=\varnothing$. Afirmo que $|f(u)|<1$ si $\|u\|<r$. Si no, hay $u$ con $\|u\|<r$ y $|f(u)|\ge1$; el vector $v=x_0-u/f(u)$ cumple $f(v)=1-1=0$, o sea $v\in\ker f$, y $\|x_0-v\|=\|u\|/|f(u)|<r$: contradice $B(x_0,r)\cap\ker f=\varnothing$. Luego $|f(u)|<1$ en la bola de radio $r$ y, por homogeneidad, $|f(x)|\le\|x\|/r$ para todo $x$: $f$ es acotada. $\blacksquare$

∎

Dimensión finita: si $\dim X=n$, el [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) demostró que toda lineal es continua, así que los dos duales coinciden, y para $\ell^p_n$ ($\mathbb R^n$ con la norma $p$) la igualdad de Hölder del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html) dice que $(\ell^p_n)^*=\ell^q_n$ con $\tfrac1p+\tfrac1q=1$. En dimensión infinita, la inclusión es estricta.

**Observación 7.3** (en dimensión infinita el dual algebraico es estrictamente mayor). Sea $X$ normado de dimensión infinita. Por el lema de Zorn ([Lógica y conjuntos, cap. 12](https://aaramirez.github.io/mate-logica-y-conjuntos/12-axioma-de-eleccion.html)) tiene una base de Hamel (*Hamel basis*: una base algebraica, con combinaciones finitas); dividiendo cada elemento por su norma, una base de vectores unitarios. Elige $b_1,b_2,\dots$ distintos de ella y define $f(b_n)=n$ y $f=0$ en el resto de la base, extendida linealmente. Entonces $|f(b_n)|=n$ con $\|b_n\|=1$, y $f$ no está acotada. Sin Zorn se ve en un caso concreto: en $c_{00}$ con el supremo, $f(x)=\sum n\,x_n$ da $f(e_n)=n$. El [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html) vuelve sobre $c_{00}$: las funcionales $f_n(x)=n\,x_n$ están acotadas en cada punto y no uniformemente, porque falta la completitud.

Que el dual topológico no sea vacío ni trivial, y que baste para distinguir vectores, es el contenido de Hahn-Banach: para cada $x\ne0$ hay $f\in X^*$ con $\|f\|=1$ y $f(x)=\|x\|$ ([cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html)). Todo lo que sigue es calcular $X^*$ para los espacios de la galería.

## El dual de ℓᵖ es ℓ^q, con 1/p + 1/q = 1

**Observación 7.4** (La galería). $\ell^p$ ($1\le p\le\infty$) son las sucesiones con $\sum|x_n|^p<\infty$, y $\ell^\infty$ las acotadas; entraron en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html). Aquí vuelven como protagonistas: cada $\ell^p$ con $p<\infty$ tiene por dual otro $\ell^q$.

Cada sucesión $y$ define una regla sobre las sucesiones $x$: sumar los productos coordenada a coordenada. El teorema dice que, para $p$ finito, no hay más reglas.

**Teorema 7.5** (el dual de ℓᵖ). Sea $1\le p<\infty$ y $q$ el exponente conjugado ($q=\infty$ si $p=1$). Para cada $y\in\ell^q$,

$$
f_y(x)=\sum_{n=1}^\infty x_n\,y_n\tag{7.2}
$$

define $f_y\in(\ell^p)^*$ con $\|f_y\|=\|y\|_q$, y toda $f\in(\ell^p)^*$ es de esta forma, con un único $y$. Es decir, $(\ell^p)^*=\ell^q$ isométricamente (*isometrically*: por una biyección lineal que conserva la norma), y $y_n=f(e_n)$.

La demostración tiene tres pasos, que se repetirán en el capítulo: la desigualdad que prueba que $f_y$ está bien definida y es continua, el vector que la alcanza y da la igualdad de normas, y la lectura de las coordenadas de una $f$ cualquiera para ver que viene de un $y$.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-lp).** *Cota.* Por la desigualdad de Hölder del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), $\sum|x_ny_n|\le\|x\|_p\|y\|_q$: la serie [(7.2)](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#eq:af07-fy) converge absolutamente, $f_y$ es lineal y $\|f_y\|\le\|y\|_q$. La aplicación $y\mapsto f_y$ es lineal.

*Igualdad de normas.* Si $p=1$, $|y_n|=|f_y(e_n)|\le\|f_y\|$ para cada $n$, así que $\|y\|_\infty\le\|f_y\|$. Si $1<p<\infty$ y $y\ne0$, sea $x_n=|y_n|^{q-1}\operatorname{sgn}y_n$. Como $(q-1)p=q$, $\sum|x_n|^p=\sum|y_n|^q=\|y\|_q^q$: $x\in\ell^p$ con $\|x\|_p=\|y\|_q^{q/p}$, y $f_y(x)=\sum|y_n|^q=\|y\|_q^q$. Entonces $\|f_y\|\ge\|y\|_q^q/\|y\|_q^{q/p}=\|y\|_q^{q-q/p}=\|y\|_q$, pues $q-q/p=q(1-1/p)=1$.

*Todo viene de un $y$.* Sea $f\in(\ell^p)^*$ y $y_n=f(e_n)$. Primero, $y\in\ell^q$ con $\|y\|_q\le\|f\|$. Si $p=1$ es $|y_n|\le\|f\|\,\|e_n\|_1=\|f\|$. Si $1<p<\infty$, sea $x^N$ el vector con $x^N_n=|y_n|^{q-1}\operatorname{sgn}y_n$ para $n\le N$ y $0$ después. Por linealidad, $f(x^N)=\sum_{n\le N}y_n x^N_n=\sum_{n\le N}|y_n|^q$, y por continuidad

$$
\sum_{n\le N}|y_n|^q=f(x^N)\le\|f\|\,\|x^N\|_p=\|f\|\Big(\sum_{n\le N}|y_n|^q\Big)^{1/p}.\tag{7.3}
$$

Dividiendo (si la suma no es cero), $\big(\sum_{n\le N}|y_n|^q\big)^{1/q}\le\|f\|$ para todo $N$, y al hacer $N\to\infty$, $\|y\|_q\le\|f\|$.

Ahora $f$ y $f_y$ coinciden en cada $e_n$ y por linealidad en $c_{00}$, las sucesiones finitas. Ese subespacio es denso en $\ell^p$ cuando $p<\infty$: $\|x-(x_1,\dots,x_N,0,\dots)\|_p^p=\sum_{n>N}|x_n|^p\to0$. Dos funciones continuas que coinciden en un denso son iguales: $f=f_y$. La unicidad de $y$ viene de $y_n=f(e_n)$. $\blacksquare$

∎

En el caso complejo la misma prueba vale con el emparejamiento bilineal $\sum x_ny_n$ y el vector $x_n=|y_n|^{q-1}\overline{\operatorname{sgn}y_n}$, donde $\operatorname{sgn}z=z/|z|$. La hipótesis $p<\infty$ se usó una sola vez, en la densidad de $c_{00}$, y es la que falla para $\ell^\infty$ (sección 5). Con $p=q=2$ se recupera lo esperable: $\ell^2$ es su propio dual, lo que en el [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html) será el teorema de Riesz-Fréchet.

> **Laboratorio interactivo: Funcionales en ℓᵖ: elige una sucesión y en ℓ^q y mira la funcional que define, su norma y el vector donde la alcanza**
>
> Los diez primeros términos de $y=(1/n)$ definen $f_y$ sobre $\ell^p$ (aquí $\mathbb R^{10}$ con la norma $p$). Arrastra las barras azules para cambiar $y$ o elige la coordenada y su valor con los deslizadores, y mueve el exponente $p$ entre $1$ e $\infty$. La barra verde es el vector $x^*$ de norma $1$ donde $f_y$ alcanza su norma, y debajo se ven los productos $x_iy_i$, que suman $\|y\|_q$. Pulsa «Otro x al azar» para comparar con un vector cualquiera de norma $1$, que siempre da menos. Con $p=2$ la lectura da $\|y\|_2=1{,}244897$.
>
> Arrastra las barras azules hacia arriba o hacia abajo (también con el dedo), o elige la coordenada y su valor con los deslizadores. Aquí ℓ^p se corta en diez coordenadas: es ℝ¹⁰ con la norma p.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-lab-1

*Diagrama: **La demostración de que el dual de $\ell^p$ es $\ell^q$.** Seis casillas verticales unidas por flechas. «Cada $y\in\ell^q$ define $f_y(x)=\sum x_ny_n$»; «Hölder: $|f_y(x)|\le\|y\|_q\|x\|_p$, luego $\|f_y\|\le\|y\|_q$»; «el $x_n=|y_n|^{q-1}\operatorname{sgn}y_n$ normalizado da igualdad»; «dada $f$, $y_n=f(e_n)$ y los $x^N$ truncados dan $y\in\ell^q$»; «$f=f_y$ en $c_{00}$, denso si $p<\infty$»; «$\Phi$ es isometría sobreyectiva». Al costado, en gris, el nombre de cada paso, con «la densidad pide $p$ finito».* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-2))

*Diagrama: **El vector que alcanza la norma de la funcional.** Tres paneles para $y=(1/n)_{n\le10}$ y $p=1{,}5$, $2$ y $4$. En cada uno, diez pares de barras: la azul es $y_n$ y la verde es $x^*_n$, proporcional a $y_n^{q-1}$ y de norma $p$ igual a $1$. Debajo, $\langle x^*,y\rangle=\|y\|_q$: $1{,}0619$, $1{,}2449$ y $1{,}8256$. Con $p$ chico, $x^*$ se concentra en las primeras coordenadas; con $p$ grande se parece más a $y$ entero.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-3))

La geometría detrás del teorema se ve ya en el plano. La bola unitaria de $\ell^q_2$ es la «bola dual» de la de $\ell^p_2$: una funcional de norma $1$ es un punto de esa bola, y $\|x\|_p=\max\{f(x):\ \|f\|_q\le1\}$ es el valor donde la recta $f(x)=c$ deja de cortar la bola dual. Los lados planos de una bola son vértices de la otra.

*Diagrama: **Bolas duales en el plano.** Tres filas, cada una con la bola unitaria de $\ell^p_2$ a la izquierda y la de $\ell^q_2$ a la derecha: el rombo y el cuadrado ($p=1$, $q=\infty$), el círculo y el círculo ($p=2$), el cuadrado y el rombo ($p=\infty$, $q=1$). En cada una, un vector $x$ sobre el borde izquierdo y, a la derecha, la recta de soporte $\langle x,f\rangle=\|x\|$ que toca la bola dual en la funcional $f^*$ que alcanza la norma: un vértice cuando $x$ está en un lado plano, un punto único cuando la bola es redonda.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-4))

### Práctica (en la terminal): Una funcional alcanza su norma en un vector que se calcula

Vas a construir, en $\mathbb R^{1000}$, el vector $x^*$ de la demostración, comprobar que $\langle x^*,y\rangle=\|y\|_q$ con $\|x^*\|_p=1$ y compararlo con cinco mil vectores unitarios al azar. Trabaja en la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `dualidad_lp.py` y ejecútalo con `python dualidad_lp.py`.

```
"""Dualidad en l^p: sup |<x, y>| sobre ||x||_p <= 1 coincide con ||y||_q.

Uso: python dualidad_lp.py
"""
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(2026)
n = 1000
y = rng.standard_normal(n)

def norma(v, p):
    return np.abs(v).max() if np.isinf(p) else (np.abs(v) ** p).sum() ** (1 / p)

def x_optimo(y, p):
    """El vector de norma p igual a 1 que alcanza el supremo."""
    if p == 1:
        x = np.zeros_like(y)
        i = np.abs(y).argmax()
        x[i] = np.sign(y[i])
        return x
    if np.isinf(p):
        return np.sign(y)
    q = p / (p - 1)
    x = np.sign(y) * np.abs(y) ** (q - 1)
    return x / norma(x, p)

print(f"{'p':>5} {'q':>6} {'||y||_q':>10} {'<x*,y>':>10} {'||x*||_p':>9} {'mejor al azar':>14}")
fig, ejes = plt.subplots(1, 3, figsize=(9, 3), sharey=True)
for eje, p in zip(ejes, (1.5, 2.0, 4.0)):
    q = p / (p - 1)
    xs = rng.standard_normal((5000, n))
    xs /= np.linalg.norm(xs, ord=p, axis=1)[:, None]
    valores = xs @ y
    xo = x_optimo(y, p)
    print(f"{p:5.1f} {q:6.3f} {norma(y, q):10.4f} {xo @ y:10.4f} {norma(xo, p):9.4f} {np.abs(valores).max():14.4f}")
    eje.hist(valores, bins=60, color="tab:blue", alpha=0.7)
    eje.axvline(norma(y, q), color="tab:green", lw=2, label="||y||_q")
    eje.set_title(f"p = {p}, q = {q:.2f}")
    eje.set_xlabel("<x, y> con ||x||_p = 1")
ejes[0].legend()
fig.tight_layout()
plt.savefig("dualidad_lp.png")
plt.show()

for p in (1.0, np.inf):
    q = np.inf if p == 1 else 1.0
    xo = x_optimo(y, p)
    print(f"p = {p}: ||y||_q = {norma(y, q):.4f}, <x*,y> = {xo @ y:.4f}, ||x*||_p = {norma(xo, p):.4f}")
```

2. Cambia la lista de exponentes o el tamaño `n` y vuelve a correrlo. En esta máquina, la salida fue:

```
    p      q    ||y||_q     <x*,y>  ||x*||_p  mejor al azar
  1.5  3.000    12.1080    12.1080    1.0000         1.3856
  2.0  2.000    32.5927    32.5927    1.0000         3.9077
  4.0  1.333   158.8609   158.8609    1.0000        16.9761
p = 1.0: ||y||_q = 3.7474, <x*,y> = 3.7474, ||x*||_p = 1.0000
p = inf: ||y||_q = 817.3474, <x*,y> = 817.3474, ||x*||_p = 1.0000
```

**Qué observar:** el $x^*$ construido con la fórmula de la demostración, $|y_n|^{q-1}$ con el signo de $y_n$, alcanza exactamente la norma $\|y\|_q$ con $\|x^*\|_p=1$ para cada $p$, incluidos los extremos $p=1$ (un solo vector canónico) y $p=\infty$ (el vector de signos). Entre cinco mil vectores unitarios al azar, el mejor queda muy por debajo: en $\mathbb R^{1000}$ una dirección al azar es casi ortogonal a $y$, y por eso el máximo hay que construirlo y no buscarlo.

## El dual de c₀ y el dual de c son ℓ¹

**Observación 7.6** (La galería). $c$ y $c_0$ son las sucesiones convergentes y las que van a $0$, con $\|\cdot\|_\infty$; entraron en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html) como los espacios de Banach intermedios entre $\ell^p$ y $\ell^\infty$. $c_{00}$, las que tienen finitos términos no nulos, es su subespacio denso no completo: aquí es el lugar donde se comparan $f$ y $f_y$.

El paso de densidad del teorema anterior pide $p<\infty$ y falla para $\ell^\infty$; se verá cuánto en la sección 5. Antes, los dos espacios que viven dentro de $\ell^\infty$ y donde sí funciona, con un dual de exponente $q=1$.

**Teorema 7.7** (el dual de c₀). La aplicación $y\mapsto f_y$, $f_y(x)=\sum x_ny_n$, es una isometría de $\ell^1$ sobre $c_0^*$. Es decir, $c_0^*=\ell^1$.

**Demostración · [Teorema 7.7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-c0).** *Cota.* Para $y\in\ell^1$ y $x\in c_0$, $|f_y(x)|\le\sum|x_n||y_n|\le\|x\|_\infty\|y\|_1$: $f_y\in c_0^*$ con $\|f_y\|\le\|y\|_1$.

*Igualdad.* Sea $x^N=(\operatorname{sgn}y_1,\dots,\operatorname{sgn}y_N,0,0,\dots)$, que está en $c_0$ con $\|x^N\|_\infty\le1$. Entonces $f_y(x^N)=\sum_{n\le N}|y_n|$, que tiende a $\|y\|_1$ cuando $N\to\infty$: $\|f_y\|\ge\|y\|_1$.

*Sobre.* Sea $f\in c_0^*$ y $y_n=f(e_n)$. Con los mismos $x^N$, $\sum_{n\le N}|y_n|=f(x^N)\le\|f\|$ para todo $N$, así que $y\in\ell^1$ con $\|y\|_1\le\|f\|$. Las funcionales $f$ y $f_y$ coinciden en $c_{00}$, que es denso en $c_0$: la cola $\sup_{n>N}|x_n|$ de una sucesión que va a $0$ tiende a $0$. Por continuidad, $f=f_y$. $\blacksquare$

∎

*Diagrama: **La demostración de que el dual de $c_0$ es $\ell^1$.** Seis casillas verticales. «$y\in\ell^1$ define $f_y$ y $|f_y(x)|\le\|x\|_\infty\|y\|_1$»; «los vectores de signos truncados $x^N\in c_0$ dan $f_y(x^N)=\sum_{n\le N}|y_n|\to\|y\|_1$»; «dada $f$, $y_n=f(e_n)$ y $\sum_{n\le N}|y_n|=f(x^N)\le\|f\|$, luego $y\in\ell^1$»; «$f=f_y$ en $c_{00}$, denso en $c_0$»; «$c_0^*=\ell^1$»; y, enlazada, «como $(\ell^1)^*=\ell^\infty$, $c_0^{**}=\ell^\infty$». Al costado, «se alcanza solo en el límite» y «las colas van a $0$: eso es $c_0$».* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-5))

> **Laboratorio interactivo: ℓ¹ como dual de c₀: elige y en ℓ¹ y mira la funcional que define sobre c₀, con las sucesiones de signos truncadas que se acercan a su norma sin alcanzarla nunca**
>
> Elige una sucesión $y$ de $\ell^1$ (por defecto $y_n=1/n^2$, de suma $\pi^2/6=1{,}644934$), con su signo, y sube $N$. Arriba, los puntos verdes son el vector $x^N$ de signos truncado en $N$, que está en $c_0$ y tiene norma $1$. Abajo, los puntos azules son las sumas parciales $\sum_{n\le N}|y_n|=f_y(x^N)$, que suben hacia la recta verde $\|y\|_1$ y dejan un hueco naranja. Con infinitos términos no nulos el hueco nunca se cierra: ningún vector de $c_0$ alcanza la norma. Elige la sucesión finita y el hueco se anula en $N=5$.
>
> El vector xᴺ = (sgn y₁, …, sgn y_N, 0, 0, …) está en c₀ y tiene norma 1. Sube N: f_y(xᴺ) es la suma parcial, que se acerca a la norma de la funcional pero, si y tiene infinitos términos no nulos, nunca la alcanza.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-lab-2

Ahora $c$, el espacio de las sucesiones convergentes. Es de dimensión «uno más» que $c_0$: toda $x\in c$ es una constante, su límite, más una sucesión de $c_0$.

**Teorema 7.8** (el dual de c). Para $y\in\ell^1$ sea

$$
g_y(x)=y_1\lim_{n}x_n+\sum_{n=1}^\infty y_{n+1}\,x_n,\qquad x\in c.\tag{7.4}
$$

Entonces $y\mapsto g_y$ es una isometría de $\ell^1$ sobre $c^*$. Es decir, $c^*=\ell^1$, con el límite como una coordenada más.

**Demostración · [Teorema 7.8](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-c).** *Cota.* Sea $L=\lim x_n$. Como $|L|\le\|x\|_\infty$ y $|x_n|\le\|x\|_\infty$, $|g_y(x)|\le\big(|y_1|+\sum|y_{n+1}|\big)\|x\|_\infty=\|y\|_1\|x\|_\infty$.

*Igualdad.* Para $N$ dado, sea $x^N_n=\operatorname{sgn}y_{n+1}$ si $n\le N$ y $x^N_n=\operatorname{sgn}y_1$ si $n>N$. Es convergente con límite $\operatorname{sgn}y_1$ y norma $\le1$, y $g_y(x^N)=|y_1|+\sum_{n\le N}|y_{n+1}|+\operatorname{sgn}y_1\sum_{n>N}y_{n+1}$. El último término tiende a $0$ y la suma a $\|y\|_1$: $\|g_y\|=\|y\|_1$.

*Sobre.* Sea $f\in c^*$ y $\mathbb 1=(1,1,1,\dots)\in c$. La restricción de $f$ a $c_0$ está en $c_0^*=\ell^1$, así que $\sum|f(e_n)|<\infty$ y $f(z)=\sum f(e_n)z_n$ para $z\in c_0$. Pon $y_{n+1}=f(e_n)$ y $y_1=f(\mathbb 1)-\sum_nf(e_n)$, de modo que $y\in\ell^1$. Para $x\in c$ con límite $L$, $x-L\mathbb 1\in c_0$ y $f(x-L\mathbb 1)=\sum f(e_n)(x_n-L)$. Entonces

$$
f(x)=Lf(\mathbb 1)+\sum_nf(e_n)(x_n-L)=L\Big(f(\mathbb 1)-\sum_nf(e_n)\Big)+\sum_nf(e_n)x_n=g_y(x).\tag{7.5}
$$

Así $f=g_y$, y $\|f\|=\|g_y\|=\|y\|_1$ por la igualdad ya probada. $\blacksquare$

∎

*Diagrama: **El dual de $c$ en una figura.** A la izquierda, una sucesión convergente como puntos que oscilan alrededor de su límite $L$, con segmentos naranjas verticales que miden $x_n-L\to0$. A la derecha, tres recuadros: «$x=L\mathbb 1+(x-L\mathbb 1)$: constante más sucesión de $c_0$», «toda $f\in c^*$ es $y_1\lim x+\sum y_{n+1}x_n$ con $y_1=f(\mathbb 1)-\sum f(e_n)$» y «$\|f\|=\|y\|_1$». Debajo, dos observaciones: el límite es una coordenada más, y $c\ne c_0$ aunque tengan el mismo dual, porque $\lim$ se anula en todos los $e_n$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-6))

Dos espacios distintos, $c_0\subset c$, con el mismo dual: sumar una dimensión no cambia el dual como espacio de sucesiones, porque el límite se cuenta como una coordenada más. Como $(\ell^1)^*=\ell^\infty$ (caso $p=1$ de la sección anterior), el bidual de $c_0$ y el de $c$ es $\ell^\infty$, que tiene más elementos que ellos: es la entrada a la sección 6.

## El teorema de representación de Riesz para Lᵖ (usa el teorema de Radon-Nikodym de Teoría de la medida)

**Observación 7.9** (La galería). $L^p[0,1]$ son las clases de funciones medibles con $\int|f|^p<\infty$; se nombraron en el [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html) y su completitud es el teorema de Riesz-Fischer de [Teoría de la medida, cap. 8](https://aaramirez.github.io/medida/08-espacios-lp.html). Vuelven aquí con la misma pregunta que $\ell^p$, y la misma respuesta.

La integral hace el papel de la suma: una $g$ define $h\mapsto\int hg$. El teorema es el de la sección 2, con una medida en lugar del conteo, y el paso que falta (de dónde sale la $g$) lo da Radon-Nikodym ([Teoría de la medida, cap. 9](https://aaramirez.github.io/medida/09-derivar-e-integrar.html)).

**Teorema 7.10** (representación de Riesz para Lᵖ). Sea $(X,\Sigma,\mu)$ un espacio de medida finita (por ejemplo $[0,1]$ con Lebesgue), $1\le p<\infty$ y $q$ el conjugado ($q=\infty$ si $p=1$), con escalares reales. Para cada $g\in L^q$, $f_g(h)=\int hg\,d\mu$ es una funcional con $\|f_g\|=\|g\|_q$, y toda $f\in(L^p)^*$ es de esa forma. Es decir, $(L^p)^*=L^q$ isométricamente.

**Demostración · [Teorema 7.10](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-riesz-lp).** Sea $f\in(L^p)^*$. Hay que hallar $g$.

*Paso 1: una medida con signo.* Una medida con signo (*signed measure*) es una medida que puede tomar valores negativos. Sea $\nu(E)=f(\mathbb 1_E)$. Si $E=\bigsqcup_kE_k$, entonces $\mathbb 1_E-\sum_{k\le n}\mathbb 1_{E_k}=\mathbb 1_{\bigcup_{k>n}E_k}$ tiene norma $\mu\big(\bigcup_{k>n}E_k\big)^{1/p}\to0$ (la medida es finita), así que $\nu(E)=\sum_k\nu(E_k)$: $\nu$ es una medida con signo finita. Si $\mu(E)=0$, $\mathbb 1_E=0$ en $L^p$ y $\nu(E)=0$: $\nu\ll\mu$. Por Radon-Nikodym hay $g\in L^1(\mu)$ con $f(\mathbb 1_E)=\int_Eg\,d\mu$ para todo $E$.

*Paso 2: de los indicadores a las acotadas.* Por linealidad, $f(s)=\int sg$ para toda simple $s$. Si $h$ es medible y acotada, hay simples $s_k\to h$ uniformemente, y $\|s_k-h\|_p\le\|s_k-h\|_\infty\mu(X)^{1/p}\to0$, de modo que $f(s_k)\to f(h)$; además $\int s_kg\to\int hg$ porque $g\in L^1$. Así $f(h)=\int hg$ para toda $h$ acotada.

*Paso 3: $g\in L^q$ con $\|g\|_q\le\|f\|$.* Si $p=1$, sea $E=\{|g|>\|f\|+\varepsilon\}$ y $h=\mathbb 1_E\operatorname{sgn}g$: $(\|f\|+\varepsilon)\mu(E)\le\int_E|g|=f(h)\le\|f\|\mu(E)$, luego $\mu(E)=0$ para todo $\varepsilon$ y $\|g\|_\infty\le\|f\|$. Si $1<p<\infty$, sea $E_n=\{|g|\le n\}$ y $h_n=\mathbb 1_{E_n}|g|^{q-1}\operatorname{sgn}g$, acotada. Entonces

$$
\int_{E_n}|g|^q=f(h_n)\le\|f\|\,\|h_n\|_p=\|f\|\Big(\int_{E_n}|g|^q\Big)^{1/p},\tag{7.6}
$$

y como $\int_{E_n}|g|^q<\infty$, $\big(\int_{E_n}|g|^q\big)^{1/q}\le\|f\|$. Por convergencia monótona, $\|g\|_q\le\|f\|$.

*Paso 4: cierre.* Las acotadas son densas en $L^p$ si $p<\infty$, y $f$ y $f_g$ son continuas ($|f_g(h)|\le\|g\|_q\|h\|_p$ por Hölder) y coinciden en ellas: $f=f_g$. Y $\|g\|_q\le\|f\|=\|f_g\|\le\|g\|_q$ da la igualdad de normas. Como $f_g$ es lineal e isométrica en $g$, $g$ es única. $\blacksquare$

∎

Para escalares complejos se aplica lo mismo a las partes real e imaginaria. Para $\mu$ solo $\sigma$-finita ($\mathbb R$ con Lebesgue, o el conteo de $\mathbb N$) se agota el espacio con conjuntos de medida finita, y para $\ell^p$ se recupera la sección 2. Dos observaciones:

- La demostración usó $p<\infty$ solo en el paso 4. Para $p=1$ el teorema dice $(L^1)^*=L^\infty$, y el recíproco falla: $(L^\infty)^*$ es estrictamente mayor que $L^1$, igual que $(\ell^\infty)^*\supsetneq\ell^1$ en la sección 5.
- Otro espacio de la galería, $C[a,b]$, tiene un dual del mismo tipo: el **teorema de Riesz-Markov** (*Riesz-Markov-Kakutani*) dice que $C[a,b]^*$ son las medidas de Borel con signo y de variación total (*total variation*: la medida del conjunto, contando los signos en valor absoluto) finita, y la norma de la funcional es esa variación total. Se enuncia sin demostrar: pide construir la medida desde la funcional.

## El dual de ℓ^∞ no es ℓ¹

La sección 2 dejó fuera $p=\infty$, y con razón: $c_{00}$ no es denso en $\ell^\infty$. Su clausura es $c_0$, y la sucesión constante $\mathbb 1=(1,1,1,\dots)$ está a distancia $1$ de cualquier sucesión finita. Cada $y\in\ell^1$ define una funcional sobre $\ell^\infty$, y el dual de $\ell^\infty$ las contiene a todas, y algo más.

**Teorema 7.11** (el dual de ℓ∞ contiene propiamente a ℓ¹). La aplicación $y\mapsto f_y$, $f_y(x)=\sum x_ny_n$, es una isometría de $\ell^1$ en $(\ell^\infty)^*$, y no es sobreyectiva: existe $f\in(\ell^\infty)^*$ con $\|f\|=1$, $f(e_n)=0$ para todo $n$ y $f(\mathbb 1)=1$.

**Demostración · [Teorema 7.11](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-linf).** *Isometría.* Hölder con $p=\infty$, $q=1$ da $|f_y(x)|\le\|x\|_\infty\|y\|_1$, y $x=(\operatorname{sgn}y_n)$ da igualdad: $\|f_y\|=\|y\|_1$.

*Una funcional que no es de ese tipo.* En el subespacio $c\subset\ell^\infty$ de las convergentes, el límite $\lim:c\to\mathbb K$ es lineal con $|\lim x|\le\|x\|_\infty$ y $\lim\mathbb 1=1$, de modo que tiene norma $1$. Por Hahn-Banach ([cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html), versión para normados) se extiende a una $f\in(\ell^\infty)^*$ con $\|f\|=1$. Entonces $f(e_n)=\lim e_n=0$ para todo $n$ y $f(\mathbb 1)=1$.

*No es sobre.* Si $f=f_y$ con $y\in\ell^1$, entonces $y_n=f_y(e_n)=f(e_n)=0$ para todo $n$, o sea $y=0$ y $f=0$, en contradicción con $f(\mathbb 1)=1$. $\blacksquare$

∎

Una funcional como esa, que extiende el límite a todas las sucesiones acotadas, no mira ninguna coordenada: mira «el infinito». Por eso se escapa de $\ell^1$. Los **límites de Banach** (*Banach limits*) del [cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html), que además respetan el desplazamiento, son de esta clase. No tiene una fórmula: su existencia es Hahn-Banach, es decir, el lema de Zorn.

*Diagrama: **Por qué $\ell^1$ no alcanza.** A la izquierda, tres cajas anidadas: $c_0$ (verde) dentro de $c$ (azul) dentro de $\ell^\infty$ (naranja), con $e_n$ y $(1/n)$ en la verde, $\mathbb 1$ en la azul y $(-1)^n$ solo en la naranja. Una flecha «Hahn-Banach» lleva el recuadro «$\lim:c\to\mathbb K$, de norma 1, con $\lim e_n=0$ y $\lim\mathbb 1=1$» al recuadro «extensión $f\in(\ell^\infty)^*$ con $f(e_n)=0$ y $f(\mathbb 1)=1$». Dentro, la contradicción: si $f=f_y$, entonces $y_n=f(e_n)=0$ y $f=0$. Debajo, dos líneas: $(\ell^\infty)^*$ contiene a $\ell^1$, las funcionales que miran coordenadas, y algo más, las que miran el infinito.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-7))

Lo anterior dice que $y\mapsto f_y$ no es sobre. Falta decir que **ningún** isomorfismo entre $\ell^1$ y $(\ell^\infty)^*$ existe, y eso se hace con un invariante, la separabilidad: un espacio es **separable** (*separable*) si tiene un subconjunto denso y numerable, como $\mathbb Q^n$ en $\mathbb R^n$.

**Lema 7.12** (dual separable implica espacio separable). Si $X^*$ es separable, $X$ es separable.

**Demostración · [Lema 7.12](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-sep).** Sea $\{f_n\}$ denso en la esfera unitaria de $X^*$. Por la definición de norma, hay $x_n\in X$ con $\|x_n\|=1$ y $|f_n(x_n)|>\tfrac12$. Sea $M$ la clausura del subespacio generado por los $x_n$. Si $M\ne X$, hay $f\in X^*$ con $\|f\|=1$ y $f|_M=0$: se toma $x_0\notin M$ y $d=\operatorname{dist}(x_0,M)>0$, se define $f(m+tx_0)=td$ en $M\oplus\mathbb Kx_0$, que cumple $|f|\le\|\cdot\|$ porque $\|m+tx_0\|=|t|\,\|x_0+m/t\|\ge|t|d$, se extiende por Hahn-Banach y se normaliza. Elige $n$ con $\|f-f_n\|<\tfrac14$. Como $f(x_n)=0$, $|f_n(x_n)|=|(f_n-f)(x_n)|<\tfrac14$, que contradice $|f_n(x_n)|>\tfrac12$. Así $M=X$, y las combinaciones lineales de los $x_n$ con coeficientes racionales (numerables) son densas. $\blacksquare$

∎

**Corolario 7.13** (ℓ¹ no es el dual de ℓ∞, ni siquiera salvo isomorfismo). $\ell^\infty$ no es separable, así que $(\ell^\infty)^*$ no es separable y no es isomorfo a $\ell^1$, que sí lo es.

**Demostración · [Corolario 7.13](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-linf-no-l1).** Para $A\subseteq\mathbb N$, $\mathbb 1_A\in\ell^\infty$, y $\|\mathbb 1_A-\mathbb 1_B\|_\infty=1$ si $A\ne B$. Las bolas $B(\mathbb 1_A,\tfrac12)$ son disjuntas y hay tantas como subconjuntos de $\mathbb N$, una cantidad no numerable; un conjunto denso tiene un punto en cada una. Luego $\ell^\infty$ no es separable. Si $(\ell^\infty)^*$ fuera separable, el [Lema 7.12](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-sep) daría $\ell^\infty$ separable; no lo es. $\ell^1$ es separable (las sucesiones finitas con coeficientes racionales son densas), y un isomorfismo lineal continuo conserva la separabilidad. $\blacksquare$

∎

Con esto se tiene el método. La figura lo resume como un diagrama de flujo: es el procedimiento que se siguió para $\ell^p$, $c_0$, $c$ y $L^p$, y la casilla de la densidad es la que $\ell^\infty$ no pasa.

*Diagrama: **Cómo calcular el dual de un espacio.** Cuatro casillas en columna: «propón el candidato $Y$ y la fórmula $f_y$», «¿está bien definida y es continua? una cota (Hölder)», «¿se alcanza la cota? busca el $x$ de norma $1$: signos y potencias $q-1$», «dada $f$, lee sus coordenadas $y_n=f(e_n)$ o $\nu(E)=f(\mathbb 1_E)$ y prueba que $y\in Y$ con truncados». Después un rombo: «¿hay un subespacio denso donde $f$ y $f_y$ coinciden?». Rama «sí»: «$X^*=Y$ isométricamente» ($\ell^p$ con $p<\infty$, $c_0$, $c$, $L^p$ con $p<\infty$). Rama «no»: «aparecen funcionales de más: $\ell^\infty$, los límites de Banach».* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-8))

## El bidual, la inyección canónica y los espacios reflexivos

Como $X^*$ es un espacio normado, tiene a su vez un dual, el **bidual** (*bidual*) $X^{**}=(X^*)^*$, y es de Banach. Cada vector $x\in X$ actúa sobre $X^*$ evaluando: $f\mapsto f(x)$. Es una funcional sobre $X^*$, acotada por $\|x\|$.

**Definición 7.14** (la inyección canónica J). La **inyección canónica** (*canonical embedding*) $J:X\to X^{**}$ es

$$
(Jx)(f)=f(x),\qquad x\in X,\ f\in X^*.\tag{7.7}
$$

El espacio $X$ es **reflexivo** (*reflexive*) si $J$ es sobreyectiva, es decir, si $X^{**}=J(X)$.

**Proposición 7.15** (J es una isometría). $J$ es lineal y $\|Jx\|=\|x\|$ para todo $x$. En particular es inyectiva, y $J(X)$ es una copia de $X$ dentro de $X^{**}$.

**Demostración · [Proposición 7.15](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-J-isometria).** Linealidad: $(J(x+\lambda z))(f)=f(x)+\lambda f(z)$. Cota: $|(Jx)(f)|=|f(x)|\le\|f\|\|x\|$, luego $\|Jx\|\le\|x\|$. Igualdad: para $x\ne0$, Hahn-Banach ([cap. 4](https://aaramirez.github.io/mate-analisis-funcional/04-hahn-banach.html)) da $f\in X^*$ con $\|f\|=1$ y $f(x)=\|x\|$; entonces $\|Jx\|\ge|(Jx)(f)|=\|x\|$. $\blacksquare$

∎

Hay dos consecuencias inmediatas. Si $X$ es reflexivo, $X\cong X^{**}$ es de Banach, así que **un reflexivo es completo**. Y si $\dim X=n$, $\dim X^*=n$ y $\dim X^{**}=n$: $J$ es inyectiva entre dos espacios de la misma dimensión finita, luego sobre. **Todo espacio de dimensión finita es reflexivo**: el dual del dual de $\mathbb R^n$ es $\mathbb R^n$.

*Diagrama: **La inyección canónica y dos torres de duales.** Arriba, un recuadro con la definición $(Jx)(f)=f(x)$, la isometría $\|Jx\|=\|x\|$ (Hahn-Banach) y «reflexivo si y solo si $J$ es sobre». Abajo, dos filas de tres cajas con flechas de dualidad. La primera, $\ell^p\to\ell^q\to\ell^p$, con un arco verde «$J$ = identidad: reflexivo». La segunda, $c_0\to\ell^1\to\ell^\infty$, con un arco naranja «$J$ = inclusión $c_0\subset\ell^\infty$: no es sobre». Debajo, la sucesión constante $\mathbb 1$ como elemento que sobra.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-9))

Dos de los espacios de la galería se resuelven ya con los teoremas de este capítulo, uno de cada lado.

**Teorema 7.16** (ℓᵖ es reflexivo si 1 < p < ∞). Para $1<p<\infty$, $J:\ell^p\to(\ell^p)^{**}$ es sobreyectiva. El mismo argumento, con el teorema de Riesz, da la reflexividad de $L^p$.

**Demostración · [Teorema 7.16](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-lp-reflexivo).** Sea $\xi\in(\ell^p)^{**}$. Se define $g:\ell^q\to\mathbb K$ por $g(y)=\xi(f_y)$, donde $f_y\in(\ell^p)^*$ es la funcional del [Teorema 7.5](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-lp). Es lineal y $|g(y)|\le\|\xi\|\|f_y\|=\|\xi\|\|y\|_q$: $g\in(\ell^q)^*$. Como $1<q<\infty$, el mismo teorema aplicado a $q$ da $x\in\ell^p$ con $g(y)=\sum x_ny_n$ para todo $y$. Entonces, para todo $y$,

$$
\xi(f_y)=\sum x_ny_n=f_y(x)=(Jx)(f_y).\tag{7.8}
$$

Como todas las funcionales de $\ell^p$ son de la forma $f_y$, $\xi=Jx$. $\blacksquare$

∎

Del otro lado quedan los que no son reflexivos, donde el bidual es estrictamente mayor.

**Proposición 7.17** (ℓ¹ y c₀ no son reflexivos). Ni $\ell^1$ ni $c_0$ son reflexivos.

**Demostración · [Proposición 7.17](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-no-reflexivos).** *$c_0$.* Por el [Teorema 7.7](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-c0), $c_0^*=\ell^1$, y por la sección 2, $(\ell^1)^*=\ell^\infty$ con $z\in\ell^\infty$ actuando por $y\mapsto\sum z_ny_n$. Para $x\in c_0$, $(Jx)(f_y)=f_y(x)=\sum x_ny_n$: bajo estas identificaciones $Jx$ es la propia sucesión $x\in\ell^\infty$. Así $J(c_0)=c_0\subsetneq\ell^\infty=c_0^{**}$: la constante $\mathbb 1$ no es de la forma $Jx$.

*$\ell^1$.* Es separable, y su dual $(\ell^1)^*=\ell^\infty$ no lo es (corolario de la sección 5). Si $\ell^1$ fuera reflexivo, $(\ell^1)^{**}\cong\ell^1$ sería separable, y el [Lema 7.12](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-sep) aplicado a $X=(\ell^1)^*$ daría $(\ell^1)^*$ separable: contradicción. $\blacksquare$

∎

Tampoco son reflexivos $\ell^\infty$, $c$, $L^1$, $L^\infty$ ni $C[0,1]$. Para $c$ y $L^1$ vale el mismo tipo de argumento, y la prueba general es una caracterización por compacidad débil que se verá en el [cap. 9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html); mientras tanto, el mapa de los espacios los marca. El laboratorio muestra, para cada espacio, la cadena $X\to X^*\to X^{**}$ y el comportamiento de $J$.

> **Laboratorio interactivo: Mapa de dualidades: toca un espacio y la página muestra su dual, si es reflexivo y si es separable**
>
> Toca uno de los nueve espacios (por defecto $c_0$). La cadena de tres cajas es $X\to X^*\to X^{**}$ y el arco punteado es $J$: verde si es sobre, naranja si no. Para $\ell^p$ y $L^p$ mueve $p$ y mira cómo cambia $q$. La lectura nombra el dual y el bidual y da la razón: separabilidad del dual, la inclusión $c_0\subset\ell^\infty$, los límites de Banach. Sirve de repaso de las secciones 2 a 5.
>
> Cada botón es un espacio de la lista; el borde verde marca los reflexivos y el naranja los que no lo son. La flecha punteada es la inyección canónica J: X → X**.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-lab-3

*Diagrama: **Tabla visual de los duales.** Nueve filas, una por espacio, y cinco columnas: espacio, dual, reflexivo (verde o naranja), separable (verde o naranja) y dónde se ve. $\ell^1$: dual $\ell^\infty$, no reflexivo, separable. $\ell^p$ con $1<p<\infty$: $\ell^q$, reflexivo, separable. $c_0$ y $c$: $\ell^1$, no reflexivos, separables. $\ell^\infty$: $\mathrm{ba}(\mathbb N)\supsetneq\ell^1$, no reflexivo, no separable. $L^1$: $L^\infty$, no reflexivo, separable. $L^p$: $L^q$, reflexivo, separable. $L^\infty$: medidas aditivas $\supsetneq L^1$, no reflexivo, no separable. $C[0,1]$: medidas con signo, no reflexivo, separable. Debajo: un separable con dual no separable no puede ser reflexivo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-diagrama-10))

La definición de reflexivo exige que $J$, y no cualquier isomorfismo, sea sobre. La distinción no es un detalle:

**Observación 7.18** (isométrico a su bidual no es reflexivo). R. C. James construyó en 1951 un espacio de Banach isométricamente isomorfo a su bidual, pero no por $J$: $J(X)$ tiene codimensión $1$ en $X^{**}$. Es el ejemplo de que «$X\cong X^{**}$» no basta para ser reflexivo. Por eso la definición pide que *la inyección canónica* sea sobre.

> **Laboratorio interactivo: La inyección en el bidual: en ℝ² con la norma que eliges, mira la bola dual y el vector x actuando como funcional sobre ella, con ‖x‖ calculado como máximo sobre esa bola**
>
> Arrastra el vector $x$ en el plano de la izquierda (con el dedo o con los deslizadores) y elige la norma $p$. A la derecha está la bola unitaria del dual, de exponente $q$, con las rectas $f(x)=c$ paralelas entre sí: $x$ actúa sobre el dual como la funcional $f\mapsto f(x)$. La recta verde es la de valor máximo, tangente a la bola dual en $f^*$, y su valor es $\|x\|$. Con $p=2$ y $x=(3,-1)$ da $\sqrt{10}=3{,}162278$. Si la bola dual tiene un lado plano ($p=1$ o $p=\infty$), $f^*$ puede no ser única.
>
> Mover x en X cambia el reparto de rectas en X*: x es la funcional f ↦ f(x) sobre el dual. Su valor máximo sobre la bola dual es ‖x‖.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#07-lab-4

> **En la práctica.** **La norma dual ya está en el código que usas.** En el aprendizaje automático, el **lasso** penaliza con la norma $\ell^1$ y su norma dual es $\ell^\infty$: con datos centrados, el menor parámetro de regularización que anula todos los coeficientes es $\|X^\top y\|_\infty$ dividido por el número de datos, que es el valor de `alpha` por encima del cual `Lasso` de `scikit-learn` devuelve solo ceros. En NumPy, `numpy.linalg.norm(x, ord=p)` calcula las normas $p$ de este capítulo, con `ord=1`, `ord=2` y `ord=numpy.inf`, y el par $(p,q)$ es el que intercambia la regularización por la restricción. En ecuaciones en derivadas parciales, los métodos de elementos finitos (FEniCS, deal.II) plantean el problema en forma débil: el lado derecho es un elemento del dual del espacio de funciones de prueba, y el delta de Dirac, que no es una función, es una funcional continua sobre $C$. En mecánica cuántica, los «bras» $\langle\varphi|$ son elementos del dual de $L^2$ (que, por Riesz-Fréchet del [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html), es $L^2$ mismo). Y el asistente de demostración Lean, en su biblioteca mathlib, llama `StrongDual` al dual topológico y define la inyección canónica `NormedSpace.inclusionInDoubleDual`, con el teorema `NormedSpace.inclusionInDoubleDual_norm_eq`: que $J$ conserva la norma.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Sea $f(x)=x_1+2x_2-x_3$ en $\mathbb R^3$. Calcula $\|f\|$ cuando $\mathbb R^3$ tiene la norma $\ell^1$, la $\ell^2$ y la $\ell^\infty$.

**Pista.** $f=f_y$ con $y=(1,2,-1)$. Con la norma $p$ en $x$, la norma de $f$ es $\|y\|_q$.

**Solución.** Con $\ell^1$ ($q=\infty$): $\|y\|_\infty=2$. Con $\ell^2$ ($q=2$): $\sqrt{1+4+1}=\sqrt6=2{,}449490$. Con $\ell^\infty$ ($q=1$): $|1|+|2|+|-1|=4$. Se alcanzan en $x=(0,1,0)$, en $x=y/\|y\|_2$ y en $x=(1,1,-1)$.

**Ejercicio 7.2** ★☆☆. Sea $y=(1/n)_{n\ge1}$. ¿Para qué $p\in[1,\infty)$ es $f_y(x)=\sum x_n/n$ una funcional continua en $\ell^p$? Calcula $\|f_y\|$ para $p=2$ y $p=1$. ¿Y en $c_0$?

**Pista.** $y\in\ell^q$ para todo $q>1$, y $y\in\ell^\infty$; pero $y\notin\ell^1$. Para $c_0$, prueba $x_n=1/\ln(n+1)$.

**Solución.** $f_y$ es continua en $\ell^p$ si y solo si $y\in\ell^q$, y $(1/n)\in\ell^q$ para todo $q>1$, es decir, para todo $p<\infty$. Con $p=2$, $\|f_y\|=\|y\|_2=\pi/\sqrt6=1{,}282550$; con $p=1$, $\|f_y\|=\|y\|_\infty=1$. En $c_0$ el dual es $\ell^1$ y $y\notin\ell^1$: $f_y$ ni siquiera converge, porque $x_n=1/\ln(n+1)\to0$ pero $\sum\dfrac1{n\ln(n+1)}$ diverge (comparación con $\int\frac{dt}{t\ln t}=\ln\ln t$). El mismo $y$ da una funcional en $\ell^2$ y ninguna en $c_0$.

**Ejercicio 7.3** ★★☆. En $c$ sea $f(x)=x_1-\lim x$. Halla el $y\in\ell^1$ con $f=g_y$ ([(7.4)](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#eq:af07-gy)) y calcula $\|f\|$.

**Pista.** $y_{n+1}=f(e_n)$ y $y_1=f(\mathbb 1)-\sum f(e_n)$.

**Solución.** $f(e_1)=1-0=1$, $f(e_n)=0$ si $n\ge2$ y $f(\mathbb 1)=1-1=0$. Entonces $y_2=1$, $y_{n+1}=0$ para $n\ge2$ e $y_1=0-1=-1$: $y=(-1,1,0,0,\dots)$ y $g_y(x)=-\lim x+x_1=f(x)$. Así $\|f\|=\|y\|_1=2$, que se alcanza en $x=(-1,1,1,1,\dots)\in c$: $f(x)=-1-1=-2$.

**Ejercicio 7.4** ★★☆. En $\ell^1$ sea $y_n=1-1/n$, que está en $\ell^\infty$. Demuestra que $\|f_y\|=1$ y que no hay $x\in\ell^1$ con $\|x\|_1=1$ y $|f_y(x)|=1$. ¿Qué pasa en $\ell^p$ con $1<p<\infty$?

**Pista.** $\|f_y\|=\|y\|_\infty=\sup|y_n|=1$. Para $x\ne0$, $|f_y(x)|\le\sum|x_n|(1-1/n)$.

**Solución.** $\|f_y\|=\sup|y_n|=1$, no alcanzado por ningún $n$. Si $\|x\|_1=1$, $|f_y(x)|\le\sum|x_n|(1-1/n)<\sum|x_n|=1$, porque algún $x_n\ne0$ y $1-1/n<1$. La funcional no alcanza su norma. En $\ell^p$ con $1<p<\infty$ toda funcional la alcanza, en el $x^*$ de la demostración del [Teorema 7.5](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-dual-lp).

**Ejercicio 7.5** ★★☆. Demuestra directamente, sin separabilidad, que $\ell^1$ no es reflexivo: exhibe un elemento de $(\ell^1)^{**}$ que no es de la forma $Jx$.

**Pista.** $(\ell^1)^*=\ell^\infty$. Usa la funcional $f\in(\ell^\infty)^*$ del [Teorema 7.11](https://aaramirez.github.io/mate-analisis-funcional/07-el-espacio-dual.html#af07-linf) y evalúa en los $e_n\in\ell^\infty$.

**Solución.** Sea $f\in(\ell^\infty)^*=(\ell^1)^{**}$ con $f(e_n)=0$ y $f(\mathbb 1)=1$. Si $f=Jx$ con $x\in\ell^1$, entonces para todo $z\in\ell^\infty$, $f(z)=(Jx)(z)=\sum x_nz_n$. Con $z=e_n$, $0=f(e_n)=x_n$ para todo $n$, así que $x=0$ y $f=0$, pero $f(\mathbb 1)=1$. Absurdo.

**Ejercicio 7.6** ★★★. Sea $M\subset X$ un subespacio cerrado. Demuestra que $(X/M)^*$ es isométricamente isomorfo al anulador (*annihilator*) $M^\perp=\{f\in X^*:\ f|_M=0\}$.

**Pista.** Sea $\pi:X\to X/M$ la proyección. Manda $f\in(X/M)^*$ a $f\circ\pi$. Para la sobreyectividad, una $g\in M^\perp$ define $f([x])=g(x)$.

**Solución.** Sea $\Phi(f)=f\circ\pi$. Como $\|\pi\|\le1$, $\|f\circ\pi\|\le\|f\|$, y se anula en $M$. Recíprocamente, si $\|[x]\|<1$ hay un representante con $\|x\|<1$, y $|f([x])|=|(f\circ\pi)(x)|\le\|f\circ\pi\|$; tomando el supremo, $\|f\|\le\|f\circ\pi\|$. Luego $\Phi$ es una isometría. Es sobre: dada $g\in M^\perp$, $f([x])=g(x)$ está bien definida (si $x-x'\in M$, $g(x)=g(x')$), es lineal y $|f([x])|=|g(x+m)|\le\|g\|\|x+m\|$ para todo $m\in M$; el ínfimo en $m$ da $|f([x])|\le\|g\|\|[x]\|$. Así $f\in(X/M)^*$ con $\Phi(f)=g$.

**Ejercicio 7.7** ★☆☆. Demuestra que $\mathbb R^n$ con cualquier norma es reflexivo.

**Pista.** Dimensiones: $\dim X=\dim X^*=\dim X^{**}$.

**Solución.** Toda lineal sobre $\mathbb R^n$ es continua ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)), así que $X^*$ es el dual algebraico, de dimensión $n$, y lo mismo $X^{**}$. $J$ es inyectiva (isometría) entre espacios de dimensión $n$, luego sobreyectiva.

**Ejercicio 7.8** ★★☆. Sea $f(g)=\int_0^1x\,g(x)\,dx$. Calcula $\|f\|$ como funcional en $C[0,1]$ con el supremo, en $L^2[0,1]$ y en $L^1[0,1]$.

**Pista.** En $C[0,1]$ pesa $\int_0^1x\,dx$; en $L^2$, la norma de $x$ en $L^2$; en $L^1$, el supremo de $x$.

**Solución.** En $C[0,1]$: $|f(g)|\le\|g\|_\infty\int_0^1x\,dx=\tfrac12\|g\|_\infty$, con igualdad en $g=1$: $\|f\|=\tfrac12$ (la variación total de la medida $x\,dx$). En $L^2$, por Riesz, $\|f\|=\|x\|_{L^2}=\big(\int_0^1x^2\big)^{1/2}=1/\sqrt3=0{,}577350$. En $L^1$, $\|f\|=\|x\|_{L^\infty}=1$. Tres normas para la misma $g\mapsto\int xg$: $0{,}5<0{,}5774<1$.

## Con la IA

### Prompt para la IA: Ponme a prueba con duales

```
Elige un espacio de sucesiones o de funciones (por ejemplo ℓ de exponente 3/2, c₀, c, L⁴[0,1] o ℓ¹) y pídeme su dual. Yo propondré el candidato y la fórmula de la funcional, y tú me pides, en este orden, la cota, el vector que alcanza la norma, la lectura de las coordenadas de una funcional arbitraria y el subespacio denso donde coinciden. Si mi respuesta falla en la densidad, dime qué funcional de más aparece.
```

### Prompt para la IA: Revisa mi demostración de que un espacio no es reflexivo

```
Te voy a pasar una demostración de que ℓ¹, c₀ o C[0,1] no es reflexivo. Comprueba que identifica bien el dual X* y el bidual X**, que diga cuál es la inyección J bajo esas identificaciones y que exhiba un elemento del bidual fuera de J(X) (o un invariante, como la separabilidad, que lo impida). Señala el primer paso que no se justifica, sin darme la demostración correcta.
```

## La idea clave

El dual topológico $X^*$ es el espacio de las reglas lineales y continuas que miden los vectores, y es siempre de Banach. Se calcula espacio por espacio con el mismo método: una cota (Hölder), el vector que la alcanza, la lectura de las coordenadas de una funcional y un subespacio denso donde coincide con el candidato. Así $(\ell^p)^*=\ell^q$ y $(L^p)^*=L^q$ para $p<\infty$, $c_0^*=c^*=\ell^1$, y falla en $\ell^\infty$, donde el dual contiene a $\ell^1$ y los límites de Banach. La inyección $J:X\to X^{**}$ es siempre una isometría, y los espacios donde es sobre son los reflexivos: $\ell^p$ y $L^p$ con $1<p<\infty$ lo son, $\ell^1$, $c_0$ y $\ell^\infty$ no. **Cada espacio se entiende por sus funcionales continuas: el dual es la otra mitad del espacio.**

## Pruébate

### Pruébate

- **¿Cuándo una funcional lineal no nula es continua, en términos de su núcleo?**
  Respuesta: Cuando su núcleo es cerrado.
- **¿Quién es el dual de $\ell^p$ si $1<p<\infty$, y quién el de $\ell^1$?**
  Respuesta: $\ell^q$ con $\tfrac1p+\tfrac1q=1$, y $\ell^\infty$.
- **¿Qué vector alcanza la norma de $f_y$ en $\ell^p$?**
  Respuesta: $x_n=|y_n|^{q-1}\operatorname{sgn}y_n$, dividido por su norma $p$ (para $1<p<\infty$).
- **¿Por qué el dual de $c_0$ es $\ell^1$ y no $\ell^\infty$?**
  Respuesta: Porque las sucesiones de signos truncadas están en $c_0$ y dan $\sum|y_n|\le\|f\|$; hace falta $y\in\ell^1$.
- **¿Qué sale mal en $\ell^\infty$ con la demostración de $\ell^p$?**
  Respuesta: Que las sucesiones finitas no son densas, así que una $f$ puede anularse en todos los $e_n$ y no ser cero: el límite de Banach.
- **¿Qué es la inyección canónica y cuándo es sobreyectiva?**
  Respuesta: $(Jx)(f)=f(x)$, siempre isométrica; es sobre exactamente en los espacios reflexivos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es $\mathrm{ba}(\mathbb N)$, el espacio de las medidas finitamente aditivas, y por qué contiene a los límites de Banach?
   Pista: busca «ba(N) finitely additive measures dual of l infinity».
2. ¿Qué es un ultrafiltro y cómo se obtiene con él un límite de Banach?
   Pista: busca «ultrafilter Banach limit».
3. ¿Qué es una medida regular, y cómo se enuncia el teorema de Riesz-Markov para un espacio compacto de Hausdorff cualquiera y no solo para $[a,b]$?
   Pista: busca «Riesz-Markov-Kakutani representation theorem».
4. ¿Cómo se define el espacio de James con sucesiones de variación cuadrática acotada?
   Pista: busca «James space quadratic variation sequences».
5. ¿Qué es un espacio predual y cómo se prueba que $c_0$ no es el dual de ningún espacio?
   Pista: busca «predual Banach space c_0 not a dual space».

## Para saber más

### Para saber más

- [Dual space](https://en.wikipedia.org/wiki/Dual_space) · el dual algebraico y el topológico, en inglés
- [Reflexive space](https://en.wikipedia.org/wiki/Reflexive_space) · los espacios reflexivos y sus ejemplos, en inglés
- [Riesz representation theorem](https://en.wikipedia.org/wiki/Riesz_representation_theorem) · los teoremas de Riesz para Hilbert, para L^p y para medidas, en inglés
- [Banach limit](https://en.wikipedia.org/wiki/Banach_limit) · el límite de Banach y su dependencia de Hahn-Banach, en inglés
- [Lp space](https://en.wikipedia.org/wiki/Lp_space) · los espacios \ell^p y L^p y sus duales, en inglés
- [numpy.linalg.norm](https://numpy.org/doc/stable/reference/generated/numpy.linalg.norm.html) · las normas de vector con ord, en inglés
- [sklearn.linear_model.Lasso](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Lasso.html) · el lasso, regularización con la norma \ell^1, en inglés
- [Mathlib: Analysis.Normed.Module.DoubleDual](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Analysis/Normed/Module/DoubleDual.html) · la inyección en el bidual formalizada en Lean, en inglés
