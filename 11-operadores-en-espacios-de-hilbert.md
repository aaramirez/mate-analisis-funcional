---
titulo: "Operadores acotados en espacios de Hilbert"
curso: "Análisis funcional"
posicion: "Capítulo 11 de 11"
url: https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Operadores acotados en espacios de Hilbert

*En un espacio de Hilbert cada operador tiene un compañero, el adjunto, que mira la misma relación desde el otro lado, como la traspuesta conjugada de una matriz. Con él se separan las clases que importan (hermíticos, normales, unitarios, proyecciones), se comparan tres maneras de decir que una sucesión de operadores converge (en norma, fuerte y débil) y se ve que el espectro es más que los valores propios: el desplazamiento derecho tiene un disco entero de espectro sin un solo valor propio. Los operadores compactos son los que se parecen a una matriz, y su teorema espectral dice que un compacto autoadjunto se diagonaliza en una base ortonormal, como una matriz simétrica. Se demuestra completo y se usa con el operador integral de núcleo min(x, y), cuyos valores propios salen en el papel y en la pantalla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una matriz simétrica real se diagonaliza: hay una base ortonormal de vectores propios y, en ella, la matriz solo estira cada eje. Aquí se busca en dimensión infinita. No vale para todos los operadores (el desplazamiento derecho $S$ y la multiplicación por $x$ no tienen ni un valor propio), pero sí para los **compactos autoadjuntos** (*compact self-adjoint operators*), y la demostración usa la geometría del [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html), la compacidad del [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html) y, más adelante, Banach-Steinhaus del [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html).

Sea $H$ un espacio de Hilbert **complejo**, con producto interno lineal en la primera variable y conjugado-lineal en la segunda, como en el [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html). $L(H)=L(H,H)$ es el espacio de operadores acotados con la norma de operador ([cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)). Para los autoadjuntos todo vale también en el caso real.

## El operador adjunto y sus propiedades

> **Imagínalo así.** Piensa en una conversación entre dos personas, $x$ e $y$, con un traductor $T$ en medio. Que $Tx$ «coincida» con $y$ es una relación entre los dos. El adjunto $T^*$ es el traductor que da la misma relación cuando se la mira desde $y$: el grado de coincidencia entre $Tx$ e $y$ es el mismo que entre $x$ y $T^*y$. En una matriz compleja, $T^*$ es la traspuesta conjugada.

**Teorema 11.1** (existencia del adjunto). Para cada $T\in L(H)$ existe un único $T^*\in L(H)$, el **adjunto** (*adjoint*) de $T$, tal que

$$
\langle Tx,y\rangle=\langle x,T^*y\rangle\qquad\text{para todo }x,y\in H .\tag{11.1}
$$

Además $\|T^*\|\le\|T\|$.

**Demostración · [Teorema 11.1](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-adjunto).** Fija $y\in H$. La función $x\mapsto\langle Tx,y\rangle$ es lineal y $|\langle Tx,y\rangle|\le\|T\|\|y\|\|x\|$ por Cauchy-Schwarz, así que es una funcional acotada de norma a lo más $\|T\|\|y\|$. Por el teorema de Riesz-Fréchet del [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html) hay un único vector $z$ con $\langle Tx,y\rangle=\langle x,z\rangle$ para todo $x$, y $\|z\|\le\|T\|\|y\|$. Se define $T^*y=z$.

Es lineal: $\langle x,T^*(\alpha y+\beta y')\rangle=\langle Tx,\alpha y+\beta y'\rangle=\bar\alpha\langle Tx,y\rangle+\bar\beta\langle Tx,y'\rangle=\langle x,\alpha T^*y+\beta T^*y'\rangle$ para todo $x$. $\blacksquare$

∎

**Observación 11.2** (La galería). Las piezas de la galería viven ahora en $\ell^2$ y $L^2[0,1]$: los desplazamientos $S$ y $T$, la multiplicación $M_x$, la diagonal $D_\lambda$ con $\lambda_n=1/n$, el operador $K$ de núcleo integral (*integral kernel*) $\min(x,y)$ y el de Volterra $V$ (todos del [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)), y los proyectores $P_N(x)=(x_1,\dots,x_N,0,\dots)$ que anticipó el [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html).

El adjunto se comporta como la traspuesta conjugada, y además cierra la cuenta de dos subespacios.

**Proposición 11.3** (propiedades del adjunto). Para $S,T\in L(H)$ y $\alpha,\beta\in\mathbb C$:

- (a) $(\alpha S+\beta T)^*=\bar\alpha S^*+\bar\beta T^*$ y $(ST)^*=T^*S^*$;
- (b) $T^{**}=T$ y $\|T^*\|=\|T\|$;
- (c) $\|T^*T\|=\|T\|^2$;
- (d) $\ker T^*=(\operatorname{im}T)^\perp$ y $\overline{\operatorname{im}T}=(\ker T^*)^\perp$;
- (e) $T$ es invertible en $L(H)$ si y solo si $T^*$ lo es, y entonces $(T^*)^{-1}=(T^{-1})^*$.

**Demostración · [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto).** (a) $\langle STx,y\rangle=\langle Tx,S^*y\rangle=\langle x,T^*S^*y\rangle$, y la linealidad conjugada sale igual que en la demostración anterior.

(b) $\langle T^*x,y\rangle=\overline{\langle y,T^*x\rangle}=\overline{\langle Ty,x\rangle}=\langle x,Ty\rangle$ dice que $(T^*)^*=T$. Entonces $\|T\|=\|T^{**}\|\le\|T^*\|\le\|T\|$.

(c) $\|T^*T\|\le\|T^*\|\|T\|=\|T\|^2$. Y $\|Tx\|^2=\langle T^*Tx,x\rangle\le\|T^*T\|\|x\|^2$, de donde $\|T\|^2\le\|T^*T\|$.

(d) $y\in\ker T^*$ si y solo si $\langle x,T^*y\rangle=\langle Tx,y\rangle=0$ para todo $x$, es decir, $y\perp\operatorname{im}T$. Al tomar ortogonales y usar $(M^\perp)^\perp=\overline M$ (que sale de $H=\overline M\oplus M^\perp$, [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html)) sale la segunda igualdad.

(e) Si $TU=UT=I$, entonces $U^*T^*=T^*U^*=I$ por (a). La recíproca sigue de $T^{**}=T$. $\blacksquare$

∎

La parte (d) es la igualdad $\operatorname{im}A=(\ker A^*)^\perp$ de la dimensión finita, con una clausura: en dimensión infinita la imagen puede no ser cerrada.

*Diagrama: **El adjunto y los dos subespacios.** A la izquierda, el cuadro de la definición: $x$ va a $Tx$ por $T$, $y$ va a $T^*y$ por $T^*$, y el mismo número $\langle Tx,y\rangle=\langle x,T^*y\rangle$ une los dos pares. A la derecha, el espacio $H$ descompuesto dos veces: arriba, $H=\overline{\operatorname{im}T}\oplus\ker T^*$; abajo, $H=\overline{\operatorname{im}T^*}\oplus\ker T$, con las flechas de $T$ y de $T^*$ entre las partes.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-1))

Calcular un adjunto es buscar el operador que pasa de un lado al otro del producto interno.

**Proposición 11.4** (adjuntos de la galería). En $\ell^2$: $S^*=T$ y $T^*=S$, $D_\lambda^*=D_{\bar\lambda}$. En $L^2[0,1]$: $M_g^*=M_{\bar g}$; si $(Kf)(x)=\int_0^1k(x,y)f(y)\,dy$ con $k\in L^2([0,1]^2)$, entonces $K^*$ tiene núcleo integral $\overline{k(y,x)}$. En particular, $K$ de núcleo integral $\min(x,y)$ cumple $K^*=K$ y $V^*g(y)=\int_y^1g(x)\,dx$.

**Demostración · [Proposición 11.4](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-adjuntos-galeria).** $\langle Sx,y\rangle=\sum_{n\ge1}x_n\overline{y_{n+1}}=\langle x,Ty\rangle$, así que $S^*=T$, y entonces $T^*=(S^*)^*=S$ por la parte (b). Para la diagonal, $\langle D_\lambda x,y\rangle=\sum\lambda_nx_n\bar y_n=\sum x_n\overline{\bar\lambda_ny_n}$. Para $M_g$, $\int gf\bar h=\int f\,\overline{\bar gh}$. Para el núcleo, por Fubini,

$$
\langle Kf,h\rangle=\iint k(x,y)f(y)\overline{h(x)}\,dy\,dx=\int f(y)\,\overline{\Big(\int\overline{k(x,y)}\,h(x)\,dx\Big)}\,dy .
$$

Con $k=\min(x,y)$, real y simétrico, $K^*=K$. El núcleo de $V$ es $\mathbb 1_{y\le x}$, y su traspuesto conjugado, $\mathbb 1_{x\le y}$, da $V^*g(y)=\int_y^1g$. $\blacksquare$

∎

Una relación que usaremos: $VV^*=K$. En efecto, $(VV^*g)(x)=\int_0^x\!\int_y^1g(t)\,dt\,dy=\int_0^1g(t)\min(x,t)\,dt$, porque para cada $t$ el conjunto de $y$ con $y\le x$ e $y\le t$ mide $\min(x,t)$.

## Operadores hermíticos, normales, unitarios y proyecciones ortogonales

El adjunto sirve para clasificar. Cada clase es una propiedad de $T$ frente a $T^*$.

**Definición 11.5** (clases de operadores). Un $T\in L(H)$ es **autoadjunto** o **hermítico** (*Hermitian*) si $T=T^*$; **normal** (*normal*) si $TT^*=T^*T$; **unitario** (*unitary*) si $T^*T=TT^*=I$; y es una **proyección ortogonal** (*orthogonal projection*) si $T=T^2=T^*$.

