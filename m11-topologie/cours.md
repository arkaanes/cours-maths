# m11 — Topologie

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Espaces vectoriels normés 2/4 — Topologie », `11_topologie.pdf` (Drive, dossier Cours, id `106_TznzvMQWfTlgmQs2v82fJyklhOQ2l`), 8 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Parties ouvertes ; parties fermées (1.1 Voisinage d'un point ; 1.2 Parties ouvertes ; 1.3 Parties fermées ; 1.4 Produits finis) — 2 Intérieur, adhérence, frontière (2.1 Intérieur d'une partie ; 2.2 Adhérence d'une partie ; 2.3 Frontière d'une partie) — 3 Caractérisations séquentielles (3.1 Caractérisation séquentielle des points adhérents ; 3.2 Caractérisation séquentielle des fermés ; 3.3 Caractérisation séquentielle des parties denses) — 4 Ouverts, fermés et voisinages relatifs — 5 Normes équivalentes et topologie — 6 Exercices.

Le corps $\mathbb K$ est égal à $\mathbb R$ ou $\mathbb C$. Les espaces vectoriels considérés sont des $\mathbb K$-espaces vectoriels. Une fois pour toutes, on se donne un espace vectoriel normé $(E, \| \ \|)$.

Les éléments d'une partie $A$ de $E$ seront appelés les *points* de $A$.

---

## 1 Parties ouvertes ; parties fermées (p. 1)

### 1.1 Voisinage d'un point

