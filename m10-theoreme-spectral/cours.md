# m10 — Théorème spectral

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Algèbre euclidienne 2/2 — Théorème spectral », `10_thm_spectral.pdf` (Drive, dossier Cours, id `1FkxtJ7Ke8oSSGTRylMfUtdmg2lV6p5eR`), 10 pages.
- Document associé : `10_exercices_en_pyjama.pdf` (id `1acvLgoLVSfZcyAcLUvLC1Ff25D5XsnQT`), exercices corrigés « Frites et pyjamas », recopiés dans `exercices-en-pyjama.md` de ce dossier.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Théorème de représentation de Riesz — 2 Adjoint d'un endomorphisme (2.1 Adjoint ; 2.2 Endomorphisme autoadjoint) — 3 Théorème spectral — 4 Endomorphisme autoadjoint positif et défini positif (4.1 Définition et caractérisation ; 4.2 Racine carrée d'un endomorphisme autoadjoint positif ; décomposition polaire) — 5 Exercices.

Dans tout ce qui suit, on se place dans un espace euclidien $E$, c'est-à-dire un $\mathbb R$-espace vectoriel de dimension finie muni d'un produit scalaire $\langle \cdot \mid \cdot \rangle$. On notera systématiquement $n = \dim E$ et $\|\cdot\|$ la norme euclidienne associée au produit scalaire.

---

## 1 Théorème de représentation de Riesz (p. 1)

**Théorème 1 (théorème de représentation de Riesz)**
Soit $\varphi$ une forme linéaire sur $E$. Il existe un unique vecteur $a \in E$ tel que
$$\forall x \in E, \quad \varphi(x) = \langle a \mid x \rangle.$$

**Exemple 1 (forme linéaire sur $\mathscr M_{n,p}(\mathbb R)$)**
Soit $\varphi$ une forme linéaire sur $\mathscr M_{n,p}(\mathbb R)$. Montrer qu'il existe une unique matrice $A \in \mathscr M_{n,p}(\mathbb R)$ telle que
$$\forall M \in \mathscr M_{n,p}(\mathbb R), \quad \varphi(M) = \operatorname{tr}\left(A^{\mathrm T}M\right).$$

---

## 2 Adjoint d'un endomorphisme (p. 1)

### 2.1 Adjoint

**Définition 1 (adjoint d'un endomorphisme)**
Soit $u \in \mathscr L(E)$. Il existe une unique application $u^\star : E \to E$ telle que
$$\forall (x,y) \in E^2, \quad \langle u(x) \mid y \rangle = \langle x \mid u^\star(y) \rangle.$$
L'application $u^\star$ s'appelle *l'adjoint* de l'endomorphisme $u$.

*Justification.* Soit $y \in E$ fixé. Par linéarité de $u$ et bilinéarité du produit scalaire, l'application $x \in E \mapsto \langle u(x) \mid y \rangle \in \mathbb R$ est une forme linéaire sur $E$. D'après le théorème de représentation de Riesz, il <u>existe</u> un <u>unique</u> vecteur $u^\star(y)$ tel que
$$\forall x \in E, \quad \langle u(x) \mid y \rangle = \langle u^\star(y) \mid x \rangle = \langle x \mid u^\star(y) \rangle. \quad ⊠$$

**Lemme 2 (matrice dans une base orthonormée)**
Soient $u \in \mathscr L(E)$, $\mathscr B = (e_1, \dots, e_n)$ une base orthonormée de $E$ et $A = \operatorname{Mat}_{\mathscr B}(u)$. Alors
$$\forall (i,j) \in [\![1,n]\!]^2, \quad \boxed{a_{i,j} = \langle u(e_j) \mid e_i \rangle}.$$

**Proposition 3 (propriétés de l'adjoint)** (p. 2)
Soient $u, v \in \mathscr L(E)$, $\lambda, \mu \in \mathbb R$ et $\mathscr B$ une base orthonormée de $E$.
1. *linéarité de l'adjoint* : $u^\star \in \mathscr L(E)$
2. *linéarité de l'adjonction.* L'application $u \mapsto u^\star$ est une symétrie vectorielle de $\mathscr L(E)$ :
   $$(\lambda u + \mu v)^\star = \lambda u^\star + \mu v^\star \qquad (u^\star)^\star = u.$$
3. *adjoint d'une composée*
   $$(v \circ u)^\star = u^\star \circ v^\star.$$
4. *adjoint d'un automorphisme réciproque*
   $$\text{Si } u \in GL(E) \text{ alors } \left(u^{-1}\right)^\star = (u^\star)^{-1}.$$
5. *matrice dans une base orthonormée.* On rappelle que $\mathscr B$ est une base orthonormée de $E$.
   $$\operatorname{Mat}_{\mathscr B}(u^\star) = \operatorname{Mat}_{\mathscr B}(u)^{\mathrm T}.$$
6. *conséquences immédiates*
   $$\chi_{u^\star} = \chi_u, \quad \operatorname{tr}(u^\star) = \operatorname{tr}(u), \quad \det(u^\star) = \det(u), \quad \operatorname{rg}(u^\star) = \operatorname{rg}(u).$$
7. *sous-espace stable.* Soit $F$ un sous-espace vectoriel de $E$. Alors
   $$F \text{ est stable par } u \iff F^\perp \text{ est stable par } u^\star.$$

**Proposition 4 (caractérisations des isométries vectorielles)**
Soient $u \in \mathscr L(E)$. Il y a équivalence entre
- i) L'endomorphisme $u$ est une isométrie vectorielle de $E$ ;
- ii) L'endomorphisme $u$ est bijectif et $u^{-1} = u^\star$.

