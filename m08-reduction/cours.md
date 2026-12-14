# m08 — Réduction (diagonalisation et trigonalisation)

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Réduction 3/3 — Diagonalisation et trigonalisation », `08_reduction.pdf` (Drive, dossier Cours, id `17OOQMczJTXAkPMQOy9eZ1zwvNY0l-XZH`), 11 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Endomorphismes et matrices trigonalisables (1.1 Définition ; 1.2 Caractérisation à l'aide de polynômes ; 1.3 Trigonalisation précisée et sous-espaces caractéristiques) — 2 Endomorphismes et matrices diagonalisables (2.1 Définitions ; 2.2 Caractérisation géométrique ; 2.3 Caractérisation à l'aide de polynômes ; 2.4 Endomorphisme induit ; 2.5 Une condition suffisante de diagonalisabilité ; 2.6 Pratique de la diagonalisation) — 3 Quelques classiques — 4 Exercices.

Dans tout ce qui suit, $n$ est un entier naturel, $\mathbb K$ est un sous-corps de $\mathbb C$ et $E$ est un $\mathbb K$-espace vectoriel tel que $n = \dim E$. On désignera par $u$ un endomorphisme de $E$ et par $A$ une matrice de $\mathscr M_n(\mathbb K)$.

---

## 1 Endomorphismes et matrices trigonalisables (p. 1)

### 1.1 Définition

**Définition 1 (endomorphismes et matrices trigonalisables)**
1. Un endomorphisme $u \in \mathscr L(E)$ est dit *trigonalisable* s'il existe une base de $E$ dans laquelle la matrice de $u$ est triangulaire.
2. Une matrice $A \in \mathscr M_n(\mathbb K)$ est dite *trigonalisable* si $A$ est semblable à une matrice triangulaire, c'est-à-dire s'il existe $P \in GL_n(\mathbb K)$ et $T$ triangulaire telles que $A = PTP^{-1}$.

**Exemple**
*Toute matrice triangulaire est trigonalisable !* (Car semblable à elle-même.)

**Remarque 1 (dictionnaire endomorphisme/matrice)**
Soit $\mathscr B = (e_1, \dots, e_n)$ une base de $E$ et $A = \operatorname{Mat}_{\mathscr B}(u)$. Alors
$$u \text{ est trigonalisable} \iff A \text{ est trigonalisable.}$$

**Remarque 2 (interprétation géométrique)**
Soit $\mathscr B = (e_1, \dots, e_n)$ une base de $E$. La matrice $T$ de $u$ dans la base $\mathscr B$ est triangulaire (supérieure)
$$T = \begin{pmatrix} t_{1,1} & \dots & t_{1,n} \\ & \ddots & \vdots \\ (0) & & t_{n,n} \end{pmatrix} \qquad \text{(colonnes } u(e_1), \dots, u(e_n) \text{ ; lignes } e_1, \dots, e_n\text{)}$$
si et seulement si les sous-espaces vectoriels suivants sont stables par u :
$$\operatorname{Vect}(e_1), \quad \operatorname{Vect}(e_1, e_2), \quad \dots, \quad \operatorname{Vect}(e_1, \dots, e_n).$$

**Remarque 3 (matrice trigonalisable, valeurs propres, trace et déterminant)** (p. 2)
On suppose que la matrice $A$ est trigonalisable. Soit $P \in GL_n(\mathbb K)$ telle que
$$A = P \begin{pmatrix} \lambda_1 & \dots & \times \\ & \ddots & \vdots \\ (0) & & \lambda_n \end{pmatrix} P^{-1}.$$
Alors
$$\operatorname{tr}(A) = \sum_{k=1}^n \lambda_k \quad \text{(somme des valeurs propres)} \qquad \det(A) = \prod_{k=1}^n \lambda_k \quad \text{(produit des valeurs propres).}$$
Pour tout $Q \in \mathbb K[X]$,
$$Q(A) = P \begin{pmatrix} Q(\lambda_1) & \dots & \times \\ & \ddots & \vdots \\ (0) & & Q(\lambda_n) \end{pmatrix} P^{-1}.$$

### 1.2 Caractérisation à l'aide de polynômes

**Théorème 1 (caractérisations de la trigonalisabilité)**
1. Il y a équivalence entre
   - i) l'endomorphisme $u$ est trigonalisable ;
   - ii) le polynôme caractéristique $\chi_u$ de $u$ est scindé sur $\mathbb K$ ;
   - iii) le polynôme minimal de $u$ est scindé sur $\mathbb K$ ;
   - iv) l'endomorphisme $u$ annule un polynôme scindé sur $\mathbb K$.
2. Il y a équivalence entre
   - i) la matrice $A$ est trigonalisable ;
   - ii) le polynôme caractéristique $\chi_A$ de $A$ est scindé sur $\mathbb K$ ;
   - iii) le polynôme minimal de $A$ est scindé sur $\mathbb K$ ;
   - iv) la matrice $A$ annule un polynôme scindé sur $\mathbb K$.