Todo autoadjunto y todo unitario es normal. En matrices son las hermíticas, las unitarias y las que cumplen $A^2=A=A^*$.

**Lema 11.6** (polarización). Si $S\in L(H)$ y $\langle Sx,x\rangle=0$ para todo $x$, entonces $S=0$. Esto es falso en un espacio real.

**Demostración · [Lema 11.6](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-polarizacion).** Es la identidad de polarización (*polarization identity*) del [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html). Desarrolla $0=\langle S(x+y),x+y\rangle=\langle Sx,y\rangle+\langle Sy,x\rangle$. Cambia $y$ por $iy$: $-i\langle Sx,y\rangle+i\langle Sy,x\rangle=0$. Las dos ecuaciones dan $\langle Sx,y\rangle=0$ para todo $x,y$, y con $y=Sx$ queda $Sx=0$. En $\mathbb R^2$ la rotación de $90^\circ$ cumple $\langle Sx,x\rangle=0$ y no es cero: la segunda ecuación no existe sin $i$. $\blacksquare$

∎

**Proposición 11.7** (caracterizaciones)

- (a) $T$ es autoadjunto si y solo si $\langle Tx,x\rangle\in\mathbb R$ para todo $x$.
- (b) $T$ es normal si y solo si $\|Tx\|=\|T^*x\|$ para todo $x$.
- (c) $U$ es unitario si y solo si es sobreyectivo y $\langle Ux,Uy\rangle=\langle x,y\rangle$ para todo $x,y$ (una isometría, *isometry*, que además es sobre).
- (d) $P$ es la proyección ortogonal sobre un subespacio cerrado $M$ (es decir, $Px$ es el punto de $M$ más cercano a $x$) si y solo si $P=P^2=P^*$; entonces $M=\operatorname{im}P$ y $\|P\|\le1$.

**Demostración · [Proposición 11.7](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-carac).** (a) Si $T=T^*$, $\langle Tx,x\rangle=\langle x,Tx\rangle=\overline{\langle Tx,x\rangle}$ es real. Recíprocamente, $\langle(T-T^*)x,x\rangle=\langle Tx,x\rangle-\overline{\langle Tx,x\rangle}=0$ y el [Lema 11.6](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-polarizacion) da $T=T^*$.

(b) $\|Tx\|^2-\|T^*x\|^2=\langle(T^*T-TT^*)x,x\rangle$, y $T^*T-TT^*$ se anula si y solo si esa forma es nula, por el [Lema 11.6](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-polarizacion).

(c) Si $U^*U=I$, $\langle Ux,Uy\rangle=\langle U^*Ux,y\rangle=\langle x,y\rangle$, y $UU^*=I$ da que $U$ es sobre. Al revés, la conservación del producto da $U^*U=I$; $U$ es inyectiva y sobre, y $U^*=U^*(UU^{-1})=(U^*U)U^{-1}=U^{-1}$.

(d) Si $P=P_M$, $Px\in M$ y $x-Px\perp M$ (cap. 10), luego $P^2=P$ y $\langle Px,y\rangle=\langle Px,Py\rangle=\langle x,Py\rangle$. Recíprocamente, sea $M=\operatorname{im}P=\ker(I-P)$, cerrado. Para $x$ y $z$, $\langle x-Px,Pz\rangle=\langle P(x-Px),z\rangle=\langle Px-P^2x,z\rangle=0$: $x-Px\perp M$ y $Px\in M$, que caracteriza a $P_M$. Por Pitágoras, $\|Px\|\le\|x\|$. $\blacksquare$

∎

Para un operador autoadjunto la norma se lee en el producto interno.

**Proposición 11.8** (la norma de un autoadjunto). Si $T=T^*$, entonces $\|T\|=\sup_{\|x\|=1}|\langle Tx,x\rangle|$.

**Demostración · [Proposición 11.8](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-radio-num).** Sea $m$ el supremo; $m\le\|T\|$ por Cauchy-Schwarz. Para $\|x\|=\|y\|=1$, la autoadjunción da $\langle T(x+y),x+y\rangle-\langle T(x-y),x-y\rangle=2\langle Tx,y\rangle+2\langle Ty,x\rangle=4\operatorname{Re}\langle Tx,y\rangle$, y

$$
4\operatorname{Re}\langle Tx,y\rangle\le m\big(\|x+y\|^2+\|x-y\|^2\big)=4m
$$

por la ley del paralelogramo. Si $Tx\neq0$, toma $y=Tx/\|Tx\|$: queda $\|Tx\|\le m$. $\blacksquare$

∎

**Ejemplo 11.9** (la galería por clases). $P_N$ es una proyección ortogonal (sobre $\operatorname{span}(e_1,\dots,e_N)$). $D_\lambda$ es autoadjunto si los $\lambda_n$ son reales (caso $\lambda_n=1/n$) y normal siempre. $M_g$ es normal, y autoadjunto solo si $g$ es real; con $g(x)=x$ es autoadjunto. $K$ es autoadjunto, de núcleo simétrico real. En cambio $S$ **no es normal**: $S^*S=I$ pero $SS^*(x)=(0,x_2,x_3,\dots)=x-\langle x,e_1\rangle e_1$, la proyección sobre $\{e_1\}^\perp$, luego $SS^*\ne S^*S$. Es una isometría que no es sobre, y por (c) no es unitaria. El operador de Volterra tampoco es normal: $VV^*=K$ tiene núcleo $\min(x,y)$, y $V^*V$ tiene núcleo $1-\max(x,y)$ (la misma cuenta). Un unitario típico es la transformada de Fourier $L^2[-\pi,\pi]\to\ell^2$ del [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html), unitaria por Parseval.

*Diagrama: **Mapa de las clases de operadores en $L(H)$.** Una región grande, los normales ($TT^*=T^*T$), con dentro los autoadjuntos ($T=T^*$), los unitarios ($T^*T=TT^*=I$) y, dentro de los autoadjuntos, las proyecciones ortogonales ($T=T^2=T^*$). Fuera de los normales, dos puntos de la galería: $S$ (isométrico, no normal) y $V$ (no normal). Cada región lleva un ejemplo: $D_\lambda$ con $\lambda_n=1/n$, $M_x$, $P_N$ y la transformada de Fourier.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-2))

*Diagrama: **La galería por clases.** Una tabla de siete filas, $S$, $T$, $M_x$, $D_\lambda$, $K$, $V$ y $P_N$. Cada fila trae el espacio, el adjunto y la clase (autoadjunto, normal, isométrico, proyección o ninguna).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-3))

Todo operador se parte en dos autoadjuntos, como un complejo en parte real e imaginaria: $T=A+iB$ con $A=\tfrac12(T+T^*)$ y $B=\tfrac1{2i}(T-T^*)$; es normal si y solo si $A$ y $B$ conmutan (ejercicio 4).

## El espacio L(H) y las topologías uniforme, fuerte y débil, comparadas

Una sucesión de números converge de una sola manera. Una sucesión de operadores $T_n$ puede acercarse a $T$ de tres maneras, de la más exigente a la más débil.

**Definición 11.10** (tres convergencias en L(H)). Sean $T_n,T\in L(H)$. Se dice que $T_n\to T$:

- **uniformemente** o **en norma** (*in norm*), si $\|T_n-T\|\to0$;
- **fuertemente** (*strongly*), $T_n\xrightarrow{s}T$, si $T_nx\to Tx$ en norma para cada $x\in H$;
- **débilmente** (*weakly*), $T_n\xrightarrow{w}T$, si $\langle T_nx,y\rangle\to\langle Tx,y\rangle$ para cada $x,y\in H$.

Se cumple una cadena de implicaciones.

**Proposición 11.11** (la escalera de convergencias). Si $T_n\to T$ uniformemente, entonces $T_n\xrightarrow{s}T$, y si $T_n\xrightarrow{s}T$, entonces $T_n\xrightarrow{w}T$.

**Demostración · [Proposición 11.11](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-escalera).** $\|T_nx-Tx\|\le\|T_n-T\|\|x\|$, y $|\langle(T_n-T)x,y\rangle|\le\|(T_n-T)x\|\|y\|$. $\blacksquare$

∎

Las flechas no se invierten, y los contraejemplos están en la galería. Antes de leerlos, míralos: elige una de las tres familias y un vector de $\ell^2$, y compara qué errores bajan.

> **Laboratorio interactivo: Tres maneras de converger: elige Pₙ, Tⁿ o Sⁿ y un vector, sube N y mira cuál de los tres errores (en norma de operador, fuerte, débil) baja a 0**
>
> Elige una familia de operadores en $\ell^2$ y un vector $x$; $N$ va de $1$ a $1000$ en escala logarítmica. La gráfica en escala logarítmica tiene tres curvas: el error en norma de operador $\|A_N-A\|$ (naranja), el error fuerte $\|(A_N-A)x\|$ (azul) y el error débil $|\langle(A_N-A)x,x\rangle|$ (verde). Las barras muestran el vector $x$ y la imagen $A_Nx$. Cambia de familia y observa qué curva baja y cuál no.
>
> A es el límite: I para Pₙ y 0 para Tⁿ y Sⁿ. El deslizador es logarítmico: N va de 1 a 1000. Las barras muestran solo las 40 primeras coordenadas.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-lab-1

