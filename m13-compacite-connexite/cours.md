# m13 — Compacité, connexité par arcs

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Espaces vectoriels normés 4/4 — Compacts ; connexes par arcs », `13_compacts_connexes.pdf` (Drive, dossier Cours, id `1a9pyb26rNe9l3dd04qE8oGWYuVsrxq15`), 8 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Parties compactes (1.1 Définition ; 1.2 Propriétés topologiques ; 1.3 Suites dans un compact ; 1.4 Fonctions continues sur un compact) — 2 Parties connexes par arcs (2.1 Définitions ; 2.2 Image continue d'une partie connexe par arcs ; 2.3 Parties connexes par arcs de $\mathbb R$) — 3 Exercices.

Le corps $\mathbb K$ est égal à $\mathbb R$ ou $\mathbb C$. Les espaces vectoriels considérés sont des $\mathbb K$-espaces vectoriels. Une fois pour toutes, on se donne un espace vectoriel normé $(E, \| \ \|)$.

---

## 1 Parties compactes (p. 1)

### 1.1 Définition

**Définition 1 (partie compacte)**
Une partie $K$ de $E$ est dite *compacte* si de <u>toute suite à termes dans $K$</u> on peut <u>extraire une suite convergeant dans $K$</u> *(propriété de Bolzano-Weierstrass)*.

**Remarque 1 (toute suite d'un compact admet une valeur d'adhérence)**
C'est équivalent à dire que toute suite à termes dans $K$ admet une valeur d'adhérence dans $K$.

**Exemples**
- i. *Un <u>segment</u> $[a,b]$ est un compact de $\mathbb R$ (théorème de Bolzano-Weierstrass pour les suites réelles).*
- ii. *Un disque <u>fermé</u> $D_f(a,r)$ est un compact de $\mathbb C$ (théorème de Bolzano-Weierstrass pour les suites complexes).*
- iii. *Une partie finie $K$ (en particulier $\varnothing$) est compacte car par le principe des tiroirs, toute suite à termes dans $K$ admet une suite extraite constante, donc convergente dans $K$.*

### 1.2 Propriétés topologiques

**Proposition 1 (propriétés immédiates)**
Soit $K$ une partie compacte de $E$.
1. La partie $K$ est fermée et bornée.
2. Si $F$ est un fermé de $E$ alors $F \cap K$ est une partie compacte.

**Proposition 2 (produit fini de compacts)**
Soient $(E_1, \| \ \|_1), \dots, (E_p, \| \ \|_p)$ des espaces vectoriels normés. On munit $E_1 \times \dots \times E_p$ de la norme produit
$$\|(x_1, \dots, x_p)\| = \max\left(\|x_1\|_1, \dots, \|x_p\|_p\right).$$
Si $K_1, \dots, K_p$ sont des compacts respectifs de $E_1, \dots, E_p$ alors
$$K_1 \times \dots \times K_p \text{ est un compact de } E_1 \times \dots \times E_p.$$

**Exemple** (p. 2)
*$[a,b]^p$ est un compact de $\mathbb R^p$. Le choix de la norme sur $\mathbb R^p$ importe peu car toutes les normes sont équivalentes sur l'espace vectoriel de <u>dimension finie</u> $\mathbb R^p$.*

**Théorème 3 (caractérisation des compacts EN DIMENSION FINIE)**
Les compacts d'un espace vectoriel normé <u>**DE DIMENSION FINIE**</u> sont exactement ses parties fermées et bornées.

**Exemple 1 (boule fermée)**
Si $E$ est de <u>dimension finie</u>, toute boule fermée de $E$ est compacte car elle est fermée et bornée.

**Exemple 2 (distance atteinte)**
On suppose que $E$ est de dimension finie. Soit $A$ une partie fermée non vide de $E$ et $x \in E$. On définit
$$d(x,A) = \inf_{a \in A} \|x - a\|.$$
Montrer qu'il existe $x_0 \in A$ tel que
$$d(x,A) = \|x - x_0\|.$$

**Exemple 3 (compacité du groupe orthogonal)**
Démontrer que $O_n(\mathbb R)$ est une partie compacte de $\mathscr M_n(\mathbb R)$.

**Exemple 4 (théorème de Riesz : non compacité de la boule unité fermée en dimension infinie)**
1. On suppose que $E$ n'est pas de dimension finie.
   - a. Soient $(e_1, \dots, e_n)$ une famille de vecteurs de $E$. On note $F = \operatorname{Vect}(e_1, \dots, e_n)$. Justifier qu'il existe $y \in E \setminus F$ et $y_0 \in F$ tels que
     $$\|y - y_0\| = d(y,F).$$
   - b. En déduire qu'il existe $e \in E$ tel que
     $$\|e\| = 1 \quad\text{et}\quad d(e,F) = 1.$$
     *Indication : normer $y - y_0$.*
   - c. Démontrer que ni $S(0,1)$ ni $B_f(0,1)$ ne sont compactes. *Elles sont pourtant fermées et bornées…*
2. Montrer que $E$ est de dimension finie si et seulement si sa boule unité fermée est compacte.

### 1.3 Suites dans un compact

**Remarques**
- i. *On sait qu'une suite convergente admet une unique valeur d'adhérence (sa limite). La réciproque est généralement fausse : la suite $(u_n)_n = \left(n\left(1 + (-1)^n\right)\right)_n$ admet $0$ pour seule valeur d'adhérence, mais elle est divergente. Sa suite extraite $(u_{2n})_n$ « s'échappe » vers $+\infty$.*
- ii. *En dimension infinie, il existe des suites bornées sans aucune valeur d'adhérence (théorème de Riesz).*

**Proposition 4 (suite convergente dans un compact)** (p. 3)
1. Une suite à <u>termes dans un compact</u> est convergente si et seulement si elle admet une <u>unique</u> valeur d'adhérence.
2. Une suite bornée d'un espace vectoriel normé <u>**DE DIMENSION FINIE**</u> est convergente si et seulement si elle <u>admet</u> une <u>unique</u> valeur d'adhérence.

### 1.4 Fonctions continues sur un compact

#### 1.4.1 Trois théorèmes fondamentaux

**Théorème 5 (l'image continue d'un compact est un compact)**
Soient $K$ un compact de $E$ et $f : K \to F$ continue. Alors $f(K)$ est un compact de $F$.

**Théorème 6 (théorème des bornes atteintes)**
Soient $K$ un compact non vide de $E$ et $f : K \to \mathbb R$ continue. Alors $f$ est bornée et atteint ses bornes sur $K$ :
$$\exists c, d \in K, \quad f(c) = \min_{x \in K} f(x) \text{ et } f(d) = \max_{x \in K} f(x).$$

**Théorème 7 (théorème de Heine)**
Toute fonction continue sur un compact est uniformément continue sur ce compact.

#### 1.4.2 Exemples

**Exemple 5 (en dimension finie une norme subordonnée est atteinte)**
On suppose que $E$ est $\boxed{\text{de dimension finie}}$ non nulle.
Soit $u \in \mathscr L(E,F)$. Démontrer que
$$\exists x_0 \in S(0,1), \quad \|u(x_0)\| = |\!|\!|u|\!|\!|.$$
*En revanche,* $\boxed{\textit{en dimension infinie, la norme triple n'est généralement pas atteinte}}$.

**Exemple 6 (tarte à la crème)**
Soient $K$ un compact non vide de $E$ et $f : K \to K$ telle que
$$\forall x, y \in K, \quad x \neq y \Longrightarrow \|f(x) - f(y)\| < \|x - y\|.$$
- a. Montrer que $f$ est continue.
- b. Montrer que $f$ admet un unique point fixe $\alpha \in K$.
- c. Soit $(u_n)_n$ une suite telle que
  $$u_0 \in K \quad\text{et}\quad \forall n \in \mathbb N,\ u_{n+1} = f(u_n).$$
  Démontrer que la suite $(u_n)_n$ converge vers $\alpha$.
  *Pour cela, justifier que la suite $(\|u_n - \alpha\|)_n$ converge vers une limite notée $\ell$. Si $\beta$ est une valeur d'adhérence de $(u_n)_n$, montrer ensuite que $\ell = \|\beta - \alpha\| = \|f(\beta) - f(\alpha)\|$.*

**Exemple 7 (une application uniformément continue)** (p. 4)
On pose $E = \mathbb R^2$ et $F = \mathscr C([0,1], \mathbb R)$. On munit $F$ de la norme $\| \ \|_\infty$.
Soit $f : [0,1]^2 \to \mathbb R$ continue. Si $x \in [0,1]$, on pose $f_x : y \in [0,1] \mapsto f(x,y) \in \mathbb R$. On définit
$$\varphi : \begin{array}{ccc} [0,1] & \longrightarrow & F \\ x & \longmapsto & f_x \end{array}.$$
Démontrer que $\varphi$ est continue.

---

## 2 Parties connexes par arcs (p. 4)

### 2.1 Définitions

**Définition 2 (chemin)**
Soient $x$ et $y$ deux points de $E$. Un *chemin de $x$ à $y$* est une fonction <u>continue</u>
$$\gamma : [0,1] \to E \quad \text{telle que} \quad \gamma(0) = x \text{ et } \gamma(1) = y.$$
On dit que les points $x$ et $y$ sont reliés par le chemin $\gamma$ *dans la partie $A$* si en outre $\gamma(t) \in A$ pour tout $t \in [0,1]$.

**Remarque**
*Plus généralement, si $\nu : [a,b] \to A$ est continue et vérifie $\nu(a) = x$ et $\nu(b) = y$, alors il existe un chemin reliant $x$ à $y$ dans $A$. Il suffit de considérer $\gamma : t \in [0,1] \mapsto \nu(a + t(b-a)) \in A$.*

**Définition 3 (partie connexe par arcs)**
Une partie $A$ de $E$ est dite *connexe par arcs* si tous les points $x$ et $y$ de $A$ sont reliés par un chemin dans $A$.

**Exemples**
- i. *Un plan privé d'un nombre fini de points est connexe par arcs.*
- ii. *Si $\dim E \geqslant 2$, alors $E$ privé d'un nombre fini de points est connexes par arcs : en évitant ces points, on peut relier $x$ à $y$ en restant dans un plan contenant $x$ et $y$.*

**Proposition 8 (partie étoilée)**
1. Une partie $A$ est dite *étoilée* s'il existe $a \in A$ tel que
   $$\forall x \in A, \quad [a,x] \subset A.$$
   Les parties étoilées sont connexes par arcs.
2. Les convexes (en particulier les sous-espaces vectoriels ou affines) sont connexes par arcs.

*Démonstration.* Évidences. ⊠

**Remarques**
- i. *Dans un plan euclidien, un cercle est connexe par arcs, mais n'est pas étoilé.*
- ii. *L'intersection de deux connexes par arcs n'est généralement pas connexe par arcs, comme l'illustre le cas d'un cercle et d'une droite sécante dans un plan euclidien.*

**Remarque 2 (composantes connexes par arcs)** (p. 5)
Soit $A$ une partie de $E$. Pour deux points $x, y \in A$, on note
$$x \rightsquigarrow y \text{ s'il existe un chemin de } x \text{ à } y \text{ dans } A.$$
Il est clair que $\rightsquigarrow$ est une relation d'équivalence sur $A$.
- Les classes d'équivalence sont appelées les *composantes connexes par arcs* de $A$. Chaque classe est connexe par arcs.
- $A$ est la réunion de ses composantes connexes par arcs.
- Les composantes connexes par arcs sont deux à deux disjointes (et il n'existe aucun chemin dans $A$ allant de l'une à l'autre).

### 2.2 Image continue d'une partie connexe par arcs

**Théorème 9 (image continue d'un connexe par arcs)**
L'image d'un connexe par arcs par une fonction continue est un connexe par arcs.

**Exemple**
*Si $\dim E \geqslant 2$, la sphère unité $S(0,1)$ de $E$ est connexe par arcs en tant qu'image du connexe par arcs $E \setminus \{0_E\}$ par l'application continue $x \mapsto \dfrac{x}{\|x\|}$.*

### 2.3 Parties connexes par arcs de $\mathbb R$

**Proposition 10 (connexes par arcs de $\mathbb R$)**
Les connexes par arcs de $\mathbb R$ sont exactement ses parties convexes, c'est-à-dire les intervalles de $\mathbb R$.

**Corollaire 11 (théorème des valeurs intermédiaires)**
Soient $A$ un connexe par arcs de $E$ et $f : A \to \mathbb R$ continue. Alors $f(A)$ est un intervalle de $\mathbb R$.

*Démonstration.* En tant qu'image continue d'un connexe par arcs, $f(A)$ est un connexe par arcs de $\mathbb R$, c'est-à-dire un intervalle de $\mathbb R$. ⊠

**Exemple 8 (plongement continu d'un carré dans une droite ?)**
Existe-il une fonction continue et injective de $[0,1]^2$ dans $\mathbb R$ ?

---

## 3 Exercices (p. 6–8)

### Compacité

**Énoncé 1 [♦◇◇]** *compacts emboîtés*
Soit $(K_n)_{n \in \mathbb N}$ une suite décroissante (pour l'inclusion) de parties fermées non vides de $E$, telle que $K_0$ est compact.
Montrer que $\displaystyle\bigcap_{n \in \mathbb N} K_n \neq \varnothing$. Donner un contre-exemple dans le cas où aucun des $K_n$ n'est compact.

**Énoncé 2 [♦◇◇]** *distances convergentes*
On suppose que $E$ est de dimension finie. Soit $(u_n)_{n \in \mathbb N}$ une suite d'éléments de $E$ telle que pour tout $x \in E$, la suite $(\|u_n - x\|)_n$ converge.
Démontre que la suite $(u_n)_n$ est convergente. (Commencer par démontrer l'existence d'une valeur d'adhérence.)

**Énoncé 3 [♦◇◇]** *une partie compacte*
On suppose que $E$ est de dimension finie. Soit $(a_1, \dots, a_d) \in E^d$. On pose
$$K = \left\{ x \in E \;\middle|\; \prod_{k=1}^d \|x - a_k\| \leqslant 1 \right\}.$$
Montrer que $K$ est un compact de $E$.

**Énoncé 4 [♦♦◇]** *somme de deux parties*
Si $A$ et $B$ sont deux parties de $E$, on note
$$A + B = \{a + b \mid (a,b) \in A \times B\}.$$
- a. Si $A$ et $B$ sont compactes, montrer que $A + B$ est compacte.
- b. Si $A$ est compacte et $B$ est fermée, montrer que $A + B$ est fermée.
- c. Donner un exemple avec $A$ et $B$ fermées et $A + B$ non fermée.

**Énoncé 5 [♦♦◇]** *union de boules fermées de même rayon*
Soient $r > 0$ et $A$ une partie non vide de $E$.
- a. On suppose que $A$ est une partie compacte de $E$. Montrer que $\displaystyle\bigcup_{a \in A} B_f(a,r)$ est une partie fermée bornée de $E$.
- b. On suppose que $A$ est une partie fermée bornée de $E$ et que $E$ est de dimension finie. Montrer que $\displaystyle\bigcup_{a \in A} B_f(a,r)$ est une partie compacte de $E$.

**Énoncé 6 [♦♦◇]** *union de segments*
Soient $A$ et $B$ deux compacts de $E$. On définit $K = \displaystyle\bigcup_{(a,b) \in A \times B} [a,b]$, où $[a,b] := \{(1-t)a + tb \mid t \in [0,1]\}$ désigne le segment reliant $a$ à $b$. Démontrer que $K$ est un compact de $E$.

**Énoncé 7 [♦♦◇]** *sous-groupe de $GL_n(\mathbb R)$*
Soit $G$ un sous-groupe borné de $GL_n(\mathbb R)$. Montrer que $G \cap \mathscr S_n^{++}(\mathbb R) = \{I_n\}$.

**Énoncé 8 [♦♦◇]** *suites de Cauchy*
On dit qu'une suite $(u_n)_{n \in \mathbb N}$ à termes dans $E$ est une *suite de Cauchy* si
$$\forall \varepsilon > 0 \quad \exists n_0 \in \mathbb N \quad \forall p \geqslant n_0 \quad \forall q \geqslant n_0, \quad \|u_p - u_q\| \leqslant \varepsilon.$$
- a. Montrer qu'une suite convergente est une suite de Cauchy.
- b. Montrer qu'une suite de Cauchy est une suite bornée.
- c. On suppose que $E$ est de dimension finie. Montrer qu'une suite de Cauchy est une suite convergente.

**Énoncé 9 [♦♦◇]** *une partie compacte de $\mathscr S_n(\mathbb R)$*
Soient $[a,b]$ un intervalle compact de $\mathbb R$. On note $C := \left\{ M \in \mathscr S_n(\mathbb R) \;\middle|\; \operatorname{Sp}(M) \subset [a,b] \right\}$.
Démontrer que $C$ est une partie compacte de $\mathscr S_n(\mathbb R)$.

**Énoncé 10 [♦♦♦]** *polynômes scindés* (p. 7)
Soient $n \in \mathbb N$ et $d \in [\![0,n]\!]$. On munit $\mathbb R_n[X]$ de la norme
$$\left\| \sum_{k=0}^n a_k X^k \right\| = \sum_{k=0}^n |a_k|.$$
- a. Montrer que l'ensemble $U_d$ des polynômes réels unitaires de degré $d$ est un fermé de $\mathbb R_n[X]$.
- b. Soient $P \in U_d$ et $z \in \mathbb C$ une racine de $P$. Montrer que $|z| \leqslant \|P\|$.
- c. On note $\Gamma_d$ l'ensemble des polynômes unitaires de degré $d$ et scindés sur $\mathbb R$.
  Montrer que $\Gamma_d$ est une partie fermée de $\mathbb R_n[X]$.
- d. Montrer que l'ensemble $S_n$ des polynômes unitaires et scindés de $\mathbb R_n[X]$ est une partie fermée de $\mathbb R_n[X]$.
- e. On note $\Delta_n$ l'ensemble des polynômes unitaires de $\mathbb R_n[X]$ simplement scindé sur $\mathbb R$. Montrer que l'adhérence de $\Delta_n$ est égale à $S_n$.

### Continuité (et compacité)

**Énoncé 11 [♦◇◇]** *application de limite infinie*
On suppose que $E$ est de dimension finie. Soit $f : E \to F$ une fonction continue. On suppose que
$$\lim_{\|x\| \to +\infty} \|f(x)\| = +\infty.$$
- a. Soit $K$ un compact de $F$. Montrer que $f^{-1}(K)$ est un compact de $E$.
- b. Montrer que $\|f\|$ admet un minimum.

**Énoncé 12 [♦◇◇]** *CNS pour qu'un fermé de $GL_n(\mathbb R)$ soit un compact*
Soient $n$ un entier strictement positif et $\|\cdot\|$ une norme sur $\mathscr M_n(\mathbb R)$.
- a. Pour tout réel $c > 0$, on pose $H_c = \left\{ M \in \mathscr M_n(\mathbb R) \;\middle|\; \|M\| \leqslant c \text{ et } |\det M| \geqslant \frac1c \right\}$. Montrer que $H_c$ est un compact de $\mathscr M_n(\mathbb R)$.
- b. Soit $K$ une partie de $GL_n(\mathbb R)$. On suppose $K$ fermée dans $\mathscr M_n(\mathbb R)$. Établir l'équivalence entre
  - i) $K$ est un compact de $\mathscr M_n(\mathbb R)$ ;
  - ii) il existe $c > 0$ tel que $K \subset H_c$.

**Énoncé 13 [♦◇◇]** *une limite*
Soient $K$ un compact de $E$, $B$ la boule unité ouverte de $F$ et $f$ une fonction continue de $K$ dans $B$.
Si $(x_n)_n \in K^{\mathbb N}$, montrer que la suite $\left(\|f(x_n)\|^n\right)_{n \in \mathbb N}$ converge et déterminer sa limite.

**Énoncé 14 [♦♦◇]** *bijection réciproque continue*
Soient $K$ un compact non vide de $E$ et $f : K \to F$ continue et injective.
Montrer que $f^{-1} : f(K) \to K$ est continue.

**Énoncé 15 [♦♦◇]** *deux théorèmes de point fixe*
On suppose que $E$ est de dimension finie. Soient $C$ un fermé non vide de $E$ et $f : C \to C$.
- a. On suppose que $f$ est une application $k$-lipschitzienne, avec $k \in [0,1[$. On considère une suite $(x_n)$ telle que $x_0 \in C$ et $\forall n \in \mathbb N$, $x_{n+1} = f(x_n)$. Montrer que $\sum(x_{n+1} - x_n)$ converge, puis que $f$ admet un unique point fixe.
- b. On suppose maintenant que $C$ est compact convexe non vide et que $f$ est $1$-lipschitzienne. Montrer que $f$ admet un point fixe. *Indication : considérer $f_n : x \mapsto \frac1n a + \left(1 - \frac1n\right)f(x)$ pour $n \in \mathbb N^\star$, où $a$ est un point de $C$.*

**Énoncé 16 [♦♦♦]** *graphe fermé*
On suppose que $F$ est de dimension finie. Soient $A$ une partie (non vide) de $E$ et $f : A \to F$. Le graphe de $f$ est
$$G = \left\{ (x,y) \in A \times F \;\middle|\; y = f(x) \right\}.$$
- a. Si $f$ est continue et $A$ est fermé, montrer que $G$ est une partie fermée de $E \times F$ (pour la norme d'espace produit).
- b. Si $G$ est fermé et $f$ est bornée, montrer que $f$ est continue.
- c. Dans le cas $E = F = A = \mathbb R$, donner un exemple de fonction $f$ telle que $G$ est fermé et $f$ n'est pas continue.

**Énoncé 17 [♦♦◇]** *un compact de $\mathscr L(E,F)$* (p. 8)
Soient $C_E$ un compact d'intérieur non vide de $E$ et $C_F$ un compact de $F$. On note
$$K = \{u \in \mathscr L(E,F) \mid u(C_E) \subset C_F\}.$$
- a. Montrer que $K \subset \mathscr L_c(E,F)$ et qu'il existe $A \in \mathbb R_+$ tel que
  $$\forall u \in K, \ |\!|\!|u|\!|\!| \leqslant A.$$
- b. On suppose $E$ et $F$ de dimension finie. Montrer que $K$ est un compact de $\mathscr L(E,F)$.
- c. $K$ est-il toujours non vide ?

### Connexité par arcs

**Énoncé 18 [♦◇◇]** *l'image est un segment…*
On suppose que $E$ est de dimension finie. Soit $g : E \to \mathbb R$ une fonction continue. Montrer que l'image par $g$ d'une boule fermée de $E$ est un segment de $\mathbb R$.

**Énoncé 19 [♦◇◇]** *points diamétralement opposés*
Montrer qu'à tout instant, il existe sur terre deux points diamétralement opposés de même température.

**Énoncé 20 [♦♦◇]** *matrices nilpotentes*
Soit $\mathscr N$ l'ensemble des matrices nilpotentes de $\mathscr M_n(\mathbb C)$. Montrer que $\mathscr N$ est une partie fermée et connexe par arcs de $\mathscr M_n(\mathbb C)$.

**Énoncé 21 [♦♦◇]** *deux théorèmes d'analyse*
Soient $I$ un intervalle de $\mathbb R$ et $f : I \to \mathbb R$ une fonction continue. On définit
$$T = \left\{ (x,y) \in \mathbb R^2 \;\middle|\; x \in I \text{ et } x < y \right\}$$
et
$$\varphi : \begin{array}{ccc} T & \longrightarrow & \mathbb R \\ (x,y) & \longmapsto & \dfrac{f(y) - f(x)}{y - x} \end{array}.$$
- a. Montrer que $\varphi(T)$ est un intervalle de $\mathbb R$.
- b. *Caractérisation des fonctions injectives et continues.* On suppose que $f$ est injective sur $I$. Montrer que $f$ est strictement monotone sur $I$.
- c. *Théorème de Darboux.* On suppose <u>que</u> $f$ est dérivable. Montrer que $f'(I)$ est un intervalle de $\mathbb R$. *Indication : on pourra montrer que $\varphi(T) \subset f'(I) \subset \overline{\varphi(T)}$.*

**Énoncé 22 [♦♦◇]** *connexité par arcs et $GL_n(\mathbb K)$*
Soit $n \in \mathbb N^\star$.
- a. Montrer que $GL_n(\mathbb R)$ n'est pas connexe par arcs.
- b. Montrer que $GL_n(\mathbb C)$ est connexe par arcs. {*On pourra relier $M \in GL_n(\mathbb C)$ à $I_n$ par un chemin dans $GL_n(\mathbb C)$.*

**Énoncé 23 [♦♦◇]** *connexité par arcs de $SO_n(\mathbb R)$*
- a. Montrer que $SO_n(\mathbb R)$ est connexe par arcs.
- b. Déterminer les composantes connexes par arcs de $O_n(\mathbb R)$.

**Énoncé 24 [♦♦♦]** *complémentaire d'un sous-espace vectoriel*
On suppose que $\mathbb K = \mathbb R$. Soit $F$ un sous-espace vectoriel de $E$.
- a. On suppose que $F$ n'est ni égal à $E$, ni un hyperplan de $E$. Montrer que $E \setminus F$ est connexe par arcs.
  *Si une ligne droite ne relie pas $x$ à $y$ dans $E \setminus F$, se placer dans un plan affine $P$ contenant $x$ et $y$ tel que $P \cap F$ est un singleton.*
- b. Montrer que $E \setminus F$ est connexe par arcs, sauf si $F$ est un hyperplan fermé de $E$.
- c. Dans le cas $\mathbb K = \mathbb C$, montrer que $E \setminus F$ est toujours connexe par arcs. *Considérer la structure de $\mathbb R$-espace vectoriel de $E$.*

---

## Remarques de recopie

- p. 4, Exemples ii : « est connexes par arcs ».
- p. 5, Exemple 8 : « Existe-il » (lire « Existe-t-il »).
- p. 6, Énoncé 2 : « Démontre que » (lire « Démontrer que »).
- p. 8, Énoncé 21 : $T = \{(x,y) \in \mathbb R^2 \mid x \in I \text{ et } x < y\}$ (probablement $x, y \in I$) ; Énoncé 22.b : accolade parasite « {On pourra ».
