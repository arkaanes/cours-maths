# m16 — Séries de fonctions

- Matière : mathématiques, MP*, lycée Albert Schweitzer. Professeur : M. Bruiltet.
- Poly : « Suites et séries de fonctions 2/4 — Séries de fonctions », `16_seriesfcts.pdf` (Drive, dossier Cours, id `1Av5PvZvwa-oBdtJOnjjzJmFDYwBYWSoD`), 10 pages.
- Recopie fidèle du poly (texte, numérotation, ordre). Les références « (p. N) » renvoient aux pages du poly.
- Programme de colle : à compléter (dossier Colles du Drive).

Plan du poly : 1 Différents types de convergence — 2 Étudier la convergence uniforme d'une série de fonctions — 3 Continuité et limites terme à terme — 4 Intégration terme à terme sur un segment — 5 Dérivation terme à terme — 6 Utilisation d'une comparaison série-intégrale — 7 Exemple : fonction zêta de Riemann — 8 Exercices.

- On considère $\mathbb K = \mathbb R$ ou $\mathbb K = \mathbb C$. Dans tout ce qui suit, $(E, \| \ \|_E)$ et $(F, \| \ \|_F)$ sont des $\mathbb K$-espaces vectoriels normés de dimension finie.
- Soit $A$ une partie non vide de $E$. Pour $n \in \mathbb N$, soit $f_n : A \to F$. On veut étudier la *série de fonctions* $\sum f_n$.
  La théorie est exposée pour des fonctions définies sur une partie $A$ de $E$. Cependant, lorsqu'il s'agira de dérivées ou d'intégrales, la situation sera restreinte aux fonctions définies sur un intervalle de $\mathbb R$ d'intérieur non vide.
- Le cas le plus fréquent est celui des fonctions numériques de variable réelle. Autrement dit, le cas $A \subset \mathbb R$ et $F = \mathbb R$. Dans un premier temps, on pourra se limiter à cette situation.
- On rappelle ce qu'est la norme infinie pour une fonction $f$ <u>bornée</u> de $A$ dans $F$ :
  $$\boxed{\|f\|_\infty^A := \sup_{x \in A} \|f(x)\|_F}, \qquad \boxed{\|f\|_\infty^A := \sup_{x \in A} |f(x)|} \text{ dans le cas } F = \mathbb K.$$

---

## 1 Différents types de convergence (p. 1)

**Définition 1 (convergence simple, uniforme et normale)**
Pour chaque $n \in \mathbb N$, soit $u_n : A \to F$.
1. *convergence simple*
   On dit que la *série de fonctions $\sum u_n$ converge simplement* sur $A$ si la suite de fonctions $\left(\sum_{k=0}^n u_k\right)_{n \in \mathbb N}$ converge simplement sur $A$.
   En cas de convergence, la limite simple de la suite de fonctions $\left(\sum_{k=0}^n u_k\right)_{n \in \mathbb N}$ est notée $\sum_{n=0}^{+\infty} u_n$ (C'est la *somme* de la série de fonctions).
2. *convergence uniforme*
   On dit que la *série de fonctions $\sum u_n$ converge uniformément* sur $A$ si la suite de fonctions $\left(\sum_{k=0}^n u_k\right)_{n \in \mathbb N}$ converge uniformément sur $A$.
3. *convergence normale*
   On dit que la *série de fonctions $\sum u_n$ converge normalement* sur $A$ si les fonctions $u_n$ sont bornées et si la série numérique $\sum \|u_n\|_\infty^A$ est convergente.
4. *convergence uniforme ou normale sur tout segment*
   On suppose que $A$ est un intervalle de $\mathbb R$.
   On dit que la *série de fonctions $\sum u_n$ converge uniformément (resp. normalement) sur tout segment de $A$* si la série de fonctions $\sum u_n|_S$ converge uniformément (resp. normalement) sur tout segment $S$ de $A$.

**Remarques**
- i. *La convergence uniforme (resp. normale) sur $A$ entraîne la convergence uniforme (resp. normale) sur toute partie $B \subset A$.*
- ii. *Comme $E$ et $F$ sont de dimension finie, il n'est pas utile de préciser les normes utilisées.*
- iii. *Comme $F$ est de dimension finie, la convergence simple (resp. uniforme, resp. normale) se caractérise par la convergence simple (resp. uniforme, resp. normale) des séries de fonctions coordonnées dans une base.*

**Théorème 1 (caractérisation de la convergence uniforme par les restes)** (p. 2)
Soit $\sum u_n$ une série de fonctions de $A$ dans $F$. Il y a équivalence entre
- i) la série de fonctions $\sum u_n$ converge uniformément sur $A$ ;
- ii) la série de fonctions $\sum u_n$ converge simplement sur $A$ et la suite de fonctions $\left(\sum_{k=n+1}^{+\infty} u_k\right)_{n \in \mathbb N}$ converge uniformément vers $0$ sur $A$.

