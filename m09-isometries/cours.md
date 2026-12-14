# m09 — Isométries

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Algèbre euclidienne 1/2 — Isométries vectorielles ; matrices orthogonales », `09_isométries.pdf` (Drive, dossier Cours, id `1jFrhSAg79ad_fd9OaIJWBNY1XadPfdsE`), 14 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Matrices orthogonales et bases orthonormées (1.1 Matrices orthogonales et caractérisations ; 1.2 Description de $O_2(\mathbb R)$ ; 1.3 Décomposition $QR$) — 2 Orientation d'un espace vectoriel réel de dimension finie — 3 Isométries vectorielles (3.1 Définition et caractérisations ; 3.2 Symétries orthogonales et réflexions ; 3.3 Réduction des isométries vectorielles ; 3.4 Cas de la dimension deux ; 3.5 Cas de la dimension trois) — 4 Exercices.

On se place une fois pour toutes dans un espace euclidien $E$, c'est-à-dire un $\mathbb R$-espace vectoriel de dimension finie muni d'un produit scalaire $\langle \cdot \mid \cdot \rangle$. On notera systématiquement $n = \dim E$ et $\|\cdot\|$ la norme euclidienne associée au produit scalaire.

---

## 1 Matrices orthogonales et bases orthonormées (p. 1)

### 1.1 Matrices orthogonales et caractérisations

**Définition 1 (matrices orthogonales)**
Soit $A \in \mathscr M_n(\mathbb R)$.
1. On dit que $A$ est *orthogonale* si $A^{\mathrm T}A = I_n$.
2. On dit que $A$ est une *matrice orthogonale directe* (ou *positive*) si $\det(A) > 0$.
3. On dit que $A$ est une *matrice orthogonale indirecte* (ou *négative*) si $\det(A) < 0$.

**Notation 1 (groupe orthogonal)**
1. On note $O_n(\mathbb R)$ ou encore $O(n)$ l'ensemble des matrices orthogonales de $\mathscr M_n(\mathbb R)$ :
   $$O_n(\mathbb R) := \left\{ A \in \mathscr M_n(\mathbb R) \;\middle|\; A^{\mathrm T}A = I_n \right\}.$$
   On l'appelle *le groupe orthogonal* d'ordre $n$.
2. On note $SO_n(\mathbb R)$ ou encore $SO(n)$ l'ensemble des matrices orthogonales directes. On l'appelle le *groupe spécial orthogonal* d'ordre $n$.

**Exemple 1 (cas de $-I_n$)**
Il est évident que $I_n \in SO_n(\mathbb R)$ et $-I_n \in O_n(\mathbb R)$. Comme $\det(-I_n) = (-1)^n$, $-I_n \in SO_n(\mathbb R) \iff n$ est pair.

**Proposition 1 (une matrice orthogonale est de déterminant $\pm 1$)**
Soit $A \in O_n(\mathbb R)$. Alors $\det(A) = 1$ ou $\det(A) = -1$.

**Exemple 2 (attention aux réciproques grossièrement fausses)**
La matrice $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ est de déterminant $1$ mais elle n'est pas orthogonale.

**Lemme 2 (matrice de Gram)** (p. 2)
Soit $\mathscr B$ une base orthonormée de $E$ et $(x_1, \dots, x_p) \in E^p$ une famille de vecteurs de $E$. On note
$$A = \operatorname{Mat}_{\mathscr B}(x_1, \dots, x_p) \in \mathscr M_{n,p}(\mathbb R).$$
Alors
$$A^{\mathrm T}A = \left(\langle x_i \mid x_j \rangle\right)_{\substack{1 \leqslant i \leqslant p \\ 1 \leqslant j \leqslant p}}.$$

**Proposition 3 (matrices orthogonales et bases orthonormées)**
Soient $E$ un espace vectoriel euclidien et $\mathscr B$ une **base orthonormée** de $E$.
Soit $(e'_1, \dots, e'_n) \in E^n$. Alors
$$(e'_1, \dots, e'_n) \text{ est une base orthonormée de } E \iff \operatorname{Mat}_{\mathscr B}(e'_1, \dots, e'_n) \in O_n(\mathbb R).$$
*(Les matrices orthogonales sont les matrices de passage entre bases orthonormées.)*

**Proposition 4 (caractérisations des matrices orthogonales)**
Soit $A \in \mathscr M_n(\mathbb R)$. Il y a équivalence entre :
- i) $A \in O_n(\mathbb R)$ ;
- ii) $A^{\mathrm T} \in O_n(\mathbb R)$ ;
- iii) $A \in GL_n(\mathbb R)$ et $A^{-1} = A^{\mathrm T}$ ;
- iv) les colonnes de $A$ forment une famille orthonormée de $\mathbb R^n$ ;
- v) les lignes de $A$ forment une famille orthonormée de $\mathbb R^n$.

**Remarque 1 (matrice de passage entre bases orthonormées)**
1. Soit $P$ une matrice de passage entre deux bases orthonormées de $E$. Alors $P \in O_n(\mathbb R)$. Il est très facile d'inverser $P$ :
   $$P^{-1} = P^{\mathrm T}.$$