**Ejemplo 11.12** (tres contraejemplos). (a) **$P_N\to I$ fuertemente, no en norma.** Para $x\in\ell^2$, $\|x-P_Nx\|_2^2=\sum_{n>N}|x_n|^2\to0$, la cola de una serie convergente. Pero $(I-P_N)e_{N+1}=e_{N+1}$ y $\|I-P_N\|=1$ para todo $N$. Con $x=(1/n)$, los errores $0{,}308490$, $0{,}099751$ y $0{,}031615$ para $N=10,100,1000$ (los del [cap. 8](https://aaramirez.github.io/mate-analisis-funcional/08-bases-de-schauder.html)) bajan para cada $x$, pero no de manera uniforme: para $e_{N+1}$ el error vale $1$. Lo anticipó el [cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html).

(b) **$T^N\to0$ fuertemente, no en norma.** $\|T^Nx\|^2=\sum_{n>N}|x_n|^2$, igual que en (a), pero $T^Ne_{N+1}=e_1$ y $\|T^N\|=1$.

(c) **$S^N\to0$ débilmente, no fuertemente.** $\|S^Nx\|=\|x\|$ para todo $N$: el desplazamiento es una isometría y no encoge nada. Pero $\langle S^Nx,y\rangle=\langle x,T^Ny\rangle$ y $|\langle x,T^Ny\rangle|\le\|x\|\|T^Ny\|\to0$ por (b). Con $x=y=(1/n)$ se calcula $\langle S^Nx,x\rangle=\sum_k\frac1{k(k+N)}=\frac{H_N}N$, donde $H_N=\sum_{k\le N}1/k$ es el número armónico: $0{,}292897$, $0{,}051874$ y $0{,}007485$ para $N=10,100,1000$, mientras $\|S^Nx\|=\pi/\sqrt6=1{,}282550$ no se mueve.

*Diagrama: **La escalera de las tres convergencias.** Tres escalones de arriba abajo: en norma, fuerte y débil, con flechas $\Rightarrow$ entre ellos. Al lado de cada flecha, el contraejemplo de la galería que impide invertirla: $P_N\xrightarrow{s}I$ sin converger en norma (y $T^N$), y $S^N\xrightarrow{w}0$ sin ser fuerte. A la derecha, una cuadrícula de tres operaciones (adjunto, producto, suma) y qué escalones las respetan.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-4))

Las operaciones de $L(H)$ no respetan los tres peldaños por igual.

**Proposición 11.13** (el adjunto y el producto)

- (a) La adjunción es continua para la norma y para la convergencia débil, pero **no** para la fuerte.
- (b) Si $R_n\xrightarrow{s}R$ y $Q_n\xrightarrow{s}Q$, el producto $R_nQ_n\xrightarrow{s}RQ$.
- (c) El producto no es continuo para la convergencia débil: puede ser $R_n\xrightarrow{w}0$, $Q_n\xrightarrow{s}0$ y $Q_nR_n=I$.

**Demostración · [Proposición 11.13](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-operaciones).** (a) $\|T_n^*-T^*\|=\|T_n-T\|$ por la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto). Con $\langle T_n^*x,y\rangle=\overline{\langle T_ny,x\rangle}$ la convergencia débil pasa a los adjuntos. Pero $T^N\xrightarrow{s}0$ y $(T^N)^*=S^N$ no tiende a $0$ fuertemente, por el ejemplo (c).

(b) Un límite fuerte de operadores es acotado y las normas $\|R_n\|\le M$ están acotadas ([cap. 5](https://aaramirez.github.io/mate-analisis-funcional/05-baire-y-banach-steinhaus.html), Banach-Steinhaus). Entonces

$$
\|R_nQ_nx-RQx\|\le\|R_n(Q_n-Q)x\|+\|(R_n-R)Qx\|\le M\|Q_nx-Qx\|+\|(R_n-R)(Qx)\|\to0 .
$$

(c) Con $R_n=S^n\xrightarrow{w}0$ y $Q_n=T^n\xrightarrow{s}0$ se tiene $T^nS^n=I$, que no tiende a $0$. $\blacksquare$

∎

La moraleja: «el límite del producto es el producto de los límites» exige convergencia fuerte (con normas acotadas) o en norma, y «el adjunto del límite es el límite de los adjuntos» exige la débil o la de norma. Al demostrar algo sobre operadores hay que decir con cuál de las tres se trabaja.

## El espectro de un operador: más que los valores propios

En dimensión finita, $T-\lambda I$ falla en ser invertible exactamente cuando tiene núcleo no trivial (*kernel*, los $x$ con $Tx=0$): $\lambda$ es valor propio. En dimensión infinita hay tres maneras de fallar.

**Definición 11.14** (resolvente y espectro). Para $T\in L(H)$, el **resolvente** (*resolvent set*) $\rho(T)$ es el conjunto de $\lambda\in\mathbb C$ tales que $T-\lambda I$ es invertible en $L(H)$ (biyectivo, con inversa acotada). El **espectro** (*spectrum*) es $\sigma(T)=\mathbb C\setminus\rho(T)$. Un $\lambda$ es **valor propio** (*eigenvalue*) si $\ker(T-\lambda I)\ne\{0\}$, con **vectores propios** (*eigenvectors*) los vectores no nulos de ese núcleo; el conjunto de valores propios es $\sigma_p(T)\subseteq\sigma(T)$, el **espectro puntual** (*point spectrum*). Si $T-\lambda I$ es inyectivo, $\lambda$ está en el **espectro residual** (*residual spectrum*) si su imagen no es densa y en el **espectro continuo** (*continuous spectrum*) si su imagen es densa pero no es todo $H$.

Por la aplicación abierta ([cap. 6](https://aaramirez.github.io/mate-analisis-funcional/06-aplicacion-abierta-y-grafico-cerrado.html)), un acotado biyectivo ya tiene inversa acotada. Clasificar un $\lambda$ es una cadena de tres preguntas.

*Diagrama: **Cómo se clasifica un $\lambda$.** Un diagrama de flujo. «¿$T-\lambda I$ es inyectivo?»: no, entonces $\lambda$ es valor propio (espectro puntual). Sí, entonces «¿su imagen es densa?»: no, espectro residual. Sí, entonces «¿es sobre?»: no, espectro continuo (la inversa existe en un conjunto denso pero no es acotada); sí, $\lambda\in\rho(T)$. En la caja del residual, el aviso: en ese caso $\bar\lambda$ es valor propio de $T^*$, porque $\ker(T^*-\bar\lambda I)=(\operatorname{im}(T-\lambda I))^\perp\neq0$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-5))

Mueve un $\lambda$ y mira qué le pasa a los desplazamientos.

> **Laboratorio interactivo: El espectro del desplazamiento: arrastra un λ por el plano complejo y mira si S − λI es invertible, si falla por no ser inyectivo o por no ser sobre**
>
> Elige $S$ (derecho) o $T$ (izquierdo) y arrastra el punto $\lambda$ por el plano (o usa los deslizadores de la parte real e imaginaria). El panel de la derecha muestra, para $T$ con $|\lambda|<1$, las primeras coordenadas del vector propio $(1,\lambda,\lambda^2,\dots)$; con $|\lambda|=1$, un vector aproximado de $N$ términos que casi es propio (el deslizador de $N$).
>
> Arrastra el punto con el ratón o el dedo, o usa los deslizadores. Sobre la circunferencia (|λ| = 1, con tolerancia 0,01) se activa el deslizador de N.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-lab-2

Los resultados de la galería son estos.

**Teorema 11.15** (el espectro es compacto). Para todo $T\in L(H)$, $\sigma(T)$ es un subconjunto compacto de $\mathbb C$ contenido en $\{|\lambda|\le\|T\|\}$, y no es vacío. Si $|\lambda|>\|T\|$, $(T-\lambda I)^{-1}=-\sum_{n\ge0}T^n/\lambda^{n+1}$.

**Demostración · [Teorema 11.15](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectro-compacto).** Si $\|A\|<1$, la serie de Neumann (*Neumann series*) $\sum A^n$ converge en $L(H)$ (que es de Banach, [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)) y es la inversa de $I-A$, porque $(I-A)\sum_{n\le N}A^n=I-A^{N+1}\to I$. Si $|\lambda|>\|T\|$, $T-\lambda I=-\lambda(I-T/\lambda)$ es invertible, con la serie del enunciado: $\sigma(T)$ está acotado. Para ver que $\rho(T)$ es abierto, sea $T-\lambda_0I$ invertible y $|\lambda-\lambda_0|<1/\|(T-\lambda_0I)^{-1}\|$: entonces $T-\lambda I=(T-\lambda_0I)\big(I-(\lambda-\lambda_0)(T-\lambda_0I)^{-1}\big)$ es invertible. Así $\sigma(T)$ es cerrado y acotado. Que no es vacío se enuncia aquí: si lo fuera, $\lambda\mapsto\langle(T-\lambda I)^{-1}x,y\rangle$ sería una función entera acotada y que tiende a $0$ en el infinito (porque $\|(T-\lambda I)^{-1}\|\le\sum_n\|T\|^n/|\lambda|^{n+1}=1/(|\lambda|-\|T\|)\to0$ cuando $|\lambda|\to\infty$), y el teorema de Liouville, de [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/temario.html), la haría cero, lo que es imposible. $\blacksquare$

∎

**Proposición 11.16** (el espectro de los desplazamientos). En $\ell^2$: $\sigma(S)=\sigma(T)=\{|\lambda|\le1\}$, el disco cerrado. $S$ no tiene valores propios; $\sigma_p(T)=\{|\lambda|<1\}$, con vector propio $(1,\lambda,\lambda^2,\dots)$. Para $S$, el disco abierto es espectro residual y la circunferencia, espectro continuo; para $T$, el disco abierto es puntual y la circunferencia, continuo.

**Demostración · [Proposición 11.16](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectros-desplazamientos).** $\|S\|=\|T\|=1$, y por el [Teorema 11.15](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectro-compacto) el espectro está en el disco cerrado.

*Valores propios.* $Sx=\lambda x$ da $0=\lambda x_1$ y $x_n=\lambda x_{n+1}$: si $\lambda\neq0$ todo $x_n$ es $0$, y si $\lambda=0$, $x=0$ porque $S$ es isometría. $Tx=\lambda x$ da $x_{n+1}=\lambda x_n$, es decir, $x=x_1(1,\lambda,\lambda^2,\dots)$, que está en $\ell^2$ si y solo si $|\lambda|<1$, con norma$^2$ $1/(1-|\lambda|^2)$.

*El disco abierto.* Para $|\lambda|<1$, $T-\lambda I$ no es inyectivo, luego $\lambda\in\sigma(T)$. Para $S$: $S-\lambda I$ es inyectivo (no hay valores propios) y, por la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)(d), $\overline{\operatorname{im}(S-\lambda I)}=(\ker(T-\bar\lambda I))^\perp\ne H$, porque $\bar\lambda$ es valor propio de $T$: la imagen no es densa y $\lambda$ es espectro residual.

*La circunferencia.* El espectro es cerrado y contiene el disco abierto, luego la circunferencia. Si $|\lambda|=1$, no hay vector propio ($|x_n|$ sería constante), así que $\ker(S^*-\bar\lambda I)=\ker(T-\bar\lambda I)=0$ y la imagen de $S-\lambda I$ es densa por la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)(d); igual para $T$. No son sobre, porque están en el espectro. $\blacksquare$

