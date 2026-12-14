# m10 — Exercices corrigés « Frites et pyjamas » (M. Bruiltet)

- Source : `10_exercices_en_pyjama.pdf` (Drive, dossier Cours, id `1acvLgoLVSfZcyAcLUvLC1Ff25D5XsnQT`), 6 pages. Corrigés tapés par M. Bruiltet de certains Énoncés du poly m10 (les numéros d'exercice sont ceux des Énoncés de `cours.md`).
- Recopie fidèle ; pages « (p. N) ». Page de titre : « Exercices — Frites et pyjamas », avec une illustration. Le nom d'élève cité dans une remarque (Exercice 4) est remplacé par « [un élève] ».
- **Corrigés : ne pas les montrer à Sami sans demande explicite de sa part.**

---

## Exercice 1 – Un adjoint (p. 1)

Par acquit de conscience (sous réserve d'existence), signalons que $f$ est bien un endomorphisme de $E$ par bilinéarité du produit matriciel.
Pour $M, N \in M_n(\mathbb R)$,
$$\langle f(M) \mid N \rangle = \operatorname{tr}\left((AM - MB)^T N\right) = \operatorname{tr}(M^T A^T N) - \operatorname{tr}(B^T M^T N).$$
Par cyclicité de la trace, $\operatorname{tr}(B^T M^T N) = \operatorname{tr}(M^T N B^T)$. Ainsi
$$\langle f(M) \mid N \rangle = \operatorname{tr}\left(M^T (A^T N - N B^T)\right).$$
Donc
$$\boxed{f^\star(N) = A^T N - N B^T.}$$

## Exercice 4 – Étude d'un autoadjoint

- a) Signalons que $f$ est bien un endomorphisme de $E$ par bilinéarité du produit scalaire.
  Pour tous $x, y$ de $E$,
  $$\langle f(x) \mid y \rangle = \langle a \mid x \rangle \langle a \mid y \rangle + \langle b \mid x \rangle \langle b \mid y \rangle = \langle x \mid f(y) \rangle.$$
  Donc $f^\star = f$.
- b) $f(x) = 0$ implique $0 = \langle f(x) \mid x \rangle = \langle a \mid x \rangle^2 + \langle b \mid x \rangle^2$, donc $\langle a \mid x \rangle = \langle b \mid x \rangle = 0$. Autre preuve : $f(x) = \langle a \mid x \rangle a + \langle b \mid x \rangle b = 0$ implique $\langle a \mid x \rangle = \langle b \mid x \rangle = 0$ par liberté de $(a,b)$. Donc $x \in \{a; b\}^\perp$. La réciproque est immédiate. Par conséquent
  $$\boxed{\operatorname{Ker} f = (\operatorname{Vect}(a,b))^\perp}.$$
  On observe que $\operatorname{Im} f \subset \operatorname{Vect}(a,b)$. Mais $\operatorname{rg}(f) = n - \dim \operatorname{Ker}(f) = \dim \operatorname{Vect}(a,b)$, si bien que
  $$\boxed{\operatorname{Im} f = \operatorname{Vect}(a,b)}.$$
