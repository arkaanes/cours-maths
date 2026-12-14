# m01 — Dénombrabilité

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Compléments d'algèbre 1/5 — Ensembles dénombrables », `01_denombrable.pdf` (Drive, dossier Cours, id `1ezq_ygXw8rkiN46EgbSL1iccSt3Dl2_g`), 3 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

---

## Cours (p. 1–2)

**Définition 1 (ensemble dénombrable)**
Soit $E$ un ensemble.
1. L'ensemble $E$ est dit *dénombrable* s'il existe une bijection de $\mathbb N$ vers $E$.
2. L'ensemble $E$ est dit *au plus dénombrable* s'il est fini ou dénombrable.

**Remarques**
- i. Un ensemble est dénombrable si et seulement s'il est au plus dénombrable et infini.
- ii. Un ensemble en bijection avec un ensemble dénombrable (resp. fini) est lui même dénombrable (resp. fini).
  En effet, si $f : F \to E$ et $g : \mathbb N \to F$ sont bijectives alors $f \circ g : \mathbb N \to E$ est bijective.
- iii. Soient $E$ un ensemble dénombrable et $\phi : \mathbb N \to E$ une bijection. En posant $u_n = \phi(n)$, on obtient une énumération de $E$ : la suite $u_0, u_1, u_2, \dots$ contient exactement les éléments de $E$, une et une seule fois chacun,
  $$E = \{u_n \mid n \in \mathbb N\}.$$
  L'exemple suivant montre que les ensembles infinis ne sont généralement pas dénombrables (on ne peut donc pas les énumérer à l'aide d'une suite).

**Exemple 1 (parties de $\mathbb N$)**
Montrer que $\mathscr P(\mathbb N)$ n'est pas dénombrable.

**Lemme A**
Toute partie de $\mathbb N$ est au plus dénombrable.

**Proposition 1 (parties de $\mathbb N$)**
Un ensemble est au plus dénombrable si et seulement s'il est en bijection avec une partie de $\mathbb N$.

**Proposition 2 (parties, injections et surjections)**
Soit $f : E \to F$ une fonction.
1. Une partie d'un ensemble au plus dénombrable est au plus dénombrable.
2. Si $f$ est injective et $F$ est au plus dénombrable alors $E$ est au plus dénombrable.
3. Si $f$ est surjective et $E$ est au plus dénombrable alors $F$ est au plus dénombrable.

**Définition 2 (réunion au plus dénombrable)**
Soit $I$ un ensemble non vide d'indices. Soit $(E_i)_{i \in I}$ une famille d'ensembles. Si l'ensemble d'indices $I$ est au plus dénombrable, on qualifie la réunion $\displaystyle\bigcup_{i \in I} E_i$ de *réunion au plus dénombrable*.
*Ce qualificatif porte sur l'ensemble $I$ des indices.*

