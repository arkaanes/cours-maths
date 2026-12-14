# m03 — Séries

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Séries — Compléments », `03_séries.pdf` (Drive, dossier Cours, id `1sPtAgyaT5iRQNAAXcT92W-CXh0JXluxG`), 13 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Séries vectorielles dans le cadre de la dimension finie (1.1 Définitions et propriétés usuelles ; 1.2 Séries absolument convergentes) — 2 Rappels partiels de première année — 3 Règle de d'Alembert — 4 Comparaison série-intégrale — 5 Transformation d'Abel — 6 Sommation des relations de comparaison — 7 Exercices.

---

## 1 Séries vectorielles dans le cadre de la dimension finie (p. 1)

- On se place dans un espace vectoriel normé $E$ <u>de dimension finie</u>. La convergence des suites et les limites ne dépendent donc pas de la norme utilisée.
- On étend simplement les résultats basiques de première année.

### 1.1 Définitions et propriétés usuelles

**Définition 1 (série)**
Soit $(u_n)_{n \in \mathbb N}$ une suite de vecteurs de $E$.
- On note $\sum u_n$ la *série de terme général $u_n$*.
- Ses *sommes partielles* sont les sommes
  $$S_n := \sum_{k=0}^n u_k.$$
- La série $\sum u_n$ est *convergente* si la suite $(S_n)_n$ est convergente. Dans ce cas, et <u>seulement dans ce cas</u>, la *somme* et les *restes* de cette série convergente sont
  $$\sum_{n=0}^{+\infty} u_n := \lim_{n \to +\infty} \sum_{k=0}^n u_k \qquad R_n := \sum_{k=n+1}^{+\infty} u_k.$$
  On a alors $\displaystyle\sum_{k=0}^{+\infty} u_k = S_n + R_n$ et $\lim R_n = 0_E$.
- La série $\sum u_n$ est *divergente* si elle n'est pas convergente.

**Proposition 1 (condition NÉCESSAIRE de convergence)**
- Le terme général d'une série convergente tend vers $0_E$.
- Par contraposée, <u>si</u> le terme général ne tend pas vers $0$ <u>alors</u> la série est divergente. On parle de *divergence grossière*.

**Proposition 2 (linéarité de la somme)**
Soient $\sum u_n$ et $\sum v_n$ deux séries convergentes, $\lambda$ et $\mu$ deux scalaires. Alors la série $\sum(\lambda u_n + \mu v_n)$ est convergente et
$$\sum_{n=0}^{+\infty} (\lambda u_n + \mu v_n) = \lambda \sum_{n=0}^{+\infty} u_n + \mu \sum_{n=0}^{+\infty} v_n.$$

**Proposition 3 (lien suite-série)** (p. 2)
La suite $(u_n)_{n \in \mathbb N}$ converge si et seulement si la série $\sum(u_{n+1} - u_n)$ converge. Dans ce cas,
$$\sum_{n=0}^{+\infty} (u_{n+1} - u_n) = (\lim u_n) - u_0 \qquad \textit{(série télescopique).}$$

**Rappel 1 (étude dans une base)**
On suppose que $\mathscr B = (e_1, \dots, e_p)$ est une base de $E$. On considère une série $\sum u_n$ et on décompose le terme général dans la base $\mathscr B$ :
$$u_n = u_n^{(1)} e_1 + \dots + u_n^{(p)} e_p.$$
Alors
$$\text{la série } \sum u_n \text{ converge} \iff \text{les séries } \sum_n u_n^{(i)} \text{ convergent.}$$
Dans ce cas,
$$\sum_{n=0}^{+\infty} u_n = \left(\sum_{n=0}^{+\infty} u_n^{(1)}\right) e_1 + \dots + \left(\sum_{n=0}^{+\infty} u_n^{(p)}\right) e_p.$$
*(convergence coordonnée par coordonnée.)*

**Exemples**
- i. *On sait que $(1, i)$ est une base du $\mathbb R$-espace vectoriel $\mathbb C$. Dans le cas des séries à termes complexes, on retrouve le lien entre les convergences de $\sum u_n$, $\sum \operatorname{Re}(u_n)$ et $\sum \operatorname{Im}(u_n)$.*
- ii. *Une série matricielle $\sum A_n$ d'éléments de $\mathscr M_{p,q}(\mathbb K)$ est convergente si et seulement si les $pq$ séries numériques de termes généraux les coefficients de $A_n$ sont convergentes.*
  *Le $\mathbb K$-espace vectoriel $\mathscr M_{p,q}(\mathbb K)$ est de dimension finie, donc toutes ses normes sont équivalentes. Il n'est pas utile de préciser la norme utilisée.*

### 1.2 Séries absolument convergentes

**Définition 2 (absolue convergence)**
Une série $\sum u_n$ est dite *absolument convergente* si la série numérique $\sum \|u_n\|$ est convergente.

