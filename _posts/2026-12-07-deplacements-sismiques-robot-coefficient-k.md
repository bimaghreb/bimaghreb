---
title: "Déplacements sismiques dans Robot : faut-il les multiplier par K ?"
titre_court: "Déplacements sismiques Robot : multiplier par K ?"
description: "Robot divise les efforts sismiques par K, mais pas les déplacements. Essai sur un portique RPS 2011 et conséquences pour les vérifications de l'article 8.4."
date: 2026-12-07 10:00:00 +0100
---

Le RPS 2011 vérifie les déplacements sous la forme K·Δel, où Δel est le déplacement calculé sous les actions réduites par le facteur de comportement K. Dans Robot, la question se pose à chaque note de calcul : les déplacements affichés pour un cas sismique sont-ils les Δel, à multiplier par K, ou sont-ils déjà multipliés ?

La réponse se vérifie par un essai simple. Elle est nette : **Robot divise les efforts par K, mais affiche des déplacements non réduits.** Ils ne doivent pas être multipliés une seconde fois.

## 1. Ce que dit le règlement

Le facteur K réduit la force sismique de calcul pour tenir compte de la capacité de la structure à dissiper l'énergie par un comportement inélastique (art. 3.3.4, tableau 3.3). La méthode statique équivalente l'écrit directement : F = υ·S·D·I·W / K (art. 6.2.1.3, éq. 6.1).

Le commentaire 3.1 en donne la contrepartie : sous le séisme réel, les déformations inélastiques peuvent être plusieurs fois plus importantes que les déformations élastiques. Le règlement en tient compte dans deux vérifications :

- **déplacements entre étages** : K·Δel ≤ 0,007 h (classe I) ou 0,010 h (classe II, et classe III par cohérence avec le RPS 2000), art. 8.4 b, éq. 8.3 ;
- **indice de stabilité** : θ = K·W·Δel / (V·h), art. 8.2.3, éq. 8.1.

Dans les deux cas, Δel est le déplacement obtenu sous les actions de calcul, c'est-à-dire sous les forces réduites par K. Le produit K·Δel ramène ce déplacement à sa valeur réelle.

## 2. L'essai

### Modèle

| Élément | Valeur |
|---|---|
| Structure | Portique en béton armé, 3 niveaux de 3,00 m, une travée de 5,00 m (X) et une de 4,00 m (Y) |
| Poteaux | 30 × 30 cm, encastrés en pied |
| Poutres | 25 × 45 cm |
| Masses | 3,57 t à chaque nœud de plancher (14,3 t par niveau) |
| Analyse modale | 6 modes |

![Portique d'essai en béton armé de 3 niveaux, séisme suivant X](/assets/blog/deplacements-k/01-modele.png)

### Cas sismique

Cas RPS 2011 de Robot, direction X : classe III, site S1, zones Zv = 3 et Za = 3, tous les autres réglages par défaut. Le même cas est calculé deux fois, en changeant seulement K.

### Résultats

| Résultat | K = 1,0 | K = 3,5 |
|---|---|---|
| Déplacement UX niveau 1 | 2,780 mm | 2,780 mm |
| Déplacement UX niveau 2 | 5,903 mm | 5,903 mm |
| Déplacement UX niveau 3 | 7,721 mm | 7,721 mm |
| Effort tranchant à la base | 71,82 kN | 20,52 kN |

L'effort à la base est divisé exactement par 3,5 (71,82 / 20,52 = 3,50). Les forces de chaque niveau suivent le même rapport :

![Forces sismiques par niveau pour K = 1 et K = 3,5 : toutes divisées par 3,5](/assets/blog/deplacements-k/02-efforts-reduits.png)

Les déplacements, eux, ne changent pas : la déformée est la même au millième de millimètre.

![Déformée du portique pour K = 1 et K = 3,5 : déplacements identiques à chaque niveau](/assets/blog/deplacements-k/03-deplacements.png)

Le même essai conduit avec le cas RPS 2000 de Robot, pour K = 1, 2 et 3,5, donne le même comportement : efforts divisés par K, déplacements identiques.

## 3. Interprétation

En calcul linéaire, des forces divisées par K produisent des déplacements divisés par K. Si Robot affichait les Δel, le déplacement du niveau 3 serait passé de 7,721 mm à 7,721 / 3,5 = 2,206 mm. Il est resté à 7,721 mm : les déplacements affichés ne dépendent pas de K, tout se passe comme si Robot les remultipliait par K avant de les afficher.

Les déplacements d'un cas sismique RPS dans Robot valent donc **K·Δel**, c'est-à-dire le déplacement réel que le règlement veut limiter. Les efforts, eux, sont bien réduits, et c'est avec eux que se fait le ferraillage.

## 4. Conséquences pour la note de calcul

| Vérification | Avec les résultats de Robot |
|---|---|
| Déplacement entre étages (art. 8.4 b) | Le déplacement relatif affiché se compare directement à 0,007 h (classe I) ou 0,010 h (classes II et III) |
| Déplacement total Δg ≤ 0,004 H (éq. 8.4) | La valeur affichée divisée par K (voir ci-dessous) |
| Indice de stabilité θ (art. 8.2.3) | θ = W·δ / (V·h), avec δ le déplacement relatif affiché et V l'effort tranchant réduit de l'étage |

**Le cas du déplacement total.** Contrairement à l'équation 8.3, l'équation 8.4 ne fait pas intervenir K. En lecture littérale, le déplacement total s'évalue, comme Δel, sous les actions de calcul réduites : c'est la valeur affichée par Robot divisée par K. La comparer telle quelle à 0,004 H reste admissible, mais revient à durcir la vérification d'un facteur K.

L'erreur inverse, multiplier une seconde fois par K, ne met pas l'ouvrage en danger : elle surestime les déplacements entre étages et θ dans le rapport K, soit 2 à 5 pour un portique en béton armé. Mais elle conduit à déclarer non conformes des structures qui le sont, et à les rigidifier sans raison.

## 5. Vérifier sur son propre modèle

Le comportement décrit ici a été constaté sur Robot 2026. Le contrôle sur un autre modèle ou une autre version prend deux minutes :

1. noter le déplacement d'un nœud au sommet et l'effort tranchant à la base pour le cas sismique ;
2. ouvrir les paramètres du cas, remplacer K par 1, puis recalculer ;
3. comparer : l'effort à la base doit être multiplié par K, ce qui confirme que la modification est prise en compte. Si le déplacement ne change pas, Robot affiche déjà K·Δel.

## Conclusion

Dans Robot, pour un cas sismique RPS 2011 :

- les **efforts** sont réduits par K ;
- les **déplacements** ne le sont pas : ils valent déjà K·Δel et se comparent directement à la limite des déplacements entre étages ; pour le déplacement total, dont la formule ne contient pas K, ils se divisent par K en lecture littérale.

Cet essai complète la démarche générale décrite dans [Analyse sismique RPS 2000 (version 2011) dans Robot : réglages et vérifications](/blog/rps-2000-robot-analyse-sismique/).
