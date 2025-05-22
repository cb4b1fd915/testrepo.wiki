Zadanie 3.1 Wyznaczy¥c wszystkie warto¥sci w ̃asne danej macierzy (spektrum macierzy)
 oraz bazy i wymiary odpowiadajaæcych im przestrzeni w ̃asnych oraz zbadaj czy jest ona diagonalizowalna. 


$$D=\left[\begin{array}{rrr}
2 & -1 & 1 \\
1 & 1 & 1 \\
0 & 1 & 1
\end{array}\right]$$

### Rozwiązanie

Dana macierz:  

$$
D=\begin{bmatrix} 2 & -1 & 1 \\ 1 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix}.
$$

#### Wyznaczenie wartości własnych

Wyznaczamy wielomian charakterystyczny, licząc  
  

$$
\det(D-\lambda I)=\det\begin{bmatrix} 2-\lambda & -1 & 1 \\ 1 & 1-\lambda & 1 \\ 0 & 1 & 1-\lambda \end{bmatrix}.
$$

Rozwijamy wyznacznik względem pierwszego wiersza:
  

$$
\det(D-\lambda I)=(2-\lambda)\det\begin{bmatrix} 1-\lambda & 1 \\ 1 & 1-\lambda \end{bmatrix} - (-1)\det\begin{bmatrix} 1 & 1 \\ 0 & 1-\lambda \end{bmatrix} + 1\det\begin{bmatrix} 1 & 1-\lambda \\ 0 & 1 \end{bmatrix}.
$$

Obliczamy pomocnicze wyznaczniki:

1)  

$$
\det\begin{bmatrix} 1-\lambda & 1 \\ 1 & 1-\lambda \end{bmatrix}=(1-\lambda)^2-1=\lambda^2-2\lambda.
$$

2)  

$$
\det\begin{bmatrix} 1 & 1 \\ 0 & 1-\lambda \end{bmatrix}=1-\lambda.
$$

3)  

$$
\det\begin{bmatrix} 1 & 1-\lambda \\ 0 & 1 \end{bmatrix}=1.
$$

Podstawiając uzyskujemy:
  

$$
\det(D-\lambda I)=(2-\lambda)(\lambda^2-2\lambda)+(1-\lambda)+1.
$$

Zauważamy, że  

$$
\lambda^2-2\lambda = \lambda(\lambda-2).
$$

Zatem:

$$
\det(D-\lambda I)=(2-\lambda)\lambda(\lambda-2)+(1-\lambda)+1.
$$

Skoro $(2-\lambda)(\lambda-2)= - (2-\lambda)^2$, to mamy:
  

$$
\det(D-\lambda I)=-\lambda(2-\lambda)^2+(2-\lambda).
$$

Wyłączając czynnik $(2-\lambda)$, otrzymujemy:
  

$$
\det(D-\lambda I)=(2-\lambda)[1-\lambda(2-\lambda)].
$$

Obliczamy nawias:
  

$$
1-\lambda(2-\lambda)=1-2\lambda+\lambda^2=(\lambda-1)^2.
$$

Stąd:
  

$$
\det(D-\lambda I)=(2-\lambda)(\lambda-1)^2.
$$

Równanie charakterystyczne  
  

$$
(2-\lambda)(\lambda-1)^2=0
$$

daje wartości własne:
  

$$
\lambda=2 \quad \text{oraz} \quad \lambda=1 \quad (\text{mnożność algebraiczna }2).
$$

#### Wyznaczenie przestrzeni własnych

1) Dla $\lambda=2$:

Obliczamy macierz  
  

$$
D-2I=\begin{bmatrix} 2-2 & -1 & 1 \\ 1 & 1-2 & 1 \\ 0 & 1 & 1-2 \end{bmatrix}=\begin{bmatrix} 0 & -1 & 1 \\ 1 & -1 & 1 \\ 0 & 1 & -1 \end{bmatrix}.
$$

Układ $(D-2I)x=0$ prowadzi do równań:
  

$$
- y + z = 0,\quad x - y + z = 0,\quad y - z = 0.
$$

Z pierwszego i trzeciego równania mamy $z=y$. Podstawiając do drugiego, otrzymujemy $x=0$.  
Wektory własne mają postać:
  

$$
\begin{bmatrix} 0 \\ y \\ y \end{bmatrix}= y\begin{bmatrix} 0 \\ 1 \\ 1 \end{bmatrix},\quad y\neq 0.
$$

Baza przestrzeni własnej dla $\lambda=2$:  

$$
\{\begin{bmatrix} 0 \\ 1 \\ 1 \end{bmatrix}\},
$$

wymiar $=1$.

2) Dla $\lambda=1$:

Obliczamy macierz  
  

$$
D-I=\begin{bmatrix} 2-1 & -1 & 1 \\ 1 & 1-1 & 1 \\ 0 & 1 & 1-1 \end{bmatrix}=\begin{bmatrix} 1 & -1 & 1 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix}.
$$

Układ $(D-I)x=0$ daje równania:  
  

$$
x - y + z = 0,\quad x + z = 0,\quad y = 0.
$$

Z trzeciego równania mamy $y=0$, a z drugiego $z=-x$. Podstawiając do pierwszego:  
  

$$
x-0-x=0,
$$

co jest tożsamością.  
Wektory własne mają postać:
  

$$
\begin{bmatrix} x \\ 0 \\ -x \end{bmatrix}= x\begin{bmatrix} 1 \\ 0 \\ -1 \end{bmatrix},\quad x\neq 0.
$$

Baza przestrzeni własnej dla $\lambda=1$:  

$$
\left\{\begin{bmatrix} 1 \\ 0 \\ -1 \end{bmatrix}\right\},
$$

wymiar $=1$.

#### Diagonalizowalność

Macierz $D$ jest wymiaru $3$, natomiast suma wymiarów przestrzeni własnych wynosi $1+1=2$, co jest mniejsze od pełnego wymiaru $\mathbb{R}^3$.  
Stąd macierz $D$ nie jest diagonalizowalna.