∎

*Diagrama: **El espectro de $S$ y el de $T$ en el plano complejo.** Dos paneles con el plano $\mathbb C$ y el disco unidad. A la izquierda, $S$: disco abierto en naranja (residual, sin valores propios) y circunferencia punteada (continuo), con un punto $\lambda$ afuera que está en el resolvente. A la derecha, $T$: disco abierto en azul (valores propios, con el vector $(1,\lambda,\lambda^2,\dots)$ dibujado como barras) y circunferencia punteada (continuo).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-6))

Son adjuntos entre sí y $\sigma(T^*)=\{\bar\lambda:\lambda\in\sigma(T)\}$ (parte (e) de la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)), pero lo residual de uno es puntual del otro. La multiplicación $M_x$ enseña el tercer caso.

**Ejemplo 11.17** (la multiplicación por x: espectro continuo). Sea $M_x$ en $L^2[0,1]$ y $\lambda\in[0,1]$. $(x-\lambda)f=0$ casi en todas partes obliga a $f=0$: no hay valores propios. La imagen es densa, porque $M_x-\lambda$ es autoadjunto de núcleo $0$ ([Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)(d)). Pero no es sobre: la constante $1$ no está en la imagen, porque $1/(x-\lambda)$ no es de cuadrado integrable. Si $\lambda\notin[0,1]$, $M_{1/(x-\lambda)}$ es una inversa acotada. Así $\sigma(M_x)=[0,1]$, todo continuo, y $\sigma_p(M_x)=\varnothing$. Aquí $\|M_x\|=1$ es el máximo del espectro, y el espectro tiene infinitos puntos sin un solo vector propio.

Para un autoadjunto el espectro es real, está entre dos números que se leen en el producto interno y determina la norma.

**Teorema 11.18** (el espectro de un autoadjunto). Si $T=T^*$, sean $m=\inf_{\|x\|=1}\langle Tx,x\rangle$ y $M=\sup_{\|x\|=1}\langle Tx,x\rangle$. Entonces $\sigma(T)\subseteq[m,M]$, con $m,M\in\sigma(T)$, y $\|T\|=\max\{|m|,|M|\}$ es el radio del espectro. Los valores propios de un autoadjunto son reales, y vectores propios de valores propios distintos son ortogonales.

**Demostración · [Teorema 11.18](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-esp-autoadjunto).** *Fuera de $[m,M]$ no hay espectro.* Sea $d=\operatorname{dist}(\lambda,[m,M])>0$. Para $\|x\|=1$, $\langle Tx,x\rangle\in[m,M]$, luego $\|(T-\lambda)x\|\ge|\langle Tx,x\rangle-\lambda|\ge d$: $T-\lambda I$ es inyectivo y de imagen cerrada (acotado inferiormente). Su adjunto $T-\bar\lambda I$ cumple la misma cota y es inyectivo, así que por la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)(d) la imagen es densa y cerrada: es sobre. Así $\lambda\in\rho(T)$.

*$M$ está en el espectro.* Sea $A=M I-T$. Para todo $x$, $\langle Ax,x\rangle\ge0$ y existen $\|x_n\|=1$ con $\langle Ax_n,x_n\rangle\to0$. La forma $[x,y]=\langle Ax,y\rangle$ es hermítica no negativa, y verifica Cauchy-Schwarz, $|[x,y]|^2\le[x,x][y,y]$. Con $y=Ax$: $\|Ax\|^4=[x,Ax]^2\le[x,x]\,[Ax,Ax]=\langle Ax,x\rangle\langle A^2x,Ax\rangle\le\langle Ax,x\rangle\|A\|\|Ax\|^2$, es decir, $\|Ax\|^2\le\|A\|\langle Ax,x\rangle$. Entonces $Ax_n\to0$ y $A$ no está acotado inferiormente: no es invertible, $M\in\sigma(T)$. Igual con $m$ y $T-mI$.

*Norma y radio.* Se cumple $\|T\|=\sup|\langle Tx,x\rangle|=\max\{|m|,|M|\}$ por la [Proposición 11.8](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-radio-num). *Reales y ortogonales.* $Tx=\lambda x$ da $\lambda\|x\|^2=\langle Tx,x\rangle\in\mathbb R$; y si $Tx=\lambda x$, $Ty=\mu y$ con $\lambda\ne\mu$, $\lambda\langle x,y\rangle=\langle Tx,y\rangle=\langle x,Ty\rangle=\mu\langle x,y\rangle$. $\blacksquare$

∎

Sin autoadjunción el espectro no controla la norma: el Volterra, en la sección 6, tiene espectro $\{0\}$ y norma $2/\pi$.

## Operadores compactos

> **Imagínalo así.** Una matriz $n\times n$ manda la bola unidad a un ovoide con a lo más $n$ ejes. Un operador de rango finito hace lo mismo. Un operador **compacto** es uno que, aunque viva en dimensión infinita, se deja aproximar tanto como se quiera por esos de rango finito: casi todo su efecto ocurre en una cantidad finita de direcciones.

**Definición 11.19** (operador compacto). Un $T\in L(H)$ es **compacto** (*compact*) si la imagen $T(B_H)$ de la bola unitaria es relativamente compacta (tiene clausura compacta). Equivale a que toda sucesión acotada $(x_n)$ tenga una subsucesión con $(Tx_n)$ convergente en norma. Se escribe $\mathcal K(H)$ al conjunto de compactos.

Un operador de **rango finito** (*finite rank*), $Tx=\sum_{i\le r}\langle x,u_i\rangle v_i$, es compacto: $T(B_H)$ es un acotado de dimensión finita. Se describen por aproximación.

**Proposición 11.20** (los compactos de Hilbert)

- (a) $\mathcal K(H)$ es un subespacio cerrado de $L(H)$ para la norma.
- (b) Si $T$ es compacto y $A,B\in L(H)$, $ATB$ es compacto.
- (c) $T$ es compacto si y solo si es límite en norma de operadores de rango finito.
- (d) Si $T$ es compacto y $x_n\rightharpoonup x$ débilmente, entonces $Tx_n\to Tx$ en norma.