- c) Posons $c = \langle a \mid b \rangle$. On calcule que $f(a) = a + cb$ et $f(b) = ca + b$. Ainsi $f(a+b) = (1+c)(a+b)$ et $f(a-b) = (1-c)(a-b)$.
  En développant et en utilisant que $a$ et $b$ sont unitaires : $\langle a + b \mid a - b \rangle = 0$ (cela prouve que les diagonales d'un losange sont perpendiculaires, [un élève] fera un dessin du losange de côtés portés par $a$ et $b$). La famille $(a+b, a-b)$ est donc une famille orthogonale de vecteurs non nuls, par conséquent libre. Ainsi $1 + c$ et $1 - c$ sont des valeurs propres de $f$. Par ailleurs $0$ est valeur propre et $\dim \operatorname{Ker} f = n - 2$. On a donc trouvé toutes les valeurs propres : $\operatorname{Sp}(f) = \{0, 1-c, 1+c\}$. (p. 2)

## Exercice 5 – Étude d'un endomorphisme (p. 2)

- a) $f$ est linéaire et $\langle f(x) \mid y \rangle = \langle x \mid v \rangle \langle u \mid y \rangle = \langle x \mid \langle y \mid u \rangle v \rangle$. Donc $\boxed{f^\star(y) = \langle y \mid u \rangle v}$. Puis $\boxed{\operatorname{rg} f = 1}$ car $\operatorname{Im}(f) = \operatorname{Vect}(u)$ et $u \neq 0$.
- b) • *valeur propre* $0$. Il est clair que $0$ est valeur propre de $f$ et que $E_0 = \operatorname{Ker} f = v^\perp$ est de dimension $n - 1$.
  • Soit $\alpha$ une valeur propre non nulle de $f$ et $x$ un vecteur propre associé : $\langle x \mid v \rangle u = \alpha x$ et $x \neq 0$. Comme $\alpha x \neq 0$, on voit que $u \in \operatorname{Vect}(x)$. Donc $u$ est lui-même vecteur propre pour la valeur propre $\alpha$. Mais $f(u) = \langle u \mid v \rangle u$, donc $\alpha = \langle u \mid v \rangle$. Deux cas se présentent.
  - Si $\langle u \mid v \rangle \neq 0$ alors $\langle u \mid v \rangle$ est valeur propre de sous-espace propre associé $\operatorname{Vect}(u)$. Par ailleurs $0$ est valeur propre et $\dim E_0 = \dim \operatorname{Ker} f = n - 1$. La somme des dimensions de ces sous-espace propres vaut $1 + (n-1) = n$ desorte que $f$ est diagonalisable.
  - Si $\langle u \mid v \rangle = 0$ alors $f$ admet seulement $0$ pour valeur propre. Comme $\dim E_0 = n - 1 \neq n$, $f$ n'est pas diagonalisable.
- c) Pour tout $x \in E$, $f^2(x) = \langle x \mid v \rangle \langle u \mid v \rangle u = \alpha f(x)$, où $\alpha = \langle u \mid v \rangle$. Par conséquent $f^2 = \alpha f$.
  - Si $\langle u \mid v \rangle \neq 0$ alors $X(X - \alpha)$ est un polynôme de M$^{\text{me}}$ SARS annulateur de $f$, ce qui assure que $f$ est diagonalisable.
  - Si $\langle u \mid v \rangle = 0$ alors $f^2 = 0$. Par conséquent $\operatorname{Sp}(f) \subset \{0\}$. Si $f$ était diagonalisable, $f$ serait emblable à $0$, donc serait nul, ce qui est faux…
- d) L'égalité $f \circ g = g \circ f$ équivaut à $(\star)$ $\langle g(x) \mid v \rangle u = \langle x \mid v \rangle g(u)$ pour tout $x \in E$.
  • Supposons que $f \circ g = g \circ f$. Alors $\operatorname{Vect}(u) = \operatorname{Im}(f)$ est stable par $g$. Par conséquent, il existe $\lambda \in \mathbb R$ tel que $g(u) = \lambda u$.
  L'égalité $(\star)$ donne alors $\langle g(x) \mid v \rangle = \lambda \langle x \mid v \rangle$ pour tout $x \in E$, donc $\langle x \mid g^\star(v) \rangle = \lambda \langle x \mid v \rangle$ et finalement $g^\star(v) - \lambda v \in E^\perp = \{0\}$. Donc $g^\star(v) = \lambda v$.
  • Réciproquement, ces deux relations donnent immédiatement $f \circ g = g \circ f$ en utilisant $(\star)$.

## Exercice 7 – $f^\star \circ f = g^\star \circ g$