**Exemple 2 (propriétés classiques)**
Soit $u \in \mathscr L(E)$. Alors
1. $\operatorname{Ker} u^\star = (\operatorname{Im} u)^\perp$ et $\operatorname{Im}(u^\star) = (\operatorname{Ker} u)^\perp$.
2. $\operatorname{Ker}(u^\star \circ u) = \operatorname{Ker}(u)$ et $\operatorname{Im}(u^\star \circ u) = \operatorname{Im}(u^\star)$.

**Exemple 3 (détermination d'un adjoint)**
On munit $\mathscr M_{n,p}(\mathbb R)$ de son produit scalaire canonique :
$$\langle X \mid Y \rangle = \operatorname{tr}\left(X^{\mathrm T}Y\right).$$
Soient $A \in \mathscr M_n(\mathbb R)$ et $B \in \mathscr M_p(\mathbb R)$. Déterminer l'adjoint de l'endomorphisme de $\mathscr M_{n,p}(\mathbb R)$ :
$$u : \begin{array}{ccc} \mathscr M_{n,p}(\mathbb R) & \longrightarrow & \mathscr M_{n,p}(\mathbb R) \\ X & \longmapsto & AXB \end{array}.$$

### 2.2 Endomorphisme autoadjoint (p. 3)

**Définition 2 (endomorphisme autoadjoint)**
Un endomorphisme $u$ de $E$ est dit *autoadjoint* (ou encore *symétrique*) si $u^\star = u$, c'est-à-dire si
$$\forall (x,y) \in E^2, \quad \langle u(x) \mid y \rangle = \langle x \mid u(y) \rangle.$$

**Notation 1 (espace vectoriel des endomorphismes autoadjoints)**
L'ensemble des endomorphismes autoadjoints de $E$ se note $\mathscr S(E)$.

**Proposition 5 (matrice en base orthonormée d'un endomorphisme autoadjoint)**
Soient $\mathscr B$ une base <u>orthonormée</u> de $E$ et $u \in \mathscr L(E)$. Alors
$$u \in \mathscr S(E) \iff \operatorname{Mat}_{\mathscr B}(u) \in \mathscr S_n(\mathbb R).$$

*Démonstration.* On sait que $\operatorname{Mat}_{\mathscr B}(u^\star) = \operatorname{Mat}_{\mathscr B}(u)^{\mathrm T}$ car $\mathscr B$ est une b.o.n. de $E$. Par conséquent
$$u \in \mathscr S(E) \iff \operatorname{Mat}_{\mathscr B}(u^\star) = \operatorname{Mat}_{\mathscr B}(u) \iff \operatorname{Mat}_{\mathscr B}(u)^{\mathrm T} = \operatorname{Mat}_{\mathscr B}(u) \iff \operatorname{Mat}_{\mathscr B}(u) \in \mathscr S_n(\mathbb R). \quad ⊠$$

**Remarque 1 (dimension de $\mathscr S(E)$)**
L'application $u \in \mathscr L(E) \mapsto u^\star - u \in \mathscr L(E)$ est linéaire. Son noyau $\mathscr S(E)$ est donc un sous-espace vectoriel de $\mathscr L(E)$. La propriété précédente montre que
$$\operatorname{Mat}_{\mathscr B} : \begin{array}{ccc} \mathscr S(E) & \longrightarrow & \mathscr S_n(\mathbb R) \\ u & \longmapsto & \operatorname{Mat}_{\mathscr B}(u) \end{array} \quad \text{est un isomorphisme d'espaces vectoriels.}$$
Par conséquent
$$\dim \mathscr S(E) = \dim \mathscr S_n(\mathbb R) = \frac{n(n+1)}{2}.$$

**Proposition 6 (sous-espace stable par un endomorphisme autoadjoint)**
Soient $u \in \mathscr S(E)$ et $F$ un sous-espace vectoriel de $E$ stable par $u$. Alors $F^\perp$ est stable par $u$.

*Démonstration.* On sait que $F^\perp$ est stable par $u^\star$ et que $u^\star = u$… ⊠

**Proposition 7 (cas des projections)**
Soit $p$ un endomorphisme de $E$. Alors
$$p \text{ est une projection orthogonale} \iff p \text{ est une projection et } p^\star = p.$$

**Exemple 4 (une symétrie orthogonale est un endomorphisme autoadjoint)**
Soit $s$ une symétrie vectorielle de $E$. Montrer que les trois assertions suivantes sont équivalentes
- i) $s \in O(E)$
- ii) $s^\star = s$
- iii) $s$ est une symétrie orthogonale.

