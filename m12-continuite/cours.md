# m12 — Continuité

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Espaces vectoriels normés 3/4 — Continuité », `12_continuité.pdf` (Drive, dossier Cours, id `1Rs0dRkU6BNsunggQ51wvZb8tCkWx75zm`), 14 pages. C'est la numérotation de référence de ce fichier.
- Version « spéciale » (chapitre fait à distance, preuves tapées) : `12_continuité_en_babouchet.pdf` (id `1s8GW3PC5iciGfJYnxvU6iqyzrGSfKyfE`), 12 pages, numérotation propre. Ses démonstrations sont recopiées en fin de fichier, rattachées aux énoncés du poly principal.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly principal.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Limites d'une fonction (1.1 Définitions ; 1.2 Propriétés ; 1.3 Continuité en un point) — 2 Fonctions continues, uniformément continues et lipschitziennes (2.1 Continuité et opérations ; 2.2 Uniforme continuité et fonctions lipschitziennes ; 2.3 Image réciproque d'un ouvert ou d'un fermé par une fonction continue) — 3 Continuité des applications (multi)linéaires (3.1 Application linéaire continue et norme subordonnée ; 3.2 Application multilinéaire et continuité ; 3.3 Espace de départ de dimension finie : applications linéaires, multilinéaires et polynomiales ; 3.4 Version matricielle) — 4 Exercices.

Le corps $\mathbb K$ est égal à $\mathbb R$ ou $\mathbb C$. Les espaces vectoriels considérés sont des $\mathbb K$-espaces vectoriels. Une fois pour toutes, on se donne deux espaces vectoriels normés $(E, \| \ \|)$ et $(F, \| \ \|)$.
Il s'agit d'étendre aux espaces vectoriels normés les résultats de première année concernant les fonctions continues de variable réelle à valeurs dans $\mathbb R$ ou $\mathbb C$.
On s'intéresse donc aux fonctions $f : A \to F$ définies sur une partie $A$ (non vide) de $E$.

---

## 1 Limites d'une fonction (p. 1)

### 1.1 Définitions

**Définition 1 (limite)**
Soient $A$ une partie non vide de $E$ et $a \in \overline A$. Soient $f : A \to F$ et $\ell \in F$. On dit que $f(x)$ *tend vers $\ell$ quand $x$ tend vers $a$*, ce que l'on note
$$f(x) \underset{x \to a}{\longrightarrow} \ell$$
si
$$\boxed{\forall \varepsilon > 0 \quad \exists \alpha > 0 \quad \forall x \in B_f(a,\alpha) \cap A, \quad \|f(x) - \ell\| \leqslant \varepsilon}.$$

**Théorème 1 (caractérisation séquentielle)**
Soient $A$ une partie de $E$, $a \in \overline A$, $f : A \to F$ et $\ell \in F$. Il y a équivalence entre
- i) $f(x) \underset{x \to a}{\longrightarrow} \ell$ ;
- ii) pour <u>toute</u> suite $(x_n)_{n \in \mathbb N} \in A^{\mathbb N}$ de limite $a$, la suite $\left(f(x_n)\right)_{n \in \mathbb N}$ a pour limite $\ell$.

*Démonstration.* Comme en première année.
$\boxed{i) \Longrightarrow ii)}$ On suppose que
$$\forall \varepsilon > 0 \quad \exists \alpha > 0 \quad \forall x \in B_f(a,\alpha) \cap A, \quad \|f(x) - \ell\| \leqslant \varepsilon.$$
Soit $(x_n)_{n \in \mathbb N} \in A^{\mathbb N}$ une suite de limite $a$. On sait que
$$\forall \alpha > 0 \quad \exists n_0 \in \mathbb N \quad \forall n \geqslant n_0, \quad \underbrace{\|x_n - a\| \leqslant \alpha}_{x_n \in B_f(a,\alpha)}.$$
Ces deux informations donnent
$$\forall \varepsilon > 0 \quad \exists n_0 \in \mathbb N \quad \forall n \geqslant n_0, \quad \|f(x_n) - \ell\| \leqslant \varepsilon,$$
c'est-à-dire $\lim f(x_n) = \ell$.
$\boxed{ii) \Longrightarrow i)}$ On suppose $ii)$. On montre $i)$ par l'absurde (ce qui crache en fait une contraposée). On suppose donc que
$$\exists \varepsilon > 0 \quad \forall \alpha > 0 \quad \exists x \in B_f(a,\alpha) \cap A, \quad \|f(x) - \ell\| > \varepsilon.$$
On fixe un tel $\varepsilon > 0$. Pour tout $n \in \mathbb N$, en choisissant $\alpha = \dfrac{1}{2^n}$ on obtient un vecteur $x_n$ tel que (p. 2)
$$x_n \in B_f\left(a, \frac{1}{2^n}\right) \cap A \quad\text{et}\quad \|f(x_n) - \ell\| > \varepsilon.$$
La suite $(x_n)_n$ est à termes dans $A$. Comme $\|x_n - a\| \leqslant \dfrac{1}{2^n}$, on observe que la suite $(x_n)_n$ converge vers $a$. D'après $ii)$, la suite $\left(f(x_n)\right)_n$ converge vers $\ell$. Or
$$\forall n \in \mathbb N, \quad \|f(x_n) - \ell\| > \varepsilon.$$
Un passage à la limite donne la contradiction $\|\ell - \ell\| \geqslant \varepsilon$. ⊠

**Corollaire 2 (unicité de la limite)**
Si $f(x)$ admet une limite $\ell$ quand $x$ tend vers $a$, alors $\ell$ est unique. On l'appelle *la limite de $f(x)$ quand $x$ tend vers $a$* et on note $\displaystyle\lim_{x \to a} f(x) := \ell$.

*Démonstration.* On considère une suite $(x_n)_n \in A^{\mathbb N}$ telle que $\lim x_n = a$. Il en existe au moins une car $a \in \overline A$. On sait alors que $\lim f(x_n) = \ell$. L'unicité de $\ell$ provient de l'unicité de la limite d'une suite. ⊠

**Définition 2 (extensions du concept de limite)**
Soient $A$ une partie non vide de $E$ et $f : A \to F$.
1. *limite quand $\|x\| \to +\infty$*
   On suppose que $A$ n'est pas une partie bornée de $E$. Soit $\ell \in F$. On dit que $f(x)$ *tend vers $\ell$ quand $\|x\|$ tend vers $+\infty$* si
   $$\forall \varepsilon > 0 \quad \exists r > 0 \quad \forall x \in A, \quad \|x\| \geqslant r \Longrightarrow \|f(x) - \ell\| \leqslant \varepsilon.$$
2. *limite en $+\infty$ quand $A \subset \mathbb R$*
   On suppose que $A$ est une partie non majorée de $\mathbb R$. On dit que $f(x)$ *tend vers $\ell$ quand $x$ tend vers $+\infty$*, si
   $$\forall \varepsilon > 0 \quad \exists r > 0 \quad \forall x \in A, \quad x \geqslant r \Longrightarrow \|f(x) - \ell\| \leqslant \varepsilon.$$
3. *limite en $-\infty$ quand $A \subset \mathbb R$*
   On suppose que $A$ est une partie non minorée de $\mathbb R$. On dit que $f(x)$ *tend vers $\ell$ quand $x$ tend vers $-\infty$*, si
   $$\forall \varepsilon > 0 \quad \exists r > 0 \quad \forall x \in A, \quad x \leqslant -r \Longrightarrow \|f(x) - \ell\| \leqslant \varepsilon.$$
4. *limite $+\infty$ quand $f$ est à valeurs réelles*
   On suppose que $F = \mathbb R$ et $a \in \overline A$. On dit que $f(x)$ *tend vers $+\infty$ quand $x$ tend vers $a$*, si
   $$\forall r > 0 \quad \exists \alpha > 0 \quad \forall x \in B_f(a,\alpha) \cap A, \quad f(x) \geqslant r.$$
5. *limite $-\infty$ quand $f$ est à valeurs réelles*
   On suppose que $F = \mathbb R$ et $a \in \overline A$. On dit que $f(x)$ *tend vers $-\infty$ quand $x$ tend vers $a$*, si
   $$\forall r > 0 \quad \exists \alpha > 0 \quad \forall x \in B_f(a,\alpha) \cap A, \quad f(x) \leqslant -r.$$

### 1.2 Propriétés

La caractérisation séquentielle permet, comme en première année, de démontrer toutes les propriétés qui suivent en utilisant les propriétés des limites de suites.

**Proposition 3 (combinaisons linéaires et composée)** (p. 3)
1. Soient $A$ une partie non vide de $E$, $a \in \overline A$ et $f, g : A \to F$. On suppose que
   $$\lim_{x \to a} f(x) = \ell_f \in F \quad\text{et}\quad \lim_{x \to a} g(x) = \ell_g \in F.$$
   Soient $\lambda, \mu : A \to \mathbb K$. On suppose que
   $$\lim_{x \to a} \lambda(x) = \lambda \in \mathbb K \quad\text{et}\quad \lim_{x \to a} \mu(x) = \mu \in \mathbb K.$$
   Alors
   $$\lim_{x \to a} \left(\lambda(x)f(x) + \mu(x)g(x)\right) = \lambda\ell_f + \mu\ell_g.$$
2. Soient $B$ une partie de $F$, $b \in \overline B$ et $g : B \to G$ où $G$ est un $\mathbb K$-espace vectoriel normé.
   Soient $A$ une partie non vide de $E$, $a \in \overline A$ et $f : A \to B$.
   On suppose que
   $$\lim_{x \to a} f(x) = b \quad\text{et}\quad \lim_{y \to b} g(y) = \ell \in G.$$
   Alors
   $$\lim_{x \to a} g(f(x)) = \ell.$$

**Proposition 4 (applications à valeurs scalaires)**
Soient $A$ une partie non vide de $E$, $a \in \overline A$ et $f, g : A \to \mathbb K$. On suppose que
$$\lim_{x \to a} f(x) = \ell_f \in \mathbb K \quad\text{et}\quad \lim_{x \to a} g(x) = \ell_g \in \mathbb K.$$
Alors
$$\lim_{x \to a} f(x)g(x) = \ell_f \ell_g.$$
Si de plus $\ell_g \neq 0_{\mathbb K}$, alors
$$\lim_{x \to a} \frac{f(x)}{g(x)} = \frac{\ell_f}{\ell_g}.$$