1. - a) $\|f(x)\|^2 = \langle f(x) \mid f(x) \rangle = \langle x \mid f^\star \circ f(x) \rangle = \langle x \mid g^\star \circ g(x) \rangle = \|g(x)\|^2$, donc $\operatorname{Ker} f = \operatorname{Ker} g$. En particulier, $\operatorname{rg}(f) = \operatorname{rg}(g)$ (théorème du rang).
   - b) Pour tous $i, j$, $\langle g(e_i) \mid g(e_j) \rangle = \langle e_i \mid g^\star g(e_j) \rangle = \langle e_i \mid f^\star f(e_j) \rangle = \langle f(e_i) \mid f(e_j) \rangle = \delta_{ij}$. La famille $(g(e_i))_{1 \leqslant i \leqslant r}$ est donc orthonormée. Elle est formée de $r = \operatorname{rg} f = \operatorname{rg} g$ vecteurs de $\operatorname{Im} g$, donc c'est une base orthonormée de $\operatorname{Im} g$.
   - c) Si $f(x) = \sum_i x_i f(e_i)$, alors $x - \sum_i x_i e_i$ est dans $\operatorname{Ker} f$, donc dans $\operatorname{Ker} g$. Cela donne $g(x) = \sum_i x_i g(e_i)$.
   - d) On complète les b.o.n. précédentes en des b.o.n. $(f(e_1), \dots, f(e_r), e_{r+1}, \dots, e_n)$ et $(g(e_1), \dots, g(e_r), e'_{r+1}, \dots, e'_n)$ de $E$ (théorème de la b.o.n. incomplète).
     Il existe un unique endomorphisme $u$ de $E$ tel que $u(f(e_1)) = g(e_1)$, …, $u(f(e_r)) = g(e_r)$, $f(e_{r+1}) = e'_{r+1}$, …, $f(e_n) = e'_n$. L'endomorphisme $u$ est une isométrie car il transforme une b.o.n. de $E$ en une b.o.n. de $E$.
     La question précédente montre que pour tout $x \in E$, $(u \circ f)(x) = g(x)$. Ainsi $g = u \circ f$.
2. La réciproque est immédiate : si $g = u \circ f$ et $u$ est une isométrie, alors $u^\star \circ u = \operatorname{Id}$ et $g^\star \circ g = f^\star \circ u^\star \circ u \circ f = f^\star \circ f$. (p. 3)

*(Encadré : « En fonction du temps ».)*

## Exercice 6 – Caractérisation des autoadjoints (p. 3)

Soient $B$ une base orthonormée de $E$, $A = \operatorname{Mat}_B(u)$. Alors $\operatorname{Mat}_B(u^\star) = A^T$. L'hypothèse donne $A^T A = A^2$. Pour le produit scalaire usuel de $\mathscr M_n(\mathbb R)$ :
$$\left\|A^T - A\right\|^2 = \operatorname{tr}\left((A^T - A)^T (A^T - A)\right) = \operatorname{tr}\left(-(A^T)^2 - A^2 + AA^T + A^T A\right) = -2\operatorname{tr}(A^2) + 2\operatorname{tr}(A^T A).$$
Outre la linéarité de la trace, on a utilisé $\operatorname{tr}(AA^T) = \operatorname{tr}(A^T A)$ et $\operatorname{tr}((A^T)^2) = \operatorname{tr}(A^2)$. Puisque $A^2 = A^T A$, il reste $\left\|A^T - A\right\|^2 = 0$ et donc $A^T = A$, soit $\boxed{u^\star = u}$.

---

## II. Théorème spectral

## Exercice 11 – orthogonalement semblable à une matrice symétrique

- Supposons $M = \Omega S \Omega^T$ où $\Omega$ est orthogonale.
  - $M^T = \Omega^{TT} S^T \Omega^T = \Omega S \Omega^T = M$ montre que $M$ est symétrique.
  - $M$ et $S$ sont semblables car $\Omega^T = \Omega^{-1}$. Donc $\chi_M = \chi_S$.
- Réciproquement, supposons $M$ symétrique et $\chi_M = \chi_S$. Le théorème spectral donne $M = PDP^T$ avec $P$ orthogonale et $D$ diagonale réelle. De même $S = QDQ^T$. La matrice diagonale $D$ est la même car leurs polynômes caractéristiques étant égaux, $M$ et $S$ ont les mêmes valeurs propres avec multiplicités. Alors $M = (PQ^T)S(QP^T)$. On conclut en posant $\Omega = PQ^T$ et en vérifiant que $\Omega^T \Omega = I_n$.

