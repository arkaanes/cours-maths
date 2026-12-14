# m05 — Anneaux

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Compléments d'algèbre 3/5 — Compléments sur les anneaux », `05_anneaux.pdf` (Drive, dossier Cours, id `1D3ZlO9ZZWf2-Ab7uDM7VWAyhRlXirdaa`), 10 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Produit fini d'anneaux — 2 Idéal d'un anneau commutatif — 3 Divisibilité dans un anneau intègre (commutatif) — 4 L'anneau $(\mathbb Z/n\mathbb Z, +, \times)$ (4.1 Définition ; 4.2 Addition et multiplication ; 4.3 Éléments inversibles) — 5 Exercices.

---

## 1 Produit fini d'anneaux (p. 1)

Soient $A_1, \dots, A_n$ des anneaux. On définit terme à terme les lois de composition interne suivantes sur $\mathbb A := A_1 \times \dots \times A_n$ :
$$\begin{aligned}
(a_1, \dots, a_n) + (b_1, \dots, b_n) &:= (a_1 + b_1, \dots, a_n + b_n) \\
(a_1, \dots, a_n) \times (b_1, \dots, b_n) &:= (a_1 b_1, \dots, a_n b_n).
\end{aligned}$$
On sait déjà que $(\mathbb A, +)$ est un groupe abélien (groupe produit). On vérifie sans peine que dans $\mathbb A$, la loi $\times$ est associative, distributive par rapport à $+$ et admet $\left(1_{A_1}, \dots, 1_{A_n}\right)$ pour élément neutre.

**Proposition 1 (anneau produit)**
Pour les lois précédentes,
$$(A_1 \times \dots \times A_n, +, \times) \text{ est un anneau, qualifié d'}\textit{anneau produit}.$$
- L'élément neutre de $+$ est $\left(0_{A_1}, \dots, 0_{A_n}\right)$.
- L'élément neutre de $\times$ est $\left(1_{A_1}, \dots, 1_{A_n}\right)$.
- L'opposé de $(a_1, \dots, a_n)$ est $(-a_1, \dots, -a_n)$.
- L'élément $(a_1, \dots, a_n)$ est inversible si et seulement si chaque $a_i$ est inversible dans $A_i$.
  Dans ce cas, $(a_1, \dots, a_n)^{-1} = \left(a_1^{-1}, \dots, a_n^{-1}\right)$.

*Démonstration.* Simples vérifications. ⊠

**Remarque**
*Notons $A^\times$ le groupe des inversibles d'un anneau $A$. On dispose donc du groupe produit*
$$(A_1 \times \dots \times A_n)^\times = A_1^\times \times \dots \times A_n^\times.$$

**Exemple**
*Soient $A_1$ et $A_2$ deux anneaux non nuls. Alors $\left(1_{A_1}, 0_{A_2}\right) \times \left(0_{A_1}, 1_{A_2}\right) = \left(0_{A_1}, 0_{A_2}\right)$. L'anneau $A_1 \times A_2$ n'est donc pas intègre. En particulier, un produit de corps n'est jamais un corps.*

---

## 2 Idéal d'un anneau commutatif (p. 1)

On se donne une fois pour toutes un anneau commutatif $\mathbb A$.

**Définition 1 (idéal)**
Un *idéal* de $\mathbb A$ est une partie $I$ de $\mathbb A$ telle que
- i) $0_A \in I$ ;
- ii) $\forall a, b \in \mathbb A\ \forall x, y \in I,\ ax + by \in I$.

**Remarque** (p. 2)
*En particulier, $I$ est un sous-groupe de $(\mathbb A, +)$ (prendre $a = 1_A$ et $b = -1_A$).*
*En particulier, $I$ est absorbant : $\forall a \in \mathbb A\ \forall x \in I,\ ax \in I$.*

**Définition 2 (idéal engendré par un élément)**
Soit $a$ un élément de $\mathbb A$. L'*idéal engendré par $a$* est
$$a\mathbb A := \{ax \mid x \in \mathbb A\}.$$
C'est un idéal de $\mathbb A$.

**Exemple**
*Évidemment, $\{0_{\mathbb A}\} = 0_{\mathbb A}\mathbb A$ et $\mathbb A = 1_{\mathbb A}\mathbb A$ sont des idéaux de $\mathbb A$.*

**Théorème 2 (idéaux de $\mathbb Z$ et de $\mathbb K[X]$)**
1. Les idéaux de l'anneau $\mathbb Z$ sont exactement les $a\mathbb Z$, $a \in \mathbb N$.
2. Les idéaux de $\mathbb K[X]$ sont exactement les $A\mathbb K[X]$, $A \in \mathbb K[X]$.