**Corollaire 2 (toute matrice complexe est trigonalisable)**
Toute endomorphisme d'un $\mathbb C$-espace vectoriel de dimension finie est trigonalisable.
Toute matrice de $\mathscr M_n(\mathbb C)$ est trigonalisable.

*Démonstration.* Les polynômes caractéristiques sont scindés sur $\mathbb C$ en vertu du théorème de D'Alembert-Gauss. ⊠

**Exemple 1 (une trigonalisation explicite)**
*On commence par chercher une famille libre de vecteurs propres. On la complète ensuite en une base.*
Trigonaliser $A = \begin{pmatrix} 0 & 0 & 1 \\ 2 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$.

### 1.3 Trigonalisation précisée et sous-espaces caractéristiques (p. 3)

**Définition/Théorème 3 (sous-espaces caractéristiques)**
Soient $E$ un $\mathbb K$-espace vectoriel de dimension finie égale à $n$, $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.

*Cas d'un endomorphisme.* On suppose que $\chi_u$ est scindé sur $\mathbb K$ :
$$\chi_u(X) = \prod_{k=1}^r (X - \lambda_k)^{m_k}, \quad \lambda_k \text{ deux à deux distincts.}$$
Les *sous-espaces caractéristiques de $u$* sont les
$$N_k := \operatorname{Ker}(u - \lambda_k \operatorname{Id}_E)^{m_k}.$$
On dispose des propriétés suivantes.
$$E = \bigoplus_{k=1}^r N_k \quad\text{et}\quad \dim N_k = m_k.$$
Il existe une base de $E$ dans laquelle la matrice de $u$ est diagonale par blocs
$$\operatorname{Mat}_{\mathscr B}(u) = \begin{pmatrix} T_1 & & (0) \\ & \ddots & \\ (0) & & T_r \end{pmatrix},$$

*Cas d'une matrice.* On suppose que $\chi_A$ est scindé sur $\mathbb K$ :
$$\chi_A(X) = \prod_{k=1}^r (X - \lambda_k)^{m_k}, \quad \lambda_k \text{ deux à deux distincts.}$$
Les *sous-espaces caractéristiques de $A$* sont les
$$N_k := \operatorname{Ker}(A - \lambda_k I_n)^{m_k}.$$
On dispose des propriétés suivantes.
$$\mathbb K^n = \bigoplus_{k=1}^r N_k \quad\text{et}\quad \dim N_k = m_k.$$
La matrice $A$ est semblable à une matrice diagonale par blocs
$$A \underset{\text{sb}}{\sim} \begin{pmatrix} T_1 & & (0) \\ & \ddots & \\ (0) & & T_r \end{pmatrix},$$

où les blocs sont de la forme
$$T_k = \begin{pmatrix} \lambda_k & \times & \dots & \times \\ & \ddots & \ddots & \vdots \\ & & \ddots & \times \\ (0) & & & \lambda_k \end{pmatrix} \in \mathscr M_{m_k}(\mathbb K).$$

---

## 2 Endomorphismes et matrices diagonalisables (p. 3)

### 2.1 Définitions

**Définition 2 (endomorphismes et matrices diagonalisables)**
1. Un endomorphisme $u \in \mathscr L(E)$ est dit *diagonalisable* s'il existe une base de $E$ dans laquelle la matrice de $u$ est diagonale.
2. Une matrice $A \in \mathscr M_n(\mathbb K)$ est dite *diagonalisable* si $A$ est semblable à une matrice diagonale, c'est-à-dire s'il existe $P \in GL_n(\mathbb K)$ et $D$ diagonale telles que $A = PDP^{-1}$.

**Exemple**
*Les matrices diagonales, en particulier la matrice nulle et la matrice identité, sont diagonalisables !*

**Remarque 4 (dictionnaire endomorphisme/matrice)**
Soit $\mathscr B = (e_1, \dots, e_n)$ une base de $E$ et $A = \operatorname{Mat}_{\mathscr B}(u)$. Alors
$$u \text{ est diagonalisable} \iff A \text{ est diagonalisable.}$$

**Remarque 5 (interprétation géométrique)** (p. 4)
Soit $\mathscr B = (e_1, \dots, e_n)$ une base de $E$. La matrice $D$ de $u$ dans la base $\mathscr B$ est diagonale
$$D = \begin{pmatrix} \lambda_1 & & (0) \\ & \ddots & \\ (0) & & \lambda_n \end{pmatrix} \qquad \text{(colonnes } u(e_1), \dots, u(e_n) \text{ ; lignes } e_1, \dots, e_n\text{)}$$
si et seulement si $u(e_j) = \lambda_j e_j$ pour tout $j \in [\![1,n]\!]$, autrement dit si et seulement si la base $\mathscr B$ est constituée de vecteurs propres $e_j$ de $u$. Les coefficients diagonaux $\lambda_j$ sont alors les valeurs propres de $u$.