**Théorème 3 (construction d'ensembles au plus dénombrables)** (p. 2)
1. Un produit cartésien <u>fini</u> d'ensembles au plus dénombrables est un ensemble au plus dénombrable.
2. Une réunion au plus dénombrable d'ensembles au plus dénombrables est un ensemble au plus dénombrable.

**Théorème 4 (quelques ensembles de référence)**
1. Les ensembles $\mathbb N$, $\mathbb Z$ et $\mathbb Q$ sont dénombrables.
2. Pour $p \in \mathbb N^\star$, les ensembles $\mathbb N^p$, $\mathbb Z^p$ et $\mathbb Q^p$ sont dénombrables.
3. Les ensembles $\mathbb R$ et $\mathbb C$ ne sont pas dénombrables.

**Exemple 2 (famille d'intervalles ouverts)**
Montrer qu'une famille d'intervalles ouverts non vides et disjoints est au plus dénombrable.

**Exemple 3 (discontinuités des fonctions monotones)**
Montrer que l'ensemble des points de discontinuité d'une fonction monotone est au plus dénombrable.

**Exemple 4 (existence de nombres transcendants — preuve de Cantor)**
Un nombre réel est dit *algébrique* s'il est racine d'un polynôme non nul à coefficients rationnels. Sinon il est dit *transcendant*.
- a. Montrer que $\mathbb Q[X]$ est un ensemble dénombrable.
- b. En déduire que l'ensemble des nombres algébriques est dénombrable.
- c. Conclure que l'ensemble des nombres transcendants est infini mais n'est pas dénombrable.

*En particulier, il existe beaucoup de nombres transcendants. On sait démontrer que $e$ et $\pi$ sont transcendants, mais, à l'heure actuelle, on ne sait rien sur $e + \pi$, pas même s'il est irrationnel…*

**Exemple 5 (famille sommable)**
Soit $(x_i)_{i \in I}$ une famille sommable de nombres complexes.
- a. Pour $n \in \mathbb N^\star$ on définit
  $$I_n = \left\{ i \in I \;\middle|\; |x_i| \geqslant \frac1n \right\}.$$
  Montrer que $I_n$ est un ensemble fini.
- b. En déduire que le support $\{i \in I \mid x_i \neq 0\}$ de cette famille est un ensemble au plus dénombrable.

---

## Exercices (p. 2–3)

Difficulté notée par le poly : ♦◇◇ à ♦♦♦.

**Énoncé 1 [♦◇◇]** *permutations d'un ensemble dénombrable*
Soit $A$ une partie de $\mathbb N$. On définit l'application $\sigma_A \in \mathbb N^{\mathbb N}$ par
$$\sigma_A(2k) = \begin{cases} 2k+1 & \text{si } k \in A \\ 2k & \text{si } k \notin A \end{cases} \qquad\text{et}\qquad \sigma_A(2k+1) = \begin{cases} 2k & \text{si } k \in A \\ 2k+1 & \text{si } k \notin A \end{cases}.$$
Montrer que $\sigma_A$ est une permutation de $\mathbb N$. Le groupe symétrique $\mathscr S_{\mathbb N}$ de $\mathbb N$ est-il dénombrable ? Et l'ensemble $\mathbb N^{\mathbb N}$ ?

**Énoncé 2 [♦◇◇]** *une tribu*
Soit $E$ un ensemble. On note $\mathscr T$ l'ensemble des parties $X$ de $E$ telles que $X$ ou $\overline X$ est au plus dénombrable.
Montrer que $\mathscr T$ est stable par réunion et intersection au plus dénombrables.

**Énoncé 3 [♦♦◇]** *dénombrable ou non ?*
On note $\mathbb D$ l'ensemble des nombres décimaux. Justifier les assertions qui suivent.
- a. L'ensemble $\mathbb D$ est dénombrable.
- b. L'ensemble $\mathscr C(\mathbb R, \mathbb R)$ est infini mais n'est pas dénombrable.
- c. L'ensemble des suites constantes de $\mathbb Q^{\mathbb N}$ est dénombrable.
- d. L'ensemble des suites stationnaires de $\mathbb Q^{\mathbb N}$ est dénombrable.
- e. L'ensemble des suites périodiques de $\mathbb Q^{\mathbb N}$ est dénombrable.
- f. L'ensemble des suites croissantes de $\mathbb Q^{\mathbb N}$ est infini mais n'est pas dénombrable.
- g. L'ensemble des parties finies de $\mathbb N$ est dénombrable.
- h. L'ensemble des parties infinies de $\mathbb N$ est infini mais n'est pas dénombrable.
- i. L'ensemble des parties de $\mathbb N$ de complémentaire fini est dénombrable.
- j. L'ensemble des parties infinies de $\mathbb N$ de complémentaire infini est infini mais n'est pas dénombrable.

**Énoncé 4 [♦♦◇]** *caractérisation des fonctions constantes*
Soient $J$ un intervalle de $\mathbb R$ et $f : J \to \mathbb R$ continue. Soit $(I_k)_{k \in K}$ une famille d'intervalles non vides et non réduits à un point. On suppose que $f$ est constante sur chaque $I_k$ et $J = \displaystyle\bigcup_{k \in K} I_k$. Montrer que $f$ est constante.

**Énoncé 5 [♦♦◇]** *se faire de la place dans un ensemble infini*
Soient $E$ un ensemble infini et $F$ un ensemble au plus dénombrable. Montrer que $E$ et $E \cup F$ sont en bijection.
*On pourra remarquer que $E$ contient une partie dénombrable $D$ et que $D$ et $D \cup F$ sont en bijection.*

**Énoncé 6 [♦♦♦]** *espace vectoriel de dimension dénombrable*
Soit $E$ un espace vectoriel admettant une famille génératrice $(e_n)_{n \in \mathbb N}$ dénombrable. Montrer que toutes les familles libres de $E$ sont au plus dénombrables. Si $E$ n'est pas de dimension finie, montrer que toutes les bases de $E$ sont dénombrables.
*Si $(e'_i)_{i \in I}$ est une famille libre de vecteurs de $E$, on pourra considérer, pour $n \in \mathbb N^\star$, $I_n = \left\{ i \in I \mid e'_i \in \operatorname{Vect}(e_1, \dots, e_n) \right\}$.*

**Énoncé 7 [♦♦♦]** *dénombrabilité des extremums*
Soit $f : I \to \mathbb R$ une fonction quelconque, définie sur l'intervalle (non trivial) $I$. On note
$$E = \left\{ a \in \mathbb R \;\middle|\; \exists x \in I,\ f(x) = a \text{ et } f \text{ admet un extremum local en } x \right\}.$$
Montrer que $E$ est au plus dénombrable.

**Énoncé 8 [♦♦♦]** *sous-groupe strict de $(\mathbb R, +)$*
1. Soit $G$ un sous-groupe strict de $(\mathbb R, +)$, c'est-à-dire tel que $G \neq \mathbb R$. Montrer que $\mathbb R \setminus G$ n'est pas au plus dénombrable.
2. *[S'il pleut]* Existe-t-il des sous-groupes stricts de $\mathbb R$ qui ne sont pas au plus dénombrable ? On définit
   $$G = \left\{ x \in \mathbb R \;\middle|\; \lim_{n \to +\infty} \cos\!\left(2^{2^n} \pi x\right) = 1 \right\}.$$
   - a. Montrer que $G$ est un sous-groupe de $(\mathbb R, +)$ et que $\frac13 \notin G$. *Considérer $2^p$ modulo $6$.*
   - b. Soit $(a_p) \in \{0;1\}^{\mathbb N^\star}$. On note $x = \displaystyle\sum_{p=1}^{+\infty} \frac{a_p}{2^{2^p - 1}}$. Pour $n \in \mathbb N^\star$, montrer que $0 \leqslant 2^{2^n - 1} x - \displaystyle\sum_{p=1}^{n} 2^{2^n - 2^p} a_p \leqslant \frac{1}{2^{2^n - 1}}$.
   - c. Montrer qu'il existe $k_n \in \mathbb Z$ tel que $2^{2^n} x - 2k_n \longrightarrow 0$. Conclure que $x \in G$.
   - d. Soit $(b_p) \in \{0;1\}^{\mathbb N^\star}$ telle que $x = \displaystyle\sum_{p=1}^{+\infty} \frac{b_p}{2^{2^p - 1}}$. Montrer que $(a_p)_{p \in \mathbb N} = (b_p)_{p \in \mathbb N}$.
   - e. Conclure que $G$ est infini non dénombrable.

**Énoncé 9 [♦♦♦]** *une infinité de symboles infinis*
On considère une famille de symboles « infini » ($\infty$) disjoints dessinés dans le plan. Ils peuvent être de tailles quelconques, disposés dans n'importe quel sens et pas forcément très bien dessinés. Mais ils restent formés de deux « boucles ». Montrer que cette famille est au plus dénombrable. *On pourra décrire, sans le justifier rigoureusement, les positions relatives possibles de deux de ces symboles.*

---

## Remarques de recopie

- Énoncé 8.2.d : le poly écrit $(a_p)_{p\in\mathbb N} = (b_p)_{p\in\mathbb N}$ alors que les suites sont indexées par $\mathbb N^\star$ (coquille probable : $p \in \mathbb N^\star$).
