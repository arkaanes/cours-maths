# m02 — Espaces vectoriels normés

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Espaces vectoriels normés 1/4 — Normes et suites », `02_normes.pdf` (Drive, dossier Cours, id `16cXMzAB44Luv-GKjix18JqE5ZoNAZO17`), 11 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Normes (1.1 Définition ; 1.2 Espace vectoriel normé produit ; 1.3 Distance associée à une norme) — 2 Normes de référence (2.1 Normes euclidiennes ; 2.2 Normes sur $\mathbb K^n$ ; 2.3 Normes sur $\mathscr C([a,b],\mathbb K)$ ; 2.4 Norme sur l'espace vectoriel des fonctions bornées ; 2.5 Norme sur $\mathscr M_n(\mathbb K)$) — 3 Boules (3.1 Définitions ; 3.2 Parties convexes ; 3.3 Parties, suites et fonctions bornées) — 4 Suites convergentes dans un espace vectoriel normé (4.1 Convergence d'une suite ; 4.2 Opérations sur les suites convergentes ; 4.3 Suite d'un espace produit ; 4.4 Suites extraites et valeurs d'adhérence) — 5 Comparaison de normes (5.1 Définition ; 5.2 Cas fondamental de la dimension finie) — 6 Exercices.

Le corps $\mathbb K$ est égal à $\mathbb R$ ou $\mathbb C$. Les espaces vectoriels considérés sont des $\mathbb K$-espaces vectoriels. Une fois pour toutes, on se donne un espace vectoriel $E$.

---

## 1 Normes (p. 1)

### 1.1 Définition

**Définition 1 (norme)**
Une *norme* sur $E$ est une application
$$\| \ \| : \begin{array}{ccc} E & \longrightarrow & \mathbb R_+ \\ x & \longmapsto & \|x\| \end{array}$$
telle que
- i) *séparation* : $\forall x \in E, \quad \|x\| = 0 \Longrightarrow x = 0_E$
- ii) *homogénéité* : $\forall \lambda \in \mathbb K \quad \forall x \in E, \quad \|\lambda x\| = |\lambda|\,\|x\|$
- iii) *inégalité triangulaire* : $\forall (x,y) \in E^2, \quad \|x+y\| \leqslant \|x\| + \|y\|$.

Dans ce cas, on dit que $(E, \| \ \|)$ est un *espace vectoriel normé*.

Désormais, $(E, \| \ \|)$ est un espace vectoriel normé.

**Remarque 1 (autant le dire)**
- Prendre $\lambda = 0$ et $\lambda = -1$ dans la propriété d'homogénéité donne, pour tout $x \in E$,
  $$\|0_E\| = 0 \quad\text{et}\quad \|-x\| = \|x\|.$$
- Un vecteur $x$ est dit *unitaire* si $\|x\| = 1$.
- Si $F$ est un sous-espace vectoriel de $E$ alors $\| \ \|$ induit une norme sur $F$.