---

## 3 Théorème spectral (p. 4)

**Lemme A**
*Soit $u \in \mathscr S(E)$.*
1. *Les sous-espaces propres de $u$ sont deux à deux orthogonaux.*
2. *Si $F$ est un sous-espace vectoriel de $E$ stable par $u$, alors l'endomorphisme $u_F$ induit par $u$ sur $F$ est autoadjoint.*
3. *Si $\dim E \geqslant 1$, alors $u$ admet un vecteur propre.*

**Théorème 8 (théorème spectral : cas d'un endomorphisme autoadjoint)**
Soit $u \in \mathscr L(E)$. Les assertions suivantes sont équivalentes.
- i) L'endomorphisme $u$ est autoadjoint ;
- ii) $E = \displaystyle\overset{\perp}{\bigoplus_{\lambda \in \operatorname{Sp}(u)}} E_\lambda(u)$ ;
- iii) il existe une base orthonormée de $E$ formée de vecteurs propres de $u$.
  *($u$ est diagonalisable en base orthonormée.)*

**Proposition 9 (relations fondamentales)**
Soit $u \in \mathscr S(E)$. Soit $\mathscr B = (e_1, \dots, e_n)$ une b.o.n. de vecteurs propres de $u$ (théorème spectral) :
$$u(e_i) = \lambda_i e_i, \quad \lambda_i \in \mathbb R.$$
Soit $x \in E$ que l'on décompose en
$$\boxed{x = x_1 e_1 + \dots + x_n e_n}, \quad x_i \in \mathbb R.$$
Alors
$$\boxed{u(x) = \lambda_1 x_1 e_1 + \dots + \lambda_n x_n e_n},$$
de sorte que (calcul de produit scalaire et de norme dans la base orthonormée $\mathscr B$) :
$$\boxed{\|x\|^2 = x_1^2 + \dots + x_n^2} \qquad \boxed{\|u(x)\|^2 = \lambda_1^2 x_1^2 + \dots + \lambda_n^2 x_n^2} \qquad \boxed{\langle u(x) \mid x \rangle = \lambda_1 x_1^2 + \dots + \lambda_n x_n^2}.$$

**Exemple 5 (calculs usuels dans une b.o.n. de diagonalisation)**
Soit $u \in \mathscr S(E)$. On note $\alpha = \min \operatorname{Sp}(u)$ et $\beta = \max \operatorname{Sp}(u)$. Démontrer que
$$\forall x \in E, \quad \alpha\|x\|^2 \leqslant \langle u(x) \mid x \rangle \leqslant \beta\|x\|^2.$$

**Théorème 10 (théorème spectral : version matricielle)**
Soit $A \in \mathscr M_n(\mathbb R)$. Les assertions suivantes sont équivalentes.
- i) La matrice $A$ est <u>symétrique réelle</u> ;
- ii) la matrice $A$ est orthogonalement diagonalisable, c'est-à-dire il existe $P \in O_n(\mathbb R)$ et $D$ diagonale telles que $A = PDP^{-1}$.

**Exemple 6 (les hypothèses ne sont pas négociables !)** (p. 5)
La matrice $A = \begin{pmatrix} 1 & i \\ i & -1 \end{pmatrix}$ est symétrique <u>complexe</u> telle que $A^2 = 0$.
La matrice $A$ est symétrique mais n'est pas diagonalisable, car la seule matrice diagonalisable et nilpotente est la matrice nulle.

**Exemple 7 (tarte à la crème)**
Déterminer les matrices $A \in \mathscr M_n(\mathbb R)$ telles que
$$AA^{\mathrm T}A = I_n.$$

---

## 4 Endomorphisme autodadjoint positif et défini positif (p. 5)

### 4.1 Définition et caractérisation

