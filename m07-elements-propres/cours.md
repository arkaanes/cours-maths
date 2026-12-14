# m07 — Éléments propres

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Réduction 2/3 — Éléments propres », `07_eltspropres.pdf` (Drive, dossier Cours, id `1nKWSM8cmDvnCk_PkRVEsy7gcUuloXKiS`), 8 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Éléments propres en dimension quelconque (1.1 Valeurs propres et vecteurs propres ; 1.2 Propriétés) — 2 Cas de la dimension finie — 3 Réduction des endomorphismes et matrices nilpotents — 4 Exercices.

Dans tout ce qui suit, $n$ est un entier naturel, $\mathbb K$ est un sous-corps de $\mathbb C$ et $E$ est un $\mathbb K$-espace vectoriel.

---

## 1 Éléments propres en dimension quelconque (p. 1)

On se donne un endomorphisme $u$ de $E$ et une matrice $A \in \mathscr M_n(\mathbb K)$.

**Rappels**
*On décide de noter en colonne les vecteurs de $\mathbb K^n$. Autrement dit, on identifie $\mathbb K^n$ et $\mathscr M_{n,1}(\mathbb K)$.*
*Ainsi, si $X = \begin{pmatrix} x_1 \\ \vdots \\ x_n \end{pmatrix} \in \mathbb K^n$ alors $AX \in \mathbb K^n$.*

### 1.1 Valeurs propres et vecteurs propres

**Remarque**
*Soit $D$ une droite de $E$. Notons $D = \operatorname{Vect}(x)$ où $x \in E$ et $x \neq 0_E$. La droite $D$ est stable par $u$ si et seulement si $u(x) \in D$, c'est-à-dire si et seulement s'il existe $\lambda \in \mathbb K$ tel que $u(x) = \lambda x$.*

**Définition 1 (valeur propre et vecteurs propre)**
1. Soient $\lambda \in \mathbb K$ et $x \in E$ tels que
   $$\boxed{u(x) = \lambda x} \quad\text{et}\quad \boxed{x \neq 0_E}.$$
   On dit que
   - le scalaire $\lambda$ est une *valeur propre* de $u$ ;
   - le vecteur $x$ est un *vecteur propre* de $u$ associé à la valeur propre $\lambda$ ;
   - le sous-espace vectoriel $\boxed{E_\lambda := \operatorname{Ker}(u - \lambda \operatorname{Id}_E)}$ de $E$ est le *sous-espace propre* de $u$ associé à la valeur propre $\lambda$.
2. Soient $\lambda \in \mathbb K$ et $X \in \mathbb K^n$ tels que
   $$\boxed{AX = \lambda X} \quad\text{et}\quad \boxed{X \neq 0_{\mathbb K^n}}.$$
   On dit que
   - le scalaire $\lambda$ est une *valeur propre* de $A$ ;
   - le vecteur $X$ est un *vecteur propre* de $A$ associé à la valeur propre $\lambda$ ;
   - le sous-espace vectoriel $\boxed{E_\lambda := \operatorname{Ker}(A - \lambda I_n)}$ de $\mathbb K^n$ est le *sous-espace propre* de $A$ associé à la valeur propre $\lambda$.

**Remarques**
- i. $\boxed{\textit{Un vecteur propre est toujours non nul}}$.
- ii. *Les équations $u(x) = \lambda x$ ($x \neq 0_E$) et $AX = \lambda X$ ($X \neq 0$) sont appelées « équations aux éléments propres » ! ?*
- iii. $\boxed{\textit{Une droite est stable par } u \textit{ si et seulement si elle est engendrée par un vecteur propre de } u}$.
- iv. *Le sous-espace propre $E_\lambda$ est l'ensemble des vecteurs $x$ tels que $u(x) = \lambda x$ (y compris le vecteur nul). C'est l'ensemble constitué du vecteur nul et des vecteurs propres de $u$ associés à la valeur propre $\lambda$.*
- v. *Une matrice est inversible si et seulement si $0$ n'en est pas valeur propre.* En effet, $A \in GL_n(\mathbb R) \iff \operatorname{Ker} A = \{0\}$.
- vi. *Si $\lambda \in \mathbb K$, on note $E_\lambda := \operatorname{Ker}(u - \lambda \operatorname{Id}_E)$. Si $\lambda$ n'est pas une valeur propre de $u$, on a simplement $E_\lambda = \{0_E\}$.* (p. 2)