2. Deux matrices carrées $A$ et $B$ sont dites *orthogonalement semblables* si
   $$\exists P \in O_n(\mathbb R), \quad A = PBP^{-1}.$$
   C'est équivalent à
   $$\exists P \in O_n(\mathbb R), \quad A = PBP^{\mathrm T}.$$
   *Les matrices $A$ et $B$ représentent le même endomorphisme dans des bases orthonormées différentes.*

**Proposition 5 (le groupe $O_n(\mathbb R)$)**
1. L'ensemble $O_n(\mathbb R)$ est un sous-groupe du groupe linéaire $(GL_n(\mathbb R), \times)$.
2. L'ensemble $SO_n(\mathbb R)$ est un sous-groupe du groupe orthogonal $(O_n(\mathbb R), \times)$.

**Exemple 3 (utiliser les caractérisations algébriques)**
Soit $A \in GL_n(\mathbb R)$. Montrer que $A^{-1}A^{\mathrm T}$ est orthogonale si et seulement si $A^{\mathrm T}A = AA^{\mathrm T}$.

### 1.2 Description de $O_2(\mathbb R)$ (p. 3)

**Proposition 6 (matrices orthogonales de taille $2 \times 2$)**
1. Les matrices orthogonales positives de $\mathscr M_2(\mathbb R)$ sont exactement les matrices
   $$R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}, \quad \theta \in \mathbb R.$$
2. Les matrices orthogonales négatives de $\mathscr M_2(\mathbb R)$ sont exactement les matrices
   $$S(\theta) = \begin{pmatrix} \cos\theta & \sin\theta \\ \sin\theta & -\cos\theta \end{pmatrix}, \quad \theta \in \mathbb R.$$

**Proposition 7 ($SO_2(\mathbb R)$ est un groupe abélien)**
1. L'application
   $$R : \begin{array}{ccc} \mathbb R & \longrightarrow & SO_2(\mathbb R) \\ \theta & \longmapsto & R(\theta) \end{array}$$
   est un morphisme surjectif de groupes abéliens. Son noyau est $2\pi\mathbb Z$.
2. $(SO_2(\mathbb R), \times)$ est un groupe abélien.
3. Par propriétés des morphismes,
   $$\forall \theta_1, \theta_2 \in \mathbb R, \quad R(\theta_1)R(\theta_2) = R(\theta_1 + \theta_2)$$
   $$\forall \theta \in \mathbb R \quad \forall n \in \mathbb Z, \quad R(\theta)^n = R(n\theta).$$

**Exemple 4 ($\mathbb U$ et $SO_2(\mathbb R)$ sont des groupes isomorphes)**
Montrer qu'il existe une unique fonction $f : \mathbb U \to SO_2(\mathbb R)$ telle que
$$\forall \theta \in \mathbb R, \quad f\left(e^{i\theta}\right) = R(\theta).$$
Montrer que $f$ est un isomorphisme du groupe $(\mathbb U, \times)$ sur le groupe $(SO_2(\mathbb R), \times)$

### 1.3 Décomposition $QR$

**Exemple 5 (décomposition $QR$ et application)**
- a. *décomposition $QR$ - version allégée*
  Soit $A \in GL_n(\mathbb R)$. Montrer qu'il existe une matrice orthogonale $Q$ et une matrice triangulaire supérieure $R$ telles que
  $$A = QR.$$
- b. *Décomposition $QR$ - version complète*
  Montrer que l'on peut choisir $R$ à coefficients diagonaux positifs. Sous cette condition supplémentaire, montrer que $Q$ et $R$ sont uniques.
- c. En déduire l'*inégalité de Hadamard* :
  $$|\det A| \leqslant \prod_{k=1}^n \|C_k\|, \quad \text{où } C_1, \dots, C_n \text{ sont les colonnes de } A.$$

---

## 2 Orientation d'un espace vectoriel réel de dimension finie (p. 4)

Ce qui suit est valable dans tout $\mathbb R$-espace vectoriel $E$ de dimension finie (non nulle) et ne dépend pas d'un éventuel produit scalaire.

**Définition 2 (bases de même orientation)**
Une base $\mathscr B$ de $E$ *est de même orientation* qu'une base $\mathscr C$ de $E$ si
$$\det_{\mathscr B}(\mathscr C) > 0.$$