**Demostración · [Proposición 11.20](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-ideal).** En un espacio completo, relativamente compacto equivale a totalmente acotado (*totally bounded*): finitas bolas de radio $\varepsilon$ lo cubren para cada $\varepsilon$, y sus centros forman una **red de $\varepsilon$** (*$\varepsilon$-net*) ([Topología, cap. 3](https://aaramirez.github.io/mate-topologia/03-compacidad-en-rn.html)).

(a) La suma y el producto por un escalar de compactos son compactos, por subsucesiones sucesivas. Sea $T_n\to T$ en norma con $T_n$ compactos y $\varepsilon>0$. Elige $n$ con $\|T-T_n\|<\varepsilon/3$ y una red finita de $\varepsilon/3$ para $T_n(B_H)$. Entonces esos mismos puntos forman una red de $\varepsilon$ para $T(B_H)$: $T(B_H)$ es totalmente acotado.

(b) $ATB(B_H)\subseteq A\,T(\|B\|B_H)$, y la imagen continua de un conjunto relativamente compacto lo es.

(c) ($\Rightarrow$) Con $\varepsilon>0$, sea $y_1,\dots,y_m$ una red de $\varepsilon$ para $T(B_H)$, $Q$ la proyección ortogonal sobre $\operatorname{span}\{y_i\}$. Para $\|x\|\le1$, $\|Tx-QTx\|=\operatorname{dist}(Tx,\operatorname{span}\{y_i\})\le\min_i\|Tx-y_i\|<\varepsilon$. Luego $\|T-QT\|\le\varepsilon$ y $QT$ tiene rango finito. ($\Leftarrow$) es (a) más que el rango finito es compacto.

(d) Una sucesión débilmente convergente está acotada (Banach-Steinhaus; [cap. 9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html)), digamos por $M$. Si $Tx_n\not\to Tx$, hay $\varepsilon>0$ y una subsucesión con $\|Tx_{n_k}-Tx\|\ge\varepsilon$; por compacidad, otra subsucesión con $Tx_{n_k}\to y$ en norma. Pero también $Tx_{n_k}\rightharpoonup Tx$ (pues $\langle Tx_n,z\rangle=\langle x_n,T^*z\rangle\to\langle x,T^*z\rangle$), luego $y=Tx$ y $\|Tx_{n_k}-Tx\|\to0$: contradicción. $\blacksquare$

∎

Un laboratorio donde se apuesta. El operador diagonal $D_\lambda(x_n)=(\lambda_nx_n)$ tiene $\|D_\lambda\|=\sup|\lambda_n|$ (cap. 2). Elige una sucesión $\lambda_n$ y predice si $D_\lambda$ es compacto.

> **Laboratorio interactivo: ¿Compacto o no? Elige las entradas λₙ de un operador diagonal en ℓ², predice si es compacto y mira si la imagen de la bola unitaria se aplana en las direcciones lejanas**
>
> Elige una sucesión $(\lambda_n)$ (o la familia $\lambda_n=n^{-a}$ con $a$ del deslizador) y apuesta: «compacto» o «no compacto». Antes de apostar solo se ve la lista de las entradas. Después aparecen la imagen de la bola unitaria $D_\lambda(B)$ en el plano de las direcciones $e_1$ y $e_m$ (el deslizador de $m$ lo lleva de $2$ a $1000$) y la distancia $\sup_{\|x\|\le1}\|D_\lambda x-P_ND_\lambda x\|$ de $D_\lambda$ a los operadores de rango $N$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-lab-3

**Teorema 11.21** (los diagonales compactos). $D_\lambda$ es compacto si y solo si $\lambda_n\to0$. Entonces $\|D_\lambda-P_ND_\lambda\|=\sup_{n>N}|\lambda_n|\to0$.

**Demostración · [Teorema 11.21](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-diag-compacto).** Si $\lambda_n\to0$: $P_ND_\lambda$ tiene rango $N$ y $\|(D_\lambda-P_ND_\lambda)x\|^2=\sum_{n>N}|\lambda_n|^2|x_n|^2\le\sup_{n>N}|\lambda_n|^2\|x\|^2$, con igualdad aproximada en $e_n$. Esa cantidad tiende a $0$, y $D_\lambda$ es límite de rango finito: compacto por la [Proposición 11.20](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-ideal)(c). Recíprocamente, si $\lambda_n\not\to0$ hay $\varepsilon>0$ y una subsucesión con $|\lambda_{n_k}|\ge\varepsilon$. Los $D_\lambda e_{n_k}=\lambda_{n_k}e_{n_k}$ cumplen $\|D_\lambda e_{n_k}-D_\lambda e_{n_l}\|^2=|\lambda_{n_k}|^2+|\lambda_{n_l}|^2\ge2\varepsilon^2$: la imagen de una sucesión acotada no tiene subsucesión de Cauchy. $\blacksquare$

∎

La imagen de la bola es un elipsoide con semiejes $|\lambda_n|$. Con $\lambda_n=1/n$ (el caso fijo de la galería) los semiejes $1,\tfrac12,\tfrac13,\dots$ se achatan sin límite: eso es ser compacto. Con $\lambda_n=1$ es la bola entera, y por eso la identidad no es compacta (lema de Riesz, [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)).

*Diagrama: **La imagen de la bola, achatada o no.** Dos paneles. A la izquierda, $D_\lambda$ con $\lambda_n=1/n$: barras con los semiejes $1,\tfrac12,\tfrac13,\dots,\tfrac1{12}$, y debajo la elipse de la imagen de la bola en el plano $(e_1,e_m)$ para $m=2$, $4$ y $12$, cada vez más plana. A la derecha, $\lambda_n=1$ (la identidad) y $\lambda_n=1-1/n$: las barras no bajan, y la elipse en el plano $(e_1,e_m)$ sigue siendo un círculo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-7))

Entre los operadores que más aparecen en el análisis, los integrales son compactos.

**Proposición 11.22** (operadores integrales con núcleo de cuadrado integrable). Si $k\in L^2([0,1]^2)$, el operador $(Kf)(x)=\int_0^1k(x,y)f(y)\,dy$ es compacto en $L^2[0,1]$ y $\|K\|\le\|k\|_{L^2}$.

**Demostración · [Proposición 11.22](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-hs).** Por Cauchy-Schwarz, $|Kf(x)|^2\le\int|k(x,y)|^2\,dy\,\|f\|^2$; al integrar en $x$, $\|Kf\|^2\le\|k\|_{L^2}^2\|f\|^2$. Las funciones $\sum_ia_i\mathbb 1_{A_i}(x)\mathbb 1_{B_i}(y)$, con $A_i,B_i$ intervalos, son densas en $L^2([0,1]^2)$ ([Teoría de la medida](https://aaramirez.github.io/medida/08-espacios-lp.html)), y su operador, $f\mapsto\sum a_i\langle f,\mathbb 1_{B_i}\rangle\mathbb 1_{A_i}$, tiene rango finito. La cota aplicada a $k-k_\varepsilon$ da $\|K-K_\varepsilon\|<\varepsilon$, y $K$ es compacto por la [Proposición 11.20](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-ideal)(c). $\blacksquare$

∎

Así son compactos $K$ de núcleo $\min(x,y)$ y $V$ de núcleo $\mathbb 1_{y\le x}$, ambos acotados. En $C[0,1]$ hay otra explicación: $K$ y $V$ llevan funciones de sup a lo más $1$ a funciones lipschitzianas (derivada acotada por $\|f\|_\infty$), y el criterio de Arzelà-Ascoli del [cap. 3](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html) las manda a un conjunto relativamente compacto.

## El teorema espectral para operadores compactos autoadjuntos, demostrado

El teorema se apoya en un solo lema.

**Lema 11.23** (el primer valor propio). Si $T\neq0$ es compacto y autoadjunto, entonces $\|T\|$ o $-\|T\|$ es valor propio de $T$.

**Demostración · [Lema 11.23](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-lema-vp).** Por la [Proposición 11.8](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-radio-num) hay $\|x_n\|=1$ con $|\langle Tx_n,x_n\rangle|\to\|T\|$; los números $\langle Tx_n,x_n\rangle$ son reales, y pasando a una subsucesión, $\langle Tx_n,x_n\rangle\to\lambda$ con $|\lambda|=\|T\|$. Entonces

$$
\|Tx_n-\lambda x_n\|^2=\|Tx_n\|^2-2\lambda\langle Tx_n,x_n\rangle+\lambda^2\le2\lambda^2-2\lambda\langle Tx_n,x_n\rangle\longrightarrow0 ,
$$

porque $\|Tx_n\|\le\|T\|=|\lambda|$. Por compacidad, otra subsucesión cumple $Tx_n\to y$. Entonces $\lambda x_n=Tx_n-(Tx_n-\lambda x_n)\to y$, y como $\lambda\ne0$, $x_n\to x:=y/\lambda$, con $\|x\|=1$. Por continuidad, $Tx=\lim Tx_n=y=\lambda x$. $\blacksquare$

∎

**Teorema 11.24** (teorema espectral de los operadores compactos autoadjuntos). Sea $T$ un operador compacto autoadjunto en $H$. Existe una sucesión finita o infinita de valores propios reales no nulos $|\lambda_1|\ge|\lambda_2|\ge\cdots$, repetidos según su multiplicidad, con $\lambda_n\to0$ si es infinita, y vectores propios ortonormales $e_n$ ($Te_n=\lambda_ne_n$), tales que

$$
Tx=\sum_n\lambda_n\langle x,e_n\rangle\,e_n\qquad\text{para todo }x\in H ,\tag{11.2}
$$

con la serie convergente en la norma de operador: $\big\|T-\sum_{n\le N}\lambda_n\langle\cdot,e_n\rangle e_n\big\|=|\lambda_{N+1}|\to0$. Además $\ker T=\{e_n\}^\perp$, de modo que $H=\ker T\oplus\overline{\operatorname{span}}\{e_n\}$; los $\lambda_n$ de módulo positivo son todos los puntos de $\sigma(T)\setminus\{0\}$; cada uno tiene espacio propio de dimensión finita; y si $\dim H=\infty$, $0\in\sigma(T)$.

*Diagrama: **Cómo se demuestra el teorema espectral.** Un diagrama de flujo de cinco cajas. Paso 1: $H_0=H$; ¿$T|_{H_{n-1}}=0$? sí, se detiene y la suma es finita. Paso 2: no, entonces el lema da $\lambda_n$ con $|\lambda_n|=\|T|_{H_{n-1}}\|$ y $e_n$ unitario. Paso 3: $H_n=\{e_1,\dots,e_n\}^\perp$ es invariante (porque $T$ es autoadjunto). Vuelta al paso 1. Final: $|\lambda_n|\downarrow$, $\lambda_n\to0$ por compacidad, y $\|T y_N\|\le|\lambda_{N+1}|\|x\|$ da la serie.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-8))

**Demostración · [Teorema 11.24](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectral).** *Construcción.* Sea $H_0=H$. Si $T|_{H_{n-1}}\neq0$, esa restricción es compacta y autoadjunta en el espacio de Hilbert $H_{n-1}$, y el [Lema 11.23](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-lema-vp) da $e_n\in H_{n-1}$ unitario y $\lambda_n$ con $Te_n=\lambda_ne_n$ y $|\lambda_n|=\|T|_{H_{n-1}}\|$. Sea $H_n=\{e_1,\dots,e_n\}^\perp$. Es invariante: si $x\in H_n$, $\langle Tx,e_k\rangle=\langle x,Te_k\rangle=\lambda_k\langle x,e_k\rangle=0$. Si $T|_{H_{n-1}}=0$ el proceso se detiene. Los $e_n$ son ortonormales y $|\lambda_n|$ no crece, porque $H_n\subseteq H_{n-1}$.