**Exemple 1 (caractérisation classique des idéaux égaux à $\mathbb A$)**
Soit $I$ un idéal de $\mathbb A$. Montrer l'équivalence entre :
- i) $I = \mathbb A$ ;
- ii) $I$ contient un élément inversible ;
- iii) $1_{\mathbb A} \in I$.

**Exemple 2 (vérifier qu'une partie est un idéal)**
- a. *noyau d'un morphisme d'anneaux*
  Soient $\mathbb A$ un anneau commutatif, $\mathbb B$ un anneau et $f : \mathbb A \to \mathbb B$ un morphisme d'anneaux. Montrer que $\operatorname{Ker} f$ est un idéal de $\mathbb A$.
  *On notera, si $\mathbb B \neq \{0_B\}$, que $\operatorname{Ker} f$ n'est jamais un sous-anneau de $\mathbb A$ car $f(1_{\mathbb A}) = 1_{\mathbb B} \neq 0_B$. En revanche, $\operatorname{Ker} f$ est toujours un idéal de $\mathbb A$.*
- b. *idéal des nilpotents dans un anneau commutatif*
  Soit $\mathbb A$ un anneau commutatif. Un élément $x$ de $\mathbb A$ est dit *nilpotent* s'il existe $n \in \mathbb N^\star$ tel que $x^n = 0$.
  Montrer que l'ensemble $\mathscr N$ des éléments nilpotents de $\mathbb A$ est un idéal de $\mathbb A$.

**Exemple 3 (opérations sur les idéaux)**
Soient $I$ et $J$ deux idéaux de $\mathbb A$. On définit
$$\begin{aligned}
I + J &:= \left\{ x + y \;\middle|\; x \in I \text{ et } y \in J \right\} \\
IJ &:= \left\{ x \in \mathbb A \;\middle|\; \exists n \in \mathbb N\ \exists y_1, \dots, y_n \in I\ \exists z_1, \dots, z_n \in J,\ x = y_1 z_1 + \dots + y_n z_n \right\}.
\end{aligned}$$
Montrer que $I \cap J$, $I + J$ et $IJ$ sont des idéaux de $\mathbb A$ tels que $IJ \subset I \cap J \subset I \subset I + J$.

**Exemple 4 (idéaux d'un corps)** (p. 3)
Montrer que $\mathbb A$ est un corps si et seulement si $\mathbb A \neq \{0\}$ et ses seuls idéaux sont $\{0\}$ et $\mathbb A$.

**Exemple 5 (idéaux premiers et maximaux)**
Soit $I$ un idéal de $\mathbb A$. On dit que $I$ est un *idéal premier* de $\mathbb A$ si $I \neq \mathbb A$ et
$$\forall a, b \in \mathbb A,\ ab \in I \Longrightarrow a \in I \text{ ou } b \in I.$$
On dit que $I$ est un *idéal maximal* de $\mathbb A$ si $I \neq \mathbb A$ et pour tout idéal $J$ de $\mathbb A$ :
$$I \subset J \Longrightarrow J = I \text{ ou } J = \mathbb A.$$
- a. Montrer que $\mathbb A$ est intègre si et seulement si $\{0\}$ est un idéal premier de $\mathbb A$.
- b. Montrer qu'un idéal maximal est forcément premier.
- c. Quels sont les idéaux premiers non nuls de $\mathbb Z$ ? de $\mathbb K[X]$ ? Montrer qu'ils sont maximaux.

---

## 3 Divisibilité dans un anneau intègre (commutatif) (p. 3)

**Définition 3 (divisibilité dans un anneau intègre (commutatif))**
Soit $\mathbb A$ un anneau intègre (commutatif). Soient $a$ et $b$ deux éléments de $\mathbb A$. On dit que $b$ *divise* $a$ si
$$\exists c \in \mathbb A, \quad a = bc.$$
Dans ce cas, on note $b \mid a$.

**Proposition 3 (propriétés de la relation $\mid$)**
1. La relation $\mid$ est réflexive et transitive.
2. Soient $a, b, c, u, v \in \mathbb A$. Alors
   $$\begin{cases} c \mid a \\ c \mid b \end{cases} \Longrightarrow c \mid au + bv.$$
3. Soient $a, b, c \in \mathbb A$ tels que $c \neq 0$. Alors
   $$ac \mid bc \iff a \mid b.$$

*Démonstration.*
1. - Pour tout $a \in \mathbb A$, $a = a \times 1_A$ donc $a \mid a$.
   - Soient $a, b, c \in \mathbb A$ tels que $a \mid b$ et $b \mid c$. Il existe $k, \ell \in \mathbb A$ tels que $b = ak$ et $c = b\ell$. Alors $c = a(k\ell)$ donc $a \mid c$.
2. Soient $k, \ell \in \mathbb A$ tels que $a = ck$ et $b = c\ell$. Alors $au + bv = c(ku + \ell v)$, donc $c \mid au + bv$.
3. On pourra simplifier par $c$ car $c \neq 0$ et l'anneau $\mathbb A$ est intègre.
   $$ac \mid bc \iff \exists k \in \mathbb A,\ bc = ack \iff \exists k \in \mathbb A,\ b = ak \iff a \mid b. \quad ⊠$$

**Proposition 4 (éléments associés)**
Deux éléments $a$ et $b$ de $\mathbb A$ sont dits *associés* s'ils vérifient les propriétés équivalentes suivantes.
- i) $a \mid b$ et $b \mid a$ ;
- ii) il existe un élément inversible $u \in \mathbb A^\times$ tel que $b = au$.

