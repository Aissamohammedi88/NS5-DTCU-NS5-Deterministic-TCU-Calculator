# NS5-DTCU — Calculateur TCU déterministe NS5

**Version 0.1.0** · C11 pur · aucun nombre flottant · aucune dépendance · licence MIT
· [English](README.md) · [中文](README.zh-CN.md)

Implémentation de référence de la **couche L3 (arithmétique déterministe) de la pile de calcul NS5**, avec un **modèle de TCU (tensor compute unit) déterministe** et une **calculatrice** construite sur la même arithmétique.

```console
$ make && make test && make determinism    # 288 004 vérifications, 14 réglages du compilateur, un seul hash
$ ./build/ns5calc "0.1 + 0.2" "1/7" "(1/3+1/3+1/3) == 1" "123456789 * 987654321"
ns5> 0.1 + 0.2
  = 0.3  (3/10)
ns5> 1/7
  = 0.(142857)  (1/7)
ns5> (1/3+1/3+1/3) == 1
  = 1
ns5> 123456789 * 987654321
  = 121932631112635269
```

---

## 1. De quoi s'agit-il

| Couche | Fichiers | Rôle |
|---|---|---|
| **RED-ARITH** | `ns5_u256.*`, `ns5_red.*` | Arithmétique rationnelle à suivi de reste. Une valeur est le triplet `(M, k, D)` : valeur = `M + k/D` ; le reste `k` est un citoyen de première classe, jamais abandonné en silence |
| **Q virgule fixe** | `ns5_q.*` | Nombres Qm.n sur la base de RED-ARITH : exact quand c'est possible, sinon réduction tracée |
| **DTCU** | `ns5_tensor.*` | Un jeu d'instructions tensorielles déterministe : GEMM, requantification, opérations élément par élément, décalage arrondi, réductions exactes, argmax, conversion |
| **Outils** | `tools/` | `ns5calc` (calculatrice), `ns5tcu` (KAT, démonstrations, benchmark), SHA-256 du flux KAT |
| **Tests** | `tests/` | 288 004 vérifications, vecteurs de référence produits par un modèle Python indépendant, script de déterminisme multi-compilations |

Tout est **arithmétique entière**. La bibliothèque ne contient ni `float`, ni `double`, ni `strtod`, ni `%f` (`make check-no-float` le vérifie). Un résultat ne dépend que de ses opérandes — jamais du processeur, du compilateur, du niveau d'optimisation, du découpage split-K ni du nombre de fils d'exécution.

Taille : ≈ 7 300 lignes de C (bibliothèque ≈ 3 400, outils ≈ 1 900, tests ≈ 1 800, exemples ≈ 170).

## 2. Les trois principes NS5, concrètement

1. **Déterminisme bit à bit.** RED-ARITH est une arithmétique rationnelle exacte dans un format borné (`RED 64.63` : numérateur et dénominateur au plus 2^63−1). `0.1` est lu comme `1/10`, `0.1 + 0.2 == 0.3` est vrai, `1/3 × 3 == 1`, et l'addition est associative : une réduction parallèle donne les mêmes bits qu'une réduction série. Un résultat qui ne tient pas dans le format est *réduit* avec un mode d'arrondi explicite, marqué `INEXACT`, et le reste abandonné est inscrit dans un registre (compteur et plus grande erreur, en fraction exacte d'un ulp).
2. **Zéro dépendance à un fournisseur.** C11 standard uniquement : pas de `__int128` dans la bibliothèque, pas d'intrinsèques, pas d'hypothèse sur l'endianness (les tenseurs sont empaquetés en little-endian), pas de dépendance à la locale (les E/S décimales sont du code entier). Les fils C11 sont optionnels ; sans eux les résultats sont identiques. Le protocole KAT (known-answer test) se résume à une commande sur toute cible (section 7).
3. **Coût de migration faible.** Licence MIT ; ≈ 7 300 lignes ; le jeu d'instructions DTCU est ce dont les pipelines de NPU quantifiés ont besoin (GEMM → requantification → saturation), avec chaque règle d'arrondi fixée par écrit (`docs/NS5-L3-SPEC.md`). Un backend matériel (RVV, extension matricielle, …) se valide en produisant le même hash KAT.

## 3. Démarrage rapide