**Exemple 1 (en dimension infinie, tout peut arriver)**
- a. Déterminer les éléments propres d'une homothétie.
- b. *tous les scalaires comme valeurs propres.*
  Soient $E = \mathscr C^\infty(\mathbb R, \mathbb R)$. Déterminer les éléments propres de l'endomorphisme $u$ de $E$ défini par $u : f \mapsto f'$.
- c. *aucune valeur propre*
  Soient $E = \mathbb C[X]$. Déterminer les éléments propres de l'endomorphisme $u$ de $E$ défini par $u : P \mapsto XP$.

**Exemple 2 ($u \circ v$ et $v \circ u$)**
Soient $u \in \mathscr L(E,F)$ et $v \in \mathscr L(F,E)$. Soit $\lambda \in \mathbb K^\star$.
- a. Montrer que $\lambda$ est valeur propre de $u \circ v$ si et seulement si $\lambda$ est valeur propre de $v \circ u$.
- b. Montrer que $u$ induit un isomorphisme de $E_\lambda(v \circ u)$ sur $E_\lambda(u \circ v)$.

### 1.2 Propriétés

**Proposition 1 (stabilité en cas de commutation)**
Soient $u$ et $v$ deux endomorphismes de $E$ tels que $u \circ v = v \circ u$. Alors les sous-espaces propres de $u$ sont stables par $v$.

*Démonstration.* Soit $\lambda$ une valeur propre de $u$. Comme $u - \lambda \operatorname{Id}_E$ est un polynôme en $u$, il commute avec $v$. Dans ce cas, on sait que $E_\lambda = \operatorname{Ker}(u - \lambda \operatorname{Id}_E)$ est stable par $v$. ⊠

**Proposition 2 (les sous-espaces propres sont en somme directe)**
Soient $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.
- a. Des sous-espaces propres de $u$ (resp. de $A$) son toujours en somme directe.
- b. Toute famille de vecteurs propres de $u$ (resp. de $A$) associés à des valeurs propres distinctes est libre.

**Exemple**
*Soient $E = \mathscr C^\infty(\mathbb R, \mathbb R)$ et l'endomorphisme $D$ de $E$ défini par $D : f \mapsto f'$.*
- *Les fonctions $e_\lambda : t \mapsto e^{\lambda t}$, $\lambda \in \mathbb R$, sont vecteurs propres de $D$ pour les valeurs propres distinctes $\lambda$. Donc la famille $(e_\lambda)_{\lambda \in \mathbb R}$ est libre.*
- *Les fonctions $c_\lambda : t \mapsto \cos(\lambda t)$, $\lambda \in \mathbb R_+$, sont vecteurs propres de $D^2$ pour les valeurs propres distinctes $-\lambda^2$. Donc la famille $(c_\lambda)_{\lambda \in \mathbb R_+}$ est libre.*

**Proposition 3 (valeurs propres et polynômes)**
Soient $u \in \mathscr L(E)$, $x \in E$, $\lambda \in \mathbb K$ et $P \in \mathbb K[X]$.
1. Si $u(x) = \lambda x$ alors $P(u)(x) = P(\lambda)x$.
2. Si $P(u) = 0_{\mathscr L(E)}$ alors les valeurs propres de $u$ sont <u>des</u> racines de $P$

**Remarques** (p. 3)
- i. *En particulier, si $\lambda$ est valeur propre de $u$ alors $P(\lambda)$ est valeur propre de $P(u)$ et $E_\lambda(u) \subset E_{P(\lambda)}(P(u))$.*
- ii. *Si $P$ est un polynôme annulateur de $u$, les valeurs propres de $u$ sont* **parmi** *les racines de $P$, mais en général, certaines racines de $P$ ne sont pas valeurs propres de $u$.*
  Si $a$ n'est pas valeur propre de $u$ alors $(X - a)P(X)$ annule $u$, mais sa racine $a$ n'est pas valeur propre de $u$…