**Remarque 6 (endomorphisme diagonalisable)**
On suppose $u$ diagonalisable. Soit $\mathscr B = (e_1, \dots, e_n)$ une base de $E$ telle que
$$\operatorname{Mat}_{\mathscr B}(u) = D = \begin{pmatrix} \lambda_1 & & (0) \\ & \ddots & \\ (0) & & \lambda_n \end{pmatrix} \qquad \text{(colonnes } u(e_1), \dots, u(e_n) \text{ ; lignes } e_1, \dots, e_n\text{)}.$$
Soit $Q \in \mathbb K[X]$. La matrice de $Q(u)$ dans la base $\mathscr B$ est
$$\operatorname{Mat}_{\mathscr B}(Q(u)) = Q(D) = \begin{pmatrix} Q(\lambda_1) & & (0) \\ & \ddots & \\ (0) & & Q(\lambda_n) \end{pmatrix} \qquad \text{(colonnes } Q(u)(e_1), \dots, Q(u)(e_n) \text{ ; lignes } e_1, \dots, e_n\text{)}.$$

**Remarque 7 (matrice diagonalisable)**
On suppose $A$ diagonalisable. Soit $P \in GL_n(\mathbb K)$ telle que
$$A = P \begin{pmatrix} \lambda_1 & & (0) \\ & \ddots & \\ (0) & & \lambda_n \end{pmatrix} P^{-1}.$$
Alors pour tout $Q \in \mathbb K[X]$,
$$Q(A) = P \begin{pmatrix} Q(\lambda_1) & & (0) \\ & \ddots & \\ (0) & & Q(\lambda_n) \end{pmatrix} P^{-1}.$$

**Exemple 2 (situations fréquentes)**
- a. Quelles sont les matrices semblables à $\lambda I_n$ ?
- b. Quelles sont les matrices diagonalisables n'admettant qu'une seule valeur propre ?
- c. Quelles sont les matrices nilpotentes diagonalisables ?

### 2.2 Caractérisation géométrique (p. 5)

**Théorème 4 (caractérisation géométrique de la diagonalisabilité)**
1. Il y a équivalence entre
   - i) l'endomorphisme $u$ est diagonalisable ;
   - ii) $\displaystyle\bigoplus_{\lambda \in \operatorname{Sp}(u)} E_\lambda(u) = E$ ;
   - iii) $\displaystyle\sum_{\lambda \in \operatorname{Sp}(u)} \dim E_\lambda(u) = \dim E$.
2. Il y a équivalence entre
   - i) la matrice $A$ est diagonalisable ;
   - ii) $\displaystyle\bigoplus_{\lambda \in \operatorname{Sp}(A)} E_\lambda(A) = \mathbb K^n$ ;
   - iii) $\displaystyle\sum_{\lambda \in \operatorname{Sp}(A)} \dim E_\lambda(A) = n$.

**Exemple 3 (tarte à la crème)**
Soient $E$ un $\mathbb C$-espace vectoriel et $u \in \mathscr L(E)$. Montrer que
$$u \text{ est diagonalisable} \iff u^2 \text{ est diagonalisable et } \operatorname{rg}(u) = \operatorname{rg}\left(u^2\right).$$

### 2.3 Caractérisation à l'aide de polynômes

**Théorème 5 (caractérisations de la diagonalisabilité)**
1. Il y a équivalence entre
   - i) l'endomorphisme $u$ est diagonalisable ;
   - ii) le polynôme caractéristique $\chi_u$ de $u$ est <u>scindé sur $\mathbb K$</u> et
     $$\forall \lambda \in \operatorname{Sp}(u), \quad \dim E_\lambda(u) = m_\lambda \quad \text{(la multiplicité de } \lambda\text{)} \ ;$$
   - iii) le polynôme minimal de $u$ est scindé sur $\mathbb K$ et à racines simples ;
   - iv) l'endomorphisme $u$ admet un polynôme annulateur scindé sur $\mathbb K$ et à racines simples.
2. Il y a équivalence entre
   - i) la matrice $A$ est diagonalisable ;
   - ii) le polynôme caractéristique $\chi_A$ de $A$ est <u>scindé sur $\mathbb K$</u> et
     $$\forall \lambda \in \operatorname{Sp}(A), \quad \dim E_\lambda(A) = m_\lambda \quad \text{(la multiplicité de } \lambda\text{)} \ ;$$
   - iii) le polynôme minimal de $A$ est scindé sur $\mathbb K$ et à racines simples ;
   - iv) la matrice $A$ admet un polynôme annulateur scindé sur $\mathbb K$ et à racines simples.

**Exemples**
- i. *Soit $p$ un projecteur de $E$. Le polynôme $X^2 - X = X(X-1)$ est annulateur de $p$, scindé à racines simples. Donc $p$ est diagonalisable et $\operatorname{Sp}(p) \subset \{0; 1\}$.*
- ii. *Soit $s$ une symétrie de $E$. Le polynôme $X^2 - 1 = (X-1)(X+1)$ est annulateur de $s$, scindé à racines simples. Donc $s$ est diagonalisable et $\operatorname{Sp}(s) \subset \{-1; 1\}$.*