**Rappel 1 (produit scalaire canonique sur $\mathbb R^n$)**
On note $\langle\ \mid\ \rangle_n$ le produit scalaire canonique sur $\mathbb R^n$. On identifie les vecteurs de $\mathbb R^n$ avec les matrices colonnes de $\mathscr M_{n,1}(\mathbb R)$.
- Si $X, Y \in \mathbb R^n$, rappelons que
  $$\boxed{\langle X \mid Y \rangle_n = X^{\mathrm T}Y}.$$
- Soient $u \in \mathscr L(E)$, $\mathscr B$ une base orthonormée de $E$ et $x, y \in E$. On note
  $$A = \operatorname{Mat}_{\mathscr B}(u) \in \mathscr M_n(\mathbb R), \quad X = \operatorname{Mat}_{\mathscr B}(x) \in \mathbb R^n \quad\text{et}\quad Y = \operatorname{Mat}_{\mathscr B}(y) \in \mathbb R^n.$$
  Alors
  $$\langle x \mid y \rangle = \langle X \mid Y \rangle_n = X^{\mathrm T}Y, \quad \langle u(x) \mid y \rangle = \langle AX \mid Y \rangle_n = X^{\mathrm T}A^{\mathrm T}Y \quad\text{et}\quad \langle x \mid u(y) \rangle = \langle X \mid AY \rangle_n = X^{\mathrm T}AY.$$

**Définition 3 (endomorphisme autoadjoint positif, autoadjoint défini positif)**
1. Un endomorphisme <u>autoadjoint</u> $u$ de $E$ est dit *positif* si
   $$\forall x \in E, \quad \langle u(x) \mid x \rangle \geqslant 0.$$
2. Un endomorphisme <u>autoadjoint</u> $u$ de $E$ est dit *défini positif* si
   $$\forall x \in E, \quad x \neq 0_E \Longrightarrow \langle u(x) \mid x \rangle > 0.$$
3. Une matrice <u>symétrique réelle</u> $A \in \mathscr M_n(\mathbb R)$ est dite *positive* si
   $$\forall X \in \mathbb R^n, \quad X^{\mathrm T}AX \geqslant 0.$$
4. Une matrice <u>symétrique réelle</u> $A \in \mathscr M_n(\mathbb R)$ est dite *définie positive* si
   $$\forall X \in \mathbb R^n, \quad X \neq 0 \Longrightarrow X^{\mathrm T}AX > 0.$$

**Notation 2 ($\mathscr S^+$ et $\mathscr S^{++}$)** (p. 6)
1. - On note $\mathscr S^+(E)$ l'ensemble des endomorphismes autoadjoints positifs de $E$.
   - On note $\mathscr S^{++}(E)$ l'ensemble des endomorphismes autoadjoints définis positifs de $E$.
2. - On note $\mathscr S_n^+(\mathbb R)$ l'ensemble des matrices symétriques positives de $\mathscr M_n(\mathbb R)$.
   - On note $\mathscr S_n^{++}(\mathbb R)$ l'ensemble des matrices symétriques définies positives de $\mathscr M_n(\mathbb R)$.

**Remarque 2 (dictionnaire endomorphismes-matrices)**
Soient $\mathscr B$ une base <u>orthonormée</u> de $E$, $u \in \mathscr L(E)$ et $A = \operatorname{Mat}_{\mathscr B}(u)$. Alors
$$u \in \mathscr S^+(E) \iff A \in \mathscr S_n^+(\mathbb R) \qquad u \in \mathscr S^{++}(E) \iff A \in \mathscr S_n^{++}(\mathbb R).$$
En effet, si $X = \operatorname{Mat}_{\mathscr B}(x)$ alors $\langle u(x) \mid x \rangle = X^{\mathrm T}AX$.

**Exemple 8 (un nouveau produit scalaire !)**
Soit $u \in \mathscr S^{++}(E)$. Montrer que l'on définit un nouveau produit scalaire $(\ \mid\ )$ sur $E$ par
$$(x \mid y) = \langle u(x) \mid y \rangle.$$