**Exemple 1 (terme général d'une série uniformément convergente)**
Si la série de fonctions $\sum u_n$ converge uniformément sur $A$, alors la suite de fonctions $(u_n)_{n \in \mathbb N}$ converge uniformément vers $0$ sur $A$.

**Proposition 2 (la convergence normale entraîne la convergence uniforme)**
On suppose que la série de fonctions $\sum u_n$ converge normalement sur $A$.
1. Pour tout $x \in A$, la série $\sum u_n(x)$ converge absolument.
2. La série de fonctions $\sum u_n$ converge uniformément.

**Remarque 1 (liens entre les différents modes de convergence)**
*(Schéma du poly :)* convergence normale $\Longrightarrow$ convergence uniforme $\Longrightarrow$ convergence simple ; convergence normale $\Longrightarrow$ convergence absolue $\Longrightarrow$ convergence simple.
Les réciproques sont généralement fausses.
Sous réserve de convergence simple, la fonction somme $S : x \mapsto \displaystyle\sum_{n=0}^{+\infty} u_n(x)$ est unique.

---

## 2 Étudier la convergence uniforme d'une série de fonctions (p. 2)

**Méthode 3 (établir une convergence uniforme)**
Soit $\sum u_n$ une série de fonctions dont on veut établir la convergence uniforme sur $A$.
1. On montre la convergence simple.
2. On essaie de démontrer la convergence normale.
3. À défaut, on essaie de montrer que la suite des restes $\left(\sum_{k=n+1}^{+\infty} u_k\right)_n$ converge uniformément vers $0$.
   *Il est parfois très judicieux de s'aider du <u>théorème des séries alternées</u> pour contrôler les restes.*

**Méthode 4 (établir une convergence normale)** (p. 3)
Soit $\sum u_n$ une série de fonctions dont on veut établir la convergence normale sur $A$.
Il suffit de trouver des réels $\alpha_n$ <u>indépendants de $x$</u> tels que
$$\left(\forall x \in A, \quad \|u_n(x)\|_F \leqslant \alpha_n\right) \quad\text{et}\quad \sum \alpha_n \text{ converge.}$$
On en déduit que
$$\boxed{\|u_n\|_\infty^A \leqslant \alpha_n} \quad \text{puis, par comparaison de séries à termes positifs, que} \quad \sum \|u_n\|_\infty^A \text{ converge.}$$

**Exemple 2 (une série de fonctions)**
Pour $n \in \mathbb N^\star$ et $x \in \mathbb R$, on pose $u_n(x) = nx^2e^{-x\sqrt n}$.
- a. Démontrer que la série de fonctions $\sum u_n$ converge simplement sur $\mathbb R_+$.
- b. Démontrer qu'il y a convergence normale sur tout intervalle $[a, +\infty[$, $a > 0$.
- c. Démontrer qu'il n'y a ni convergence normale ni convergence uniforme sur $\mathbb R_+$.

**Exemple 3 (la_belle transformation)**
Soit $(a_n)_{n \in \mathbb N^\star}$ une suite réelle décroissante et de limite nulle. En cas de convergence, on pose
$$S(x) = \sum_{n=1}^{+\infty} a_n\sin(nx) \quad (\star).$$
On définit $A_0(x) = 0$ et, pour $n \in \mathbb N^\star$, $A_n(x) = \displaystyle\sum_{k=1}^n \sin(kx)$.
- a. Démontrer que
  $$\forall n \in \mathbb N \quad \forall x \in \mathbb R, \quad \sum_{k=1}^n a_k\sin(kx) = a_n A_n(x) + \sum_{k=1}^{n-1} (a_k - a_{k+1})A_k(x).$$
- b. Soit $\delta \in ]0,\pi]$. Montrer qu'il existe $C \in \mathbb R_+$ tel que
  $$\forall n \in \mathbb N \quad \forall x \in [\delta, 2\pi - \delta], \quad |A_n(x)| \leqslant C.$$