```console
$ make                       # build/libns5.a, build/ns5tcu, build/ns5calc, exemples
$ make test                  # compilation UBSan, 288 004 vérifications, garde anti-flottant, hash KAT
$ make determinism           # 14 réglages du compilateur : tous les SHA-256 KAT doivent coïncider
$ ./build/ns5tcu selftest    # vecteurs SHA-256, 0.1 + 0.2 == 0.3
$ ./build/example_minimal
$ ./build/example_demo_float_vs_red     # double IEEE contre RED, mêmes expressions
```

Pour lier la bibliothèque depuis votre propre code : `cc -Iinclude/ns5 mon_programme.c build/libns5.a -o mon_programme` (voir `examples/minimal.c`).

## 4. La calculatrice — `ns5calc`

```console
$ ./build/ns5calc --digits 40 "0.1 + 0.2 == 0.3" "1e-19" "let g = 1/3" "g * 3" "sqrt 2" "sqrt(2, 40)" "1/0"
ns5> 0.1 + 0.2 == 0.3
  = 1
ns5> 1e-19
  ~ 0
      [INEXACT: 1 reduction(s) in this statement, largest discarded remainder 461168/1000000 ulp]
ns5> let g = 1/3
  g :=   = 0.(3)  (1/3)
ns5> g * 3
  = 1
ns5> sqrt 2
  ~ 1.414215087890625  (46341/32768)
ns5> sqrt(2, 40)
  ~ 1.41421356237333384342491626739501953125  (388736063997/274877906944)
ns5> 1/0
  nan  [DIV0]
$ ./build/ns5calc --triple "1/7" "10 * 1/7"
ns5> 1/7
  = 0.(142857)  (1/7)
      triple: M = 0, k = 1, D = 7  ->  0 + 1/7
ns5> 10 * 1/7
  = 1.(428571)  (10/7)
      triple: M = 1, k = 3, D = 7  ->  1 + 3/7
```

* `=` : valeur exacte ; `~` : valeur réduite, avec la note du registre pour l'instruction (le plus grand reste abandonné, en fraction d'un ulp, affiché à 6 décimales). `0.(142857)` est un développement décimal périodique exact.
* Les littéraux décimaux sont exacts : 18 chiffres entiers et 18 décimales au plus sont toujours exacts (10^18 < 2^63−1) ; au-delà, un littéral est exact si sa fraction réduite tient dans le format. Limites globales : mantisse de 256 bits, 77 décimales nettes au plus.
* Opérateurs `+ - * / % ^ ( )` et comparaisons ; fonctions `abs ceil floor trunc round(x[,m]) reduce(x,F[,m]) sqrt(x[,F[,m]]) mod(a,b) pow(a,n) frac numer denom sign min max gcd lcm is_int is_nan` ; littéraux `0x 0b 0o` ; `let nom = expr` ou `nom = expr` ; `ans` est le dernier résultat. `sqrt` travaille par défaut sur 16 bits fractionnaires (arrondi correct).
* Commandes : `.mode RNE|RTZ|RDN|RUP|RNA|RNG`, `.strict` / `.auto` (défaut), `.den F` / `.den auto` (défaut : cible adaptative), `.digits N`, `.fixed F|off`, `.frac`, `.triple`, `.ledger`, `.vars`, `.demo`, `.quit`. En ligne de commande : `-e EXPR`, `-f FILE`, `--digits N`, `--mode X`, `--strict`, `--den F`, `--fixed F`, `--frac`, `--triple`, `--batch`, `--help`, `--` (fin des options ; un littéral négatif comme `"-1/22"` est une expression).
* Le mode par défaut est **auto** : un résultat exact qui ne tient pas dans `RED 64.63` est réduit et marqué ; en `--strict` il devient `nan` avec `RANGE`. Les magnitudes au-delà du format donnent `nan` avec `OVERFLOW` :

```console
$ ./build/ns5calc --strict "1e-19" "1e19"
ns5> 1e-19
  nan  [RANGE: the exact form exceeds the 64.63 bounds; .auto enables reduction]
ns5> 1e19
  nan  [RANGE: the exact form exceeds the 64.63 bounds; .auto enables reduction]
$ ./build/ns5calc "1e-19" "9223372036854775807 + 1"
ns5> 1e-19
  ~ 0
      [INEXACT: 1 reduction(s) in this statement, largest discarded remainder 461168/1000000 ulp]
ns5> 9223372036854775807 + 1
  nan  [OVERFLOW]  [RANGE: the exact form exceeds the 64.63 bounds]
```

