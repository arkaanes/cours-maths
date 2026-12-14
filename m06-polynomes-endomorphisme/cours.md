# m06 — Polynômes d'endomorphisme

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Réduction 1/3 — Polynômes d'endomorphisme », `06_polendo.pdf` (Drive, dossier Cours, id `1ZFjoyWrUvCT0y2AHC5Me3BFX7vQEseyx`), 12 pages. C'est la numérotation de référence de ce fichier.
- Version « spéciale » (chapitre fait à distance, preuves tapées) : `06_polendo_en_pyjama.pdf` (id `1C5aMc0KMpj1xc9Ywa67Bwwm-V1biVZ01`), 10 pages, numérotation propre. Ses démonstrations sont recopiées en fin de fichier, rattachées aux énoncés du poly principal.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly principal.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Polynôme d'un endomorphisme ou d'une matrice carrée — 2 Polynôme caractéristique — 3 Polynôme minimal et polynômes annulateurs — 4 Lemme de décomposition des noyaux — 5 Exercices.

Dans tout ce qui suit, $n$ est un entier naturel, $\mathbb K$ est un sous-corps de $\mathbb C$ et $E$ est un $\mathbb K$-espace vectoriel.

---

## 1 Polynôme d'un endomorphisme ou d'une matrice carrée (p. 1)

**Exemple 1 (évaluation polynomiale dans une algèbre)**
Soit $A$ une $\mathbb K$-algèbre. Soient $u \in A$ et $P \in \mathbb K[X]$. Notons
$$P(X) = \sum_{k=0}^d a_k X^k.$$
Les coefficients d'un polynôme étant uniques, on définit sans ambiguïté l'élément $P(u)$ de $A$ par
$$P(u) := \sum_{k=0}^d a_k u^k.$$
Montrer que
$$f : \begin{array}{ccc} \mathbb K[X] & \longrightarrow & A \\ P & \longmapsto & P(u) \end{array}$$
est un morphisme de $\mathbb K$-algèbres, c'est-à-dire que pour tous $P, Q \in \mathbb K[X]$ et $\lambda, \mu \in \mathbb K$,
1. $(\lambda P + \mu Q)(u) = \lambda P(u) + \mu Q(u)$ ;
2. $(PQ)(u) = P(u) \cdot Q(u)$ ;
3. $1_{\mathbb K[X]}(u) = 1_A$.

Montrer en outre que
4. $(P \circ Q)(u) = P(Q(u))$.

**Définition 1 (polynôme d'un endomorphisme, d'une matrice carrée)**
Soit $P \in \mathbb K[X]$,
$$P(X) = \sum_{k=0}^d a_k X^k.$$
1. *polynôme en $u$*
   Si $u \in \mathscr L(E)$, on définit
   $$P(u) := \sum_{k=0}^d a_k u^k. \qquad \text{Alors } P(u) \in \mathscr L(E).$$
   L'ensemble des polynômes en $u$ est noté $\mathbb K[u]$.
2. *polynôme en $A$*
   Si $A \in \mathscr M_n(\mathbb K)$, on définit
   $$P(A) := \sum_{k=0}^d a_k A^k. \qquad \text{Alors } P(A) \in \mathscr M_n(\mathbb K).$$
   L'ensemble des polynômes en $A$ est noté $\mathbb K[A]$.

**Rappels** (p. 2)
*Dans le cas d'un endomorphisme $u$, ses puissances $u^k$ désignent les composées $k^e$ :*
$$u^0 = \operatorname{Id}_E, \qquad u^k = \underbrace{u \circ \dots \circ u}_{k \text{ facteurs}}.$$

**Remarque 1 (écritures gravement fautives)**
On conserve les notations de la définition.
1. On sait que $u^0 = \operatorname{Id}_E$ et $A^0 = I_n$. On écrit donc
   $$P(u) = a_d u^d + \dots + a_1 u + a_0 \operatorname{Id}_E \qquad P(A) = a_d A^d + \dots + a_1 A + a_0 I_n.$$
   Les termes $\operatorname{Id}_E$ et $I_n$ ne seront jamais oubliés. Ils ne peuvent pas être confondus avec le scalaire $1_{\mathbb K}$.
2. Si $x$ est un vecteur de $E$, son image par l'endomorphisme $P(u)$ se note
   $$P(u)(x).$$
   On dispose aussi du vecteur $u(x)$. Comme $E$ n'est généralement pas une algèbre, l'écriture ~~$P(u(x))$~~ est gravement fautive car dénuée de sens.
3. Voyons les risques de confusion dans le cas où $E$ est une algèbre. Par exemple, soient $A \in \mathscr M_n(\mathbb K)$ et $u$ l'endomorphisme de $\mathscr M_n(\mathbb K)$ défini par
   $$\forall M \in \mathscr M_n(\mathbb K), \quad u(M) = AM.$$
   D'abord
   $$\forall M \in \mathscr M_n(\mathbb K), \quad u^k(M) = A^k M.$$
   À ne pas surtout pas confondre avec
   $$u(M)^k = (AM)^k.$$
   De même
   $$P(u)(M) = \sum_{k=0}^d a_k u^k(M) = \sum_{k=0}^d a_k A^k M = P(A)M,$$
   À ne surtout pas confondre avec
   $$P(u(M)) = P(AM) = \sum_{k=0}^d a_k (AM)^k.$$

**Proposition 1 (opérations polynomiales)**
Soient $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.
1. Les applications
   $$\left|\begin{array}{ccc} \mathbb K[X] & \to & \mathscr L(E) \\ P & \mapsto & P(u) \end{array}\right. \quad\text{et}\quad \left|\begin{array}{ccc} \mathbb K[X] & \to & \mathscr M_n(\mathbb K) \\ P & \mapsto & P(A) \end{array}\right.$$
   sont des morphismes d'algèbres. Autrement dit, pour tous $P, Q \in \mathbb K[X]$ et $\lambda, \mu \in \mathbb K$,
   $$\begin{aligned}
   (\lambda P + \mu Q)(u) &= \lambda P(u) + \mu Q(u) & (\lambda P + \mu Q)(A) &= \lambda P(A) + \mu Q(A) \\
   (PQ)(u) &= P(u) \circ Q(u) & (PQ)(A) &= P(A)Q(A) \\
   1_{\mathbb K[X]}(u) &= \operatorname{Id}_E & 1_{\mathbb K[X]}(A) &= I_n.
   \end{aligned}$$
   En outre, $(P \circ Q)(u) = P(Q(u))$ et $(P \circ Q)(A) = P(Q(A))$.
2. $\mathbb K[u]$ est une sous-algèbre commutative de $\mathscr L(E)$.
   $\mathbb K[A]$ est une sous-algèbre commutative de $\mathscr M_n(\mathbb K)$.

*Démonstration.* (p. 3)
1. Exemple 1.
2. En tant qu'images de l'algèbre $\mathbb K[X]$ par les morphismes d'algèbres précédents, $\mathbb K[u]$ (resp. $\mathbb K[A]$) est une sous-algèbre de $\mathscr L(E)$ (resp. $\mathscr M_n(\mathbb K)$). La commutativité résulte de $P(u) \circ Q(u) = (PQ)(u) = (QP)(u) = Q(u) \circ P(u)$ et $P(A)Q(A) = (PQ)(A) = (QP)(A) = Q(A)P(A)$. ⊠