- c. Montrer que la série de fonctions $(\star)$ définissant $S$ converge uniformément sur $[\delta, 2\pi - \delta]$.

---

## 3 Continuité et limites terme à terme (p. 3)

### 3.1 Continuité

**Théorème 5 (continuité terme à terme)**
Soit $\sum u_n$ une série de fonctions définies sur $A$. On suppose que
$$\text{la série de fonctions } \sum u_n \text{ converge \underline{uniformément} sur } A.$$
1. Si les fonctions $u_n$ sont continues en $a \in A$ alors la fonction somme $\displaystyle\sum_{n=0}^{+\infty} u_n$ est continue en $a$.
2. Si les fonctions $u_n$ sont continues sur $A$ alors la fonction somme $\displaystyle\sum_{n=0}^{+\infty} u_n$ est continue sur $A$.

*Démonstration.* (p. 4) Les sommes partielles $\sum_{k=0}^n u_k$ sont des fonctions continues. La suite de fonctions $\left(\sum_{k=0}^n u_k\right)_n$ converge uniformément vers la fonction somme $\sum_{k=0}^{+\infty} u_k$. D'où le résultat grâce aux suites de fonctions. ⊠

**Corollaire 6 (une hypothèse locale suffit)**
Soit $\sum u_n$ une série de fonctions définies sur $A$. On suppose que
$$\text{la série de fonctions } \sum u_n \text{ converge \underline{uniformément} au voisinage de chaque point de } A.$$
1. Si les fonctions $u_n$ sont continues en $a \in A$ alors la fonction somme $\displaystyle\sum_{n=0}^{+\infty} u_n$ est continue en $a$.
2. Si les fonctions $u_n$ sont continues sur $A$ alors la fonction somme $\displaystyle\sum_{n=0}^{+\infty} u_n$ est continue sur $A$.

*Démonstration.* Les sommes partielles sont continues et converge uniformément au voisinage de tout point de $A$. D'où le résultat grâce aux suites de fonctions. ⊠

### 3.2 Théorème de la double limite

**Théorème 7 (théorème de la double limite : limite terme à terme)**
Soit $\sum u_n$ une série de fonctions définies sur $A$. Soit $a \in \overline A$. On suppose que
- i) $\forall n \in \mathbb N, \quad \displaystyle\lim_{x \to a} u_n(x) = \ell_n \in F$ ;
- ii) la série de fonctions $\sum u_n$ converge <u>uniformément</u> sur $A$.

Alors la série $\sum \ell_n$ est convergente et
$$\lim_{x \to a} \sum_{n=0}^{+\infty} u_n(x) = \sum_{n=0}^{+\infty} \ell_n.$$

*Démonstration.* Les sommes partielles $x \mapsto \sum_{k=0}^n u_k(x)$ admettent $\sum_{k=0}^n \ell_k$ comme limite quand $x \to a$. La suite de fonctions $\left(\sum_{k=0}^n u_k\right)_n$ converge uniformément vers la fonction somme $\sum_{k=0}^{+\infty} u_k$. D'où le résultat grâce au théorème de la double limite pour les suites de fonctions. ⊠

**Remarques**
- i. *Le théorème <u>n'est pas valable</u> sous l'hypothèse de convergence uniforme sur tout segment.*
- ii. *Comme pour les suites de fonctions, le théorème s'adapte au cas d'une variable réelle tendant vers $\pm\infty$.*

