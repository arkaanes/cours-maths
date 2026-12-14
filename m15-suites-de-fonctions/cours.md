# m15 — Suites de fonctions

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Suites et séries de fonctions 1/4 — Suites de fonctions », `15_suitesfcts.pdf` (Drive, dossier Cours, id `1Rpbro5avBJMe1nouYkZ1ZApmyAVx4VnL`), 9 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Convergence simple — 2 Convergence uniforme — 3 Continuité de la limite d'une suite de fonctions — 4 Intégration de la limite d'une suite de fonctions — 5 Dérivation de la limite d'une suite de fonctions — 6 Exercices.

- On considère $\mathbb K = \mathbb R$ ou $\mathbb K = \mathbb C$. Dans tout ce qui suit, $(E, \| \ \|_E)$ et $(F, \| \ \|_F)$ sont des $\mathbb K$-espaces vectoriels normés de dimension finie.
- Soit $A$ une partie non vide de $E$. Pour $n \in \mathbb N$, soit $f_n : A \to F$. On veut étudier la *suite de fonctions* $(f_n)_{n \in \mathbb N}$.
  La théorie est exposée pour des fonctions définies sur une partie $A$ de $E$. Cependant, lorsqu'il s'agira de dérivées ou d'intégrales, la situation sera restreinte aux fonctions définies sur un intervalle de $\mathbb R$ d'intérieur non vide.
- Le cas le plus fréquent est celui des fonctions numériques de variable réelle. Autrement dit, le cas $A \subset \mathbb R$ et $F = \mathbb R$. Dans un premier temps, on pourra se limiter à cette situation.
- On rappelle ce qu'est la norme infinie pour une fonction $f$ <u>bornée</u> de $A$ dans $F$ :
  $$\boxed{\|f\|_\infty^A := \sup_{x \in A} \|f(x)\|_F}, \qquad \boxed{\|f\|_\infty^A := \sup_{x \in A} |f(x)|} \text{ dans le cas } F = \mathbb K.$$

---

## 1 Convergence simple (p. 1)

**Définition 1 (convergence simple)**
Pour chaque $n \in \mathbb N$, soit $f_n : A \to F$. Soit $f : A \to F$.
On dit que la *suite de fonctions $(f_n)_{n \in \mathbb N}$ converge simplement vers $f$* sur $A$ si
$$\boxed{\forall x \in A, \quad \lim_{n \to +\infty} f_n(x) = f(x)}.$$

**Remarques**
- i. *Si elle existe, la fonction $f$ limite simple est unique.*
- ii. *Comme $E$ et $F$ sont de dimension finie, il n'est pas utile de préciser les normes utilisées.*
- iii. *Comme $F$ est de dimension finie, la convergence simple se caractérise par la convergence simple des suites des fonctions coordonnées dans une base.*

**Exemple 1 (les propriétés « algébriques » passent à la limite simple)**
Soit $(f_n)_n$ une suite de fonctions $\mathbb R \to \mathbb R$ qui converge simplement vers $f$.
Si les fonctions $f_n$ sont croissantes (resp. paires, resp. convexes, resp. $T$-périodiques), montrer que $f$ l'est aussi.

**Exemple 2 (les propriétés « analytiques » ne passent pas à la limite simple)** (p. 2)
- a. Pour $n \in \mathbb N$, soit $f_n : x \in [0,1] \mapsto x^n \in \mathbb R$.
  Montrer que la suite de fonctions $(f_n)_n$ converge simplement sur $[0,1]$.
  *Les fonctions $f_n$ sont toutes $\mathscr C^\infty$, pourtant leur limite simple n'est même pas continue. La continuité et la dérivabilité ne se transmettent pas par limite simple.*
- b. Pour $n \in \mathbb N$ et $x \in [0,1]$, on pose
  $$g_n(t) := \begin{cases} n^3 t\left(\dfrac1n - t\right) & \text{si } 0 \leqslant t \leqslant \dfrac1n \\[2mm] 0 & \text{si } \dfrac1n < t \leqslant 1 \end{cases}.$$
  Montrer que la suite de fonctions $(g_n)_n$ converge simplement sur $[0,1]$.
  Calculer $\displaystyle\lim_{n \to +\infty} \int_0^1 g_n(t)\,\mathrm dt$ et $\displaystyle\int_0^1 \lim_{n \to +\infty} g_n(t)\,\mathrm dt$.
  *Les intégrales ne passent pas à la limite simple.*