**Exemple 9 (coefficients d'une matrice)**
Soit $A \in \mathscr M_n(\mathbb R)$. Soit $(E_1, \dots, E_n)$ la base canonique de $\mathbb R^n$.
- a. Montrer que $a_{i,j} = \langle AE_j \mid E_i \rangle_n$ pour tout $i, j \in [\![1,n]\!]$.
- b. Si $A \in \mathscr S_n^+(\mathbb R)$, montrer que $a_{i,i} \geqslant 0$ pour tout $i \in [\![1,n]\!]$.

**Proposition 11 (caractérisation de la positivité, de la définie positivité)**
1. Soit $u \in \mathscr S(E)$. Alors
   $$u \in \mathscr S^+(E) \iff \operatorname{Sp}(u) \subset \mathbb R_+ \qquad\text{et}\qquad u \in \mathscr S^{++}(E) \iff \operatorname{Sp}(u) \subset \mathbb R_+^\star.$$
2. Soit $A \in \mathscr S_n(\mathbb R)$. Alors
   $$A \in \mathscr S_n^+(\mathbb R) \iff \operatorname{Sp}(A) \subset \mathbb R_+ \qquad\text{et}\qquad A \in \mathscr S_n^{++}(\mathbb R) \iff \operatorname{Sp}(A) \subset \mathbb R_+^\star.$$

**Remarque 3 (défini positif signifie positif et inversible)**
- Un endomorphisme autoadjoint défini positif est un endomorphisme autoadjoint positif et bijectif.
- Une matrice symétrique réelle définie positive est une matrice symétrique réelle positive et inversible.

**Exemple 10 (un autoadjoint positif classique)**
Soit $A \in \mathscr M_n(\mathbb R)$. Montrer que $A^{\mathrm T}A \in \mathscr S_n^+(\mathbb R)$.
Montrer que $A^{\mathrm T}A \in \mathscr S_n^{++}(\mathbb R)$ si et seulement si $A \in GL_n(\mathbb R)$.

### 4.2 Racine carrée d'un endomorphisme autoadjoint positif ; décomposition polaire (p. 7)

**Exemple 11 (racine carrée)**
Soit $S$ une matrice symétrique réelle positive.
- a. Montrer qu'il existe une matrice $R$ telle que
  $$(\star) \quad R \in \mathscr S_n^+(\mathbb R) \quad\text{et}\quad R^2 = A.$$
- b. Soit $\alpha_1 < \dots \alpha_r$ les valeurs propres de $A$.
  Soit $Q$ l'unique polynôme de $\mathbb R_{r+1}[X]$. tel que $R(\alpha_i) = \sqrt{\alpha_i}$ (polynôme interpolateur de Lagrange).
  Si $R$ vérifie $(\star)$, démontrer que $R = Q(A)$. En déduire que $R$ est unique.

**Exemple 12 (décomposition polaire)**
Soit $A \in GL_n(\mathbb R)$. Montrer qu'il existe un unique couple $(O,S) \in \mathscr M_n(\mathbb R)^2$ tel que
$$A = OS, \quad O \in O_n(\mathbb R) \quad\text{et}\quad S \in \mathscr S_n^{++}(\mathbb R).$$

---

## 5 Exercices (p. 7–10)

**Sauf mention contraire, on se place dans un espace euclidien $E$.**

### Adjoint

**Énoncé 1 [♦◇◇]** *un adjoint*
On munit $\mathscr M_n(\mathbb R)$ de son produit scalaire canonique :
$$\langle M \mid N \rangle = \operatorname{tr}\left(M^{\mathrm T}N\right).$$
Soient $A, B \in \mathscr M_n(\mathbb R)$. On considère l'endomorphisme de $\mathscr M_n(\mathbb R)$
$$f : \begin{array}{ccc} \mathscr M_n(\mathbb R) & \longrightarrow & \mathscr M_n(\mathbb R) \\ M & \longmapsto & AM - MB \end{array}.$$
Déterminer l'adjoint de $f$.

**Énoncé 2 [♦◇◇]** *différence de deux projections*
Soient $p$ et $q$ deux projections orthogonales de $E$ et $r = p - q$.
- a. Montrer que $\operatorname{Im}(p) \cap \operatorname{Ker}(q) \subset \operatorname{Ker}(r - \operatorname{Id})$.
- b. Soit $x \in \operatorname{Ker}(r - \operatorname{Id})$. Montrer que $p \circ q(x) = 0$ puis que $p \circ q \circ p(x) = 0$.
  En déduire que $q \circ p(x) = 0$ puis que $q(x) = 0$. *On pourra s'intéresser à $\|q \circ p(x)\|^2$.*
- c. Montrer que $\operatorname{Ker}(r - \operatorname{Id}) = \operatorname{Im}(p) \cap \operatorname{Ker}(q)$. Que dire de $\operatorname{Ker}(r + \operatorname{Id})$ ?
- d. On suppose que pour tout $x \in E \setminus \{0\}$, $\|r(x)\| < \|x\|$. Montrer que $\operatorname{rg}(p) = \operatorname{rg}(q)$.

**Énoncé 3 [♦♦◇]** *projecteurs orthogonaux*
Soient $E$ un espace euclidien.
Montrer que l'ensemble des projecteurs orthogonaux est un compact de $\mathscr L(E)$.

**Énoncé 4 [♦♦◇]** *étude d'un autoadjoit*
Soient $a$ et $b$ deux vecteurs unitaires non colinéaires. On considère $f : x \mapsto \langle a \mid x \rangle a + \langle b \mid x \rangle b$.
- a. Démontrer que $f$ est un endomorphisme autoadjoint de $E$.
- b. Déterminer son noyau et son image.
- c. Déterminer ses éléments propres.

**Énoncé 5 [♦♦◇]** *étude d'un endomorphisme* (p. 8)
Soient $u, v \in E$ non nuls. On définit
$$f : \begin{array}{ccc} E & \longrightarrow & E \\ x & \longmapsto & \langle x \mid v \rangle u \end{array}.$$
- a. Montrer que $f \in \mathscr L(E)$ et déterminer $f^\star$. Que vaut $\operatorname{rg}(f)$ ?
- b. Déterminer les éléments propres de $f$. Montrer que $f$ est diagonalisable si et seulement si $\langle u \mid v \rangle \neq 0$.
- c. Calculer $f^2$ et retrouver le résultat précédent.
- d. Soit $g \in \mathscr L(E)$. Montrer que
  $$f \circ g = g \circ f \iff \exists \lambda \in \mathbb R, \quad g(u) = \lambda u \quad\text{et}\quad g^\star(v) = \lambda v.$$

**Énoncé 6 [♦♦◇]** *caractérisation des autoadjoints*
On suppose que $E$ est un espace euclidien. Soit $u \in \mathscr L(E)$ tel que
$$u^\star \circ u = u^2.$$
Soient $\mathscr B$ une base orthonormée de $E$ et $A = \operatorname{Mat}_{\mathscr B}(u)$. On munit $\mathscr M_n(\mathbb R)$ de son produit scalaire canonique. Calculer $\left\|A^{\mathrm T} - A\right\|$. En déduire que $u^\star = u$.

**Énoncé 7 [♦♦◇]** *$f^\star \circ f = g^\star \circ g$*
Soient $f, g \in \mathscr L(E)$.
1. On suppose que $f^\star \circ f = g^\star \circ g$.
   - a. Montrer que $\operatorname{Ker} f = \operatorname{Ker} g$.
   - b. Soient $e_1 \dots, e_r$ des vecteurs de $E$ tels que $(f(e_1), \dots, f(e_r))$ est une base orthonormée de $\operatorname{Im} f$. Montrer que $(g(e_1), \dots, g(e_r))$ est une base orthonormée de $\operatorname{Im} g$.
   - c. Soit $x \in E$. On décompose $f(x)$ en $f(x) = \displaystyle\sum_{i=1}^r x_i f(e_i)$. Montrer que $g(x) = \displaystyle\sum_{i=1}^r x_i g(e_i)$.
   - d. Conclure qu'il existe $u \in O(E)$ telle que $g = u \circ f$.
2. Montrer que
   $$f^\star \circ f = g^\star \circ g \iff \exists u \in O(E),\ g = u \circ f.$$

**Énoncé 8 [♦♦♦]** *projection orthogonale*
Soit $u \in \mathscr L(E)$
- a. Démontrer que $\operatorname{Ker}(u^\star \circ u) = \operatorname{Ker} u$.
- b. Démontrer l'équivalence entre les assertions suivantes.
  - i) $u \circ u^\star \circ u = u$ ;
  - ii) $u^\star \circ u \circ u^\star = u^\star$ ;
  - iii) $u \circ u^\star$ est une projection orthogonale ;
  - iv) $u^\star \circ u$ est un eprojection orthogonale.