**Exemple 1 (normer un vecteur)** (p. 2)
Soit $x \in E$, $x \neq 0$. Le vecteur $\dfrac{x}{\|x\|}$ est l'unique vecteur unitaire $u$ tel que $x = \|x\|\,u$.
(C'est un vecteur $\mathbb R$-colinéaire à $x$ et de même sens.)

**Exemples**
- i. La valeur absolue est une norme sur le $\mathbb R$-espace vectoriel $\mathbb R$.
- ii. Le module est une norme sur le $\mathbb C$-espace vectoriel $\mathbb C$, mais aussi sur le $\mathbb R$-espace vectoriel $\mathbb C$.

**Proposition 1 (inégalités triangulaires)**
1. Si $x, y \in E$ alors
   $$\big|\,\|x\| - \|y\|\,\big| \leqslant \|x \pm y\| \leqslant \|x\| + \|y\|.$$
2. Si $x_1, \dots, x_n \in E$ alors
   $$\left\| \sum_{k=1}^n x_k \right\| \leqslant \sum_{k=1}^n \|x_k\|.$$

**Exemple 2 (une norme)**
Pour $P \in \mathbb R[X]$ on définit
$$\|P\| = \int_{-1}^{+1} |P(t)|\, e^{-t}\, \mathrm dt.$$
Montrer que $\| \ \|$ est une norme sur $\mathbb R[X]$.

### 1.2 Espace vectoriel normé produit

**Proposition 2 (norme sur un espace produit)**
Soient $(E_1, \| \ \|_1), \dots, (E_p, \| \ \|_p)$ des espaces vectoriels normés.
On définit une norme $\| \ \|$ sur $E_1 \times \dots \times E_p$ par
$$\big\|(x_1, \dots, x_p)\big\| := \max\big(\|x_1\|_1, \dots, \|x_p\|_p\big).$$

### 1.3 Distance associée à une norme

**Définition 2 (distance entre deux vecteurs)**
Si $x, y \in E$, la *distance* entre $x$ et $y$ est
$$d(x,y) := \|y - x\|.$$

**Exemple 3 (propriétés des distances)**
Soient $x, y, z \in E$. Démontrer que
- i) $d(x,y) = 0 \iff x = y$ ;
- ii) $d(y,x) = d(x,y)$ ;
- iii) $d(x,z) \leqslant d(x,y) + d(y,z)$.

---

## 2 Normes de référence (p. 3)

**Lemme 3 (lemme classique)**
Soit $A$ une partie non vide et majorée de $\mathbb R$ et $\lambda \in \mathbb R_+$. On note
$$\lambda A := \{\lambda a \mid a \in A\}.$$
Alors
$$\sup(\lambda A) = \lambda \sup(A).$$

### 2.1 Normes euclidiennes

**Proposition 4 (une norme euclidienne est une norme)**
Soit $\langle\ |\ \rangle$ un produit scalaire sur le $\mathbb R$-espace vectoriel $E$.
La norme euclidienne associée est une norme sur $E$.

*Démonstration.* Déjà connu. ⊠

### 2.2 Normes sur $\mathbb K^n$

**Proposition 5 (normes usuelles sur $\mathbb K^n$)**
On définit trois normes $\| \ \|_1$, $\| \ \|_2$ et $\| \ \|_\infty$ sur $\mathbb K^n$ par
$$\begin{aligned}
\|(x_1, \dots, x_n)\|_1 &:= |x_1| + \dots + |x_n| \\
\|(x_1, \dots, x_n)\|_2 &:= \sqrt{|x_1|^2 + \dots + |x_n|^2} \\
\|(x_1, \dots, x_n)\|_\infty &:= \max(|x_1|, \dots, |x_n|).
\end{aligned}$$

### 2.3 Normes sur $\mathscr C([a,b],\mathbb K)$

**Proposition 6 (normes sur $\mathscr C([a,b],\mathbb K)$)**
On définit deux normes $\| \ \|_1$ et $\| \ \|_2$ sur l'espace vectoriel $\mathscr C([a,b],\mathbb K)$ par
$$\|f\|_1 := \int_a^b |f(t)|\,\mathrm dt \qquad \textit{(norme de la convergence en moyenne)}$$
$$\|f\|_2 := \sqrt{\int_a^b |f(t)|^2\,\mathrm dt} \qquad \textit{(norme de la convergence en moyenne quadratique)}$$

### 2.4 Norme sur l'espace vectoriel des fonctions bornées

**Proposition 7 (norme sur $B(D,\mathbb K)$)**
Soient $D$ un ensemble non vide et $B(D,\mathbb K)$ l'espace vectoriel des fonctions bornées de $D$ dans $\mathbb K$. On définit une norme $\| \ \|_\infty$ sur $B(D,\mathbb K)$ par
$$\|f\|_\infty := \sup_{x \in D} |f(x)| \qquad \textit{(norme de la convergence uniforme).}$$