---

## 2 Convergence uniforme (p. 2)

### 2.1 Définitions

**Remarque**
*Pour chaque $n \in \mathbb N$, soit $f_n : A \to F$. Soit $f : A \to F$. La suite de fonctions $(f_n)_{n \in \mathbb N}$ converge simplement vers $f$ sur $A$ si*
$$\forall x \in A \quad \forall \varepsilon > 0 \quad \exists n_0 \in \mathbb N \quad \forall n \geqslant n_0, \quad \|f_n(x) - f(x)\|_F \leqslant \varepsilon.$$
*Le rang $n_0$ dépend de $\varepsilon$ mais aussi de $x$.*

**Définition 2 (convergence uniforme)**
Pour chaque $n \in \mathbb N$, soit $f_n : A \to F$. Soit $f : A \to F$.
On dit que la *suite de fonctions $(f_n)_{n \in \mathbb N}$ converge uniformément vers $f$* sur $A$ si
$$\boxed{\forall \varepsilon > 0 \quad \exists n_0 \in \mathbb N \quad \forall n \geqslant n_0 \quad \forall x \in A, \quad \|f_n(x) - f(x)\|_F \leqslant \varepsilon}.$$
*Le rang $n_0$ dépend seulement de $\varepsilon$, pas de $x \in A$.*

**Remarque 1 (évidence)**
La convergence uniforme vers $f$ implique la convergence simple vers $f$.

**Théorème 1 (caractérisation indispensable de la convergence uniforme)**
Soit $(f_n)_n$ une suite de fonctions de $A$ dans $F$. Soit $f : A \to F$. Il y a équivalence entre
- i) la suite de fonctions $(f_n)_{n \in \mathbb N}$ converge uniformément vers $f$ sur $A$ ;
- ii) les fonctions $f_n - f$ sont bornées à partir d'un certain rang et
  $$\boxed{\lim_{n \to +\infty} \|f_n - f\|_\infty^A = 0}.$$

**Remarques** (p. 3)
- i. *S'il y a convergence uniforme sur $A$ alors il y a convergence uniforme sur toute partie $B \subset A$.*
- ii. *La convergence uniforme n'a de sens qu'énoncée sur la partie $A$ toute entière ; c'est une propriété globale.*
- iii. *Comme $E$ et $F$ sont de dimension finie, il n'est pas utile de préciser les normes utilisées.*