**Exemple 4 (étude d'une série de fonctions)**
On considère
$$S(x) = \sum_{n=1}^{+\infty} \frac{(-1)^n}{1 + nx}.$$
- a. Montrer que $S$ est définie sur $\mathbb R_+^\star$.
- b. Soit $a > 0$. Montrer que la série de fonctions ne converge pas normalement sur $[a, +\infty[$ mais converge uniformément sur $[a, +\infty[$.
- c. Montrer que $S$ est continue sur $\mathbb R_+^\star$. Déterminer la limite de $S$ en $+\infty$.
- d. La convergence est-elle uniforme sur $\mathbb R_+^\star$ ?

---

## 4 Intégration terme à terme sur un segment (p. 5)

**Théorème 8 (primitivation terme à terme)**
Soit $\sum u_n$ une série de fonctions définies sur l'intervalle $I$ de $\mathbb R$. Soit $a \in I$. On suppose que
- i) $\forall n \in \mathbb N, \quad u_n$ est continue ;
- ii) la série de fonctions $\sum u_n$ <u>converge uniformément sur tout segment</u> de $I$.

On définit les fonctions $U_n$, $n \in \mathbb N$ par
$$\forall x \in I, \quad U_n(x) = \int_a^x u_n(t)\,\mathrm dt.$$
Alors la série de fonctions $\sum U_n$ <u>converge uniformément sur tout segment</u> de $I$ et
$$\forall x \in I, \quad \int_a^x \sum_{n=0}^{+\infty} u_n(t)\,\mathrm dt = \sum_{n=0}^{+\infty} \int_a^x u_n(t)\,\mathrm dt.$$

*Démonstration.* Les sommes partielles $\sum_{k=0}^n u_k$ sont continues et $\int_a^x \sum_{k=0}^n u_k(t)\,\mathrm dt = \sum_{k=0}^n U_k(x)$… suites de fonctions… ⊠

**Corollaire 9 (intégration terme à terme)**
Soit $\sum u_n$ une série de fonctions continues sur le segment $[a,b]$ de $\mathbb R$. On suppose que
$$\text{la série de fonctions } \sum u_n \text{ \underline{converge uniformément} sur le \underline{segment} } [a,b].$$
Alors
$$\int_a^b \sum_{n=0}^{+\infty} u_n(t)\,\mathrm dt = \sum_{n=0}^{+\infty} \int_a^b u_n(t)\,\mathrm dt.$$

*Démonstration.* Il suffit de prendre $x = b$ dans le théorème précédent. ⊠

**Exemple 5 (une intégrale)**
On définit, pour $x \in [0,1]$, $f(x) = \displaystyle\sum_{n=2}^{+\infty} \frac{2x}{n^2 - x^2}$. Montrer que $f$ est continue sur $[0,1]$ et calculer $\displaystyle\int_0^1 f(t)\,\mathrm dt$.

---

## 5 Dérivation terme à terme (p. 5)

**Théorème 10 (dérivation terme à terme)**
Soit $\sum u_n$ une série de fonctions définies sur l'intervalle $I$ de $\mathbb R$. On suppose que
- i) les fonctions $u_n$ sont de classe $\mathscr C^1$ sur $I$ ;
- ii) la série de fonctions $\sum u_n$ converge simplement sur $I$ ;
- iii) la série de fonctions $\sum u'_n$ <u>converge uniformément sur tout segment</u> de $I$.

Alors
- a) la série de fonctions $\sum u_n$ converge <u>uniformément sur tout segment</u> de $I$ ;
- b) la fonction somme $\displaystyle\sum_{n=0}^{+\infty} u_n$ est de classe $\mathscr C^1$ sur $I$ ;
- c) $\left(\displaystyle\sum_{n=0}^{+\infty} u_n\right)' = \displaystyle\sum_{n=0}^{+\infty} u'_n$.

*Démonstration.* (p. 6) On applique aux sommes partielles le théorème analogue sur les suites de fonctions. ⊠

**Corollaire 11 (classe $\mathscr C^k$ terme à terme)**
Soit $\sum u_n$ une série de fonctions définies sur l'intervalle $I$ de $\mathbb R$. On suppose que
- i) les fonctions $u_n$ sont de classe $\mathscr C^k$ sur $I$ ;
- ii) pour $0 \leqslant j \leqslant k - 1$, les séries de fonctions $\sum u_n^{(j)}$ convergent simplement sur $I$ ;
- iii) la série de fonctions $\sum u_n^{(k)}$ <u>converge uniformément sur tout segment</u> de $I$.