**Lemme 8 (relation d'équivalence)**
Notons $\mathscr B \sim \mathscr C$ pour signifier que la base $\mathscr B$ est de même orientation que la base $\mathscr C$.
Alors $\sim$ est une relation d'équivalence sur l'ensemble des bases de $E$.

*Démonstration.* Soient $\mathscr B$, $\mathscr C$, $\mathscr D$ des bases de $E$.
- $\det_{\mathscr B}(\mathscr B) = 1 > 0$ donc $\mathscr B \sim \mathscr B$. La relation $\sim$ est <u>réflexive</u>.
- On suppose que $\mathscr B \sim \mathscr C$. Alors $\det_{\mathscr B}(\mathscr C) > 0$. Or $\det_{\mathscr C}(\mathscr B)\det_{\mathscr B}(\mathscr C) = \det_{\mathscr C}(\mathscr C) = 1 > 0$. Donc $\det_{\mathscr C}(\mathscr B) > 0$ : $\mathscr C \sim \mathscr B$. La relation $\sim$ est <u>symétrique</u>.
- On suppose <u>que</u> $\mathscr B \sim \mathscr C$ et $\mathscr C \sim \mathscr D$. Alors $\det_{\mathscr B}(\mathscr C) > 0$ et $\det_{\mathscr C}(\mathscr D) > 0$. Ainsi $\det_{\mathscr B}(\mathscr D) = \det_{\mathscr B}(\mathscr C)\det_{\mathscr C}(\mathscr D) > 0$ : $\mathscr B \sim \mathscr D$. La relation $\sim$ est <u>transitive</u>. ⊠

**Proposition 9 (orientations d'un $\mathbb R$-espace vectoriel de dimension finie)**
Soit $E$ un $\mathbb R$-espace vectoriel de dimension finie $\geqslant 1$. Notons $b$ l'ensemble des bases de $E$.
Pour la relation d'équivalence « est de même orientation que », il y a exactement deux classes d'équivalence $b_+$ et $b_-$.
Par propriétés des classes d'équivalence, on sait :
- i) $b_+ \neq \varnothing$, $b_- \neq \varnothing$ ;
- ii) $b = b_+ \cup b_-$, $b_+ \cap b_- = \varnothing$ ;
- iii) toutes les bases de $b_+$ (resp. $b_-$) sont de même orientation ;
- iv) une base de $b_+$ et une base de $b_-$ ne sont jamais de même orientation.

*Démonstration.* Soit $\mathscr B = (e_1, \dots, e_n)$ une base de $E$. Soit $\mathscr C = (-e_1, e_2, \dots, e_n)$. On observe que
$$\det_{\mathscr B}(\mathscr C) = \det_{\mathscr B}(-e_1, e_2, \dots, e_n) = -\det_{\mathscr B}(\mathscr B) = -1 < 0.$$
Donc $\mathscr C$ est une base de $E$ (déterminant non nul) telle que $\mathscr B \not\sim \mathscr C$. On définit
$$b_+ = cl(\mathscr B) \quad\text{et}\quad b_- = cl(\mathscr C).$$
Puisque $\mathscr B \not\sim \mathscr C$, on sait que $b_+ \neq b_-$. Cela fait déjà deux classes d'équivalences distinctes. Soit $\mathscr D$ une base quelconque de $E$. On remarque
$$\det_{\mathscr B}(\mathscr D) = \det_{\mathscr B}(\mathscr C)\det_{\mathscr C}(\mathscr D) = -\det_{\mathscr C}(\mathscr D).$$
Puisque $\mathscr D$ est une base de $E$, on sait que $\det_{\mathscr B}(\mathscr D) \neq 0$.
- Si $\det_{\mathscr B}(\mathscr D) > 0$ alors $\mathscr B \sim \mathscr D$, donc $cl(\mathscr D) = b_+$.
- Si $\det_{\mathscr B}(\mathscr D) < 0$ alors $\det_{\mathscr C}(\mathscr D) > 0$, d'où $\mathscr C \sim \mathscr D$ et donc $cl(\mathscr D) = b_-$.

Cela montre que $b_+$ et $b_-$ sont les deux seules classes d'équivalence.
Les propriétés i) à iv) sont des propriétés générales bien connues des classes d'équivalence. ⊠

**Remarque 2 (orienter un $\mathbb R$-espace vectoriel de dimension finie)** (p. 5)
1. Orienter un $\mathbb R$-espace vectoriel de dimension finie $\geqslant 1$, c'est choisir l'une des classes d'équivalence $b_+$ ou $b_-$ précédentes. Les bases dites *directes* sont alors les bases de la classe retenue, les bases *indirectes* sont les autres.
2. Pour orienter un $\mathbb R$-espace vectoriel de dimension finie, il suffit de donner une base représentant les bases directes.
3. En général, on oriente $\mathbb R^n$ en convenant que sa base canonique est directe.

Donnons quelques conventions physiques usuelles (non mathématiques) d'orientation en petite dimension.
- Les deux orientations d'une droite vectorielle réelle : *(figure : une droite passant par $0_E$, flèche rouge « $-$ » vers la gauche, flèche bleue « $+$ » vers la droite)*.
- Les deux orientations d'un plan vectoriel réel : *(figure : autour de $0_E$, arc bleu « $+$ » tournant dans le sens trigonométrique, arc rouge « $-$ » dans le sens horaire)*.
- Les deux orientations d'un espace vectoriel réel de dimension $3$ : *(figure : deux mains, pouce $\vec\imath$, index $\vec\jmath$, majeur $\vec k$ ; la main gauche donne l'orientation « $-$ », la main droite l'orientation « $+$ »)*.

### Cas d'un espace euclidien

On se place dans un espace vectoriel euclidien **orienté** $E$ de dimension égale à $n$ $(\geqslant 1)$.

**Exemple 6 (matrices orthogonales positives et bases orthonormées directes)**
Soient $\mathscr B$ une base orthonormée directe de $E$ et $(e'_1, \dots, e'_n) \in E^n$. Montrer que
$$(e'_1, \dots, e'_n) \text{ est une base orthonormée directe de } E \iff \operatorname{Mat}_{\mathscr B}(e'_1, \dots, e'_n) \in SO_n(\mathbb R).$$
*(Les matrices orthogonales positives sont les matrices de passage entre bases orthonormées directes.)*