**Exemple 3 (erreur mortelle…)**
$\boxed{\text{La convergence uniforme sur diverses parties n'assure pas la convergence uniforme sur leur réunion.}}$
Pour $n \in \mathbb N$, soit $f_n : x \in [0,1[ \mapsto x^n \in \mathbb R$.
- a. Soit $a \in [0,1[$. Montrer que la suite de fonctions $(f_n)_n$ converge uniformément vers $0$ sur $[0,a]$.
- b. Bien que $\displaystyle\bigcup_{a \in [0,1[} [0,a] = [0,1[$, démontrer que $(f_n)_n$ ne converge pas uniformément sur $[0,1[$.

### 2.2 Étudier une convergence uniforme

**Méthode 2 (établir une convergence uniforme)**
Soit $(f_n)_n$ une suite de fonctions dont on veut établir la convergence uniforme.
1. On détermine la limite simple $f$ de $f_n$.
2. On cherche un réel $\alpha_n$ $\boxed{\text{indépendant de } x}$ tel que
   $$\left(\forall x \in A, \quad \|f_n(x) - f(x)\|_F \leqslant \alpha_n\right) \quad\text{et}\quad \lim_{n \to +\infty} \alpha_n = 0.$$
   On en déduit alors que
   $$\|f_n - f\|_\infty^A \leqslant \alpha_n \quad \underline{\text{puis}}, \text{ par encadrement, que} \quad \lim_{n \to +\infty} \|f_n - f\|_\infty^A = 0.$$
3. Une façon d'obtenir cette majoration est d'étudier la fonction $x \mapsto \|f_n(x) - f(x)\|_F$ pour calculer exactement $\|f_n - f\|_\infty$.

**Méthode 3 (contredire une convergence uniforme)**
Soit $(f_n)_n$ une suite de fonctions convergeant simplement vers $f$. Si on veut démontrer qu'il n'y a pas convergence uniforme sur $A$.
1. On peut raisonner par l'absurde. En cas de convergence uniforme, pour toute suite $(a_n)_n \in A^{\mathbb N}$ on aurait (à partir d'un certain rang)
   $$\|f_n(a_n) - f(a_n)\|_F \leqslant \|f_n - f\|_\infty^A \longrightarrow 0, \text{ donc } \lim_{n \to +\infty} \|f_n(a_n) - f(a_n)\|_F = 0.$$
   Il suffit de trouver une suite $(a_n)_n$ contredisant cela.
2. On peut contredire la conclusion de l'un des théorèmes qui vont suivre, basés sur une hypothèse de convergence uniforme.

**Exemple 4 (convergences uniformes)**
Étudier la convergence des suites de fonctions.
- a. Pour $n \in \mathbb N$, $f_n : x \in [0,1] \mapsto x^n(1-x) \in \mathbb R$.
- b. Pour $n \in \mathbb N^\star$, $f_n : x \in \mathbb R \mapsto x\operatorname{Arctan}(nx) \in \mathbb R$.

**Exemple 5 (nier une convergence uniforme)** (p. 4)
Pour $n \in \mathbb N$, soit $f_n : x \in \mathbb R \mapsto \dfrac{\sin(nx)}{1 + n^2x^2} \in \mathbb R$.
- a. Limite simple ?
- b. Montrer que la convergence est uniforme sur tout intervalle $[a, +\infty[$, $a > 0$.
- c. Montrer qu'$\boxed{\text{il n'y a pas convergence uniforme sur } \mathbb R_+^\star}$. $\boxed{\textit{Pourtant } \bigcup_{a > 0} [a, +\infty[ = \mathbb R_+^\star}$…

---

## 3 Continuité de la limite d'une suite de fonctions (p. 4)

### 3.1 Convergence uniforme et continuité

**Théorème 4 (la continuité passe à la limite uniforme)**
Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions définies sur $A$. On suppose que
$$\text{la suite de fonctions } (f_n)_{n \in \mathbb N} \text{ converge \underline{uniformément} vers } f \text{ sur } A.$$
1. Si les fonctions $f_n$ sont continues en $a \in A$ alors $f$ est continue en $a$.
2. Si les fonctions $f_n$ sont continues sur $A$ alors $f$ est continue sur $A$.

**Corollaire 5 (une hypothèse locale suffit)**
Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions définies sur $A$. Soit $f : A \to F$. On suppose que
$$\text{la suite de fonctions } (f_n)_{n \in \mathbb N} \text{ converge \underline{uniformément} vers } f \text{ au voisinage de chaque point de } A.$$
1. Si les fonctions $f_n$ sont continues en $a \in A$ alors $f$ est continue en $a$.
2. Si les fonctions $f_n$ sont continues sur $A$ alors $f$ est continue sur $A$.

**Remarque 2 (convergence sur tout segment)**
- Si $A$ est un <u>intervalle</u> de $\mathbb R$, la convergence uniforme sur tout segment de $A$ assure la convergence uniforme au voisinage de chaque point.
- Parfois, d'autres types d'intervalles permettent de conclure.

### 3.2 Théorème de la double limite

**Théorème 6 (théorème de la double limite : interversion limite-limite)**
Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions définies sur $A$. Soit $f : A \to F$. Soit $a \in \overline A$. On suppose que
- i) $\forall n \in \mathbb N, \quad \displaystyle\lim_{x \to a} f_n(x) = \ell_n \in F$ ;
- ii) la suite de fonctions $(f_n)_{n \in \mathbb N}$ converge <u>uniformément</u> vers $f$ sur $A$.

Alors la suite $(\ell_n)_{n \in \mathbb N}$ est convergente. Sa limite $\ell$ vérifie
$$\lim_{x \to a} f(x) = \ell.$$

**Remarque** (p. 5)
$\boxed{\textit{Le théorème n'est pas valable sous l'hypothèse de convergence uniforme sur tout segment.}}$
La convergence uniforme <u>au voisinage de $a$</u> est cependant suffisante.

*Démonstration hors programme.*
*i) On montre que $(\ell_n)_n$ est une suite bornée.*
Par convergence uniforme, il existe $n_0 \in \mathbb N$ tel que
$$\forall n \geqslant n_0 \quad \forall x \in A, \quad \|f_n(x) - f(x)\|_F \leqslant 1.$$
Par inégalité triangulaire
$$\forall n \geqslant n_0 \quad \forall x \in A, \quad \|f_n(x) - f_{n_0}(x)\|_F \leqslant \|f_n(x) - f(x)\|_F + \|f(x) - f_{n_0}(x)\|_F \leqslant 2.$$
Par passage à la limite quand $x \to a$,
$$\forall n \geqslant n_0, \quad \|\ell_n - \ell_{n_0}\|_F \leqslant 2.$$
Puis
$$\forall n \geqslant n_0, \quad \|\ell_n\|_F \leqslant 2 + \|\ell_{n_0}\|_F.$$
*ii) On montre que la suite $(\ell_n)_n$ admet une valeur d'adhérence.*
Il s'agit d'une suite bornée de vecteurs de $F$, donc à termes dans une boule fermée de $F$. Cette boule fermée et fermée et bornée, donc compacte car $F$ est de dimension finie. Toute suite à termes dans un compact admet une valeur d'adhérence.
*iii) On montre que la suite $(\ell_n)_n$ admet au plus une valeur d'adhérence.*
Soit $\ell$ une valeur d'adhérence de $(\ell_n)_n$ et $\varphi : \mathbb N \to \mathbb N$ strictement croissante telle que
$$\lim_{n \to +\infty} \ell_{\varphi(n)} = \ell.$$
Soit $\varepsilon > 0$. Il existe $n_0 \in \mathbb N$ tel que
$$\forall n \geqslant n_0, \quad \|f_n - f\|_\infty \leqslant \frac13\varepsilon \quad\text{et}\quad \left\|\ell_{\varphi(n)} - \ell\right\|_F \leqslant \frac13\varepsilon.$$
Comme $\varphi(n_0) \geqslant n_0$, on obtient
$$\forall x \in A, \quad \|f(x) - \ell\|_F \leqslant \left\|f(x) - f_{\varphi(n_0)}(x)\right\|_F + \left\|f_{\varphi(n_0)}(x) - \ell_{\varphi(n_0)}\right\|_F + \left\|\ell_{\varphi(n_0)} - \ell\right\|_F \leqslant \frac13\varepsilon + \left\|f_{\varphi(n_0)}(x) - \ell_{\varphi(n_0)}\right\|_F + \frac13\varepsilon.$$
Mais $\displaystyle\lim_{x \to a} f_{\varphi(n_0)}(x) = \ell_{n_0}$, de sorte qu'il existe $\alpha > 0$ tel que
$$\forall x \in A \cap B_f(a,\alpha), \quad \left\|f_{\varphi(n_0)}(x) - \ell_{n_0}\right\|_F \leqslant \frac13\varepsilon.$$
En définitive,
$$\forall x \in A \cap B_f(a,\alpha), \quad \|f(x) - \ell\|_F \leqslant \frac13\varepsilon + \frac13\varepsilon + \frac13\varepsilon = \varepsilon.$$
On vient de montrer que
$$\ell = \lim_{x \to a} f(x).$$
Par unicité de la limite d'une fonction, cela laisse une seule valeur d'adhérence $\ell$ possible pour la suite $(\ell_n)_n$.
*iv) On conclut.*
La suite <u>bornée</u> $(\ell_n)_n$ de l'espace vectoriel <u>de dimension finie</u> $F$ admet une unique valeur d'adhérence. Un théorème assure alors sa convergence vers son unique valeur d'adhérence $\ell$. On a vu que dans ce cas
$$\lim \ell_n = \ell = \lim_{x \to a} f(x). \quad ⊠$$

**Remarque 3 (adaptation au cas d'une variable réelle $x$ tendant vers $\pm\infty$)**
1. Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions définies sur une partie non majorée $A$ de $\mathbb R$. Soit $f : A \to F$. On suppose que
   - i) $\forall n \in \mathbb N, \quad \displaystyle\lim_{x \to +\infty} f_n(x) = \ell_n \in F$ ;
   - ii) la suite de fonctions $(f_n)_{n \in \mathbb N}$ converge uniformément vers $f$ sur $A$.

   Alors la suite $(\ell_n)_{n \in \mathbb N}$ est convergente. Sa limite $\ell$ vérifie
   $$\lim_{x \to +\infty} f(x) = \ell.$$
2. Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions définies sur une partie non minorée $A$ de $\mathbb R$. Soit $f : A \to F$. On suppose que
   - i) $\forall n \in \mathbb N, \quad \displaystyle\lim_{x \to -\infty} f_n(x) = \ell_n \in F$ ;
   - ii) la suite de fonctions $(f_n)_{n \in \mathbb N}$ converge uniformément vers $f$ sur $A$.

   Alors la suite $(\ell_n)_{n \in \mathbb N}$ est convergente. Sa limite $\ell$ vérifie
   $$\lim_{x \to -\infty} f(x) = \ell.$$

*Démonstration.* Il suffit d'appliquer le théorème précédent aux fonctions $g_n : x \mapsto f_n\left(\dfrac1x\right)$ quand $x \to 0^+$ ou $0^-$. ⊠

---

## 4 Intégration de la limite d'une suite de fonctions (p. 6)

**Théorème 7 (primitivation d'une limite uniforme)**
Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions définies sur l'intervalle $I$ de $\mathbb R$. Soit $f : I \to F$. Soit $a \in I$. On suppose que
- i) $\forall n \in \mathbb N, \quad f_n$ est continue ;
- ii) la suite de fonctions $(f_n)_{n \in \mathbb N}$ <u>converge uniformément</u> vers $f$ <u>sur tout segment</u> de $I$.

On définit les fonctions $F_n$, $n \in \mathbb N$ par
$$\forall x \in I, \quad F_n(x) = \int_a^x f_n(t)\,\mathrm dt.$$
Alors la suite de fonctions $(F_n)_{n \in \mathbb N}$ <u>converge uniformément sur tout segment</u> de $I$ vers
$$F : x \mapsto \int_a^x f(t)\,\mathrm dt.$$

**Corollaire 8 (interversion limite-intégrale sur un segment)**
Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions continues sur le <u>segment</u> $[a,b]$ de $\mathbb R$. Soit $f : [a,b] \to F$. On suppose que
$$\text{la suite de fonctions } (f_n)_{n \in \mathbb N} \text{ \underline{converge uniformément} vers } f \text{ sur le \underline{segment} } [a,b].$$
Alors
$$\lim_{n \to +\infty} \int_a^b f_n(t)\,\mathrm dt = \int_a^b f(t)\,\mathrm dt.$$

---

## 5 Dérivation de la limite d'une suite de fonctions (p. 6)

**Théorème 9 (interversion limite-dérivée)**
Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions définies sur l'intervalle $I$ de $\mathbb R$. Soient $f, g : I \to F$. On suppose que
- i) les fonctions $f_n$ sont de classe $\mathscr C^1$ sur $I$ ;
- ii) la suite de fonctions $(f_n)_{n \in \mathbb N}$ converge simplement vers $f$ sur $I$ ;
- iii) la suite des fonctions dérivées $(f'_n)_{n \in \mathbb N}$ <u>converge uniformément</u> vers $g$ <u>sur tout segment</u> de $I$.

Alors
- a) la fonction $f$ est de classe $\mathscr C^1$ sur $I$ ;
- b) la suite de fonctions $(f_n)_{n \in \mathbb N}$ converge <u>uniformément</u> vers $f$ <u>sur tout segment</u> de $I$ ;
- c) $f' = g$.

