# m04 — Algèbre linéaire

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Compléments d'algèbre 2/5 — Algèbre linéaire », `04_alglin.pdf` (Drive, dossier Cours, id `1m7KP0GWMOfU_E0Ndl3MJ48Ockj8auWsJ`), 12 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Espace vectoriel — 2 Somme d'un nombre fini de sous-espaces vectoriels (2.1 Somme de sous-espaces vectoriels ; 2.2 Somme directe de sous-espaces vectoriels ; 2.3 Dimension d'une somme ; 2.4 Détermination d'une application linéaire) — 3 Matrices par blocs (3.1 Blocs et opérations ; 3.2 Blocs et déterminant) — 4 Sous-espace stable par un endomorphisme — 5 Algèbres — 6 Exercices.

---

## 1 Espace vectoriel (p. 1)

**Définition 1 ($\mathbb K$-espace vectoriel)**
Soit $\mathbb K$ un corps quelconque.
Un *$\mathbb K$-espace vectoriel* est un ensemble $E$ muni d'une addition interne $+ : E \times E \to E$ et d'une multiplication externe par les scalaires $\cdot : \mathbb K \times E \to E$ telles que pour tous $(x,y) \in E^2$ et $(\lambda, \mu) \in \mathbb K^2$,
- $(E, +)$ est un groupe abélien ;
- $\lambda \cdot (x + y) = (\lambda \cdot x) + (\lambda \cdot y)$ ;
- $(\lambda + \mu) \cdot x = (\lambda \cdot x) + (\mu \cdot x)$ et $(\lambda\mu) \cdot x = \lambda \cdot (\mu \cdot x)$ ;
- $1_{\mathbb K} \cdot x = x$.

**Remarque**
*Tout le cours d'algèbre linéaire de première année développé pour $\mathbb K = \mathbb R$ ou $\mathbb K = \mathbb C$ se généralise tel quel (a).*
(a) avec un léger bémol pour la caractérisation des symétries vectorielles comme endomorphismes involutifs.

---

## 2 Somme d'un nombre fini de sous-espaces vectoriels (p. 1)

Dans ce qui suit, $\mathbb K$ est un corps est $E$ est un $\mathbb K$-espace vectoriel.

### 2.1 Somme de sous-espaces vectoriels

**Définition 2 (somme de 2 sous-espaces vectoriels)**
Soient $F_1, \dots, F_p$ des sous-espaces vectoriels de $E$. La *somme* des sous-espaces vectoriels $F_1, \dots F_p$ est
$$F_1 + \dots + F_p := \left\{ x_1 + \dots + x_p \;\middle|\; (x_1, \dots, x_p) \in F_1 \times \dots \times F_p \right\}.$$

**Proposition 1 (somme de $p$ sous-espaces vectoriels)**
Soient $F_1, \dots, F_p$ des sous-espaces vectoriels de $E$.
1. La somme $F_1 + \dots + F_p$ est un sous-espace vectoriel de $E$ contenant chacun des $F_i$.
2. Si $G$ est sous-espace vectoriel contenant chacun des $F_i$ alors $F_1 + \dots + F_p \subset G$.

**Exemple** (p. 2)
*Soient $e_1, \dots, e_p$ des vecteurs de $E$. Alors*
$$\operatorname{Vect}(e_1, \dots, e_p) = \operatorname{Vect}(e_1) + \dots + \operatorname{Vect}(e_p).$$
*En effet, $\operatorname{Vect}(e_i) = \{\lambda e_i \mid \lambda \in \mathbb K\}$ de sorte que*
$$\operatorname{Vect}(e_1) + \dots + \operatorname{Vect}(e_p) = \left\{ \lambda_1 e_1 + \dots + \lambda_p e_p \;\middle|\; \lambda_1, \dots, \lambda_p \in \mathbb K \right\} = \operatorname{Vect}(e_1, \dots, e_p).$$

**Exemple 1**
Montrer que $F_1 + \dots + F_p = \operatorname{Vect}(F_1 \cup \dots \cup F_p)$.

### 2.2 Somme directe de sous-espaces vectoriels

**Définition 3 (somme directe de $p$ sous-espaces vectoriels)**
Soient $F_1, \dots, F_p$ des sous-espaces vectoriels de $E$.
Les sous-espaces vectoriels $F_1, \dots, F_p$ sont *en somme directe* si tout vecteur $x$ de $F_1 + \dots + F_p$ se décompose de façon unique sous la forme $x = x_1 + \dots + x_p$ avec $x_i \in F_i$.
Dans ce cas et dans ce cas seulement, on note
$$F_1 \oplus \dots \oplus F_p := F_1 + \dots + F_p.$$

