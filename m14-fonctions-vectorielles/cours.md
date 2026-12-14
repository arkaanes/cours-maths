# m14 — Fonctions vectorielles

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Fonctions vectorielles de variable réelle », `14_fctsvect.pdf` (Drive, dossier Cours, id `1ZVQkndxw7t8QdH_3bnmMPmx4TpI9RwnW`), 16 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly. Le poly contient quelques corrigés d'exemples en bleu : ils sont recopiés et signalés « *Corrigé (en bleu dans le poly)* ».
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Dérivation (1.1 Définitions ; 1.2 Opérations ; 1.3 Classe $\mathscr C^k$) — 2 Intégration (2.1 Définitions ; 2.2 Sommes de Riemann ; 2.3 Propriétés de l'intégrale sur un segment) — 3 Théorèmes fondamentaux de l'analyse (3.1 Théorème fondamental de l'intégration ; 3.2 Inégalité des accroissements finis ; 3.3 Trois formules de Taylor) — 4 Vecteurs tangents à une partie — 5 Exercices.

- De façon originale, on pose $\mathbb K = \mathbb R$ ou $\mathbb K = \mathbb C$.
- Les fonctions réelles (ou complexes) de <u>variable réelle</u> ont été étudiées en première année : dérivation, classe $\mathscr C^k$, intégration sur un segment des fonctions continues par morceaux.
- On souhaite étendre ces notions au cas des fonctions de <u>variable réelle</u> à valeurs vectorielles.

Une fois pour toutes, on se donne un espace vectoriel normé $E$ de <u>**dimension finie**</u> égale à $n$.
- Les fonctions considérées seront à valeurs dans $E$ et définies sur un intervalle $I$ de $\mathbb R$ d'intérieur non vide.

---

## 1 Dérivation (p. 1)

### 1.1 Définitions

**Définition 1 (dérivée en un point)**
Soient $f : I \to E$ et $a \in I$.
1. La fonction $f$ est *dérivable en $a$* si
   $$\lim_{t \to a} \frac{f(t) - f(a)}{t - a} \text{ existe et si elle est finie.}$$
   Dans ce cas, le *vecteur dérivé de $f$ en $a$* est
   $$\boxed{f'(a) := \lim_{t \to a} \frac{f(t) - f(a)}{t - a}}.$$
2. La fonction $f$ est *dérivable à gauche en $a$* si
   $$\lim_{\substack{t \to a \\ t < a}} \frac{f(t) - f(a)}{t - a} \text{ existe et si elle est finie.}$$
   Dans ce cas, le *vecteur dérivée de $f$ à gauche en $a$* est
   $$f'_g(a) := \lim_{\substack{t \to a \\ t < a}} \frac{f(t) - f(a)}{t - a}.$$
3. La fonction $f$ est *dérivable à droite en $a$* si
   $$\lim_{\substack{t \to a \\ t > a}} \frac{f(t) - f(a)}{t - a} \text{ existe et si elle est finie.}$$
   Dans ce cas, le *vecteur dérivée de $f$ à droite en $a$* est
   $$f'_d(a) := \lim_{\substack{t \to a \\ t > a}} \frac{f(t) - f(a)}{t - a}.$$

**Remarques** (p. 2)
- i. *Bien sûr, la dérivabilité implique la continuité. (Même preuve qu'en première année.)*
- ii. *Interprétation cinématique. Si la variable $t$ représente le temps, $f(t)$ repère un point mobile se déplaçant dans $E$. S'il est défini, le vecteur $f'(a)$ est le vecteur vitesse à l'instant $a$. De même, sous réserve d'existence, $f''(a)$ sera l'accélération à l'instant $a$.*
- iii. *La fonction $f$ est dérivable sur $I$ si elle est dérivable en tout point de $I$.*

**Proposition 1 (caractérisation de la dérivabilité)**
Soit $f : I \to E$ et $a \in I$ tel que $a$ n'est pas une borne de $I$.
La fonction $f$ est dérivable en $a$ si et seulement si $f$ est dérivable à gauche et à droite en $a$ **et** si $\boldsymbol{f'_g(a) = f'_d(a)}$.

*Démonstration.* Caractérisation de la limite du taux d'accroissement par ses limites à gauche et à droite. ⊠

**Proposition 2 (caractérisation par les fonctions coordonnées)**
Soient $f : I \to E$, $a \in I$ et $\mathscr B = (e_1, \dots, e_n)$ une base de $E$. On note
$$\forall t \in I, \quad f(t) = f_1(t)e_1 + \dots + f_n(t)e_n,$$
où les fonctions $f_i : I \to \mathbb K$ sont *les fonctions coordonnées* de $f$ dans la base $\mathscr B$.
1. La fonction vectorielle $f$ est dérivable en $a$ si et seulement si les fonctions scalaires $f_i$ sont dérivables en $a$. Dans ce cas,
   $$f'(a) = f'_1(a)e_1 + \dots + f'_n(a)e_n.$$
2. La fonction vectorielle $f$ est dérivable sur $I$ si et seulement si les fonctions scalaires $f_i$ sont dérivables sur $I$. Dans ce cas,
   $$f' = f'_1 e_1 + \dots + f'_n e_n.$$

*(Dérivée coordonnées par coordonnées.)*

*Démonstration.* Il suffit de démontrer le premier point. Observons un taux d'accroissement en $a$ :
$$\forall t \in I \setminus \{a\}, \quad \frac{f(t) - f(a)}{t - a} = \frac{f_1(t) - f_1(a)}{t - a}e_1 + \dots + \frac{f_n(t) - f_n(a)}{t - a}e_n.$$
Le résultat en découle en caractérisant la limite coordonnée par coordonnée. ⊠

**Théorème 3 (caractérisation de la dérivabilité par un développement limité à l'ordre 1)**
Soient $f : I \to E$ et $a \in I$. La fonction $f$ est dérivable en $a$ si et seulement si $f$ admet en $a$ un développement limité à l'ordre 1 :
$$f(t) \underset{t \to a}{=} \alpha + (t - a)\beta + o(t - a).$$
Dans ce cas
$$\alpha = f(a) \quad\text{et}\quad \beta = f'(a).$$

*Démonstration.* Même preuve qu'en première année. ⊠

**Exemple 1 (dérivée d'une fonction matricielle)**
Dériver $R : \theta \in \mathbb R \mapsto \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix} \in \mathscr M_2(\mathbb R)$.

*Corrigé (en bleu dans le poly).* (p. 3) Les quatre coefficients sont des fonctions dérivables. Ce sont les fonctions coordonnées dans la base canonique de $\mathscr M_2(\mathbb R)$. Donc $R$ est une fonction dérivable et en dérivant les coordonnées,
$$\forall \theta \in \mathbb R, \quad R'(\theta) = \begin{pmatrix} -\sin\theta & -\cos\theta \\ \cos\theta & -\sin\theta \end{pmatrix} = R\left(\theta + \frac\pi2\right).$$

### 1.2 Opérations (p. 3)

**Proposition 4 (combinaison linéaire)**
Soient $f, g : I \to E$, $(\lambda, \mu) \in \mathbb K$ et $a \in I$.
1. Si $f$ et $g$ sont dérivables en $a$ alors $\lambda f + \mu g$ est dérivable en $a$ et
   $$(\lambda f + \mu g)'(a) = \lambda f'(a) + \mu g'(a).$$
2. Si $f$ et $g$ sont dérivables sur $I$ alors $\lambda f + \mu g$ est dérivable sur $I$ et
   $$(\lambda f + \mu g)' = \lambda f' + \mu g'.$$

*Démonstration.* Il suffit de montrer le premier point. L'observation du taux d'accroissement
$$\forall t \in I \setminus \{a\}, \quad \frac{\left(\lambda f(t) + \mu g(t)\right) - \left(\lambda f(a) + \mu g(a)\right)}{t - a} = \lambda\frac{f(t) - f(a)}{t - a} + \mu\frac{g(t) - g(a)}{t - a}$$
conclut en passant à la limite quand $t \to a$. ⊠

**Remarque**
*Soient $f : I \to F$ une fonction et $L : F \to E$ une application linéaire. On autorise (abusivement) la notation $L(f)$ pour désigner $L \circ f$.*

**Théorème 5 (dérivé d'une expression linéaire)**
Soit $f : I \to F$ une fonction, $F$ étant un $\mathbb K$-espace vectoriel de dimension finie.
Soit $L : F \to E$ une application linéaire.
1. Si $f$ est dérivable en $a \in I$ alors $L(f)$ est dérivable en $a$ et
   $$L(f)'(a) = L\left(f'(a)\right).$$
2. Si $f$ est dérivable sur $I$ alors $L(f)$ est dérivable sur $I$ et
   $$L(f)' = L\left(f'\right).$$

*C'est une généralisation de la formule $(\lambda f)' = \lambda f'$.*

*Démonstration.* Il suffit de montrer le premier point. Par linéarité de $L$, le taux d'accroissement devient
$$\forall t \in I \setminus \{a\}, \quad \frac{L\left(f(t)\right) - L\left(f(a)\right)}{t - a} = L\left(\frac{f(t) - f(a)}{t - a}\right).$$
L'application <u>linéaire</u> $L$ est continue sur l'espace vectoriel normé <u>de dimension finie</u> $F$, si bien que
$$\lim_{t \to a} L\left(\frac{f(t) - f(a)}{t - a}\right) = L\left(f'(a)\right).$$
Tout est dit. ⊠

**Remarque** (p. 4)
*Soient des fonctions $f_i : I \to E_i$, $1 \leqslant i \leqslant p$, et $M : E_1 \times \dots \times E_p \to E$ une application $p$-linéaire. On autorise (abusivement) la notation $M(f_1, \dots, f_p)$ pour désigner $M \circ (f_1, \dots, f_p)$.*

**Théorème 6 (dérivée d'une expression multilinéaire)**
Soient $E_1, \dots, E_p$ des espaces vectoriels de dimension finie.
Soient $f_i : I \to E_i$, $1 \leqslant i \leqslant p$, des fonctions.
Soit $M : E_1 \times \dots \times E_p \to E$ une application $p$-linéaire.
1. Si les $f_i$ sont toutes dérivables en $a \in I$ alors $M(f_1, \dots, f_p)$ est dérivable en $a$ et
   $$M(f_1, \dots, f_p)'(a) = \sum_{j=1}^p M\left(f_1(a), \dots, f_{j-1}(a), f'_j(a), f_{j+1}(a), \dots, f_p(a)\right).$$
2. Si les $f_i$ sont toutes dérivables sur $I$ alors $M(f_1, \dots, f_p)$ est dérivable sur $I$ et
   $$M(f_1, \dots, f_p)' = \sum_{j=1}^p M\left(f_1, \dots, f_{j-1}, f'_j, f_{j+1}, \dots, f_p\right).$$

   *Le symbole de dérivation se déplace d'une fonction à l'autre dans la somme.*

*Démonstration.* Il suffit de démontrer le premier point. On écrit le taux d'accroissement
$$\forall t \in I \setminus \{a\}, \quad \tau(t) = \frac{M\left(f_1(t), \dots, f_p(t)\right) - M\left(f_1(a), \dots, f_p(a)\right)}{t - a}.$$
Par un télescopage,
$$\begin{aligned}
\tau(t) &= \frac{1}{t - a}\sum_{j=1}^p \left( M\left(f_1(a), \dots, f_{j-1}(a), f_j(t), \dots, f_p(t)\right) - M\left(f_1(a), \dots, f_j(a), f_{j+1}(t), \dots, f_p(t)\right) \right) \\
&= \sum_{j=1}^p M\left(f_1(a), \dots, f_{j-1}(a), \frac{f_j(t) - f_j(a)}{t - a}, f_{j+1}(t), \dots, f_p(t)\right) \quad \text{(linéarité par rapport à la } j^e \text{ variable).}
\end{aligned}$$
Par dérivabilité (et continuité) des $f_k$,
$$\lim_{t \to a} f_k(t) = f_k(a) \quad\text{et}\quad \lim_{t \to a} \frac{f_j(t) - f_j(a)}{t - a} = f'_j(a).$$
Comme $E_1, \dots, E_p$ sont de dimension finie, l'application $p$-linéaire $M$ est continue, si bien que l'on obtient
$$\lim_{t \to a} \tau(t) = \sum_{j=1}^p M\left(f_1(a), \dots, f_{j-1}(a), f'_j(a), f_{j+1}(a), \dots, f_p(a)\right). \quad ⊠$$

**Corollaire 7 (dérivé d'une expression bilinéaire)**
Soient $E_1$ et $E_2$ deux espaces vectoriels de dimension finie.
Soient $f_1 : I \to E_1$ et $f_2 : I \to E_2$ deux fonctions.
Soit $B : E_1 \times E_2 \to E$ une application bilinéaire.
1. Si $f_1$ et $f_2$ sont dérivables en $a \in I$ alors $B(f_1, f_2)$ est dérivable en $a$ et
   $$B(f_1, f_2)'(a) = B\left(f'_1(a), f_2(a)\right) + B\left(f_1(a), f'_2(a)\right).$$
2. Si $f_1$ et $f_2$ sont dérivables sur $I$ alors $B(f_1, f_2)$ est dérivable sur $I$ et
   $$B(f_1, f_2)' = B(f'_1, f_2) + B(f_1, f'_2).$$

*C'est une généralisation de la dérivée d'un produit $(uv)' = u'v + uv'$. Le produit est bilinéaire…*

*Démonstration.* (p. 5) C'est le cas $p = 2$ du théorème. ⊠

**Théorème 8 (composition)**
Soient $f : I \to E$ et $\varphi : J \to I$ deux fonctions, $J$ étant un intervalle de $\mathbb R$.
1. Si $\varphi$ est dérivable en $a \in J$ et $f$ est dérivable en $\varphi(a) \in I$, alors $f \circ \varphi$ est dérivable en $a$ et
   $$(f \circ \varphi)'(a) = \varphi'(a)f'\left(\varphi(a)\right).$$
2. Si $\varphi$ est dérivable sur $J$ et $f$ est dérivable sur $I$, alors $f \circ \varphi$ est dérivable sur $J$ et
   $$(f \circ \varphi)' = \varphi' \times \left(f' \circ \varphi\right).$$

*Démonstration.* Écrivons les développements limités à l'ordre 1 :
$$f(s) \underset{s \to \varphi(a)}{=} f\left(\varphi(a)\right) + \left(s - \varphi(a)\right)f'\left(\varphi(a)\right) + o\left(s - \varphi(a)\right)$$
$$\varphi(t) \underset{t \to a}{=} \varphi(a) + (t - a)\varphi'(a) + o(t - a).$$
Par continuité de $\varphi$ en $a$, $s = \varphi(t)$ tend vers $\varphi(a)$ quand $t$ tend vers $a$. En composant les deux développements limités, on obtient après simplifications
$$f\left(\varphi(t)\right) \underset{t \to a}{=} f\left(\varphi(a)\right) + (t - a)\varphi'(a)f'\left(\varphi(a)\right) + o(t - a).$$
L'existence de ce développement limité à l'ordre 1 justifie à la fois la dérivabilité de $f \circ \varphi$ en $a$ et
$$(f \circ \varphi)'(a) = \varphi'(a)f'\left(\varphi(a)\right). \quad ⊠$$

**Remarque 1 (produit scalaire et déterminant)**
1. On suppose que $E$ est un espace euclidien. Soient $f, g : I \to E$ deux fonctions dérivables. Le produit scalaire étant bilinéaire, on sait que la fonction
   $$\langle f \mid g \rangle \text{ est dérivable et } \langle f \mid g \rangle' = \langle f' \mid g \rangle + \langle f \mid g' \rangle.$$
2. Soit $f : I \to \mathscr M_n(\mathbb K)$. On note $C_1(t), \dots, C_n(t)$ les colonnes de la matrice carrée $f(t)$ :
   $$f(t) = \left(\begin{array}{c|c|c} C_1(t) & \dots & C_n(t) \end{array}\right).$$
   On suppose $f$ dérivable. Alors les coefficients de la fonction matricielle $t \mapsto f(t)$ sont des fonctions dérivables, donc les fonctions $t \mapsto C_j(t)$ sont dérivables (dérivabilité coordonnée par coordonnée). Le déterminant étant multilinéaire en les colonnes, on sait que la fonction
   $$\Delta : t \mapsto \det f(t) \text{ est dérivable et } \Delta'(t) = \det\left(C'_1(t), C_2(t), \dots, C_n(t)\right) + \dots + \det\left(C_1(t), \dots, C_{n-1}(t), C'_n(t)\right).$$

**Exemple 2 (dérivée du CARRÉ de la norme)**
On suppose que $E$ est un espace euclidien et on note $\| \ \|$ sa norme euclidienne. Soit $f : I \to E$ dérivable.
- a. Montrer que $\|f\|^2$ est dérivable et calculer sa dérivée.
- b. Si $\|f\|$ est constante, montrer que $f \perp f'$.

### 1.3 Classe $\mathscr C^k$ (p. 6)

**Définition 2 (dérivée $n^e$)**
Soit $f : I \to E$.
Pour $k \in \mathbb N$, on définit par récurrence « *$f$ est $k$ fois dérivable sur $I$* » et, lorsqu'elle est définie, la fonction dérivée $k^e$ de $f$ que l'on note $f^{(k)}$.
- Par convention, $f$ est $0$ fois dérivable. On pose $f^{(0)} = f$.
- On dit que $f$ est $k+1$ *fois dérivable sur $I$* si $f$ est $k$ fois dérivable sur $I$ et si $f^{(k)}$ est dérivable sur $I$. On pose alors
  $$f^{(k+1)} = \left(f^{(k)}\right)'.$$

**Définition 3 (classes $\mathscr C^k$ et $\mathscr C^\infty$)**
Soient $f : I \to E$ et $k \in \mathbb N$.
1. La fonction $f$ est *de classe $\mathscr C^k$* sur $I$ si $f$ est $k$ fois dérivable **et $f^{(k)}$ est continue sur $I$**.
2. La fonction $f$ est *de classe $\mathscr C^\infty$* sur $I$ si $f$ est de classe $\mathscr C^k$ pour tout $k \in \mathbb N$.

**Proposition 9 (opérations sur les fonctions de classe $\mathscr C^k$)**
On se donne $k \in \mathbb N$.
1. *combinaison linéaire*
   Soient $f, g : I \to E$ de classe $\mathscr C^k$ et $(\lambda, \mu) \in \mathbb K$. Alors $\lambda f + \mu g$ est de classe $\mathscr C^k$ et
   $$(\lambda f + \mu g)^{(k)} = \lambda f^{(k)} + \mu g^{(k)}.$$
2. *expression linéaire*
   Soit $f : I \to F$ une fonction de classe $\mathscr C^k$, $F$ étant un $\mathbb K$-espace vectoriel de dimension finie.
   Soit $L : F \to E$ une application linéaire.
   Alors $L(f)$ est de classe $\mathscr C^k$ et
   $$L(f)^{(k)} = L\left(f^{(k)}\right).$$
3. *expression bilinéaire*
   Soient $E_1$ et $E_2$ deux espaces vectoriels de dimension finie.
   Soient $f_1 : I \to E_1$ et $f_2 : I \to E_2$ deux fonctions de classe $\mathscr C^k$.
   Soit $B : E_1 \times E_2 \to E$ une application bilinéaire.
   Alors $B(f,g)$ est de classe $\mathscr C^k$ et on dispose de la formule de Leibniz :
   $$B(f,g)^{(k)} = \sum_{i=0}^k \binom ki B\left(f^{(i)}, g^{(k-i)}\right).$$
4. *expression multilinéaire*
   Soient $E_1, \dots, E_p$ des espaces vectoriels de dimension finie.
   Soient $f_i : I \to E_i$, $1 \leqslant i \leqslant p$, des fonctions de classe $\mathscr C^k$.
   Soit $M : E_1 \times \dots \times E_p \to E$ une application $p$-linéaire.
   Alors $M(f_1, \dots, f_p)$ est de classe $\mathscr C^k$.
5. *composition*
   Soit $f : I \to E$ de classe $\mathscr C^k$.
   Soit $\varphi : J \to I$ de classe $\mathscr C^k$, où $J$ est un intervalle de $\mathbb R$.
   Alors $f \circ \varphi$ est de classe $\mathscr C^k$ sur $I$.

*On dispose des résultats analogues pour la classe $\mathscr C^\infty$.*

*Démonstration.* (p. 7) Cela se démontre par récurrence sur $k$, comme en première année. À titre d'exemple, on démontre le point 3. Pour $k \in \mathbb N$, on définit
$$\mathscr P(k) : \text{« si } f \text{ et } g \text{ sont } \mathscr C^k \text{ alors } B(f,g) \text{ est } \mathscr C^k \text{ et } B(f,g)^{(k)} \text{ est donné par la formule de Leibniz. »}$$
- ▸ La propriété $\mathscr P(0)$ concerne des fonctions $f$ et $g$ continues sur $I$.
  - L'application $t \in I \mapsto \left(f(t), g(t)\right) \in E_1 \times E_2$ est continue (fonctions composantes continues).
  - Les espaces vectoriels $E_1$ et $E_2$ sont de dimension finie, donc l'application bilinéaire $B$ est continue.
  - Par composition, l'application $B(f,g)$ est continue.
  - La formule de Leibniz est évidente si $k = 0$.
- ▸ On suppose $\mathscr P(k)$ pour <u>un</u> entier $k \in \mathbb N$. On montre $\mathscr P(k+1)$. Soient $f$ et $g$ deux fonctions de classe $\mathscr C^{k+1}$ sur $I$.
  - Comme $k + 1 \geqslant 1$, les fonctions $f$ et $g$ sont dérivables sur $I$. Par bilinéarité de $B$, $B(f,g)$ est dérivable sur $I$ et
    $$B(f,g)' = B\left(f', g\right) + B\left(f, g'\right).$$
  - Les fonctions $f', g, f, g'$ sont $\mathscr C^k$, de sorte que $\mathscr P(k)$ assure que $B\left(f', g\right)$ et $B\left(f, g'\right)$ sont de classe $\mathscr C^k$. Par somme, $B(f,g)'$ est de classe $\mathscr C^k$ si bien que $B(f,g)$ est de classe $\mathscr C^{k+1}$.
  - L'hypothèse $\mathscr P(k)$ autorise la formule de Leibniz au rang $k$. On calcule que
    $$\begin{aligned}
    B(f,g)^{(k+1)} &= B\left(f', g\right)^{(k)} + B\left(f, g'\right)^{(k)} \\
    &= \sum_{i=0}^k \binom ki B\left(f^{(i+1)}, g^{(k-i)}\right) + \sum_{i=0}^k \binom ki B\left(f^{(i)}, g^{(k-i+1)}\right) \\
    &= B\left(f^{(k+1)}, g^{(0)}\right) + \sum_{\ell=1}^k \left(\binom{k}{\ell-1} + \binom k\ell\right) B\left(f^{(\ell)}, g^{(k+1-\ell)}\right) + B\left(f^{(0)}, g^{(k+1)}\right) \\
    &= B\left(f^{(k+1)}, g^{(0)}\right) + \sum_{\ell=1}^k \binom{k+1}{\ell} B\left(f^{(\ell)}, g^{(k+1-\ell)}\right) + B\left(f^{(0)}, g^{(k+1)}\right) \quad \text{par la formule de Pascal} \\
    &= \sum_{\ell=0}^{k+1} \binom{k+1}{\ell} B\left(f^{(\ell)}, g^{(k+1-\ell)}\right). \quad ⊠
    \end{aligned}$$

**Remarques**
- i. *On note $\mathscr C^k(I,E)$ le $\mathbb K$-espace vectoriel des fonctions de classe $\mathscr C^k$ de $I$ dans $E$ ($k \in \mathbb N \cup \{\infty\}$).*
- ii. *Une fonction est de classe $\mathscr C^0$ si et seulement si elle est continue.*
- iii. *Soit $f \in \mathscr C^k(I,E)$. Pour tout $\ell \in [\![0,k]\!]$, $f \in \mathscr C^\ell(I,E)$.*
  *En particulier, pour tout $\ell \in [\![0,k]\!]$, $f^{(\ell)}$ est continue sur $I$.*
- iv. *La fonction $f$ est de classe $\mathscr C^k$ si et seulement si ses fonctions coordonnées dans une base de $E$ sont de classe $\mathscr C^k$.*

---

## 2 Intégration (p. 7)

### 2.1 Définitions

**Définition 4 (fonction continue par morceaux sur un segment)**
Soit $a < b$ des réels et $f : [a,b] \to E$. On dit que $f$ est *continue par morceaux sur $[a,b]$* s'il existe une subdivision $\sigma$ de $[a,b]$
$$\sigma : a_0 = a < a_1 < \dots < a_p = b$$
telle que
$$\forall k \in [\![0, p-1]\!], \quad \begin{cases} f \text{ est continue sur } ]a_k, a_{k+1}[ \\ f \text{ admet une limite finie à droite en } a_k \\ f \text{ admet une limite finie à gauche en } a_{k+1}. \end{cases}$$
Dans ce cas, on dit que $\sigma$ est *une subdivision adaptée* à $f$.

**Définition 5 (fonction continue par morceaux sur un intervalle)** (p. 8)
On dit qu'une fonction est continue par morceaux sur un intervalle $I$ si elle est continue par morceaux sur tout segment inclus dans $I$.
*Dans le cas d'un segment, on retrouve la notion déjà connue. Pour les autres types d'intervalle, c'est une nouvelle définition, qui ne s'énonce pas en terme de subdivisions.*

**Remarques**
- i. *Une fonction est continue par morceaux si et seulement si ses fonctions coordonnées dans une base sont continues par morceaux.*
- ii. *L'ensemble des fonctions continues par morceaux sur un intervalle est un $\mathbb K$-espace vectoriel.*

**Définition 6 (intégrale sur un segment d'une fonction continue par morceaux)**
Soient $(e_1, \dots, e_n)$ une base de $E$ et $f : [a,b] \to E$ une fonction continue par morceaux sur le segment $[a,b]$.
On note
$$f = f_1 e_1 + \dots + f_n e_n.$$
On définit
$$\int_{[a,b]} f := \left(\int_{[a,b]} f_1\right)e_1 + \dots + \left(\int_{[a,b]} f_n\right)e_n.$$
*(Intégration coordonnée par coordonnée.)*
C'est un <u>vecteur</u> de $E$. Il ne dépend pas de la base choisie.

*Démonstration.* Soient $(e'_1, \dots, e'_n)$ une autre base de $E$ et $P$ la matrice de passage de l'ancienne base à cette nouvelle base :
$$\forall j \in [\![1,n]\!], \quad e'_j = \sum_{i=1}^n p_{i,j}e_i.$$
On note
$$f = g_1 e'_1 + \dots + g_n e'_n.$$
On sait que
$$\begin{pmatrix} f_1 \\ \vdots \\ f_n \end{pmatrix} = P\begin{pmatrix} g_1 \\ \vdots \\ g_n \end{pmatrix}, \quad \text{ou encore} \quad f_i = \sum_{j=1}^n p_{i,j}g_j.$$
Par linéarité de l'intégrale pour des fonctions <u>scalaires</u>
$$\int_{[a,b]} f_i = \sum_{j=1}^n p_{i,j}\int_{[a,b]} g_j.$$
Donc
$$\sum_{i=1}^n \left(\int_{[a,b]} f_i\right)e_i = \sum_{i=1}^n \sum_{j=1}^n p_{i,j}\left(\int_{[a,b]} g_j\right)e_i = \sum_{j=1}^n \left(\left(\int_{[a,b]} g_j\right)\left(\sum_{i=1}^n p_{i,j}e_i\right)\right) = \sum_{j=1}^n \left(\int_{[a,b]} g_j\right)e'_j. \quad ⊠$$

### 2.2 Sommes de Riemann

**Définition 7 (somme de Riemann)**
Soit $f : [a,b] \to E$. Les sommes de Riemann de $f$ sur le segment $[a,b]$ sont, pour $p \in \mathbb N^\star$,
$$\boxed{R_p(f) := \frac{b-a}{p}\sum_{k=0}^{p-1} f\left(a + k\frac{b-a}{p}\right)}.$$

**Rappels** (p. 9)
*Dans le cas d'une fonction $f : [a,b] \to \mathbb R$, il s'agit de l'aire des $p$ rectangles délimités par une subdivision régulière de $[a,b]$.*
*(Figure du poly : courbe $y = f(x)$ au-dessus de $[a,b]$, rectangles de base $[a_k, a_{k+1}]$ et de hauteur $f(a_k)$.)*

**Théorème 10 (théorème des sommes de Riemann)**
Soit $f : [a,b] \to E$ continue par morceaux. Alors
$$\lim_{p \to +\infty} R_p(f) = \int_{[a,b]} f.$$

*Démonstration.* On connaît ce théorème pour les fonctions <u>scalaires</u>. On l'applique aux fonctions coordonnées de $f$ dans une base. ⊠

### 2.3 Propriétés de l'intégrale sur un segment

**Proposition 11 (propriété de l'intégrale)**
Soient $f, g : [a,b] \to E$ continues par morceaux. Soient $\lambda, \mu \in \mathbb K$.
1. *linéarité de l'intégrale*
   $$\int_{[a,b]} (\lambda f + \mu g) = \lambda\int_{[a,b]} f + \mu\int_{[a,b]} g.$$
2. *image par une application linéaire*
   Soit $L \in \mathscr L(E,F)$, où $F$ est un $\mathbb K$-espace vectoriel de dimension finie. Alors
   $$L\left(\int_{[a,b]} f\right) = \int_{[a,b]} L(f).$$
3. *inégalité triangulaire*
   $$\left\| \int_{[a,b]} f \right\| \leqslant \int_{[a,b]} \|f\|.$$

*Démonstration.* On démontre tout en même temps. La norme est continue car $1$-lipschitzienne. L'application $L$ est continue car linéaire sur un espace vectoriel normé de dimension finie. Les fonctions $f$, $g$, $\lambda f + \mu g$ et $\|f\|$ sont donc continues par morceaux sur $[a,b]$. Pour $p \in \mathbb N$, on connaît les sommes de Riemann et leurs limites quand $p \to +\infty$ :
$$\begin{aligned}
R_p(f) &:= \frac{b-a}{p}\sum_{k=0}^{p-1} f\left(a + k\frac{b-a}{p}\right) \longrightarrow \int_{[a,b]} f \\
R_p(g) &:= \frac{b-a}{p}\sum_{k=0}^{p-1} g\left(a + k\frac{b-a}{p}\right) \longrightarrow \int_{[a,b]} g \\
R_p(\lambda f + \mu g) &:= \frac{b-a}{p}\sum_{k=0}^{p-1} \left(\lambda f\left(a + k\frac{b-a}{p}\right) + \mu g\left(a + k\frac{b-a}{p}\right)\right) \longrightarrow \int_{[a,b]} (\lambda f + \mu g) \\
R_p\left(L(f)\right) &:= \frac{b-a}{p}\sum_{k=0}^{p-1} L\left(f\left(a + k\frac{b-a}{p}\right)\right) \longrightarrow \int_{[a,b]} L(f) \\
R_p\left(\|f\|\right) &:= \frac{b-a}{p}\sum_{k=0}^{p-1} \left\| f\left(a + k\frac{b-a}{p}\right) \right\| \longrightarrow \int_{[a,b]} \|f\|.
\end{aligned}$$
On observe, par linéarité de $L$ et par inégalité triangulaire, que (p. 10)
$$R_p(\lambda f + \mu g) = \lambda R_p(f) + \mu R_p(g), \quad L\left(R_p(f)\right) = R_p\left(L(f)\right) \quad\text{et}\quad \|R_p(f)\| \leqslant R_p\left(\|f\|\right).$$
La continuité de la norme et de $L$ permettent les passages à la limite menant aux trois résultats. ⊠

**Notation 1 ($\int_a^b f(t)\,\mathrm dt$)**
Soit $f : I \to E$ continue par morceaux. Soient $a, b \in I$. On pose
$$\int_a^b f(t)\,\mathrm dt = \begin{cases} +\displaystyle\int_{[a,b]} f & \text{si } a < b \\ 0 & \text{si } a = b \\ -\displaystyle\int_{[b,a]} f & \text{si } a > b \end{cases}.$$

**Proposition 12 (relation de Chasles)**
Soient $f : I \to E$ une fonction continue par morceaux et $(a,b,c) \in I^3$. Alors
$$\int_a^a f(t)\,\mathrm dt = 0, \qquad \int_b^a f(t)\,\mathrm dt = -\int_a^b f(t)\,\mathrm dt, \qquad \int_a^b f(t)\,\mathrm dt = \int_a^c f(t)\,\mathrm dt + \int_c^b f(t)\,\mathrm dt.$$

*Démonstration.* On connaît ces propriétés pour des fonctions <u>scalaires</u>. On les applique aux fonctions coordonnées de $f$ dans une base. ⊠

---

## 3 Théorèmes fondamentaux de l'analyse (p. 10)

**Remarques**
- i. *Les résultats spécifiques aux fonctions à valeurs réelles qui ne se généralisent pas (a) aux fonctions vectorielles ne doivent pas être oubliés : théorème de Rolle, égalité des accroissements finis, dérivée d'une réciproque, extremums et points critiques, convexité.*
- ii. *Le théorème de la limite de la dérivée se généralise facilement en passant aux fonctions coordonnées.*
- iii. *Bien sûr, les résultats que l'on va établir sont valables dans le cas particulier des fonctions à valeurs réelles ou complexes : il suffit de prendre $E = \mathbb K$.*

(a) dans notre cadre

### 3.1 Théorème fondamental de l'intégration

**Théorème 13 (théorème fondamental)**
Soit $f : I \to E$ une fonction <u>**CONTINUE**</u> sur $I$ et soit $a \in I$. On définit la fonction
$$F : \begin{array}{ccc} I & \longrightarrow & E \\ x & \longmapsto & \displaystyle\int_a^x f(t)\,\mathrm dt. \end{array}$$
Alors $F$ est de classe $\mathscr C^1$ et $F' = f$.

*Démonstration.* Soit $(e_1, \dots, e_n)$ une base de $E$. Notons
$$f = f_1 e_1 + \dots + f_n e_n.$$
On sait que
$$F(x) = \int_a^x f(t)\,\mathrm dt = \left(\int_a^x f_1(t)\,\mathrm dt\right)e_1 + \dots + \left(\int_a^x f_n(t)\,\mathrm dt\right)e_n.$$
Les fonctions coordonnées $f_i$ sont des fonctions scalaires <u>continues</u>, car $f$ est continue. D'après le théorème fondamental pour les fonctions à valeurs scalaires (première année), $x \mapsto \int_a^x f_i(t)\,\mathrm dt$ est de classe $\mathscr C^1$, de dérivée $x \mapsto f_i(x)$. Par opérations, $F$ est donc de classe $\mathscr C^1$ sur $I$ et (p. 11)
$$F'(x) = f_1(x)e_1 + \dots + f_n(x)e_n = f(x). \quad ⊠$$

### 3.2 Inégalité des accroissements finis

**Théorème 14 (inégalité des accroissements finis)**
Soient $f : I \to E$ une fonction dérivable et $K \in \mathbb R_+$.
La fonction $\|f'\|$ est majorée par $K$ sur $I$ si et seulement si $f$ est $K$-lipschitzienne sur $I$.

*Démonstration.*
- Supposons $f$ est $K$-lipschitzienne. Soit $a \in I$. Pour tout $t \in I \setminus \{a\}$,
  $$\left\| \frac{f(t) - f(a)}{t - a} \right\| \leqslant K.$$
  En passant à la limite quand $t \to a$,
  $$\|f'(a)\| \leqslant K.$$
- Supposons que $\|f'\| \leqslant K$. Pour simplifier la preuve, on se place sous l'hypothèse plus forte d'une fonction $f$ de classe $\mathscr C^1$ (et pas seulement dérivable). Soient $x, y \in I$.
  Si $y \leqslant x$, le théorème fondamental de l'analyse donne
  $$\|f(x) - f(y)\| = \left\| \int_y^x f'(t)\,\mathrm dt \right\| \leqslant \int_y^x \|f'(t)\|\,\mathrm dt \leqslant \int_y^x K\,\mathrm dt = K(x - y).$$
  Si $x \leqslant y$, on procède de même en remettant les bornes dans le « bon sens » lors de l'inégalité triangulaire.
  $$\|f(x) - f(y)\| = \left\| \int_y^x f'(t)\,\mathrm dt \right\| \leqslant \int_x^y \|f'(t)\|\,\mathrm dt \leqslant \int_x^y K\,\mathrm dt = K(y - x).$$
  Dans tous les cas,
  $$\|f(x) - f(y)\| \leqslant K|x - y|. \quad ⊠$$

**Corollaire 15 (dérivée nulle)**
Si $f : I \to E$ est dérivable sur l'<u>intervalle</u> $I$ et $f' = 0$, alors $f$ est constante.

*Démonstration.* La fonction $f$ est $0$-lipschitzienne, donc constante. *On pouvait bien sûr démontrer plus simplement ce résultat en passant aux fonctions coordonnées de $f$ dans une base.* ⊠

### 3.3 Trois formules de Taylor

**Théorème 16 (formule de Taylor-Young)**
Soient $f : I \to E$ une fonction de classe $\mathscr C^p$ et $a \in I$. Alors $f$ admet un développement limité à l'ordre $p$ en $a$ :
$$f(t) \underset{t \to a}{=} \sum_{k=0}^p \frac{(t-a)^k}{k!}f^{(k)}(a) + o\left((t-a)^p\right).$$

*Démonstration.* On applique le résultat connu pour des fonctions <u>scalaires</u> aux fonctions coordonnées de $f$. ⊠

**Lemme A** (p. 12)
*Soient $p \in \mathbb N^\star$, $f \in \mathscr C^p(I,E)$ et $b \in I$. On définit*
$$g : \begin{array}{ccc} I & \longrightarrow & E \\ t & \longmapsto & \displaystyle\sum_{k=0}^{p-1} \frac{(b-t)^k}{k!}f^{(k)}(t). \end{array}$$
*Alors, pour tout $a \in I$,*
$$g(b) - g(a) = f(b) - \sum_{k=0}^{p-1} \frac{(b-a)^k}{k!}f^{(k)}(a)$$
$$g \text{ est } \mathscr C^1 \quad\text{et}\quad g'(t) = \frac{(b-t)^{p-1}}{(p-1)!}f^{(p)}(t).$$

**Théorème 17 (formule de Taylor avec reste intégral)**
Soit $f : I \to E$ une fonction de classe $\mathscr C^p$. Alors
$$\forall (a,b) \in I^2, \quad f(b) = \sum_{k=0}^{p-1} \frac{(b-a)^k}{k!}f^{(k)}(a) + \int_a^b \frac{(b-t)^{p-1}}{(p-1)!}f^{(p)}(t)\,\mathrm dt.$$

**Théorème 18 (inégalité de Taylor-Lagrange)**
Soit $f : I \to E$ une fonction de classe $\mathscr C^p$.
On suppose que la fonction $\left\|f^{(p)}\right\|$ est majorée sur $I$. Alors
$$\forall (a,b) \in I^2, \quad \left\| f(b) - \sum_{k=0}^{p-1} \frac{(b-a)^k}{k!}f^{(k)}(a) \right\| \leqslant \left\|f^{(p)}\right\|_\infty^I \frac{|b-a|^p}{p!}.$$

**Remarque**
- ⋄ *La formule de Taylor avec reste intégral et l'inégalité de Taylor-Lagrange sont des propriétés <u>globales</u> : elles renseignent sur la fonction sur tout l'intervalle $I$.*
- ⋄ *La formule de Taylor-Young est une propriété <u>locale</u> : elle renseigne sur la fonction seulement au voisinage du point considéré. En particulier, la formule de Taylor-Young ne prouvera jamais (à elle seule) une propriété globale.*

---

## 4 Vecteurs tangents à une partie (p. 12)

**Remarque**
*Un arc est une fonction $\gamma : I \to E$. Un arc sert à repérer un point mobile se déplaçant dans $E$ : $\gamma(t)$ est la position de ce point à l'instant $t$.*

**Définition 8 (vecteur tangent)**
Soient $A$ une partie de $E$ et $a \in A$. Un vecteur $v \in E$ est *tangent* à $A$ en $a$ s'il existe $\alpha > 0$ et un arc $\gamma : ]-\alpha, \alpha[ \to A$ tracé sur $A$ et dérivable en $0$ tel que
$$\boxed{\gamma(0) = a} \quad\text{et}\quad \boxed{\gamma'(0) = v}.$$
On note $T_a A$ l'ensemble des vecteurs tangents à $A$ en $a$.

**Remarques** (p. 13)
- i. *$0_E \in T_a A$. Il suffit de considérer l'arc constant $\gamma : t \mapsto a$ tracé sur $A$.*
- ii. *Soient $v \in T_a A$ et $\lambda \in \mathbb K$. Alors $\lambda v \in T_a A$.*
  *En effet, soit $\gamma$ est un arc tracé sur $A$ et dérivable en $0$ tel que $\gamma(0) = a$ et $\gamma'(0) = v$. Définissons l'arc $\gamma_1 : t \mapsto \gamma(\lambda t)$. Il est défini au voisinage de $0$, tracé sur $A$, dérivable en $0$, tel que $\gamma_1(0) = a$ et $\gamma'_1(0) = \lambda\gamma'(0) = \lambda v$.*
- iii. *En général, $T_a A$ n'est pas un s.e.v. de $E$. C'est cependant le cas si la partie $A$ est suffisamment régulière (en un sens qui reste à préciser).*

**Exemple 3 (sous-espace affine)**
Soient $F$ un sous-espace affine de $E$ et $a \in F$. Alors
$$T_a F = \overrightarrow F \quad \text{(la direction de } F\text{).}$$

**Exemple 4 (sphère)**
On suppose que $E$ est un espace euclidien de dimension $\geqslant 2$. Soient $\omega \in E$, $r > 0$ et $a \in S(\omega, r)$. Alors
$$T_a S(\omega, r) = \overrightarrow{\omega a}^\perp.$$

**Exemple 5 ($z = f(x,y)$)**
Soient $\Omega$ un ouvert de $\mathbb R^2$ et $f : \Omega \to \mathbb R$ de classe $\mathscr C^1$. Soit $G_f$ le graphe de la fonction $f$ :
$$G_f = \left\{ (x,y,z) \in \mathbb R^3 \;\middle|\; (x,y) \in \Omega \text{ et } z = f(x,y) \right\} \subset \mathbb R^3.$$
Soit $(a,b) \in \Omega$. On définit le plan vectoriel
$$P = \left\{ (x,y,z) \in \mathbb R^3 \;\middle|\; z = \frac{\partial f}{\partial x}(a,b)x + \frac{\partial f}{\partial y}(a,b)y \right\}.$$
Alors
$$T_{(a,b,f(a,b))}G_f = P.$$

*Démonstration.*
- ▸ *Soit $v \in T_{(a,b,f(a,b))}G_f$. Il existe $\gamma = (\gamma_x, \gamma_y, \gamma_z) : ]-\alpha, \alpha[ \to G_f$ dérivable en $0$ tel que*
  $$\gamma(0) = (a, b, f(a,b)) \quad\text{et}\quad \gamma'(0) = v.$$
  *Comme $\gamma(t) \in G_f$, alors*
  $$\gamma_z(t) = f\left(\gamma_x(t), \gamma_y(t)\right).$$
  *D'après la règle de la chaîne :*
  $$\gamma'_z(0) = \frac{\partial f}{\partial x}(a,b)\gamma'_x(0) + \frac{\partial f}{\partial y}(a,b)\gamma'_y(0),$$
  *si bien que*
  $$v = \gamma'(0) = \left(\gamma'_x(0), \gamma'_y(0), \gamma'_z(0)\right) \in P.$$
  *Cela montre que*
  $$T_{(a,b,f(a,b))}G_f \subset P.$$
- ▸ *Réciproquement, soit $v = (x,y,z) \in P$. Comme $(a,b) \in \Omega$ et $\Omega$ est un ouvert de $\mathbb R^2$,*
  $$\exists \alpha > 0 \quad \forall t \in ]-\alpha, \alpha[, \quad (a + tx, b + ty) \in \Omega.$$
  *Soit $\gamma : ]-\alpha, \alpha[ \to \mathbb R^3$ défini par*
  $$\gamma(t) = \left(a + tx, b + ty, f(a + tx, b + ty)\right).$$
  *On observe que $\gamma$ est un arc tracé sur $G_f$, dérivable, tel que (règle de la chaîne)* (p. 14)
  $$\gamma'(t) = \left(x, y, \frac{\partial f}{\partial x}(a + tx, b + ty)x + \frac{\partial f}{\partial y}(a + tx, b + ty)y\right).$$
  *On observe que $\gamma(0) = (a, b, f(a,b))$ et $\gamma'(0) = v$ car $(x,y,z) \in P$. Donc*
  $$v \in T_{(a,b,f(a,b))}G_f.$$

---

## 5 Exercices (p. 14–16)

### Dérivation

**Énoncé 1 [♦◇◇]** *arc $\mathscr C^1$ de matrices orthogonales*
Soient $n$ un entier impair et $M : \mathbb R \to \mathscr M_n(\mathbb R)$ dérivable telle que $MM^{\mathrm T} = I_n$.
Montrer que $M'(t)$ n'est jamais une matrice inversible.

**Énoncé 2 [♦◇◇]** *arc $\mathscr C^1$ de matrices semblables*
Soient $A : \mathbb R \to \mathscr M_n(\mathbb C)$ et $S : \mathbb R \to GL_n(\mathbb C)$ de classe $\mathscr C^1$.
- a. Montrer que $t \mapsto S(t)^{-1}$ est de classe $\mathscr C^1$ et calculer sa dérivée.
- b. On suppose que
  $$\forall t \in \mathbb R, \quad A(t) = S(t)A(0)S(t)^{-1}.$$
  Montrer qu'il existe $B : \mathbb R \to \mathscr M_n(\mathbb C)$ continue telle que
  $$A' = AB - BA.$$

**Énoncé 3 [♦♦◇]** *mouvement rectiligne*
On suppose que $E$ est un $\mathbb R$-espace euclidien. Soit $f : I \to E \setminus \{0\}$ une fonction dérivable sur l'intervalle $I$. On définit, pour tout $t \in I$,
$$u(t) = \frac{f(t)}{\|f(t)\|}.$$
- a. Montrer que $u$ est dérivable et que
  $$\forall t \in I, \quad u'(t) \perp u(t).$$
- b. On suppose que pour tout $t \in I$, la famille $\left(f(t), f'(t)\right)$ est liée.
  Montrer que la trajectoire de $t \mapsto f(t)$ est contenue dans une demi-droite vectorielle de $E$. *Indication : dériver $f = \|f\|u$ et montrer que $u' = 0$.*

**Énoncé 4 [♦◇◇]** *inéquation différentielle*
Soient $E$ un $\mathbb R$-espace vectoriel normé de dimension finie et $f : \mathbb R_+ \to E$ dérivable telle que $f(0) = 0_E$. On suppose qu'il existe $\lambda \geqslant 0$ tel que
$$\forall t \in \mathbb R_+, \quad \|f'(t)\| \leqslant \lambda\|f(t)\|.$$
- a. Si la norme est euclidienne, montrer que la fonction $f$ est nulle. *Indication : étudier la fonction $t \mapsto \|f(t)\|^2 e^{-2\lambda t}$.*
- b. Traiter le cas d'une norme quelconque.

**Énoncé 5 [♦♦◇]** *mais que fait un calcul de déterminant au milieu de dérivées ?*
Soit $x \in \mathbb R$. Calculer
$$\Delta_n(x) = \begin{vmatrix} x^1/1! & 1 & & & (0) \\ x^2/2! & x^1/1! & 1 & & \\ x^3/3! & x^2/2! & x^1/1! & \ddots & \\ \vdots & & \ddots & \ddots & 1 \\ x^n/n! & x^{n-1}/(n-1)! & \dots & x^2/2! & x^1/1! \end{vmatrix}.$$

**Énoncé 6 [♦♦◇]** *Leibniz*
Soit $f : ]0, +\infty[ \to E$ de classe $\mathscr C^p$. On définit, pour $t \in ]0, +\infty[$ ,
$$g_p(t) = t^{p-1}f\left(\frac1t\right).$$
Montrer que $g_p$ est de classe $\mathscr C^p$ et que
$$g_p^{(p)}(t) = \frac{(-1)^p}{t^{p+1}}f^{(p)}\left(\frac1t\right).$$

### Intégration (p. 15)

**Énoncé 7 [♦♦◇]** *une limite*
Soient $E$ un espace euclidien et $f : [0,1] \to E$ une fonction de classe $\mathscr C^1$. Convergence et limite de la suite
$$u_n = \frac1n\sum_{k=0}^{n-1} \left\langle f\left(\frac kn\right) \;\middle|\; f'\left(\frac{k+1}{n}\right) \right\rangle.$$

**Énoncé 8 [♦♦◇]** *moyennes et fonction périodique*
Soit $f : \mathbb R \to E$ une fonction continue et périodique. Soient $a < b$ dans $\mathbb R$. Déterminer
$$\lim_{n \to +\infty} \frac{1}{b-a}\int_a^b f(nt)\,\mathrm dt.$$
*Indication : changement de variable $x = nt$ et découpage en périodes.*

**Énoncé 9 [♦♦♦]** *changement de variable facile ?*
Soit $f \in \mathscr C^0([0,1], E)$. Démontrer que
$$\int_{-1/2}^{3/2} f\left(3x^2 - 2x^3\right)\,\mathrm dx = 2\int_0^1 f\left(3x^2 - 2x^3\right)\,\mathrm dx.$$

**Énoncé 10 [♦♦♦]** *Riemann ?*
Soit $f$ une fonction continue et strictement positive sur $[a,b]$.
- a. Soit $n \in \mathbb N^\star$. Montrer qu'il existe une unique subdivision $a = x_{0,n} < x_{1,n} < \dots < x_{n,n} = B$ de $[a,b]$ telle que
  $$\forall k \in [\![1,n]\!], \quad \int_{x_{k-1,n}}^{x_{k,n}} f = \frac1n\int_a^b f.$$
- b. Déterminer la limite de la suite de terme général $u_n = \dfrac1n\displaystyle\sum_{k=1}^n f(x_{k,n})$.

**Énoncé 11 [♦♦♦]** *cas d'égalité dans l'inégalité triangulaire intégrale pour une norme euclidienne*
Soient $E$ un espace euclidien et $f : [a,b] \to E$ continue.
- a. On suppose que $\displaystyle\int_a^b f(t)\,\mathrm dt \neq 0_E$ et on note
  $$u = \frac{\int_a^b f(t)\,\mathrm dt}{\left\|\int_a^b f(t)\,\mathrm dt\right\|}.$$
  Montrer que
  $$\int_a^b \langle f(t) \mid u \rangle\,\mathrm dt = \left\| \int_a^b f(t)\,\mathrm dt \right\|.$$
- b. Démontrer que $\left\| \displaystyle\int_a^b f(t)\,\mathrm dt \right\| = \displaystyle\int_a^b \|f(t)\|\,\mathrm dt$ si et seulement s'il existe un vecteur unitaire $u$ tel que
  $$\forall t \in [a,b], \quad f(t) = \|f(t)\|\,u.$$

### Formules de Taylor

**Énoncé 12 [♦♦◇]** *caractérisation de la fonction nulle*
Soient $f : I \to E$ de classe $\mathscr C^\infty$ et $P$ un polynôme réel de degré impair tels que
$$\forall p \in \mathbb N \quad \forall t \in \mathbb R, \quad \left\|f^{(p)}(t)\right\| \leqslant |P(t)|.$$
- a. Montrer qu'il existe $a \in \mathbb R$ tel que $f^{(p)}(a) = 0_E$ pour tout $p \in \mathbb N$.
- b. Conclure que $f = 0$.

**Énoncé 13 [♦♦◇]** *minoration de $\|f''\|_\infty$* (p. 16)
Soit $f : [0,1] \to E$ de classe $\mathscr C^2$ telle que
$$f(0) = 0, \quad f'(0) = f'(1) = 0, \quad \|f(1)\| = 1.$$
En appliquant une formule de Taylor entre $0$ et $\frac12$ puis entre $1$ et $\frac12$, montrer que
$$\|f''\|_\infty^{[0,1]} \geqslant 4.$$

**Énoncé 14 [♦♦◇]** *une norme subordonnée*
On pose
$$F = \left\{ f \in \mathscr C^2([a,b], E) \;\middle|\; f(a) = f(b) = 0 \right\}.$$
Si $f \in F$, on pose
$$N(f) = \|f''\|_\infty^{[a,b]}.$$
- a. Montrer que $N$ est une norme sur $F$.
- b. Soit $f \in F$. Pour $t \in [a,b]$, montrer que
  $$\|f(t) - (t-a)f'(t)\| \leqslant \frac{N(f)}{2}(t-a)^2 \quad\text{et}\quad \|f(t) - (t-b)f'(t)\| \leqslant \frac{N(f)}{2}(t-b)^2.$$
  En déduire que
  $$\|f(t)\| \leqslant \frac{N(f)}{2}(t-a)(b-t).$$
- c. Soit
  $$u : \begin{array}{ccc} F & \longrightarrow & E \\ f & \longmapsto & \displaystyle\int_a^b f(t)\,\mathrm dt \end{array}.$$
  Montrer que $u$ est une application linéaire continue telle que (si $E \neq \{0_E\}$)
  $$|\!|\!|u|\!|\!| = \frac{(b-a)^3}{12}.$$

**Énoncé 15 [♦♦◇]** *majoration de $\|f'\|_\infty$*
Soit $f : \mathbb R \to E$ de classe $\mathscr C^2$. On suppose que $f$ est $f''$ sont bornées sur $\mathbb R$.
- a. Montrer que pour tout $t \in \mathbb R$ et $h > 0$ :
  $$\|f'(t)\| \leqslant \frac{\|f\|_\infty}{h} + \frac{h\|f''\|_\infty}{2}.$$
  *Indication : appliquer une formule de Taylor entre $t$ et $t + h$, puis entre $t$ et $t - h$.*
- b. En déduire que $f'$ est bornée et que
  $$\|f'\|_\infty \leqslant \sqrt{2\|f\|_\infty\|f''\|_\infty}.$$

**Énoncé 16 [♦♦♦]** *inégalités de Kolmogorov*
Soit $f : \mathbb R \to E$ de classe $\mathscr C^p$ telle que $f$ et $f^{(p)}$ sont bornées sur $\mathbb R$.
- a. Pour tout $k \in [\![1,p]\!]$, on pose $\phi_k : x \mapsto f(x+k) - \displaystyle\int_x^{x+k} \frac{f^{(p)}(t)}{(p-1)!}(x + k - t)^{p-1}\,\mathrm dt$. Montrer que $\phi_k$ est bornée sur $\mathbb R$.
- b. En déduire que les fonctions $f^{(j)}$ sont bornées, $j \in [\![0,p]\!]$.
  L'exercice précédent montre que
  $$\forall j \in [\![1, p-1]\!], \quad \left\|f^{(j)}\right\|_\infty^2 \leqslant 2\left\|f^{(j-1)}\right\|_\infty\left\|f^{(j+1)}\right\|_\infty.$$
- c. Montrer que
  $$\forall j \in [\![0,p]\!], \quad \left\|f^{(j)}\right\|_\infty \leqslant 2^{\frac{j(p-j)}{2}}\|f\|_\infty^{1 - \frac jp}\left\|f^{(p)}\right\|_\infty^{\frac jp}.$$
  *Indication : récurrence sur $p$ ; majorer $\left\|f^{(j-1)}\right\|_\infty$ et $\left\|f^{(j+1)}\right\|_\infty$ en fonction de $\|f\|_\infty$, $\left\|f^{(j)}\right\|_\infty$ et $\left\|f^{(n)}\right\|_\infty$.*

### Vecteurs tangents à une partie

**Énoncé 17 [♦◇◇]** *vecteurs tangents en un point intérieur*
Soient $A$ une partie de $E$ et $a \in \mathring A$. Montrer que $T_a A = E$.

**Énoncé 18 [♦♦◇]** *vecteurs tangents au bord d'un carré*
Dans $\mathbb R^2$, quels sont les vecteurs tangents à $[0,1]^2$ en $(0,0)$ ? en $\left(\frac12, 0\right)$ ?

---

## Remarques de recopie

- p. 1, Définition 1 : « vecteur dérivée » (à gauche, à droite) ; lire « vecteur dérivé ».
- p. 3, Proposition 4 et p. 6, Proposition 9.1 : $(\lambda, \mu) \in \mathbb K$ (lire $\mathbb K^2$).
- p. 3–4, Théorème 5 et Corollaire 7 : titres « dérivé d'une expression » (lire « dérivée »).
- p. 6, Proposition 9.3 : fonctions $f_1, f_2$ puis $B(f,g)$ ; Proposition 9.5 : « $f \circ \varphi$ est de classe $\mathscr C^k$ sur $I$ » (lire « sur $J$ »).
- p. 13, Remarques ii : « soit $\gamma$ est un arc ».
- p. 15, Énoncé 10.a : $x_{n,n} = B$ (lire $b$).
- p. 16, Énoncé 15 : « $f$ est $f''$ sont bornées » (lire « $f$ et $f''$ ») ; Énoncé 16.c : $\|f^{(n)}\|_\infty$ dans l'indication (lire $f^{(p)}$).