---

## 2 Cas de la dimension finie (p. 3)

On se donne un endomorphisme $u$ de $E$ et une matrice $A \in \mathscr M_n(\mathbb K)$. $\boxed{\text{On suppose que } E \text{ est de dimension finie}}$.

**Définition 2 (spectre)**
Soient $E$ un $\mathbb K$-espace vectoriel de dimension finie égale à $n$, $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.
1. Le *spectre* de $u$, noté $\operatorname{Sp}(u)$, est l'ensemble des valeurs propres de $u$.
2. Le *spectre* de $A$, noté $\operatorname{Sp}(A)$, est l'ensemble des valeurs propres de $A$.

**Remarques**
- i. *Si $\mathbb K \subset \mathbb K' \subset \mathbb C$ sont des corps, la même matrice $A$ peut être vue comme à coefficients dans $\mathbb K$, dans $\mathbb K'$ ou dans $\mathbb C$. On peut donc rechercher ses valeurs propres dans $\mathbb K$, dans $\mathbb K'$ ou dans $\mathbb C$. Pour préciser le corps en jeu, on peut utiliser la notation $\operatorname{Sp}_{\mathbb K}(A)$. Naturellement*
  $$\mathbb K \subset \mathbb K' \Longrightarrow \operatorname{Sp}_{\mathbb K}(A) \subset \operatorname{Sp}_{\mathbb K'}(A).$$
  Si $\lambda \in \operatorname{Sp}_{\mathbb K}(A)$, il existe $X \in \mathbb K^n$ tel que $AX = \lambda X$ et $X \neq 0$. Alors $X \in \mathbb K'^n$, $AX = \lambda X$ et $X \neq 0$ assurent que $\lambda \in \operatorname{Sp}_{\mathbb K'}(A)$.
- ii. *Soient $\mathscr B$ une base de $E$, $x \in E$ et $\lambda \in \mathbb K$. On suppose que*
  $$A = \operatorname{Mat}_{\mathscr B}(u) \quad\text{et}\quad X = \operatorname{Mat}_{\mathscr B}(x) \in \mathbb K^n.$$
  *On dispose alors du dictionnaire $\mathscr L(E) \leftrightarrow \mathscr M_n(\mathbb K)$ suivant :*
  $$\begin{gathered}
  u(x) = \lambda x \iff AX = \lambda X \\
  x \text{ vecteur propre de } u \iff X \text{ vecteur propre de } A \\
  \lambda \text{ valeur propre de } u \iff \lambda \text{ valeur propre de } A \\
  \operatorname{Sp}(u) = \operatorname{Sp}_{\mathbb K}(A).
  \end{gathered}$$

**Remarque 1 (évidences fondamentales en dimension finie)**
Soit $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.
1. $\lambda \in \operatorname{Sp}(u) \iff \operatorname{Ker}(\lambda \operatorname{Id}_E - u) \neq \{0_E\} \iff \lambda \operatorname{Id}_E - u$ n'est pas bijective $\iff \det(\lambda \operatorname{Id}_E - u) = 0$.
2. $\lambda \in \operatorname{Sp}(A) \iff \operatorname{Ker}(\lambda I_n - A) \neq \{0\} \iff \lambda I_n - A$ n'est pas inversible $\iff \det(\lambda I_n - A) = 0$.

**Proposition 4 (les valeurs propres sont exactement les racines des polynômes minimaux et caractéristiques)**
Soient $E$ un $\mathbb K$-espace vectoriel de dimension finie égale à $n$, $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.
$$\operatorname{Sp}(u) = \left\{ x \in \mathbb K \;\middle|\; \mu_u(x) = 0 \right\} = \left\{ x \in \mathbb K \;\middle|\; \chi_u(x) = 0 \right\}$$
$$\operatorname{Sp}_{\mathbb K}(A) = \left\{ x \in \mathbb K \;\middle|\; \mu_A(x) = 0 \right\} = \left\{ x \in \mathbb K \;\middle|\; \chi_A(x) = 0 \right\}.$$