**Remarques**
- i. *On suppose que $E$ est de dimension finie et que $\mathscr B$ est un base de $E$. Soit*
  $$A = \operatorname{Mat}_{\mathscr B}(u).$$
  *L'application $u \in \mathscr L(E) \mapsto \operatorname{Mat}_{\mathscr B}(u) \in \mathscr M_n(\mathbb K)$ est un morphisme d'algèbres. Donc*
  $$\forall k \in \mathbb N, \quad A^k = \operatorname{Mat}_{\mathscr B}\left(u^k\right),$$
  *puis par linéarité*
  $$\forall a_0, \dots, a_d \in \mathbb K, \quad \sum_{k=0}^d a_k A^k = \operatorname{Mat}_{\mathscr B}\left(\sum_{k=0}^d a_k u^k\right).$$
  *Ainsi*
  $$\forall P \in \mathbb K[X], \quad P(A) = \operatorname{Mat}_{\mathscr B}(P(u)).$$
- ii. *Si $A, B \in \mathscr M_n(\mathbb K)$ et $P \in GL_n(\mathbb K)$ sont telles que*
  $$\boxed{A = PBP^{-1}},$$
  *alors*
  $$\forall Q \in \mathbb K[X], \quad \boxed{Q(A) = PQ(B)P^{-1}}.$$
  En effet, une récurrence montre que $A^k = PB^kP^{-1}$ si $k \in \mathbb N$, puis en notant $Q := \sum_{k=0}^d a_k X^k$ on obtient $Q(A) = P\left(\sum_{k=0}^d a_k B^k\right)P^{-1} = PQ(B)P^{-1}$.