**Exemple 4 (utilisation d'un polynôme annulateur)** (p. 6)
Soit $A \in \mathscr M_n(\mathbb K)$. On définit l'endomorphisme $u$ de $\mathscr M_n(\mathbb K)$ par
$$u : \begin{array}{ccc} \mathscr M_n(\mathbb K) & \longrightarrow & \mathscr M_n(\mathbb K) \\ M & \longmapsto & AM \end{array}.$$
Montrer que la matrice $A$ est diagonalisable si et seulement si l'endomorphisme $u$ est diagonalisable.

### 2.4 Endomorphisme induit

**Proposition 6 (endomorphisme induit)**
Soient $u \in \mathscr L(E)$, $F$ un sous-espace vectoriel de $E$ stable par $u$ et $\widetilde u$ l'endomorphisme de $F$ induit par $u$. Alors
1. $\mu_{\widetilde u}$ divise $\mu_u$.
2. Si $u$ est diagonalisable alors $\widetilde u$ est diagonalisable.

### 2.5 Une condition suffisante de diagonalisabilité

**Proposition 7 (condition suffisante mais NON NÉCESSAIRE de diagonalisabilité)**
Soient $u \in \mathscr L(E)$ et $A \in \mathscr M_n(\mathbb K)$.
1. Si $u$ admet $n$ $(= \dim E)$ valeurs propres distinctes alors $u$ est diagonalisable et ses sous-espaces propres sont des droites vectorielles.
2. Si $\chi_u$ est scindé à racines simples alors $u$ est diagonalisable et ses sous-espaces propres sont des droites vectorielles.
3. Si $A$ admet $n$ valeurs propres distinctes alors $A$ est diagonalisable et ses sous-espaces propres sont des droites vectorielles.
4. Si $\chi_A$ est scindé à racines simples alors $u$ est diagonalisable et ses sous-espaces propres sont des droites vectorielles.

**Exemple 5 (une étude immédiate !)**
Soit $A = \begin{pmatrix} 1 & \pi & e \\ 0 & 2 & \sqrt2 \\ 0 & 0 & 3 \end{pmatrix}$. Comme $A$ est triangulaire, ses valeurs propres se lisent sur sa diagonale. La matrice $A$ admet $3$ valeurs propres distinctes : $\operatorname{Sp}(A) = \{1; 2; 3\}$. Donc $A$ est diagonalisable : il existe $P \in GL_3(\mathbb R)$ telle que
$$A = P \begin{pmatrix} 1 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{pmatrix} P^{-1}.$$

### 2.6 Pratique de la diagonalisation (p. 7)

**Méthode 8 (diagonalisation explicite)**
Soit $A$ une matrice carrée. Pour diagonaliser explicitement $A$ :
1. Calculer et <u>factoriser le polynôme caractéristique</u> $\chi_A$. *Tenter de faire apparaître un facteur commun sur une rangée par opérations élémentaires.*
2. - Si $\chi_A$ n'est pas scindé, $A$ n'est pas diagonalisable, c'est la fin de l'étude.
   - <u>Si $\chi_A$ est scindé, on poursuit les calculs.</u>
   *Si $\chi_A$ est scindé à racines simples, on sait dès cette étape que $A$ est diagonalisable et que ses sous-espaces propres sont des droites.*
3. Pour chaque valeur propre $\lambda$, vérifier si <u>$\dim E_\lambda = m_\lambda$</u> pour tout $\lambda \in \operatorname{Sp}(A)$.
   - Le calcul de la dimension est accéléré par <u>$\dim E_\lambda = n - \operatorname{rg}(A - \lambda I_n)$</u>.
   - Sinon on veut <u>une base de $E_\lambda$</u>, on résout le système $AX = \lambda X$.

   Si <u>$\dim E_\lambda = m_\lambda$ pour tout $\lambda \in \operatorname{Sp}(A)$</u>, $A$ est diagonalisable.
4. Dans ce cas, les bases obtenues donnent une base de vecteurs propres de $A$. On écrit la <u>matrice de passage</u> $P$ de la base canonique à cette base de vecteurs propres. On sait alors que
   $$A = P \begin{pmatrix} \lambda_1 & & (0) \\ & \ddots & \\ (0) & & \lambda_n \end{pmatrix} P^{-1}.$$

**Exemple 6 (diagonalisabilité et diagonalisation)**
- a. $A = \begin{pmatrix} 0 & 0 & 1 \\ 2 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$
- b. $B = \begin{pmatrix} 2 & -2 & 1 \\ 2 & -3 & 2 \\ -1 & 2 & 0 \end{pmatrix}$
- c. $C = \begin{pmatrix} 1 & 2 & 0 \\ 2 & 4 & 0 \\ -4 & 8 & 3 \end{pmatrix}$

**Exemple 7 (sur feuille pour demain)**
- a. Montrer sans calculer les sous-espaces propres que $A := \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 2 \\ 0 & 0 & 1 \end{pmatrix}$ n'est pas diagonalisable.
- b. Montrer que $B := \begin{pmatrix} 3 & -3 & 2 \\ -1 & 5 & -2 \\ -1 & 3 & 0 \end{pmatrix}$ est diagonalisable et la diagonaliser explicitement.

**Exemple 8 (utiliser le rang)**
Soient $\lambda, \mu, a, b, c, d, e, f \in \mathbb K$ tels que $\lambda \neq \mu$. CNS de diagonalisabilité de
$$A = \begin{pmatrix} \lambda & a & b & c \\ 0 & \lambda & d & e \\ 0 & 0 & \mu & f \\ 0 & 0 & 0 & \mu \end{pmatrix}.$$

---

## 3 Quelques classiques (p. 8)

**Exemple 9 (diagonalisabilité simultanée)**
Soient $u$ et $v$ deux endomorphismes diagonalisables de $E$ tels que $u \circ v = v \circ u$.
Montrer qu'il existe une base commune de diagonalisation de $u$ et de $v$.

**Exemple 10 (déterminant circulant)**
Soit $a_0, \dots, a_{n-1} \in \mathbb C$. On définit $A := \begin{pmatrix} a_0 & a_1 & \dots & a_{n-1} \\ a_{n-1} & a_0 & \dots & a_{n-2} \\ \vdots & \ddots & \ddots & \vdots \\ a_1 & \dots & a_{n-1} & a_0 \end{pmatrix}$.
- a. Exprimer $A$ comme un polynôme en la matrice $J := \begin{pmatrix} 0 & 1 & & (0) \\ \vdots & \ddots & \ddots & \\ 0 & & \ddots & 1 \\ 1 & 0 & \dots & 0 \end{pmatrix}$.
- b. Diagonaliser $J$ puis $A$. En déduire la valeur de $\det(A)$.

**Exemple 11 (décomposition de Dunford)**
Soit $E$ un $\mathbb C$-espace vectoriel de dimension finie. Soit $u \in \mathscr L(E)$.
- a. Montrer qu'il existe $d, n \in \mathscr L(E)$ tels que $u = d + n$, $d$ est diagonalisable, $n$ est nilpotent et $d \circ n = n \circ d$.
- b. Soit $\lambda$ une valeur propre de $u$ et $N_\lambda$ le sous-espace caractéristique associé. Montrer que $N_\lambda$ est stable par $d$ et par $n$. On note $d_\lambda$ et $n_\lambda$ les endomorphismes induits par $d$ et $n$ sur $N_\lambda$.
- c. Montrer que $d_\lambda - \lambda \operatorname{Id}_{N_\lambda}$ est nilpotent. Conclure que $d$ et $n$ sont uniques.

---

## 4 Exercices (p. 8–11)

**Énoncé 1 [♦♦◇]** *caractéristaion des matrices nilpotentes*
Soit $A \in \mathscr M_n(\mathbb C)$. Montrer que $A$ est nilpotente si et seulement si
$$\forall k \in [\![1,n]\!], \quad \operatorname{tr}\left(A^k\right) = 0.$$

**Énoncé 2 [♦♦◇]** *supplémentaire d'un sous-espace caractéristique*
Soient $E$ un espace vectoriel de dimension finie, $u \in \mathscr L(E)$ et $\lambda$ une valeur propre de $u$ de multiplicité $m$.
- a. Montrer que
  $$E = \operatorname{Ker}(u - \lambda \operatorname{Id})^m \oplus \operatorname{Im}(u - \lambda \operatorname{Id})^m.$$
- b. Montrer que
  $$\dim E_\lambda(u) = m \iff E = E_\lambda(u) \oplus \operatorname{Im}(u - \lambda \operatorname{Id}).$$

**Énoncé 3 [♦♦♦]** *théorème de Kronecker*
Soit $P \in \mathbb Z[X]$ unitaire de degré $n$. On suppose que les racines complexes de $P$ sont non nulles et de module $\leqslant 1$. On veut montrer que ces racines sont des racines de l'unité.
On décompose $P$ en produit d'irréductibles dans $\mathbb C[X]$ :
$$P = \prod_{r=1}^n (X - \lambda_r).$$
- a. Pour $k \in \mathbb N^\star$, on définit (p. 9)
  $$P_k = \prod_{r=1}^n \left(X - \lambda_r^k\right).$$
  Montrer que $P_k \in \mathbb Z[X]$. *Trigonaliser la matrice compagnon de $P$.*
- b. Montrer que $\left\{ P_k \;\middle|\; k \in \mathbb N^\star \right\}$ est un ensemble fini.
- c. Conclure.

**Énoncé 4 [♦♦♦]** *trigonalisation simultanée*
Soient $E$ un espace vectoriel de dimension finie et $(u_i)_{i \in I}$ une famille d'endomorphismes trigonalisables de $E$ qui commutent deux à deux. Montrer qu'il existe une base commune de trigonalisation. *On pourra raisonner par récurrence sur la dimension de $E$.*

**Énoncé 5 [◇◇◇]** *diagonalisations*
Diagonalisation, polynôme minimal, calcul des puissances…
- a. $A = \begin{pmatrix} 0 & 3 & 2 \\ -2 & 5 & 2 \\ 2 & -3 & 0 \end{pmatrix}$
- b. $B = \begin{pmatrix} 1 & 2 & -2 \\ 2 & 1 & -2 \\ 2 & 2 & -3 \end{pmatrix}$.

**Énoncé 6 [♦◇◇]** *une diagonalisation*
Soit $A = \begin{pmatrix} 1 & 0 & 2 \\ 1 & 1 & 1 \\ -1 & 0 & -2 \end{pmatrix}$. Diagonaliser $A$. Soit $(\alpha, \beta, \gamma) \in \mathbb R^3$. Diagonaliser la matrice $\alpha I_3 + \beta A + \gamma A^2$.

**Énoncé 7 [♦◇◇]** *CNS de diagonalisabilité*
CNS sur $(a,b,c,d)$ pour que la matrice $\begin{pmatrix} 1 & a & b \\ 0 & 2 & c \\ 0 & 0 & d \end{pmatrix}$ soit diagonalisable ? Le cas échéant, la diagonaliser.

**Énoncé 8 [♦◇◇]** *utilisation d'un polynôme annulateur*
Soit $A \in \mathscr M_6(\mathbb R)$ inversible telle que $A^3 - 3A^2 + 2A = 0$ et $\operatorname{tr}(A) = 8$.
- a. Montrer que $A$ est diagonalisable.
- b. Que peut-on dire des valeurs propres de $A$ ?
- c. Donner une matrice diagonale semblable à $A$.
- d. Déterminer l'ensemble des polynômes annulateurs de $A$.

**Énoncé 9 [♦◇◇]** *racines carrées d'un endomorphisme diagonalisable à valeurs propres simples*
Soient $E$ un $\mathbb C$-ev de dimension finie $n \geqslant 1$ et $u \in \mathscr L(E)$ un endomorphisme ayant $n$ valeurs propres distinctes.
- a. Que peut-on dire de $u$ ?
- b. Montrer que si $g \in \mathscr L(E)$ est solution de l'équation $(E)$ $g^2 = u$, alors tout vecteur propre de $u$ est aussi vecteur propre de $g$.
- c. Combien l'équation $(E)$ admet-elle de solutions ?

**Énoncé 10 [♦◇◇]** *CNS de diagonalisabilité*
Soit $u$ un endomorphisme de l'espace vectoriel de dimension finie $E$. Montrer que $u$ est diagonalisable si et seulement si $\operatorname{Ker} u \cap \operatorname{Im} u = \{0\}$ et l'endomorphisme de $\operatorname{Im} u$ induit par $u$ est diagonalisable.

**Énoncé 11 [♦◇◇]** *polynôme annulateur et trace*
Déterminer les matrices $M \in \mathscr M_n(\mathbb C)$ telles que $\operatorname{tr}(M) = 0$ et $M(M - I_n)(M - 2I_n) = 0$.

**Énoncé 12 [♦♦◇]** *polynôme annulateur et trace*
Déterminer les matrices $M \in \mathscr M_n(\mathbb C)$ telles que $\operatorname{tr}(M) = n$ et $M^n = I_n$.

**Énoncé 13 [♦♦◇]** *commutant d'un endomorphisme diagonalisable*
Si $u$ est un endomorphisme diagonalisable et $\mathscr C(u) = \{v \in \mathscr L(E) \mid u \circ v = v \circ u\}$, montrer que
$$\dim \mathscr C(u) = \sum_{\lambda \in \operatorname{Sp}(u)} m_\lambda^2,$$
où $m_\lambda$ est la multiplicité de la valeur propre $\lambda$.

**Énoncé 14 [♦♦◇]** *étude d'une diagonalisabilité* (p. 10)
- a. Soit $(a,b,c) \in \left(\mathbb C^\star\right)^3$. Montrer que la matrice $A = \begin{pmatrix} 0 & a & b \\ 1/a & 0 & c \\ 1/b & 1/c & 0 \end{pmatrix}$ est diagonalisable.
- b. Si $(a,b,c) \in \left(\mathbb R^\star\right)^3$, étudier la diagonalisabilité de $A$ dans $\mathscr M_3(\mathbb R)$.

**Énoncé 15 [♦♦◇]** *blocs*
Soit $A \in \mathscr M_n(\mathbb C)$. On pose
$$B = \left(\begin{array}{c|c} 0_n & A \\ \hline I_n & 0_n \end{array}\right).$$
Déterminer les valeurs propres de $B$ et la dimension de ses sous-espaces propres en fonction de ceux de $A$. CNS pour que $B$ sot diagonalisable ?

**Énoncé 16 [♦♦◇]** *caractérisation des endomorphismes cycliques parmi les endomorphismes diagonalisables*
Soient $E$ un $\mathbb C$-ev de dimension finie, $u \in \mathscr L(E)$ diagonalisable, $\chi_u$ son polynôme caractéristique, $e = (e_1, \dots, e_n)$ une base de vecteurs propres de $u$.
- a. Montrer que $\chi_u(u) = 0$ sans utiliser le théorème de Cayley-Hamilton.
- b. Soit $x = \displaystyle\sum_{i=1}^n x_i e_i$ un vecteur de $E$. Calculer $\det_e\left(x, u(x), \dots, u^{n-1}(x)\right)$.
- c. Montrer que les valeurs propres de $u$ sont simples si et seulement si on peut trouver $x \in E$ tel que $\left(x, u(x), \dots, u^{n-1}(x)\right)$ soit une base de $E$.

**Énoncé 17 [♦♦◇]** *projecteurs spectraux*
Soient $u$ un endomorphisme diagonalisable de $E$ et $\lambda_1, \dots, \lambda_r$ les valeurs propres (deux à deux distinctes) de $u$ :
$$E = E_{\lambda_1}(u) \oplus \dots \oplus E_{\lambda_r}(u).$$
On note $p_1, \dots, p_r$ les projecteurs associés à cette décomposition en somme directe.
- a. Montrer que
  $$\forall k \in \mathbb N, \quad u^k = \sum_{i=1}^r \lambda_i^k p_i.$$
- b. Montrer que $p_i \in \mathbb K[u]$.

**Énoncé 18 [♦♦◇]** *utilisation d'un polynôme annulateur*
Soient $E$ un espace vectoriel de dimension finie et $s$ une symétrie vectorielle de $E$. Pour $u \in \mathscr L(E)$ on pose $\varphi(u) = \dfrac12(s \circ u + u \circ s)$.
- a. Montrer que $\varphi$ est un endomorphisme de $\mathscr L(E)$.
- b. Calculer $\varphi^3$ et en déduire un polynôme annulateur de $\varphi$.
- c. L'endomorphisme $\varphi$ est-il diagonalisable ?

**Énoncé 19 [♦♦◇]** *$n$ valeurs propres distinctes et commutant*
Soient $M \in \mathscr M_n(\mathbb R)$ diagonalisable et $\mathscr C(M) = \{A \in \mathscr M_n(\mathbb R) \mid AM = MA\}$. Montrer l'équivalence entre les propriétés suivantes.
- i) $M$ admet $n$ valeurs propres distinctes.
- ii) $\forall A \in \mathscr C(M)\ \exists P \in \mathbb R[X],\ A = P(M)$.
- iii) $\forall (A,B) \in \mathscr C(M),\ AB = BA$.