**Remarque** (p. 4)
*D'après le théorème des bornes atteintes, $\mathscr C([a,b],\mathbb K) \subset B([a,b],\mathbb K)$. Par conséquent $\| \ \|_\infty$ est une norme sur $\mathscr C([a,b],\mathbb K)$.*

### 2.5 Norme sur $\mathscr M_n(\mathbb K)$

**Exemple 4 (norme d'algèbre)**
Pour $A \in \mathscr M_n(\mathbb K)$ on pose
$$\|A\|_\infty = \max_{1 \leqslant i,j \leqslant n} |a_{i,j}|.$$
- a. Démontrer que $\| \ \|_\infty$ est une norme sur $\mathscr M_n(\mathbb K)$ telle que
  $$\forall A, B \in \mathscr M_n(\mathbb K), \quad \|AB\|_\infty \leqslant n\,\|A\|_\infty\,\|B\|_\infty.$$
- b. Démontrer qu'il existe une norme $\| \ \|$ sur $\mathscr M_n(\mathbb K)$ telle que
  $$\forall A, B \in \mathscr M_n(\mathbb K), \quad \|AB\| \leqslant \|A\|\,\|B\|.$$

---

## 3 Boules (p. 4)

### 3.1 Définitions

**Définition 3 (boules et sphères)**
Soient $a \in E$ et $r \in \mathbb R_+^\star$.
1. La *boule ouverte* de centre $a$ et de rayon $r$ est
   $$B(a,r) := \{x \in E \mid \|x - a\| < r\}.$$
2. La *boule fermée* de centre $a$ et de rayon $r$ est
   $$B_f(a,r) := \{x \in E \mid \|x - a\| \leqslant r\}.$$
3. La *sphère* de centre $a$ et de rayon $r$ est
   $$S(a,r) := \{x \in E \mid \|x - a\| = r\}.$$

**Remarque**
*On étend la définition des boules fermées et des sphères au cas d'un rayon $r = 0$ : $B_f(a,0) = S(a,0) = \{a\}$.*

**Exemple 5 (dessiner une boule)**
Tracer les boules unités fermées de $\mathbb R^2$ pour $\| \ \|_\infty$, $\| \ \|_2$ et $\| \ \|_1$.

### 3.2 Parties convexes

On se place dans un $\mathbb R$-espace vectoriel (pas forcément normé pour l'instant).

**Exemple 6 (paramétrisation d'un segment)** (p. 5)
Soient $x$ et $y$ deux vecteurs d'un $\mathbb R$-espace vectoriel $E$. On définit le *segment*
$$[x,y] = \left\{ x + \lambda \overrightarrow{xy} \;\middle|\; \lambda \in [0,1] \right\}.$$
Alors
$$[x,y] = \left\{ (1-\lambda)x + \lambda y \;\middle|\; \lambda \in [0,1] \right\}.$$

**Définition 4 (partie convexe)**
Une partie $C$ d'un $\mathbb R$-espace vectoriel $E$ est dite *convexe* si
$$\forall (x,y) \in C^2 \quad \forall \lambda \in [0,1], \quad (1-\lambda)x + \lambda y \in C.$$
Autrement dit, $C$ est convexe si $C$ contient tous les segments reliant les points de $C$.

**Exemple**
*La partie vide, les singletons, les segments, les sous-espaces vectoriels et les sous-espaces affines sont des parties convexes de $E$.*

**Exemple 7 (lien avec des notions connues)**
1. Les parties convexes de $\mathbb R$ sont les intervalles de $\mathbb R$.
2. Soient $I$ un intervalle de $\mathbb R$ et $f : I \to \mathbb R$. La fonction $f$ est convexe si et seulement si son épigraphe est une partie convexe de $\mathbb R^2$.
   *L'épigraphe de $f$ est la partie du plan $\mathbb R^2$ située au dessus du graphe de $f$.*

**Proposition 8 (convexité des boules)**
Les boules (ouvertes et fermées) d'un espace vectoriel normé $E$ sont des parties convexes de $E$.

### 3.3 Parties, suites et fonctions bornées

**Définition 5 (bornitude dans un espace vectoriel normé)**
1. Une partie $A$ de $E$ est *bornée* si
   $$\exists R \in \mathbb R_+ \quad \forall a \in A, \quad \|a\| \leqslant R.$$
   *Autrement dit, $A \subset B_f(0,R)$.*
2. Une fonction $f : D \to E$ est *bornée* si
   $$\exists R \in \mathbb R_+ \quad \forall x \in D, \quad \|f(x)\| \leqslant R.$$
   *Autrement dit, $f(D) \subset B_f(0,R)$.*
3. Une suite $(u_n)_{n \in \mathbb N}$ est *bornée* si
   $$\exists R \in \mathbb R_+ \quad \forall n \in \mathbb N, \quad \|u_n\| \leqslant R.$$
   *Autrement dit, $\{u_n \mid n \in \mathbb N\} \subset B_f(0,R)$.*

**Remarque** (p. 6)
*Cela dépend de la norme choisie. Une même partie peut être bornée pour une norme, mais pas pour une autre…*

---

## 4 Suites convergentes dans un espace vectoriel normé (p. 6)

### 4.1 Convergence d'une suite

**Définition 6 (suite convergente)**
Soient $(u_n)_{n \in \mathbb N}$ une suite de vecteurs de $E$ et $\ell \in E$. On dit que la suite $(u_n)$ *converge vers $\ell$* si
$$\lim_{n \to +\infty} \|u_n - \ell\| = 0.$$
On note alors $u_n \longrightarrow \ell$.

**Remarques**
- i. $u_n \longrightarrow \ell$ si et seulement si
  $$\boxed{\forall \varepsilon > 0 \quad \exists n_0 \in \mathbb N \quad \forall n \geqslant n_0, \quad \|u_n - \ell\| \leqslant \varepsilon}.$$
- ii. La convergence, comme la limite, dépend de la norme choisie.

**Proposition 9 (unicité de la limite)**
Si une suite $(u_n)$ converge, c'est vers un unique $\ell \in E$. On dit que $\ell$ est **la** limite de la suite $(u_n)$ et on note
$$\lim u_n := \ell.$$

**Exemple 8 (changement de norme = changement de comportement)**
On se place dans $\mathscr C([0,1])$ et on définit $f_n : x \mapsto x^n$.
- a. Montrer que la suite $(f_n)_n$ converge vers $0$ pour la norme $\| \ \|_1$.
- b. Montrer que la suite $(f_n)_n$ ne converge pas vers $0$ pour la norme $\| \ \|_\infty$.

**Définition 7 (suite divergente)**
Une suite *divergente* est une suite qui n'est pas convergente.

### 4.2 Opérations sur les suites convergentes

**Proposition 10 (convergente $\Longrightarrow$ bornée)**
Toute suite convergente est bornée.

**Proposition 11 (opérations sur les limites)** (p. 7)
Soient $(u_n)_n$ et $(v_n)_n$ deux suites convergentes de vecteurs de $E$. On pose
$$\ell_u := \lim u_n \quad\text{et}\quad \ell_v := \lim v_n.$$
- a. Pour tous $\lambda, \mu \in \mathbb K$, la suite $(\lambda u_n + \mu v_n)_n$ est convergente et
  $$\lim(\lambda u_n + \mu v_n) = \lambda \ell_u + \mu \ell_v.$$
- b. La suite $(\|u_n\|)_n$ est convergente et
  $$\lim \|u_n\| = \|\ell_u\|.$$
- c. Si $(\lambda_n)_n$ est une suite de scalaires convergeant vers $\lambda$ alors la suite $(\lambda_n u_n)_n$ est convergente et
  $$\lim(\lambda_n u_n) = \lambda \ell_u.$$

### 4.3 Suite d'un espace produit

**Proposition 12 (suite d'un espace produit)**
Soient $(E_1, \| \ \|_1), \dots, (E_p, \| \ \|_p)$ des espaces vectoriels normés. On munit $E_1 \times \dots \times E_p$ de la norme produit
$$\big\|(x^{(1)}, \dots, x^{(p)})\big\| = \max\left(\big\|x^{(1)}\big\|_1, \dots, \big\|x^{(p)}\big\|_p\right).$$
Soit $(a_n)_{n \in \mathbb N}$ une suite de vecteurs de $E_1 \times \dots \times E_p$. On note ses termes
$$a_n = \left(a_n^{(1)}, \dots, a_n^{(p)}\right).$$
Alors la suite $(a_n)_{n \in \mathbb N}$ converge pour la norme $\| \ \|$ si et seulement si chaque suite $\left(a_n^{(i)}\right)_{n \in \mathbb N}$ converge pour la norme $\| \ \|_i$. Dans ce cas
$$\lim a_n = \left(\lim a_n^{(1)}, \dots, \lim a_n^{(p)}\right).$$
*(limite composante par composante.)*

### 4.4 Suites extraites et valeurs d'adhérence

**Définition 8 (suite extraite)**
Soit $(u_n)_{n \in \mathbb N}$ une suite de vecteurs de $E$. Une *suite extraite* de $(u_n)$ est une suite $\left(u_{\varphi(n)}\right)_n$ où $\varphi : \mathbb N \to \mathbb N$ est strictement croissante.

**Rappels**
*Soit $\varphi : \mathbb N \to \mathbb N$ une fonction strictement croissante. Alors $\varphi(n) \geqslant n$ pour tout $n \in \mathbb N$.*

**Proposition 13 (suite extraite d'une suite convergente)**
Toute suite extraite d'une suite convergente converge vers la même limite.

**Définition 9 (valeur d'adhérence)**
Les *valeurs d'adhérence* d'une suite $(u_n)_n$ sont les limites de ses suites extraites convergentes.

**Exemple** (p. 8)
*Une suite convergente n'a donc qu'une seule valeur d'adhérence : sa limite. La réciproque est généralement fausse. On verra cependant qu'elle devient vraie dans le cas fondamental d'une suite à termes dans une partie compacte.*

**Remarque 2 (condition suffisante de divergence)**
Une suite diverge dès lors qu'elle présente au moins deux valeurs d'adhérence.

**Exemple**
*La suite $\left((-1)^n\right)_{n \in \mathbb N}$ est divergente car elle admet $1 = \lim(-1)^{2n}$ et $-1 = \lim(-1)^{2n+1}$ comme valeurs d'adhérence.*

---

## 5 Comparaison de normes (p. 8)

### 5.1 Définition

**Définition 10 (normes équivalentes)**
Deux normes $\| \ \|_1$ et $\| \ \|_2$ sur $E$ sont dites *équivalentes* si
$$\exists \alpha > 0 \quad \exists \beta > 0 \quad \forall x \in E, \quad \alpha\|x\|_1 \leqslant \|x\|_2 \leqslant \beta\|x\|_1.$$

**Remarque**
*Naturellement, cela définit bien une relation d'équivalence sur l'ensemble des normes de $E$.*

**Exemple 9 (normes usuelles sur $\mathbb K^n$)**
Montrer que les normes $\| \ \|_1$, $\| \ \|_2$ et $\| \ \|_\infty$ de $\mathbb K^n$ sont équivalentes.

**Proposition 14 (propriétés conservées par des normes équivalentes)**
- Deux normes équivalentes définissent les mêmes parties bornées.
- Deux normes équivalentes définissent les mêmes suites convergentes et les mêmes limites. Une suite convergente aura la même limite, pour un norme comme pour l'autre.

**Remarque 3 (montrer que deux normes ne sont pas équivalentes)**
Soient $\| \ \|_1$ et $\| \ \|_2$ deux normes sur $E$.
S'il existe une suite $(u_n)_n$ telle que $\dfrac{\|u_n\|_2}{\|u_n\|_1} \longrightarrow +\infty$ alors il n'existe aucun $\beta > 0$ tel que $\| \ \|_2 \leqslant \beta \| \ \|_1$.

**Exemple 10 (deux normes non équivalentes)**
Sur $\mathbb R[X]$ on définit, pour $P(X) = \displaystyle\sum_{n \in \mathbb N} a_n X^n$,
$$\|P\|_\infty = \max_{n \in \mathbb N} |a_n| \quad\text{et}\quad \|P\|_1 = \sum_{n \in \mathbb N} |a_n|.$$
Montrer qu'il s'agit de deux normes sur $\mathbb R[X]$ qui ne sont pas équivalentes.

### 5.2 Cas fondamental de la dimension finie (p. 9)

**Théorème 15 (normes équivalentes en dimension finie)**
Si $E$ est de dimension finie alors toutes les normes de $E$ sont équivalentes.

*Démonstration non exigible.*

**Exemple 11 (un encadrement)**
Soit $n \in \mathbb N^\star$. Montrer qu'il existe $\alpha > 0$ et $\beta > 0$ tels que
$$\forall P \in \mathbb R_n[X], \quad \alpha \max_{0 \leqslant k \leqslant n} \left|P^{(k)}(0)\right| \leqslant \sup_{x \in \mathbb R} \frac{|P(x)|}{1 + |x|^n} \leqslant \beta \max_{0 \leqslant k \leqslant n} \left|P^{(k)}(0)\right|.$$

**Remarque 4 (la vie en dimension finie)**
Si $E$ est de dimension finie, toutes les normes sont équivalentes, donc définissent les mêmes suites convergentes. Une suite convergente aura la même limite, quelle que soit la norme utilisée.

**Corollaire 16 (convergence coordonnée par coordonnée)**
On suppose que $E$ est de dimension finie. Soit $\mathscr B = (e_1, \dots, e_p)$ une base de $E$.
Soit $(a_n)_{n \in \mathbb N}$ une suite de vecteurs de $E$. On la décompose dans la base $\mathscr B$ :
$$a_n = a_n^{(1)} e_1 + \dots + a_n^{(p)} e_p.$$
Alors la suite $(a_n)_{n \in \mathbb N}$ converge si et seulement si chaque suite $\left(a_n^{(i)}\right)_{n \in \mathbb N}$ converge. dans ce cas
$$\lim a_n = \left(\lim a_n^{(1)}\right) e_1 + \dots + \left(\lim a_n^{(p)}\right) e_p.$$
*(limite coordonnée par coordonnée.)*

**Exemples**
- i. *On sait que $(1, i)$ est une base du $\mathbb R$-espace vectoriel $\mathbb C$. Pour les suites de nombres complexes, on retrouve le lien entre les convergences des suites $(u_n)$, $(\operatorname{Re}(u_n))_n$ et $(\operatorname{Im}(u_n))_n$.*
- ii. *Une suite matricielle $(A_n)_n$ d'éléments de $\mathscr M_{p,q}(\mathbb K)$ est convergente si et seulement si les $pq$ suites numériques définies par les coefficients de $A_n$ sont convergentes.*
  *Le $\mathbb K$-espace vectoriel $\mathscr M_{p,q}(\mathbb K)$ est de dimension finie, donc toutes ses normes sont équivalentes. Il n'est pas utile de préciser la norme utilisée.*

---

## 6 Exercices (p. 9–11)

### Normes et boules

**Énoncé 1 [♦◇◇]** *une norme*
Soient $a_0, \dots, a_n$ des réels distincts. Montrer que l'on définit une norme $\| \ \|$ sur $\mathbb R_n[X]$ par
$$\|P\| = \max_{0 \leqslant k \leqslant n} |P(a_k)|.$$

**Énoncé 2 [♦◇◇]** *une norme* (p. 10)
Soient $E$ le $\mathbb R$-espace vectoriel des suites réelles bornées. Montrer que l'on définit une norme $\| \ \|$ sur $E$ par
$$\|u\| = \sum_{n=0}^{+\infty} \frac{|u_n|}{2^n}.$$

**Énoncé 3 [♦◇◇]** *transport de norme*
Soient $E$ et $F$ deux $\mathbb K$-espaces vectoriels et $\| \ \|$ une norme sur $E$. Soit $u \in \mathscr L(F,E)$ une application linéaire. Si $x \in F$, on pose
$$N(x) = \|u(x)\|.$$
Montrer que $N$ est une norme sur $F$ si et seulement si $u$ est injectif.

**Énoncé 4 [♦◇◇]** *norme ?*
Soit $A \subset \mathbb R$. Pour $P \in \mathbb R[X]$, on pose
$$N_A(P) = \sup_{t \in A} |P(t)|.$$
Déterminer une CNS sur $A$ pour que $N_A$ soit une norme sur $\mathbb R[X]$.

**Énoncé 5 [♦◇◇]** *diamètre d'une boule*
Si $A$ est une partie non vide et bornée d'un espace vectoriel normé $E$, le *diamètre de $A$* est
$$\delta(A) = \sup_{(x,y) \in A^2} \|y - x\|.$$
Déterminer le diamètre d'une boule de $E$.

**Énoncé 6 [♦◇◇]** *caractérisation des parties bornées*
Monter qu'une partie d'un espace vectoriel normé est bornée si et seulement si elle est incluse dans une boule.

**Énoncé 7 [♦♦◇]** *une norme*
Tracer la sphère unité pour la norme $\| \ \|$ de $\mathbb R^2$ définie par
$$\|(x,y)\| = \max\big(|y - x|, |x|, |y|\big).$$

**Énoncé 8 [♦♦◇]** *inégalités*
Soient $E$ un espace vectoriel normé et $x, y, z, t \in E$. Montrer les inégalités qui suivent.
- a. $$\|x\| + \|y\| \leqslant \|x + y\| + \|x - y\|.$$
- b. $$\|x - y\| + \|z - t\| \leqslant \|x - z\| + \|z - y\| + \|y - t\| + \|t - x\|.$$
- c. (On suppose $x \neq 0_E$ et $y \neq 0_E$.)
  $$\left\| \frac{x}{\|x\|} - \frac{y}{\|y\|} \right\| \leqslant \frac{2\|x - y\|}{\max(\|x\|, \|y\|)}.$$

### Parties convexes

**Énoncé 9 [◇◇◇]** *partie convexe*
Soient $C_0$ et $C_1$ deux parties convexes d'un $\mathbb R$-espace vectoriel $E$ et $a \in [0,1]$. On note
$$C_a = \left\{ (1-a)x + ay \;\middle|\; (x,y) \in C_0 \times C_1 \right\}.$$
Montrer que $C_a$ est une partie convexe de $E$.

**Énoncé 10 [♦♦◇]** *partie convexe et barycentres à coefficients positifs*
Soit $C$ une partie convexe d'un $\mathbb R$-espace vectoriel. Montrer que si $n \in \mathbb N^\star$ alors
$$\forall (x_1, \dots, x_n) \in C^n \quad \forall (\lambda_1, \dots, \lambda_n) \in \mathbb R_+^n, \quad \lambda_1 + \dots + \lambda_n = 1 \Longrightarrow \sum_{k=1}^n \lambda_k x_k \in C.$$

### Normes équivalentes (p. 11)

**Énoncé 11 [♦◇◇]** *famille de normes*
Soit $a = (a_k)_{k \in \mathbb N} \in \mathbb R^{\mathbb N}$. Pour $P = \displaystyle\sum_{k=0}^{+\infty} p_k X^k$ dans $\mathbb R[X]$, on pose $N_a(P) = \displaystyle\sum_{k=0}^{+\infty} |a_k p_k|$.
- a. Montrer que $N_a$ est une norme sur $\mathbb R[X]$ si et seulement si la suite $a$ ne s'annule pas.
- b. Soient $a$ et $b$ dans $\mathbb R^{\mathbb N}$ telles que $N_a$ et $N_b$ sont des normes. Montrer que ces normes sont équivalentes si et seulement si les suites $\dfrac ab$ et $\dfrac ba$ sont bornées.

**Énoncé 12 [♦♦◇]** *famille de normes*
Soit $E = \mathscr C([0,1],\mathbb R)$ et $E^+$ l'ensemble des fonctions strictement positives de $E$.
Pour toute fonction $\varphi \in E^+$ et pour toute fonction $f \in E$ on pose $\|f\|_\varphi = \displaystyle\int_0^1 \varphi(t)\,|f(t)|\,\mathrm dt$.
- a. Montrer que $\| \ \|_\varphi$ est une norme sur $E$.
- b. Montrer que les normes $\| \ \|_\varphi$ sont toutes équivalentes.

**Énoncé 13 [♦♦◇]** *normes sur l'espace des fonctions lipschitziennes*
Soient $(E, \|\cdot\|)$ un espace vectoriel normé et $A$ une partie non vide de $E$. On note
$$L = \left\{ f : A \to E \mid \exists k \in \mathbb R_+\ \forall (x,y) \in A^2,\ \|f(x) - f(y)\| \leqslant k\|x - y\| \right\},$$
et pour $f \in L$
$$K_f = \left\{ k \in \mathbb R_+ \mid \forall (x,y) \in A^2,\ \|f(x) - f(y)\| \leqslant k\|x - y\| \right\}.$$
- a. Vérifier que $L$ est un sous-espace vectoriel de $E^A$.
- b. Si $f \in L$, montrer que $c(f) = \inf K_f$ est bien définie et que $c(f) \in K_f$.
- c. Pour $a \in A$ et $f \in L$, on pose $N_a(f) = c(f) + \|f(a)\|$. Montrer que $N_a$ est une norme sur $L$.
- d. Si $(a,b) \in A^2$, montrer que les normes $N_a$ et $N_b$ sont équivalentes.

**Énoncé 14 [♦♦◇]** *normes équivalentes*
On pose $E = \left\{ f \in \mathscr C^1([0,1],\mathbb R) \mid f(0) = 0 \right\}$. Pour $f \in E$, on pose $n(f) = \|f\|_\infty + \|f'\|_\infty$ et $N(f) = \|f + f'\|_\infty$.
Montrer que $N$ et $n$ sont des normes sur $E$ et qu'elles sont équivalentes.

**Énoncé 15 [♦♦♦]** *normes équivalentes*
Soient $c \in [a,b]$ et $t_1, \dots, t_n$ distincts dans $[a,b]$. Sur $E = \mathscr C^n([a,b],\mathbb R)$ on définit
$$\|f\|_n = \sup_{k \in [\![0,n]\!]} \left\|f^{(k)}\right\|_\infty, \quad N(f) = \left\|f^{(n)}\right\|_\infty + \sum_{k=0}^{n-1} \left|f^{(k)}(c)\right| \quad\text{et}\quad N'(f) = \left\|f^{(n)}\right\|_\infty + \sum_{k=1}^n |f(t_k)|.$$
- a. Montrer que $\| \ \|_n$ et $N$ sont des normes équivalentes sur $E$.
- b. Montrer que $\| \ \|_n$ et $N'$ sont des normes équivalentes sur $E$.

---

## Remarques de recopie

- p. 8, Proposition 14 : « pour un norme comme pour l'autre » (lire « une norme »).
- p. 9, Corollaire 16 : « converge. dans ce cas » (minuscule après le point).
- p. 10, Énoncé 6 : « Monter » (lire « Montrer »).