**Proposition 2 (caractérisation d'une somme directe dans le cas général)**
Les sous-espaces vectoriels $F_1, \dots, F_p$ sont en somme directe si et seulement si
$$\forall (x_1, \dots, x_p) \in F_1 \times \dots \times F_p \quad : \quad \boxed{x_1 + \dots + x_p = 0_E \Longrightarrow (x_1, \dots, x_p) = (0_E, \dots, 0_E)}.$$

**Exemple**
*Soit $(e_1, \dots, e_p)$ une base de $E$. Alors*
$$E = \operatorname{Vect}(e_1) \oplus \dots \oplus \operatorname{Vect}(e_p).$$
*En effet, la somme est égale à $E$ car la famille $(e_1, \dots, e_p)$ est génératrice de $E$. Reste à vérifier le caractère direct de la somme. Soit $(x_1, \dots, x_p) \in \operatorname{Vect}(e_1) \times \dots \times \operatorname{Vect}(e_p)$ tel que $x_1 + \dots + x_p = 0_E$. En notant $x_i = \lambda_i e_i$, $\lambda_i \in \mathbb K$, on obtient $\lambda_1 e_1 + \dots + \lambda_p e_p = 0_E$. Par liberté de $(e_1, \dots, e_p)$, il vient $\lambda_i = 0_{\mathbb K}$ pour tout $i \in [\![1,p]\!]$, puis $x_i = 0_E$.*

**Remarques**
- i. *Contrairement au cas de $2$ sous-espaces vectoriels, on ne dispose pas de caractérisation <u>pratique</u> en terme d'intersection du caractère direct d'une somme.*
- ii. *Soient $F_1, \dots, F_p$ des sous-espaces vectoriels de $E$ en somme directe. Toute sous-famille de $F_1, \dots, F_p$ est en somme directe. Si $r \in [\![1,p]\!]$ alors $\bigoplus_{i=1}^r F_i$ et $\bigoplus_{i=r+1}^p F_i$ sont en somme directe et*
  $$\left(\bigoplus_{i=1}^r F_i\right) \oplus \left(\bigoplus_{i=r+1}^p F_i\right) = \bigoplus_{i=1}^p F_i.$$
- iii. *Attention : Si les sous-espaces vectoriels $F_1, \dots, F_p$ sont en somme directe deux à deux, ils ne sont pas forcément en somme directe dans leur ensemble.* Dans un plan, considérons trois vecteurs $e_1, e_2, e_3$ deux à deux non colinéaires. Alors $\operatorname{Vect}(e_1), \operatorname{Vect}(e_2), \operatorname{Vect}(e_3)$ sont deux à deux en somme directe car $\operatorname{Vect}(e_i) \cap \operatorname{Vect}(e_j) = \{0\}$ si $i \neq j$. Mais $\operatorname{Vect}(e_1), \operatorname{Vect}(e_2), \operatorname{Vect}(e_3)$ ne sont pas en somme directe puisque la famille $(e_1, e_2, e_3)$ est liée. (p. 3)

### 2.3 Dimension d'une somme (p. 3)

**Théorème 3 (somme de $p$ sous-espaces vectoriels de dimension finie)**
Soient $F_1, \dots, F_p$ des sous-espaces vectoriels de dimensions finies de $E$.
1. Le sous-espace vectoriel $F_1 + \dots + F_p$ est de dimension finie et
   $$\dim \sum_{i=1}^p F_i \leqslant \sum_{i=1}^p \dim F_i.$$
2. S'il y a égalité alors $F_1, \dots, F_p$ sont en somme directe.
3. Si $F_1, \dots, F_p$ sont en somme directe alors il y a égalité :
   $$\dim \bigoplus_{i=1}^p F_i = \sum_{i=1}^p \dim F_i.$$

**Proposition 4 (base adaptée à une somme directe)**
Soient $F_1, \dots, F_p$ des sous-espaces vectoriels de $E$ en somme directe. Pour chaque $i \in [\![1,p]\!]$, soit $\mathscr B_i$ une base de $F_i$. La concaténation $\mathscr B_1 \cup \dots \cup \mathscr B_p$ est alors une base de la somme directe $F_1 \oplus \dots \oplus F_p$. On l'appelle *une base adaptée à la somme directe.*

*Démonstration.* Le résultat est connu dans le cas $p = 2$. Le cas général résulte d'une récurrence immédiate sur $p$. ⊠

### 2.4 Détermination d'une application linéaire

**Définition 4 (projecteurs associés à une décomposition de $E$ en somme directe)**
Soient $E_1, \dots, E_r$ des sous-espaces vectoriels de $E$ tels que
$$E = E_1 \oplus \dots \oplus E_r.$$
- Pour $i \in [\![1,r]\!]$ on définit le projecteur $p_i$ sur $E_i$ de direction $\displaystyle\bigoplus_{\substack{j=1 \\ j \neq i}}^r E_j$. Les $p_i$ sont appelés les *projecteurs associés à la décomposition de $E$ en somme directe.*
- Si $x \in E$ se décompose en
  $$x = \underbrace{x_1}_{\in E_1} + \dots + \underbrace{x_r}_{\in E_r}$$
  alors
  $$p_i(x) = x_i.$$

Naturellement,
$$p_i \circ p_j = 0 \quad \text{si } i \neq j \qquad\qquad p_1 + \dots + p_r = \operatorname{Id}_E.$$

**Proposition 5 (détermination par une décomposition de $E$ en somme directe)** (p. 4)
Soient $E_1, \dots, E_r$ des sous-espaces vectoriels de $E$ tels que
$$E = \bigoplus_{i=1}^r E_i.$$
Pour chaque $i \in [\![1,r]\!]$, soit $u_i \in \mathscr L(E_i, F)$.
Il existe une unique application linéaire $u \in \mathscr L(E,F)$ telle que
$$\forall i \in [\![1,r]\!], \quad u|_{E_i} = u_i.$$

---

## 3 Matrices par blocs (p. 4)

### 3.1 Blocs et opérations

**Définition 5 (matrice définie par blocs)**
Soient $A \in \mathscr M_{n,p}(\mathbb K)$, $B \in \mathscr M_{n,q}(\mathbb K)$, $C \in \mathscr M_{r,p}(\mathbb K)$ et $D \in \mathscr M_{r,q}(\mathbb K)$.
On peut alors définir *par blocs* la matrice $M \in \mathscr M_{n+r,p+q}(\mathbb K)$ ainsi
$$M = \left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right).$$
(Les coefficients de $M$ reprennent les coefficients de chaque bloc.)