**Énoncé 20 [♦♦◇]** *utilisation d'une réduction*
Soit $A \in \mathscr M_n(\mathbb R)$ telle que $A^3 = A + I_n$. Montrer que $A$ est inversible, puis que $\det(A) > 0$.

**Énoncé 21 [♦♦◇]** *diagonalisabilité*
Soient $A, P, Q \in \mathscr M_n(\mathbb K)$ et $\lambda, \mu \in \mathbb K$ tels que
$$\begin{gathered} A = \lambda P + \mu Q \\ A^2 = \lambda^2 P + \mu^2 Q \\ A^3 = \lambda^3 P + \mu^3 Q \\ (\lambda, \mu) \neq (0,0). \end{gathered}$$
Montrer que $A$ est diagonalisable.

**Énoncé 22 [♦♦◇]** *dimension et trace* (p. 11)
Soient $A \in \mathscr M_n(\mathbb C)$ et $p \in \mathbb N^\star$ tels que $A^p = I_n$.
Montrer que $\dim \operatorname{Ker}(A - I_n) = \dfrac1p \displaystyle\sum_{k=0}^{p-1} \operatorname{tr}\left(A^k\right)$.

**Énoncé 23 [♦♦◇]** *utilisation d'une diagonalisation*
Soit $A \in \mathscr M_n(\mathbb R)$ telle que $A^3 + A^2 + A = 0$. Montrer que le rang de $A$ est pair.