**Remarque** (p. 4)
*Deux matrices semblables ont le même spectre car elles ont le même polynôme caractéristique.*
*Retrouvons cela à partir de la définition. Soient $A$ et $B$ deux matrices semblables de $\mathscr M_n(\mathbb K)$ :*
$$\exists P \in GL_n(\mathbb K), \quad A = PBP^{-1}.$$
*Soit $\lambda$ une valeur propre de $A$ et $X \in \mathbb K^n$ un vecteur propre associé : $AX = \lambda X$, $X \neq 0$. On obtient*
$$BP^{-1}X = \lambda P^{-1}X, \quad P^{-1}X \neq 0$$
*si bien que $\lambda$ est valeur propre de $B$ et $P^{-1}X$ est un vecteur propre associé.*

**Exemple 3 (cas importants d'existence d'éléments propres)**
Soit $E$ un $\mathbb K$-espace vectoriel de dimension finie $n \geqslant 1$. Soient $u, v \in \mathscr L(E)$.
- a. Si $\mathbb K = \mathbb R$ et $n$ est impair, montrer que $\operatorname{Sp}(u) \neq \varnothing$.
- b. Si $\mathbb K = \mathbb C$, montrer que $\operatorname{Sp}(u) \neq \varnothing$.
- c. Si $\mathbb K = \mathbb C$ et $u \circ v = v \circ u$, montrer que $u$ et $v$ admettent un vecteur propre commun.

**Proposition 5 (finitude du spectre en dimension finie)**
Soient $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.
1. On suppose que $\dim E = n$. Alors $\operatorname{Sp}(u)$ est fini de cardinal au plus $n$.
2. $\operatorname{Sp}(A)$ est fini de cardinal au plus $n$.