*Démonstration.* (p. 4) $\boxed{i) \Rightarrow ii)}$ On suppose $a \mid b$ et $b \mid a$. Soient $u, v \in \mathbb A$ tels que $b = au$ et $a = bv$. Si $a = 0$, alors $b = 0u = 0$ de sorte que $b = a1_A$ et $1_A$ est inversible. Si $a \neq 0$, alors $a = auv$. L'anneau $\mathbb A$ étant intègre, $1_A = uv$. L'anneau $\mathbb A$ étant commutatif, cela assure l'inversibilité de $u$.
$\boxed{i) \Leftarrow ii)}$ On suppose que $b = au$ où $u$ est inversible dans $\mathbb A$. De $b = au$ et $a = bu^{-1}$ on déduit que $a \mid b$ et $b \mid a$. ⊠

**Exemples**
- i. *Les entiers inversibles (pour $\times$) de $\mathbb Z$ sont $-1$ et $1$. Deux entiers $a$ et $b$ sont donc associés si et seulement si $a = \pm b$. En particulier, un entier relatif est associé à un unique entier* **positif**.
- ii. *Les polynômes inversibles (pour $\times$) de $\mathbb K[X]$ sont les polynômes constants non nuls. Deux polynômes $A$ et $B$ sont donc associés si et seulement si $A = \lambda B$, $\lambda \in \mathbb K^\star$. En particulier, un polynôme non nul est associé à un unique polynôme* **unitaire** *(choisir $\lambda$ pour obtenir un coefficient dominant égal à $1$).*

**Proposition 5 (divisibilité et idéaux)**
Soient $a$ et $b$ deux éléments de l'anneau intègre (commutatif) $\mathbb A$. Alors
$$a \mid b \iff b\mathbb A \subset a\mathbb A.$$

*Démonstration.* $\boxed{\Rightarrow}$ On suppose que $a \mid b$ et on se donne $u \in \mathbb A$ tel que $b = au$. Alors
$$b\mathbb A = \{bx \mid x \in \mathbb A\} = \{aux \mid x \in \mathbb A\} \subset \left\{ ay \;\middle|\; y \in A \right\} = aA.$$
$\boxed{\Leftarrow}$ On suppose que $b\mathbb A \subset a\mathbb A$. Comme $b = b \times 1_A \in b\mathbb A$, on sait que $b \in a\mathbb A$. Il existe donc $u \in \mathbb A$ tel que $b = au$, c'est-à-dire $a \mid b$. ⊠

---

## 4 L'anneau $(\mathbb Z/n\mathbb Z, +, \times)$ (p. 4)

### 4.1 Définition

**Rappels. Congruence modulo un entier**
*Soit $n \in \mathbb Z$. On définit la relation $\cdot \equiv \cdot\ [n]$ sur $\mathbb Z$ par*
$$a \equiv b\ [n] \iff \exists k \in \mathbb Z,\ a = b + kn.$$
*La relation $\cdot \equiv \cdot\ [n]$ est une relation d'équivalence sur $\mathbb Z$. Elle est compatible avec l'addition et la multiplication :*
$$\forall x, x', y, y' \in \mathbb Z, \quad \begin{cases} x \equiv x'\ [n] \\ y \equiv y'\ [n] \end{cases} \Longrightarrow \begin{cases} x + y \equiv x' + y'\ [n] \\ xy \equiv x'y'\ [n] \end{cases}.$$