**Exemple**
*Si $A = \begin{pmatrix} 4 & 5 \\ 3 & 4 \end{pmatrix}$, $B = \begin{pmatrix} 6 & 7 \\ 5 & 6 \end{pmatrix}$, $C = \begin{pmatrix} 2 & 3 \\ 1 & 2 \end{pmatrix}$ et $D = \begin{pmatrix} 4 & 5 \\ 3 & 4 \end{pmatrix}$, alors* $\left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right) = \begin{pmatrix} 4 & 5 & 6 & 7 \\ 3 & 4 & 5 & 6 \\ 2 & 3 & 4 & 5 \\ 1 & 2 & 3 & 4 \end{pmatrix}$.

**Proposition 6 (transposée et combinaison linéaire)**
Soient $A \in \mathscr M_{n,p}(\mathbb K)$, $B \in \mathscr M_{n,q}(\mathbb K)$, $C \in \mathscr M_{r,p}(\mathbb K)$ et $D \in \mathscr M_{r,q}(\mathbb K)$.
Soient $A' \in \mathscr M_{n,p}(\mathbb K)$, $B' \in \mathscr M_{n,q}(\mathbb K)$, $C' \in \mathscr M_{r,p}(\mathbb K)$ et $D' \in \mathscr M_{r,q}(\mathbb K)$.
Soient $\lambda, \lambda' \in \mathbb K$.
1. *transposée*
   $$\left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right)^{\mathrm T} = \left(\begin{array}{c|c} A^{\mathrm T} & C^{\mathrm T} \\ \hline B^{\mathrm T} & D^{\mathrm T} \end{array}\right).$$
2. *combinaison linéaire*
   $$\lambda \left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right) + \lambda' \left(\begin{array}{c|c} A' & B' \\ \hline C' & D' \end{array}\right) = \left(\begin{array}{c|c} \lambda A + \lambda' A' & \lambda B + \lambda' B' \\ \hline \lambda C + \lambda' C' & \lambda D + \lambda' D' \end{array}\right).$$

*Démonstration.* Évident. ⊠

**Proposition 7 (produit)** (p. 5)
Soient $A \in \mathscr M_{n,p}(\mathbb K)$, $B \in \mathscr M_{n,q}(\mathbb K)$, $C \in \mathscr M_{r,p}(\mathbb K)$ et $D \in \mathscr M_{r,q}(\mathbb K)$.
Soient $A' \in \mathscr M_{p,p'}(\mathbb K)$, $B' \in \mathscr M_{p,q'}(\mathbb K)$, $C' \in \mathscr M_{q,p'}(\mathbb K)$ et $D' \in \mathscr M_{q,q'}(\mathbb K)$. Alors
$$\left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right)\left(\begin{array}{c|c} A' & B' \\ \hline C' & D' \end{array}\right) = \left(\begin{array}{c|c} AA' + BC' & AB' + BD' \\ \hline CA' + DC' & CB' + DD' \end{array}\right).$$
(Les opérations se font comme si les blocs étaient des scalaires, mais il faut bien respecter l'ordre des produits entre les blocs matriciels.)

*Démonstration (non exigible).* Cette formalisation est fastidieuse et sans intérêt. On observe d'abord la compatibilité des tailles pour tous les produits et sommes matriciels en jeu. Notons
$$P = \left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right) \in \mathscr M_{n+r,p+q}(\mathbb K), \quad Q = \left(\begin{array}{c|c} A' & B' \\ \hline C' & D' \end{array}\right) \in \mathscr M_{p+q,p'+q'}(\mathbb K) \quad\text{et}\quad S = \left(\begin{array}{c|c} AA' + BC' & AB' + BD' \\ \hline CA' + DC' & CB' + DD' \end{array}\right) \in \mathscr M_{n+r,p'+q'}(\mathbb K).$$
On veut montrer que $PQ = S$. Les deux matrices ont la même taille. Montrons que leurs coefficients sont égaux. Soient $i \in [\![1, n+r]\!]$ et $j \in [\![1, p'+q']\!]$. On distingue quatre cas selon le bloc de $S$ dans lequel se trouve le coefficient $s_{i,j}$.
Supposons par exemple que $1 \leqslant i \leqslant n$ et $p'+1 \leqslant j \leqslant p'+q'$. Le coefficient $s_{i,j}$ se trouve dans le bloc $AB' + BD'$. Par définition du produit matriciel,
$$[PQ]_{i,j} = \sum_{k=1}^p p_{i,k} q_{k,j} + \sum_{k=p+1}^{p+q} p_{i,k} q_{k,j}.$$
Dans chaque somme, on repère de quel bloc de $P$ et $Q$ il s'agit pour obtenir
$$\begin{aligned}
[PQ]_{i,j} &= \sum_{k=1}^p a_{i,k} b'_{k,j-p'} + \sum_{k=p+1}^{p+q} b_{i,k-p} d'_{k-p,j-p'} \\
&= [AB']_{i,j-p'} + [BD']_{i,j-p'} \\
&= [AB' + BD']_{i,j-p'} \\
&= s_{i,j}.
\end{aligned}$$
Les trois autres cas se traitent de même. ⊠

**Remarques**
- i. *La notion de matrice par blocs s'étend au cas plus général de $p$ lignes de $q$ blocs : soient $m_1, \dots, m_p$ et $n_1, \dots, n_q$ des entiers naturels non nuls et $A_{i,j} \in \mathscr M_{m_i,n_j}(\mathbb K)$ pour chaque $1 \leqslant i \leqslant p$ et $1 \leqslant j \leqslant q$. On peut alors définir la matrice par blocs*
  $$M = \left(\begin{array}{c|c|c} A_{1,1} & \dots & A_{1,q} \\ \hline \vdots & & \vdots \\ \hline A_{p,1} & \dots & A_{p,q} \end{array}\right).$$
  *La matrice $M$ a $m_1 + \dots + m_p$ lignes et $n_1 + \dots + n_q$ colonnes.*
- ii. *Les propriétés sur la transposée, les combinaisons linéaires et le produit se généralisent naturellement.*

**Exemple**
*Soit $\lambda \in \mathbb K$ et $P \in \mathscr M_n(\mathbb K)$. La matrice $\left(\begin{array}{c|c} \lambda & 0_{1,n} \\ \hline 0_{n,1} & P \end{array}\right)$ est de déterminant $\lambda \det(P)$ (développement par rapport à la première ligne). Cette matrice est inversible si et seulement si $\lambda \neq 0$ et $P$ est inversible. Dans ce cas, un produit par blocs montre que,*
$$\left(\begin{array}{c|c} \lambda & 0_{1,n} \\ \hline 0_{n,1} & P \end{array}\right)^{-1} = \left(\begin{array}{c|c} \lambda^{-1} & 0_{1,n} \\ \hline 0_{n,1} & P^{-1} \end{array}\right).$$

**Exemple 2 (lemme de Schur et application)**
- a. On suppose que $E$ est de dimension finie. Soit $u \in \mathscr L(E)$ tel que $(x, u(x))$ est liée pour tout $x \in E$. Montrer que $u$ est une homothétie.
- b. Montrer que toute matrice carrée de trace nulle est semblable à une matrice de diagonale nulle.

### 3.2 Blocs et déterminant (p. 6)

**Théorème 8 (déterminant triangulaire par blocs)**
Soit $(A_{i,j})_{1 \leqslant j \leqslant i \leqslant r}$ une famille de matrices telles que $A_{i,j} \in \mathscr M_{n_i,n_j}(\mathbb K)$ pour tout $i \in [\![1,r]\!]$, alors
$$\det \left(\begin{array}{c|c|c|c} A_{1,1} & 0 & \dots & 0 \\ \hline A_{2,1} & A_{2,2} & \ddots & \vdots \\ \hline \vdots & \ddots & \ddots & 0 \\ \hline A_{r,1} & \dots & A_{r,r-1} & A_{r,r} \end{array}\right) = \prod_{k=1}^r \det(A_{k,k}).$$
*Le résultat reste valable pour un déterminant triangulaire par blocs supérieur (passer à la transposée).*

**Exemple 3 (inverse par bloc)**
Soient $A \in \mathscr M_n(\mathbb K)$, $L \in \mathscr M_{n,p}(\mathbb K)$ et $B \in \mathscr M_p(\mathbb K)$. Condition nécessaire et suffisante pour que la matrice $\left(\begin{array}{c|c} A & L \\ \hline 0_{p,n} & B \end{array}\right)$ soit inversible ? Dans ce cas, déterminer son inverse.

**Exemple 4 (un produit par blocs classique)**
Soient $A, B, C, D \in \mathscr M_n(\mathbb K)$ telles que $D \in GL_n(\mathbb K)$ et $CD = DC$. Montrer que
$$\det \left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right) = \det(AD - BC).$$
*Indication : considérer* $\left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right)\left(\begin{array}{c|c} D & 0_n \\ \hline -C & D^{-1} \end{array}\right)$.