*$\lambda_n\to0$.* Si la sucesión es infinita y $|\lambda_n|\ge\varepsilon$ para todo $n$, $\|Te_n-Te_m\|^2=\lambda_n^2+\lambda_m^2\ge2\varepsilon^2$: $(Te_n)$ no tiene subsucesión de Cauchy y $T$ no sería compacto. Como $|\lambda_n|$ decrece, tiende a $0$.

*La serie.* Para $x\in H$ sea $y_N=x-\sum_{n\le N}\langle x,e_n\rangle e_n$. Es ortogonal a $e_1,\dots,e_N$, es decir, está en $H_N$, y $\|y_N\|\le\|x\|$. Entonces $\|Ty_N\|\le\|T|_{H_N}\|\|y_N\|=|\lambda_{N+1}|\|y_N\|\le|\lambda_{N+1}|\|x\|$ (y $Ty_N=0$ si el proceso paró en $N$). Pero $Ty_N=Tx-\sum_{n\le N}\lambda_n\langle x,e_n\rangle e_n$. Eso es [(11.2)](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#eq:af11-espectral) y la cota de la norma.

*El núcleo.* Si $x\perp$ todos los $e_n$, la serie da $Tx=0$. Si $Tx=0$, $\langle x,e_n\rangle=\lambda_n^{-1}\langle x,Te_n\rangle=\lambda_n^{-1}\langle Tx,e_n\rangle=0$. Así $\ker T=\{e_n\}^\perp$, y $H=\ker T\oplus\overline{\operatorname{span}}\{e_n\}$ por el [cap. 10](https://aaramirez.github.io/mate-analisis-funcional/10-espacios-de-hilbert.html).

*El espectro.* Si $\lambda\notin\{\lambda_n\}\cup\{0\}$, la distancia $\delta=\operatorname{dist}(\lambda,\{\lambda_n\}\cup\{0\})$ es positiva porque $\lambda_n\to0$ (ese conjunto es cerrado). Para $y\in H$ se resuelve $(T-\lambda I)x=y$ con $x=-\lambda^{-1}y_0+\sum_n\frac{\langle y,e_n\rangle}{\lambda_n-\lambda}e_n$, donde $y_0$ es la proyección de $y$ sobre $\ker T$; la serie converge porque $|\lambda_n-\lambda|\ge\delta$, y $\|x\|\le\max(1/|\lambda|,1/\delta)\|y\|$. Esa fórmula define un operador acotado $R$ con $(T-\lambda I)R=I$, y el mismo cálculo sobre $x$ da $R(T-\lambda I)=I$. Así $T-\lambda I$ es invertible y $\lambda\in\rho(T)$. Los $\lambda_n$ son valores propios, luego espectro. Si $\dim H=\infty$ y $0\in\rho(T)$, $I=T^{-1}T$ sería compacto por la [Proposición 11.20](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-ideal)(b), contradicción con el cap. 2.

*Multiplicidad finita.* Sea $Tx=\lambda x$ con $\lambda\ne0$. Para cada $n$, $\lambda\langle x,e_n\rangle=\langle Tx,e_n\rangle=\lambda_n\langle x,e_n\rangle$, así que $\langle x,e_n\rangle=0$ si $\lambda_n\ne\lambda$. Y $x\perp\ker T$ ($\langle x,z\rangle=\lambda^{-1}\langle x,Tz\rangle=0$). Luego $x$ es combinación de los $e_n$ con $\lambda_n=\lambda$, que son finitos porque $\lambda_n\to0$, y ese número coincide con la dimensión del espacio propio. $\blacksquare$

∎

En dimensión finita todo operador es compacto y sale el teorema de [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/09-teorema-espectral.html). Sin compacidad no hay base de vectores propios ($M_x$ no tiene ni uno); ahí vale un teorema con medidas espectrales, fuera de este curso.

Sobre la ecuación $Tx=y$: por [(11.2)](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#eq:af11-espectral), $y$ está en la imagen si y solo si $y\perp\ker T$ y $\sum|\langle y,e_n\rangle|^2/\lambda_n^2<\infty$ (la **condición de Picard**, *Picard condition*), y entonces $x=\sum\lambda_n^{-1}\langle y,e_n\rangle e_n$. Como $\lambda_n\to0$, dividir amplifica el ruido de $y$: así un problema inverso es mal planteado (*ill-posed*).

**Ejemplo 11.25** (el operador integral de núcleo min(x, y)). Sea $K$ el operador de núcleo $\min(x,y)$ en $L^2[0,1]$, autoadjunto y compacto por las dos proposiciones anteriores, con $VV^*=K$ (sección 1). Es positivo, $\langle Kf,f\rangle=\|V^*f\|^2\ge0$, así que sus valores propios son $\ge0$. Busquemos los no nulos. Si $Kf=\lambda f$, entonces $f=\lambda^{-1}Kf$ es continua y, como

$$
(Kf)(x)=\int_0^xy\,f(y)\,dy+x\int_x^1f(y)\,dy ,\qquad (Kf)'(x)=\int_x^1f(y)\,dy ,
$$

$f$ es de clase $C^2$ y cumple $\lambda f''=-f$, $f(0)=0$ (de la primera fórmula, en $x=0$) y $f'(1)=0$. Con $\omega=\lambda^{-1/2}$, las soluciones con $f(0)=0$ son $f=c\operatorname{sen}(\omega x)$, y $f'(1)=0$ pide $\cos\omega=0$, es decir, $\omega=(k-\tfrac12)\pi$ con $k=1,2,\dots$ Entonces

$$
\lambda_k=\frac1{(k-\frac12)^2\pi^2},\qquad e_k(x)=\sqrt2\operatorname{sen}\big((k-\tfrac12)\pi x\big) .\tag{11.3}
$$

Numéricamente, $\lambda_1=0{,}405285$, $\lambda_2=0{,}045032$, $\lambda_3=0{,}016211$ y $\lambda_4=0{,}008271$, todos simples. $K$ es inyectivo: $Kf=0$ obliga a $\int_x^1f=0$ para todo $x$, así que $f=0$ casi en todas partes. Recíprocamente, esos $e_k$ cumplen $Ke_k=\lambda_ke_k$: $g=Ke_k$ resuelve $-g''=e_k$ con $g(0)=0$, $g'(1)=0$, igual que $\lambda_ke_k$, y el problema tiene solución única (la diferencia $u$ cumple $u''=0$, $u(0)=0$, $u'(1)=0$, luego $u=0$). Por el [Teorema 11.24](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectral), $\ker K=0$ significa que las funciones $\sqrt2\operatorname{sen}((k-\tfrac12)\pi x)$ forman una **base ortonormal de $L^2[0,1]$**. Además $\|K\|=\lambda_1=4/\pi^2$ y, como $\|V\|^2=\|VV^*\|=\|K\|$, el operador de Volterra tiene $\|V\|=2/\pi=0{,}636620$.

El Volterra es el contraejemplo prometido.

**Proposición 11.26** (el espectro de Volterra). En $L^2[0,1]$, $\sigma(V)=\{0\}$, sin valores propios, y sin embargo $\|V\|=2/\pi>0$.

**Demostración · [Proposición 11.26](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-volterra).** Por inducción, $V^nf(x)=\int_0^x\frac{(x-t)^{n-1}}{(n-1)!}f(t)\,dt$: un núcleo de cuadrado integrable con $\iint|k_n|^2=\frac1{((n-1)!)^2(2n-1)(2n)}$, y la [Proposición 11.22](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-hs) da $\|V^n\|\le1/(n-1)!$. Para $\lambda\ne0$ la serie $-\sum_{n\ge0}V^n/\lambda^{n+1}$ converge en $L(H)$ y es la inversa de $V-\lambda I$ (como en el [Teorema 11.15](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectro-compacto)): $\sigma(V)\subseteq\{0\}$. Como el espectro no es vacío, $\sigma(V)=\{0\}$. No hay valores propios, ni siquiera $0$: $Vf=0$ da $\int_0^xf=0$ para todo $x$, luego $f=0$. $\blacksquare$

∎

*Diagrama: **Los valores propios de $K$ con núcleo $\min(x,y)$.** A la izquierda, en escala logarítmica, los primeros $20$ valores propios exactos $1/((k-\tfrac12)^2\pi^2)$ como puntos y los de la discretización con $n=50$ como cruces, casi encima de los exactos ($0{,}405285$, $0{,}045032$ y $0{,}016211$ para $k=1,2,3$). A la derecha, las tres primeras funciones propias $\sqrt2\operatorname{sen}((k-\tfrac12)\pi x)$ sobre $[0,1]$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-9))

> **Laboratorio interactivo: El teorema espectral a la vista: arrastra las entradas de una matriz simétrica 2×2 y mira la imagen del círculo, una elipse con los ejes en los vectores propios; luego discretiza un operador integral y mira los valores propios acumularse en 0**
>
> En la parte de arriba, arrastra las entradas $a$, $b$, $d$ de $\begin{pmatrix}a&b\\b&d\end{pmatrix}$: el círculo unidad se va a una elipse cuyos semiejes son los $|\lambda|$ y están sobre los vectores propios. En la parte de abajo, elige un núcleo simétrico (arranca en $\min(x,y)$), el número de puntos $n$ y mira los valores propios de la matriz discretizada contra los exactos.
>
> Arrastra el punto del círculo (ratón o dedo) o usa los deslizadores de la matriz. Los ejes de la elipse coinciden con los vectores propios y los semiejes miden |λ₁| y |λ₂|.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-lab-4

Se reemplaza $K$ por la matriz simétrica $K_n=h\,[\min(x_i,x_j)]$ con $x_i=(i-\tfrac12)h$ y $h=1/n$ (punto medio). Con $n=50$ sus valores propios son $0{,}405318$, $0{,}045065$ y $0{,}016245$; con $n=800$ coinciden con los exactos en seis cifras.