- c. Démontrer que les assertions précédentes sont aussi équivalentes à
  - v) $(\operatorname{Ker} u)^\perp = \{x \in E \mid \|u(x)\| = \|x\|\}$.

  *Si $u^\star \circ u$ est une projection orthogonale, on pourra constater que $\|u(x)\| = \|u^\star \circ u(x)\|$.*

**Énoncé 9 [♦♦♦]** *une équivalence*
Soit $u \in \mathscr L(E)$. Montrer que
$$\left(u^2 = 0 \text{ et } u + u^\star \in GL(E)\right) \iff \operatorname{Ker} u = \operatorname{Im} u.$$

### Théorème spectral

**Énoncé 10 [♦◇◇]** *image d'une base orthonormée*
Soit $u \in \mathscr L(E)$. Montrer qu'il existe une base orthonormée de $E$ telle que $(u(e_1), \dots, u(e_n))$ soit une famille orthogonale.

**Énoncé 11 [♦◇◇]** *matrices orthogonalement semblables à une matrice symétrique*
Soient $S \in \mathscr S_n(\mathbb R)$ et $M \in \mathscr M_n(\mathbb R)$. Montrer que
$$\exists \Omega \in O_n(\mathbb R),\ M = \Omega S \Omega^{\mathrm T} \iff M \in \mathscr S_n(\mathbb R) \text{ et } \chi_S = \chi_M.$$

