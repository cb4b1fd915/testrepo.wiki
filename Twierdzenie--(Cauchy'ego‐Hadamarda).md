
**Twierdzenie (Cauchy'ego-Hadamarda)**

Rozważmy szereg potęgowy:
$$ (*) \quad \sum_{n=0}^{\infty} a_{n}\left(x-x_{0}\right)^{n} $$
i niech
$$ \lambda=\limsup _{n \rightarrow \infty} \sqrt[n]{\left|a_{n}\right|} $$
Wówczas promień zbieżności $R$ tego szeregu jest równy:
$$
R=\left\{\begin{array}{ll}
0, & \text{gdy } \lambda=+\infty \\
+\infty, & \text{gdy } \lambda=0 \\
\frac{1}{\lambda}, & \text{gdy } 0<\lambda<+\infty
\end{array}\right.
$$

---

**Kluczowe definicje i twierdzenia używane w dowodzie:**

1.  **Szereg potęgowy:** Szereg funkcyjny postaci $\sum_{n=0}^{\infty} a_{n}\left(x-x_{0}\right)^{n}$, gdzie $a_n$ to współczynniki (liczby rzeczywiste lub zespolone), $x_0$ to środek szeregu, a $x$ to zmienna.
2.  **Granica górna (limsup):** Dla ciągu liczbowego $(b_n)$, granicą górną jest:
    $$ \limsup_{n \rightarrow \infty} b_n = \lim_{n \rightarrow \infty} \left( \sup_{k \ge n} b_k \right) $$
    Intuicyjnie, jest to największa wartość, do której dąży jakiś podciąg ciągu $(b_n)$. Jeśli ciąg jest nieograniczony z góry, limsup wynosi $+\infty$. Jeśli ciąg dąży do $-\infty$, limsup wynosi $-\infty$.
3.  **Promień zbieżności (R):** Dla danego szeregu potęgowego $\sum a_{n}\left(x-x_{0}\right)^{n}$, promień zbieżności $R \ge 0$ (może być $R=+\infty$) to taka liczba, że:
    *   szereg jest zbieżny bezwzględnie dla $|x-x_0| < R$,
    *   szereg jest rozbieżny dla $|x-x_0| > R$.
    Zachowanie szeregu dla $|x-x_0| = R$ wymaga osobnej analizy.
    Przedział $(x_0-R, x_0+R)$ nazywamy przedziałem zbieżności szeregu. W dowodzie zbiór $P$ oznacza zbiór punktów $x$, dla których szereg jest zbieżny.
4.  **Kryterium Cauchy'ego (pierwiastkowe) zbieżności szeregów liczbowych:**
    Niech dany będzie szereg liczbowy $\sum_{n=0}^{\infty} c_n$. Obliczmy granicę:
    $$ L = \limsup_{n \rightarrow \infty} \sqrt[n]{|c_n|} $$
    Wówczas:
    *   Jeśli $L < 1$, szereg $\sum c_n$ jest zbieżny bezwzględnie.
    *   Jeśli $L > 1$, szereg $\sum c_n$ jest rozbieżny.
    *   Jeśli $L = 1$, kryterium nie rozstrzyga o zbieżności szeregu.
5.  **Własności granicy górnej (limsup):**
    *   Jeśli $c \ge 0$, to $\limsup_{n \rightarrow \infty} (c \cdot b_n) = c \cdot \limsup_{n \rightarrow \infty} b_n$ (zakładając, że iloczyn nie jest typu $0 \cdot \infty$).
6.  **Zbieżność bezwzględna:** Szereg $\sum c_n$ jest zbieżny bezwzględnie, jeśli szereg wartości bezwzględnych $\sum |c_n|$ jest zbieżny. Zbieżność bezwzględna implikuje zbieżność.

---

**Dowód krok po kroku:**

Niech $x \in \mathbb{R}$ będzie dowolnym punktem. Rozważamy szereg potęgowy $(*)$ jako szereg liczbowy, gdzie wyrazy tego szeregu to $c_n(x) = a_n(x-x_0)^n$.
Połóżmy
$$ d_{x}:=\limsup _{n \rightarrow \infty} \sqrt[n]{\left|a_{n}\left(x-x_{0}\right)^{n}\right|} $$
Jest to dokładnie wartość $L$ z kryterium Cauchy'ego dla szeregu liczbowego $\sum a_{n}\left(x-x_{0}\right)^{n}$ (gdzie $c_n = a_n(x-x_0)^n$).

Zgodnie z **kryterium Cauchy'ego (4)**:
*   jeśli $d_{x}<1$, to szereg $\sum a_{n}\left(x-x_{0}\right)^{n}$ jest zbieżny bezwzględnie;
*   jeśli $d_{x}>1$, to szereg ten jest rozbieżny.

W dowodzie, $P$ oznacza zbiór tych $x$, dla których szereg jest zbieżny. Zatem, jeśli $d_x < 1$, to szereg jest zbieżny bezwzględnie, a więc jest zbieżny, co oznacza $x \in P$.

Kluczowym krokiem jest uproszczenie wyrażenia na $d_x$:
$$
\begin{aligned}
d_{x} & =\limsup _{n \rightarrow \infty} \sqrt[n]{\left|a_{n}\left(x-x_{0}\right)^{n}\right|} \\
& =\limsup _{n \rightarrow \infty} \left( \sqrt[n]{\left|a_{n}\right|} \cdot \sqrt[n]{\left|\left(x-x_{0}\right)^{n}\right|} \right) \\
& =\limsup _{n \rightarrow \infty} \left( \sqrt[n]{\left|a_{n}\right|} \cdot \left|x-x_{0}\right| \right)
\end{aligned}
$$
Ponieważ $|x-x_0|$ jest stałą nieujemną względem $n$, możemy ją wyłączyć przed granicę górną, korzystając z **własności limsup (5)**:
$$ d_{x} = \left|x-x_{0}\right| \cdot \limsup _{n \rightarrow \infty} \sqrt[n]{\left|a_{n}\right|} $$
Z definicji $\lambda = \limsup _{n \rightarrow \infty} \sqrt[n]{\left|a_{n}\right|}$, otrzymujemy:
$$ d_{x}=\lambda\left|x-x_{0}\right| $$
Teraz rozważymy trzy przypadki dla wartości $\lambda$:

**(1) Jeśli $\lambda=0$:**
Wówczas dla dowolnego $x \in \mathbb{R}$:
$$ d_{x} = 0 \cdot \left|x-x_{0}\right| = 0 $$
Ponieważ $d_x = 0 < 1$ dla każdego $x \in \mathbb{R}$, na mocy kryterium Cauchy'ego zbieżności szeregów liczbowych, szereg $\sum a_{n}\left(x-x_{0}\right)^{n}$ jest bezwzględnie zbieżny dla każdego $x \in \mathbb{R}$.
Skoro szereg jest zbieżny dla wszystkich $x \in \mathbb{R}$, to zbiór punktów zbieżności $P = \mathbb{R}$.
Z **definicji promienia zbieżności (3)**, jeśli szereg jest zbieżny dla wszystkich $x$, to $R = +\infty$.
To zgadza się z tezą twierdzenia dla $\lambda=0$.

**(2) Jeśli $\lambda=+\infty$:**
Rozważmy dwa podprzypadki:
*   **Gdy $x = x_0$**:
    Wtedy $(x-x_0)^n = 0^n$. Dla $n \ge 1$, $a_n(x-x_0)^n = 0$. Dla $n=0$, $a_0(x-x_0)^0 = a_0$.
    Szereg $\sum a_{n}\left(x-x_{0}\right)^{n}$ redukuje się do $a_0$ (lub $a_0 + 0 + 0 + \dots$), który jest zbieżny (do $a_0$).
    W tym przypadku $d_{x_0} = \limsup _{n \rightarrow \infty} \sqrt[n]{\left|a_{n}\left(x_{0}-x_{0}\right)^{n}\right|}$. Dla $n \ge 1$, argumentem limsup jest $\sqrt[n]{0} = 0$. Zatem $d_{x_0}=0$.
*   **Gdy $x \neq x_0$**:
    Wtedy $|x-x_0| > 0$. Mamy $d_{x} = \lambda\left|x-x_{0}\right|$. Skoro $\lambda=+\infty$ i $|x-x_0|>0$, to:
    $$ d_x = (+\infty) \cdot (\text{liczba dodatnia}) = +\infty $$
    Ponieważ $d_x = +\infty > 1$, na mocy kryterium Cauchy'ego, szereg $\sum a_{n}\left(x-x_{0}\right)^{n}$ jest rozbieżny dla $x \neq x_0$.
    Zatem szereg jest zbieżny tylko dla $x=x_0$. Oznacza to, że zbiór punktów zbieżności $P = \{x_0\}$.
    Z **definicji promienia zbieżności (3)**, jeśli szereg jest zbieżny tylko w punkcie $x_0$, to $R=0$.
    To zgadza się z tezą twierdzenia dla $\lambda=+\infty$.

**(3) Niech $0 < \lambda < +\infty$:**
Mamy $d_x = \lambda |x-x_0|$.
Szereg jest zbieżny bezwzględnie (a więc zbieżny, czyli $x \in P$), gdy $d_x < 1$.
$$ d_x < 1 \iff \lambda |x-x_0| < 1 $$
Ponieważ $0 < \lambda < +\infty$, $\lambda$ jest liczbą dodatnią. Możemy podzielić nierówność przez $\lambda$:
$$ |x-x_0| < \frac{1}{\lambda} $$
Zatem szereg jest zbieżny bezwzględnie dla wszystkich $x$ spełniających $|x-x_0| < \frac{1}{\lambda}$.
Z **definicji promienia zbieżności (3)**, $R$ jest kresem górnym zbioru takich $r \ge 0$, że szereg jest zbieżny dla $|x-x_0| < r$. Ponieważ szereg jest zbieżny dla wszystkich $x$ w przedziale $(x_0 - 1/\lambda, x_0 + 1/\lambda)$, to musi być $R \ge \frac{1}{\lambda}$.

Teraz pokażemy, że $R$ nie może być większe niż $\frac{1}{\lambda}$. Udowodnimy to przez sprzeczność.
Przypuśćmy, że $R > \frac{1}{\lambda}$.
Z definicji $R$ jako promienia zbieżności, szereg jest zbieżny dla wszystkich $x$ takich, że $|x-x_0| < R$.
Jeśli $R > \frac{1}{\lambda}$, to istnieje $x_1$ takie, że
$$ \frac{1}{\lambda} < |x_1 - x_0| < R $$
(Możemy wybrać np. $|x_1-x_0| = \frac{1}{2} (\frac{1}{\lambda} + R)$).
Ponieważ $|x_1 - x_0| < R$, to z definicji promienia zbieżności, szereg $\sum a_n(x_1-x_0)^n$ jest zbieżny. Zatem $x_1 \in P$.

Z drugiej strony, dla tego punktu $x_1$, obliczmy $d_{x_1}$:
$$ d_{x_1} = \lambda |x_1 - x_0| $$
Ponieważ założyliśmy, że $|x_1 - x_0| > \frac{1}{\lambda}$, i $\lambda > 0$, to mnożąc obie strony nierówności $|x_1 - x_0| > \frac{1}{\lambda}$ przez $\lambda$ dostajemy:
$$ \lambda |x_1 - x_0| > \lambda \cdot \frac{1}{\lambda} $$
$$ d_{x_1} > 1 $$
Zgodnie z kryterium Cauchy'ego, jeśli $d_{x_1} > 1$, to szereg $\sum a_n(x_1-x_0)^n$ jest rozbieżny.
Otrzymaliśmy sprzeczność:
*   Z faktu, że $|x_1 - x_0| < R$, wynika, że szereg w $x_1$ jest zbieżny ($x_1 \in P$).
*   Z faktu, że $|x_1 - x_0| > \frac{1}{\lambda}$, wynika, że $d_{x_1} > 1$, a więc szereg w $x_1$ jest rozbieżny.

Sprzeczność ta wynika z założenia, że $R > \frac{1}{\lambda}$. Zatem to założenie musi być fałszywe.
Skoro $R \ge \frac{1}{\lambda}$ i nieprawda, że $R > \frac{1}{\lambda}$, to musi być $R = \frac{1}{\lambda}$.
To zgadza się z tezą twierdzenia dla $0 < \lambda < +\infty$.

---

**Podsumowanie dowodu:**
Dowód opiera się na zastosowaniu kryterium Cauchy'ego zbieżności szeregów liczbowych do szeregu potęgowego $\sum a_n(x-x_0)^n$. Kluczowe jest przekształcenie wyrażenia $d_x = \limsup \sqrt[n]{|a_n(x-x_0)^n|}$ do postaci $d_x = \lambda |x-x_0|$, gdzie $\lambda = \limsup \sqrt[n]{|a_n|}$. Następnie, analizując warunki $d_x < 1$ (zbieżność) i $d_x > 1$ (rozbieżność) w zależności od wartości $\lambda$ (0, $+\infty$, lub $0 < \lambda < +\infty$), dochodzimy do wzoru na promień zbieżności $R$. W przypadku $0 < \lambda < +\infty$, dowód wykorzystuje rozumowanie przez sprzeczność, aby pokazać, że $R$ nie może być ani mniejsze, ani większe od $1/\lambda$.

Wszystkie kroki zostały przeprowadzone, a twierdzenie zostało udowodnione.