### Práctica (en la terminal): Los valores propios de min(x, y) en la pantalla

Vas a discretizar el operador de núcleo $\min(x,y)$ con $n=50,200,800$ puntos y comparar sus valores propios y vectores propios con las fórmulas del ejemplo. Trabaja en la carpeta `funcional` del [cap. 1](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html), con el entorno activado:

```
# Windows
cd $HOME\funcional
.venv\Scripts\activate

# macOS y Linux
cd ~/funcional
source .venv/bin/activate
```

1. Guarda este programa como `nucleo_min.py` y ejecútalo con `python nucleo_min.py`.

```
"""Valores propios del operador integral con núcleo min(x, y) en [0, 1], discretizado con n puntos.

Uso: python nucleo_min.py
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.linalg import eigh

def discretizar(n):
    """Regla del punto medio: (Kf)(x_i) ~ sum_j min(x_i, x_j) f(x_j) h."""
    h = 1.0 / n
    x = (np.arange(n) + 0.5) * h
    return x, np.minimum.outer(x, x) * h

exactos = [1 / ((k - 0.5) ** 2 * np.pi ** 2) for k in (1, 2, 3)]
print("exactos 1/((k-1/2)^2 pi^2):", " ".join(f"{v:.6f}" for v in exactos))

for n in (50, 200, 800):
    x, A = discretizar(n)
    valores, vectores = eigh(A)                       # A es simétrica: valores en orden creciente
    valores, vectores = valores[::-1], vectores[:, ::-1]
    errores = [abs(valores[k] - exactos[k]) for k in range(3)]
    print(f"n = {n:3d}:", " ".join(f"{v:.6f}" for v in valores[:3]),
          f"| error máximo {max(errores):.1e} | suma de todos = {valores.sum():.6f}")

# vectores propios del caso n = 800 contra las funciones sqrt(2) sen((k-1/2) pi x)
x, A = discretizar(800)
valores, vectores = eigh(A)
vectores = vectores[:, ::-1]
fig, ejes = plt.subplots(1, 2, figsize=(9, 3.6))
for k in (1, 2, 3):
    v = vectores[:, k - 1] * np.sqrt(800)             # normaliza a norma 1 en L2[0,1]
    f = np.sqrt(2) * np.sin((k - 0.5) * np.pi * x)
    if np.dot(v, f) < 0:
        v = -v                                        # el signo de un vector propio es arbitrario
    ejes[0].plot(x, v, label=f"k = {k}")
    ejes[0].plot(x, f, "k--", linewidth=0.8)
    print(f"vector propio {k}: diferencia máxima con sqrt(2) sen((k-1/2) pi x) = {np.abs(v - f).max():.1e}")
ejes[0].set_title("vectores propios (n = 800) y senos")
ejes[0].legend()
ns = np.arange(1, 41)
ejes[1].semilogy(ns, [1 / ((k - 0.5) ** 2 * np.pi ** 2) for k in ns], "o", label="exactos")
ejes[1].semilogy(ns, np.sort(eigh(discretizar(50)[1])[0])[::-1][:40], "x", label="n = 50")
ejes[1].set_title("los valores propios se acumulan en 0")
ejes[1].legend()
fig.tight_layout()
plt.savefig("nucleo_min.png")
plt.show()
```

2. Cambia el núcleo por `np.exp(-np.abs(np.subtract.outer(x, x))) * h` y vuelve a correrlo: los valores propios siguen bajando a $0$, pero ya no son los de la fórmula. La salida con el núcleo original fue:

```
exactos 1/((k-1/2)^2 pi^2): 0.405285 0.045032 0.016211
n =  50: 0.405318 0.045065 0.016245 | error máximo 3.3e-05 | suma de todos = 0.500000
n = 200: 0.405287 0.045034 0.016213 | error máximo 2.1e-06 | suma de todos = 0.500000
n = 800: 0.405285 0.045032 0.016212 | error máximo 1.3e-07 | suma de todos = 0.500000
vector propio 1: diferencia máxima con sqrt(2) sen((k-1/2) pi x) = 1.1e-13
vector propio 2: diferencia máxima con sqrt(2) sen((k-1/2) pi x) = 6.4e-15
vector propio 3: diferencia máxima con sqrt(2) sen((k-1/2) pi x) = 4.5e-14
```

**Qué observar:** los tres primeros valores propios se acercan a $1/((k-\tfrac12)^2\pi^2)$ y el error baja unas $16$ veces cuando $n$ se cuadruplica (como $1/n^2$). La suma de todos es $0{,}5=\int_0^1\min(x,x)\,dx$, la traza (*trace*). Los vectores propios son los senos $\sqrt2\operatorname{sen}((k-\tfrac12)\pi x)$ (la coincidencia hasta $10^{-13}$ es propia de este núcleo con el punto medio). Es el teorema espectral de un compacto visto en la pantalla.

> **En la práctica.** **Los compactos autoadjuntos están en el código del aprendizaje automático.** Un **núcleo** (*kernel*) simétrico y positivo, como el gaussiano de las máquinas de vectores de soporte de `scikit-learn` o de los procesos gaussianos, define un operador integral compacto autoadjunto, y `sklearn.decomposition.KernelPCA` calcula los vectores propios de su matriz de Gram, como $K_n$ aquí. `scipy.linalg.eigh` diagonaliza matrices simétricas densas y `scipy.sparse.linalg.eigsh` calcula solo los mayores valores propios de matrices enormes. En mecánica cuántica, los observables son operadores autoadjuntos en $L^2$ y los niveles de energía de un sistema confinado forman un espectro discreto, como el de $K$.

## Hacia dónde sigue: los problemas de Sturm-Liouville (en Ecuaciones en derivadas parciales) son este teorema en acción