Sous ces hypothèses, on a donc $f'(x) = \displaystyle\lim_{n \to +\infty} f'_n(x)$.

**Corollaire 10 (interversion limite-dérivée $k^e$)** (p. 7)
Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions définies sur l'intervalle $I$ de $\mathbb R$ convergeant simplement vers $f : I \to F$.
On suppose que
- i) les fonctions $f_n$ sont de classe $\mathscr C^k$ sur $I$ ;
- ii) pour $0 \leqslant j \leqslant k - 1$, la suite de fonctions $\left(f_n^{(j)}\right)_{n \in \mathbb N}$ convergent simplement sur $I$ ;
- iii) la suite de fonctions $\left(f_n^{(k)}\right)_{n \in \mathbb N}$ <u>converge uniformément sur tout segment</u> de $I$.

Alors
- a) la fonction $f$ est de classe $\mathscr C^k$ sur $I$ ;
- b) si $0 \leqslant j \leqslant k$, la suite $\left(f_n^{(j)}\right)_{n \in \mathbb N}$ converge <u>uniformément</u> vers $f^{(j)}$ <u>sur tout segment</u> de $I$.

*Démonstration.* Récurrence sur l'entier naturel $k$. Pour l'hérédité, on applique l'hypothèse de récurrence à la suite $(f'_n)_{n \in \mathbb N}$, puis on utilise le théorème pour remonter à la suite $(f_n)_{n \in \mathbb N}$. ⊠