## 5. La TCU — `ns5tcu` et `ns5_tensor.h`

| Instruction | Sémantique | Propriétés de déterminisme |
|---|---|---|
| `ns5_gemm` | `C[M,N] = Σ_k A[M,K]·B[K,N]` ; accumulateurs I64 (entrées I8/I16), I128 (entrées I32) | accumulation entière exacte ; **mêmes octets quel que soit `split_k` et `threads`** |
| `ns5_requant` | `out = sat(round(acc × num / den))`, six modes d'arrondi | compteurs d'inexactitude et de saturation ; plus grand reste abandonné renvoyé |
| `ns5_ew` | addition / soustraction / multiplication élément par élément, avec wrap ou saturation | défini sur le complément à deux |
| `ns5_srs` | `round(a / 2^shift)` (décalage arrondi, style DSP) | mode explicite |
| `ns5_sum` / `ns5_dot` | réductions exactes | indépendantes du découpage d'évaluation ; une somme au-delà de 128 bits est bornée avec `OVERFLOW` |
| `ns5_argmax` / `ns5_minmax` | indice du premier élément maximal | règle d'égalité fixe |
| `ns5_convert` | conversion de type, avec wrap ou saturation | — |

```console
$ ./build/ns5tcu sum --n 100000 --dt i32 --split 7
sum of 100000 x i32 (seed 3, split 7) = 1599b1d0b7  [OK]        # même valeur pour split 1 et 64
$ ./build/ns5tcu gemm --m 4 --n 4 --k 3 --dt i8 --req-num 3 --req-den 8 --req-out i8   # démo GEMM puis requantification
$ ./build/ns5tcu argmax --n 8 --dt i16
argmax of 8 x i16 (seed 11) = 3 (value 6df0)
$ ./build/ns5tcu bench --m 256 --n 256 --k 256 --dt i8
gemm i8 256x256x256: 0.018 s (911.2 MMAC/s) threads=0 split=1 sha256=6e93096078ae0f4e951b7f37b8353cdcda932d68db23c68b5b3034afd074970f
$ ./build/ns5tcu bench --m 256 --n 256 --k 256 --dt i8 --threads 8 --split 8
gemm i8 256x256x256: 0.012 s (1404.4 MMAC/s) threads=8 split=8 sha256=6e93096078ae0f4e951b7f37b8353cdcda932d68db23c68b5b3034afd074970f
```

Le flux KAT est un texte canonique (par défaut : 2 000 cas aléatoires par section, scalar / reduce / decimal / q / tcu) ; son SHA-256 est l'identité de l'arithmétique :

```console
$ ./build/ns5tcu kat --hash                       # tests/kat/expected.sha256
7bebf62b78c8f1e69e3d6df6289860a7d03de4a5315a2cef17fd6669d4d467e8
$ ./build/ns5tcu kat --hash --split 8 --threads 8  # identique
7bebf62b78c8f1e69e3d6df6289860a7d03de4a5315a2cef17fd6669d4d467e8
```

## 6. L'arithmétique en une page (définition complète : `docs/NS5-L3-SPEC.md`)