**Remarques**
- i. *Dans le cas de $\mathbb R$ ou $\mathbb C$ munis de leur norme valeur absolue ou module, on retrouve la définition usuelle des séries réelles ou complexes absolument convergentes.*
- ii. *Comme $E$ est de dimension finie, les normes sont toutes équivalentes. La définition ne dépend donc pas de la norme. (Ce ne serait plus le cas en dimension infinie.)*
- iii. *Étudier la convergence absolue d'une série vectorielle revient à étudier la convergence de la série à terme positifs $\sum \|u_n\|$. Toutes les méthodes de première année s'appliquent : critère de majoration, des $O$, des équivalents…*

**Théorème 4 (seulement en dimension finie !)**
<u>Si $E$ est de dimension finie</u> alors toute série absolument convergente est convergente.

**Proposition 5 (inégalité triangulaire)** (p. 3)
Si $\sum u_n$ est une série convergente telle que $\sum \|u_n\|$ est convergente, alors
$$\left\| \sum_{n=0}^{+\infty} u_n \right\| \leqslant \sum_{n=0}^{+\infty} \|u_n\|.$$

*Démonstration.* Passage à la limite quand $n \to +\infty$ dans l'inégalité large $\left\| \displaystyle\sum_{k=0}^n u_k \right\| \leqslant \displaystyle\sum_{k=0}^n \|u_k\|$. ⊠

**Exemple 1 (série matricielle et inverse classique)**
Soit $\| \ \|$ une *norme d'algèbre* sur $\mathscr M_n(\mathbb K)$, c'est-à-dire une norme telle que
$$\forall A, B \in \mathscr M_n(\mathbb K), \quad \|AB\| \leqslant \|A\|\,\|B\|.$$
*Il en existe : les normes subordonnées seront des exemples de telles normes.*
On admet provisoirement que l'on peut passer à la limite dans un produit matriciel.
- a. Soit $H \in \mathscr M_n(\mathbb K)$ telle que $\|H\| < 1$. Montrer que $I_n - H \in GL_n(\mathbb K)$ et exprimer $(I_n - H)^{-1}$ à l'aide d'une série matricielle.
- b. Soit $A \in GL_n(\mathbb K)$ et $r = \left\|A^{-1}\right\|^{-1}$. Montrer que
  $$B(A, r) \subset GL_n(\mathbb K).$$

---

## 2 Rappels partiels de première année (p. 3)

**Remarque**
*Tous les résultats de première année sont fondamentaux, notamment les familles sommables et la sommation par paquets…*

**Proposition 6 (séries de référence)**
1. *série géométrique*
   Soit $q \in \mathbb C$. Alors
   $$\sum q^n \text{ converge} \iff |q| < 1$$
   $$\text{Si } |q| < 1 \text{ alors } \sum_{n=0}^{+\infty} q^n = \frac{1}{1-q}.$$
2. *série de Riemann*
   Soit $\alpha \in \mathbb R$. Alors
   $$\sum \frac{1}{n^\alpha} \text{ converge} \iff \alpha > 1.$$
3. *développement en série entière de l'exponentielle*
   Pour tout $z \in \mathbb C$,
   $$\sum \frac{z^n}{n!} \text{ converge et } \sum_{n=0}^{+\infty} \frac{z^n}{n!} = e^z.$$

**Proposition 7 (critères de convergence pour des séries à termes <u>POSITIFS</u>)** (p. 4)
1. *critère de majoration*
   $$\text{Si } 0 \leqslant u_n \leqslant v_n \text{ et } \sum v_n \text{ converge alors } \sum u_n \text{ converge.}$$
2. *critère des équivalents*
   $$\text{Si } u_n \sim v_n \text{ et } v_n > 0 \text{ alors } \sum u_n \text{ converge} \iff \sum v_n \text{ converge.}$$