**Proposition 5 (application à valeurs dans un espace produit)**
Soient $(F_1, \| \ \|_1), \dots, (F_p, \| \ \|_p)$ des espaces vectoriels normés. On munit $F_1 \times \dots \times F_p$ de la norme produit
$$\|(x_1, \dots, x_p)\| = \max\left(\|x_1\|_1, \dots, \|x_p\|_p\right).$$
Soient $A$ une partie non vide de $E$, $a \in \overline A$ et
$$f : \begin{array}{ccc} A & \longrightarrow & F_1 \times \dots \times F_p \\ x & \longmapsto & \left(f_1(x), \dots, f_p(x)\right) \end{array}.$$
Soit $(\ell_1, \dots, \ell_p) \in F_1 \times \dots \times F_p$. Alors
$$\lim_{x \to a} f(x) = (\ell_1, \dots, \ell_p) \iff \left(\forall j \in [\![1,p]\!],\ \lim_{x \to a} f_j(x) = \ell_j\right).$$
*(limite composante par composante)*

**Proposition 6 (cas de la dimension finie)** (p. 4)
On suppose que $F$ est de dimension finie. Soient $(e_1, \dots, e_n)$ une base de $F$.
Soient $A$ une partie non vide de $E$, $a \in \overline A$ et $f : A \to F$. On considère les fonctions $f_i : A \to F$ telles que
$$\forall x \in A, \quad f(x) = f_1(x)e_1 + \dots + f_n(x)e_n.$$
Soit $\ell \in F$ que l'on décompose dans la base considérée :
$$\ell = \ell_1 e_1 + \dots + \ell_n e_n.$$
Alors
$$\lim_{x \to a} f(x) = \ell \iff \left(\forall i \in [\![1,n]\!],\ \lim_{x \to a} f_i(x) = \ell_i\right).$$
*(limite coordonnée par coordonnée)*

### 1.3 Continuité en un point

**Définition 3 (continuité ponctuelle)**
Soient $A$ une partie non vide de $E$, $f : A \to F$ et $a \in A$. On dit que $f$ *est continue en $a$* si
$$\boxed{\lim_{x \to a} f(x) = f(a)}.$$

**Théorème 7 (caractérisation séquentielle)**
Soient $A$ une partie non vide de $E$, $f : A \to F$ et $a \in A$. Il y a équivalence entre
- i) la fonction $f$ est continue en $a$ ;
- ii) pour <u>toute</u> suite $(x_n)_{n \in \mathbb N} \in A^{\mathbb N}$ de limite $a$, la suite $\left(f(x_n)\right)_{n \in \mathbb N}$ a pour limite $f(a)$.

*Démonstration.* Traduction de l'énoncé déjà connu pour les limites. ⊠

**Remarques**
- i. *Soient $A$ une partie non vide de $E$, $f, g : A \to F$ et $\lambda, \mu : A \to \mathbb K$. Soit $a \in A$. Si $f, g, \lambda, \mu$ sont continues en $a$ alors $\lambda f + \mu g$ est continue en $a$.*
- ii. *Soient $B$ une partie de $F$ et $g : B \to G$ où $G$ est un $\mathbb K$-espace vectoriel normé.*
  *Soient $A$ une partie non vide de $E$ et $f : A \to B$. Soit $a \in A$.*
  *Si $f$ est continue en $a$ et $g$ est continue en $f(a)$ alors $g \circ f$ est continue en $a$.*
- iii. *Soient $A$ une partie non vide de $E$, $f, g : A \to \mathbb K$ et $a \in A$. Si $f$ et $g$ sont continues en $a$ alors $fg$ est continue en $a$. Si de plus $g(a) \neq 0_{\mathbb K}$, alors $\dfrac fg$ est continue en $a$.*

---

## 2 Fonctions continues, uniformément continues et lipschitziennes (p. 4)

### 2.1 Continuité et opérations

**Définition 4 (fonction continue sur une partie)**
Soient $A \subset E$ et $f : A \to F$. La fonction $f$ est *continue sur $A$* si $f$ est continue en tout point de $A$.

**Proposition 8 (combinaison linéaire, composition, fonctions à valeurs scalaires)** (p. 5)
1. Soient $A$ une partie non vide de $E$, $f, g : A \to F$ et $\lambda, \mu : A \to \mathbb K$. Si $f, g, \lambda, \mu$ sont continues sur $A$ alors $\lambda f + \mu g$ est continue sur $A$.
2. Soient $B$ une partie de $F$ et $g : B \to G$ où $G$ est un $\mathbb K$-espace vectoriel normé.
   Soient $A$ une partie non vide de $E$ et $f : A \to B$.
   Si $f$ est continue sur $A$ et $g$ est continue sur $B$ alors $g \circ f$ est continue sur $A$.
3. Soient $A$ une partie non vide de $E$ et $f, g : A \to \mathbb K$. Si $f$ et $g$ sont continues sur $A$ alors $fg$ est continue sur $A$. Si de plus $g$ ne s'annule pas, alors $\dfrac fg$ est continue sur $A$.

**Exemple 1 (une fonction continue est caractérisée par l'image d'une partie dense)**
Soient $A$ une partie non vide de $E$ et $f, g : A \to F$ continues. On suppose qu'il existe une partie $Q$ de $A$ telle que
$$Q \text{ est dense dans } A \quad\text{et}\quad \forall x \in Q,\ f(x) = g(x).$$
Montrer que $f = g$.

### 2.2 Uniforme continuité et fonctions lipschitziennes

**Remarque 1 (fonction continue)**
Soient $A$ une partie non vide de $E$ et $f : A \to F$. La fonction $f$ est continue sur $A$ si
$$\forall a \in A \quad \forall \varepsilon > 0 \quad \exists \alpha > 0 \quad \forall x \in B_f(a,\alpha) \cap A, \quad \|f(x) - f(a)\| \leqslant \varepsilon.$$
Le réel $\alpha$ dépend de $\varepsilon$, **mais aussi de $a$**.

**Définition 5 (fonction uniformément continue)**
Soient $A$ une partie non vide de $E$ et $f : A \to F$. La fonction $f$ est *uniformément continue sur $A$* si
$$\boxed{\forall \varepsilon > 0 \quad \exists \alpha > 0 \quad \forall x, y \in A, \quad \|x - y\| \leqslant \alpha \Longrightarrow \|f(x) - f(y)\| \leqslant \varepsilon}.$$
Le réel $\alpha$ dépend seulement de $\varepsilon$, **mais pas de $x$ et $y$**.

**Exemple 2 (propriété classique des fonctions uniformément continues)**
Soit $f : E \to F$ une fonction uniformément continue. Montrer qu'il existe $A, B \in \mathbb R_+$ tels que
$$\forall x \in E, \quad \|f(x)\|_F \leqslant A\|x\|_E + B.$$

**Exemple 3 (montrer qu'une fonction n'est pas uniformément continue)**
- a. Soient $A$ une partie non vide de $E$ et $f : A \to F$ uniformément continue sur $A$.
  Soient $(u_n)_n$ et $(v_n)_n$ deux suites à termes dans $A$. Montrer que
  $$\lim(u_n - v_n) = 0_E \Longrightarrow \lim\left(f(u_n) - f(v_n)\right) = 0_F.$$
- b. Montrer que $f : x \mapsto x^2$ et $g : x \mapsto \sin\left(x^2\right)$ ne sont pas uniformément continue sur $\mathbb R_+$.

**Définition 6 (fonction lipschitzienne)** (p. 6)
Soient $A$ une partie non vide de $E$, $f : A \to F$ et $K \in \mathbb R_+$. La fonction $f$ est *$K$-lipschitzienne sur $A$* si
$$\boxed{\forall (x,y) \in A^2, \quad \|f(x) - f(y)\| \leqslant K\|x - y\|}.$$

**Proposition 9 (fonction norme)**
La fonction $\| \ \| : E \to \mathbb R_+$ est $1$-lipschitzienne sur $E$.

**Proposition 10 (implications évidentes)**
Soient $A$ une partie non vide de $E$ et $f : A \to F$. Alors
$$f \text{ est lipschitzienne sur } A \Longrightarrow f \text{ est uniformément continue sur } A \Longrightarrow f \text{ est continue sur } A.$$
Les réciproques sont généralement fausses.

**Exemple 4 (caractère lipschitzien de la distance à une partie)**
Soit $A$ une partie non vide $E$. Si $x \in E$, la *distance de $x$ à $A$* est
$$d(x,A) = \inf_{a \in A} \|x - a\|.$$
Montrer que pour tous $x, y \in E$,
$$|d(x,A) - d(y,A)| \leqslant \|x - y\|.$$

### 2.3 Image réciproque d'un ouvert ou d'un fermé par une fonction continue

**Théorème 11 (ouverts, fermés et continuité)**
Soient $A$ une partie non vide de $E$ et $f : A \to F$ une fonction continue.
1. Si $U$ est un ouvert de $F$ alors $f^{-1}(U)$ est un ouvert relatif de $A$.
2. Si $V$ est un fermé de $F$ alors $f^{-1}(V)$ est un fermé relatif de $A$.