**Énoncé 24 [♦♦◇]** *sous-groupe fini de $GL_n(\mathbb C)$*
Montrer qu'une matrice $A$ est élément d'un sous-groupe fini de $GL_n(\mathbb C)$ si et seulement si $A$ est diagonalisable et ses valeurs propres sont des racines de l'unité.

**Énoncé 25 [♦♦◇]** *tarte à la crème !*
Soient $A, B \in \mathscr M_n(\mathbb C)$ telles que $AB = BA$ et $M = \begin{pmatrix} A & B \\ 0 & A \end{pmatrix}$.
- a. Si $P \in \mathbb C[X]$, calculer $P(M)$.
- b. Montrer que $M$ est diagonalisable si et seulement si $B = 0$ et $A$ est diagonalisable.

**Énoncé 26 [♦♦◇]** *diagonalisabilité*
Soient $f, g, h_1, h_2$ des endomorphismes d'un $\mathbb C$-espace vectoriel de dimension finie tels que
$$\operatorname{Ker}(h_1) \cap \operatorname{Ker}(h_2) = \{0\}, \quad f \circ h_1 = h_1 \circ g \quad\text{et}\quad f \circ h_2 = h_2 \circ g.$$
- a. Si $f$ est diagonalisable, montrer que $g$ est diagonalisable.
- b. Si $g$ est diagonalisable à valeurs propres simples, montrer que $f$ est diagonalisable.
- c. Si $\dim E \geqslant 2$, donner un exemple avec $g$ diagonalisable et $f$ non diagonalisable.