**Proposition 10 (invariance du déterminant en base orthonormée directe)** (p. 6)
Soient $\mathscr B$ et $\mathscr B'$ deux bases orthonormées directes de $E$ et $(x_1, \dots, x_n) \in E^n$. Alors
$$\det_{\mathscr B}(x_1, \dots, x_n) = \det_{\mathscr B'}(x_1, \dots, x_n).$$

---

## 3 Isométries vectorielles (p. 6)

### 3.1 Définition et caractérisations

**Définition 3 (isométrie vectorielle)**
Soit $u$ un **endomorphisme** de l'espace euclidien $E$.
1. On dit que $u$ est une *isométrie vectorielle* si $u$ *conserve la norme* :
   $$\forall x \in E, \quad \|u(x)\| = \|x\|.$$
2. On dit que $u$ est une *isométrie vectorielle directe* si $u$ est une isométrie vectorielle telle que $\det(u) > 0$.
3. On dit que $u$ est une *isométrie vectorielle indirecte* si $u$ est une isométrie vectorielle telle que $\det(u) < 0$.

**Notation 2 (groupe orthogonal de $E$)**
1. On note $O(E)$ l'ensemble des isométries vectorielles de $E$.
   On dit que $O(E)$ est le *groupe orthogonal de $E$*.
   *Une isométrie vectorielle est aussi appelée automorphisme orthogonal, ce qui explique cette notation.*
2. On note $SO(E)$ l'ensemble des isométries directes de $E$.
   On dit que $SO(E)$ est le *groupe spécial orthogonal de $E$*.

**Exemple 7 (banque CCINP algèbre 78)**
Soit $E$ un espace euclidien de dimension $n$ et $u$ un endomorphisme de $E$. On note $(x \mid y)$ le produit scalaire de $x$ et de $y$ et $\|\cdot\|$ la norme euclidienne associée.
1. Soit $u$ un endomorphisme de $E$, tel que : $\forall x \in E,\ \|u(x)\| = \|x\|$.
   - a. Démontrer que : $\forall (x,y) \in E^2,\ (u(x) \mid u(y)) = (x \mid y)$.
   - b. Démontrer que $u$ est bijectif.
2. Démontrer que l'ensemble $O(E)$ des isométries vectorielles de $E$, muni de la loi $\circ$, est un groupe.
3. Soit $u \in \mathscr L(E)$. Soit $e = (e_1, \dots, e_n)$ une base orthonormée de $E$.
   Prouver que : $u \in O(E) \iff (u(e_1), \dots, u(e_n))$ est une base orthonormée de $E$.

**Proposition 11 (caractérisations des isométries vectorielles)** (p. 7)
Soient $u \in \mathscr L(E)$ et $\mathscr B = (e_1, \dots, e_n)$ une base orthonormée de $E$. Il y a équivalence entre
- i) l'endomorphisme $u$ est une isométrie vectorielle de $E$ ;
- ii) l'endomorphisme $u$ *conserve le produit scalaire*
  $$\forall (x,y) \in E^2, \quad \langle u(x) \mid u(y) \rangle = \langle x \mid y \rangle \ ;$$
- iii) l'endomorphisme $u$ transforme une base orthonormée en une base orthonormée
  $$(u(e_1), \dots, u(e_n)) \text{ est une base orthonormée de } E \ ;$$
- iv) la matrice de $u$ dans une base orthonormée est orthogonale
  $$\operatorname{Mat}_{\mathscr B}(u) \in O_n(\mathbb R).$$