El operador $K$ tiene una historia escondida. Si $g\in L^2[0,1]$ y $f=Kg$, entonces $f(0)=0$, $f'(1)=0$ y $-f''=g$: $K$ es la **inversa** del operador diferencial $L=-\dfrac{d^2}{dx^2}$ con las condiciones de borde $f(0)=0$ y $f'(1)=0$. Ese $L$ no está definido en todo $L^2$ y no es acotado (como la derivada del [cap. 2](https://aaramirez.github.io/mate-analisis-funcional/02-operadores-acotados.html)). Pero su inversa $K$ sí es compacta y autoadjunta, y el teorema espectral se aplica a $K$ y se traduce a $L$: $Lf=\mu f$ con $\mu_k=1/\lambda_k=(k-\tfrac12)^2\pi^2\to\infty$ y las mismas funciones propias.

*Diagrama: **El truco de la inversa.** De izquierda a derecha: el problema $-f''=\mu f$ con $f(0)=0$ y $f'(1)=0$ (operador $L$ no acotado, sin teorema espectral directo); la función de Green (*Green's function*) $G(x,y)=\min(x,y)$ y su operador integral $K=L^{-1}$ (compacto, autoadjunto); el teorema espectral de $K$ (valores propios $\lambda_k\to0$ y base ortonormal); y de vuelta, los valores propios de $L$, $\mu_k=1/\lambda_k$, con las mismas funciones propias, que dan el desarrollo $f=\sum c_k\sqrt2\operatorname{sen}((k-\tfrac12)\pi x)$ de cualquier $f\in L^2$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#11-diagrama-10))

Para $-(pu')'+qu=\mu wu$ con condiciones de borde, la función de Green es simétrica y de cuadrado integrable, el mismo argumento da valores propios $\mu_k\to\infty$ y funciones propias que son base de $L^2$: senos, cosenos o polinomios de Legendre según el problema. Los detalles (regularidad, qué series convergen puntualmente, el fenómeno de Gibbs) están en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html), que usa este teorema como herramienta.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Con $x=(1/n)\in\ell^2$ y $y=(1/n)$, calcula $\langle S^Nx,y\rangle$ y comprueba que tiende a $0$ más rápido que $\|T^Nx\|$.

**Pista.** $\langle S^Nx,y\rangle=\sum_k\frac1{k(k+N)}$. Usa $\frac1{k(k+N)}=\frac1N\big(\frac1k-\frac1{k+N}\big)$.

**Solución.** La suma telescópica da $H_N/N$ con $H_N=\sum_{k\le N}1/k$: $0{,}292897$, $0{,}051874$ y $0{,}007485$ para $N=10,100,1000$. La cota $\|x\|\|T^Ny\|$ da $0{,}3957$, $0{,}1279$ y $0{,}0405$: la débil baja como $\ln N/N$, más rápido que la cota, que baja como $1/\sqrt N$.

**Ejercicio 11.2** ★☆☆. Calcula el adjunto de $A=\begin{pmatrix}2&1\\0&1\end{pmatrix}$ (como operador en $\mathbb C^2$) y de $M_g$ con $g(x)=x+ix$ en $L^2[0,1]$. Decide si son autoadjuntos o normales.

**Pista.** La traspuesta conjugada; y $M_g^*=M_{\bar g}$.

**Solución.** $A^*=\begin{pmatrix}2&0\\1&1\end{pmatrix}$, y $AA^*=\begin{pmatrix}5&1\\1&1\end{pmatrix}\ne A^*A=\begin{pmatrix}4&2\\2&2\end{pmatrix}$: ni autoadjunta ni normal. $M_g^*=M_{x-ix}$, $M_gM_g^*=M_{|g|^2}=M_g^*M_g$: normal, y no autoadjunto porque $g$ no es real. Su espectro es el segmento de $0$ a $1+i$ (el rango de $g$), todo continuo.

**Ejercicio 11.3** ★★☆. Demuestra que $\ker T=\ker T^*$ si $T$ es normal, y que vectores propios de valores propios distintos de un normal son ortogonales.

**Pista.** Usa $\|Tx\|=\|T^*x\|$ para $T-\lambda I$, que también es normal.

**Solución.** $T-\lambda I$ es normal con adjunto $T^*-\bar\lambda I$, y $\|(T-\lambda I)x\|=\|(T^*-\bar\lambda I)x\|$. Con $\lambda=0$ da $\ker T=\ker T^*$, y en general $Tx=\lambda x$ equivale a $T^*x=\bar\lambda x$. Si $Tx=\lambda x$, $Ty=\mu y$, $\lambda\ne\mu$: $\lambda\langle x,y\rangle=\langle Tx,y\rangle=\langle x,T^*y\rangle=\langle x,\bar\mu y\rangle=\mu\langle x,y\rangle$, luego $\langle x,y\rangle=0$.

**Ejercicio 11.4** ★★☆. Sea $T=A+iB$ con $A,B$ autoadjuntos. Demuestra que $T$ es normal si y solo si $AB=BA$, y que si $T$ es normal entonces $\|T^2\|=\|T\|^2$.

**Pista.** $T^*=A-iB$. Para lo segundo, $\|T^2x\|=\|T^*Tx\|$ por la [Proposición 11.7](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-carac)(b).

**Solución.** $TT^*-T^*T=(A+iB)(A-iB)-(A-iB)(A+iB)=-2i(AB-BA)$. Para normal, $\|T^2x\|=\|T^*(Tx)\|$ por (b), así que $\|T^2\|=\|T^*T\|=\|T\|^2$ por la [Proposición 11.3](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-prop-adjunto)(c).

**Ejercicio 11.5** ★★☆. Calcula el espectro de $D_\lambda$ con $\lambda_n=1/n$. ¿Cuáles de sus puntos son valores propios, y de qué clase es el resto?

**Pista.** $D_\lambda$ es autoadjunto: la imagen es densa cuando el núcleo es $0$.

**Solución.** $D_\lambda e_n=\frac1ne_n$: $\{1/n\}\subseteq\sigma_p$. Si $\mu\ne1/n$ para todo $n$ y $\mu\ne0$, la inversa $D_{1/(\lambda_n-\mu)}$ es acotada (los $|\lambda_n-\mu|$ están separados de $0$): $\mu\in\rho$. En $\mu=0$, $D_\lambda$ es inyectivo y autoadjunto (imagen densa) pero no sobre ($(1/n)\in\ell^2$ viene de $(1,1,1,\dots)\notin\ell^2$). Así $\sigma=\{1/n\}\cup\{0\}$ y $0$ es espectro continuo. Coincide con el [Teorema 11.24](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-espectral): el operador es compacto autoadjunto y su espectro es la sucesión de valores propios más el $0$.

**Ejercicio 11.6** ★★★. Con $\lambda_k=1/((k-\tfrac12)^2\pi^2)$, comprueba $\sum_k\lambda_k=\tfrac12$ (la traza, $\int_0^1\min(x,x)\,dx$) y $\sum_k\lambda_k^2=\tfrac16=\iint\min(x,y)^2\,dx\,dy$.

**Pista.** Usa $\sum_{k\ge1}\frac1{(2k-1)^2}=\frac{\pi^2}8$ y $\sum_{k\ge1}\frac1{(2k-1)^4}=\frac{\pi^4}{96}$.

**Solución.** $\lambda_k=\frac4{\pi^2(2k-1)^2}$, luego $\sum\lambda_k=\frac4{\pi^2}\cdot\frac{\pi^2}8=\frac12$ y $\sum\lambda_k^2=\frac{16}{\pi^4}\cdot\frac{\pi^4}{96}=\frac16$. Del otro lado, $\int_0^1x\,dx=\frac12$ y $\iint\min^2=2\int_0^1\!\int_0^xy^2\,dy\,dx=2\int_0^1\frac{x^3}3dx=\frac16$. Que las dos sumas coincidan con las integrales es la identidad de Hilbert-Schmidt: la suma de los cuadrados de los valores propios es $\|k\|_{L^2}^2$.

**Ejercicio 11.7** ★★★. Demuestra que un $T\in L(H)$ envía sucesiones débilmente convergentes en sucesiones convergentes en norma si y solo si es compacto.

**Pista.** Para la vuelta, el teorema de la sucesión acotada con subsucesión débilmente convergente ([cap. 9](https://aaramirez.github.io/mate-analisis-funcional/09-topologias-debiles.html)).

**Solución.** ($\Leftarrow$) es la [Proposición 11.20](https://aaramirez.github.io/mate-analisis-funcional/11-operadores-en-espacios-de-hilbert.html#af11-ideal)(d). ($\Rightarrow$) Sea $(x_n)$ acotada. Por el cap. 9, tiene una subsucesión $x_{n_k}\rightharpoonup x$. Por hipótesis $Tx_{n_k}\to Tx$ en norma: una subsucesión convergente de $(Tx_n)$, luego $T$ es compacto.

## Con la IA

### Prompt para la IA: Ponme a prueba con operadores

```
Dame un operador concreto en $\ell^2$ o $L^2[0,1]$. Yo diré su adjunto, su clase (autoadjunto, normal, unitario, proyección, ninguna), si es compacto y su espectro, separando valores propios y resto. Corrige cada paso y, si me equivoco, dame un vector que lo muestre.
```

### Prompt para la IA: Revisa mi demostración del teorema espectral

```
Te voy a pasar mi demostración del teorema espectral para un compacto autoadjunto. Revisa que el primer valor propio salga de una sucesión que maximiza $|\langle Tx,x\rangle|$ y de la compacidad, que el complemento ortogonal sea invariante, que $\lambda_n\to0$ use compacidad y que la serie converja con la norma de $T$ restringido. Señala el primer error sin darme la demostración correcta.
```

## La idea clave

El adjunto $T^*$ cumple $\langle Tx,y\rangle=\langle x,T^*y\rangle$ y separa los operadores en clases (autoadjuntos, normales, unitarios, proyecciones). Hay tres maneras de converger en $L(H)$ (norma, fuerte, débil) y $P_N\to I$ ya muestra que no coinciden. El espectro de un operador puede ser un disco entero sin un solo valor propio, como el del desplazamiento. Los compactos son los límites en norma de rango finito, y para ellos hay una diagonalización. **Un operador compacto autoadjunto se diagonaliza en una base ortonormal, como una matriz simétrica.**

## Pruébate

### Pruébate

- **¿Qué es el adjunto de $T$ en un espacio de Hilbert?**
  Respuesta: El único operador con $\langle Tx,y\rangle=\langle x,T^*y\rangle$ para todo $x,y$; sale del teorema de Riesz-Fréchet.
- **¿Por qué el desplazamiento derecho $S$ no es normal?**
  Respuesta: Porque $S^*S=I$ pero $SS^*$ es la proyección sobre $\{e_1\}^\perp$, que es distinta.
- **¿Qué implicaciones hay entre convergencia en norma, fuerte y débil de operadores?**
  Respuesta: En norma implica fuerte y fuerte implica débil; $P_N\to I$ es fuerte y no en norma, y $S^N\to0$ es débil y no fuerte.
- **¿Cuál es el espectro del desplazamiento derecho y cuántos valores propios tiene?**
  Respuesta: El disco cerrado unidad, y ningún valor propio.
- **¿Cuándo es compacto un operador diagonal?**
  Respuesta: Si y solo si sus entradas $\lambda_n$ tienden a $0$.
- **¿Qué dice el teorema espectral de un compacto autoadjunto?**
  Respuesta: Que $Tx=\sum\lambda_n\langle x,e_n\rangle e_n$ con $e_n$ ortonormales, $\lambda_n$ reales no nulos y $\lambda_n\to0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los operadores de clase traza y de Hilbert-Schmidt en general, y las clases de Schatten que los incluyen?
   Pista: busca «Schatten class operator trace class».
2. ¿Cómo se define $f(T)$ para un autoadjunto, como $\sqrt T$ o $e^{itT}$ (cálculo funcional)?
   Pista: busca «continuous functional calculus self-adjoint operator».
3. ¿Qué dice la alternativa de Fredholm para $T-\lambda I$ con $T$ compacto?
   Pista: busca «Fredholm alternative compact operator».
4. ¿Qué es la descomposición en valores singulares de un operador compacto, y cómo se relaciona con la de una matriz?
   Pista: busca «singular value decomposition compact operator».

## Para saber más

### Para saber más

- [Compact operator on Hilbert space](https://en.wikipedia.org/wiki/Compact_operator_on_Hilbert_space) · los compactos de Hilbert y su teorema espectral, en inglés
- [Spectral theory of compact operators](https://en.wikipedia.org/wiki/Spectral_theory_of_compact_operators) · valores propios, alternativa de Fredholm y el caso autoadjunto, en inglés
- [Hermitian adjoint](https://en.wikipedia.org/wiki/Hermitian_adjoint) · el adjunto y sus propiedades, en inglés
- [Spectrum (functional analysis)](https://en.wikipedia.org/wiki/Spectrum_%28functional_analysis%29) · el espectro y sus partes, con ejemplos de desplazamientos, en inglés
- [Sturm–Liouville theory](https://en.wikipedia.org/wiki/Sturm%E2%80%93Liouville_theory) · el problema de valores propios de este capítulo, en inglés
- [scipy.linalg.eigh](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.eigh.html) · valores propios de matrices simétricas con SciPy, en inglés
- [scipy.sparse.linalg.eigsh](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.linalg.eigsh.html) · los mayores valores propios de matrices simétricas grandes, en inglés
- [KernelPCA en scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.KernelPCA.html) · el análisis de componentes principales con núcleos, en inglés