**Énoncé 27 [♦♦◇]** *$M \mapsto AM - MB$*
Si $A, B \in \mathscr M_n(C)$, on définit l'endomorphisme $\varphi_{A,B}$ de $\mathscr M_n(\mathbb C)$ par $\varphi_{A,B} : M \mapsto AM - MB$.
- a. Si $A$ et $B$ sont diagonalisables, montrer que $G_A : M \mapsto AM$ et $D_B : M \mapsto MB$ sont deux endomorphismes diagonalisables de $\mathscr M_n(\mathbb C)$ qui commutent. En déduire que $\varphi_{A,B}$ est diagonalisable.
- b. Soient $P, Q \in GL_n(\mathbb C)$ et $\psi : M \mapsto P^{-1}MQ$. Vérifier que $\psi$ est un automorphisme de $\mathscr M_n(\mathbb C)$ et simplifier $\psi \circ \varphi_{A,B} \circ \psi^{-1}$.
  Si $A$ et $B$ sont diagonalisables, retrouver que $\varphi_{A,B}$ est diagonalisable.
- c. Soient $X$ un vecteur propre de $A$ et $Y$ un vecteur propre de $B^{\mathrm T}$. Vérifier que $XY^{\mathrm T}$ est un vecteur propre de $\varphi_{A,B}$.
  Si $A$ et $B$ sont diagonalisables, retrouver que $\varphi_{A,B}$ est diagonalisable.