**Remarque 1 (transvections par blocs)**
Soient $A \in \mathscr M_n(\mathbb K)$, $B \in \mathscr M_n(\mathbb K)$, $C \in \mathscr M_n(\mathbb K)$, $D \in \mathscr M_n(\mathbb K)$ et $\lambda \in \mathbb K$.
- Les transvections $C_1 \leftarrow C_1 + \lambda C_{n+1}$, …, $C_n \leftarrow C_n + \lambda C_{2n}$ ne changent pas le déterminant, donc
  $$\det \left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right) = \det \left(\begin{array}{c|c} A + \lambda B & B \\ \hline C + \lambda D & D \end{array}\right).$$
  Les transvections $C_{n+1} \leftarrow C_{n+1} + \lambda C_1$, …, $C_{2n} \leftarrow C_{2n} + \lambda C_n$ ne changent pas le déterminant, donc
  $$\det \left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right) = \det \left(\begin{array}{c|c} A & B + \lambda A \\ \hline C & D + \lambda C \end{array}\right).$$
- De même pour les lignes de blocs :
  $$\det \left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right) = \det \left(\begin{array}{c|c} A + \lambda C & B + \lambda D \\ \hline C & D \end{array}\right) = \det \left(\begin{array}{c|c} A & B \\ \hline C + \lambda A & D + \lambda B \end{array}\right).$$
- *En résumé, le déterminant est invariant par transvections par blocs.*

**Exemple 5 (déterminant positif)** (p. 7)
- a. Soit $A \in \mathscr M_n(\mathbb C)$. Montrer que
  $$\overline{\det(A)} = \det\left(\overline A\right)$$
  où $\overline A$ est la matrice dont les coefficients sont les conjugués des coefficients de $A$.
- b. Soient $A, B \in \mathscr M_n(\mathbb R)$. Montrer que
  $$\det \left(\begin{array}{c|c} A & B \\ \hline -B & A \end{array}\right) \in \mathbb R_+.$$

---

## 4 Sous-espace stable par un endomorphisme (p. 7)

On se donne un endomorphisme $u$ d'un espace vectoriel $E$.

**Définition 6 (sous-espace vectoriel stable et endomorphisme induit)**
- Un sous-espace vectoriel $F$ de $E$ est dit *stable par $u$* si $u(F) \subset F$.
- Dans ce cas, *l'endomorphisme de $F$ induit par $u$* est
  $$\widetilde u : \begin{array}{ccc} F & \longrightarrow & F \\ x & \longmapsto & u(x) \end{array}.$$

**Exemples**
- i. $\operatorname{Ker} \widetilde u = F \cap \operatorname{Ker} u$.
- ii. *Les sous-espaces vectoriels $\{0\}$ et $E$ sont stables par $u$.*
- iii. *L'intersection et la somme de sous-espaces vectoriels stables par $u$ sont stables par $u$.*