**Énoncé 12 [♦◇◇]** *matrice normale et nilpotente* (p. 9)
Soit $A \in \mathscr M_n(\mathbb R)$ telle que $A^{\mathrm T}A = AA^{\mathrm T}$ et $A$ est nilpotente. Montrer que $A^{\mathrm T}A = 0$ et en déduire que $A = 0$.

**Énoncé 13 [♦♦◇]** *une inégalité*
Soient $A, B \in \mathscr S_n^+(\mathbb R)$. Démontrer que $0 \leqslant \operatorname{tr}(AB) \leqslant \operatorname{tr}(A)\operatorname{tr}(B)$.

**Énoncé 14 [♦♦◇]** *une partie convexe de $\mathscr S_n(\mathbb R)$*
Soient $I$ une partie de $\mathbb R$ et $C = \left\{ M \in \mathscr S_n(\mathbb R) \;\middle|\; \operatorname{Sp}(M) \subset I \right\}$.
Démontrer que si $I$ est une partie convexe de $\mathbb R$ alors $C$ est une partie convexe de $\mathscr S_n(\mathbb R)$.

**Énoncé 15 [♦♦◇]** *caractérisation des matrices antisymétriques*
Soit $A \in \mathscr M_n(\mathbb R)$. Montrer que
$$A \text{ est antisymétrique} \iff \forall P \in O_n(\mathbb R),\ P^{-1}AP \text{ est de diagonale nulle.}$$

**Énoncé 16 [♦♦◇]** *sous-espace vectoriel de matrices nilpotentes*
Soit $F$ un sous-espace vectoriel de $\mathscr M_n(\mathbb R)$ dont tous les éléments sont nilpotents. Montrer que
$$\dim F \leqslant \frac{n(n-1)}{2}.$$
Peut-il y avoir égalité ?

**Énoncé 17 [♦♦♦]** *un maximum classique*
Soit $M \in GL_n(\mathbb R)$.
- a. Montrer qu'il existe une unique matrice $O \in O_n(\mathbb R)$ et une unique matrice $S \in \mathscr S_n^{++}(\mathbb R)$ telles que $M = OS$.
- b. Déterminer
  $$\mu := \sup_{Q \in O_n(\mathbb R)} \operatorname{tr}(QM).$$
  Le supremum est-il atteint ? Si oui, en quelles matrices ?

**Énoncé 18 [♦♦♦]** *CNS de diagonalisabilité*
Soit $A \in \mathscr M_n(\mathbb R)$. Montrer l'équivalence entre :
- i) $A$ est diagonalisable ;
- ii) $\exists S \in \mathscr S_n^{++}(\mathbb R),\ A^{\mathrm T} = S^{-1}AS$ ;
- iii) $\exists S \in \mathscr S_n^{++}(\mathbb R)\ \exists T \in \mathscr S_n(\mathbb R),\ A = ST$.

**Énoncé 19 [♦♦♦]** *polynômes égaux*
Soient $u, v \in \mathscr S(E)$ et $P \in \mathbb R[X]$. On suppose que
$$P(u) = P(v) \quad\text{et}\quad P : \mathbb R \to \mathbb R \text{ est bijective.}$$
Montrer que
$$u = v.$$
*Comparer les sous-espaces propres de $u$ et de $P(u)$.*

**Énoncé 20 [♦♦♦]** *théorème du minimax de Courant-Fischer*
Soit $u$ un endomorphisme autoadjoint de $E$. On note $\lambda_1 \leqslant \dots \leqslant \lambda_n$ la liste de ses valeurs propres (avec multiplicités). Pour $k \in \mathbb N$, on note $G_k$ l'ensemble des sous-espaces vectoriels $F$ de $E$ tels que $\dim F = k$. Si $k \in [\![1,n]\!]$, montrer que
$$\lambda_k = \min_{F \in G_k} \max_{\substack{x \in F \\ \|x\| = 1}} \langle u(x) \mid x \rangle.$$

### Autoadjoint positif

**Énoncé 21 [♦◇◇]** *coefficient diagonal nul*
- a. Soit $s \in \mathscr S^+(E)$. Démontrer que pour tout $x \in E$, $\langle s(x) \mid x \rangle = 0$ si et seulement si $x \in \operatorname{Ker} s$.
- b. Soient $S \in \mathscr S_n^+(\mathbb R)$ et $i \in [\![1,n]\!]$ tels que $s_{i,i} = 0$. Démontrer que la $i^e$ ligne et la $i^e$ colonne de $S$ sont nulles.

**Énoncé 22 [♦◇◇]** *somme de deux matrices symétriques positives* (p. 10)
Soient $A, B \in \mathscr S_n^+(\mathbb R)$.
- a. Montrer que
  $$A + B \in \mathscr S_n^+(\mathbb R).$$