## Exercice 12 – Matrice normale et nilpotente

- Puisque $A$ et $A^T$ commutent, $(A^T A)^n = (A^T)^n A^n$. Comme $A$ est nilpotente, $(A^T A)^n = 0$.
- $(A^T A)^T = A^T A^{TT} = A^T A$. La matrice $A^T A$ est symétrique réelle donc diagonalisable (théorème spectral). Elle est aussi nilpotente. Sa seule valeur propre est $0$. Elle est donc semblable à la matrice diagonale nulle, donc nulle.
- A fortiori $\operatorname{tr}(A^T A) = 0$, c'esrt-à-dire $\|A\|^2 = 0$, ou encore $A = 0$.

## Exercice 10 – Image d'une base orthonormée

D'abord $(u^\star \circ u)^\star = u^\star \circ u^{\star\star} = u^\star \circ u$, de sorte que $u^\star \circ u$ est autoadjoint.
On applique le théorème spectral à $u^\star \circ u$. Il existe une b.o.n. $(e_i)$ de $E$ formée de vecteurs propres de $u^\star u$. Notons $\lambda_i$ les valeurs propres associées.
Alors $\langle u(e_i) \mid u(e_j) \rangle = \langle e_i \mid u^\star \circ u(e_j) \rangle = \lambda_j \delta_{ij}$. La famille $(u(e_i))$ est donc orthogonale.

## Exercice 15 – Matrices antisymétriques

- Supposons $A$ antisymétrique et prenons $P \in O_n(\mathbb R)$.
  On observe que $(P^T AP)^T = P^T A^T P^{TT} = -P^T AP$. La matrice $P^{-1}AP = P^T AP$ est antisymétrique, donc de diagonale nulle.
- Réciproque. On suppose que… (p. 4)
  La matrice symétrique réelle $A + A^T$ est passible du théorème spectral. Il existe une matrice $P$ orthogonale telle que $P^{-1}(A + A^T)P$ est diagonale. Elle est aussi de diagonale nulle par hypothèse. Finalement, $P^{-1}(A + A^T)P = 0$ et donc $A + A^T = 0$. La matrice $A$ est antisymétrique.

## Exercice 20 – Courant–Fischer (p. 4)