---

## 6 Exercices (p. 7–9)

### Études explicites

**Énoncé 1 [◇◇◇]** *passe ton bac d'abord*
Soit $(f_n)_n$ la suite de fonctions définies sur $\mathbb R$ par $f_n(x) = \dfrac{nx}{1 + n^2x^2}$.
Étudier la convergence simple et uniforme de la suite de fonctions $(f_n)_n$.

**Énoncé 2 [◇◇◇]** *repasse-le !*
Sur $[0,\pi]$, on définit, pour $n \in \mathbb N$, $f_n(x) = \dfrac{\sin(x)}{x(1 + nx)}$ si $x \neq 0$ et $f_n(0) = 1$.
Étudier la convergence simple et uniforme de la suite de fonctions $(f_n)_n$ sur $[0,\pi]$.

**Énoncé 3 [♦◇◇]** *étude d'une suite de fonctions*
Soit $\alpha \in \mathbb R_+$. On définit la suite de fonction $(f_n)$ sur $[0,1]$ par $f_n(x) = n^\alpha x^n(1-x)$.
- a. Montrer que la suite de fonctions $(f_n)_n$ converge simplement sur $[0,1]$.
- b. CNS pour la convergence uniforme sur $[0,1]$ ?

**Énoncé 4 [♦◇◇]** *étude d'une suite de fonctions*
Soit $(f_n)_{n \in \mathbb N^\star}$ la suite de fonctions définies sur $[0,1]$ par $f_n(x) = n^2x(1 - nx)$ si $x \in \left[0, \frac1n\right]$ et $f_n(x) = 0$ sinon.
- a. Étudier la convergence simple de la suite de fonctions $(f_n)_n$.
  Étudier la convergence uniforme sur $[a,1]$ pour $a \in ]0,1]$.