**Exemple 2 (calcul de l'inverse grâce à un polynôme annulateur)**
Soient $u \in \mathscr L(E)$ et $P \in \mathbb K[X]$ tels que
$$P(u) = 0_{\mathscr L(E)} \quad\text{et}\quad P(0) \neq 0.$$
Montrer que $u$ est un automorphisme de $E$.

---

## 2 Polynôme caractéristique (p. 3)

On suppose que $E$ est de dimension finie.

**Définition 2 (polynôme caractéristique)**
1. On suppose que $E$ est de dimension finie. Soit $u \in \mathscr L(E)$. Le *polynôme caractéristique de $u$* est l'unique polynôme $\chi_u \in \mathbb K[X]$ tel que
   $$\forall \lambda \in \mathbb K, \quad \chi_u(\lambda) = \det(\lambda \operatorname{Id}_E - u).$$
2. Soit $A \in \mathscr M_n(\mathbb K)$. Le *polynôme caractéristique de $A$* est l'unique polynôme $\chi_A \in \mathbb K[X]$ tel que
   $$\forall \lambda \in \mathbb K, \quad \chi_A(\lambda) = \det(\lambda I_n - A).$$

*Justification.* L'existence du polynôme caractéristique sera prouvée dans la proposition suivante. Justifions son unicité. Soit $P$ un autre polynôme tel que pour tout $\lambda \in \mathbb K$, $\det(\lambda \operatorname{Id}_E - u) = P(\lambda) = \chi_u(\lambda)$. Le polynôme $P - \chi_u$ admet alors une infinité de racines (tous les $\lambda \in \mathbb K$), il est donc nul. ⊠

**Remarques** (p. 4)
- i. *Soit $\mathscr B$ une base de $E$ et*
  $$A = \operatorname{Mat}_{\mathscr B}(u).$$
  *Alors*
  $$\chi_A = \chi_u.$$
  En effet, $\det(\lambda \operatorname{Id}_E - u) = \det \operatorname{Mat}_{\mathscr B}(\lambda \operatorname{Id}_E - u) = \det(\lambda I_n - A)$.
- ii. *Si $A \in \mathscr M_n(\mathbb K)$, son polynôme caractéristique reste le même, que l'on voit $A$ comme à coefficients dans $\mathbb K$ ou à coefficients dans $\mathbb C$.*

**Théorème 2 (degré et coefficients du polynôme caractéristique)**
Soient $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.
1. On note $n = \dim E$. Alors
   $$\chi_u \text{ est un polynôme unitaire de degré } n$$
   $$\chi_u(X) = X^n - \operatorname{tr}(u)X^{n-1} + \dots + (-1)^n \det(u).$$
2. Alors
   $$\chi_A \text{ est un polynôme unitaire de degré } n$$
   $$\chi_A(X) = X^n - \operatorname{tr}(A)X^{n-1} + \dots + (-1)^n \det(A).$$

**Exemple**
*Le polynôme caractéristique d'une matrice $A$ de $\mathscr M_2(\mathbb K)$ est donc $\chi_A(X) = X^2 - \operatorname{tr}(A)X + \det(A)$.*

**Exemple 3 (polynôme caractéristique d'une transposée)**
Soit $A \in \mathscr M_n(\mathbb K)$. Montrer que
$$\chi_{A^{\mathrm T}} = \chi_A.$$

**Proposition 3 (cas de matrices semblables)**
Soient $A, B \in \mathscr M_n(\mathbb K)$ et $P \in GL_n(\mathbb K)$.
$$\text{Si } B = PAP^{-1} \text{ alors } \chi_B = \chi_A.$$

**Proposition 4 (cas triangulaire)**
1. *matrice triangulaire*
   Soit $A$ une matrice triangulaire de coefficients diagonaux $\lambda_1, \dots, \lambda_n$ :
   $$A = \begin{pmatrix} \lambda_1 & a_{1,2} & \dots & a_{1,n} \\ 0 & \ddots & \ddots & \vdots \\ \vdots & \ddots & \ddots & a_{n-1,n} \\ 0 & \dots & 0 & \lambda_n \end{pmatrix}. \quad \text{Alors } \chi_A(X) = \prod_{k=1}^n (X - \lambda_k).$$
2. *matrice triangulaire par blocs*
   Soit $A$ une matrice triangulaire par blocs, les blocs diagonaux étant carrés :
   $$A = \begin{pmatrix} B & D \\ 0 & C \end{pmatrix}. \quad \text{Alors } \chi_A(X) = \chi_B(X)\chi_C(X).$$

**Proposition 5 (endomorphisme induit)** (p. 5)
Soit $u \in \mathscr L(E)$ et $F$ un sous-espace vectoriel de $E$ stable par $u$. Si $\widetilde u$ est l'endomorphisme induit par $u$ sur $F$ alors
$$\chi_{\widetilde u} \text{ divise } \chi_u.$$

**Exemple 4 (matrice compagnon)**
Soient $a_0, \dots, a_{n-1} \in \mathbb K$. On définit la matrice *compagnon*
$$C = \begin{pmatrix} 0 & \dots & 0 & -a_0 \\ 1 & \ddots & \vdots & -a_1 \\ & \ddots & 0 & \vdots \\ (0) & & 1 & -a_{n-1} \end{pmatrix}.$$
Montrer que le polynôme caractéristique $\chi_C$ de $C$ est
$$\chi_C(X) = X^n + a_{n-1}X^{n-1} + \dots + a_0.$$

**Exemple 5 ($\chi_{AB}$ et $\chi_{BA}$)**
Soient $A, B \in \mathscr M_n(\mathbb K)$
- a. On suppose que $A$ est inversible. Montrer que
  $$\chi_{AB} = \chi_{BA}.$$
- b. Pour $r \in [\![1,n]\!]$, on note $J_r = \begin{pmatrix} I_r & 0_{r,n-r} \\ 0_{n-r,r} & 0_{n-r,n-r} \end{pmatrix}$. Montrer que $\chi_{J_rB} = \chi_{BJ_r}$ pour toute matrice $B$ de $\mathscr M_n(\mathbb K)$. Conclure que
  $$\chi_{AB} = \chi_{BA}.$$

**Théorème 6 (théorème de Cayley-Hamilton)**
1. Soit $u \in \mathscr L(E)$ alors
   $$\chi_u(u) = 0_{\mathscr L(E)}.$$
2. Soit $A \in \mathscr M_n(\mathbb K)$. Alors
   $$\chi_A(A) = 0_n.$$

*Démonstration non exigible.*

**Exemple 6 (utilisation du théorème de Cayley-Hamilton)**
Soit $A \in GL_n(\mathbb K)$. (Questions indépendantes)
- a. Montrer que $A^{-1} \in \mathbb K[A]$.
- b. Montrer que $A$ est triangulaire supérieure si et seulement si $A^k$ est triangulaire supérieure pour tout $k \in [\![2, n+1]\!]$.

---

## 3 Polynôme minimal et polynômes annulateurs (p. 6)

**Définition 3 (idéal annulateur)**
1. Soit $u \in \mathscr L(E)$. L'*idéal annulateur de $u$* est
   $$\left\{ P \in \mathbb K[X] \;\middle|\; P(u) = 0_{\mathscr L(E)} \right\}.$$
   C'est un idéal de $\mathbb K[X]$.
2. Soit $A \in \mathscr M_n(\mathbb K)$. L'*idéal annulateur de $A$* est
   $$\{P \in \mathbb K[X] \mid P(A) = 0_n\}.$$
   C'est un idéal de $\mathbb K[X]$.

**Exemples**
- i. *Si $E$ est de dimension finie, le théorème de Cayley-Hamilton montre que $u$ admet un polynôme annulateur non nul.*
- ii. *En dimension infinie, $u$ n'admet pas toujours un polynôme annulateur non nul. Par exemple, prenons*
  $$E = \mathbb K[X] \quad\text{et}\quad u : A \in E \mapsto XA \in E.$$
  *Observons que*
  $$\forall k \in \mathbb N \quad \forall A \in E, \quad u^k(A) = X^k A.$$
  *Soit $P \in \mathbb K[X]$, $P \neq 0$. Notons $P = \sum_{k=0}^d a_k X^k$. Alors*
  $$\forall A \in \mathbb K[X], \quad P(u)(A) = \sum_{k=0}^d a_k u^k(A) = \sum_{k=0}^d a_k X^k A = PA.$$
  *En particulier $P(u)(1) = P \neq 0$ de sorte que $P(u) \neq 0$.*

**Définition 4 (polynôme minimal)**
1. Soit $u \in \mathscr L(E)$. Si $E$ est de dimension finie alors $u$ admet un polynôme annulateur non nul.
   Le *polynôme minimal de $u$* est l'unique générateur <u>unitaire</u> de l'idéal annulateur de $u$.
   On le note $\mu_u$ ou $\pi_u$. Ainsi
   $$\boxed{\left\{ P \in \mathbb K[X] \;\middle|\; P(u) = 0_{\mathscr L(E)} \right\} = \mu_u \mathbb K[X]}$$
   $$\boxed{\forall P \in \mathbb K[X], \quad P(u) = 0_{\mathscr L(E)} \iff \mu_u \mid P}.$$
2. Soit $A \in \mathscr M_n(\mathbb K)$. Alors $A$ admet un polynôme annulateur non nul.
   Le *polynôme minimal de $A$* est l'unique générateur <u>unitaire</u> de l'idéal annulateur de $A$.
   On le note $\mu_A$ ou $\pi_A$. Ainsi
   $$\boxed{\{P \in \mathbb K[X] \mid P(A) = 0_n\} = \mu_A \mathbb K[X]}$$
   $$\boxed{\forall P \in \mathbb K[X], \quad P(A) = 0_n \iff \mu_A \mid P}.$$

**Remarques**
- i. $\boxed{\textit{Le polynôme minimal est l'unique polynôme \underline{annulateur} \underline{unitaire} de \underline{degre minimal}}}$.
- ii. *Le polynôme minimal divise le polynôme caractéristique (d'après le théorème de Cayley-Hamilton). En conséquence,*
  $$\deg \mu_u \leqslant n \quad\text{et}\quad \deg \mu_A \leqslant n.$$
  *Il y a égalité si et seulement si $\mu_u = \chi_u$ (resp. $\mu_A = \chi_A$).* (p. 7)
- iii. *Soit $\mathscr B$ une base de $E$ et*
  $$A = \operatorname{Mat}_{\mathscr B}(u).$$
  *Alors*
  $$\mu_A = \mu_u.$$
  En effet, $P(A) = \operatorname{Mat}_{\mathscr B}(P(u))$ donc $P(A) = 0_n \iff P(u) = 0_{\mathscr L(E)}$.

**Exemples**
- i. *Un polynôme minimal est de degré $\geqslant 1$ (sauf si $E = \{0\}$).*
  En effet, si $\deg \mu_u = 0$ alors $\mu_u = 1$ puis $\mu_u(u) = \operatorname{Id}_E = 0$, ce qui nécessite $E = \{0\}$.
- ii. *Le seul endomorphisme de polynôme minimal égal à $X$ est $0_{\mathscr L(E)}$.*
- iii. *Le seul endomorphisme de polynôme minimal égal à $X - \lambda$ est $\lambda \operatorname{Id}_E$.*
- iv. *Montrons que les endomorphismes de polynôme minimal égal à $X^2 - X$ sont les projections différentes de $0$ et de $\operatorname{Id}_E$.*
  - *Si le polynôme minimal de $p$ est égal à $X^2 - X$ alors $p^2 - p = 0$, $p$ est donc une projection. Les polynômes $X$ et $X - 1$ ne sont pas annulateurs de $p$ (ils ne sont pas divisibles par $\mu_p$), donc $p \neq 0$ et $p - \operatorname{Id}_E \neq 0$.*
  - *Réciproquement, si $p$ est une projection telle que $p \neq 0$ et $p \neq \operatorname{Id}_E$ alors $p$ annule $X^2 - X$ car $p^2 = p$. Donc $\mu_p$ est un diviseur unitaire non constant de $X^2 - X = X(X-1)$. Cela impose $\mu_p = X^2 - X$ ou $\mu_p = X$ ou $\mu_p = X - 1$. Les cas $\mu_p = X$ et $\mu_p = X - 1$ conduisent à $p = 0$ ou $p = \operatorname{Id}_E$ ; ils sont à exclure.*

**Exemple 7 (polynôme minimal d'une matrice compagnon)**
Soient $a_0, \dots, a_{n-1} \in \mathbb K$ et
$$C = \begin{pmatrix} 0 & & & -a_0 \\ 1 & \ddots & & -a_1 \\ & \ddots & 0 & \vdots \\ (0) & & 1 & -a_{n-1} \end{pmatrix}.$$
- a. Soit $c$ l'endomorphisme de $\mathbb K^n$ canoniquement associé à $C$. On note $\mathscr B = (e_1, \dots, e_n)$ la base canonique de $\mathbb K^n$. Exprimer les vecteurs $e_k$ en fonction de $e_1$ et de $c$.
- b. En déduire que
  $$\mu_C = X^n + a_{n-1}X^{n-1} + \dots + a_0.$$

**Exemple 8 (éléments inversibles de l'algèbre $\mathbb K[u]$)**
Soit $u$ un endomorphisme de l'espace vectoriel $E$ de dimension finie. Soit $P \in \mathbb K[X]$. Montrer que
$$\left(\exists v \in \mathbb K[u],\ P(u) \circ v = v \circ P(u) = \operatorname{Id}_E\right) \iff P \wedge \mu_u = 1.$$

**Proposition 7 (base de $\mathbb K[u]$)**
Soit $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.
1. Si le polynôme minimal de $u$ est de degré $d$ alors
   $$\left(\operatorname{Id}_E, u, u^2, \dots, u^{d-1}\right) \text{ est une base de } \mathbb K[u] \quad ; \quad \dim \mathbb K[u] = d.$$
2. Si le polynôme minimal de $A$ est de degré $d$ alors
   $$\left(I_n, A, A^2, \dots, A^{d-1}\right) \text{ est une base de } \mathbb K[A] \quad ; \quad \dim \mathbb K[A] = d.$$

**Méthode 8 (calcul de $P(u)$, notamment des puissances de $u$)** (p. 8)
- Pour calculer $P(u)$, on trouve <u>le reste</u> de la division euclidienne de $P(X)$ par $\mu_u(X)$ :
  $$P(X) = Q(X)\mu_u(X) + R(X) \qquad \deg R < \deg \mu_u.$$
  Comme $\mu_u(u) = 0$,
  $$P(u) = R(u).$$
  *On ne calcule pas le quotient. On cherche les coefficients de $R$ en s'aidant des racines de $\mu_u$.*
- Le calcul de $u^n$ relève de la méthode générale en prenant $P(X) = X^n$.

**Exemple 9 (calcul de puissances)**
Soit $A \in \mathscr M_n(\mathbb K)$ telle que
$$A^2 - 4A + 4I_n = 0.$$
Calculer les puissances de $A$.

---

## 4 Lemme de décomposition des noyaux (p. 8)

**Théorème 9 (lemme (de décomposition) des noyaux)**
Soient $A_1, \dots, A_r$ des polynômes deux à deux premiers entre eux. Soit $u \in \mathscr L(E)$. Alors
$$\operatorname{Ker}((A_1 \dots A_r)(u)) = \operatorname{Ker} A_1(u) \oplus \dots \oplus \operatorname{Ker} A_r(u).$$

**Remarque**
*Il s'agit de l'un des rares théorèmes valables en dimension infinie.*

**Exemple**
*Retrouvons les résultats sur les suites récurrentes linéaires d'ordre $2$ dans le cas d'une équation caractéristique admettant deux racines distinctes. Soient $b, c \in \mathbb K$. Notons $E = \mathbb K^{\mathbb N}$ et*
$$F = \{(u_n)_{n \in \mathbb N} \in E \mid \forall n \in \mathbb N,\ u_{n+2} + bu_{n+1} + cu_n = 0\}.$$
*Déterminons $F$. Soit $T$ l'application définie par*
$$T : \begin{array}{ccc} E & \longrightarrow & E \\ (u_n)_n & \longmapsto & (u_{n+1})_n \end{array}.$$
*On vérifie facilement que $T$ est un endomorphisme de $E$ et que $T^2((u_n)_n) = (u_{n+2})_n$. Il en découle que*
$$F = \operatorname{Ker} P(T) \quad \text{où} \quad P(X) = X^2 + bX + c.$$
*On suppose que le polynôme $P$ admet deux racines distinctes $r_1$ et $r_2$ dans $\mathbb K$ :*
$$P(X) = (X - r_1)(X - r_2), \quad r_1 \neq r_2.$$
*Les polynômes $X - r_1$ et $X - r_2$ sont premiers entre eux car $r_1 \neq r_2$. D'après le lemme des noyaux,*
$$F = \operatorname{Ker}(T - r_1 \operatorname{Id}_E) \oplus \operatorname{Ker}(T - r_2 \operatorname{Id}_E).$$
*L'étude des noyaux fait apparaître des suites géométriques :*
$$\operatorname{Ker}(T - r \operatorname{Id}_E) = \{(u_n)_n \in E \mid \forall n \in \mathbb N,\ u_{n+1} - ru_n = 0\} = \left\{ \left(\lambda r^n\right)_n \;\middle|\; \lambda \in \mathbb K \right\}.$$
*On conclut :* (p. 9)
$$F = \left\{ \left(\lambda r_1^n\right)_n \;\middle|\; \lambda \in \mathbb K \right\} \oplus \left\{ \left(\mu r_2^n\right)_n \;\middle|\; \mu \in \mathbb K \right\} = \left\{ \left(\lambda r_1^n + \mu r_2^n\right)_n \;\middle|\; \lambda, \mu \in \mathbb K \right\}.$$
*Le caractère direct de la somme montre l'unicité des constantes $\lambda$ et $\mu$ définissant un élément de $F$.*
*Remarque : le lemme des noyaux ne permet pas de traiter le cas d'une racine double. En revanche, la preuve se généralise telle quelle aux récurrences linéaires d'ordre $p$ dont l'équation caractéristique admet $p$ racines distinctes.*

**Exemple 10 (une décomposition)**
Soient $E = \mathscr F(\mathbb C, \mathbb C)$ et $n \in \mathbb N^\star$. On note $\omega = \exp\left(\dfrac{2i\pi}{n}\right)$ et pour $k \in [\![0, n-1]\!]$
$$F_k = \left\{ f \in E \;\middle|\; \forall z \in \mathbb C,\ f(z+1) = \omega^k f(z) \right\}.$$
Démontrer que les sous-espaces vectoriels $F_0, \dots, F_{n-1}$ sont en somme directe et déterminer leur somme.

---

## 5 Exercices (p. 9–12)

### Polynômes d'endomorphisme

**Énoncé 1 [♦♦◇]** *pgcd*
Soient $E$ un $\mathbb K$-espace vectoriel, $u \in \mathscr L(E)$ et $A, B \in \mathbb K[X]$. Montrer que
$$\operatorname{Ker}((A \wedge B)(u)) = \operatorname{Ker} A(u) \cap \operatorname{Ker} B(u) \quad\text{et}\quad \operatorname{Im}((A \wedge B)(u)) = \operatorname{Im} A(u) + \operatorname{Im} B(u).$$

**Énoncé 2 [♦♦♦]** *ppcm*
Soient $E$ un $\mathbb K$-espace vectoriel, $u \in \mathscr L(E)$ et $A, B \in \mathbb K[X]$. Montrer que
$$\operatorname{Ker}((A \vee B)(u)) = \operatorname{Ker} A(u) + \operatorname{Ker} B(u).$$
Que peut-on dire de $\operatorname{Im}((A \vee B)(u))$ ?

**Énoncé 3 [♦♦◇]** *noyau et image supplémentaires*
Soient $E$ un $\mathbb K$-espace vectoriel de dimension finie et $u \in \mathscr L(E)$. Montrer que
$$\operatorname{Ker}(u) \oplus \operatorname{Im}(u) = E \iff \left(\exists P \in \mathbb K[X],\ u = u^2 \circ P(u)\right).$$

**Énoncé 4 [♦♦◇]** *noyau et image supplémentaires*
Soient $E$ un espace vectoriel, $f \in \mathscr L(E)$ et $P \in \mathbb K[X]$ tel que $P(f) = 0$, $P(0) = 0$ et $P'(0) \neq 0$. Montrer que
$$\operatorname{Ker} f \oplus \operatorname{Im} f = E.$$

### Polynôme caractéristique

**Énoncé 5 [♦◇◇]** *polynôme caractéristique de l'inverse*
Soit $A \in GL_n(\mathbb C)$. Exprimer $\chi_{A^{-1}}$ en fonction de $\chi_A$.

**Énoncé 6 [♦◇◇]** *calcul d'un polynôme caractéristique*
Soient $A$ et $B$ deux matrices de $\mathscr M_n(\mathbb C)$. On pose
$$C = \begin{pmatrix} A & B \\ B & A \end{pmatrix}.$$
Déterminer le polynôme caractéristique de $C$ en fonction de ceux de $A + B$ et $A - B$.

**Énoncé 7 [♦◇◇]** *calcul d'un polynôme caractéristique*
Soit $A \in \mathscr M_n(\mathbb C)$ et
$$M = \begin{pmatrix} I_n & I_n \\ A & A \end{pmatrix} \in \mathscr M_{2n}(\mathbb C).$$
Calculer le polynôme caractéristique de $M$ en fonction de celui de $A$.

**Énoncé 8 [♦◇◇]** *matrice de rang 1* (p. 10)
Soit $A$ une matrice carrée de rang $1$. Montrer que
$$\chi_A(X) = X^{n-1}(X - \operatorname{tr}(A)).$$

**Énoncé 9 [♦♦◇]** *$BA = 0$*
Soient $A, B \in \mathscr M_n(\mathbb C)$ telles que $BA = 0$. Exprimer $\chi_{A+B}$ en fonction de $\chi_A$ et $\chi_B$.

**Énoncé 10 [♦♦◇]** *calcul d'un polynôme caractéristique*
Soit $A \in \mathscr M_n(\mathbb R)$ telle que $a_{i,j} = 1$ si $|i - j| = 1$, $0$ sinon.
- a. Pour $x \in ]0, \pi[$, calculer $\chi_A(2\cos x)$.
- b. En déduire $\chi_A$, ses racines et leurs multiplicités.

**Énoncé 11 [♦♦◇]** *pgcd de polynômes caractéristiques*
Soient $A, B, M \in \mathscr M_n(\mathbb C)$ telles que
$$AM = MB.$$
Soit $r = \operatorname{rg}(M)$. Montrer que
$$\deg(\chi_A \wedge \chi_B) \geqslant r.$$

**Énoncé 12 [♦♦◇]** *degré du polynôme minimal et rang*
Soient $E$ un espace vectoriel de dimension finie, $u \in \mathscr L(E)$ et $r = \operatorname{rg}(u)$. Démontrer que $\deg(\mu_u) \leqslant r + 1$.
*Déterminer un polynôme annulateur de degré $r + 1$ en considérant la matrice de $u$ dans une base de $E$ adaptée à $\operatorname{Ker} u$.*

**Énoncé 13 [♦♦♦]** *une preuve du théorème de Cayley-Hamilton*
Soit $M \in \mathscr M_n(\mathbb K)$. On note
$$\chi_M(X) = \sum_{k=0}^n a_k X^k.$$
- a. Montrer qu'il existe des matrices $M_0, \dots, M_{n-1} \in \mathscr M_n(\mathbb K)$ telles que
  $$\forall \lambda \in \mathbb K, \quad \operatorname{Com}(\lambda I_n - M)^{\mathrm T} = \sum_{k=0}^{n-1} \lambda^k M_k.$$
- b. On pose $M_{-1} = M_n = 0_n$. Montrer que
  $$\forall k \in [\![0,n]\!], \quad M_{k-1} - MM_k = a_k I_n.$$
- c. Conclure que $\chi_M(M) = 0$.

### Polynôme minimal

**Énoncé 14 [◇◇◇]** *calculs*
Sot $A = \begin{pmatrix} 8 & -3 & -6 \\ -2 & 3 & 2 \\ 6 & -3 & -4 \end{pmatrix}$. Polynôme annulateur, polynôme minimal, inverse et puissances de $A$ ?

**Énoncé 15 [♦◇◇]** *calcul d'un polynôme minimal*
Soit $E$ un espace vectoriel de dimension finie et $\omega \in \mathscr L(E)$. On définit
$$\varphi : \begin{array}{ccc} \mathscr L(E) & \longrightarrow & \mathscr L(E) \\ u & \longmapsto & \omega \circ u \end{array}.$$
- a. Montrer que pour tout $P \in \mathbb K[X]$ et tout $u \in \mathscr L(E)$, $P(\varphi)(u) = P(\omega) \circ u$.
- b. En déduire le polynôme minimal de l'endomorphisme $\varphi$.

**Énoncé 16 [♦◇◇]** *calcul d'un polynôme minimal*
Soit $E$ un espace vectoriel de dimension finie $n \geqslant 2$. Déterminer le polynôme minimal de
$$\Phi : \begin{array}{ccc} \mathscr L(E) & \longrightarrow & \mathscr L(E) \\ f & \longmapsto & f + \operatorname{tr}(f)\operatorname{Id}_E \end{array}.$$
*Commencer par trouver une relation polynomiale de degré $2$.*

**Énoncé 17 [♦◇◇]** *polynôme minimal d'une matrice de rang 1* (p. 11)
Soit $n \geqslant 2$. Quel est le polynôme minimal d'un matrice $A \in \mathscr M_n(\mathbb K)$ de rang $1$ ? *Commencer par montrer que $A^2 = \operatorname{tr}(A)A$.*

**Énoncé 18 [♦◇◇]** *polynôme minimal et sous-espaces stables*
Soient $E$ un espace vectoriel de dimension finie, $u \in \mathscr L(E)$, $F$ et $G$ deux sous-espaces vectoriels de $E$ stables par $u$ tels que
$$E = F + G.$$
On note $u_F$ et $u_G$ les endomorphismes de $F$ et $G$ induits par $u$, $\mu_F$ et $\mu_G$ leurs polynômes minimaux.
- a. Montrer que $\mu_F \mid \mu_u$.
- b. Exprimer $\mu_u$ en fonction de $\mu_F$ et $\mu_G$

**Énoncé 19 [♦♦◇]** *$u \circ v - v \circ u = \operatorname{Id}_E$*
Soient $E$ un $\mathbb K$-espace vectoriel distinct de $\{0_E\}$ et $(u,v) \in \mathscr L(E)^2$ tels que
$$u \circ v - v \circ u = \operatorname{Id}_E.$$
- a. Montrer que pour tout $P \in \mathbb K[X]$,
  $$u \circ P(v) - P(v) \circ u = P'(v).$$
  *Commencer par $P(X) = X^k$.*
- b. En déduire que $v$ n'admet pas de polynôme annulateur non nul et que $E$ n'est pas de dimension finie.
- c. Retrouver que $E$ n'est pas de dimension finie par un argument plus simple.

**Énoncé 20 [♦♦♦]** *polynôme craactéristique irréductible*
On suppose que $E$ est un $\mathbb K$-espace vectoriel de dimension finie $n \geqslant 1$. Soit $u \in \mathscr L(E)$. Démontrer l'équivalence entre les assertions suivantes.
- i) $\chi_u$ est irréductible sur $\mathbb K$ ;
- ii) les seuls sous-espaces stables par $u$ sont $\{0\}$ et $E$.

*Pour l'implication réciproque, on pourra montrer que $\mu_u$ est irréductible puis que $\deg \mu_u = n$.*

**Énoncé 21 [♦♦♦]** *endomorphismes cycliques*
Soient $E$ un $\mathbb K$-espace vectoriel de dimension finie et $u \in \mathscr L(E)$. Pour $x \in E$, on note
$$C_x = \{A(u)(x) \mid A \in \mathbb K[X]\}.$$
On dit que $u$ est *cyclique* s'il existe $x \in E$ tel que $E = C_x$.
- a. Montrer que $C_x$ est un sous-espace vectoriel de $E$ stable par $u$.
- b. On suppose que $u$ est cyclique et on se donne $x \in E$ tel que $E = C_x$.
  Soit $F$ un sous-espace vectoriel de $E$ stable par $u$. On note
  $$I = \{A \in \mathbb K[X] \mid A(u)(x) \in F\}.$$
  Montrer que $I$ est un idéal de $\mathbb K[X]$, puis qu'il existe un polynôme unitaire $D$ tel que
  $$F = C_{D(u)(x)} \quad\text{et}\quad D \mid \mu_u.$$
  En déduire que $E$ n'admet qu'un nombre fini de sous-espaces vectoriels stables par $u$.
- c. On suppose que $E$ n'admet qu'un nombre fini de sous-espaces vectoriels stables par $u$. Montrer que $u$ est cyclique.
  *On pourra admettre que si $\mathbb K$ est un corps infini, la réunion d'un nombre fini de sous-espaces vectoriels stricts de $E$ n'est jamais égale à $E$.*

### Lemme des noyaux

**Énoncé 22 [♦◇◇]** *passer aux images*
Soient $E$ un espace vectoriel de dimension finie, $u \in \mathscr L(E)$, $P$ et $Q$ deux polynômes premiers entre eux tels que $(PQ)(u) = 0$. Montrer que
$$\operatorname{Im} P(u) = \operatorname{Ker} Q(u).$$

**Énoncé 23 [♦◇◇]** *symétries*
Soit $f$ un endomorphisme injectif de $E$ tel que $f^4 = f^2$. Montrer que $f$ est une symétrie vectorielle.

**Énoncé 24 [♦♦◇]** *projecteurs associés* (p. 12)
Soient $E$ un espace vectoriel, $u \in \mathscr L(E)$, $P$ un polynôme annulateur de $u$.
- a. Soient $A$ et $B$ deux polynômes premiers entre eux tels que $P = AB$. Montrer que
  $$E = \operatorname{Ker} A(u) \bigoplus \operatorname{Ker} B(u).$$
  et que les projections associées à cette décomposition sont des polynômes en $u$.
- b. Soient $A_1, \dots, A_r$ des polynômes premiers entre eux deux à deux tels que $P = A_1 \dots A_r$. Montrer que
  $$E = \bigoplus_{k=1}^r \operatorname{Ker} A_k(u)$$
  et que les projections associées à cette décomposition sont des polynômes en $u$.

---

## Version « en pyjama » : démonstrations tapées par M. Bruiltet

Source : `06_polendo_en_pyjama.pdf`. Cette version reprend les §3 et §4 du poly (les §1 et §2 y sont vides) avec ses preuves en rouge ; les énoncés sont identiques à ceux ci-dessus, mais renumérotés. Correspondance : pyjama Déf. 1 = Déf. 3 ; pyjama Déf. 2 = Déf. 4 ; pyjama Ex. 1 = Ex. 7 ; pyjama Ex. 2 = Ex. 8 ; pyjama Prop. 1 = Prop. 7 ; pyjama Méthode 2 = Méthode 8 ; pyjama Ex. 3 = Ex. 9 ; pyjama Thm 3 = Thm 9 ; pyjama Ex. 4 = Ex. 10. Les exercices (Énoncés 1 à 24) sont les mêmes, sans corrigé. Pages « (py. N) ».

**Justification de la Définition 3 (idéal annulateur)** (py. 1)
1. Vérifions que $I := \left\{ P \in \mathbb K[X] \;\middle|\; P(u) = 0_{\mathscr L(E)} \right\}$ est un idéal de $\mathbb K[X]$.
   - ⋄ Le polynôme nul est bien sûr dans $I$.
   - ⋄ Soient $P, Q \in I$ et $A, B \in \mathbb K[X]$. On sait que $P(u) = 0$ et $Q(u) = 0$. Alors $(AP + BQ)(u) = A(u) \circ P(u) + B(u) \circ Q(u) = 0$, c'est-à-dire $AP + BQ \in \mathscr I$.
2. Analogue. ⊠

**Justification de la Définition 4 (polynôme minimal)** (py. 2)
1. Notons $I := \left\{ P \in \mathbb K[X] \;\middle|\; P(u) = 0_{\mathscr L(E)} \right\}$ l'idéal annulateur de $u$. On sait qu'il existe un polynôme $A$ tel que $I = A\mathbb K[X]$. Comme $I \neq \{0\}$, $A \neq 0$. Si $c$ désigne le coefficient dominant de $A$, le polynôme $\mu_u := \frac1c A$ est unitaire et vérifie $I = \mu_u \mathbb K[X]$. Démontrons l'unicité de $\mu$. On se donne un autre polynôme $B$ unitaire tel que $I = B\mathbb K[X]$. De
   $$\mu_u \mathbb K[X] \subset B\mathbb K[X] \quad\text{et}\quad B\mathbb K[X] \subset \mu_u \mathbb K[X]$$
   on déduit
   $$B \mid \mu_u \quad\text{et}\quad \mu_u \mid B.$$
   Les polynômes $B$ et $\mu_u$ sont associés et tous deux unitaires. Ils sont égaux.
2. Analogue. ⊠

**Corrigé de l'Exemple 7 (polynôme minimal d'une matrice compagnon)** (py. 3)
- a. Par lecture de la matrice :
  $$c(e_1) = e_2, \quad c(e_2) = e_3, \quad \dots, \quad c(e_{n-1}) = e_n, \quad c(e_n) = -a_0 e_1 - \dots - a_{n-1} e_n.$$
  Donc $e_j = c^{j-1}(e_1)$ pour tout $j \in [\![1,n]\!]$.
- b. • Soit $P := \displaystyle\sum_{j=0}^{n-1} b_j X^j \in \mathbb K[X]$ tel que $P(u) = 0$. En évaluant en $e_1$ : $\displaystyle\sum_{j=0}^{n-1} b_j e_{j+1} = 0$. Par liberté de la famille $(e_1, \dots, e_n)$ on obtient $b_0 = \dots = b_{n-1} = 0$ et donc $P = 0$. On en déduit que
  $$\deg \mu_u \geqslant n.$$
  (Car le polynôme minimal est non nul et annulateur.)
  • Par ailleurs
  $$c(e_n) = -a_0 e_1 - \dots - a_{n-1} e_n$$
  se récrit
  $$c^n(e_1) + a_{n-1}c^{n-1}(e_1) + \dots + a_0 c^0(e_1) = 0.$$
  On définit le polynôme
  $$P(X) := X^n + a_{n-1}X^{n-1} + \dots + a_0,$$
  de sorte que
  $$P(c)(e_1) = 0.$$
  Mézalors, pour tout $j \in [\![1,n]\!]$, la commutativité de l'algèbre $\mathbb K[u]$ donne
  $$P(c)(e_j) = P(c) \circ c^{j-1}(e_1) = c^{j-1} \circ P(c)(e_1) = c^{j-1}(0) = 0.$$
  Une application linéaire est nulle dès lors qu'elle s'annule sur une base, si bien que
  $$P(c) = 0.$$
  Par conséquent
  $$\mu_c \mid P.$$
  *Remarque. En connaissant le polynôme caractéristique d'une matrcie compagnon on trouve rapidement ce résultat. En effet, le théorème de Cayley-Hamilton donne $\chi_c(c) = 0$, donc $\mu_c \mid \chi_c$. Comme $\chi_c = P$…*
  • Soit $Q \in \mathbb K[X]$ tel que $P = Q\mu_c$. Comme $\deg P = n$ et $\deg \mu_c \geqslant n$, le polynôme $Q$ est constant. Les polynômes $P$ et $\mu_c$ étant unitaires, il reste
  $$\mu_c = P = X^n + a_{n-1}X^{n-1} + \dots + a_0.$$
  *Remarque. Si on ne le connaît pas, cela permet de trouver le polynôme caractéristique de $C$. En effet, le théorème de Cayley-Hamilton donne $\chi_c(c) = 0$, donc $\mu_c \mid \chi_c$. Comme $\chi_c$ et $P$ sont tous les deux de degré $n$ et unitaires, cela impose $\chi_c = \mu_c$.*

**Corrigé de l'Exemple 8 (éléments inversibles de l'algèbre $\mathbb K[u]$)** (py. 4)
Par définition de $\mathbb K[u]$,
$$\left(\exists v \in \mathbb K[u],\ P(u) \circ v = v \circ P(u) = \operatorname{Id}_E\right) \iff \left(\exists U \in \mathbb K[X],\ P(u) \circ U(u) = U(u) \circ P(u) = \operatorname{Id}_E\right).$$
Par commutativité de l'algèbre $\mathbb K[u]$,
$$\begin{aligned}
\left(\exists v \in \mathbb K[u],\ P(u) \circ v = v \circ P(u) = \operatorname{Id}_E\right) &\iff \left(\exists U \in \mathbb K[X],\ P(u) \circ U(u) = \operatorname{Id}_E\right) \\
&\iff \left(\exists U \in \mathbb K[X],\ PU - 1 \text{ est annulateur de } u\right) \\
&\iff \left(\exists U \in \mathbb K[X],\ \mu_u \mid PU - 1\right) \\
&\iff \left(\exists U, V \in \mathbb K[X],\ PU - 1 = \mu_u V\right) \\
&\iff \left(\exists U, V \in \mathbb K[X],\ PU - \mu_u V = 1\right).
\end{aligned}$$
Le théorème de Bézout conclut :
$$\left(\exists v \in \mathbb K[u],\ P(u) \circ v = v \circ P(u) = \operatorname{Id}_E\right) \iff P \wedge \mu_u = 1.$$

**Démonstration de la Proposition 7 (base de $\mathbb K[u]$)**
1. • On montre que $\mathscr B := \left(\operatorname{Id}_E, u, u^2, \dots, u^{d-1}\right)$ est une famille libre.
   Soit $(a_0, \dots, a_{d-1}) \in \mathbb K^d$ tel que
   $$a_0 + a_1 u + \dots + a_{d-1}u^{d-1} = 0_{\mathscr L(E)}.$$
   On définit le polynôme
   $$P := \sum_{k=0}^{d-1} a_k X^k,$$
   si bien que $P(u) = 0$. On a donc
   $$\mu_u \mid P.$$
   Mais $\deg \mu_u = d$ alors que $\deg P < d$. Cela impose $P = 0_{\mathbb K[X]}$. Les coefficients du polynôme nul étant nuls, $a_0 = \dots = a_{d-1} = 0_{\mathbb K}$.
   • On montre que $\mathscr B := \left(\operatorname{Id}_E, u, u^2, \dots, u^{d-1}\right)$ est une famille génératrice de $\mathbb K[u]$.
   Soit $v \in \mathbb K[u]$. Il existe $P \in \mathbb K[X]$ tel que $v = P(u)$. On considère la division euclidienne de $P$ par $\mu_u$. Il existe deux polynômes $Q$ et $R$ tels que
   $$P = Q\mu_u + R \quad\text{et}\quad \deg R < \deg \mu_u.$$
   Notons $R = \sum_{k=0}^{d-1} a_k X^k$. On obtient, en utilisant $\mu_u(u) = 0$,
   $$v = P(u) = Q(u) \circ \mu_u(u) + \sum_{k=0}^{d-1} a_k u^k = \sum_{k=0}^{d-1} a_k u^k \in \operatorname{Vect} \mathscr B.$$
   • La dimension est le nombre de vecteurs dans une base, donc $\dim \mathbb K[u] = d$. ⊠
2. Analogue. ⊠ (py. 5)

**Corrigé de l'Exemple 9 (calcul de puissances)** (py. 5)
Notons $P := X^2 - 4X + 4$. Alors $P = (X-2)^2$. On sait que $P(A) = 0_n$. Soit $k \in \mathbb N$. Écrivons la division euclidienne de $X^k$ par $P$. Il existe $Q \in \mathbb K[X]$ et $(a,b) \in \mathbb K^2$ tels que
$$(\star) \quad X^k = Q(X)(X-2)^2 + aX + b.$$
Comme $2$ est racine double de $P$, il faudra utiliser la dérivée. On évalue $(\star)$ en $2$ :
$$2^k = 2a + b.$$
On part de $(\star)$ et on dérive :
$$kX^{k-1} = Q'(X)(X-2)^2 + 2Q(X)(X-2) + a.$$
On évalue en $2$ :
$$k2^{k-1} = a.$$
On conclut que
$$a = k2^{k-1} \quad\text{et}\quad b = -(k-1)2^k.$$
On part de $(\star)$ et on évalue en $A$ :
$$A^k = aA + bI_n = k2^{k-1}A - (k-1)2^k I_n.$$

**Démonstration du Théorème 9 (lemme des noyaux)**
1. On commence par le cas $r = 2$. On allège un peu les notations en notant $A$ et $B$ deux polynômes premiers entre eux. Il s'agit de montrer que
   $$\operatorname{Ker}((AB)(u)) = \operatorname{Ker} A(u) \oplus \operatorname{Ker} B(u).$$
   D'après le théorème de Bézout, il existe $U, V \in \mathbb K[X]$ tels que
   $$(\star) \quad 1 = UA + VB.$$
   • Soit $x \in \operatorname{Ker} A(u) \cap \operatorname{Ker} B(u)$. On sait que $A(u)(x) = B(u)(x) = 0_E$. D(après $(\star)$ : (py. 6)
   $$x = \operatorname{Id}_E(x) = U(u) \circ A(u)(x) + V(u) \circ B(u)(x) = 0_E + 0_E = 0_E.$$
   Cela montre le caractère direct de la somme.
   • Soit $x \in \operatorname{Ker} A(u)$. On sait que $A(u)(x) = 0_E$. Alors $(AB)(u)(x) = A(u) \circ B(u)(x) = B(u) \circ A(u)(x) = 0_E$, c'est-à-dire $x \in \operatorname{Ker}(AB)(u)$. Cela montre que $\operatorname{Ker} A(u)$ est un sous-espace vectoriel de $\operatorname{Ker} AB(u)$. Il en va de même pour $\operatorname{Ker} B(u)$. Par somme de sous-espaces vectoriels,
   $$\operatorname{Ker} A(u) \oplus \operatorname{Ker} B(u) \subset \operatorname{Ker}((AB)(u)).$$
   • Inclusion opposée. Soit $x \in \operatorname{Ker}((AB)(u))$. On sait que $(AB)(u)(x) = 0_E$. D'après $(\star)$,
   $$x = U(u) \circ A(u)(x) + V(u) \circ B(u)(x).$$
   On pose $x_B = U(u) \circ A(u)(x)$ et $x_A = V(u) \circ B(u)(x)$. L'algèbre $\mathbb K[u]$ est commutative. On calcule que $A(u)(x_A) = A(u) \circ V(U) \circ B(u) = V(u) \circ (AB)(u)(x) = 0_E$, si bien que $x_A \in \operatorname{Ker} A(u)$. De même $x_B \in \operatorname{Ker} B(u)$. Par conséquent $x = x_A + x_B \in \operatorname{Ker} A(u) \oplus \operatorname{Ker} B(u)$.
2. On montre le cas général par récurrence sur l'entier $r$. L'initialisation pour $r = 1$ est évidente. Soit $r \in \mathbb N^\star$. Supposons la propriété vraie au rang $r$. On se donne $r + 1$ polynômes $A_1, \dots, A_{r+1}$ deux à deux premiers entre eux. Par arithmétique élémentaire, $A_1 \dots A_r$ et $A_{r+1}$ sont premiers entre eux. D'après le cas de deux polynômes :
   $$\operatorname{Ker}(A_1 \dots A_{r+1})(u) = \operatorname{Ker}((A_1 \dots A_r)(u)) \oplus \operatorname{Ker} A_{r+1}(u).$$
   Par hypothèse de récurrence,
   $$\operatorname{Ker}((A_1 \dots A_r)(u)) = \operatorname{Ker} A_1(u) \oplus \dots \oplus \operatorname{Ker} A_r(u).$$
   D'où le résultat. ⊠

**Corrigé de l'Exemple 10 (une décomposition)** (py. 7)
Soit $T$ l'application de $E$ dans $E$ qui envoie la fonction $f \in E$ sur la fonction $T(f) \in E$ définie par
$$T(f) : z \mapsto f(z+1).$$
- On vérifie que $T$ est linéaire (et on apprend la définition de la linéarité par la même occasion).
  Pour tout $f, g \in E$ et $\lambda, \mu \in \mathbb C$,
  $$\forall z \in \mathbb C, \quad T(\lambda f + \mu g)(z) = \lambda f(z+1) + \mu g(z+1) = \lambda T(f)(z) + \mu T(g)(z).$$
  On a donc
  $$T(\lambda f + \mu g) = \lambda T(f) + \mu T(g).$$
- Soit $k \in [\![0, n-1]\!]$. On observe que
  $$F_k = \operatorname{Ker}\left(T - \omega^k \operatorname{Id}_E\right).$$
  A fortiori $F_k$ est un sous-espace vectoriel de $E$.
- On sait que $X^n - 1 = \displaystyle\prod_{k=0}^{n-1}\left(X - \omega^k\right)$. Les polynômes $X - \omega^k$ étant deux à deux premiers entre eux, le lemme des noyaux donne
  $$\operatorname{Ker}(T^n - \operatorname{Id}_E) = \bigoplus_{k=0}^{n-1} \operatorname{Ker}\left(T - \omega^k \operatorname{Id}_{\mathbb K[X]}\right) = \bigoplus_{k=0}^{n-1} F_k.$$
  Or pour tout $z \in \mathbb C$, $T(f)(z) = f(z+1)$, $T^2(f)(z) = T(f)(z+1) = f(z+2)$ et plus généralement $T^n(f)(z) = f(z+n)$ (récurrence banale). Par conséquent,
  $$\operatorname{Ker}\left(T^n - \operatorname{Id}_{\mathbb K[X]}\right) = \left\{ f \in E \;\middle|\; \forall z \in \mathbb C,\ f(z+n) = f(z) \right\}.$$
  On conclut que
  $$\bigoplus_{k=0}^{n-1} F_k = \left\{ f \in E \;\middle|\; \forall z \in \mathbb C,\ f(z+n) = f(z) \right\}.$$

---

## Remarques de recopie

Poly principal :
- p. 2, Remarque 1.3 : « À ne pas surtout pas confondre ».
- p. 3, Remarques i : « un base » (lire « une base »).
- p. 10, Énoncé 14 : « Sot » (lire « Soit ») ; p. 11, Énoncé 17 : « d'un matrice » ; Énoncé 20 : « craactéristique ».

Version en pyjama :
- py. 1, Déf. 3 : l'idéal est noté $I$ puis $\mathscr I$ (« $AP + BQ \in \mathscr I$ »).
- py. 3, Ex. 7.b : la preuve écrit $P(u) = 0$, $\deg \mu_u \geqslant n$ et « l'algèbre $\mathbb K[u]$ » alors que l'endomorphisme s'appelle $c$ (lire $P(c) = 0$, $\deg \mu_c$, $\mathbb K[c]$) ; « matrcie compagnon ».
- py. 6, Thm 9 : « D(après $(\star)$ » ; « $A(u) \circ V(U) \circ B(u)$ » (lire $A(u) \circ V(u) \circ B(u)(x)$).
- py. 7, Ex. 10 : $\operatorname{Id}_{\mathbb K[X]}$ alors que $E = \mathscr F(\mathbb C, \mathbb C)$ (lire $\operatorname{Id}_E$).