**Proposition 9 (deux endomorphismes qui commutent)**
Soient $u$ et $v$ deux endomorphismes de $E$ tels que $u \circ v = v \circ u$. alors
$$\operatorname{Ker} v \text{ et } \operatorname{Im} v \text{ sont stables par } u.$$

**Lemme A**
*Soit $(e_i)_{i \in I}$ une base du sous-espace vectoriel $F$. Alors $F$ est stable par $u$ si et seulement si $u(e_i) \in F$ pour tout $i \in I$.*

**Proposition 10 (interprétation matricielle)**
On suppose $E$ de dimension finie.
Soient $F$ et $G$ deux sous-espaces vectoriels supplémentaires de $E$ de bases respectives $\mathscr B_F$ et $\mathscr B_G$. On note $\mathscr B = \mathscr B_F \cup \mathscr B_G$ la base de $E$ adaptée à
$$E = F \oplus G.$$
Soient $u \in \mathscr L(E)$ et
$$\operatorname{Mat}_{\mathscr B}(u) = \begin{array}{c} \begin{array}{cc} u(\mathscr B_F) & u(\mathscr B_G) \end{array} \\ \left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right) \end{array} \begin{array}{l} \\ \mathscr B_F \\ \mathscr B_G \end{array}$$
(colonnes : images des vecteurs de $\mathscr B_F$ puis de $\mathscr B_G$ ; lignes : coordonnées sur $\mathscr B_F$ puis sur $\mathscr B_G$).
1. Le sous-espace $F$ est stable par $u$ si et seulement si $C = 0$.
2. Le sous-espace $G$ est stable par $u$ si et seulement si $B = 0$.

**Remarque** (p. 8)
*Avec les notations de la proposition, l'interprétation géométrique des quatre blocs est la suivante. On note $p$ la projection sur $F$ de direction $G$ et $q$ la projection sur $G$ de direction $F$. Alors*
$$A = \operatorname{Mat}_{\mathscr B_F}\left(p \circ u|_F\right) \qquad B = \operatorname{Mat}_{\mathscr B_F, \mathscr B_G}\left(p \circ u|_G\right)$$
$$C = \operatorname{Mat}_{\mathscr B_G, \mathscr B_F}\left(q \circ u|_F\right) \qquad D = \operatorname{Mat}_{\mathscr B_F}\left(q \circ u|_G\right).$$

**Exemple**
*On suppose que $u \in \mathscr L(E)$ et que*
$$E = E_1 \oplus \dots \oplus E_p.$$
*On note $\mathscr B$ une base de $E$ adaptée à cette somme directe.*
*Les sous-espaces vectoriels $E_i$ sont stables par $u$ si et seulement si la matrice de $u$ dans $\mathscr B$ est diagonale par blocs*
$$\operatorname{Mat}_{\mathscr B}(u) = \left(\begin{array}{c|c|c} A_1 & & (0) \\ \hline & \ddots & \\ \hline (0) & & A_p \end{array}\right).$$

---

## 5 Algèbres (p. 8)

**Définition 7 (algèbre)**
Une *$\mathbb K$-algèbre* est un $\mathbb K$-espace vectoriel $A$ muni d'une loi de composition interne $\cdot$ telle que
- la loi $\cdot$ est bilinéaire :
  $$\forall (x,y,z) \in A^3 \quad \forall (\lambda, \mu) \in \mathbb K^2, \quad \begin{aligned} (\lambda x + \mu y) \cdot z &= \lambda(x \cdot z) + \mu(y \cdot z) \\ z \cdot (\lambda x + \mu y) &= \lambda(z \cdot x) + \mu(z \cdot y) \ ; \end{aligned}$$
- la loi $\cdot$ est associative :
  $$\forall (x,y,z) \in A^3, \quad x \cdot (y \cdot z) = (x \cdot y) \cdot z \ ;$$
- la loi $\cdot$ admet un élément neutre $e_A \in A$ :
  $$\forall x \in A, \quad x \cdot e_A = e_A \cdot x = x.$$

**Remarques**
- i. *La loi $\cdot$ est appelée le produit ou la multiplication de l'algèbre $A$.*
- ii. *L'algèbre $A$ est en particulier un anneau pour les lois $+$ et $\times$.*
  *On adopte les conventions usuelles des anneaux : on omet le symbole $\cdot$ du produit, on convient de la priorité de la multiplication devant l'addition et on note $x^k$ les puissances d'un élément $x$ de $A$.*
- iii. *Si $x, y$ sont des éléments de $A$ et $\lambda \in \mathbb K$, il résulte de la bilinéarité de $\cdot$ que $\lambda(x \cdot y) = (\lambda x) \cdot y = x \cdot (\lambda y)$. La notation $\lambda xy$ n'est donc pas ambiguë :*
  $$\lambda xy := \lambda(x \cdot y) = (\lambda x) \cdot y = x \cdot (\lambda y).$$

**Exemple 6 (algèbres usuelles)**
- À tout seigneur tout honneur : $\mathbb K$ est une $\mathbb K$-algèbre pour son produit usuel !
- Soit $\Omega$ un ensemble.
  $$\mathbb K[X],\ \mathscr F(\Omega, \mathbb K) \text{ et } \mathscr M_n(\mathbb K) \text{ sont des } \mathbb K\text{-algèbres pour leur produit usuel.}$$
- Soit $E$ un $\mathbb K$-espace vectoriel,
  $$\mathscr L(E) \text{ est une } \mathbb K\text{-algèbre pour } \circ.$$

**Définition 8 (sous-algèbre)** (p. 9)
Soit $A$ une $\mathbb K$-algèbre. Une *sous-algèbre* de $A$ est une partie $B$ de $A$ telle que
- la partie $B$ est stable par combinaison linéaire :
  $$\forall (x,y) \in B^2 \quad \forall (\lambda, \mu) \in \mathbb K^2, \quad \lambda x + \mu y \in B \ ;$$