- b. Calculer $\displaystyle\int_{[0,1]} f_n$. Y a-t-il convergence uniforme sur $[0,1]$ ?

**Énoncé 5 [♦◇◇]** *étude d'une suite de fonctions*
Sur $\mathbb R_+$, on définit, pour $n \in \mathbb N^\star$, $f_n(x) = \dfrac{\sin(nx)}{n\sqrt x}$ si $x > 0$ et $f_n(0) = 0$.
Étudier la convergence simple et uniforme de la suite de fonctions $(f_n)_n$ sur $\mathbb R_+$.

**Énoncé 6 [♦◇◇]** *étude d'une suite de fonctions*
On pose, pour $n \in \mathbb N$, $f_n : x \in \mathbb R \mapsto \dfrac{2^n x}{1 + n2^n x^2}$.
- a. Étudier la convergence simple de la suite $(f_n)$.
- b. On pose, pour $n \in \mathbb N^\star$, $I_n = \displaystyle\int_0^1 f_n(t)\,\mathrm dt$. Calculer $I_n$. La suite $(f_n)$ converge-t-elle uniformément sur $[0,1]$ ?
- c. Soit $a > 0$. La suite $(f_n)_n$ converge-t-elle uniformément sur $[a, +\infty[$ ?

**Énoncé 7 [♦◇◇]** *étude d'une suite de fonctions* (p. 8)
Soit, pour $n \in \mathbb N^\star$, $f_n : x \in \mathbb R \mapsto x^2\exp\left(-\sin\left(\dfrac xn\right)\right)$. Étudier la convergence simple puis uniforme de la suite de fonctions $(f_n)$ sur $\mathbb R$. Y a-t-il convergence uniforme sur tout segment de $\mathbb R$ ?

**Énoncé 8 [♦◇◇]** *une suite de fonctions*
Étudier la convergence simple et uniforme de la suite de fonctions $(f_n)_n$ définies sur $\mathbb R$ par
$$f_n(x) = \cos\left(\left(1 + \frac1n\right)x\right).$$

**Énoncé 9 [♦♦◇]** *étude d'une convergence uniforme*
Soit $f : \mathbb R \to \mathbb R^\star$. Pour $n \in \mathbb N$ et $x \in \mathbb R$, on pose
$$u_n(x) = \frac{(\operatorname{ch} f(x))^{2n} - 1}{(\operatorname{ch} f(x))^{2n} + 1}.$$
- a. Montrer que la suite de fonctions $(u_n)$ converge simplement sur $\mathbb R$.
- b. Montrer que la convergence est uniforme si et seulement si $\displaystyle\inf_{x \in \mathbb R} |f(x)| > 0$.

**Énoncé 10 [♦♦♦]** *étude d'une suite de fonctions*
Soit $f \in \mathscr C(\mathbb R, \mathbb R)$. Pour $n \in \mathbb N^\star$ et $x \in \mathbb R$, on définit
$$S_n(x) = \frac1n\sum_{k=0}^{n-1} f\left(x + \frac kn\right).$$
Montrer que la suite de fonctions $(S_n)_{n \in \mathbb N^\star}$ converge uniformément sur tout segment de $\mathbb R$.

### Études théoriques

**Énoncé 11 [♦♦◇]** *continuité uniforme et convergence uniforme*
Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions de $A$ dans $F$ convergeant uniformément vers la fonction $f$.
Si les fonctions $f_n$ sont uniformément continues, montrer que $f$ est uniformément continue.

**Énoncé 12 [♦♦◇]** *dérivée seconde bornée*
Soit $f : \mathbb R \to \mathbb R$ de classe $\mathscr C^2$ telle que $f''$ est bornée. Pour $n \in \mathbb N^\star$ on définit $f_n : x \mapsto n\left(f\left(x + \frac1n\right) - f(x)\right)$. Montrer que la suite de fonctions $(f_n)_n$ converge uniformément. *On pourra, pour le plaisir, se contenter de l'hypothèse $f'$ uniformémént continue.*

**Énoncé 13 [♦♦◇]** *étude d'une convergence uniforme*
Soient $f \in \mathscr C(]0, +\infty[)$ et $(a_n)_{n \in \mathbb N}$ et $(b_n)_{n \in \mathbb N}$ deux suites de réels $> 0$ telles que
$$\lim_{x \to 0} f(x) = \lim_{x \to +\infty} f(x) = 0 \quad\text{et}\quad \lim \frac{a_n}{b_n} = 0.$$
Pour $n \in \mathbb N$ et $x > 0$ on pose
$$u_n(x) = f(a_n x) \cdot f(b_n x).$$
Montrer que la suite de fonctions $(u_n)$ converge uniformément sur $]0, +\infty[$.

**Énoncé 14 [♦♦◇]** *CVU et intégrales*
Soit $(f_n)_n$ une suite de fonctions continues convergeant uniformément vers $f$ sur sur $[a,b]$.
Soient $\phi : [c,d] \to [a,b]$ continue et $\psi : \mathbb R \to \mathbb R$ continue. Démontrer que
$$\lim_{n \to +\infty} \int_c^d \psi \circ f_n \circ \phi = \int_c^d \psi \circ f \circ \phi.$$

**Énoncé 15 [♦♦◇]** *prolongement par continuité d'une fonction uniformément continue*
Soit $f : ]a,b] \to \mathbb R$ une fonction uniformément continue. Pour $n \in \mathbb N^\star$ et $x \in \left]a, \frac{a+b}{2}\right]$, on pose $f_n(x) = f\left(x + \dfrac{b-a}{2n}\right)$.
Démontrer que la suite de fonctions $(f_n)_n$ converge uniformément vers $f$ et en déduire que $f$ se prolonge par continuité en $a$.