* **Nombre RED** `n/d`, canonique : `gcd(|n|, d) = 1`, `|n| ≤ 2^63−1`, `1 ≤ d ≤ 2^63−1` ; `d = 0` encode NaN. Vue triplet : `M = floor(n/d)`, `k = n − M·d`, `D = d` (valeur `M + k/D`).
* **Opérations exactes** : `+ − × ÷`, comparaisons, `mod` (`a − b·floor(a/b)`, pas d'arrondi intermédiaire). Division par zéro → `nan` + `DIV0`.
* **Réduction** : le seul endroit où un reste est abandonné : `round(n × D / d) / D` avec `D = 2^F`, le mode d'arrondi du contexte, et le reste inscrit dans le registre.
* **Modes d'arrondi**, définis sur des entiers exacts : RNE (au plus proche, ties to even), RTZ, RDN, RUP, RNA (ties away), RNG (ties toward +∞).
* **Cible adaptative** (défaut de la calculatrice) : 62 bits significatifs, soit `D = 2^(62 − bitlen(floor(x)))`.
* **Drapeaux d'état** : `OK`, `INEXACT` (1), `OVERFLOW` (2), `RANGE` (4), `DIV0` (8), `INVALID` (16), combinables.
* **Registre** par contexte : `red_count`, `inexact_count`, `overflow_count`, `range_count`, `div0_count`, `invalid_count`, `max_err`.
* **pow** (exposant entier) est une exponentiation par élévations au carré avec multiplications RED : un intermédiaire réduit peut coûter plus d'un ulp (signalé). **sqrt** est arrondi correctement à `f` bits fractionnaires.

## 7. Comment le déterminisme est vérifié

1. `make test` — sous UBSan : tests unitaires ; 40 000 add/sub/mul/div aléatoires contre une référence native 128 bits ; 30 000 arrondis entiers dans les six modes et 30 000 réductions contre la même référence ; bornes de sqrt ; allers-retours décimaux ; GEMM contre un noyau naïf ; invariance split-K et fils ; **17 955 vecteurs de référence** (14 500 RED, 3 455 TCU) produits par `tests/ref/gen_vectors.py`, un modèle indépendant écrit avec les entiers Python ; enfin le hash KAT et son invariance.
2. `make determinism` — `-O0 -O1 -O2 -O3 -Os -Oz -march=native -funroll-loops -fno-inline -fno-strict-aliasing -fwrapv -g`, deux compilations avec fils et une compilation UBSan doivent toutes produire **le même SHA-256 KAT**.
3. **Sur une autre architecture** (AArch64, RISC-V, LoongArch, …) ou avec un autre compilateur : copiez les sources, lancez `make && bash tests/determinism.sh` (ou `bash tests/determinism.sh` avec `CC=clang`). Le même hash doit apparaître. Cela fait passer de « déterministe par construction » à « déterministe par mesure » sur votre matériel.

Cette version a été mesurée sur **x86-64 / Linux / gcc 14.2.0 uniquement** (`docs/VERIFICATION.md`) : 288 004 vérifications réussies, 14/14 compilations identiques, aucun comportement indéfini. Les autres architectures et compilateurs ne sont pas annoncés tant que le protocole n'a pas été exécuté dessus ; la compilation 32 bits n'était pas disponible sur cette machine (le script l'active automatiquement quand `-m32` fonctionne).

## 8. Organisation

```
include/ns5/   ns5_common.h  ns5_u256.h  ns5_red.h  ns5_q.h  ns5_prng.h  ns5_tensor.h
src/           la bibliothèque (6 fichiers, aucun flottant)
tools/         ns5calc.c  ns5tcu.c  kat.c  sha256.c
examples/      minimal.c  demo_float_vs_red.c
tests/         test_main.c  ref/gen_vectors.py  vectors/  kat/expected.sha256  determinism.sh  dist.sh
docs/          NS5-L3-SPEC.md  NS5-L3-SPEC.zh-CN.md  VERIFICATION.md
```

## 9. Périmètre et limites de la 0.1.0

* Format borné, pas de précision arbitraire : les valeurs au-delà de `RED 64.63` sont réduites (signalé) ou `nan` ; les magnitudes au-delà du format donnent `OVERFLOW`.
* Littéraux décimaux : mantisse de 256 bits, 77 décimales nettes au plus (un littéral qui en demande plus, par ex. `1e-100`, donne `RANGE`, même en mode auto).
* `pow` n'est pas arrondi correctement ; `sqrt` est compté dans le registre mais son erreur (irrationnelle) n'est pas inscrite dans `max_err`.
* Pas encore de `exp` / `log`.
* Le GEMM est un noyau de référence (≈ 0,9 GMAC/s pour i8 256³ sur un cœur, en C scalaire) : un *modèle* de la sémantique des instructions, pas un backend optimisé.
* Mesuré sur x86-64 / gcc uniquement (voir section 7).

Feuille de route : format RED 128 bits ; exp / log avec bornes d'erreur certifiées ; convolution et softmax ; frontend PyTorch / ONNX émettant des instructions DTCU ; backends matériels validés avec le même KAT.

## 10. Licence

MIT — voir `LICENSE`. © 2026 Aissa Mohammedi — AIX / AIXOS.