- b. On suppose de plus que $\operatorname{Ker} A \cap \operatorname{Ker} B = \{0\}$. Montrer que
  $$A + B \in \mathscr S_n^{++}(\mathbb R).$$

**Énoncé 23 [♦♦◇]** *déterminant d'une matrice symétrique définie positive*
Soit $A \in \mathscr S_n^{++}(\mathbb R)$.
- a. Montrer que les coefficients diagonaux de $A$ sont strictement positifs.
- b. Montrer que
  $$\det(A)^{\frac1n} \leqslant \frac1n \operatorname{tr}(A).$$
- c. Soit $D$ la matrice diagonale
  $$D = \operatorname{Diag}(d_1, \dots, d_n), \quad \text{où} \quad d_i = \frac{1}{\sqrt{a_{i,i}}}.$$
  Montrer que
  $$DAD \in \mathscr S_n^{++}(\mathbb R),$$
  puis que
  $$\det(A) \leqslant \prod_{k=1}^n a_{k,k}.$$
- d. En déduire l'inégalité de Hadamard :
  $$\forall M \in \mathscr M_n(\mathbb R), \quad |\det(M)| \leqslant \prod_{j=1}^n \|C_j\| \quad \text{où} \quad \|C_j\| = \sqrt{\sum_{i=1}^n m_{i,j}^2}.$$
  *Dans le cas $M$ est inversible, on pourra considérer $M^{\mathrm T}M$.*

**Énoncé 24 [♦♦◇]** *matrice de Hilbert*
Démontrer que la matrice $A = \left(\dfrac{1}{i + j - 1}\right)_{\substack{1 \leqslant i \leqslant n \\ 1 \leqslant j \leqslant n}}$ est symétrique définie positive. *Remarquer que $\displaystyle\int_0^1 t^{i+j-2}\,\mathrm dt = \frac{1}{i+j-1}$.*

**Énoncé 25 [♦♦◇]** *congruences simultanées et applications*
Soient $A \in \mathscr S_n^{++}(\mathbb R)$ et $B \in \mathscr S_n^+(\mathbb R)$.
- a. Montrer qu'il existe une matrice $\sqrt A$ telle que
  $$\sqrt A \in \mathscr S_n^{++}(\mathbb R) \quad\text{et}\quad \left(\sqrt A\right)^2 = A.$$
- b. Vérifier que
  $$\sqrt A^{-1} B \sqrt A^{-1} \in \mathscr S_n^+(\mathbb R).$$
  En déduire qu'il existe $Q \in GL_n(\mathbb R)$ et $D$ diagonale à coefficients diagonaux positifs telles que
  $$A = QQ^{\mathrm T} \quad\text{et}\quad B = QDQ^{\mathrm T}.$$
- c. Montrer que
  $$\det(A + B) \geqslant \det(A) + \det(B).$$
- d. Montrer que
  $$\sqrt[n]{\det(A+B)} \geqslant \sqrt[n]{\det(A)} + \sqrt[n]{\det(B)}.$$
- e. On suppose de plus que $B \in \mathscr S_n^{++}(\mathbb R)$. Montrer que
  $$A - B \in \mathscr S_n^{++}(\mathbb R) \Longrightarrow B^{-1} - A^{-1} \in \mathscr S_n^{++}(\mathbb R).$$

**Énoncé 26 [♦♦♦]** *décomposition de Cholesky*
Soit $A \in \mathscr M_n(\mathbb R)$. Montrer que
$$A \in \mathscr S_n^{++}(\mathbb R) \iff \exists R \in \mathscr T_n^+(\mathbb R),\ A = R^{\mathrm T}R \text{ et } \operatorname{Sp}(R) \subset \mathbb R_+^\star.$$
*Utiliser la décomposition $QR$ de la racine carrée de $A$.*

---

## Remarques de recopie

- p. 5, titre du §4 : « autodadjoint ».
- p. 7, Exemple 11 : la matrice s'appelle $S$ puis $A$ ($R^2 = A$, valeurs propres de $A$) ; « $\alpha_1 < \dots \alpha_r$ » (un $<$ manque) ; « $Q$ l'unique polynôme de $\mathbb R_{r+1}[X]$. tel que $R(\alpha_i) = \sqrt{\alpha_i}$ » : probablement $Q(\alpha_i) = \sqrt{\alpha_i}$ et $\mathbb R_{r-1}[X]$ ($r$ points d'interpolation).
- p. 7, Énoncé 3 : « Soient $E$ un espace euclidien » ; Énoncé 4 : « autoadjoit ».
- p. 8, Énoncé 8.iv : « un eprojection ».
- p. 10, Énoncé 23.d : « Dans le cas $M$ est inversible » (lire « Dans le cas où »).