- d. On suppose que $M$ est un vecteur propre de $\varphi_{A,B}$ et $X$ un vecteur propre de $B$. Montrer que $MX = 0$ ou $MX$ est un vecteur propre de $A$.
- e. Si $\varphi_{A,B}$ est diagonalisable, montrer que $A$ et $B$ sont diagonalisables.

**Énoncé 28 [♦♦♦]** *CNS de diagonalisabilité*
Soient $E$ un espace vectoriel de dimension finie et $u \in \mathscr L(E)$. Montrer que $u$ est diagonalisable si et seulement si tout sous-espace de $E$ admet un supplémentaire stable par $u$.

**Énoncé 29 [♦♦♦]** *CNS de diagonalisabilité*
Soit $A \in GL_n(\mathbb R)$. Montrer que $A$ est diagonalisable sissi $A - A^{-1}$ est diagonalisable.

**Énoncé 30 [♦♦♦]** *CNS de diagonalisabilité*
Soient $E$ un $\mathbb R$-espace vectoriel de dimension $n$ et $f$ un endomorphisme de $E$. Montrer que $f$ est diagonalisable si et seulement s'il existe $n$ hyperplans $H_1, \dots, H_n$ de $E$ stables par $f$ tels que $H_1 \cap \dots \cap H_n = \{0\}$.

**Énoncé 31 [♦♦♦]** *diagonalisabilité*
Soient $A \in \mathscr M_n(\mathbb C)$ et $P \in \mathbb C[X]$ tels que $P(A)$ est diagonalisable et $P'(A)$ est inversible. Montrer que $A$ est diagonalisable.

**Énoncé 32 [♦♦♦]** *sans polynôme caractéristique*
Soient $n \in \mathbb N$ et
$$u : \begin{array}{ccc} \mathbb R_n[X] & \longrightarrow & \mathbb R_n[X] \\ P & \longmapsto & \left(1 - X^2\right)P' + nXP \end{array}.$$
Montrer que $u$ est un endomorphisme diagonalisable de $\mathbb R_n[X]$.

**Énoncé 33 [♦♦♦]** *diagonalisation simultanée*
Soient $E$ un espace vectoriel de dimension finie et $(u_i)_{i \in I}$ une famille d'endomorphismes diagonalisables de $E$ qui commutent deux à deux. Montrer qu'il existe une base commune de diagonalisation. *On pourra raisonner par récurrence sur la dimension de $E$.*

---

## Remarques de recopie

- p. 2, Corollaire 2 : « Toute endomorphisme » (lire « Tout »).
- p. 6, Proposition 7.4 : « Si $\chi_A$ est scindé à racines simples alors $u$ est diagonalisable » (lire « $A$ est diagonalisable »).
- p. 8, Énoncé 1 : « caractéristaion ».
- p. 10, Énoncé 15 : « sot diagonalisable » (lire « soit ») ; Énoncé 19.iii : $\forall (A,B) \in \mathscr C(M)$ (probablement $\mathscr C(M)^2$).
- p. 11, Énoncé 27 : $\mathscr M_n(C)$ (lire $\mathscr M_n(\mathbb C)$).