**Définition 3 (multiplicité d'une valeur propre)**
Soient $E$ un $\mathbb K$-espace vectoriel de dimension finie égale à $n$, $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.
1. La *multiplicité* de la valeur propre $\lambda$ de $u$ est la multiplicité de $\lambda$ comme racine du polynôme $\chi_u$.
   Autrement dit, $\lambda$ est de multiplicité $m$ si
   $$\exists Q \in \mathbb K[X], \quad \chi_u(X) = (X - \lambda)^m Q(X), \quad Q(\lambda) \neq 0.$$
2. La *multiplicité* de la valeur propre $\lambda$ de $A$ est la multiplicité de $\lambda$ comme racine du polynôme $\chi_A$.
   Autrement dit, $\lambda$ est de multiplicité $m$ si
   $$\exists Q \in \mathbb K[X], \quad \chi_A(X) = (X - \lambda)^m Q(X), \quad Q(\lambda) \neq 0.$$

**Exemple 4 (valeurs propres d'une matrice triangulaire)**
$$\text{Si } A = \begin{pmatrix} \lambda_1 & a_{1,2} & \dots & a_{1,n} \\ 0 & \ddots & \ddots & \vdots \\ \vdots & \ddots & \ddots & a_{n-1,n} \\ 0 & \dots & 0 & \lambda_n \end{pmatrix}, \quad \text{alors} \quad \chi_A(X) = \prod_{k=1}^n (X - \lambda_k) \quad\text{et}\quad \operatorname{Sp}(A) = \{\lambda_1; \dots; \lambda_n\}.$$
*Les valeurs propres d'une matrice triangulaire et leurs multiplicités se lisent sur sa diagonale.*

**Proposition 6 (multiplicité d'une valeur propre et dimension du sous-espace propre)** (p. 5)
Soient $E$ un $\mathbb K$-espace vectoriel de dimension finie égale à $n$, $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.
On note $m_\lambda$ la multiplicité d'une valeur propre $\lambda$ de $u$ (resp. de $A$).
1. Si $\lambda \in \operatorname{Sp}(u)$ alors $\boxed{1 \leqslant \dim E_\lambda \leqslant m_\lambda}$.
2. Si $\lambda \in \operatorname{Sp}_{\mathbb K}(A)$ alors $\boxed{1 \leqslant \dim E_\lambda \leqslant m_\lambda}$.

**Corollaire 7 (conséquence importante)**
Si $m_\lambda = 1$ alors $\dim E_\lambda = 1$ ($E_\lambda$ est une droite vectorielle).

*Démonstration.* Conséquence évidente de la proposition. ⊠

**Remarque**
*La dimension d'un sous-espace propre $E_\lambda := \operatorname{Ker}(A - \lambda I_n)$ peut s'obtenir par la formule du rang :*
$$\boxed{\dim E_\lambda = n - \operatorname{rg}(A - \lambda I_n)}.$$
*Lorsque la matrice $A - \lambda I_n$ est de rang « évident », la dimension du sous-espace propre $E_\lambda$ est évidente…*

**Exemple 5 (déterminer un polynôme caractéristique grâce aux valeurs propres !)**
Soient $n \in \mathbb N^\star$ et $A \in \mathscr M_{2n}(\mathbb R)$ la matrice en « damier »
$$A = \begin{pmatrix} 1 & 0 & 1 & 0 & \dots & 1 & 0 \\ 0 & 1 & 0 & 1 & \dots & 0 & 1 \\ \vdots & \vdots & \vdots & \vdots & & \vdots & \vdots \\ 1 & 0 & 1 & 0 & \dots & 1 & 0 \\ 0 & 1 & 0 & 1 & \dots & 0 & 1 \end{pmatrix}.$$
Déterminer le rang de $A$. En déduire le polynôme caractéristique de $A$.

---

## 3 Réduction des endomorphismes et matrices nilpotents (p. 5)

Soit $E$ un $\mathbb K$-espace vectoriel.

**Définition 4 (nilpotents dans $\mathscr L(E)$ et $\mathscr M_n(\mathbb K)$)**
1. Un endomorphisme $u$ de $E$ est *nilpotent* si
   $$\exists p \in \mathbb N^\star, \quad u^p = 0_{\mathscr L(E)}.$$
2. Une matrice $A$ de $\mathscr M_n(\mathbb K)$ est *nilpotente* si
   $$\exists p \in \mathbb N^\star, \quad A^p = 0_n.$$
3. L'*indice de nilpotence* d'un endomorphisme nilpotent $u$ (resp. d'une matrice nilpotente $A$) est le plus petit entier $p \in \mathbb N^\star$ tel que $u^p = 0_{\mathscr L(E)}$ (resp. $A^p = 0_n$).

**Remarques**
- i. *Si $p$ est l'indice de nilpotence de $u$ (resp. $A$) alors $u^k = 0_{\mathscr L(E)}$ (resp. $A^k = 0_n$) dès que $k \geqslant p$.*
  En effet, si $k \geqslant p$ on peut écrire que $u^k = u^{k-p} \circ u^p = u^{k-p} \circ 0 = 0$.
- ii. *Si $E$ est de dimension finie, $\mathscr B$ est une base de $E$ et* (p. 6)
  $$A = \operatorname{Mat}_{\mathscr B}(u)$$
  *alors $A$ est nilpotente si et seulement si $u$ est nilpotent. Dans ce cas, leur indice de nilpotence est le même.*
  Cela provient de $A^k = \operatorname{Mat}_{\mathscr B}\left(u^k\right)$.
- iii. *Si $\dim E \geqslant 1$, alors $u^p = 0_{\mathscr L(E)}$ n'est ni injectif ni surjectif. À plus forte raison, $u$ n'est ni injectif ni surjectif car la composée d'applications injectives (resp. surjectives) est injective (resp. surjective).*

**Exemple 6 (inverse et nilpotent)**
Soit $N \in \mathscr M_n(\mathbb K)$ une matrice nilpotente. Montrer que $I_n + N$ est inversible et déterminer son inverse.

**Théorème 8 (trigonalisation des nilpotents)**
On suppose que $E$ est de dimension finie égale à $n$.
1. Soit $u \in \mathscr L(E)$. Il y a équivalence entre
   - i) l'endomorphisme $u$ est nilpotent ;
   - ii) il existe une base $\mathscr B$ de $E$ telle que
     $$\operatorname{Mat}_{\mathscr B}(u) = \begin{pmatrix} 0 & a_{1,2} & \dots & a_{1,n} \\ 0 & \ddots & \ddots & \vdots \\ \vdots & \ddots & 0 & a_{n-1,n} \\ 0 & \dots & 0 & 0 \end{pmatrix} \ ;$$
   - iii) $\chi_u = X^n$.
2. Soit $A \in \mathscr M_n(\mathbb K)$. Il y a équivalence entre
   - i) la matrice $A$ est nilpotente ;
   - ii) il existe $P \in GL_n(\mathbb K)$ telle que
     $$A = P \begin{pmatrix} 0 & a_{1,2} & \dots & a_{1,n} \\ 0 & \ddots & \ddots & \vdots \\ \vdots & \ddots & 0 & a_{n-1,n} \\ 0 & \dots & 0 & 0 \end{pmatrix} P^{-1} \ ;$$
   - iii) $\chi_A = X^n$.