**Notation 1 (classe de congruence d'un entier)**
Soit $n \in \mathbb N$. Si $a \in \mathbb Z$, on note $\overline a$ la classe d'équivalence de $a$ pour la relation d'équivalence $\cdot \equiv \cdot\ [n]$ :
$$\overline a = \{a + kn \mid k \in \mathbb Z\}.$$
Soit $x \in \mathbb Z$. Alors
$$\boxed{x \in \overline a \iff x \equiv a\ [n]}.$$

**Rappels. Classes de congruences**
*Soit $n \in \mathbb N^\star$.*
1. *Si $x \in \mathbb Z$ alors $\overline x = \overline r$ où $r$ est le reste de la division euclidienne de $x$ par $n$.*
2. *Il existe exactement $n$ classes d'équivalence pour la relation d'équivalence $\cdot \equiv \cdot\ [n]$, ce sont les classes $\overline 0, \overline 1, \dots, \overline{n-1}$.*
3. *On a $\overline n = \overline 0$.*

**Définition 4 (éléments de $\mathbb Z/n\mathbb Z$)** (p. 5)
Soit $n \in \mathbb N^\star$. On note $\mathbb Z/n\mathbb Z$ l'ensemble des classes d'équivalence pour la relation d'équivalence $\cdot \equiv \cdot\ [n]$.
L'ensemble $\mathbb Z/n\mathbb Z$ est fini de cardinal $n$ :
$$\mathbb Z/n\mathbb Z = \left\{ \overline 0; \overline 1; \dots; \overline{n-1} \right\}.$$

**Remarques**
- i. *Plus généralement, on peut choisir comme système de représentants tout $n$-uplet de $n$ entiers relatifs consécutifs. Par exemple, si $n$ est impair,*
  $$\mathbb Z/n\mathbb Z = \left\{ \overline{-\frac{n-1}{2}}; \dots; \overline{-1}; \overline 0; \overline 1; \dots; \overline{\frac{n-1}{2}} \right\}.$$
- ii. *Soit $X \in \mathbb Z/n\mathbb Z$. En choisissant $x \in X$, on obtient <u>un</u> représentant de la classe $X$ : $x \in \mathbb Z$ et $\overline x = X$. Tout élément de $X$ peut servir de représentant, ce qui en fait une infinité.*
- iii. *Le plus souvent, on manipule les classes de congruences par des représentants. On écrira abusivement « Soient $\overline x$ et $\overline y$ des éléments de $\mathbb Z/n\mathbb Z$… »*

### 4.2 Addition et multiplication

**Définition 5 (addition et multiplication dans $\mathbb Z/n\mathbb Z$)**
Soient $x, y \in \mathbb Z/n\mathbb Z$. Soient $a, b \in \mathbb Z$ tels que $\overline a = x$ et $\overline b = y$. Alors les classes $\overline{a+b}$ et $\overline{ab}$ ne dépendent pas des représentants $a$ et $b$ choisis. On définit la *somme* et le *produit* des classes $x$ et $y$ par
$$x + y := \overline{a+b} \qquad \text{(cela ne dépend pas des représentants } x \text{ et } y \text{ choisis)}$$
$$xy := \overline{ab} \qquad \text{(cela ne dépend pas des représentants } x \text{ et } y \text{ choisis).}$$
Ainsi, pour tous $a, b \in \mathbb Z$
$$\overline a + \overline b = \overline{a+b} \qquad \overline a \times \overline b = \overline{ab}.$$

**Proposition 6 (l'anneau $(\mathbb Z/n\mathbb Z, +, \times)$)**
1. Pour l'addition et la multiplication précédemment définies, $(\mathbb Z/n\mathbb Z, +, \times)$ est un anneau commutatif.
   L'élément neutre pour $+$ est $\overline 0$.
   L'élément neutre pour $\times$ est $\overline 1$.
2. Pour tous $a, b \in \mathbb Z$ on a
   $$\overline{ab} = a\overline b = b\overline a = \overline a \times \overline b \qquad n\overline a = \overline 0.$$

**Remarque**
*L'application $x \in \mathbb Z \mapsto \overline x \in \mathbb Z/n\mathbb Z$ est un morphisme surjectif d'anneau de noyau $n\mathbb Z$.*

**Exemple 6 (tables d'addition et de multiplication)**
Dresser les tables d'addition et de multiplication des anneaux $\mathbb Z/2\mathbb Z$, $\mathbb Z/3\mathbb Z$ et $\mathbb Z/4\mathbb Z$.

**Exemple 7 (somme des éléments de $\mathbb Z/n\mathbb Z$)** (p. 6)
Soit $n \in \mathbb N^\star$. Calculer la somme de tous les éléments de $\mathbb Z/n\mathbb Z$.

### 4.3 Éléments inversibles

**Proposition 7 (éléments inversibles de $\mathbb Z/n\mathbb Z$)**
Soient $n \in \mathbb N^\star$ et $x \in \mathbb Z$. Alors
$$\boxed{\overline x \text{ est inversible dans l'anneau } \mathbb Z/n\mathbb Z \text{ si et seulement si } x \wedge n = 1}.$$
Dans ce cas, on trouve l'inverse de $\overline x$ par une identité de Bézout (grâce à l'algorithme d'Euclide) :
$$xu + nv = 1.$$
En passant dans l'anneau $\mathbb Z/n\mathbb Z$, on constate que
$$\overline x \cdot \overline u = \overline 1,$$
de sorte que $\overline u$ est l'inverse de $\overline x$ dans l'anneau $\mathbb Z/n\mathbb Z$.

**Corollaire 8 (caractérisation de l'intégrité de $\mathbb Z/n\mathbb Z$)**
Soit $n \in \mathbb N^\star$. Il y a équivalence entre
- i) $\mathbb Z/n\mathbb Z$ est un corps ;
- ii) $\mathbb Z/n\mathbb Z$ est intègre ;
- iii) $n$ est un nombre premier.

**Notation 2 (corps $\mathbb F_p$)**
Si $p$ est un nombre premier, on note
$$\mathbb F_p := \mathbb Z/p\mathbb Z.$$
ainsi, $\mathbb F_p$ est un corps fini à $p$ éléments.

**Exemple 8 (équation dans $\mathbb Z/n\mathbb Z$)**
Résoudre l'équation $13\overline x = \overline{89}$ dans $\mathbb Z/16\mathbb Z$.

**Exemple 9 (corps finis)** (p. 7)
Soit $\mathbb K$ un corps. On définit $\varphi : \mathbb Z \to \mathbb K$ par $\varphi(n) = n1_{\mathbb K}$.
- a. Montrer que $\varphi$ est un morphisme d'anneaux et qu'il existe un unique $p \in \mathbb N$ tel que $\operatorname{Ker}\varphi = p\mathbb Z$.
  *On dit que $\mathbb K$ est un corps de caractéristique $p$.*
- b. Quelle est la caractéristique du corps $\mathbb F_p$ pour un nombre premier $p$ ?
- c. On suppose que $\mathbb K$ est un corps fini. Montrer que $p \neq 0$.
- d. On suppose que $\mathbb K$ est un corps de caractéristique $p \neq 0$. Montrer que $p$ est un nombre premier et que
  $$f : \begin{array}{ccc} \mathbb F_p & \longrightarrow & \mathbb K \\ \overline x & \longmapsto & x1_{\mathbb K} \end{array}$$
  et un morphisme d'anneaux injectif.
- e. Désormais, on suppose que $\mathbb K$ est un corps fini. Si $\lambda \in \mathbb F_p$ et $x \in \mathbb K$, on pose $\lambda \cdot x := f(\lambda)x$. Montrer que l'on munit ainsi $\mathbb K$ d'une structure de $\mathbb F_p$-espace vectoriel.
  En déduire qu'il existe $n \in \mathbb N^\star$ tel que
  $$|\mathbb K| = p^n.$$
  *Les cardinaux des corps finis sont donc des puissances de nombre premier. Par exemple, il n'existe aucun corps de cardinal $6$.*
- f. Si $|\mathbb K|$ est un nombre premier, montrer que $\mathbb K$ est isomorphe à $\mathbb F_p$.
  *Ainsi il n'existe, à isomorphisme près, qu'un seul corps de cardinal $p$ premier. On peut démontrer — plus difficilement — que pour tous $n \in \mathbb N^\star$ et $p$ premier, il existe (à isomorphisme près) un unique corps de cardinal $p^n$.*

---

## 5 Exercices (p. 7–10)

### Généralités

**Énoncé 1 [♦♦♦]** *caractérisation d'un anneau commutatif*
Soit $(A, +, \times)$ un anneau tel que
$$\forall (x,y) \in A^2 \quad : \quad yx = xy \quad\text{ou}\quad yx = -xy.$$
On note
$$Z = \left\{ x \in A \;\middle|\; \forall y \in A,\ yx = xy \right\} \qquad Z' = \left\{ x \in A \;\middle|\; \forall y \in A,\ yx = -xy \right\}.$$
- a. Montrer que $Z$ est un sous-anneau de $A$ et que $Z'$ est un sous-groupe de $(A, +)$.
- b. Montrer que $Z \cup Z' = A$.
- c. Montrer que $A$ est commutatif.

**Énoncé 2 [♦♦♦]** *racine cubique de l'unité dans un corps*
Soit $(\mathbb K, +, \times)$ un corps.
- a. On suppose qu'il existe $j \in \mathbb K$ tel que $j^3 = 1_{\mathbb K}$ et $j \neq 1_{\mathbb K}$. Montrer qu'il existe $a \in \mathbb K$ tel que $a^2 = -3 \cdot 1_K$. *On pourra s'inspirer des nombres complexes.*
- b. On suppose qu'il existe $a \in \mathbb K$ tel que $a^2 = -3 \cdot 1_K$, que $2 \cdot 1_{\mathbb K} \neq 0_{\mathbb K}$ et que $3 \cdot 1_{\mathbb K} \neq 0_{\mathbb K}$. Montrer qu'il existe $j \in \mathbb K$ tel que $j^3 = 1_{\mathbb K}$ et $j \neq 1_{\mathbb K}$.

**Énoncé 3 [♦♦♦]** *cas faciles du théorème de Jacobson (1)*
Soit $(A, +, \times)$ un anneau. On définit le *centre* de $A$ par
$$C = \{a \in A \mid \forall x \in A,\ ax = xa\}.$$
Un élément $x \in C$ est dit *central*.
(1) Un anneau $A$ est commutatif dès lors que : $\forall x \in A\ \exists n \in \mathbb N \setminus \{0;1\},\ x^n = x$.
- a. Montrer que $C$ est un sous-anneau de $A$. (p. 8)
- b. On dit que $A$ est un *anneau réduit* si
  $$\forall x \in A \quad : \quad x^2 = 0 \Longrightarrow x = 0.$$
  Montrer que $A$ est un anneau réduit si et seulement si
  $$\forall (x,n) \in A \times \mathbb N^\star \quad : \quad x^n = 0 \Longrightarrow x = 0.$$
- c. On suppose que $A$ est un anneau réduit. Montrer que tout élément *idempotent* de $A$ est central, c'est-à-dire que pour tout $e \in A$ :
  $$e^2 = e \Longrightarrow e \in C.$$
  *Si $x \in A$, on pourra considérer $y = ex(1_A - e)$ et $z = (1_A - e)xe$.*
- d. On suppose que
  $$\forall x \in A \quad \exists n \in \mathbb N \setminus \{0;1\} \quad : \quad x^n = x.$$
  Montrer que $A$ est un anneau réduit.
- e. On suppose que
  $$\forall x \in A \quad : \quad x^2 = x.$$
  Montrer que $A$ est commutatif.
- f. On suppose que
  $$\forall x \in A \quad : \quad x^3 = x.$$
  Montrer que $A$ est commutatif.
  *Pour tout $x \in A$, on pourra montrer successivement que $x^2$ est central, $2x$ est central, $3x = -3x^2$, $x$ est central.*
- g. On suppose que
  $$\forall x \in A \quad : \quad x^4 = x.$$
  Montrer que $A$ est commutatif.
  *Pour tous $x, y \in A$, on pourra montrer successivement que $x^3$ est central, $2x = 0$, $x^2 + x$ est central, $xy + yx$ est central, $x^2$ est central, $x$ est central.*

### Idéaux d'un anneau commutatif

**Énoncé 4 [♦◇◇]** *idéaux d'un anneau produit*
Soient $A$ et $B$ deux anneaux commutatifs.
- a. Si $I$ et $J$ sont des idéaux respectifs de $A$ et $B$, montrer que $I \times J$ est un idéal de $A \times B$.
- b. Réciproquement, soit $K$ un idéal de $A \times B$. On définit
  $$I = \{x \in A \mid (x, 0_B) \in K\} \qquad J = \left\{ y \in B \;\middle|\; (0_A, y) \in K \right\}.$$
  Montrer que $I$ et $J$ sont des idéaux respectifs de $A$ et $B$ tels que $K = I \times J$.

**Énoncé 5 [♦♦◇]** *radical d'un idéal*
Soit $A$ un anneau commutatif. Si $I$ est un idéal de $A$, on note
$$\sqrt I = \left\{ x \in A \;\middle|\; \exists n \in \mathbb N^\star,\ x^n \in I \right\}.$$
- a. Montrer que $\sqrt I$ est un idéal de $A$ et que $\sqrt{\sqrt I} = \sqrt I$.
- b. Soient $I$ et $J$ deux idéaux de $A$, montrer que $I \cap J$ est un idéal de $A$ et que $\sqrt{I \cap J} = \sqrt I \cap \sqrt J$.
- c. Soient $I$ et $J$ deux idéaux de $A$, montrer que $I + J = \left\{ x + y \;\middle|\; x \in I,\ y \in J \right\}$ est un idéal de $A$ et que $\sqrt{\sqrt I + \sqrt J} = \sqrt{I + J}$.
- d. Soit $I = m\mathbb Z$ un idéal de $\mathbb Z$, $m \in \mathbb N^\star$. On décompose $m$ en facteurs premiers : $m = p_1^{a_1} \dots p_r^{a_r}$, $p_i$ premier et $a_i \geqslant 1$.
  Déterminer $\sqrt I$.

**Énoncé 6 [♦♦◇]** *caractéristique d'un anneau* (p. 9)
Soit $\mathbb A$ un anneau commutatif. On définit
$$\varphi : \begin{array}{ccc} \mathbb Z & \longrightarrow & \mathbb A \\ k & \longmapsto & k1_{\mathbb A} \end{array}.$$
- a. Montrer que $\varphi$ est un morphisme d'anneaux. En déduire qu'il existe un unique $n \in \mathbb N$ tel que
  $$\forall k \in \mathbb Z, \quad k1_{\mathbb A} = 0_{\mathbb A} \iff n \mid k.$$
  *L'entier $n$ s'appelle la caractéristique de l'anneau $\mathbb A$.*
- b. On suppose que $\mathbb A$ est intègre, montrer que sa caractéristique est ou bien nulle ou bien un nombre premier.
- c. On suppose que $\mathbb K$ est un corps fini. Montrer que sa caractéristique est un nombre premier.
- d. *morphisme de Frobenius*
  On suppose que la caractéristique de $\mathbb A$ est égale au nombre premier $p$. Montrer que
  $$f : \begin{array}{ccc} \mathbb A & \longrightarrow & \mathbb A \\ x & \longmapsto & x^p \end{array}$$
  est un morphisme d'anneaux. *Indication : $p \mid \binom pk$ pour $0 < k < p$.*

**Énoncé 7 [♦♦♦]** *les sous-anneaux de $\mathbb Q$ sont principaux*
Une partie $D$ de $\mathbb N^\star$ est dite *multiplicative* si $1 \in D$ et si $D$ est stable par produit. Pour une telle partie, on définit
$$A_D = \left\{ \frac ab \;\middle|\; a \in \mathbb Z,\ b \in D \right\}.$$
- a. Montrer qu'une partie $B$ de $\mathbb Q$ est un sous-anneau de $\mathbb Q$ si et seulement s'il existe une partie multiplicative $D$ de $\mathbb N^\star$ telle que $B = A_D$.
- b. On considère un idéal $I$ de l'anneau $A_D$. Montrer qu'il existe $d \in \mathbb N$ tel que
  $$I = dA_D.$$
  *On pourra considérer l'idéal $I \cap \mathbb Z$ de $\mathbb Z$.*

**Énoncé 8 [♦♦◇]** *nombre fini de diviseurs de zéro*
Soit $A$ un anneau commutatif. Un élément $a$ de $A$ est un *diviseur de zéro* s'il existe $a' \in A$ tel que
$$aa' = 0 \quad\text{et}\quad a' \neq 0.$$
Avec cette définition, $0$ est donc un diviseur de zéro dès que $1_A \neq 0$. On note $D$ l'ensemble des diviseurs de zéro.
On suppose qu'il existe un diviseur de zéro non nul $a$. On définit
$$f : \begin{array}{ccc} A & \longrightarrow & A \\ x & \longmapsto & ax \end{array}$$
et
$$I = \{x \in A \mid ax = 0\}.$$
- a. Montrer que $I$ est un idéal de $A$ tel que $I \subset D$.
- b. Montrer que $f(A)$ est un sous-groupe de $(A, +)$ tel que $f(A) \subset D$.
- c. Soit $b \in A$. Montrer que
  $$\text{ou bien } f^{-1}(\{b\}) = \varnothing \qquad \text{ou bien } \exists x_0 \in A,\ f^{-1}(\{b\}) = \{x_0 + x \mid x \in I\}.$$
- d. Montrer que $A$ est fini si et seulement si $D$ est fini. Dans ce cas, majorer le cardinal de $A$ en fonction du cardinal de $D$.

**Énoncé 9 [♦♦◇]** *les anneaux principaux sont noetheriens*
Soit $(I_n)_{n \in \mathbb N}$ une suite croissante d'idéaux d'un anneau commutatif $A$.
- a. Montrer que $J = \displaystyle\bigcup_{n \in \mathbb N} I_n$ est un idéal de $A$.
- b. On suppose que $J$ est *principal*, c'est-à-dire qu'il existe $a \in \mathbb A$ tel que $J = aA$. Montrer que la suite $(I_n)_{n \in \mathbb N}$ est stationnaire.
- c. Que dire d'une suite croissante d'idéaux de $\mathbb Z$ ou de $\mathbb K[X]$ ?

**Énoncé 10 [♦♦◇]** *caractérisation des corps* (p. 10)
Soit $A$ un anneau intègre. Montrer que $A$ est un corps si et seulement si $A$ n'a qu'un nombre fini d'idéaux.

**Énoncé 11 [♦♦♦]** *anneau dont tous les idéaux sont premiers*
Un idéal $I$ d'un anneau commutatif est dit premier si
$$\forall (x,y) \in A^2 \quad : \quad xy \in I \Longrightarrow x \in I \text{ ou } y \in I.$$
- a. Quels sont les idéaux d'un corps ? Sont-ils premiers ?
- b. Soit $(A, +, \times)$ un anneau commutatif non nul dont tous les idéaux sont premiers.
  - i) Montrer que $A$ est intègre.
  - ii) Conclure que $A$ est un corps. *Si $x \in A \setminus \{0_A\}$, on pourra considérer $x^2 A$.*

### Arithmétique modulaire

**Énoncé 12 [♦◇◇]** *un système dans $\mathbb Z/11\mathbb Z$*
Résoudre dans $\mathbb Z/11\mathbb Z$ :
$$\begin{cases} x + y = \overline 4 \\ xy = \overline{10}. \end{cases}$$

**Énoncé 13 [♦◇◇]** *équations dans $\mathbb Z/n\mathbb Z$*
Résoudre l'équation $\overline x^2 + \overline x + \overline 1 = \overline 0$ dans $\mathbb Z/3\mathbb Z$, $\mathbb Z/7\mathbb Z$, $\mathbb Z/2n\mathbb Z$ et $\mathbb Z/21\mathbb Z$.

**Énoncé 14 [♦◇◇]** *morphismes triviaux*
Soit $(m,n) \in (\mathbb N^\star)^2$ tel que $m \wedge n = 1$.
Quels sont les morphismes de groupes de $(\mathbb Z/n\mathbb Z, +)$ dans $(\mathbb Z/m\mathbb Z, +)$ ?

**Énoncé 15 [♦♦◇]** *diviseurs de zéro*
Soit $n \in \mathbb N^\star$. Soit $a \in \mathbb Z/n\mathbb Z$. Démontrer que ou bien $a$ est inversible ou bien il existe $b \in \mathbb Z/n\mathbb Z$ tel que $ab = \overline 0$ et $b \neq \overline 0$.

**Énoncé 16 [♦♦◇]** *que des polynômes !*
Soient $p$ un nombre premier et $f : \mathbb F_p \to \mathbb F_p$ une fonction. Montrons qu'il existe $a_0, \dots, a_{p-1} \in \mathbb F_p$ tels que
$$\forall x \in \mathbb F_p, \quad f(x) = \sum_{k=0}^{p-1} a_k x^k.$$

---

## Remarques de recopie

- Notations mélangées dans le poly : $1_A$ / $1_{\mathbb A}$, $0_B$ / $0_{\mathbb B}$, $A$ / $\mathbb A$ (p. 1–4, preuve de la Proposition 5 : $\{ay \mid y \in A\} = aA$ au lieu de $\mathbb A$).
- p. 5, Définition 5 : « (cela ne dépend pas des représentants $x$ et $y$ choisis) » alors que les représentants sont $a$ et $b$.
- p. 7, Exemple 9.d : « et un morphisme d'anneaux injectif » (lire « est »).
- p. 9, Énoncé 6.c : « On suppose que $\mathbb K$ est un corps fini » dans un énoncé sur l'anneau $\mathbb A$ (probablement « $\mathbb A$ est un corps fini »).
- p. 9, Énoncé 9.b : $a \in \mathbb A$ alors que l'anneau est noté $A$.