**Proposition 12 (déterminant d'une isométrie vectorielle)**
Soient $E$ un espace vectoriel euclidien et $u \in O(E)$. Alors $\det(u) = +1$ ou $\det(u) = -1$.

**Proposition 13 (le groupe $O(E)$)**
1. L'ensemble $O(E)$ est un sous-groupe du groupe linéaire $(GL(E), \circ)$.
   En particulier, les isométries vectorielles sont des automorphismes de $E$.
2. L'ensemble $SO(E)$ est un sous-groupe du groupe orthogonal $(O(E), \circ)$.

**Remarque 3 (matrices orthogonales positives et isométries directes)**
Soient $E$ un espace vectoriel euclidien et $\mathscr B$ une base orthonormée de $E$. Soit $u \in \mathscr L(E)$.
$$u \in SO(E) \iff \operatorname{Mat}_{\mathscr B}(u) \in SO_n(\mathbb R).$$
On suppose de plus que $E$ est orienté et que $\mathscr B$ est une base orthonormée directe de $E$.
$$u \in SO(E) \iff (u(e_1), \dots, u(e_n)) \text{ est une base orthonormée directe de } E.$$

**Lemme A**
*Soit $u \in O(E)$ et $F$ un sous-espace vectoriel de $E$. Alors $u\left(F^\perp\right) = u(F)^\perp$.*

**Proposition 14 (sous-espace stable par une isométrie vectorielle)**
Soient $u \in O(E)$ et $F$ un sous-espace vectoriel de $E$. Si $F$ est stable par $u$ alors $F^\perp$ aussi.

### 3.2 Symétries orthogonales et réflexions

#### 3.2.1 Symétrie orthogonale

**Définition 4 (symétrie orthogonale)**
Soit $F$ un sous-espace vectoriel de $E$. On sait que $F \oplus F^\perp = E$. La *symétrie orthogonale par rapport à $F$* est la symétrie $s_F$ par rapport à $F$ et de direction $F^\perp$.

**Rappel 1 (comme pour toute symétrie…)** (p. 8)
On a donc
$$\forall x \in F \quad : \quad s_F(x) = x \qquad \forall x \in F^\perp \quad : \quad s_F(x) = -x$$
et
$$s_F \circ s_F = \operatorname{Id}_E \qquad s_F = 2p_F - \operatorname{Id}_E.$$
*(Figure du poly : $x$, son projeté orthogonal $p_F(x)$ sur $F$ et son symétrique $s_F(x)$ par rapport à $F$, avec $F^\perp$ orthogonal à $F$ en $0_E$.)*

**Proposition 15 (les symétries orthogonales sont des isométries vectorielles)**
Toute symétrie orthogonale est une isométrie vectorielle.

#### 3.2.2 Réflexion

**Définition 5 (réflexion d'un espace euclidien)**
Une *réflexion* de l'espace euclidien $E$ est une symétrie orthogonale par rapport à un hyperplan de $E$.

**Exemple 8 (déterminant d'une réflexion)**
Soit $u \in O(E)$.
- a. Si $u$ est une réflexion, montrer que $\det(u) = -1$.
- b. Si $n \geqslant 3$, montrer que la réciproque est fausse.

### 3.3 Réduction des isométries vectorielles

**Lemme B**
1. *Soit $u \in O(E)$. Alors*
   - *$\operatorname{Sp}(u) \subset \{-1; 1\}$ ;*
   - *sur chacun de ses sous-espaces stables, $u$ induit une isométrie vectorielle.*
2. *Si $\dim E \geqslant 1$, un endomorphisme de $E$ admet une droite ou un plan stable.*

**Théorème 16 (ortho-réduction d'une isométrie vectorielle)**
Soit $u \in O(E)$. Il existe une base orthonormée $\mathscr B$ de $E$ dans laquelle la matrice de $u$ est diagonale par blocs
$$\operatorname{Mat}_{\mathscr B}(u) = \begin{pmatrix} I_p & & & & \\ & -I_q & & & \\ & & R(\theta_1) & & \\ & & & \ddots & \\ & & & & R(\theta_r) \end{pmatrix},$$
où $p \in \mathbb N$, $q \in \mathbb N$, $r \in \mathbb N$, $\theta_k \in \mathbb R \setminus \pi\mathbb Z$ et les blocs $R(\theta)$ sont des matrices de rotations planes $R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$.

**Remarque 4 (ortho-réduction des matrices orthogonales)** (p. 9)
Toute matrice orthogonale est orthogonalement semblable à une matrice de la forme précédente.
En effet, une matrice orthogonale est la matrice d'une isométrie dans une base orthonormée.

**Remarque 5 (ortho-réduction des isométries directes/des matrices spéciales orthogonales)**
Soit $u$ une isométrie directe. Avec les mêmes notations, $\det(u) = (-1)^q$ car $\det R(\theta) = 1$, donc $q$ est pair. On peut regrouper les termes diagonaux égaux à $-1$ deux par deux en plusieurs blocs $R(\pi) = \begin{pmatrix} -1 & 0 \\ 0 & -1 \end{pmatrix}$ pour écrire plus simplement
$$\operatorname{Mat}_{\mathscr B}(u) = \begin{pmatrix} I_p & & & \\ & R(\theta_1) & & \\ & & \ddots & \\ & & & R(\theta_r) \end{pmatrix},$$
où $p \in \mathbb N$, $r \in \mathbb N$ et $\theta_k \in \mathbb R \setminus 2\pi\mathbb Z$ (on permet $\theta_k = \pi\ [2\pi]$).

### 3.4 Cas de la dimension deux

**Définition 6 (rotation d'un plan euclidien)**
Une *rotation* d'un plan euclidien est une isométrie vectorielle directe de ce plan euclidien.

**Théorème 17 (description des rotations d'un plan euclidien)**
Soit $E$ un espace euclidien orienté de dimension $2$. Soit $u \in SO(E)$ une rotation de $E$.
Alors il existe $\theta \in \mathbb R$, unique modulo $2\pi$, tel que
$$\text{pour toute base orthonormée directe de } E, \ \operatorname{Mat}_{\mathscr B}(u) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}.$$
On dit que $u$ est *la rotation d'angle $\theta$*.

**Rappel 2 (propriétés des angles orientés)**
Soit $E$ un plan euclidien orienté. La rotation d'angle $\theta$ de $E$ sera notée $r_\theta$. On admet la notion d'angle orienté. Pour des vecteurs non nuls $u$, $v$ et $w$ de $E$ et pour $\theta \in \mathbb R$ :
- a. $(u,w) = (u,v) + (v,w)\ [2\pi]$ ;
- b. $(v,u) = -(u,v)\ [2\pi]$ ;
- c. *caractérisation géométrique d'une rotation vectorielle plane*
  $$\|r_\theta(u)\| = \|u\| \qquad (u, r_\theta(u)) = \theta\ [2\pi].$$
  *(Figure du poly : $u$ horizontal, $v$ faisant l'angle $\theta$ avec $u$.)*
  $$r_\theta(u) = v \iff \begin{cases} \|v\| = \|u\| \\ (u,v) = \theta\ [2\pi] \end{cases}$$

**Exemple 9 (propriétés des rotations)** (p. 10)
Soit $E$ un espace euclidien orienté de dimension $2$. Pour $\theta \in \mathbb R$, notons $r_\theta$ la rotation d'angle $\theta$. Établir les propriétés suivantes.
- a. $r_\theta \circ r_{\theta'} = r_{\theta + \theta'}$.
- b. $r_\theta = \operatorname{Id}_E \iff \theta = 0\ [2\pi]$.
- c. $r_\theta = -\operatorname{Id}_E \iff \theta = \pi\ [2\pi]$.
- d. $r_\theta^{-1} = r_{-\theta}$.

**Théorème 18 (classification des isométries vectorielles d'un plan euclidien)**
Soit $E$ un plan euclidien.
1. Les isométries directes de $E$ sont exactement les rotations vectorielles.
2. Les isométries indirectes de $E$ sont exactement les réflexions de $E$.

**Remarque 6 (attention aux dimensions $\geqslant 3$)**
En dimension $\geqslant 3$, il existe des isométries indirectes qui ne sont pas des réflexions.

**Exemple 10 (composée de réflexions)**
On se place dans un plan euclidien.
- a. Montrer que la composée d'un nombre pair (resp. impair) de réflexions est une rotation (resp. une réflexion).
- b. Montrer que toute rotation est la composée de deux réflexions.

### 3.5 Cas de la dimension trois

**Théorème 19 (ortho-réduction d'une rotation en dimension trois)**
On suppose que $\dim E = 3$ et que $u \in SO(E)$.
1. Il existe $\theta \in \mathbb R$ et une base orthonormée $\mathscr B$ de $E$ dans laquelle la matrice de $u$ est
   $$\operatorname{Mat}_{\mathscr B}(u) = \begin{pmatrix} 1 & 0 & 0 \\ 0 & \cos\theta & -\sin\theta \\ 0 & \sin\theta & \cos\theta \end{pmatrix}.$$
2. On suppose $u \neq \operatorname{Id}_E$. On cherche une base orthonormée $\mathscr B = (\omega, e_2, e_3)$ comme dans le point précédent.
   - On détermine $\omega$ par $\operatorname{Ker}(u - \operatorname{Id}_E) = \operatorname{Vect}(\omega)$. Pour cela, on résout l'équation $u(x) = x$.
     Par définition, *l'axe de la rotation $u$* est $\operatorname{Vect}(\omega)$.
   - $(e_2, e_3)$ est alors une base orthonormée quelconque de $\omega^\perp$.
   - Sans trop de calcul, on peut détermine $\cos\theta$ par la trace :
     $$1 + 2\cos\theta = \operatorname{tr}(u).$$

**Remarque 7 (interprétation géométrique)** (p. 11)
Notons $\mathscr B = (\omega, e_1, e_2)$. Alors $\operatorname{Vect}(e_1, e_2) = \omega^\perp$ et
- $\forall x \in \operatorname{Vect}(\omega),\ u(x) = x$ ;
- l'endomorphisme induit par $u$ sur le <u>plan</u> $\omega^\perp$ est la rotation d'angle $\theta$ si l'on oriente ce plan de façon à ce que sa base $(e_1, e_2)$ soit directe.

Autrement dit :
- $u$ laisse fixes les vecteurs de l'axe $\operatorname{Vect}(\omega)$ ;
- $u$ fait « touner les vecteurs du plan $\omega^\perp$ d'un angle $\theta$ dans le sens de $(e_1, e_2)$ ».

On dit que $u$ est une *rotation d'axe* $\operatorname{Vect}(\omega)$.

---

## 4 Exercices (p. 11–14)

**Sauf mention contraire, on se place dans un espace euclidien $E$.**

### Matrices orthogonales

**Énoncé 1 [♦◇◇]** *une matrice orthogonale*
Déterminer les réels $a$ et $b$ tels que la matrice $A = \begin{pmatrix} b & a & a \\ a & b & a \\ a & a & b \end{pmatrix}$ est orthogonale.

**Énoncé 2 [♦♦♦]** *une matrice orthogonale*
Soient $(a,b,c) \in \mathbb R^3$, $\sigma_1 = a + b + c$, $\sigma_2 = ab + ac + bc$ et
$$A = \begin{pmatrix} a & b & c \\ c & a & b \\ b & c & a \end{pmatrix}.$$
- a. Montrer que $A$ est orthogonale si et seulement si $\sigma_1 = \pm 1$ et $\sigma_2 = 0$.
- b. Montrer que $A$ est orthogonale positive si et seulement si $\sigma_1 = 1$ et $\sigma_2 = 0$.
- c. Montrer que $A$ est orthogonale positive si et seulement s'il existe $\lambda \in \left[0, \dfrac{4}{27}\right]$ tel que $a$, $b$ et $c$ sont les racines de $P(X) = X^3 - X^2 + \lambda$.

**Énoncé 3 [♦◇◇]** *orthogonale et triangulaire ?*
Dénombrer les matrices de $\mathscr M_n(\mathbb R)$ qui sont à la fois triangulaires et orthogonales.

**Énoncé 4 [♦♦♦]** *orthogonale à coefficients entiers ?*
Déterminer $O_n(\mathbb R) \cap \mathscr M_n(\mathbb Z)$.

**Énoncé 5 [♦♦◇]** *une inégalité*
Soit $A \in O_n(\mathbb R)$. Montrer que :
$$\sum_{\substack{1 \leqslant i \leqslant n \\ 1 \leqslant j \leqslant n}} |a_{i,j}| \leqslant n\sqrt n.$$

**Énoncé 6 [♦♦◇]** *une inégalité*
On munit $\mathbb R^n$ de son produit scalaire canonique. Soit $U$ le vecteur colonne de $\mathbb R^n$ dont tous les coefficients sont égaux à $1$.
- a. Soit $A \in \mathscr M_n(\mathbb R)$. Que vaut $\langle AU \mid U \rangle$ ?
- b. Soit $A \in O_n(\mathbb R)$. Montrer que
  $$\left| \sum_{\substack{1 \leqslant i \leqslant n \\ 1 \leqslant j \leqslant n}} a_{i,j} \right| \leqslant n.$$

**Énoncé 7 [♦♦◇]** *orthotrigonalisation* (p. 12)
Soit $A \in \mathscr M_n(\mathbb R)$ telle que $\chi_A$ est scindé sur $\mathbb R$. Montrer que $A$ est orthogonalement semblable à une matrice triangulaire.

**Énoncé 8 [♦♦◇]** *matrice orthogonale et blocs*
Soient $A \in \mathscr M_p(\mathbb R)$, $B \in \mathscr M_{p,q}(\mathbb R)$, $C \in \mathscr M_{q,p}(\mathbb R)$, $D \in \mathscr M_q(\mathbb R)$ telles que
$$\Omega = \left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right) \in O_{p+q}(\mathbb R).$$
On pose
$$T = \left(\begin{array}{c|c} A^{\mathrm T} & C^{\mathrm T} \\ \hline 0_{q,p} & I_q \end{array}\right) \in \mathscr M_{p+q}(\mathbb R).$$
- a. Montrer que
  $$T\Omega = \left(\begin{array}{c|c} I_p & 0_{p,q} \\ \hline C & D \end{array}\right).$$
- b. Conclure que
  $$\det A = \pm \det D.$$

**Énoncé 9 [♦♦♦]** *pas de segment dans le groupe orthogonal*
Soient $A, B \in O_n(\mathbb R)$ et $t \in ]0,1[$. On suppose que $tA + (1-t)B \in O_n(\mathbb R)$ et on pose $C = A^{-1}B$.
- a. Montrer que $C \in O_n(\mathbb R)$ et $tI_n + (1-t)C \in O_n(\mathbb R)$.
- b. Soit $X \in \mathbb R^n$, $\mathbb R^n$ étant muni de sa structure euclidienne canonique.
  Montrer que $\|tX + (1-t)CX\| = \|X\|$. Que vaut $\|tX\| + \|(1-t)CX\|$ ?
- c. Conclure que $A = B$.

**Énoncé 10 [♦♦♦]** *matrice de trace nulle*
Soit $A \in \mathscr M_n(\mathbb R)$ telle que $\operatorname{tr}(A) = 0$.
- a. Soit $a$ l'endomorphisme de $\mathbb R^n$ canoniquement associé à $A$. Montrer qu'il existe un vecteur unitaire $E_1$ de $\mathbb R^n$ tel que $\langle a(E_1) \mid E_1 \rangle = 0$.
- b. Montre que $A$ est orthogonalement semblable à une matrice de diagonale nulle.

### Isométries vectorielles

**Énoncé 11 [♦♦◇]** *reconnaissance d'une isométrie*
Soient $E$ un espace euclidien, $\lambda \in \mathbb R$ et $v \in E \setminus \{0\}$. Pour $x \in E$ on pose
$$f(x) = x + \lambda \langle x \mid v \rangle v.$$
Condition nécessaire et suffisante sur $\lambda$ et $v$ pour que $f \in O(E)$ ?
Dans ce cas, caractériser $f$.

**Énoncé 12 [♦♦◇]** *caractérisation des isométries*
Soient $E$ un espace euclidien et $f \in \mathscr F(E,E)$.
- a. On suppose que $f$ conserve le produit scalaire. Montrer que $f$ est une isométrie vectorielle de $E$.
  *Si $z = f(\lambda x + \mu y) - \lambda f(x) - \mu f(y)$, on pourra montrer que $z \in f(E)^\perp$.*
- b. On suppose que $f(0_E) = 0_E$ et
  $$\forall (x,y) \in E^2 \quad : \quad \|f(x) - f(y)\| = \|x - y\|.$$
  Montrer que $f$ est une isométrie vectorielle de $E$.

**Énoncé 13 [♦♦♦]** *moyenne des itérés d'une isométrie*
Soient $E$ un espace euclidien et $f \in O(E)$.
On note $p$ la projection orthogonale sur $\operatorname{Ker}(f - \operatorname{Id})$ et pour $n \in \mathbb N^\star$ :
$$p_n = \frac1n \sum_{k=0}^{n-1} f^k.$$
- a. Montrer que $\operatorname{Ker}(f - \operatorname{Id}_E)^\perp = \operatorname{Im}(f - \operatorname{Id}_E)$.
- b. Soient $z \in \operatorname{Im}(f - \operatorname{Id}_E)$ et $z' \in E$ tel que $z = f(z') - z'$. Montrer que
  $$\forall n \in \mathbb N^\star \quad : \quad p_n(z) = \frac1n\left(f^n(z') - z'\right).$$
- c. Montrer que
  $$\forall x \in E \quad : \quad \lim_{n \to +\infty} \|p_n(x) - p(x)\| = 0.$$

### Symétries orthogonales et réflexions (p. 13)

**Énoncé 14 [♦◇◇]** *matrices d'une symétrie axiale ou d'une réflexion*
Soit $a = (a_1, \dots, a_n) \in \mathbb R^n \setminus \{0\}$. $\mathbb R^n$ est muni de sa structure euclidienne canonique.
Calculer la matrice dans la base canonique de la symétrie orthogonale par rapport à $\operatorname{Vect}(a)$ et de la réflexion d'hyperplan $a^\perp$.

**Énoncé 15 [♦◇◇]** *caractérisation des réflexions par les vecteurs fixes*
Soit $u \in O(E)$. Montrer que
$$(u \text{ est une réflexion}) \iff \dim \operatorname{Ker}(u - \operatorname{Id}_E) = n - 1.$$

**Énoncé 16 [♦◇◇]** *reconnaissance d'une isométrie*
Reconnaître l'endomorphisme $a$ canoniquement associé à
$$A = \frac13 \begin{pmatrix} -2 & 2 & 1 \\ 2 & 1 & 2 \\ 1 & 2 & -2 \end{pmatrix}.$$

**Énoncé 17 [♦♦◇]** *réflexion transposant deux vecteurs*
Soient $E$ un espace euclidien et $a$ et $b$ deux vecteurs non nuls de $E$ tels que $\|a\| = \|b\|$ et $a \neq b$. Montrer qu'il existe une unique réflexion $r$ telle que $r(a) = b$.

**Énoncé 18 [♦♦♦]** *une symétrie orthogonale*
Soient $F$ un sous-espace vectoriel d'un espace euclidien $E$ et $\varphi \in O(E)$. On suppose que
$$\varphi(F) = F^\perp.$$
On note respectivement $p$ et $p_\perp$ les projections orthogonales sur $F$ et $F^\perp$. Enfin pour $x \in E$ on pose
$$f(x) = \varphi(p(x)) + \varphi^{-1}(p_\perp(x)).$$
- a. Montrer que $E$ est de dimension paire et que $\dim E = 2\dim F$.
- b. Montrer que $f$ est la symétrie orthogonale par rapport à $(\varphi + \operatorname{Id}_E)(F)$.

**Énoncé 19 [♦♦♦]** *commutation de deux réflexions*
Condition nécessaire et suffisante pour que deux réflexions d'un espace euclidien commutent ?

### Réduction des isométries vectorielles

**Énoncé 20 [♦◇◇]** *birotation en dimension quatre*
Soient $E$ un espace euclidien de dimension $4$ et $u \in O(E)$ tel que $u^2 = -\operatorname{Id}_E$. Montrer qu'il existe une base orthonormée $\mathscr B$ de $E$ dans laquelle
$$\operatorname{Mat}_{\mathscr B}(u) = \begin{pmatrix} 0 & -1 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & -1 \\ 0 & 0 & 1 & 0 \end{pmatrix}.$$

**Énoncé 21 [♦♦◇]** *reflexions et rotations planes commutant*
Soient $E$ un plan euclidien, $r$ une rotation de $E$ et $s$ une réflexion de $E$.
- a. Montrer que $s \circ r$ est une réflexion de $E$.
- b. En déduire $s \circ r = r^{-1} \circ s$ et $r \circ s = s \circ r^{-1}$.
- c. À quelle condition une rotation et une réflexion de $E$ commutent-elles ?

**Énoncé 22 [♦♦◇]** *partie symétrique d'une matrice orthogonale*
Soit $A \in \mathscr S_n(\mathbb R)$. Montrer l'équivalence des deux assertions suivantes.
- i) Il existe $B \in O_n(\mathbb R)$ telle que $A = B + B^{\mathrm T}$ ;
- ii) $\operatorname{Sp}(A) \subset [-2, 2]$ et les multiplicités des valeurs propres sont toutes paires, sauf éventuellement pour les valeurs propres $2$ et $-2$.

**Énoncé 23 [♦♦◇]** *étude d'une rotation en dimension trois* (p. 14)
Soit $a$ l'endomorphisme de $\mathbb R^3$ canoniquement associé à
$$A = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{pmatrix}.$$
Montrer que $a$ est une rotation de $\mathbb R^3$. Déterminer son axe, un angle $\theta$ et une base orthonormée $\mathscr B$ de $\mathbb R^3$ dans laquelle
$$\operatorname{Mat}_{\mathscr B}(a) = \begin{pmatrix} 1 & 0 & 0 \\ 0 & \cos\theta & -\sin\theta \\ 0 & \sin\theta & \cos\theta \end{pmatrix}.$$

---

## Remarques de recopie

- p. 10, Théorème 19.2 : « on peut détermine » (lire « déterminer »).
- p. 11, Remarque 7 : « touner » (lire « tourner ») ; la base est notée $(\omega, e_1, e_2)$ alors que le Théorème 19 l'écrit $(\omega, e_2, e_3)$.
- p. 12, Énoncé 10.b : « Montre que » (lire « Montrer que »).
- p. 13, Énoncé 21 : titre « reflexions » ; 21.b « En déduire $s \circ r = \dots$ » (lire « En déduire que »).