- la partie $B$ est stable par $\cdot$ :
  $$\forall (x,y) \in B^2, \quad xy \in B \ ;$$
- la partie $B$ contient l'élément neutre :
  $$e_A \in B.$$

**Remarque**
*Une sous-algèbre de $A$ est à son tour une algèbre.*

**Exemples**
- i. *$\mathbb K^{\mathbb N}$ est une $\mathbb K$-algèbre pour le produit des suites. L'ensemble des suites constantes en est une sous-algèbre.*
- ii. *L'ensemble des suites convergentes est une sous-algèbre de $\mathbb R^{\mathbb N}$. L'ensemble des suites de limite nulle ne l'est pas : il ne contient pas l'élément neutre du produit (la suite constante égale à $1$).*
- iii. *Soit $I$ un intervalle non vide et non réduit à un point. Alors $\mathscr C^n(I,\mathbb R)$ est une sous-algèbre de $\mathscr F(I,\mathbb R)$.*
- iv. *L'ensemble des matrices triangulaires supérieures est une sous-algèbre de $\mathscr M_n(\mathbb K)$. L'ensemble des matrices diagonales est une sous-algèbre de $\mathscr M_n(\mathbb K)$. L'ensemble des matrices symétriques n'est pas une sous-algèbre de $\mathscr M_n(\mathbb K)$ si $n \geqslant 2$ (pas de stabilité par produit).*

**Exemple 7 (inverse dans une sous-algèbre de dimension finie)**
Soient $A$ une $\mathbb K$-algèbre et $B$ une partie de $A$ telle que
- la partie $B$ est un sous-espace vectoriel de dimension finie de $A$ ;
- la partie $B$ est stable par produit ;
- la partie $B$ contient un élément $a$ inversible dans l'algèbre $A$.

Montrer que $B$ est une sous-algèbre de $A$ et que $a^{-1} \in B$.

**Définition 9 (morphisme d'algèbre)**
Soient $A$ et $B$ deux algèbres. Un *morphisme d'algèbres* de $A$ dans $B$ est une application $f : A \to B$ telle que
- l'application $f$ est linéaire :
  $$\forall (x,y) \in A^2 \quad \forall (\lambda, \mu) \in \mathbb K^2, \quad f(\lambda x + \mu y) = \lambda f(x) + \mu f(y) \ ;$$
- l'application $f$ conserve les produits :
  $$\forall (x,y) \in A^2, \quad f(xy) = f(x) f(y) \ ;$$
- l'application $f$ conserve l'élément neutre :
  $$f(e_A) = e_B.$$

**Remarques**
- i. *Un morphisme d'algèbre est une application linéaire qui est aussi un morphisme d'anneaux.*
- ii. *On peut définir les notions d'isomorphisme et d'automorphisme d'algèbre. Les composées de morphismes (resp. isomorphismes, resp. automorphismes) d'algèbres sont des morphismes (resp. isomorphismes, resp. automorphismes) d'algèbres. Les réciproques d'isomorphismes d'algèbres sont des isomorphismes d'algèbres.*
- iii. *Attention : le noyau d'un morphisme d'algèbres $f$ ne contient pas $e_A$ car $f(e_A) = e_B \neq 0_B$ en général. Le noyau de $f$ n'est donc pas une sous-algèbre de $A$. En revanche, c'est un sous-espace vectoriel de $A$ et un idéal de l'anneau $A$.* (p. 10)

**Exemples**
- i. *Soit $c$ la $\mathbb R$-algèbre des suites réelles convergentes. L'application $f : u \in c \mapsto \lim(u_n) \in \mathbb R$ est un morphisme d'algèbres.*
- ii. *Soit $E$ un $\mathbb K$-espace vectoriel de dimension finie $n$ muni d'une base $\mathscr B$.*
  *L'application $f : u \in \mathscr L(E) \mapsto \operatorname{Mat}_{\mathscr B}(u) \in \mathscr M_n(\mathbb K)$ est un isomorphisme d'algèbres.*
- iii. *Soit $p$ un élément inversible de l'algèbre $A$. Alors $f : a \in A \mapsto p^{-1}ap \in A$ est un isomorphisme d'algèbres. Son isomorphisme réciproque est $f^{-1} : a \in A \mapsto pap^{-1} \in A$.*

---

## 6 Exercices (p. 10–12)

**Énoncé 1 [♦◇◇]** *révisions de sup : théorème du rang*
Soient $E$ un espace vectoriel de dimension finie et $u, v \in \mathscr L(E)$.
On suppose que $E = \operatorname{Im} u + \operatorname{Im} v = \operatorname{Ker} u + \operatorname{Ker} v$. Montrer que ces sommes sont directes.

**Énoncé 2 [♦♦◇]** *révisions de sup : rang*
Soient $E$ un evdf, $n = \dim E$ et $u, v \in \mathscr L(E)$. On suppose que $v \circ u = 0$ et $u + v \in GL(E)$.
Montrer que $\operatorname{rg}(u) + \operatorname{rg}(v) = n$.

**Énoncé 3 [♦◇◇]** *révisions de sup : matrice d'un endomorphisme*
Soient $E$ un espace vectoriel de dimension finie et $f \in \mathscr L(E)$.
- a. Montrer que $\dim \operatorname{Ker}(f^2) \leqslant 2 \dim \operatorname{Ker}(f)$.
  Indication : considérer la restriction $g$ de $f$ à $\operatorname{Ker}(f^2)$.
- b. On suppose désormais que $\dim E = 3n$, $f^3 = 0$ et $\dim \operatorname{Ker}(f) = n$.
  Montrer que $\operatorname{Ker}(f) = \operatorname{Im}(f^2)$.
- c. Montrer qu'il existe une base de $E$ dans laquelle la matrice de $f$ est $\begin{pmatrix} 0_n & 0_n & 0_n \\ I_n & 0_n & 0_n \\ 0_n & I_n & 0_n \end{pmatrix}$.

**Énoncé 4 [♦◇◇]** *révisions de sup : un isomorphisme*
Soit $(a_0, \dots, a_n) \in \mathbb C^{n+1}$. On définit
$$f : \begin{array}{ccc} \mathbb C_n[X] & \longrightarrow & \mathbb C^{n+1} \\ P & \longmapsto & \left(P(a_0), P'(a_1), \dots, P^{(n)}(a_n)\right). \end{array}$$
Montrer que $f$ est un isomorphisme d'espace vectoriel. *On pourra considérer la matrice de $f$ dans les bases canoniques.*

**Énoncé 5 [♦◇◇]** *révisions de sup : rang*
Soient $A \in \mathscr M_{3,2}(\mathbb R)$ et $B \in \mathscr M_{2,3}(\mathbb R)$ telles que $AB = \begin{pmatrix} 0 & -1 & -1 \\ -1 & 0 & -1 \\ 1 & 1 & 2 \end{pmatrix}$.
Montrer que $AB$ est une matrice de projection et déterminer son rang. Déterminer $\operatorname{rg}(BA)$ puis $BA$.

**Énoncé 6 [♦♦◇]** *révisions de sup : utilisation du rang*
Déterminer les couples $(M,N) \in \mathscr M_n(\mathbb C)^2$ tel que :
$$\forall X \in \mathscr M_n(\mathbb C), \quad MXN = 0.$$

**Énoncé 7 [♦♦◇]** *révisions de sup : utilisation du rang*
Soient $A \in \mathscr M_n(\mathbb C)$ et $B \in \mathscr M_n(\mathbb C)$. Montrer l'équivalence entre les deux assertions suivantes.
- i) $\operatorname{rg}(A) + \operatorname{rg}(B) \geqslant n$ ;
- ii) $\exists U \in GL_n(\mathbb C) \quad \exists V \in GL_n(\mathbb C), \quad UA + BV \in GL_n(\mathbb C)$.