**Énoncé 16 [♦♦◇]** *suite de fonctions lipschitziennes* (p. 9)
Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions définies sur l'intervalle $I$ (non vide) et qui converge simplement vers $f$ sur $I$.
On suppose qu'il existe $M \in \mathbb R_+^\star$ tel que toutes les fonctions $f_n$ sont $M$-lipschitziennes sur $I$. Montrer que la suite de fonctions $(f_n)_n$ converge uniformément sur tout segment inclus dans $I$.

**Énoncé 17 [♦♦♦]** *suite de fonctions convexes*
Soit $(f_n)_{n \in \mathbb N}$ une suite de fonctions définies sur l'intervalle ouvert $I$ (non vide) et qui converge simplement vers $f$ sur $I$.
- a. On suppose que toutes les fonctions $f_n$ sont convexes sur $I$. Montrer que la suite de fonctions $(f_n)_n$ converge uniformément sur tout segment inclus dans $I$.
- b. On ne suppose plus que $I$ est ouvert. On suppose que toutes les fonctions $f_n$ sont convexes sur $I$. En général, la suite de fonctions $(f_n)_n$ converge-t-elle uniformément sur tout segment inclus dans $I$ ?

**Énoncé 18 [♦♦♦]** *convergence uniforme d'une composée*
Soient $E, F, G$ des $\mathbb R$-e.v.d.f., $A$ une partie de $E$ et $K$ un fermé borné de $F$.
Soient $(f_n)_{n \in \mathbb N} \in \mathscr F(A,K)^{\mathbb N}$ et $(g_n)_{n \in \mathbb N} \in \mathscr C(K,G)^{\mathbb N}$ deux suites de fonctions convergeant uniformément. Montrer que la suite de fonctions $(g_n \circ f_n)_{n \in \mathbb N}$ converge uniformément.