Le théorème spectral s'applique à l'endomorphisme autoadjoint $u$.
Soient $\lambda_1 \leqslant \dots \leqslant \lambda_n$ les valeurs propres de $u$ (répétées autant fois que l'exigent leurs multiplicités).
Soit $(e_1, \dots, e_n)$ une base orthonormée de vecteurs propres associés.
- Soit $F \in G_k$. On admet l'existence du maximum $\displaystyle\max_{\substack{x \in F \\ \|x\| = 1}} \langle u(x) \mid x \rangle$. Cela découle facilement, quand on connaît ces notions, de la continuité de $x \mapsto \langle u(x) \mid x \rangle$, de la compacité de la boule fermée unité de $F$ (dimension finie) et du théorème des bornes atteintes.
  On considère $H := \operatorname{Vect}(e_k, \dots, e_n)$. On a $\dim H = n - k + 1$ si bien que $\dim F + \dim H = n + 1$. Par conséquent $F \cap H \neq \{0\}$ sinon on devrait avoir $\dim F + \dim H = \dim(F \oplus H) \leqslant n$. Il existe donc un vecteur unitaire $x \in F \cap H$. Notons
  $$x = x_k e_k + \dots + x_n e_n, \quad x_i \in \mathbb R.$$
  On sait alors que
  $$u(x) = \lambda_k x_k e_k + \dots + \lambda_n x_n e_n.$$
  La base $(e_k, \dots, e_n)$ de $H$ étant orthonormée,
  $$\|x\|^2 = x_k^2 + \dots + x_n^2 \quad\text{et}\quad \langle u(x) \mid x \rangle = \lambda_k x_k^2 + \dots + \lambda_n x_n^2.$$
  Comme $\lambda_i \geqslant \lambda_k$ si $i \geqslant k$, il reste classiquement (COURS)
  $$\langle u(x) \mid x \rangle \geqslant \lambda_k \|x\|^2 = \lambda_k.$$
  Puisque $x \in F$,
  $$\max_{\substack{x \in F \\ \|x\| = 1}} \langle u(x) \mid x \rangle \geqslant \lambda_k.$$
- Par conséquent la borne inférieure suivante est définie et
  $$\inf_{F \in G_k} \max_{\substack{x \in F \\ \|x\| = 1}} \langle u(x) \mid x \rangle \geqslant \lambda_k.$$
  On va montrer que le minorant $\lambda_k$ est atteint, ce qui montrera que la borne inférieure est en réalité un minimum égal à $\lambda_k$. On définit
  $$F' := \operatorname{Vect}(e_1, \dots, e_k).$$
  Alors $F' \in G_k$. Soit $x \in F'$ tel que $\|x\| = 1$. Notons
  $$x = x_1 e_1 + \dots + x_k e_k, \quad x_i \in \mathbb R.$$
  On sait alors que
  $$u(x) = \lambda_1 x_1 e_1 + \dots + \lambda_k x_k e_k.$$
  La base $(e_1, \dots, e_k)$ de $F'$ étant orthonormée,
  $$\|x\|^2 = x_1^2 + \dots + x_k^2 \quad\text{et}\quad \langle u(x) \mid x \rangle = \lambda_1 x_1^2 + \dots + \lambda_k x_k^2.$$
  Comme $\lambda_i \leqslant \lambda_k$ si $i \leqslant k$, il reste classiquement (COURS)
  $$\langle u(x) \mid x \rangle \leqslant \lambda_k \|x\|^2 = \lambda_k.$$
  Par ailleurs, $e_k \in F'$, $\|e_k\| = 1$ et $\langle u(e_k) \mid e_k \rangle = \lambda_k$. Tout cela montre que (p. 5)
  $$\max_{\substack{x \in F' \\ \|x\| = 1}} \langle u(x) \mid x \rangle = \lambda_k.$$
  Et voilà !

*(Encadré : « Probablement en fonction du temps ».)*

## Exercice 14 – Convexité (p. 5)

Soient $A, B \in \mathcal C$ et $t \in [0,1]$. On note $a_m = \min \operatorname{Sp}(A)$, $a_M = \max \operatorname{Sp}(A)$, $b_m = \min \operatorname{Sp}(B)$ et $b_M = \max \operatorname{Sp}(B)$.
- On commence par réciter le COURS. D'après le théorème spectral, il existe une b.o.n. $(E_1, \dots, E_n)$ de $\mathbb R^n$ telle que $AE_i = \lambda_i E_i$ où $a_m = \lambda_1 \leqslant \dots \leqslant \lambda_n = a_M$ sont les valeurs propres de $A$. Soit $X \in \mathbb R^n$ décomposée en $X = \sum_{i=1}^n x_i E_i$. Alors $AX = \sum_{i=1}^n \lambda_i x_i E_i$. Comme la base $(E_i)$ est orthonomée, on sait que
  $$\|X\|^2 = \sum_{i=1}^n x_i^2 \quad\text{et}\quad X^T AX = \langle X \mid AX \rangle = \sum_{i=1}^n \lambda_i x_i^2.$$
  Puisque $a_m \leqslant \lambda_i \leqslant a_M$, il vient $a_m \sum_{i=1}^n x_i^2 \leqslant \sum_{i=1}^n \lambda_i x_i^2 \leqslant a_M \sum_{i=1}^n x_i^2$, c'est-à-dire
  $$a_m \|X\|^2 \leqslant X^T AX \leqslant a_M \|X\|^2.$$
  De même pour $B$.
- On pose $M = (1-t)A + tB$. En transposant, on voit que $M$ est symétrique. Soit $\lambda$ une valeur propre de $M$ et $X$ un vecteur propre unitaire associé. Alors $X^T MX = \lambda\|X\|^2 = \lambda$. Or $X^T MX = (1-t)X^T AX + tX^T BX$. D'après les inégaltés classiques du premier point :
  $$(1-t)a_m + tb_m \leqslant \lambda = X^T MX \leqslant (1-t)a_M + tb_M.$$
  On sait que $a_m, b_m, a_M, b_M \in I$ car $A, B \in \mathcal C$. Comme $I$ est convexe et $t \in [0,1]$, on sait que $(1-t)a_m + tb_m, (1-t)a_M + tb_M \in I$. Toujours par convexité, $[(1-t)a_m + tb_m, (1-t)a_M + tb_M] \subset I$. En particulier, $\lambda \in I$. On vient de montrer que $\operatorname{Sp}(M) \subset I$.
  Finalement, $M \in \mathcal C$.

*(Encadré : « En fonction du temps ».)*

## Exercice 19 – Polynômes égaux

On sait que $u$ et $v$ sont diagonalisables (théorème spectral). On note $w = P(u)$.
- On observe que
  $$E_\lambda(u) \subset E_{P(\lambda)}(w).$$
  En effet, si $u(x) = \lambda x$ alors $w(x) = P(u)(x) = P(\lambda)x$. Ainsi
  $$E = \bigoplus_{\lambda \in \operatorname{Sp}(u)} E_\lambda(u) \subset \sum_{\lambda \in \operatorname{Sp}(u)} E_{P(\lambda)}(w).$$
  Si $\lambda \neq \mu$, alors $P(\lambda) \neq P(\mu)$ car $P$ est injective sur $\mathbb R$. Les sous-espaces propres de $w$ dans la somme précédente sont donc pour des valeurs propres $P(\lambda)$ distinctes : ils sont en somme directe. On a
  $$E = \bigoplus_{\lambda \in \operatorname{Sp}(u)} E_\lambda(u) \subset \bigoplus_{\lambda \in \operatorname{Sp}(u)} E_{P(\lambda)}(w) \subset E.$$
  Ces inclusions sont donc des égalités, ce qui impose (p. 6)
  $$\sum_{\lambda \in \operatorname{Sp}(u)} \left(\dim E_{P(\lambda)}(w) - \dim E_\lambda(u)\right) = 0.$$
  Cette somme étant à termes positifs, on en déduit que $\dim E_{P(\lambda)}(w) = \dim E_\lambda(u)$ et finalement que
  $$\forall \lambda \in \operatorname{Sp}(u), \quad E_\lambda(u) = E_{P(\lambda)}(w).$$
  Si $\lambda \notin \operatorname{Sp}(u)$, on peut tout de même inclure $\lambda$ avec les valeurs propres de $u$. On a simplement dans ce cas $E_\lambda(u) = \{0\}$. Le raisonnement précédent reste valable. L'égalité $E_\lambda(u) = E_{P(\lambda)}(w)$ est donc valable pour tout réel $\lambda$, valeur propre ou non de $u$.
- Puisqu'on a aussi $w = P(v)$, on a de même $E_\lambda(v) = E_{P(\lambda)}(w)$. Finalement,
  $$\forall \lambda \in \mathbb R, \quad E_\lambda(u) = E_\lambda(v).$$
  On note $S := \operatorname{Sp}(u) \cup \operatorname{Sp}(v)$ et $E_\lambda := E_\lambda(u) = E_\lambda(v)$. Par diagonalisabilité de $u$,
  $$E = \bigoplus_{\lambda \in S} E_\lambda.$$
  Mais pour tous $\lambda \in S$ et $x \in E_\lambda$ on a $u(x) = v(x) = \lambda x$. Coïncidant sur des s.e.v. supplémentaires, les endomorphismes $u$ et $v$ sont égaux. Bien ouéj !

---

## Remarques de recopie

- p. 2, Ex. 5.b : « ces sous-espace propres », « desorte » ; Ex. 5.c : « serait emblable » (lire « semblable »).
- p. 2, Ex. 7.1.d : « $f(e_{r+1}) = e'_{r+1}$, …, $f(e_n) = e'_n$ » (probablement $u(e_{r+1}) = e'_{r+1}$, …, $u(e_n) = e'_n$).
- p. 3, Ex. 12 : « c'esrt-à-dire ».
- p. 5, Ex. 14 : « orthonomée », « inégaltés ».