**Énoncé 8 [♦♦◇]** *révisions de sup : utilisation du rang* (p. 11)
Soit $A \in \mathscr M_n(\mathbb R)$ de rang $r < n$. Montrer que
$$\exists B \in \mathscr M_n(\mathbb R) \quad \forall \lambda \in \mathbb R, \quad \operatorname{rg}(B + \lambda A) = n.$$

**Énoncé 9 [♦♦◇]** *révisions de sup : comatrice*
Soit $A \in \mathscr M_n(\mathbb K)$. Déterminer le rang de $\operatorname{Com} A$.

**Énoncé 10 [♦♦◇]** *révisions de sup : comatrice*
Soient $A, B \in \mathscr M_n(\mathbb Z)$ telles que $\det(A) \wedge \det(B) = 1$. Montrer que
$$\exists U, V \in \mathscr M_n(\mathbb Z), \quad AU + BV = I_n.$$

**Énoncé 11 [♦♦◇]** *intersection non triviale*
Soient $E$ un espace vectoriel de dimension finie égale à $n$ et $F_1, \dots, F_p$ des sous-espaces vectoriels de $E$.
- a. Démontrer que
  $$\sum_{k=1}^p \dim F_k \leqslant (p-1)n + \dim\left(F_1 \cap F_2 \cap \dots \cap F_p\right).$$
  *Indication : procéder par récurrence ou bien considérer $(x_1, \dots, x_p) \in \prod_{i=1}^p F_i \mapsto (x_1 - x_p, \dots, x_{p-1} - x_p)$.*
- b. On suppose que
  $$\sum_{k=1}^p \dim F_k > (p-1)n.$$
  Montrer que
  $$\bigcap_{k=1}^p F_k \neq \{0_E\}.$$
- c. Soient $H_1, \dots, H_p$ des hyperplans de $E$. Démontrer que
  $$\dim\left(H_1 \cap H_2 \cap \dots \cap H_p\right) \geqslant n - p.$$

**Énoncé 12 [♦◇◇]** *somme directe*
Soit $E$ un espace vectoriel de dimension finie $n$. Soit $p \in \mathbb N$. Montrer que $p \mid n$ si et seulement si $E$ est somme directe de sous-espaces vectoriels de dimension $p$.

**Énoncé 13 [♦◇◇]** *somme directe*
Soient $F_1, \dots, F_p$ des sous-espaces vectoriels de $E$. Montrer que la somme $\displaystyle\sum_{k=1}^p F_k$ est directe ssi
$$\forall k \in [\![1, p-1]\!] \quad : \quad F_{k+1} \cap \sum_{i=1}^k F_i = \{0_E\}.$$

**Énoncé 14 [♦♦♦]** *projecteurs associés*
Soient $E$ un espace vectoriel de dimension finie et $n = \dim E$. Soient $f_1, \dots, f_p$ des endomorphismes de $E$ tels que
$$f_1 + \dots + f_p = \operatorname{Id} \quad\text{et}\quad \operatorname{rg} f_1 + \dots + \operatorname{rg} f_p \leqslant n.$$
- a. Montrer que $\operatorname{Im} f_1 + \dots + \operatorname{Im} f_p = E$.
- b. Montrer que $\operatorname{rg} f_1 + \dots + \operatorname{rg} f_p = n$. En déduire que $\operatorname{Im} f_1 \oplus \dots \oplus \operatorname{Im} f_p = E$.
- c. Montrer que les $f_j$ sont des projections telles que $f_i \circ f_j = 0$ si $i \neq j$.