**Énoncé 19 [♦♦♦]** *premier théorème de Dini*
Soient $(f_n)_{n \in \mathbb N}$ un suite de fonctions réelles continues convergeant simplement vers $f$ sur $[a,b]$. On suppose que $f$ est continue et que pour tout $x \in [a,b]$, la suite $\left(f_n(x)\right)_{n \in \mathbb N}$ est croissante. Montrer qu'il y a convergence uniforme sur $[a,b]$.

**Énoncé 20 [♦♦♦]** *second théorème de Dini*
Soient $f_n : [a,b] \to \mathbb R$ des fonctions réelles monotones. On suppose que la suite de fonctions $(f_n)_{n \in \mathbb N}$ converge simplement vers $f$. Si $f$ est continue, montrer que la convergence est uniforme.

**Énoncé 21 [♦♦♦]** *étude d'une suite de fonctions*
Pour $n \in \mathbb N^\star$, on définit $f_n$ sur $\mathbb R_+$ par $f_n(x) = \left(1 - \dfrac xn\right)^n$ si $x \in [0,n]$ et $f_n(x) = 0$ si $x > n$. Étudier la convergence simple et uniforme de la suite de fonctions $(f_n)_{n \in \mathbb N^\star}$ sur $\mathbb R_+$.

---

## Remarques de recopie

- p. 2, Exemple 2.b : « pour $n \in \mathbb N$ et $x \in [0,1]$ » puis la variable s'appelle $t$.
- p. 5, preuve du Théorème 6 : « Cette boule fermée et fermée et bornée » (lire « est fermée ») ; « $\lim_{x \to a} f_{\varphi(n_0)}(x) = \ell_{n_0}$ » et l'inégalité suivante (lire $\ell_{\varphi(n_0)}$).
- p. 7, Corollaire 10.ii : « convergent simplement » (lire « converge ») ; Énoncé 3 : « suite de fonction ».
- p. 8, Énoncé 12 : « uniformémént » ; Énoncé 14 : « vers $f$ sur sur $[a,b]$ ».
- p. 9, Énoncé 19 : « un suite ».