Alors
- a) si $0 \leqslant j \leqslant k$, la série de fonctions $\sum u_n^{(j)}$ converge <u>uniformément sur tout segment</u> de $I$ ;
- b) la fonction somme $\displaystyle\sum_{n=0}^{+\infty} u_n$ est de classe $\mathscr C^k$ sur $I$ ;
- c) si $0 \leqslant j \leqslant k$, $\left(\displaystyle\sum_{n=0}^{+\infty} u_n\right)^{(j)} = \displaystyle\sum_{n=0}^{+\infty} u_n^{(j)}$.

*Démonstration.* On applique aux sommes partielles le théorème analogue sur les suites de fonctions. ⊠

**Exemple 6 (utilisation d'une équation différentielle)**
Sous réserve d'existence, on pose
$$f(x) = \sum_{n=0}^{+\infty} (-1)^n\frac{e^{-nx}}{n+1}.$$
- a. Domaine de définition de $f$ ? Montrer que $f$ est continue sur $\mathbb R_+$.
- b. Montrer que $f$ est de classe $\mathscr C^1$ sur $\mathbb R_+^\star$ et trouver une équation différentielle dont $f$ est solution sur $]0, +\infty[$.
- c. En déduire que $f$ est de classe $\mathscr C^1$ sur $\mathbb R_+$ et calculer $f(x)$ pour tout $x \in \mathbb R_+$.

---

## 6 Utilisation d'une comparaison série-intégrale (p. 6)

**Exemple 7 (étude d'une série de fonctions)**
On considère
$$S(x) = \sum_{n=1}^{+\infty} \frac{x}{n^2 + x^2}.$$
- a. Démontrer que $S$ est définie, impaire et continue sur $\mathbb R$.
- b. La série de fonctions converge-t-elle normalement sur un intervalle $[a, +\infty[$, $a > 0$ ?
- c. Déterminer la limite de $S$ en $+\infty$.
  *Indication : on pourra utiliser une comparaison série-intégrale en encadrant $\dfrac{x}{n^2 + x^2}$.*

---

## 7 Exemple : fonction zetâ de Riemann (p. 7)

**Exemple 8 (fonction $\zeta$)**
Sous réserve de convergence, soit
$$\zeta(x) = \sum_{n=1}^{+\infty} \frac{1}{n^x}.$$
- a. Montrer que $\zeta$ est définie, de classe $\mathscr C^\infty$ sur $]1, +\infty[$.
- b. Variations de $\zeta$ ? Limite en $+\infty$ ? Convexité ?
- c. Montrer que
  $$\zeta(x) \underset{x \to 1}{\sim} \frac{1}{x-1}.$$
- d. On pose, sous réserve de convergence,
  $$\theta(x) = \sum_{n=1}^{+\infty} \frac{(-1)^{n-1}}{n^x}.$$
  Montrer que $\theta$ est définie et continue sur $\mathbb R_+^\star$.
- e. Montrer que
  $$\forall x > 1, \quad \theta(x) = \left(1 - 2^{1-x}\right)\zeta(x).$$
  Retrouver l'équivalent de $\zeta$ en $1$.

---

## 8 Exercices (p. 7–10)

**Énoncé 1 [♦◇◇]** *coefficients de Fourier*
Soit $\sum a_n$ une série absolument convergente. On pose
$$f(x) = \sum_{n=0}^{+\infty} a_n\cos(nx).$$
- a. Montrer que $f$ est définie et continue sur $\mathbb R$.
- b. Si $p \in \mathbb N$, calculer
  $$\frac1\pi\int_0^{2\pi} f(t)\cos(pt)\,\mathrm dt.$$

**Énoncé 2 [♦◇◇]** *suite et série de fonctions*
Pour $n \in \mathbb N$ et $x \in [0,\pi]$, on définit
$$f_n(x) = \cos^n(x)\sin(x)$$
et en cas de convergence,
$$S(x) = \sum_{n=0}^{+\infty} f_n(x).$$
- a. Étudier la convergence simple, puis la convergence uniforme de la suite $(f_n)$ sur $[0,\pi]$.
- b. Étudier la convergence simple, uniforme et normale de la série $\sum f_n$.
- c. Calculer la somme $S(x) = \displaystyle\sum_{n=0}^{+\infty} \cos^n(x)\sin(x)$ quand elle existe.
- d. La fonction $S$ est-elle continue sur $[0,\pi]$ ?

**Énoncé 3 [♦◇◇]** *étude d'une série de fonctions*
Si $x \in \mathbb R_+$, en cas de convergence, on pose
$$f(x) = \sum_{n=0}^{+\infty} \frac{x}{(1 + n^2x)^2}.$$
- a. Démontrer que $f$ est définie et continue sur $\mathbb R_+$. Déterminer la limite de $f$ en $+\infty$.
- b. Démontrer que $f$ est de classe $\mathscr C^1$ sur $\mathbb R_+^\star$.
- c. Démontrer que $f$ n'est pas dérivable en $0$.

**Énoncé 4 [♦◇◇]** *étude d'une série de fonctions* (p. 8)
Soit
$$S : x \in \mathbb R_+^\star \mapsto \sum_{n=0}^{+\infty} \frac{(-1)^n}{n!(x+n)}.$$
- a. Montrer que $S$ est définie et $\mathscr C^1$ sur $\mathbb R_+^\star$.
- b. Étudier les variations de $S$ et ses limites en $0$ et $+\infty$.
- c. Montrer que : $\forall x \in \mathbb R_+^\star,\ xS(x) - S(x+1) = \dfrac1e$.
- d. Trouver un équivalent de $S(x)$ en $0$ et en $+\infty$.

**Énoncé 5 [♦♦◇]** *séries de fonctions égales*
Si $a \in \mathbb R_+$, on note $D_a = \{z \in \mathbb C \mid |z| < a\}$. Si $z \in D_1$, on définit
$$S(z) = \sum_{n=1}^{+\infty} \frac{z^{2n-1}}{1 - z^{2n-1}} \quad\text{et}\quad T(z) = \sum_{n=1}^{+\infty} \frac{z^n}{1 - z^{2n}}.$$
- a. Soit $a \in ]0,1[$. Montrer que les séries de fonctions définissant $S$ et $T$ convergent normalement sur $D_a$.
- b. Montrer que $S$ et $T$ sont bien définies et continues sur $D_1$.
- c. Montrer que $S$ et $T$ sont égales sur $D_1$.

**Énoncé 6 [♦♦◇]** *une série de fonctions*
On s'intéresse à
$$S(x) = \sum_{n=1}^{+\infty} \frac{x}{n(n+x)}.$$
- a. Étudier la convergence simple et la convergence normale sur $\mathbb R_+$. Préciser le sens de variation de $S$.
- b. Trouver une relation entre $S(x)$ et $S(x+1)$. En déduire la valeur de $S(n)$ pour $n \in \mathbb N$.
- c. Déterminer un équivalent de $S(x)$ quand $x \to +\infty$.

**Énoncé 7 [♦♦◇]** *étude d'une série de fonction*
On considère $u_n : x \mapsto \dfrac{xe^{-nx}}{\ln n}$ pour $n \geqslant 2$. Lorsque c'est possible, on pose
$$S(x) = \sum_{n=2}^{+\infty} u_n(x).$$
- a. Domaine de définition de $S$ ? Étudier la convergence normale et uniforme de la série de fonctions sur $[0, \infty[$.
- b. Montrer que $S$ est de classe $\mathscr C^1$ sur $]0, +\infty[$.
- c. Montrer que pour tous $x > 0$ et $N \in \mathbb N$, $N \geqslant 2$, on a
  $$\frac{S(x)}{x} \geqslant e^{-Nx}\sum_{k=2}^N \frac{1}{\ln n}.$$
  En déduire que $S$ n'est pas dérivable en $0$ mais qu'elle y présente une tangente verticale.
- d. Déterminer un équivalent simple de $S(x)$ en $+\infty$.

**Énoncé 8 [♦♦◇]** *une série de fonctions*
Pour $x \in \mathbb R_+$, on pose
$$f(x) = \sum_{n=1}^{+\infty} (-1)^n\ln\left(1 + \frac{x}{n(1+x)}\right).$$
- a. Démontrer que cette série de fonctions converge uniformément sur $\mathbb R_+$. Y a-t-il convergence normale sur $\mathbb R_+$ ?
- b. Démontrer que $f$ est de classe $\mathscr C^1$. Monotonie de $f$ sur $\mathbb R_+$ ?
- c. Limite de $f$ en $+\infty$ ?

**Énoncé 9 [♦♦◇]** *série de fonctions et équation différentielle*
Pour $x \in \mathbb R$, on note, sous réserve d'existence,
$$f(x) = \sum_{n=2}^{+\infty} \frac{e^{-nx}}{1 + (-1)^n n}.$$
- a. Déterminer le domaine de définition de $f$.
- b. Montrer que $f$ est solution sur $]0, +\infty[$ d'une équation différentielle que l'on déterminera.

**Énoncé 10 [♦♦◇]** *une série de fonctions* (p. 9)
En cas de convergence, on pose
$$f(x) = \sum_{n=1}^{+\infty} \ln\left(1 + \frac{1}{n^2x^2}\right).$$
- a. Montrer que $f$ est définie et $\mathscr C^1$ sur $\mathbb R^\star$.
- b. On admet que
  $$\sum_{n=1}^{+\infty} \frac{1}{n^2} = \frac{\pi^2}{6}.$$
  Déterminer un équivalent simple de $f(x)$ quand $x$ tend vers $+\infty$.

**Énoncé 11 [♦♦◇]** *étude d'une série de fonctions*
Pour $x \in \mathbb R$, on pose, sous réserve d'existence,
$$f(x) = \sum_{n=2}^{+\infty} -\ln\left(1 - \frac1n\right)e^{-nx}.$$
- a. Déterminer le domaine de définition de $f$.
- b. Montrer que $f$ est de classe $\mathscr C^1$.
- c. Déterminer la limite et un équivalent de $f$ au voisinage de $+\infty$.
- d. Déterminer la limite de $f$ en $0$ et donner un équivalent de $f$ au voisinage de $0$.

**Énoncé 12 [♦♦◇]** *détermination d'une série de fonctions*
Soit $z \in \mathbb C$. En cas de convergence, on pose
$$f(z) = \sum_{n=1}^{+\infty} \frac{z^{2^{n-1}}}{1 - z^{2^n}}.$$
- a. Montrer que $f$ est définie et continue sur $D(0,1)$.
- b. Si $|z| > 1$, montrer que $f(z)$ est défini et $f(z) = -f\left(\dfrac1z\right)$.
- c. Si $|z| \neq 1$, exprimer $f\left(z^2\right)$ en fonction de $f(z)$.
- d. Calculer $f(z)$. *Indication. Si $|z| \neq 1$, déterminer $g(z) = f(z) - \dfrac{1}{1-z}$.*

**Énoncé 13 [♦♦♦]** *étude d'une série de fonctions*
Soient
$$u_0 : x \in ]-1, +\infty[ \mapsto 1$$
et, pour $n \in \mathbb N^\star$,
$$u_n : x \in ]-1, +\infty[ \mapsto \frac{n}{x+n}u_{n-1}(x).$$
- a. En considérant $\ln u_n(x)$, déterminer un équivalent de $u_n(x)$ quand $n \to +\infty$. En déduire le domaine de définition $D$ de
  $$S(x) = \sum_{n=0}^{+\infty} u_n(x).$$
- b. Montrer qu'il y a convergence normale de cette série de fonctions sur tout segment inclus dans $D$. La fonction somme est-elle continue sur $\mathscr D$ ?
- c. Pour $x \in D$, calculer $S(x)$.

**Énoncé 14 [♦♦♦]** *étude d'une série de fonctions*
Étudier la convergence simple sur $\mathbb R_+$ et calculer la somme de la série de fonctions
$$S : x \mapsto \sum_{n=1}^{+\infty} \frac{x^n}{\displaystyle\prod_{k=1}^n \left(1 + x^k\right)}.$$
Montrer qu'il y a convergence uniforme sur $\mathbb R_+$.

**Énoncé 15 [♦♦♦]** *intégrale de Poisson* (p. 10)
- a. Soit $a \in ]-1,1[$ et $\theta \in \mathbb R$. Développer $\ln\left(a^2 - 2a\cos\theta + 1\right)$ en une série de fonctions de deux façons différentes : en dérivant par rapport à $a$ et en dérivant par rapport à $\theta$.
- b. Soit $a \in ]-1,1[$ et $p \in \mathbb N$. Déterminer la valeur de
  $$I(a,p) = \frac1\pi\int_{-\pi}^{\pi} \cos(p\theta)\ln\left(a^2 - 2a\cos\theta + 1\right)\,\mathrm d\theta.$$
- c. Déterminer la valeur de $I(a,p)$ lorsque $|a| > 1$.

**Énoncé 16 [♦♦♦]** *une limite*
Déterminer la valeur de
$$\ell = \lim_{n \to +\infty} \sum_{k=1}^n \left(\frac kn\right)^n.$$
*Indication : considérer $f_k : t \mapsto \left(1 - \frac kt\right)^t$ si $k < t$, $t \mapsto 0$ si $0 < t \leqslant k$.*

**Énoncé 17 [♦♦♦]** *développement eulérien de cotan*
Sous réserve de convergence, on définit
$$f(x) = \frac1x + \sum_{n=1}^{+\infty} \frac{2x}{n^2 - x^2}.$$
- a. Montrer que $f$ est définie, impaire, continue et $1$-périodique sur $\mathbb R \setminus \mathbb Z$.
- b. Montrer que pour $2x \notin \mathbb Z$,
  $$2f(2x) = f(x) + f(x + 1/2).$$
- c. Montrer que l'on peut prolonger par continuité sur $\mathbb R$ la fonction
  $$g : x \mapsto f(x) - \pi\frac{\cos(\pi x)}{\sin(\pi x)}.$$
- d. Montrer que le maximum de $g$ sur $[0,1]$ est nul puis que $g$ est nulle.
- e. À partir de la formule d'Euler que l'on vient de démontrer
  $$\pi\frac{\cos(\pi x)}{\sin(\pi x)} - \frac1x = \sum_{n=1}^{+\infty} \frac{2x}{n^2 - x^2}.$$
  En déduire la valeur de
  $$\sum_{n=1}^{+\infty} \frac{1}{n^2}.$$

**Énoncé 18 [♦♦♦]** *série entière lacunaire*
En cas de convergence, on définit
$$f(x) = \sum_{n=0}^{+\infty} x^{n^2}.$$
Justifier que $f$ est définie sur $]-1,1[$. Déterminer un équivalent simple de $f(x)$ lorsque $x \to 1$.
*On admettra que $\displaystyle\int_0^{+\infty} e^{-t^2}\,\mathrm dt = \frac{\sqrt\pi}{2}$.*

**Énoncé 19 [♦♦♦]** *série entière lacunaire*
Soit $p > 1$. En cas de convergence, on définit
$$f(x) = \sum_{n=1}^{+\infty} x^{p^n}.$$
Justifier que $f$ est définie sur $]-1,1[$. Déterminer un équivalent simple de $f(x)$ lorsque $x \to 1$.

**Énoncé 20 [♦♦♦]** *la belle transformation*
Pour $\theta \in \mathbb R$, on définit, lorsque c'est possible :
$$S(\theta) = \sum_{n=1}^{+\infty} \frac{\sin(n\theta)}{\sqrt n}.$$
- a. Montrer que cette série de fonctions converge uniformément sur tout intervalle $[a, 2\pi - a]$, avec $a \in ]0,\pi[$.
- b. En supposant qu'il y a convergence uniforme sur $[0, 2\pi]$, justifier que
  $$\int_0^{2\pi} S(\theta)^2\,\mathrm d\theta = \sum_{n=1}^{+\infty} \int_0^{2\pi} \frac{\sin(n\theta)}{\sqrt n}S(\theta)\,\mathrm d\theta.$$
- c. Y a-t-il convergence uniforme sur $[0, 2\pi]$ ?

---

## Remarques de recopie

- p. 3, Exemple 3 : titre « la_belle transformation ».
- p. 4, preuve du Corollaire 6 : « sont continues et converge uniformément » (lire « convergent »).
- p. 8, Énoncé 7 : titre « série de fonction » ; 7.c : $\sum_{k=2}^N \frac{1}{\ln n}$ (indice $k$ / $n$ ; probablement $\frac{1}{\ln k}$).
- p. 9, Énoncé 13.b : « continue sur $\mathscr D$ » alors que le domaine est noté $D$.