**Exemple 2 (constante d'Euler : preuve rapide)**
On pose $u_n = \displaystyle\sum_{k=1}^n \frac1k - \ln n$. Montrer que la série $\sum(u_n - u_{n-1})$ est convergente. En déduire qu'il existe une constante réelle $\gamma$, appelée *la constante d'Euler*, telle que
$$\sum_{k=1}^n \frac1k = \ln(n) + \gamma + o(1).$$

**Proposition 8 (convergence absolue)**
1. Si $\sum |u_n|$ converge alors $\sum u_n$ converge. Réciproque fausse.
2. *critère des $O$*
   $$\text{Si } u_n = O(v_n) \text{ et } \sum v_n \text{ converge } \underline{\text{absolument}}, \text{ alors } \sum u_n \text{ converge } \underline{\text{absolument}}.$$
3. *produit de Cauchy*
   $$\text{On pose } c_n = \sum_{k=0}^n a_k b_{n-k}.$$
   $$\text{Si } \sum |a_n| \text{ et } \sum |b_n| \text{ convergent, alors } \sum |c_n| \text{ converge et}$$
   $$\left(\sum_{n=0}^{+\infty} a_n\right)\left(\sum_{n=0}^{+\infty} b_n\right) = \sum_{n=0}^{+\infty} c_n.$$

**Proposition 9 (théorème des séries alternées)**
On suppose que la suite réelle $(u_n)$ <u>décroît vers $0$</u>. Les propriétés suivantes sont alors satisfaites.
- La série $\sum(-1)^n u_n$ converge.
- *La valeur absolue du reste est majorée par la valeur absolue du premier terme négligé :*
  $$\boxed{\left| \sum_{n=p}^{+\infty} (-1)^n u_n \right| \leqslant \left| (-1)^p u_p \right|}.$$
- *Le signe du reste est le signe du premier terme négligé :*
  $$\boxed{\operatorname{sgn}\left( \sum_{n=p}^{+\infty} (-1)^n u_n \right) = \operatorname{sgn}\big((-1)^p u_p\big)}.$$

**Méthode 10 (étude de la nature d'une série : méthode du développement asymptotique)** (p. 5)
Étude de la nature d'une série numérique $\sum u_n$ quand le terme général est donné explicitement.
Si des estimations immédiates ne concluent pas (DVG, CVA par majoration, équivalent ou $O$), dans la plupart des cas, on effectue un **développement asymptotique** du terme général $u_n$ jusqu'à obtenir
- ou bien
  $$u_n = \underbrace{\dots}_{\sum \text{ CV}} + \dots + \underbrace{\dots}_{\sum \text{ CV}} + \underbrace{r_n}_{\sum r_n \text{ DV}}. \quad \text{Alors } \sum u_n \text{ est divergente.}$$
- Ou bien
  $$u_n = \underbrace{\dots}_{\sum \text{ CV}} + \dots + \underbrace{\dots}_{\sum \text{ CV}} + \underbrace{O(r_n)}_{\sum r_n \text{ CVA}}. \quad \text{Alors } \sum u_n \text{ est convergente.}$$

**Exemple 3 (natures de séries)**
Étudier la nature de $\sum u_n$.
- a. $u_n = \ln\left(1 + \dfrac{(-1)^n}{n^\alpha}\right)$, $\alpha \in \mathbb R_+^\star$.
- b. $u_n = \exp\left(\dfrac{(-1)^n}{n + (-1)^n \ln n}\right) - 1$.
- c. $u_n = \sqrt{n^2 + n + 1} - \sqrt[3]{n^3 + \alpha n^2 + \beta n + \gamma}$.

---

## 3 Règle de d'Alembert (p. 5)

**Proposition 11 (règle de d'Alembert)**
Soit $(u_n)_n$ une suite de complexes <u>non nuls</u> telle que $\ell = \lim \left| \dfrac{u_{n+1}}{u_n} \right|$ existe dans $\mathbb R_+ \cup \{+\infty\}$.
- Si $\ell < 1$ alors $\sum u_n$ converge absolument ;
- Si $\ell > 1$ alors $\sum u_n$ diverge grossièrement ;
- Si $\ell = 1$ on ne peut rien dire.

**Remarques**
- i. *Ce critère échoue sur des séries de natures aussi évidentes que $\sum n^{12}$ et $\sum \frac{1}{n^{12}}$. Comme le montre la preuve, il ne s'applique qu'aux séries convergentes sous-géométriques ou divergentes sur-géométriques. Il est inefficace dans les nombreux autres cas.*
- ii. *On emploie ce critère quand le terme général est sous forme d'un produit.*
- iii. $\boxed{\textit{Ce critère ne s'applique pas si le terme général s'annule une infinité de fois}}$ *(on parle alors de série lacunaire).*

**Exemples**
- i. *Retrouvons la convergence de la série $\sum \frac{z^n}{n!}$. Si $z \in \mathbb C^\star$, on pose $u_n = \frac{z^n}{n!}$. Alors $\left|\frac{u_{n+1}}{u_n}\right| = \frac{|z|}{n+1} \longrightarrow 0$, de sorte que $\sum \frac{z^n}{n!}$ converge absolument d'après la règle de d'Alembert.*
- ii. *Déterminons la limite de $\frac{n!}{n^n}$. Pour $n \in \mathbb N^\star$, posons $u_n = \frac{n!}{n^n}$. Alors*
  $$\left|\frac{u_{n+1}}{u_n}\right| = \frac{(n+1)!}{n!} \cdot \frac{n^n}{(n+1)^{n+1}} = \left(1 + \frac1n\right)^{-n} = \exp\left(-n \ln\left(1 + \frac1n\right)\right) \longrightarrow e^{-1} < 1.$$
  *D'après la règle de d'Alembert,* (p. 6)
  $$\text{la série } \sum \frac{n!}{n^n} \text{ est convergente. En particulier } \lim_{n \to +\infty} \frac{n!}{n^n} = 0.$$

---

## 4 Comparaison série-intégrale (p. 6)

### Rappel : cas d'une fonction monotone

**Rappel 2 (technique de comparaison série-intégrale)**
Soit $f : [a, +\infty[ \to \mathbb R$ continue par morceaux et décroissante. Si $k$ est un entier tel que $k \geqslant a$ alors
$$f(k+1) \leqslant \int_k^{k+1} f(t)\,\mathrm dt \leqslant f(k).$$
*(Figure du poly : graphe décroissant $y = f(x)$ ; sur $[k, k+1]$, « rectangle au-dessus d'aire égale à $f(k)$ » et « rectangle au-dessous d'aire égale à $f(k+1)$ ».)*
Cela permet d'encadrer des sommes partielles ou des restes (en cas de convergence) de séries : si $n \geqslant n_0 \geqslant a$,
$$\boxed{f(n) + \int_{n_0}^n f(t)\,\mathrm dt \leqslant \sum_{k=n_0}^n f(k) \leqslant f(n_0) + \int_{n_0}^n f(t)\,\mathrm dt}.$$

**Exemple 4 (constante d'Euler)**
- a. Soit $f : \mathbb R_+^\star \to \mathbb R$ continue par morceaux, décroissante et minorée. Montrer que la série $\sum\left(f(n) - \displaystyle\int_n^{n+1} f(t)\,\mathrm dt\right)$ est convergente. En déduire qu'il existe une constante $\gamma_f$ telle que
  $$\sum_{k=1}^n f(k) = \int_1^n f(t)\,\mathrm dt + \gamma_f + o(1).$$
- b. Montrer qu'il existe une constante réelle $\gamma$, appelée *constante d'Euler*, telle que
  $$\sum_{k=1}^n \frac1k = \ln(n) + \gamma + o(1).$$

**Exemple 5 (sommes partielles ou restes d'une série de Riemann)**
- a. Soient $\alpha \in ]0,1[$ et, pour $n \in \mathbb N^\star$, $S_n = \displaystyle\sum_{k=1}^n \frac{1}{k^\alpha}$. Équivalent simple de $S_n$ ?
- b. Soient $\alpha \in ]1, +\infty[$ et, pour $n \in \mathbb N^\star$, $R_n = \displaystyle\sum_{k=n}^{+\infty} \frac{1}{k^\alpha}$. Équivalent simple de $R_n$ ?

Rappel : le cas $\alpha = 1$ est déjà connu, $\displaystyle\sum_{k=1}^n \frac1k = \ln(n) + \gamma + o(1)$.

---

## 5 Transformation d'Abel (p. 7)

**Lemme 12 (transformation d'Abel : intégration par parties discrète)**
Soient $(a_n)_{n \in \mathbb N}$ et $(b_n)_{n \in \mathbb N}$ deux suites complexes et $A_n = \displaystyle\sum_{k=0}^{n-1} a_k$. Alors $\displaystyle\sum_{k=0}^{n-1} a_k b_k = A_n b_n - \sum_{k=0}^{n-1} A_{k+1}(b_{k+1} - b_k)$.

**Exemple 6 (séries semi-convergentes)**
Démontrer que les séries $\sum \dfrac{\sin n}{n}$ et $\sum \dfrac{\cos n}{n}$ sont convergentes.

---

## 6 Sommation des relations de comparaison (p. 7)

**Proposition 13 (sommation des relations de comparaison)**
Soient $(u_n)_{n \in \mathbb N}$ et $(v_n)_{n \in \mathbb N}$ deux suites telles que
$$\boxed{v_n > 0 \text{ à partir d'un certain rang}}.$$
1. *cas divergent : les sommes partielles*
   On suppose que $\boxed{\sum v_n \text{ diverge}}$.
   $$\text{Si } u_n = O(v_n) \text{ alors } \sum_{k=0}^n u_k = O\left(\sum_{k=0}^n v_k\right)$$
   $$\text{Si } u_n = o(v_n) \text{ alors } \sum_{k=0}^n u_k = o\left(\sum_{k=0}^n v_k\right)$$
   $$\text{Si } u_n \sim v_n \text{ alors } \sum_{k=0}^n u_k \sim \sum_{k=0}^n v_k.$$
2. *cas convergent : les restes*
   On suppose que $\boxed{\sum v_n \text{ converge}}$.
   $$\text{Si } u_n = O(v_n) \text{ alors } \sum_{k=n+1}^{+\infty} u_k = O\left(\sum_{k=n+1}^{+\infty} v_k\right)$$
   $$\text{Si } u_n = o(v_n) \text{ alors } \sum_{k=n+1}^{+\infty} u_k = o\left(\sum_{k=n+1}^{+\infty} v_k\right)$$
   $$\text{Si } u_n \sim v_n \text{ alors } \sum_{k=n+1}^{+\infty} u_k \sim \sum_{k=n+1}^{+\infty} v_k.$$

**Exemple 7 (obtenir facilement un équivalent)**
- a. Soit $\alpha > 1$. Montrer que
  $$\sum_{k=n}^{+\infty} \frac{1}{k^\alpha} \sim \frac{1}{\alpha - 1} \cdot \frac{1}{n^{\alpha - 1}}.$$
- b. En utilisant $u_n = \displaystyle\sum_{k=1}^n \frac1k - \ln(n)$ et un équivalent simple de $u_n - u_{n-1}$, montrer que
  $$\sum_{k=1}^n \frac1k = \ln(n) + \gamma + \frac{1}{2n} + o\left(\frac1n\right).$$

**Corollaire 14 (théorème de Césaro)** (p. 8)
Soit $(u_n)_{n \in \mathbb N}$ une suite telle que
$$\lim u_n = \ell \in \mathbb K.$$
On permet $\ell = \pm\infty$ dans le cas s'une suite réelle. Alors
$$\lim_{n \to +\infty} \frac1n \sum_{k=0}^{n-1} u_k = \ell.$$
*(limite des moyennes des premiers termes)*

---

## 7 Exercices (p. 8–13)

**Énoncé 1 [♦♦♦]** *suite décroissante de boules fermées*
On suppose que $E$ est un espace vectoriel normé de dimension finie. Soient $(a_n)_n \in E^{\mathbb N}$ et $(r_n)_n \in \left(\mathbb R_+^\star\right)^{\mathbb N}$. On suppose que
$$\forall n \in \mathbb N, \quad B_f(a_{n+1}, r_{n+1}) \subset B_f(a_n, r_n).$$
- a. Montrer que pour tout $n \in \mathbb N$,
  $$\|a_{n+1} - a_n\| \leqslant r_n - r_{n+1}.$$
- b. Montrer que les suites $(a_n)_n$ et $(r_n)_n$ convergent.
- c. Montrer que
  $$\bigcap_{n \in \mathbb N} B_f(a_n, r_n) \text{ est une boule fermée.}$$

### Révisions de première année : convergence et somme

**Énoncé 2 [♦♦◇]** *terme général décroissant*
Soit $(u_n)$ une suite décroissante telle que $\sum u_n$ est convergente. Montrer que $u_n = o\left(\dfrac1n\right)$.

**Énoncé 3 [♦♦◇]** *regroupement de termes*
On définit
$$u_n = \begin{cases} \dfrac1n & \text{si } n \text{ est un carré} \\[2mm] \dfrac{1}{n^2} & \text{sinon} \end{cases}.$$
Étudier la nature de la série $\sum u_n$.

**Énoncé 4 [♦♦◇]** *possible ?*
Soit $(u_n) \in (]0, +\infty[)^{\mathbb N}$. Les séries $\sum u_n$ et $\sum \dfrac{1}{n^2 u_n}$ peuvent-elles converger simultanément ?

**Énoncé 5 [♦◇◇]** *convergence et somme*
Convergence et somme de la série de terme général
$$u_n = \frac{n-1}{n^3 + 3n^2 + 2n}.$$

**Énoncé 6 [♦♦◇]** *convergence et somme*
Convergence et somme de la série de terme général
$$u_n = \ln\left(1 + \frac{2}{n(n+3)}\right).$$

**Énoncé 7 [♦◇◇]** *convergence et somme* (p. 9)
Convergence et somme de la série de terme général
$$u_n = \frac{n^2 + n + 1}{n!}.$$

**Énoncé 8 [♦♦◇]** *convergence et somme*
Convergence et somme de la série de terme général
$$u_n = \frac{\sin\left(\frac{1}{n(n+1)}\right)}{\cos\left(\frac1n\right)\cos\left(\frac{1}{n+1}\right)}.$$

**Énoncé 9 [♦♦◇]** *convergence et somme*
Convergence et somme de la série de terme général
$$u_n = \ln\left(\frac{\ln^2(n+1)}{\ln(n) \cdot \ln(n+2)}\right).$$

**Énoncé 10 [♦♦◇]** *convergence et somme*
On définit la suite de Fibonacci par
$$\begin{cases} F_0 = 0 \quad F_1 = 1 \\ \forall n \in \mathbb N \quad : \quad F_{n+2} = F_{n+1} + F_n. \end{cases}$$
- a. Pour $n \in \mathbb N^\star$, montrer que : $F_n^2 - F_{n+1}F_{n-1} = (-1)^{n-1}$.
- b. Pour $x > 0$ et $y > 0$, montrer que $\operatorname{Arctan} x - \operatorname{Arctan} y = \operatorname{Arctan}\left(\dfrac{x - y}{1 + xy}\right)$.
- c. Convergence et somme de la série $\sum \operatorname{Arctan}\left(\dfrac{1}{F_{2k+1}}\right)$.

**Énoncé 11 [♦♦◇]** *convergence et somme*
Convergence et somme de la série
$$\sum_{n=0}^{+\infty} \operatorname{Arctan}\left(\frac{1}{n^2 + n + 1}\right).$$

**Énoncé 12 [♦♦◇]** *convergence et somme*
Convergence et somme de la série de terme général
$$u_n = (-1)^n \ln\left(1 + \frac1n\right).$$

**Énoncé 13 [♦♦◇]** *convergence et somme*
On pose
$$u_n = a \ln n + b \ln(n+1) + c \ln(n+2).$$
Trouver une condition nécessaire et suffisante sur $(a,b,c) \in \mathbb R^3$ pour que la série $\sum u_n$ converge. Dans ce cas, déterminer sa somme.

**Énoncé 14 [♦♦◇]** *convergence et somme*
On pose
$$u_n = a\sqrt n + b\sqrt{n+1} + c\sqrt{n+2}.$$
Trouver une condition nécessaire et suffisante sur $(a,b,c) \in \mathbb R^3$ pour que la série $\sum u_n$ converge. Dans ce cas, déterminer sa somme.

**Énoncé 15 [♦♦◇]** *convergence et somme*
Convergence et somme de la série
$$\sum_{n=0}^{+\infty} \sum_{k=1}^{+\infty} \frac{(-1)^{n+k-1}}{(n+k)^2}.$$

**Énoncé 16 [♦♦◇]** *convergence et somme* (p. 10)
Pour $n \in \mathbb N^\star$, soit $u_n = \dfrac{n - 3\left\lfloor \frac n3 \right\rfloor}{n(n+1)}$. Calculer $\displaystyle\sum_{n=1}^{+\infty} u_n$.

**Énoncé 17 [♦♦♦]** *convergence et somme*
Convergence et somme de la série de terme général
$$u_n = \frac{1}{n(4n^2 - 1)}.$$

**Énoncé 18 [♦♦◇]** *nature et somme*
On suppose que $(u_n)$ décroît et que $\sum u_n$ converge. Montrer que $\sum n(u_n - u_{n+1})$ converge et déterminer sa somme.

**Énoncé 19 [♦♦♦]** *convergence et somme*
Pour $n \in \mathbb N^\star$, soit $c(n)$ le nombre de chiffres dans l'écriture décimale de l'entier $n$. Convergence et somme de $\sum \dfrac{c(n)}{n(n+1)}$.

**Énoncé 20 [♦♦♦]** *convergence et somme*
Pour $n \in \mathbb N^\star$, soit $c(n)$ le nombre de chiffres dans l'écriture décimale de l'entier $n$. Étudier la nature de la série $\sum \dfrac{1}{a^{c(n)}}$ pour $a > 0$. En cas de convergence, calculer sa somme.

### Révisions de première année : étude de la nature d'une série

**Énoncé 21 [♦♦◇]** *un critère de convergence*
Soient $(u_n)$, $(v_n)$ et $(w_n)$ trois suites réelles telles que
$$u_n \leqslant v_n \leqslant w_n \text{ à partir d'un certain rang.}$$
On suppose que les séries $\sum u_n$ et $\sum w_n$ sont convergentes. Montrer que la série $\sum v_n$ est convergente.

**Énoncé 22 [♦◇◇]** *série alternée*
Pour tout $n \in \mathbb N$, on pose $U_n = \displaystyle\sum_{k=n+1}^{+\infty} \frac{(-1)^{k+1}}{\sqrt k}$.
- a. Montrer que la suite $(U_n)_n$ est bien définie et tend vers $0$.
- b. Montrer que la série de terme général $V_n = \dfrac{(-1)^n}{n} U_n$ est convergente.
- c. Soit $W_n = \dfrac{(-1)^n}{n} \displaystyle\sum_{k=1}^n \frac{(-1)^{k+1}}{\sqrt k}$. Quelle est la nature de la série $\sum W_n$ ?

**Énoncé 23 [♦◇◇]** *nature*
Étudier la nature de $\sum \ln\left(1 + \dfrac{(-1)^n}{n^a}\right)$.

**Énoncé 24 [♦◇◇]** *nature*
Étudier la nature de $\sum \dfrac{(-1)^n}{\sqrt{n^{\frac13} + (-1)^n}}$.

**Énoncé 25 [♦◇◇]** *nature*
Nature de la série $\sum u_n$ où $u_n = \displaystyle\sum_{k=n}^{+\infty} \frac{(-1)^k}{k^2}$.

**Énoncé 26 [♦◇◇]** *nature*
Nature de la série $\sum u_n$ où $u_n = \dfrac{(-1)^n}{\sqrt{n + (-1)^n}}$.

**Énoncé 27 [♦◇◇]** *nature* (p. 11)
Nature de la série $\sum u_n$ où $u_n = \sqrt[n]{a} - \dfrac{\sqrt[n]{b} + \sqrt[n]{c}}{2}$, $(a,b,c) \in (]0, +\infty[)^3$.

**Énoncé 28 [♦◇◇]** *nature*
Soit $f \in \mathscr C^1\left(\mathbb R_+, \mathbb R_+^\star\right)$ telle que $f(0) = 1$ et $f' < 0$. On définit la suite $(a_n)$ par $a_0 = 1$ et, pour tout $n \in \mathbb N$, $a_{n+1} = a_n f(a_n)$.
- a. Montrer que $(a_n)$ est une suite décroissante de limite nulle.
- b. Montrer que $\sum a_n^2$ converge et que $\sum a_n$ diverge.

**Énoncé 29 [♦◇◇]** *nature*
Soit $(u_n)$ une suite positive. On pose $v_n = \dfrac{u_n}{1 + u_n}$.
Montrer que $\sum u_n$ et $\sum v_n$ sont de même nature.

**Énoncé 30 [♦◇◇]** *nature*
Étudier la nature de la série de terme général $u_n = \dfrac1n\left(\left(\dfrac{\ln(n+1)}{\ln(n)}\right)^n - 1\right)$.

**Énoncé 31 [♦♦◇]** *nature*
Nature de la série de terme général $v_n = \operatorname{Arcsin}\left(\dfrac{n^2}{n^2+1}\right) - \operatorname{Arcsin}\left(\dfrac{n^2}{n^2+2}\right)$.

**Énoncé 32 [♦♦◇]** *natures*
Nature des séries
$$\sum_{n=1}^{+\infty} \frac{(-1)^{n-1}(2n-1)!}{4^n (n!)^2}, \quad \sum_{n=1}^{+\infty} \frac{(-1)^{n-1}(2n)!}{4^n (n!)^2} \quad\text{et}\quad \sum_{n=1}^{+\infty} \frac{(-1)^{n-1}(2n+1)!}{4^n (n!)^2}.$$

**Énoncé 33 [♦♦◇]** *nature*
Soit $(a_n)$ une suite réelle positive. Soit $(u_n)$ une suite définie par
$$\begin{cases} u_0 > 0 \\ \forall n \in \mathbb N \quad : \quad u_{n+1} = u_n + \dfrac{a_n}{u_n}. \end{cases}$$
Monter que la suite $(u_n)$ converge si et seulement si la série $\sum a_n$ converge.

**Énoncé 34 [♦♦◇]** *espace $\ell^2$*
Soient $(u_n)$ et $(v_n)$ deux suites complexes. On suppose que les séries $\sum u_n^2$ et $\sum v_n^2$ convergent absolument. Montrer que $\sum \overline{u_n} v_n$ converge.

**Énoncé 35 [♦♦◇]** *un équivalent*
Soient $x > 0$ et, pour $n \in \mathbb N^\star$,
$$u_n = \frac{n!}{x^n} \prod_{k=1}^n \ln\left(1 + \frac xk\right).$$
- a. Nature de la série de terme général $\ln(u_{n+1}) - \ln(u_n)$ ?
  En déduire que la suite $(u_n)$ est convergente et préciser sa limite.
- b. Trouver $\alpha \in \mathbb R$ tel que la série de terme général $\ln(u_{n+1}) - \ln(u_n) - \alpha \ln\left(1 + \dfrac1n\right)$ converge.
- c. En déduire qu'il existe $A > 0$ tel que
  $$u_n \sim A n^\alpha.$$

**Énoncé 36 [♦♦◇]** *règle de Raabe-Duhamel*
Soient $(a_n)_n$ une suite strictement positive et $\alpha \in \mathbb R$ tels que
$$\frac{a_{n+1}}{a_n} = 1 - \frac\alpha n + o\left(\frac1n\right).$$
- a. On suppose $\alpha > 1$ et on se donne $\beta \in ]1, \alpha[$. On note $v_n = \dfrac{1}{n^\beta}$. Montrer que $\dfrac{a_{n+1}}{a_n} \leqslant \dfrac{v_{n+1}}{v_n}$ à partir d'un certain rang.
  En déduire que $a_n = O(v_n)$ et déterminer la nature de la série $\sum a_n$.
- b. On suppose que $\alpha < 1$. Montrer que la série $\sum a_n$ est divergente.

**Énoncé 37 [♦♦♦]** *série alternée et fonction convexe* (p. 12)
Soit $f : \mathbb R_+ \to \mathbb R$ une fonction convexe, décroissante et de limite nulle en $+\infty$. Pour $n \in \mathbb N$, on définit
$$R_n = \sum_{k=n}^{+\infty} (-1)^k f(k) \quad\text{et}\quad v_n = (-1)^n R_n.$$
- a. Justifier que $R_n$ est bien défini et tend vers $0$.
- b. Démontrer que $(v_n)_n$ est décroissante.
- c. Conclure que la série $\sum R_n$ est convergente.

**Énoncé 38 [♦♦♦♦]** *évident ?*
Soit $(a_n)_n \in (]0, +\infty[)^{\mathbb N}$. Montrer que $\sum a_n$ et $\sum a_n^{1 - \frac1n}$ sont de même nature.

### Révisions de première année : utilisation des familles sommables

**Énoncé 39 [♦♦◇]** *sommabilités classiques*
- a. Pour quels réels $\alpha$ a-t-on
  $$\sum_{(m,n) \in \mathbb N^\star \times \mathbb N^\star} \frac{1}{(m+n)^\alpha} < +\infty \quad ?$$
- b. Pour quels réels $\beta$ a-t-on
  $$\sum_{(m,n) \in \mathbb N^\star \times \mathbb N^\star} \frac{1}{(m^2+n^2)^\beta} < +\infty \quad ?$$

**Énoncé 40 [♦◇◇]** *une somme double*
Soit $x \in \mathbb R$. Calculer
$$\sum_{n=0}^{+\infty} \sum_{k=n+1}^{+\infty} \frac{x^k}{k!}.$$

**Énoncé 41 [♦◇◇]** *somme des diviseurs*
Soit $z \in \mathbb C$ tel que $|z| < 1$. On note $d(n)$ lenombre de diviseurs d'un entier naturel non nul $n$. Démontrer que
$$\sum_{n=1}^{+\infty} \frac{z^n}{1 - z^n} = \sum_{n=1}^{+\infty} d(n) z^n.$$

**Énoncé 42 [♦◇◇]** *deux séries*
Soit $z \in \mathbb C$ tel que $|z| < 1$. Démontrer que
$$\sum_{n=1}^{+\infty} \frac{z^n}{1 - z^{2n}} = \sum_{n=0}^{+\infty} \frac{z^{2n+1}}{1 - z^{2n+1}}.$$

### Révisions de première année : comparaison série-intégrale et transformation d'Abel

**Énoncé 43 [♦◇◇]** *étude d'une série*
On pose, pour $n \geqslant 2$, $S_n = \displaystyle\sum_{k=1}^n k \ln(k)$ et $u_n = \dfrac{1}{S_n}$.
Trouver un équivalent de $S_n$ et en déduire la nature de la série de terme général $u_n$.

**Énoncé 44 [♦◇◇]** *un équivalent*
Montrer que
$$\sum_{k=2}^n \frac{1}{k \ln k} \sim \ln(\ln n).$$

**Énoncé 45 [♦◇◇]** *un équivalent*
Déterminer un équivalent simple quand $n \to +\infty$ de
$$S_n = \sum_{k=1}^n \frac{\ln k}{k}.$$

**Énoncé 46 [♦♦◇]** *un équivalent* (p. 13)
Soient $\alpha > 1$ et $\beta \in \mathbb R$. Déterminer une condition nécessaire et suffisante sur $\alpha$ et $\beta$ pour que
$$\text{la série } \sum \left(\sum_{k=n+1}^{+\infty} \frac{1}{k^\alpha}\right)^\beta \text{ converge.}$$

**Énoncé 47 [♦♦◇]** *Riemann dans tous les sens*
Soient $0 < \beta < 1 < \alpha$. Pour $n \in \mathbb N^\star$, on pose $u_n = \left(\displaystyle\sum_{k=1}^n \frac{1}{k^\beta}\right)\left(\displaystyle\sum_{k=n}^{+\infty} \frac{1}{k^\alpha}\right)$. Nature de $\sum u_n$ ?

**Énoncé 48 [♦♦◇]** *Abel*
On suppose que $\sum u_n$ converge. Montrer que pour tout $\alpha > 0$, $\sum \dfrac{u_n}{n^\alpha}$ converge.

**Énoncé 49 [♦♦♦]** *nature*
Soit $(u_n)$ une suite strictement positive. On suppose que $\sum u_n$ diverge et on pose $S_n = \displaystyle\sum_{k=0}^n u_k$.
Montrer que $\sum \dfrac{u_n}{S_n^\alpha}$ converge si et seulement si $\alpha > 1$. *Indication : $\displaystyle\int_{S_{n-1}}^{S_n} \frac{\mathrm dt}{t^\alpha}$.*

### Sommation des relations de comparaison

**Énoncé 50 [♦♦◇]** *équivalent d'une suite*
Soit $(u_n)_{n \in \mathbb N^\star}$. On suppose que
$$\forall n \in \mathbb N^\star, \quad u_{n+1} = u_n + \frac1n e^{-u_n}.$$
- a. Montrer que la suite $u$ croît vers $+\infty$.
- b. Montrer que $e^{u_{n+1}} - e^{u_n} \sim \dfrac1n$. Conclure que
  $$u_n = \ln(\ln n) + o(1).$$

**Énoncé 51 [♦♦◇]** *équivalent d'une suite implicite*
Soit $(u_n)_{n \in \mathbb N}$ une suite réelle telle que
$$\forall n \in \mathbb N, \quad u_{n+1} = u_n + e^{-u_n}.$$
- a. Montrer que la suite $u$ croît vers $+\infty$.
- b. On pose $v_n = e^{u_{n+1}} - e^{u_n}$. Déterminer $\lim v_n$ et en déduire que $u_n \sim \ln n$.
- c. Déterminer le développement asymptotique à deux termes de $u_n$. *Indication : établir que $v_n \sim \frac{1}{2n}$.*

**Énoncé 52 [♦♦♦]** *une limite*
Soient $(a_n)$ une suite réelle à termes strictement positifs. On suppose que la série $\sum a_n$ diverge et on note $S_n = \displaystyle\sum_{k=0}^n a_k$.
On suppose qu'il existe $\lambda \in \mathbb R_+^\star$ tel que $\dfrac{S_n}{n a_n} \underset{n \to +\infty}{\longrightarrow} \lambda$. Déterminer la limite de $\dfrac{1}{n^2 a_n} \displaystyle\sum_{k=0}^n k a_k$.

**Énoncé 53 [♦♦♦]** *développement asymptotique*
Développement asymptotique à deux termes de
$$u_n = \sum_{k=n}^{+\infty} \frac{\ln(k+1) - \ln(k)}{k}.$$

**Énoncé 54 [♦♦♦]** *Stirling*
On pose
$$u_n = \left(\frac en\right)^n \frac{n!}{\sqrt n}.$$
- a. Montrer que
  $$\ln(u_n) - \ln(u_{n+1}) = \frac{1}{12} \cdot \frac{1}{n^2} - \frac{1}{12} \cdot \frac{1}{n^3} + O\left(\frac{1}{n^4}\right) \quad\text{et}\quad \frac1n - \frac{1}{n+1} = \frac{1}{n^2} - \frac{1}{n^3} + O\left(\frac{1}{n^4}\right).$$
- b. En déduire que
  $$n! = \sqrt{2\pi n}\, n^n e^{-n} \left(1 + \frac{1}{12n} + \frac{1}{288n^2} + O\left(\frac{1}{n^3}\right)\right).$$

---

## Remarques de recopie

- p. 8, Corollaire 14 : « dans le cas s'une suite réelle » (lire « d'une »).
- p. 11, Énoncé 33 : « Monter » (lire « Montrer »).
- p. 12, Énoncé 41 : « lenombre » (lire « le nombre »).