**Corollaire 12 (cas d'une fonction définie sur $E$ tout entier)**
Soit $f : E \to F$ une fonction continue.
1. Si $U$ est un ouvert de $F$ alors $f^{-1}(U)$ est un ouvert de $E$.
2. Si $V$ est un fermé de $F$ alors $f^{-1}(V)$ est un fermé de $E$.

*Démonstration.* Les ouverts et les fermés relatifs de $E$ sont les ouverts et les fermés de $E$. ⊠

**Exemple 5 (montrer qu'une partie est ouverte ou fermée)**
Dans $E$, démontrer que les boules ouvertes sont ouvertes, les boules fermées sont fermées et les sphères sont fermées.

---

## 3 Continuité des applications (multi)linéaires (p. 7)

### 3.1 Application linéaire continue et norme subordonnée

**Théorème 13 (critère de continuité d'une application linéaire)**
Soit $u \in \mathscr L(E,F)$. L'application linéaire $u$ est continue si et seulement si
$$\exists C \in \mathbb R_+ \quad \forall x \in E, \quad \|u(x)\| \leqslant C\|x\|.$$

**Définition 7 ($\mathscr L_c(E,F)$ et norme d'opérateur)**
1. On note
   $$\mathscr L_c(E,F) := \mathscr L(E,F) \cap \mathscr C(E,F)$$
   l'ensemble des applications linéaires continues de $E$ dans $F$. C'est un sous-espace vectoriel de $\mathscr L(E,F)$.
2. ($E \neq \{0\}$) Si $u \in \mathscr L_c(E,F)$, on pose
   $$|\!|\!|u|\!|\!| := \sup_{x \neq 0} \frac{\|u(x)\|}{\|x\|}.$$
   *(norme subordonnée, ou norme d'opérateur)*

*Justification.*
1. Par intersection de s.e.v., $\mathscr L_c(E,F)$ est un sous-espace vectoriel de $F^E$.
2. Comme $u$ est linéaire et continue, il existe $C \in \mathbb R_+$ tel que pour tout $x \in E$, $\|u(x)\| \leqslant C\|x\|$. Si $x \neq 0$ cela laisse $\dfrac{\|u(x)\|}{\|x\|} \leqslant C$ et justifie l'existence de $|\!|\!|u|\!|\!|$. ⊠

**Proposition 14 (norme triple)**
1. Soit $u \in \mathscr L_c(E,F)$. Alors
   $$\forall x \in E, \quad \|u(x)\| \leqslant |\!|\!|u|\!|\!|\,\|x\|.$$
2. Soient $u \in \mathscr L(E,F)$ et $C \in \mathbb R_+$ tels que
   $$\forall x \in E, \quad \|u(x)\| \leqslant C\|x\|.$$
   Alors
   $$u \in \mathscr L_c(E,F) \quad\text{et}\quad |\!|\!|u|\!|\!| \leqslant C.$$
3. Pour $u \in \mathscr L_c(E,F)$, ($E \neq \{0\}$),
   $$|\!|\!|u|\!|\!| = \sup_{\|x\| \leqslant 1} \|u(x)\| = \sup_{\|x\| = 1} \|u(x)\|.$$
4. $|\!|\!|\ |\!|\!|$ est une norme sur $\mathscr L_c(E,F)$.
5. Si $u \in \mathscr L_c(E,F)$ et $v \in \mathscr L_c(F,G)$ alors $v \circ u \in \mathscr L_c(E,G)$ et
   $$|\!|\!|v \circ u|\!|\!| \leqslant |\!|\!|v|\!|\!|\,|\!|\!|u|\!|\!|.$$

**Remarque**
*On munit $E$ d'une norme. À l'évidence, $\operatorname{Id}_E \in \mathscr L_c(E)$ et $|\!|\!|\operatorname{Id}_E|\!|\!| = 1$.*
*Par récurrence immédiate, si $u \in \mathscr L_c(E)$ alors $|\!|\!|u^n|\!|\!| \leqslant |\!|\!|u|\!|\!|^n$. Il n'y a pas égalité en général.*

**Exemple 6 (calcul de normes subordonnées dasn un espace euclidien)** (p. 8)
On suppose que $E$ est un espace euclidien muni de sa norme euclidienne. Soit $u \in \mathscr L(E)$.
- a. Si $u \in O(E)$, déterminer $|\!|\!|u|\!|\!|$.
- b. Dans le cas général, montrer que $|\!|\!|u|\!|\!| = \sqrt\rho$ où $\rho = \max\left\{ \lambda \;\middle|\; \lambda \in \operatorname{Sp}(u^\star \circ u) \right\}$.

**Exemple 7 (calcul d'une norme triple en dimension infinie)**
On se place sur $E = \mathscr C([0,1], \mathbb R)$ muni de sa norme $\|\cdot\|_1$. Soit
$$u : \begin{array}{ccc} E & \longrightarrow & E \\ f & \longmapsto & u(f) \end{array} \quad \text{avec } \forall x \in [0,1],\ u(f)(x) = \int_0^x f(t)\,\mathrm dt.$$
On admet que $u \in \mathscr L(E)$. Démontrer que $u$ est continue et calculer $|\!|\!|u|\!|\!|$.
*Indication : considérer, pour tout entier $n$ non nul, la fonction $f_n : t \mapsto ne^{-nt}$.*

### 3.2 Application multilinéaire et continuité

**Théorème 15 (critère de continuité des applications multilinéaires)**
Soient $E_1, \dots, E_p$ des espaces vectoriels normés et $f : E_1 \times \dots \times E_p \to F$ une application $p$-linéaire. Alors $f$ est continue (pour la norme produit) si et seulement si
$$\exists C \in \mathbb R_+ \quad \forall (x_1, \dots, x_p) \in E_1 \times \dots \times E_p, \quad \|f(x_1, \dots, x_p)\| \leqslant C\|x_1\| \dots \|x_p\|.$$

*Démonstration non exigible.*
- On suppose que $f$ est continue. En particulier, $f$ est continue en $(0_1, \dots, 0_p)$. Donc
  $$\exists \alpha > 0, \quad \|(y_1, \dots, y_p)\| \leqslant \alpha \Longrightarrow \|f(y_1, \dots, y_p)\| \leqslant 1.$$
  Soit à présent $(x_1, \dots, x_p) \in E_1 \times \dots \times E_p$ tel que les $x_i$ sont tous non nuls. Alors, pour la norme produit,
  $$\left\| \left( \alpha\frac{x_1}{\|x_1\|_1}, \dots, \alpha\frac{x_p}{\|x_p\|_p} \right) \right\| = \alpha,$$
  de sorte que
  $$\left\| f\left( \alpha\frac{x_1}{\|x_1\|_1}, \dots, \alpha\frac{x_p}{\|x_p\|_p} \right) \right\| \leqslant 1.$$
  La $p$-linéarité de $f$ et les propriétés de la norme donnent
  $$\|f(x_1, \dots, x_p)\| \leqslant \frac{1}{\alpha^p}\|x_1\|_1 \dots \|x_p\|_p.$$
  Cette inégalité reste vérifiée si l'un des $x_i$ est nul (elle se réduit à $0 \leqslant 0$). La conclusion est atteinte en prenant $C = \dfrac{1}{\alpha^p}$.
- On suppose qu'il existe $C \in \mathbb R_+$ tel que
  $$\forall (x_1, \dots, x_p) \in E_1 \times \dots \times E_p, \quad \|f(x_1, \dots, x_p)\| \leqslant C\|x_1\| \dots \|x_p\|.$$
  Un télescopage et la $p$-linéarité de $f$ donnent
  $$f(x_1, \dots, x_p) - f(a_1, \dots, a_p) = \sum_{i=1}^p \left( f(a_1, \dots, a_{i-1}, x_i, \dots, x_p) - f(a_1, \dots, a_i, x_{i+1}, \dots, x_p) \right) = \sum_{i=1}^p f(a_1, \dots, a_{i-1}, x_i - a_i, x_{i+1}, \dots, x_p),$$
  puis par inégalité triangulaire et par l'hypothèse
  $$\|f(x_1, \dots, x_p) - f(a_1, \dots, a_p)\| \leqslant C\sum_{i=1}^p \|a_1\|_1 \dots \|a_{i-1}\|_{i-1}\|x_i - a_i\|_i\|x_{i+1}\|_{i+1} \dots \|x_p\|_p.$$
  Quand $(x_1, \dots, x_p) \to (a_1, \dots, a_p)$ pour la norme produit, on sait que $x_i \to a_i$ si bien que (p. 9)
  $$\|x_i - a_i\| \to 0 \quad\text{et}\quad \|x_i\| \to \|a_i\|.$$
  Par opérations sur les limites,
  $$\lim_{(x_1, \dots, x_p) \to (a_1, \dots, a_p)} \sum_{i=1}^p \|a_1\|_1 \dots \|a_{i-1}\|_{i-1}\|x_i - a_i\|_i\|x_{i+1}\|_{i+1} \dots \|x_p\|_p = 0_{\mathbb R}.$$
  Par encadrement,
  $$\lim_{(x_1, \dots, x_p) \to (a_1, \dots, a_p)} \|f(x_1, \dots, x_p) - f(a_1, \dots, a_p)\| = 0_{\mathbb R},$$
  c'est-à-dire
  $$\lim_{(x_1, \dots, x_p) \to (a_1, \dots, a_p)} f(x_1, \dots, x_p) = f(a_1, \dots, a_p). \quad ⊠$$

**Exemple**
*L'application $(u,x) \in \mathscr L_c(E,F) \times E \mapsto u(x) \in F$ est bilinéaire et continue car $\|u(x)\| \leqslant |\!|\!|u|\!|\!|\,\|x\|$.*

**Exemple 8 (produit scalaire)**
Soit $E$ un espace préhilbertien. L'inégalité de Cauchy-Schwarz donne
$$|\langle x \mid y \rangle| \leqslant \|x\|\,\|y\|.$$
Donc l'application bilinéaire $\langle\ \mid\ \rangle$ est continue sur $E \times E$.

**Exemple 9 (norme d'algèbre)**
Soit $E$ une $\mathbb K$-algèbre telle que $(x,y) \in E^2 \mapsto xy \in E$ est continue. Montrer qu'il existe une norme $\| \ \|$ sur $E$ telle que
$$\forall x, y \in E, \quad \|xy\| \leqslant \|x\|\,\|y\|.$$
*(norme d'algèbre)*

### 3.3 Espace de départ de dimension finie : applications linéaires, multilinéaires et polynomiales

**Définition 8 (fonction polynomiale en dimension finie)**
On suppose que $E$ est de dimension finie. Soit $\mathscr B = (e_1, \dots, e_p)$ une base de $E$.
Si $x \in E$, notons $x_1, \dots, x_p$ ses coordonnées dans la base $\mathscr B$ :
$$x = x_1 e_1 + \dots + x_p e_p.$$
La fonction $f : E \to F$ est dite *polynomiale* s'il existe $d_1, \dots, d_p \in \mathbb N$ et des vecteurs $a_{i_1, \dots, i_p}$ de $F$ tels que
$$\forall x \in E, \quad f(x) = \sum_{\substack{0 \leqslant i_1 \leqslant d_1 \\ \vdots \\ 0 \leqslant i_p \leqslant d_p}} x_1^{i_1} \dots x_p^{i_p} a_{i_1, \dots, i_p}.$$

**Remarque**
*La formule de changement de base pour les coordonnées montre que les coordonnées $x_i$ s'expriment linéairement (donc polynomialement) en fonction des coordonnées $y_j$ dans une autre base. Par conséquent, le caractère polynomial de $f$ ne dépend pas de la base $\mathscr B$ choisie.*

**Théorème 16 (continuité des applications polynomiales sur un espace de départ de dimension finie)** (p. 10)
Soient $E, E_1, \dots, E_p$ des espaces vectoriels normés <u>**DE DIMENSION FINIE**</u>.
1. Toute application linéaire de $E$ dans $F$ est continue.
2. Toute application $p$-linéaire de $E_1 \times \dots \times E_p$ dans $F$ est continue.
3. Toute fonction polynomiale de $E$ dans $F$ est continue.

**Remarque 2 (en dimension finie)**
On suppose que $E$ est $\boxed{\text{DE DIMENSION FINIE}}$.
Toute application linéaire de $E$ dans $F$ est continue : $\boxed{\mathscr L_c(E,F) = \mathscr L(E,F)}$.

**Remarque 3 (exemples fondamentaux)**
- a. L'espace vectoriel $\mathscr M_{n,p}(\mathbb K)$ est de <u>dimension finie</u>, donc l'application
  $$T : \begin{array}{ccc} \mathscr M_{n,p}(\mathbb K) & \longrightarrow & \mathscr M_{p,n}(\mathbb K) \\ M & \longmapsto & M^{\mathrm T} \end{array} \quad \text{est continue car elle est linéaire.}$$
- b. L'espace vectoriel $\mathscr M_n(\mathbb K)$ est de <u>dimension finie</u>, donc l'application
  $$\operatorname{tr} : \begin{array}{ccc} \mathscr M_n(\mathbb K) & \longrightarrow & \mathbb K \\ M & \longmapsto & \operatorname{tr}(M) \end{array} \quad \text{est continue car elle est linéaire.}$$
- c. Les espaces vectoriels $\mathscr M_{n,p}(\mathbb K)$ et $\mathscr M_{p,q}(\mathbb K)$ sont de <u>dimension finie</u>, donc l'application
  $$\varphi : \begin{array}{ccc} \mathscr M_{n,p}(\mathbb K) \times \mathscr M_{p,q}(\mathbb K) & \longrightarrow & \mathscr M_{n,q}(\mathbb K) \\ (A,B) & \longmapsto & AB \end{array} \quad \text{est continue car elle est bilinéaire.}$$
- d. On suppose que $E$ et $F$ sont de dimensions finies. Les espaces vectoriels $\mathscr L(E,F)$ et $E$ sont de <u>dimension finie</u>, donc l'application
  $$\varphi : \begin{array}{ccc} \mathscr L(E,F) \times E & \longrightarrow & F \\ (u,x) & \longmapsto & u(x) \end{array} \quad \text{est continue car elle est bilinéaire.}$$
- e. On suppose que $E$, $F$ et $G$ sont de dimensions finies. Les espaces vectoriels $\mathscr L(E,F)$ et $\mathscr L(F,G)$ sont de <u>dimension finie</u>, donc l'application
  $$\varphi : \begin{array}{ccc} \mathscr L(E,F) \times \mathscr L(F,G) & \longrightarrow & \mathscr L(E,G) \\ (u,v) & \longmapsto & v \circ u \end{array} \quad \text{est continue car elle est bilinéaire.}$$
- f. L'espace vectoriel $\mathscr M_n(\mathbb K)$ est de <u>dimension finie</u>. L'application
  $$\det : \begin{array}{ccc} \mathscr M_n(\mathbb K) & \longrightarrow & \mathbb K \\ M & \longmapsto & \det(M) \end{array}$$
  est continue car polynomiale. En effet
  $$\det(M) = \sum_{\sigma \in \mathscr S_n} \left( \varepsilon(\sigma) \prod_{k=1}^n m_{\sigma(k),k} \right)$$
  et les $m_{i,j}$ sont les coordonnées de $M$ dans la base canonique de $\mathscr M_n(\mathbb K)$.

**Exemple 10 (fonction inverse)** (p. 11)
Démontrer que $A \mapsto A^{-1}$ est continue sur $GL_n(\mathbb K)$.

**Exemple 11 (fonction polynôme caractéristique)**
Démontrer que $\chi : M \in \mathscr M_n(\mathbb K) \mapsto \chi_M \in \mathbb K_n[X]$ est continue.

**Exemple 12 ($GL_n(\mathbb K)$ est un ouvert dense de $\mathscr M_n(\mathbb K)$)**
- a. Démontrer que $GL_n(\mathbb K)$ est un ouvert dense de $\mathscr M_n(\mathbb K)$.
- b. En déduire que $\chi_{AB} = \chi_{BA}$ pour toutes matrices $A, B \in \mathscr M_n(\mathbb K)$.

### 3.4 Version matricielle

**Remarque 4 (triple norme d'une matrice)**
- Soit $A \in \mathscr M_{n,p}(\mathbb K)$. Notons en colonne les vecteurs de $\mathbb K^p$ et $\mathbb K^n$.
  Si on munit $\mathbb K^p$ et $\mathbb K^n$ de normes $\| \ \|_p$ et $\| \ \|_n$, la norme subordonnée de $A$ (pour ces normes-là) est la norme subordonnée de l'application linéaire de $\mathbb K^p$ dans $\mathbb K^n$ canoniquement associée à $A$ :
  $$\boxed{|\!|\!|A|\!|\!| := \sup_{X \neq 0} \frac{\|AX\|_n}{\|X\|_p} = \sup_{\|X\|_p \leqslant 1} \|AX\|_n = \sup_{\|X\|_p = 1} \|AX\|_n}.$$
- On dispose des propriétés analogues à celles de $|\!|\!|\ |\!|\!|$ pour les applications linéaires continues.

**Exemple 13 (normes subordonnées matricielles)**
- a. On munit $\mathbb R^n$ de la norme $\| \ \|_\infty$. Soit $A \in \mathscr M_n(\mathbb R)$. Montrer que
  $$|\!|\!|A|\!|\!| = \max\left(\|L_1\|_1, \dots, \|L_n\|_1\right),$$
  où $L_1, \dots, L_n$ sont les lignes de $A$.
- b. On munit $\mathbb R^n$ de la norme $\| \ \|_1$. Soit $A \in \mathscr M_n(\mathbb R)$. Montrer que
  $$|\!|\!|A|\!|\!| = \max\left(\|C_1\|_1, \dots, \|C_n\|_1\right),$$
  où $C_1, \dots, C_n$ sont les colonnes de $A$.

---

## 4 Exercices (p. 11–14)

**Sauf mention contraire, $E$ et $F$ sont des espaces vectoriels normés.**

**Énoncé 1 [♦◇◇]** *une partie fermée*
On note $\ell^1 = \left\{ (u_n)_{n \in \mathbb N} \in \mathbb R^{\mathbb N} \;\middle|\; \sum u_n \text{ converge absolument} \right\}$. Si $u = (u_n)_n \in \ell^1$, on pose
$$\|u\|_1 = \sum_{n=0}^{+\infty} |u_n|.$$
- a. Montrer que $\ell^1$ est un $\mathbb R$-espace vectoriel et que $\| \ \|_1$ est une norme sur $\ell^1$.
- b. Soit $p \in \mathbb N$ et (p. 12)
  $$\varphi_p : \begin{array}{ccc} \ell^1 & \longrightarrow & \mathbb R \\ u & \longmapsto & \displaystyle\sum_{n=0}^p n|u_n| \end{array}.$$
  Montrer que $\varphi_p$ est continue.
- c. On définit
  $$A = \left\{ (u_n)_{n \in \mathbb N} \in \ell^1 \;\middle|\; \sum_{n=0}^{+\infty} n|u_n| \leqslant 1 \right\}.$$
  Montrer que $A$ est une partie fermée de $\ell^1$.

**Énoncé 2 [♦◇◇]** *séparation de deux fermés disjoints*
Si $F$ est une partie non vide de $E$ et $x \in E$, on note
$$d(x,F) = \inf_{y \in F} \|x - y\|.$$
- a. Montrer que $d(x,F)$ est bien défini et que $d(x,F) = 0$ si et seulement si $x \in \overline F$.
- b. Montrer que la fonction $x \mapsto d(x,F)$ est $1$-lipschitzienne.
- c. Soient $F$ et $G$ deux parties fermées de $E$ telles que $F \cap G = \varnothing$. Montrer qu'il existe des ouverts $U$ et $V$ tq $F \subset U$, $G \subset V$ et $U \cap V = \varnothing$. *(On pourra considérer $x \mapsto d(x,F) - d(x,G)$.)*

**Énoncé 3 [♦♦◇]** *une partie ouverte*
Soient $(E, \langle,\rangle)$ un espace préhilbertien et $\Omega = \left\{ (x,y) \in E^2 \mid (x,y) \text{ est libre} \right\}$.
Montrer que $\Omega$ est un ouvert de $E^2$. *Indication : cas d'égalité dans l'inégalité de Cauchy-Schwarz.*

**Énoncé 4 [♦♦◇]** *caractérisation de la nilpotence*
Soit $A \in \mathscr M_n(\mathbb K)$ et $f$ l'endomorphisme de $\mathbb K^n$ associé à $A$ dans une base $\mathscr B = (e_1, \dots, e_n)$.
- a. Soit $t \neq 0$. On note $\mathscr C$ l'astucieuse base $\left(te_1, t^2 e_2, \dots, t^n e_n\right)$. Déterminer $\operatorname{Mat}_{\mathscr C}(f)$.
- b. On note $\mathscr S(A)$ la classe de similitude de $A$ (l'ensemble des matrices semblables à $A$). Démontrer que $A$ est nilpotente ssi la matrice nulle est adhérente à $\mathscr S(A)$.

**Énoncé 5 [♦♦♦]** *puissances d'une matrice*
Soit $A \in \mathscr M_p(\mathbb C)$. On note $\varrho = \displaystyle\max_{\lambda \in \operatorname{Sp}(A)} |\lambda|$.
- a. Si $\lim A^n = 0$, montrer que $\varrho < 1$.
- b. On suppose que $\varrho < 1$. Montrer que $\|A^n\| = O\left(n^{p-1}\varrho^n\right)$. *On pourra utiliser la décomposition de Dunford $A = D + N$.*
  En déduire que la série $\sum A^n$ converge.

### Applications linéaires continues

**Énoncé 6 [♦◇◇]** *un endomorphisme continu*
On munit $E = \mathscr C([0,1], \mathbb R)$ de la norme $\|\cdot\|_\infty$.
On considère $T : E \to E$, qui à $f \in E$ associe $T(f) : x \mapsto f\left(\dfrac x2\right) + f\left(\dfrac{x+1}{2}\right)$.
Montrer que $T$ est un endomorphisme continu de $E$ et déterminer $|\!|\!|T|\!|\!|$.

**Énoncé 7 [♦◇◇]** *détermination d'une norme subordonnée*
On note $\ell^1 = \left\{ (u_n)_{n \in \mathbb N} \in \mathbb R^{\mathbb N} \;\middle|\; \sum u_n \text{ converge absolument} \right\}$. Si $u = (u_n)_n \in \ell^1$, on pose
$$\|u\|_1 = \sum_{n=0}^{+\infty} |u_n|.$$
- a. Montrer que $\ell^1$ est un $\mathbb R$-espace vectoriel et que $\| \ \|_1$ est une norme sur $\ell^1$.
- b. Soit $(a_n)_{n \in \mathbb N}$ un suite réelle bornée. On pose $\|a\|_\infty = \sup_{n \in \mathbb N} |a_n|$ et on définit
  $$\varphi : \begin{array}{ccc} \ell^1 & \longrightarrow & \mathbb R \\ u & \longmapsto & \displaystyle\sum_{n=0}^{+\infty} a_n u_n \end{array}.$$
  Montrer que $\varphi$ est une forme linéaire bien définie. Montrer que $\varphi$ est continue et $|\!|\!|\varphi|\!|\!| = \|a\|_\infty$.

**Énoncé 8 [♦◇◇]** *un produit d'algèbre discontinu* (p. 13)
Soit $E = \mathscr C([0,1], \mathbb R)$ muni de sa norme $\| \ \|_1$. Montrer que l'application bilinéaire
$$B : \begin{array}{ccc} E \times E & \longrightarrow & E \\ (f,g) & \longmapsto & fg \end{array} \quad \text{n'est pas continue.}$$

**Énoncé 9 [♦♦◇]** *calcul d'une norme triple*
Soit $E = \left\{ f \in \mathscr C([0,1], \mathbb R) \;\middle|\; f(1) = 0 \right\}$ muni de la norme $\| \ \|_\infty$.
Si $f \in E$, on définit $u(f) : x \in [0,1] \mapsto xf(x) \in \mathbb R$. Montrer que $u$ est un endomorphisme continu de $E$ et déterminer sa norme subordonnée $|\!|\!|u|\!|\!|$.

**Énoncé 10 [♦♦◇]** *détermination de normes subordonnées*
Soit $E = \mathscr C([0,1], \mathbb R)$ muni de la norme uniforme $\| \ \|_\infty$. Si $f \in E$, on définit la fonction
$$u(f) : \begin{array}{ccc} [0,1] & \longrightarrow & \mathbb R \\ x & \longmapsto & \displaystyle\int_0^x f(t)\,\mathrm dt \end{array}.$$
- a. Montrer que $u \in \mathscr L_c(E)$ et $|\!|\!|u|\!|\!| = 1$.
- b. Montrer que pour $f \in E$, $n \in \mathbb N^\star$ et $x \in [0,1]$,
  $$u^n(f)(x) = \int_0^x \frac{(x-t)^{n-1}}{(n-1)!} f(t)\,\mathrm dt.$$
- c. Déterminer $|\!|\!|u^n|\!|\!|$.

**Énoncé 11 [♦♦◇]** *norme subordonné égale à 1*
On suppose que $E$ est normé et de dimension finie. Soit $u \in \mathscr L(E)$ tel que $|\!|\!|u|\!|\!| = 1$. Montrer que
$$E = \operatorname{Im}(u - \operatorname{Id}_E) \oplus \operatorname{Ker}(u - \operatorname{Id}_E).$$

**Énoncé 12 [♦♦◇]** *forme linéaire positive*
Soit $E$ l'espace vectoriel des fonctions bornées de $\mathbb R$ dans $\mathbb R$ muni de sa norme uniforme. Soit $\mu$ une forme linéaire sur $E$. On suppose que pour toute $f \geqslant 0$ de $E$, $\mu(f) \geqslant 0$. Démontrer que $\mu$ est continue.

**Énoncé 13 [♦♦◇]** *norme subordonnée*
On munit $\mathbb R^n$ de la norme $\| \ \|_2$. Soit $A \in \mathscr M_n(\mathbb R)$. Montrer que
$$|\!|\!|A|\!|\!| = \varrho\left(A^{\mathrm T}A\right),$$
où $\varrho\left(A^{\mathrm T}A\right)$ est la plus grande valeur propre de $A^{\mathrm T}A$.

**Énoncé 14 [♦♦◇]** *tarte à la crème*
Soient $u, v \in \mathscr L_c(E)$ tels que $u \circ v - v \circ u = \operatorname{Id}_E$.
- a. Simplifier, pour $n \in \mathbb N^\star$, $u^n \circ v - v \circ u^n$.
- b. En déduire qu'il existe $n \in \mathbb N^\star$ tel que $u^{n-1} = 0$.
- c. Conclure que $E = \{0\}$.

**Énoncé 15 [♦♦◇]** *caractérisations d'une application linéaire continue*
Soient $S_F$ la sphère unité de $F$ et $u \in \mathscr L(E,F)$. Montrer l'équivalence entre les conditions suivantes :
- i) $u$ est continue ;
- ii) $u^{-1}(S_F)$ est un fermé de $E$ ;
- iii) l'image par $u$ de toute suite bornée est une suite bornée ;
- iv) l'image par $u$ de toute suite convergeant vers $0$ est une suite bornée.

**Énoncé 16 [♦♦♦]** *détermination d'une norme subordonnée* (p. 14)
Soient $a < b$ des réels et $E = \left\{ f \in \mathscr C^1([a,b], \mathbb R) \;\middle|\; f(a) = f(b) = 0 \right\}$. Si $f \in E$, on pose
$$\|f\| = \sup_{x \in [a,b]} |f'(t)| \quad\text{et}\quad \varphi(f) = \int_a^b f(t)\,\mathrm dt.$$
- a. Montrer que $(E, \| \ \|)$ est un espace vectoriel normé.
- b. Montrer que $\varphi$ est une forme linéaire continue sur $E$ et que
  $$|\!|\!|\varphi|\!|\!| \leqslant \left(\frac{b-a}{2}\right)^2.$$
- c. Montrer que $|\!|\!|\varphi|\!|\!| = \left(\dfrac{b-a}{2}\right)^2$.

**Énoncé 17 [♦♦♦]** *distance à un hyperplan fermé*
Soient $\varphi \in \mathscr L(E, \mathbb K)$ non nulle et $x \in E$.
- a. Montrer que $\varphi$ est continue si et seulement si $\operatorname{Ker}\varphi$ est fermé. *Indication. Pour le sens non trivial, si $\varphi$ n'est pas continue, construire une suite $(x_n)_n$ de vecteurs unitaires tels que $|\varphi(x_n)| \longrightarrow +\infty$. Considérer ensuite $\left(a - \frac{x_n}{\varphi(x_n)}\right)_n$ où $\varphi(a) = 1$.*
- b. On suppose que $\varphi$ est continue. Montrer que
  $$d(x, \operatorname{Ker}\varphi) = \frac{|\varphi(x)|}{|\!|\!|\varphi|\!|\!|}.$$
  *Indication. Si $x \notin \operatorname{Ker}\varphi$, commencer par démontrer $\geqslant$. Pour l'inégalité opposée, pour $\varepsilon > 0$ assez petit, considérer $t \in E$ tel que $\|t\| = 1$ et $|\varphi(t)| \geqslant |\!|\!|\varphi|\!|\!| - \varepsilon$.*

**Énoncé 18 [♦♦♦]** *caractérisation de la continuité des applications linéaires de rang fini*
Soit $u \in \mathscr L(E,F)$ telle que $u$ est de rang fini.
- a. Montrer qu'il existe un s.e.v.d.f. $G$ de $E$ tel que $E = \operatorname{Ker}(u) \oplus G$.
- b. Montrer qu'il existe $\alpha > 0$ et $\beta > 0$ tels que $\forall z \in G,\ \alpha\|u(z)\| \leqslant \|z\| \leqslant \beta\|u(z)\|$.
- c. Montrer que $u$ est continue si et seulement si son noyau est fermé dans $E$.
  *Indication. Si $u$ n'est pas continue, décomposer $x_n$ selon $\operatorname{Ker}(u) \oplus G$, où $(x_n)_n$ est une suite de vecteurs unitaires de $E$ telle que $\lim \|u(x_n)\| = +\infty$.*

---

## Version « en babouchet » : démonstrations et corrigés tapés par M. Bruiltet

Source : `12_continuité_en_babouchet.pdf`. Cette version reprend les §2.2 à 3.4 du poly (le §1 et le §2.1 y sont vides) avec ses preuves (en rouge) et des corrigés d'exemples (en bleu) ; les énoncés sont identiques à ceux ci-dessus, mais renumérotés. Correspondance : babouchet Prop. 1 = Prop. 10 ; Ex. 1 = Ex. 4 ; Thm 2 = Thm 11 ; Cor. 3 = Cor. 12 ; Ex. 2 = Ex. 5 ; Thm 4 = Thm 13 ; Déf. 1 = Déf. 7 ; Prop. 5 = Prop. 14 ; Ex. 3 = Ex. 6 ; Ex. 4 = Ex. 7 ; Thm 6 = Thm 15 ; Ex. 5 = Ex. 8 ; Ex. 6 = Ex. 9 ; Déf. 2 = Déf. 8 ; Thm 7 = Thm 16 ; Rem. 1 = Rem. 2 ; Rem. 2 = Rem. 3 ; Ex. 7 = Ex. 10 ; Ex. 8 = Ex. 11 ; Ex. 9 = Ex. 12 ; Rem. 3 = Rem. 4 ; Ex. 10 = Ex. 13. La version ne contient pas les exercices. Pages « (ba. N) ».

**Fin de la démonstration de la Proposition 10 (implications évidentes)** (ba. 1)
- La fonction $\sqrt{\ }$ est <u>continue</u> sur le <u>segment</u> (donc compact) $[0,1]$. Elle y est donc u.c. (théorème de Heine). Mais elle n'est pas lipschitzienne, sinon il existerait $K \in \mathbb R_+$ tel que
  $$\forall x, y \in [0,1], \quad \left|\sqrt x - \sqrt y\right| \leqslant K|x - y|,$$
  et a fortiori, avec $y = 0$,
  $$\forall x \in [0,1], \quad \sqrt x \leqslant Kx,$$
  mais encore
  $$\forall x \in ]0,1], \quad \frac{1}{\sqrt x} \leqslant K.$$
  C'est une contradiction puisque $\dfrac{1}{\sqrt x}$ n'est pas majoré sur $]0,1]$ (limite $+\infty$ en $0$). ⊠

**Corrigé de l'Exemple 4 (caractère lipschitzien de la distance à une partie)** (ba. 2)
Soient $x, y \in E$. Par inégalité triangulaire,
$$\forall a \in A, \quad d(x,A) \leqslant \|x - a\| \leqslant \|x - y\| + \|y - a\|,$$
donc
$$\forall a \in A, \quad d(x,A) - \|x - y\| \leqslant \|y - a\|.$$
Le réel $d(x,A) - \|x - y\|$ est un minorant de tous les $\|y - a\|$, $a \in A$. On rappelle que la borne inférieure est le plus grand des minorants pour conclure que
$$d(x,A) - \|x - y\| \leqslant d(y,A),$$
ou encore
$$d(x,A) - d(y,A) \leqslant \|x - y\|.$$
Par symétrie en $x$ et $y$,
$$d(y,A) - d(x,A) \leqslant \|x - y\|.$$
Puisque
$$|d(x,A) - d(y,A)| = \pm\left(d(x,A) - d(y,A)\right),$$
tout est dit.

**Démonstration du Théorème 11 (ouverts, fermés et continuité)**
- On commence par le cas d'un fermé $V$ de $F$. Une fois dans l'année, on utilise la caractérisation séquentielle des fermés relatifs. Soit $(a_n)_n$ une suite à <u>termes dans $f^{-1}(V)$</u> convergeant vers $\ell$ <u>dans $A$</u>. Il faut montrer que $\ell \in f^{-1}(V)$. Or
  $$\forall n \in \mathbb N, \quad f(a_n) \in V.$$
  De plus $f$ est continue en $\ell$ (car $\ell \in A$) et $a_n \to \ell$, donc $f(a_n) \to f(\ell)$. Ainsi $f(\ell) \in \overline V$. Mais $\overline V = V$ car $V$ est fermé. Donc $f(\ell) \in V$, c'est-à-dire $\ell \in f^{-1}(V)$. ⊠

**Corrigé de l'Exemple 5 (montrer qu'une partie est ouverte ou fermée)**
Soient $a \in E$ et $R > 0$. On définit
$$f : \begin{array}{ccc} E & \longrightarrow & \mathbb R \\ x & \longmapsto & \|x - a\| \end{array}.$$
La fonction norme est continue ($1$-lipschitzienne). La fonction $x \mapsto x - a$ est continue sur $E$. Par composée, $f$ est continue sur $E$.
- $]-\infty, R[$ est un ouvert de $\mathbb R$, donc $B(a,R) = f^{-1}(]-\infty, R[)$ est une partie ouverte de $E$.
- $[0,R]$ est un fermé de $\mathbb R$, donc $B_f(a,R) = f^{-1}([0,R])$ est une partie fermée de $E$.
- $\{R\}$ est un fermé de $\mathbb R$, donc $S(a,R) = f^{-1}(\{R\})$ est une partie fermée de $E$. ⊠

**Démonstration du Théorème 13 (critère de continuité d'une application linéaire)** (ba. 3)
- On suppose que $u$ est continue. Alors $u$ est continue en $0_E$ (c'est la seule hypothèse qui servira).
  $$\forall \varepsilon > 0 \quad \exists \alpha > 0 \quad \forall x \in B_f(0_E, \alpha), \quad \|u(x) - u(0_E)\| \leqslant \varepsilon.$$
  On fixe $\varepsilon$ (par exemple $\varepsilon = \dfrac{1}{2026}$) et on se donne un $\alpha$ associé comme ci-dessus.
  Soit $x \in E$ tel que $x \neq 0_E$. Le vecteur $\alpha\dfrac{x}{\|x\|}$ est de norme égale à $\alpha$, donc
  $$\alpha\frac{x}{\|x\|} \in B_f(0_E, \alpha).$$
  Par conséquent
  $$\left\| u\left(\alpha\frac{x}{\|x\|}\right) \right\| \leqslant \varepsilon,$$
  ou encore ,par linéarité de $u$ et homogénéité de la norme,
  $$\|u(x)\| \leqslant \frac\varepsilon\alpha\|x\|.$$
  Cette inégalité reste vraie si $x = 0_E$. En posant $C = \dfrac\varepsilon\alpha$ on obtient
  $$\forall x \in E, \quad \|u(x)\| \leqslant C\|x\|.$$
- Réciproquement, on suppose qu'il existe $C \in \mathbb R_+$ tel que
  $$\forall x \in E, \quad \|u(x)\| \leqslant C\|x\|.$$
  Alors par linéarité de $u$,
  $$\forall y, z \in E, \quad \|u(y) - u(z)\| = \|u(y - z)\| \leqslant C\|y - z\|.$$
  La fonction $u$ est donc $C$-lipschitzienne, donc unifomrmément continue, donc continue. On a montré beaucoup mieux que ce que dit le théorème… ⊠

**Démonstration de la Proposition 14 (norme triple)** (ba. 4)
1. Résulte de $|\!|\!|u|\!|\!| := \sup_{x \neq 0} \dfrac{\|u(x)\|}{\|x\|}$.
2. Par théorème de continuité des applications linéaires, $u$ est continue. La borne supérieure étant le plus petit des majorants, $|\!|\!|u|\!|\!| := \sup_{x \neq 0} \dfrac{\|u(x)\|}{\|x\|} \leqslant C$.
3. • Soit $x \in E$ tel que $0 < \|x\| \leqslant 1$. Alors $\|u(x)\| \leqslant \dfrac{\|u(x)\|}{\|x\|} \leqslant |\!|\!|u|\!|\!|$. Cette majoration reste valable si $x = 0_E$. Ainsi
   $$\{\|u(x)\| \mid \|x\| \leqslant 1\} \text{ est majoré par } |\!|\!|u|\!|\!|.$$
   D'où l'existence de la borne supérieure et l'inégalité
   $$\sup_{\|x\| \leqslant 1} \|u(x)\| \leqslant |\!|\!|u|\!|\!|.$$
   • Il est clair que
   $$\{\|u(x)\| \mid \|x\| = 1\} \subset \{\|u(x)\| \mid \|x\| \leqslant 1\}.$$
   On en déduit l'existence de la nouvelle borne supérieure et l'inégalité
   $$\sup_{\|x\| = 1} \|u(x)\| \leqslant \sup_{\|x\| \leqslant 1} \|u(x)\|.$$
   • Soit $x \in E$ tel que $x \neq 0$. Alors $\left\| \dfrac{x}{\|x\|} \right\| = 1$ et $\dfrac{\|u(x)\|}{\|x\|} = \left\| u\left(\dfrac{x}{\|x\|}\right) \right\|$, si bien que
   $$\left\{ \frac{\|u(x)\|}{\|x\|} \;\middle|\; x \neq 0_E \right\} \subset \{\|u(x)\| \mid \|x\| = 1\}.$$
   On en déduit l'inégalité
   $$|\!|\!|u|\!|\!| = \sup_{x \neq 0_E} \frac{\|u(x)\|}{\|x\|} \leqslant \sup_{\|x\| = 1} \|u(x)\|.$$
   • Les trois inégalités concluent à l'égalité des trois bornes supérieures.
4. ⋄ $|\!|\!|\ |\!|\!|$ est bien définie et à valeurs positives. (À ne pas oublier.)
   ⋄ Si $|\!|\!|u|\!|\!| = 0$ alors
   $$\forall x \in E, \quad \|u(x)\| \leqslant |\!|\!|u|\!|\!|\,\|x\| = 0_{\mathbb R},$$
   donc
   $$\forall x \in E, \quad u(x) = 0.$$
   C'est-à-dire $u = 0$.
   ⋄ Soit $u \in \mathscr L_c(E)$ et $\lambda \in \mathbb K$.
   $$|\!|\!|\lambda u|\!|\!| = \sup_{x \neq 0_E} \frac{\|u(\lambda x)\|}{\|x\|} = \sup_{x \neq 0_E} \lambda\frac{\|u(x)\|}{\|x\|} = \lambda\sup_{x \neq 0_E} \frac{\|u(x)\|}{\|x\|} = |\lambda|\,|\!|\!|u|\!|\!|.$$
   On a utilisé un lemme classique. (Oublier la valeur absolue autour de $\lambda$ serait criminel.) (ba. 5)
   ⋄ Soient $u, v \in \mathscr L_c(E)$.
   $$\forall x \in E, \quad \|(u + v)(x)\| \leqslant \|u(x)\| + \|v(x)\| \leqslant \left(|\!|\!|u|\!|\!| + |\!|\!|v|\!|\!|\right)\|x\|.$$
   On sait alors que l'application linéaire $u + v$ est continue et
   $$|\!|\!|u + v|\!|\!| \leqslant |\!|\!|u|\!|\!| + |\!|\!|v|\!|\!|.$$
5. $$\forall x \in E, \quad \|(v \circ u)(x)\| = \|v(u(x))\| \leqslant |\!|\!|v|\!|\!|\,\|u(x)\| \leqslant |\!|\!|v|\!|\!|\,|\!|\!|u|\!|\!|\,\|x\|.$$
   On sait alors que l'application linéaire $v \circ u$ est continue et
   $$|\!|\!|v \circ u|\!|\!| \leqslant |\!|\!|v|\!|\!|\,|\!|\!|u|\!|\!|. \quad ⊠$$

**Corrigé de l'Exemple 6 (normes subordonnées dans un espace euclidien)** (ba. 5)
- a. Pour tout $x \in E$ tel que $x \neq 0_E$, $\dfrac{\|u(x)\|}{\|x\|} = \dfrac{\|x\|}{\|x\|} = 1$ car $u$ est une isométrie. En prenant la borne supérieure :
  $$|\!|\!|u|\!|\!| = 1.$$
- b. Classiquement (=COURS) $u^\star \circ u$ est un endomorphisme autoadjoint positif. En notant $(e_1, \dots, e_n)$ une b.o.n. de vecteurs propres, $\lambda_1, \dots, \lambda_n$ ses valeurs propres positives et en décomposant un vecteur $x$ de $E$ sous la forme $x = x_1 e_1 + \dots + x_n e_n$, on trouve classiquement (=COURS)
  $$\|u(x)\|^2 = \langle u(x) \mid u(x) \rangle = \langle u^\star \circ u(x) \mid x \rangle = \sum_{i=1}^n \lambda_i x_i^2.$$
  Comme $\lambda_i \leqslant \rho$ et $\|x\|^2 = \sum_{i=1}^n x_i^2$, il reste après simplifications, si $x \neq 0_E$,
  $$\frac{\|u(x)\|}{\|x\|} \leqslant \sqrt\rho.$$
  Donc
  $$|\!|\!|u|\!|\!| = \sup_{x \neq 0_E} \frac{\|u(x)\|}{\|x\|} \leqslant \sqrt\rho.$$
  Mais $\rho$ est l'une des valeurs propres, par exemple $\rho = \lambda_n$. Alors $\|u(e_n)\|^2 = \langle u^\star \circ u(e_n) \mid e_n \rangle = \lambda_n \langle e_n \mid e_n \rangle = \rho$ et donc
  $$\frac{\|u(e_n)\|}{\|e_n\|} = \sqrt\rho.$$
  La borne supérieure définissant $|\!|\!|u|\!|\!|$ est donc atteinte. En conclusion, on a l'égalité
  $$|\!|\!|u|\!|\!| = \sqrt\rho.$$

**Exemple 7** : corrigé annoncé pour « Demain. »

**Démonstration du Théorème 15** : identique à celle du poly principal (recopiée plus haut).

**Remarque sur l'Exemple 8 (produit scalaire)** (ba. 7)
(Le passage, en jaune, est surtout humoristique ; la partie mathématique dit :) L'inégalité de Cauchy-Schwarz montre que la constante $C = 1$ convient dans la caractérisation de la continuité d'une application bilinéaire.

**Corrigé de l'Exemple 9 (norme d'algèbre)**
Par caractérisation de la continuité d'une application bilinéaire, il existe $C \in \mathbb R_+$ tel que
$$\forall x, y \in E, \quad \|xy\| \leqslant C\|x\|\,\|y\|.$$
Quitte à augmenter $C$, on peut supposer que $C > 0$. On pose alors
$$\forall x \in E, \quad \|x\|' := C\|x\|.$$
On vérifie sans peine que $\| \ \|'$ est une norme sur $E$, le plus difficile étant d'apprendre la définition d'une norme. Enfin,
$$\forall x, y \in E, \quad \|xy\|' \leqslant \|x\|'\,\|y\|'.$$

**Démonstration du Théorème 16 (continuité des applications polynomiales sur un espace de départ de dimension finie)** (ba. 8)
Soit $(e_1, \dots, e_n)$ une base de $E$ (ou d'un $E_i$). Des vecteurs $x$ et $y$ seront systématiquement décomposés en $x = \sum_{i=1}^n x_i e_i$ et $y = \sum_{i=1}^n y_i e_i$.
Toutes ses normes d'un espace vectoriel de dimension finie sont équivalentes. Pour établir des continuités, on peut donc utiliser la norme que l'on veut sur $E$ et les $E_i$ (mais pas sur $F$). On choisira
$$\|x\| := \max_{1 \leqslant i \leqslant n} |x_i|.$$
1. Soit $u \in \mathscr L(E,F)$. Par linéarité et inégalité triangulaire,
   $$\forall x \in E, \quad \|u(x)\|_F = \left\| \sum_{i=1}^n x_i u(e_i) \right\| \leqslant \sum_{i=1}^n |x_i|\,\|u(e_i)\|_F \leqslant C\|x\|,$$
   où $C$ est la constante
   $$C := \sum_{i=1}^n \|u(e_i)\|_F.$$
   Par caractérisation de la continuité d'une application linéaire, $u$ est continue.
2. Pour simplifier les notations, on traite le cas $p = 2$. Soit $B : E_1 \times E_2 \to F$ bilinéaire. Un développement usuel donne
   $$\forall (x,y) \in E_1 \times E_2, \quad \|B(x,y)\|_F = \left\| \sum_{\substack{1 \leqslant i \leqslant n \\ 1 \leqslant j \leqslant m}} x_i y_j B(e_i, e'_j) \right\| \leqslant \sum_{\substack{1 \leqslant i \leqslant n \\ 1 \leqslant j \leqslant m}} |x_i y_j|\,\left\|B(e_i, e'_j)\right\|_F,$$
   en notant $(e_1, \dots, e_n)$ et $(e'_1, \dots, e'_m)$ des bases de $E_1$ et $E_2$. Il vient
   $$\forall (x,y) \in E_1 \times E_2, \quad \|B(x,y)\|_F \leqslant C\|x\|\,\|y\|,$$
   où $C$ est la constante
   $$C := \sum_{\substack{1 \leqslant i \leqslant n \\ 1 \leqslant j \leqslant m}} \left\|B(e_i, e'_j)\right\|_F.$$
   Par caractérisation de la continuité d'une application bilinéaire, $B$ est continue.
3. ⋄ Les formes linéaires coordonnées $e_i^\star : x \mapsto x_i$ sont linéaires sur l'espace normé de dimension finie $E$. D'après le premier point, elles sont continues.
   ⋄ Le produit des scalaires est bilinéaire sur l'espace vectoriel de dimension finie $\mathbb K$, donc est continu. On en déduit par récurrence sur $p$ que les applications $x \mapsto x_i^p$, $p \in \mathbb N$, sont continues sur $E$.
   ⋄ L'application $(z_1, \dots, z_n) \mapsto z_1 \dots z_n$ est $n$-linéaire sur $\mathbb K^n$ et $\mathbb K$ est de dimension finie. Elle est donc continue. Par composition, les applications $x \mapsto x_1^{i_1} \dots x_p^{i_p}$ sont continues sur $E$.
   ⋄ Par combinaison linéaire, les applications polynomiales $x \mapsto \displaystyle\sum_{\substack{0 \leqslant i_1 \leqslant d_1 \\ \vdots \\ 0 \leqslant i_p \leqslant d_p}} x_1^{i_1} \dots x_p^{i_p} a_{i_1, \dots, i_p}$ sont continues sur $E$. ⊠

**Corrigé de l'Exemple 10 (fonction inverse)** (ba. 9)
Il est importe de détailler toutes les continuités. On sait que
$$(\star) \quad \forall A \in GL_n(\mathbb K), \quad \boxed{A^{-1} = \frac{1}{\det(A)}\operatorname{Com}(A)^{\mathrm T}}.$$
⋄ Les coordonnées d'une matrice dans la base canonique de $\mathscr M_n(\mathbb K)$ sont ses coefficients.
$\det(A) = \displaystyle\sum_{\sigma \in S_n} \varepsilon(\sigma) \prod_{k=1}^n a_{\sigma(k),k}$ montre que la fonction $\det$ est <u>polynomiale</u> en les coefficients de $A$ (somme et produits de coefficients de $A$). Donc l'application $\det$ est continue sur $\mathscr M_n(\mathbb K)$.
⋄ Les coefficients de la comatrice de $A$ sont les $(-1)^{i+j}\gamma_{i,j}$ où $\gamma_{i,j}$ est le déterminant extrait de $A$ en supprimant la ligne $i$ et la colonne $j$. Il s'exprime comme somme et produits de coefficients de $A$. $\gamma_{i,j}$ est donc une fonction <u>polynomiale</u> en les coefficients de $A$, donc continue. L'application $A \mapsto \operatorname{Com}(A)$ est donc continue (continuité coefficient par coefficient).
⋄ La transposition est continue car <u>linéaire</u> sur un espace de <u>dimension finie</u>. Par composée, $A \mapsto \operatorname{Com}(A)^{\mathrm T}$ est continue sur $\mathscr M_n(\mathbb K)$.
⋄ $(\star)$ montre enfin que $A \mapsto A^{-1}$ est continue sur $GL_n(\mathbb K)$.

**Corrigé de l'Exemple 11 (fonction polynôme caractéristique)** (ba. 10)
Quand on connaît le cours, on sait que
$$\chi_M = \sum_{\sigma \in S_n} \epsilon(\sigma) \prod_{k=1}^n \left(\delta_{\sigma(k),k}X - m_{\sigma(k),k}\right).$$
On observe qu'en développant (ce qu'on ne fait surtout pas) et en regroupant les $X^p$ on obtiendrait
$$\chi_M = X^n + f_{n-1}(M)X^{n-1} + \dots + f_1(M)X + f_0(M),$$
où $f_i : \mathscr M_n(\mathbb K) \to \mathbb K$ est polynomiale en les coefficients de $M$ (sommes et produits de $m_{i,j}$). Les fonctions $f_i$ sont donc continues. Ce sont les coordonnées de $\chi_M$ dans la base canonique de $\mathbb R_n[X]$. La fonction $\chi : M \mapsto \chi_M$ est donc continue sur $\mathscr M_n(\mathbb K)$ (continuité coordonnée par coordonnée).

**Corrigé de l'Exemple 12 ($GL_n(\mathbb K)$ est un ouvert dense de $\mathscr M_n(\mathbb K)$)**
- a. ⋄ $\det(M) = \displaystyle\sum_{\sigma \in S_n} \epsilon(\sigma) \prod_{k=1}^n m_{\sigma(k),k}$. L'application $\det$ est donc <u>polynomiale</u> en les coefficients de la matrice $M$. À ce titre, elle est continue sur $\mathscr M_n(\mathbb K)$.
  On sait que $\mathbb R^\star$ est un ouvert de $\mathbb R$ (complémentaire d'un singleton qui est fermé), donc
  $$GL_n(\mathbb K) = \det{}^{-1}(\mathbb R^\star) \text{ est un ouvert de } \mathscr M_n(\mathbb K).$$
  (Image réciproque d'un ouvert par une fonction continue.)
  ⋄ Soit $A \in \mathscr M_n(\mathbb K)$. On sait que $\operatorname{Sp}(A)$ est un ensemble fini et que $k \mapsto \frac1k$ est injective sur $\mathbb N^\star$. Donc $\left\{ k \in \mathbb N^\star \;\middle|\; \frac1k \in \operatorname{Sp}(A) \right\}$ est fini. Il existe $k_0 \in \mathbb N^\star$ tel que
  $$\forall k \geqslant k_0, \quad \frac1k \notin \operatorname{Sp}(A).$$
  Mais alors
  $$\forall k \geqslant k_0, \quad A - \frac1k I_n \in GL_n(\mathbb K) \quad\text{et}\quad \lim_{k \to +\infty}\left(A - \frac1k I_n\right) = A.$$
  Par caractérisation séquentielle, $GL_n(\mathbb K)$ est dense dans $\mathscr M_n(\mathbb K)$.
- b. ⋄ Si $A$ est inversible, alors $AB = A(BA)A^{-1}$ montre que $AB$ et $BA$ sont semblables donc partagent le même polynôme caractéristique :
  $$\chi_{AB} = \chi_{BA}.$$
  ⋄ À présent, soit $A \in \mathscr M_n(\mathbb K)$ quelconque. D'après la question précédente, il existe une suite $(A_k)_k$ de matrices <u>inversibles</u> telle que $\lim A_k = A$. On vient de voir que
  $$(\bigstar) \quad \forall k \in \mathbb N, \quad \chi_{A_k B} = \chi_{BA_k}.$$
  On va passer à la limite quand $k$ tend vers $+\infty$.
  - Le produit matriciel est continu car bilinéaire sur une espace de dimension finie. Donc $A_k B \to AB$ et $BA_k \to BA$.
  - L'application $M \mapsto \chi_M$ est continue car M$^{\text{me}}$ l'experte dirait qu'on connaît le cours et qu'on sait démontrer rapidement ce résultat.
  - Par conséquent $\chi_{A_k B} \to \chi_{AB}$ et $\chi_{BA_k} \to \chi_{BA}$.

  Un passage à la limite dans $(\bigstar)$ conclut.

**Corrigé de l'Exemple 13 (normes subordonnées matricielles)** (ba. 11)
- a. ⋄ Soit $X = \begin{pmatrix} x_1 \\ \vdots \\ x_n \end{pmatrix} \in \mathbb R^n$. Pour $i \in [\![1,n]\!]$,
  $$[AX]_{i,1} = \sum_{k=1}^n a_{i,k}x_k \quad\text{donne}\quad \left|[AX]_{i,1}\right| \leqslant \sum_{k=1}^n |a_{i,k}|\,|x_k| \leqslant \left(\sum_{k=1}^n |a_{i,k}|\right)\|X\|_\infty = \|L_i\|_1\|X\|_\infty \leqslant C\|X\|_\infty.$$
  où on a noté
  $$C := \max\left(\|L_1\|_1, \dots, \|L_n\|_1\right).$$
  On en déduit que
  $$\|AX\|_\infty \leqslant C\|X\|_\infty.$$
  Par conséquent,
  $$|\!|\!|A|\!|\!| = \sup_{X \neq 0} \frac{\|AX\|_\infty}{\|X\|_\infty} \leqslant C.$$
  ⋄ On va montrer que $C$ est atteint, ce qui donnera l'égalité et montrera que la borne supérieure est en réalité un maximum.
  Soit $i \in [\![1,n]\!]$ tel que $C = \|L_i\|_1$. On choisit $X$ de façon à avoir des égalités dans toutes les inégalités précédentes. On pose, pour $1 \leqslant j \leqslant n$,
  $$x_j = \begin{cases} 1 & \text{si } a_{i,j} \geqslant 0 \\ -1 & \text{sinon} \end{cases}.$$
  Ce choix est fait pour que $\|X\|_\infty = 1$ et pour que $a_{i,j}x_j = |a_{i,j}|$. Ensuite,
  $$\|AX\|_\infty \geqslant \left|[AX]_{i,1}\right| = \left|\sum_{j=1}^n a_{i,j}x_j\right| = \sum_{j=1}^n |a_{i,j}| = \|L_i\|_1.$$
  Par conséquent
  $$\frac{\|AX\|_\infty}{\|X\|_\infty} = \|L_i\|_1 = C.$$
  ⋄ On conclut que
  $$|\!|\!|A|\!|\!| = C.$$
- b. ⋄ Soit $X = \begin{pmatrix} x_1 \\ \vdots \\ x_n \end{pmatrix} \in \mathbb R^n$. (ba. 12)
  $$\|AX\|_1 = \sum_{i=1}^n \left|\sum_{j=1}^n a_{i,j}x_j\right| \leqslant \sum_{j=1}^n \sum_{i=1}^n |a_{i,j}|\,|x_j| = \sum_{j=1}^n \|C_j\|_1|x_j| \leqslant C\|X\|_1,$$
  où on a noté
  $$C := \max\left(\|C_1\|_1, \dots, \|C_n\|_1\right).$$
  Par conséquent,
  $$|\!|\!|A|\!|\!| = \sup_{X \neq 0} \frac{\|AX\|_1}{\|X\|_1} \leqslant C.$$
  ⋄ On va montrer que $C$ est atteint, ce qui donnera l'égalité et montrera que la borne supérieure est en réalité un maximum.
  Soit $j \in [\![1,n]\!]$ tel que $C = \|C_j\|_1$. On choisit $X$ de façon à avoir des égalités dans toutes les inégalités précédentes. On pose, pour $1 \leqslant j \leqslant n$,
  $$x_i = \begin{cases} 1 & \text{si } i = j \\ 0 & \text{sinon} \end{cases}.$$
  Alors $\|X\|_1 = 1$ et par un petit calcul, $\|AX\|_1 = \displaystyle\sum_{i=1}^n |a_{i,j}| = \|C_j\|_1$. Par conséquent
  $$\frac{\|AX\|_1}{\|X\|_1} = \|C_j\|_1 = C.$$
  ⋄ On conclut que
  $$|\!|\!|A|\!|\!| = C.$$

---

## Remarques de recopie

Poly principal :
- p. 1, preuve du Théorème 1 : « ce qui crache en fait une contraposée » (lire « cache »).
- p. 3, Proposition 3.1 : $\lambda$, $\mu$ désignent à la fois les fonctions et leurs limites.
- p. 4, Proposition 6 : $f_i : A \to F$ (probablement $A \to \mathbb K$).
- p. 5, Exemple 3.b : « uniformément continue » (lire « continues ») ; p. 6, Exemple 4 : « partie non vide $E$ » (lire « de $E$ ») ; p. 8, Exemple 6 : « dasn ».
- p. 12, Énoncé 7.b : « un suite » ; p. 13, Énoncé 11 : « norme subordonné ».
- p. 13, Énoncé 13 : « $|\!|\!|A|\!|\!| = \varrho(A^{\mathrm T}A)$ » ; d'après l'Exemple 6, probablement $|\!|\!|A|\!|\!| = \sqrt{\varrho(A^{\mathrm T}A)}$.
- p. 14, Énoncé 16 : $\sup_{x \in [a,b]} |f'(t)|$ (variable $x$ / $t$).

Version en babouchet :
- ba. 2, Thm 11 : « Soit $(a_n)$ℓn une suite » (caractères parasites).
- ba. 3, Thm 13 : « ou encore ,par » ; « unifomrmément ».
- ba. 4, Prop. 14.4 : « Soit $u \in \mathscr L_c(E)$ » au lieu de $\mathscr L_c(E,F)$, et les valeurs absolues manquent dans les étapes intermédiaires ($\sup \lambda \frac{\|u(x)\|}{\|x\|} = \lambda \sup \dots$, lire $|\lambda|$) ; $\|u(\lambda x)\|$ au lieu de $\|(\lambda u)(x)\|$.
- ba. 8, Thm 16 : « Toutes ses normes » (lire « les normes »).
- ba. 9, Ex. 10 : « Il est importe de » (lire « important »).
- ba. 10, Ex. 11 : base canonique de $\mathbb R_n[X]$ (lire $\mathbb K_n[X]$) ; Ex. 12.a : $\det^{-1}(\mathbb R^\star)$ (lire $\mathbb K^\star$) ; Ex. 12.b : « sur une espace ».
- ba. 12, Ex. 13.b : « On pose, pour $1 \leqslant j \leqslant n$, $x_i = \dots$ » (lire « pour $1 \leqslant i \leqslant n$ »).