**Définition 1 (voisinage d'un point)**
Soit $a \in E$. Un *voisinage de $a$* est une partie $A$ de $E$ telle que
$$\exists r > 0, \quad B(a,r) \subset A.$$

### 1.2 Parties ouvertes

**Définition 2 (ouvert de $E$)**
Un *ouvert* de $E$ est une partie $A$ de $E$ telle que
$$\forall a \in A \quad \exists r > 0, \quad B(a,r) \subset A.$$

**Remarque**
*Une partie de $E$ est ouverte si et seulement si elle est voisinage de tous ses points.*

**Proposition 1 (union et intersection)**
1. Une boule ouverte de $E$ est une partie ouverte de $E$.
2. Une réunion quelconque d'ouverts de $E$ est un ouvert de $E$.
3. Une intersection <u>finie</u> d'ouverts de $E$ est un ouvert de $E$.

**Exemples**
- i. *La partie vide et $E$ sont des parties ouvertes de $E$.*
- ii. *Si $E \neq \{0_E\}$, les boules ouvertes sont infinies, donc une partie ouverte non vide est infinie.*
- iii. *Dans $(\mathbb R, |\ |)$, les intervalles ouverts sont exactement les intervalles qui sont des parties ouvertes.*
- iv. *Dans $\mathbb R$, les intervalles $\left]-\frac1n, \frac1n\right[$ sont des ouverts. Mais leur intersection $\displaystyle\bigcap_{n \in \mathbb N^\star} \left]-\frac1n, \frac1n\right[ = \{0\}$ ne l'est pas.* (p. 2)

### 1.3 Parties fermées (p. 2)

**Définition 3 (fermé de $E$)**
Un *fermé* de $E$ est une partie $F$ de $E$ dont le complémentaire $F^c$ est ouvert.

**Proposition 2**
1. Une boule fermée, une sphère, sont des parties fermées de $E$.
2. Une intersection quelconque de fermés de $E$ est un fermé de $E$.
3. Une réunion <u>finie</u> de fermés de $E$ est un fermé de $E$.

**Exemples**
- i. *La partie vide et $E$ sont des parties fermées de $E$.*
- ii. *Dans $\mathbb R$, les intervalles fermés sont exactement les intervalles qui sont des parties fermées.*
  *En particulier, $\varnothing$, $\mathbb R$, $]-\infty, b]$ et $[a, +\infty[$ sont des intervalles fermés.*
- iii. *Un singleton $\{a\}$ est fermé. Par union FINIE, les parties finies de $E$ sont des fermés de $E$.*
- iv. *Le complémentaire d'une partie finie est un ouvert de $E$.*
- v. *La plupart des parties ne sont ni ouvertes ni fermées. Tel est le cas, par exemple, de $[0,1[$ dans $\mathbb R$.*
- vi. *Dans $\mathbb R$, les singletons $\{x\}$ sont des fermés, mais la réunion $\displaystyle\bigcup_{x \in [0,1[} \{x\} = [0,1[$ ne l'est pas.*

### 1.4 Produits finis

**Proposition 3 (produit fini d'ouverts)**
Soient $(E_1, \| \ \|_1), \dots, (E_p, \| \ \|_p)$ des espaces vectoriels normés. On munit $E_1 \times \dots \times E_p$ de la norme produit
$$\|(x_1, \dots, x_p)\| := \max\left(\|x_1\|_1, \dots, \|x_p\|_p\right).$$
1. Si $U_1, \dots, U_p$ sont des ouverts respectifs de $E_1, \dots, E_p$ alors
   $$U_1 \times \dots \times U_p \text{ est un ouvert de } E_1 \times \dots \times E_p.$$
2. Si $F_1, \dots, F_p$ sont des fermés respectifs de $E_1, \dots, E_p$ alors
   $$F_1 \times \dots \times F_p \text{ est un fermé de } E_1 \times \dots \times E_p.$$

*Démonstration.*
1. Soit $a = (a_1, \dots, a_p) \in U_1 \times \dots \times U_p$. Soit $x = (x_1, \dots, x_p) \in E_1 \times \dots \times E_p$. On sait que
   $$\|x - a\| = \max\left(\|x_1 - a_1\|_1, \dots, \|x_p - a_p\|_p\right),$$
   de sorte que
   $$x \in B(a,r) \iff \|x - a\| < r \iff \left(\forall i \in [\![1,p]\!],\ \|x_i - a_i\|_i < r\right) \iff \left(\forall i \in [\![1,p]\!],\ x_i \in B(a_i, r)\right).$$
   Cela montre que
   $$B(a,r) = B(a_1, r) \times \dots \times B(a_p, r).$$
   Comme $U_i$ est ouvert et $a_i \in U_i$, il existe $r_i > 0$ tel que (p. 3)
   $$B(a_i, r_i) \subset U_i \quad \text{dans l'e.v.n. } E_i.$$
   On pose
   $$r := \min(r_1, \dots, r_p) > 0.$$
   Il est clair que pour tout $1 \leqslant i \leqslant p$, $B(a_i, r) \subset B(a_i, r_i) \subset U_i$. Il s'en suit, dans l'e.v.n. $E_1 \times \dots \times E_p$,
   $$B(a_1, r) \times \dots \times B(a_p, r) \subset U_1 \times \dots \times U_p,$$
   c'est-à-dire
   $$B(a,r) \subset U_1 \times \dots \times U_p.$$
2. On note $F_i^c$ le complémentaire de $F_i$ dans $E_i$. On veut montrer que dans $E_1 \times \dots \times E_p$, le complémentaire $\Omega$ de $F_1 \times \dots \times F_p$ est un ouvert. On observe que
   $$\Omega = \bigcup_{i=1}^p \Omega_i \quad \text{où} \quad \Omega_i = E_1 \times \dots \times \underbrace{F_i^c}_{i^e \text{ place}} \times \dots \times E_p.$$
   Comme chaque $E_j$ est un ouvert de $E_j$ et $F_i^c$ est un ouvert de $E_i$, par produit (fini) d'ouverts, on sait que $\Omega_i$ est un ouvert de $E_1 \times \dots \times E_p$. Par réunion d'ouverts, $\Omega$ est un ouvert de $E_1 \times \dots \times E_p$. D'où le résultat. ⊠

---

## 2 Intérieur, adhérence, frontière (p. 3)

### 2.1 Intérieur d'une partie

**Définition 4 (intérieur d'une partie)**
Soit $A$ une partie de $E$.
1. *point intérieur*
   Un point $a$ de $A$ est un *point intérieur de $A$* si
   $$\exists r > 0, \quad B(a,r) \subset A.$$
2. *intérieur de $A$*
   L'*intérieur de $A$*, noté $\mathring A$, est l'ensemble des points intérieurs de $A$.

**Remarques**
- i. $\mathring\varnothing = \varnothing$ *et* $\mathring E = E$.
- ii. *$a \in \mathring A$ si et seulement si $A$ est un voisinage de $a$.*

**Proposition 4 (propriétés immédiates)**
1. La partie $\mathring A$ est le plus grand ouvert de $E$ contenu dans $A$ (au sens de l'inclusion).
   En particulier, $\mathring A$ est un ouvert tel que $\mathring A \subset A$.
2. La partie $A$ est ouverte si et seulement si $A = \mathring A$.

**Exemple 1 (opérations)**
Soient $A$ et $B$ deux parties de $E$.
- a. Montre que $A \subset B \Longrightarrow \mathring A \subset \mathring B$. La réciproque est-elle vraie ?
- b. Montrer que $\mathring A \cap \mathring B = \overbrace{A \cap B}^{\circ}$.
- c. Montrer que $\mathring A \cup \mathring B \subset \overbrace{A \cup B}^{\circ}$. L'inclusion réciproque est-elle généralement vraie ?

**Exemple 2 (intérieur d'un sous-espace vectoriel)** (p. 4)
Montrer que tout sous-espace vectoriel strict de $E$ est d'intérieur vide.

### 2.2 Adhérence d'une partie

**Définition 5 (adhérence d'une partie)**
Soit $A$ une partie de $E$.
1. *point adhérent*
   Un point $a$ de $E$ est un *point adhérent de $A$* si
   $$\forall r > 0, \quad B(a,r) \cap A \neq \varnothing.$$
2. *adhérence de $A$*
   L'*adhérence de $A$*, noté $\overline A$, est l'ensemble des points adhérents de $A$.

**Remarques**
- i. $\overline\varnothing = \varnothing$ *et* $\overline E = E$.
- ii. *$a \in \overline A$ si et seulement si pour tout voisinage $V$ de $a$, $V \cap A \neq \varnothing$.*

**Exemple 3 (adhérence et intérieur)**
Soit $A$ une partie de $E$. Montrer que
$$\overline A^c = \overbrace{A^c}^{\circ} \quad\text{et}\quad \overline{A^c} = \left(\mathring A\right)^c.$$

**Proposition 5 (propriétés immédiates)**
1. La partie $\overline A$ est le plus petit fermé de $E$ contenant $A$ (au sens de l'inclusion).
   En particulier, $\overline A$ est un fermé tel que $A \subset \overline A$.
2. La partie $A$ est fermée si et seulement si $A = \overline A$.

**Exemple 4 (opérations)**
Soient $A$ et $B$ deux parties de $E$.
- a. Montrer que $A \subset B \Longrightarrow \overline A \subset \overline B$. La réciproque est-elle vraie ?
- b. Montrer que $\overline{A \cup B} = \overline A \cup \overline B$.
- c. Montrer que $\overline{A \cap B} \subset \overline A \cap \overline B$. L'inclusion réciproque est-elle généralement vraie ?

### 2.3 Frontière d'une partie

**Définition 6 (frontière d'une partie)**
La *frontière* de la partie $A$ de $E$ est
$$Fr(A) := \overline A \setminus \mathring A.$$

---

## 3 Caractérisations séquentielles (p. 5)

### 3.1 Caractérisation séquentielle des points adhérents

**Théorème 6 (caractérisation séquentielle des points adhérents)**
Soient $a \in E$ et $A \subset E$. Alors
$$a \in \overline A \iff \left(\exists (u_n)_{n \in \mathbb N} \in A^{\mathbb N},\ (u_n)_n \text{ converge et } \lim u_n = a\right).$$

**Exemple 5 (adhérence d'un sous-espace vectoriel)**
Soit $F$ un sous-espace vectoriel de $E$. Montrer que $\overline F$ est un sous-espace vectoriel de $E$.

**Exemple 6 (adhérence d'une boule ouverte)**
Soient $a \in E$ et $r > 0$. Montrer que
$$\overline{B(a,r)} = B_f(a,r).$$

### 3.2 Caractérisation séquentielle des fermés

**Théorème 7 (caractérisation séquentielle des fermés)**
Soient $A \subset E$. Il y a équivalence entre
- i) la partie $A$ est fermée ;
- ii) <u>toute</u> suite <u>convergente</u> à <u>termes dans $A$</u> voit sa limite dans $A$.

**Remarque 1**
En particulier, une partie fermée est stable par passage à la limite

**Exemple 7 (les boules fermées sont fermées !)**
Redémontrer que les boules fermées et les sphères de $E$ sont des parties fermées de $E$.

**Exemple 8 (distance à une partie)**
Soit $A$ une partie non vide de $E$. Si $x \in E$, la *distance de $x$ à $A$* est
$$d(x,A) = \inf_{a \in A} \|x - a\|.$$
- a. Montrer que $d(x,A)$ est bien défini. Donner un exemple pour lequel il n'existe pas de $a \in A$ tel que $d(x,A) = \|x - a\|$.
- b. Montrer que
  $$d(x,A) = 0 \iff x \in \overline A.$$

### Cas d'un sous-espace vectoriel (p. 6)

**Théorème 8 (les s.e.v.d.f. sont toujours fermés)**
Tout sous-espace vectoriel de <u>dimension finie</u> de $E$ est un fermé de $E$. *(Quelle que soit la norme !)*

**Exemple 9 (un sous-espace vectoriel non fermé)**
Soit $E$ l'espace vectoriel des suites réelles bornées muni de la norme uniforme : $\|u\|_\infty = \sup_{n \in \mathbb N} |u_n|$.
On note $F$ l'ensemble des suites presque nulles, c'est-à-dire nulles à partir d'un certain rang.
- a. Montrer que $F$ est un sous-espace vectoriel de $E$.
- b. Soit $a = (a_n)_{n \in \mathbb N}$ une suite de réels strictement positifs, décroissante et de limite nulle. En particulier, $a \in E$.
  Si $k \in \mathbb N$, on définit la suite $u^{(k)} = \left(u_n^{(k)}\right)_{n \in \mathbb N} \in E$ par
  $$\forall n \in \mathbb N, \quad u_n^{(k)} = \begin{cases} a_n & \text{si } n \leqslant k \\ 0 & \text{si } n > k \end{cases}.$$
  Montrer que $u^{(k)} \in F$ et que
  $$\forall k \in \mathbb N, \quad \left\|u^{(k)} - a\right\|_\infty = a_{k+1}.$$
- c. Conclure que $F$ n'est pas un fermé de $E$.

### 3.3 Caractérisation séquentielle des parties denses

**Définition 7 (partie dense)**
Une partie $A$ de $E$ est *dense dans $E$* si $\overline A = E$.

**Proposition 9 (caractérisation séquentielle)**
La partie $A$ est dense dans $E$ si et seulement si tout $a \in E$ est limite d'une suite à termes dans $A$.

**Exemple**
*$\mathbb Q$ et $\mathbb R \setminus \mathbb Q$ sont denses dans $\mathbb R$.*

**Exemple 10 (exemples d'adhérences et d'intérieurs)**
On se place dans l'espace vectoriel normé $(\mathbb R, |\cdot|)$.
- a. Donner un exemple de partie $B$ de $\mathbb R$ telle que $\mathring B = \varnothing$ et $\overline B = \mathbb R$.
- b. Soit $A = [0,1[ \cup ]1,2[ \cup \{3\} \cup ([4,5] \cap \mathbb Q)$. Déterminer $\mathring A$, $\overline A$, $\overline{\mathring A}$, $\mathring{\overline A}$, $\mathring{\overline{\mathring A}}$ et $\overline{\mathring{\overline A}}$.

**Exemple 11 (densité et hyperplan)**
Soit $H$ un hyperplan de $E$. Montrer que $H$ est fermé ou $H$ est dense dans $E$.

**Exemple 12 (densité de $GL_n(\mathbb K)$ dans $\mathscr M_n(\mathbb K)$)** (p. 7)
Montrer que $GL_n(\mathbb K)$ est une partie dense de $\mathscr M_n(\mathbb K)$.

---

## 4 Ouverts, fermés et voisinages relatifs (p. 7)

**Définition 8 (notions relatives)**
Soient $A$ une partie de $E$ et $a \in A$.
1. *ouvert relatif de $A$*
   Un *ouvert relatif de $A$* est une partie de $A$ de la forme $A \cap U$ où $U$ est un ouvert de $E$.
2. *fermé relatif de $A$*
   Un *fermé relatif de $A$* est une partie de $A$ de la forme $A \cap F$ où $F$ est un fermé de $E$.
3. *voisinage relatif dans $A$*
   Un *voisinage relatif de $a$ dans $A$* est une partie de $A$ de la forme $A \cap V$ où $V$ est un voisinage de $a$ dans $E$.

**Exemples**
- i. *Les ouverts relatifs (resp. fermés relatifs) d'un ouvert (resp. fermé) sont des ouverts (resp. fermés) de $E$.*
- ii. $[0,1[ = ]-1,1[ \cap \mathbb R_+$ *est un ouvert <u>relatif</u> de* $\mathbb R_+$ ; $[0,1[ = [0,2] \cap ]-\infty, 1[$ *est un fermé <u>relatif</u> de* $]-\infty, 1[$.

**Proposition 10 (définitions équivalentes)**
Soit $\Omega \subset A$.
- a. $\Omega$ est un ouvert relatif de $A$ si et seulement si $\Omega$ est un voisinage relatif de chacun de ses points.
- b. $\Omega$ est un fermé relatif de $A$ si et seulement si $A \setminus \Omega$ est un ouvert relatif de $A$.

**Proposition 11 (caractérisation séquentielle des fermés relatifs)**
Soit $\Omega \subset A \subset E$. La partie $\Omega$ est un fermé relatif de $A$ si et seulement si <u>toute</u> suite à <u>termes dans $\Omega$</u> et <u>convergeant dans $A$</u> et voit sa <u>limite dans $\Omega$</u>.

---

## 5 Normes équivalentes et topologie (p. 7)

**Remarque 2 (Deux normes équivalentes définissent la même topologie)**
- Deux normes équivalentes définissent les mêmes notions topologiques : suites convergentes et limites, ouverts (relatifs), fermés (relatifs), voisinage (relatifs), intérieur, adhérence, frontière, densité, compacts, continuité, connexité par arcs…
- Si $E$ est un espace vectoriel <u>**DE DIMENSION FINIE**</u>, toutes les normes sont équivalentes sur $E$ et conduisent aux mêmes concepts topologiques. Il n'y a donc essentiellement qu'une seule topologie d'espace vectoriel normé sur $E$. On l'appelle la *topologie canonique* (ou *naturelle*) sur $E$.
- En revanche, les boules ne sont pas les mêmes d'une norme à l'autre, même équivalentes.

---

## 6 Exercices (p. 8)

**Énoncé 1 [♦◇◇]** *adhérence d'une partie convexe*
Soit $C$ une partie convexe de $E$. Montrer que $\overline C$ est une partie convexe de $E$.

**Énoncé 2 [♦♦◇]** *intérieur d'une partie convexe*
Soit $C$ une partie convexe de $E$. Montrer que $\mathring C$ est une partie convexe de $E$.

**Énoncé 3 [♦♦◇]** *union de boules fermées de même rayon*
Soient $r > 0$ et $A$ une partie ouverte non vide de $E$. Montrer que $\displaystyle\bigcup_{a \in A} B_f(a,r)$ est une partie ouverte de $E$.

**Énoncé 4 [♦♦◇]** *adhérence et intérieur*
Soit $A$ une partie de $E$.
- a. Montrer l'équivalence entre
  - i) $A$ est une partie ouverte de $E$ ;
  - ii) pour toute partie $B$ de $E$, $A \cap \overline B \subset \overline{A \cap B}$.
- b. Soit $B$ une partie de $E$ telle que $A \cap B = \varnothing$. Montrer que $\mathring A \cap \overline B = \overline{\mathring A} \cap \mathring{\overline B} = \varnothing$.

**Énoncé 5 [♦♦◇]** *densité des matrices complexes diagonalisables*
Montrer que l'ensemble $\Delta_n(\mathbb C)$ des matrices complexes diagonalisables à valeurs propres simples est dense dans $\mathscr M_n(\mathbb C)$.

**Énoncé 6 [♦♦◇]** *ensemble des valeurs d'adhérence d'une suite*
Soit $(u_n)_{n \in \mathbb N}$ une suite à termes dans $E$. Si $p \in \mathbb N$, on pose
$$A_p = \left\{ u_n \;\middle|\; n \geqslant p \right\}.$$
Montrer que l'ensemble des valeurs d'adhérence de $(u_n)_{n \in \mathbb N}$ est égal à $\displaystyle\bigcap_{p \in \mathbb N} \overline{A_p}$. En déduire que l'ensemble des valeurs d'adhérence de $(u_n)_{n \in \mathbb N}$ est fermé.

**Énoncé 7 [♦♦◇]** *voisinage tubulaire*
Soit $A$ une partie non vide de $E$. Pour $\varepsilon > 0$ on définit
$$A_\varepsilon = \bigcup_{x \in A} B(x, \varepsilon).$$
- a. Montrer que $A_\varepsilon$ est une partie ouverte de $E$.
- b. Soit $(\varepsilon_n)_{n \in \mathbb N}$ une suite réelle strictement positive de limite nulle. Montrer que
  $$\overline A = \bigcap_{n \in \mathbb N} A_{\varepsilon_n}.$$
- c. Montrer que tout fermé de $E$ est une intersection dénombrable d'ouverts de $E$ et que tout ouvert de $E$ est réunion dénombrable de fermés de $E$.

**Énoncé 8 [♦♦◇]** *topologie de la frontière*
Soit $A$ une partie de $E$.
- a. Montrer que $Fr(A)$ est un fermé.
- b. Si $A$ est fermé, montrer que $Fr(A)$ est d'intérieur vide et $Fr(Fr(A)) = Fr(A)$.
- c. Dans le cas général, montrer que $Fr(Fr(Fr(A))) = Fr(Fr(A))$.

**Énoncé 9 [♦♦◇]** *une norme invariante par similitude ?*
On suppose que $n \geqslant 2$. Démontrer qu'il n'existe pas de norme $N$ sur $\mathscr M_n(\mathbb K)$ telle que $N(A) = N(B)$ dès lors que $A$ et $B$ sont semblables.
*Grâce à la densité de $GL_n(\mathbb K)$ dans $\mathscr M_n(\mathbb K)$, montrer que $N(AB) = N(BA)$ pour toutes matrices $A, B \in \mathscr M_n(\mathbb K)$.*

**Énoncé 10 [♦♦♦]** *Kuratowski s'amuse*
Soit $A$ une partie de $E$.
- a. Simplifier $\overline{\mathring{\overline{\mathring A}}}$ et $\mathring{\overline{\mathring{\overline A}}}$.
- b. On considère une suite $(A_n)_n$ de parties de $E$ telle que $A_0 = A$ et, pour tout $n \in \mathbb N$, $A_{n+1} = \mathring{A_n}$ ou $A_{n+1} = \overline{A_n}$.
  Montrer que la suite $(A_n)$ ne prend qu'au plus $7$ valeurs différentes.
- c. Pour chaque $p \in [\![1,7]\!]$, donner un exemple de partie $A$ de $\mathbb R$ telle que $(A_n)$ prend exactement $p$ valeurs distinctes.

**Énoncé 11 [♦♦♦♦]** *somme d'un s.e.v. fermé et d'un s.e.v.d.f.*
Soient $F$ un sous-espace vectoriel fermé de $E$ et $G$ un s.e.v.d.f. de $E$. Montrer que $F + G$ est fermé.

---

## Remarques de recopie

- p. 3, Exemple 1.a : « Montre que » (lire « Montrer que »).
- p. 7, Exemple 12 : « une partie dense de $\mathscr M_n(\mathbb K)$ » (lire « dense dans »).
- p. 7, Proposition 11 : « convergeant dans $A$ et voit sa limite dans $\Omega$ » (un « et » de trop).