**Remarque**
*Dans le cas d'un nilpotent, la seule valeur propre est donc $0$. Cela se voit sur les racines du polynôme caractéristique ou sur les coefficients diagonaux d'une représentation matricielle triangulaire. Ou encore sans rien savoir : si $u(x) = \lambda x$ avec $x \neq 0$ et $u^p = 0$, alors $0 = u^p(x) = \lambda^p x$, ce qui impose $\lambda = 0$ car $x \neq 0$.*

**Corollaire 9 (majoration de l'indice de nilpotence)**
On suppose que $E$ est de dimension finie égale à $n$.
1. Si $u$ est un endomorphisme nilpotent de $E$, son indice de nilpotence $p$ vérifie
   $$p \leqslant n.$$
2. Si $A$ est une matrice nilpotente de $\mathscr M_n(\mathbb K)$, son indice de nilpotence $p$ vérifie
   $$p \leqslant n.$$

**Exemple 7 (nilpotent d'indice maximal)**
- a. Soit $A \in \mathscr M_n(\mathbb K)$ une matrice nilpotente d'indice de nilpotence $n$. Montrer qu'il existe $P \in GL_n(\mathbb K)$ tel que $A = P \begin{pmatrix} 0 & 1 & & (0) \\ & \ddots & \ddots & \\ & & \ddots & 1 \\ (0) & & & 0 \end{pmatrix} P^{-1}$.
- b. Montrer que pour tout $p \in [\![1,n]\!]$ il existe une matrice de $\mathscr M_n(\mathbb K)$ nilpotente d'indice $p$.

---

## 4 Exercices (p. 7–8)

### Éléments propres

**Énoncé 1 [♦♦◇]** *recherche de valeurs propres*
Soit $\mathscr E = \mathbb C^{\mathbb N^\star}$. Pour $(u_n)_{n \geqslant 1} \in \mathscr E$ et $n \in \mathbb N^\star$, on pose
$$c(u)_n = \frac1n \sum_{k=1}^n u_k.$$
- a. Déterminer les valeurs propres et les vecteurs propres de $c$.
- b. Soit $F$ le sous-espace vectoriel de $E$ composé des suites convergentes. Montrer que $F$ est stable par $c$. Déterminer les éléments propres de l'endomorphisme induit par $c$ sur $F$.

**Énoncé 2 [♦♦◇]** *éléments propres*
On note $E = \mathscr C(\mathbb R_+, \mathbb R)$. Pour $f \in E$, on définit la fonction $T(f)$ de $\mathbb R_+$ dans $\mathbb R$ par
$$T(f)(0) = f(0) \quad\text{et, pour tout } x > 0,\ T(f)(x) = \frac1x \int_0^x f(t)\,\mathrm dt.$$
- a. Montrer que $T : f \mapsto T(f)$ est un endomorphisme de $E$
- b. Quels sont ses éléments propres ?

**Énoncé 3 [♦♦◇]** *éléments propres*
$E = \mathscr C([0,1], \mathbb R)$. Si $f \in E$, on pose
$$T(f) : x \in [0,1] \mapsto \int_0^1 \min(x,t) f(t)\,\mathrm dt.$$
Montrer que $T$ est un endomorphisme de $E$ et déterminer ses éléments propres.

**Énoncé 4 [♦◇◇]** *éléments propres*
Soient $A \in \mathscr M_n(\mathbb C)$ et $M = \begin{pmatrix} 0 & I_n \\ A & 0 \end{pmatrix}$. Déterminer les éléments propres de $M$ en fonction de ceux de $A$.

**Énoncé 5 [♦◇◇]** *famille libre*
Si $\alpha \in \mathbb R$, on définit $e_\alpha : t \mapsto t^\alpha$. Montrer que la famille $(e_\alpha)_{\alpha \in \mathbb R}$ est une famille libre de vecteurs de $\mathscr C^\infty\left(\mathbb R_+^\star, \mathbb R\right)$.
*Considérer $u(f) : t \mapsto tf'(t)$.*

**Énoncé 6 [♦♦◇]** *disques de Gerschgorin*
Soit $A \in \mathscr M_n(\mathbb C)$. Montrer que
$$\operatorname{Sp}(A) \subset \bigcup_{k=1}^n D_f\left(a_{k,k}, \sum_{\substack{\ell=1 \\ \ell \neq k}}^n |a_{k,\ell}|\right).$$

**Énoncé 7 [♦♦◇]** *valeur propre commune*
Soit $E$ un $\mathbb C$-espace vectoriel de dimension finie non nulle. Soient $f, g, h \in \mathscr L(E)$ tels que
$$h \neq 0 \quad\text{et}\quad f \circ h = h \circ g.$$
- a. Montrer que pour tout $P \in \mathbb K[X]$, $P(f) \circ h = h \circ P(g)$.
- b. En déduire que $f$ et $g$ ont une valeur propre commune.

**Énoncé 8 [♦◇◇]** *matrice antisymétrique*
Soit $A \in \mathscr M_n(\mathbb R)$ une matrice antisymétrique. Montrer que
$$\operatorname{Sp}_{\mathbb C}(A) \subset i\mathbb R.$$
*Si $X$ est un vecteur propre complexe de $A$, considérer $\overline X^{\mathrm T} AX$.*

**Énoncé 9 [♦◇◇]** *polynôme caractéristique* (p. 8)
Soit $(a_1, \dots, a_n) \in \mathbb C^n$ tel que $a_2 \neq 0$. On définit $A_n = \begin{pmatrix} a_1 & a_2 & \cdots & a_n \\ a_2 & 0 & \cdots & 0 \\ \vdots & \vdots & & \vdots \\ a_n & 0 & \cdots & 0 \end{pmatrix}$.
- a. On note $\chi_n = \det(XI_n - A_n)$. Calculer $\chi_2$ et $\chi_3$.
- b. Montrer que $\chi_n$ est divisible par $X^{n-2}$.
- c. Montrer que $\chi_n = X^{n-2}(X^2 - a_1 X - b)$, avec $b = \displaystyle\sum_{k=2}^n a_k^2$.

**Énoncé 10 [♦♦♦]** *polynômes caractéristiques*
Soient $A, B \in \mathscr M_n(\mathbb C)$. Montrer que
$$\operatorname{Sp}(A) \cap \operatorname{Sp}(B) \neq \varnothing \iff \chi_A(B) \notin GL_n(\mathbb C) \iff \exists M \in \mathscr M_n(\mathbb C),\ AM = MB \text{ et } M \neq 0.$$

**Énoncé 11 [♦♦♦]** *vecteur propre commun*
Soient $E$ un $\mathbb C$-espace vectoriel de dimension finie non nulle, $u, v \in \mathscr L(E)$ et $a \in \mathbb C$ tels que
$$u \circ v - v \circ u = au.$$
- a. On suppose que $a = 0$. Montrer que $u$ et $v$ ont un vecteur propre commun.
- b. On suppose $a \neq 0$. Calculer, pour $n \in \mathbb N$, $u^n \circ v - v \circ u^n$ et en déduire que $u$ est nilpotent.
- c. Conclure $u$ et $v$ ont toujours un vecteur propre commun.

### Nilpotents

**Énoncé 12 [♦◇◇]** *endomorphismes nilpotents*
Soient $n \in \mathbb N^\star$ et $a \in \mathbb K$. On définit les endomorphismes de $\mathbb K_n[X]$ $D$ et $\Delta$ par
$$D(P) = P' \quad\text{et}\quad \Delta(P) = P(X + a) - P(X).$$
Montrer que $D$ et $\Delta$ sont des endomorphismes nilpotents de $\mathbb K_n[X]$ et déterminer leur indice de nilpotence.

**Énoncé 13 [♦◇◇]** *sous-groupe de $GL_n(\mathbb K)$*
Soient $N$ un matrice nilpotente de $\mathscr M_n(\mathbb K)$.
- a. Montrer que $I_n + N \in GL_n(\mathbb K)$ et $(I_n + N)^{-1} \in \mathbb K[N]$.
- b. Montrer que $H$ est un sous-groupe abélien de $GL_n(\mathbb K)$ où
  $$H = \left\{ P(N) \mid P \in \mathbb K[X] \text{ t.q. } P(0) = 1 \right\}.$$

**Énoncé 14 [♦♦◇]** *nilpotence d'un polynôme de matrice*
Soient $A \in \mathscr M_n(\mathbb K)$, $\operatorname{Sp}(A) = \{\lambda_1; \dots; \lambda_r\}$ et $P \in \mathbb C[X]$. Montrer que
$$P(A) \text{ nilpotente} \iff (X - \lambda_1) \dots (X - \lambda_r) \mid P.$$

**Énoncé 15 [♦♦◇]** *matrice nilpotente*
Soient $A, B \in \mathscr M_n(\mathbb K)$ telles que
$$AB - BA = A.$$
- a. Montrer que
  $$\forall k \in \mathbb N, \quad A^k B - BA^k = kA^k.$$
- b. En déduire que $A$ est nilpotente.

**Énoncé 16 [♦♦◇]** *condition pour qu'un sous-espace contienne une matrice nilpotente non nulle*
Soit $F$ un sous-espace vectoriel de $\mathscr M_n(\mathbb K)$ tel que $\dim F > \dfrac{n(n+1)}{2}$. Montrer que $F$ contient une matrice nilpotente non nulle.

**Énoncé 17 [♦♦◇]** *nilpotent et déterminant*
Soient $A, B \in \mathscr M_n(\mathbb K)$ telles que $A$ est nilpotente, $AB = BA$ et $B$ est inversible. Montrer que
$$\det(A + B) = \det(B).$$

**Énoncé 18 [♦♦♦]** *racine carrée d'un endomorphisme unipotent*
Soit $u \in \mathscr L(E)$ un endomorphisme nilpotent. Montrer qu'il existe $v \in \mathscr L(E)$ tel que $v^2 = \operatorname{Id}_E + u$.

---

## Remarques de recopie

- p. 1, Définition 1 : titre « valeur propre et vecteurs propre ».
- p. 1, Remarques v : $A \in GL_n(\mathbb R)$ alors que le corps est $\mathbb K$.
- p. 2, Proposition 2.a : « son toujours » (lire « sont »).
- p. 7, Énoncé 1 : l'espace est noté $\mathscr E$ puis $E$.
- p. 8, Énoncé 11.c : « Conclure $u$ et $v$ » (lire « Conclure que ») ; Énoncé 13 : « un matrice ».
