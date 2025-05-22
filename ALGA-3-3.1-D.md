Zadanie 3.1 Wyznaczy¥c wszystkie warto¥sci w ̃asne danej macierzy (spektrum macierzy)
 oraz bazy i wymiary odpowiadajaæcych im przestrzeni w ̃asnych oraz zbadaj czy jest ona diagonalizowalna. 


$$D=\left[\begin{array}{rrr}
2 & -1 & 1 \\
1 & 1 & 1 \\
0 & 1 & 1
\end{array}\right]$$



### Rozwiązanie

Dana jest macierz 
$$
D=\begin{bmatrix} 2 & -1 & 1 \\ 1 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix}.
$$

#### Wyznaczenie wartości własnych

Obliczamy wielomian charakterystyczny:
$$
\det(D-\lambda I)=\det\begin{bmatrix} 2-\lambda & -1 & 1 \\ 1 & 1-\lambda & 1 \\ 0 & 1 & 1-\lambda \end{bmatrix}.
$$

Rozwijamy wyznacznik względem pierwszego wiersza:
$$
\det(D-\lambda I)=(2-\lambda)\det\begin{bmatrix} 1-\lambda & 1 \\ 1 & 1-\lambda \end{bmatrix} - (-1)\det\begin{bmatrix} 1 & 1 \\ 0 & 1-\lambda \end{bmatrix} + 1\det\begin{bmatrix} 1 & 1-\lambda \\ 0 & 1 \end{bmatrix}.
$$

Liczymy poszczególne wyznaczniki:
1) $$\det\begin{bmatrix} 1-\lambda & 1 \\ 1 & 1-\lambda \end{bmatrix}=(1-\lambda)^2-1=\lambda^2-2\lambda.$$
2) $$\det\begin{bmatrix} 1 & 1 \\ 0 & 1-\lambda \end{bmatrix}=1(1-\lambda)-0=1-\lambda.$$
3) $$\det\begin{bmatrix} 1 & 1-\lambda \\ 0 & 1 \end{bmatrix}=1\cdot1-0=1.$$

Podstawiając:
$$
\det(D-\lambda I)=(2-\lambda)(\lambda^2-2\lambda)+(1-\lambda)+1.
$$

Zauważamy, że 
$$
\lambda^2-2\lambda=\lambda(\lambda-2),
$$ 
więc
$$
\det(D-\lambda I)=(2-\lambda)\lambda(\lambda-2)+(1-\lambda)+1.
$$

Ponieważ $(2-\lambda)(\lambda-2) = -(2-\lambda)^2$, mamy:
$$
\det(D-\lambda I)=-\lambda(2-\lambda)^2+(2-\lambda).
$$

Wyłączamy czynnik $(2-\lambda)$:
$$
\det(D-\lambda I)=(2-\lambda)\Bigl[1-\lambda(2-\lambda)\Bigr].
$$

Obliczamy nawias:
$$
1-\lambda(2-\lambda)=1-2\lambda+\lambda^2=(\lambda-1)^2.
$$

Stąd:
$$
\det(D-\lambda I)=(2-\lambda)(\lambda-1)^2.
$$

Równanie charakterystyczne:
$$
(2-\lambda)(\lambda-1)^2=0,
$$
więc wartości własne to:
$$
\lambda=2 \quad \text{oraz} \quad \lambda=1 \text{ (mnożność algebraiczna 2)}.
$$

#### Wyznaczenie przestrzeni własnych

1) Dla $\lambda=2$, mamy:
$$
D-2I=\begin{bmatrix} 2-2 & -1 & 1 \\ 1 & 1-2 & 1 \\ 0 & 1 & 1-2 \end{bmatrix}=\begin{bmatrix} 0 & -1 & 1 \\ 1 & -1 & 1 \\ 0 & 1 & -1 \end{bmatrix}.
$$

Równania układu $(D-2I)x=0$:
\[
\begin{array}{rcl}
(1): & -y+z &= 0 \quad \Rightarrow\quad z=y,\\[1mm]
(2): & x-y+z &= 0 \quad \Rightarrow\quad x-y+y= x=0,\\[1mm]
(3): & y-z &= 0 \quad \Rightarrow\quad y=z.
\end{array}
\]
Wektor własny ma postać:
$$
\begin{bmatrix} 0 \\ y \\ y \end{bmatrix}=y\begin{bmatrix} 0 \\ 1 \\ 1 \end{bmatrix},\quad y\neq 0.
$$
Baza przestrzeni własnej dla $\lambda=2$: 
$$
\left\{\begin{bmatrix} 0 \\ 1 \\ 1 \end{bmatrix}\right\},
$$
wymiar $=1$.

2) Dla $\lambda=1$, mamy:
$$
D-I=\begin{bmatrix} 2-1 & -1 & 1 \\ 1 & 1-1 & 1 \\ 0 & 1 & 1-1 \end{bmatrix}=\begin{bmatrix} 1 & -1 & 1 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix}.
$$

Równania układu $(D-I)x=0$:
\[
\begin{array}{rcl}
(1): & x-y+z &= 0,\\[1mm]
(2): & x+z &= 0,\\[1mm]
(3): & y &= 0.
\end{array}
\]
Z (3) mamy $y=0$. Z (2) mamy $z=-x$. Wstawiając do (1):
$$
x-0+(-x)=0,
$$
co jest tożsamością. Wektor własny ma postać:
$$
\begin{bmatrix} x \\ 0 \\ -x \end{bmatrix}=x\begin{bmatrix} 1 \\ 0 \\ -1 \end{bmatrix},\quad x\neq 0.
$$
Baza przestrzeni własnej dla $\lambda=1$: 
$$
\left\{\begin{bmatrix} 1 \\ 0 \\ -1 \end{bmatrix}\right\},
$$
wymiar $=1$.

#### Diagonalizowalność

Macierz $D$ ma trzy wymiary, jednak suma wymiarów przestrzeni własnych wynosi $1+1=2$, co jest mniejsze od wymiaru macierzy (3). Stąd, macierz $D$ nie jest diagonalizowalna.