**Énoncé 15 [♦◇◇]** *inverse par blocs*
Soit $A \in \mathscr M_n(\mathbb K)$ et $M = \left(\begin{array}{c|c} 0 & I_n \\ \hline A & 0 \end{array}\right)$.
Montrer que $M$ est inversible si et seulement si $A$ est inversible. Dans ce cas, déterminer l'inverse de $M$.

**Énoncé 16 [♦♦◇]** *rang et blocs* (p. 12)
Soit $A \in GL_r(\mathbb K)$ et $M = \left(\begin{array}{c|c} A & B \\ \hline C & D \end{array}\right) \in \mathscr M_n(\mathbb R)$.
- a. Déterminer une matrice $T$ triangulaire par blocs telle que $TM = \begin{pmatrix} I_p & X \\ 0 & D - CA^{-1}B \end{pmatrix}$.
- b. Démontrer que : $\operatorname{rg} M = r \iff D = CA^{-1}B$.

**Énoncé 17 [♦♦♦]** *caractérisation des matrices diagonales*
Soit $A$ une matrice triangulaire réelle qui commute avec sa transposée. Montrer que $A$ est diagonale.
*Indication : récurrence sur la taille de la matrice $A$.*

**Énoncé 18 [♦◇◇]** *supplémentaire stable du noyau*
Soit $E$ un $\mathbb K$-espace vectoriel de dimension finie. Soit $u \in \mathscr L(E)$. On suppose que $\operatorname{Ker} u$ admet un supplémentaire $F$ stable par $u$. Montrer que $F = \operatorname{Im} u$.

**Énoncé 19 [♦♦◇]** *sous-espaces stable par dérivation*
Soit $D$ l'endomorphisme de $\mathbb K[X]$ défini par $D(P) = P'$.
- a. Soit $F$ un sous-espace vectoriel de $\mathbb K[X]$ stable par $D$. Si $P \in F$ et $d = \deg P$, montrer que $\mathbb K_d[X] \subset F$.
- b. Déterminer les sous-espaces vectoriels $F$ stables par $D$. *Distinguer les cas selon que les degrés des éléments de $F$ sont majorés ou non.*

**Énoncé 20 [♦♦♦]** *groupe de matrices*
Soit $A \in \mathscr M_n(\mathbb K)$. Montrer l'équivalence des trois assertion suivantes.
- i) $\operatorname{rg}(A) = \operatorname{rg}(A^2)$ ;
- ii) il existe $P \in GL_n(\mathbb K)$ et $A' \in GL_r(\mathbb K)$ telles que $A = P\left(\begin{array}{c|c} A' & 0 \\ \hline 0 & 0 \end{array}\right)P^{-1}$ ;
- iii) il existe une partie $G$ de $\mathscr M_n(\mathbb K)$ telle que $A \in G$ et $(G, \times)$ est un groupe.
  *Ce groupe n'est pas forcément un sous-groupe de $GL_n(\mathbb K)$, son élément neutre n'est pas forcément $I_n$.*

**Énoncé 21 [♦◇◇]** *algèbre intègre*
Soit $A$ une algèbre de dimension finie. Soit $a \in A$ tel que
$$\forall x \in A, \quad ax = 0 \Longrightarrow x = 0.$$
Montrer que $a$ est inversible dans $A$. *Commencer par montrer que $a$ est inversible à droite.*

**Énoncé 22 [♦♦♦]** *caractérisation de $\mathbb C$*
Soit $A$ une $\mathbb R$-algèbre non nulle. On suppose que
- $A$ est de dimension finie ;
- $A$ est intègre, c'est-à-dire commutative et
  $$\forall (x,y) \in A^2, \quad xy = 0 \Longrightarrow x = 0 \text{ ou } y = 0.$$
- a. Soit $x \in A$. Montre qu'il existe $n \in \mathbb N^\star$, $a_0, \dots, a_{n-1} \in \mathbb R$ tels que
  $$x^n + a_{n-1}x^{n-1} + \dots + a_0 1_A = 0.$$
- b. En déduire que
  - ou bien $x \in \operatorname{Vect}(1_A)$ ;
  - ou bien il existe $a \in \mathbb R$ et $b \in \mathbb R^\star$ tels que
    $$(x - a1_A)^2 = -b^2 1_A.$$
- c. On suppose que $\dim A \geqslant 2$. Montrer qu'il existe $\imath \in A$ tel que $\imath^2 = -1_A$. Montrer que $(1_A, \imath)$ est une base de $A$.
- d. Conclure que $f : x + iy \in \mathbb C \mapsto x1_A + y\imath \in A$ est un isomorphisme de $\mathbb R$-algèbres.

---

## Remarques de recopie

- p. 1, § 2 : « $\mathbb K$ est un corps est $E$ est un $\mathbb K$-espace vectoriel » (lire « et $E$ »).
- p. 1, Définition 2 : titrée « somme de 2 sous-espaces vectoriels », alors qu'elle définit la somme de $p$ sous-espaces.
- p. 7, Proposition 9 : « $u \circ v = v \circ u$. alors » (minuscule).
- p. 8, Remarque après la Proposition 10 : $D = \operatorname{Mat}_{\mathscr B_F}(q \circ u|_G)$ ; probablement $\operatorname{Mat}_{\mathscr B_G}(q \circ u|_G)$ ($q \circ u|_G$ va de $G$ dans $G$).
- p. 12, Énoncé 16 : $A \in GL_r(\mathbb K)$ mais $M \in \mathscr M_n(\mathbb R)$ (mélange $\mathbb K$ / $\mathbb R$), et $I_p$ dans $TM$ alors que le bloc est de taille $r$ (probablement $I_r$).
- p. 12, Énoncé 19 : « sous-espaces stable » ; Énoncé 20 : « trois assertion » ; Énoncé 22.a : « Montre qu'il existe ».
