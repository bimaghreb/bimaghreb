---
title: "Analyse sismique RPS 2000 (version 2011) dans Robot : réglages et vérifications"
titre_court: "Analyse sismique RPS 2011 dans Robot : guide pratique"
description: "Analyse sismique RPS 2011 dans Robot : les réglages du calcul, puis les cinq vérifications du règlement, de l'effort à la base à la torsion."
date: 2026-12-07 09:00:00 +0100
---

Robot Structural Analysis intègre le règlement parasismique marocain : le RPS 2000 et sa version 2011 figurent dans sa liste de normes sismiques. Lancer une analyse modale spectrale prend quelques minutes. La justification se joue après : un coefficient ψ mal reporté, un effort tranchant lu au mauvais niveau ou un déplacement multiplié deux fois par K suffit à fausser une note de calcul.

Cet article suit l'ordre du calcul (masses, modes, cas sismique, combinaisons), puis détaille les cinq vérifications que le RPS 2011 impose et que l'ingénieur doit conduire lui-même. Chaque règle renvoie à son article.

Si le modèle provient de Revit, il doit être sain avant tout calcul sismique : un nœud déconnecté fausse les modes propres. Les contrôles utiles sont décrits dans [Modèle analytique Revit : les nœuds déconnectés](/blog/controle-modele-analytique-revit/).

## 1. Masses sismiques : W = G + ψQ

Le poids sismique vaut W = G + ψQ (art. 6.2.1.3, éq. 6.2). Le coefficient ψ dépend de l'usage du bâtiment (tableau 6.1) :

| Usage | ψ |
|---|---|
| Habitation, bureaux | 0,20 |
| Utilisation périodique par le public : salles d'exposition, salles de fêtes | 0,30 |
| Restaurants, salles de classe | 0,40 |
| Charges de longue durée : entrepôts, bibliothèques, silos | 1,00 |

Dans Robot, les charges deviennent des masses par la conversion des cas de l'analyse modale : G avec le coefficient 1, Q avec le coefficient ψ.

**Point de contrôle :** le ψ des masses doit être celui des combinaisons. Deux valeurs différentes constituent une incohérence fréquente.

## 2. Analyse modale : nombre de modes et combinaison

Le RPS exige au moins **quatre modes** pour un modèle spatial et trois pour un modèle plan (art. 6.4.3.1). Il convient d'en retenir assez pour mobiliser l'essentiel de la masse dans chaque direction. Le seuil courant de 90 % de masse n'est pas une exigence du RPS, mais il évite d'écarter un mode important.

Pour combiner les réponses modales, le RPS cite la combinaison quadratique (racine carrée de la somme des carrés). Robot propose aussi la combinaison CQC, plus juste lorsque deux modes ont des périodes voisines.

## 3. Cas sismique RPS 2011 : les paramètres à saisir

Le cas sismique se définit avec quatre données du règlement :

- **les zones** d'accélération Za et de vitesse Zv de la commune (cartes de zonage, art. 5.2.2) ;
- **le site**, selon la nature du sol (tableau 5.2) ;
- **la classe** du bâtiment, qui fixe le coefficient de priorité I (tableau 3.1) ;
- **le facteur de comportement K**, fonction du système de contreventement et du niveau de ductilité (tableaux 3.2 et 3.3).

Le séisme se calcule **séparément suivant chaque direction principale** : un cas suivant X, un cas suivant Y. Le RPS admet que ces deux calculs distincts suffisent (art. 6.1).

## 4. Combinaisons accidentelles

La combinaison réglementaire est G + E + 0,3N + ψQ (art. 7.1, éq. 7.1). Hors neige, avec deux directions calculées séparément, elle donne quatre combinaisons :

- G + ψQ + Ex et G + ψQ − Ex ;
- G + ψQ + Ey et G + ψQ − Ey.

Tous les cas de charges permanentes entrent dans chaque combinaison, y compris les charges linéaires saisies dans un cas à part.

## 5. Les cinq vérifications du RPS 2011

### 5.1 Effort tranchant à la base

L'effort sismique retenu ne doit pas être inférieur à **0,90 fois** celui de la méthode statique équivalente (art. 6.4.1 b). Celle-ci donne F = υ·S·D·I·W / K (art. 6.2.1.3, éq. 6.1). Si l'analyse modale donne moins, les efforts sont majorés dans le rapport 0,90 F / V modal.

**Piège courant :** l'effort à comparer est l'effort tranchant **à la base**, lu au niveau le plus bas de la table des étages de Robot, et non la somme des efforts tranchants de tous les étages.

### 5.2 Déplacements entre étages

Le RPS limite K·Δel à 0,007 h pour les bâtiments de classe I et à 0,010 h pour la classe II (art. 8.4 b, éq. 8.3).

Le texte ne cite pas la classe III, qui regroupe pourtant les bâtiments courants : habitation, bureaux, commerce (art. 3.1.1.3). L'explication est historique. Le RPS 2000 ne comptait que deux classes, et sa classe II était celle des bâtiments courants. La version 2011 a scindé cette classe en deux, classe II (grand public) et classe III (bâtiments ordinaires), sans modifier l'article 8.4. La limite de 0,010 h, fixée en 2000 pour les bâtiments courants, reste donc la lecture cohérente pour la classe III.

Le point délicat est le facteur K. Robot divise les efforts sismiques par K, mais il affiche des déplacements **non réduits** : ils valent déjà K·Δel et se comparent directement à la limite, sans nouvelle multiplication. L'essai qui le démontre, et la façon de le vérifier sur son propre modèle, sont détaillés dans [Déplacements sismiques dans Robot : faut-il les multiplier par K ?](/blog/deplacements-sismiques-robot-coefficient-k/).

### 5.3 Déplacement latéral total

Le déplacement latéral total est limité à 0,004 H, H étant la hauteur totale du bâtiment (éq. 8.4). Il se lit dans la table des étages : c'est le plus grand déplacement d'un nœud, torsion comprise, et non la somme des déplacements relatifs des étages, qui peut être plus faible.

Contrairement à l'équation 8.3, l'équation 8.4 ne fait pas intervenir K. En lecture littérale, le déplacement total s'évalue, comme Δel, sous les actions de calcul réduites : c'est la valeur affichée par Robot divisée par K. La comparer telle quelle à 0,004 H reste admissible, mais revient à durcir la vérification d'un facteur K.

### 5.4 Indice de stabilité θ

À chaque étage, θ = K·W·Δel / (V·h) (art. 8.2.3, éq. 8.1), avec W le poids au-dessus de l'étage et V l'effort tranchant de l'étage. Avec les résultats de Robot, K·Δel est le déplacement relatif affiché et V l'effort tranchant réduit : θ = W·δ / (V·h), sans multiplier une seconde fois par K.

- θ ≤ 0,10 : stabilité satisfaite ;
- 0,10 < θ ≤ 0,20 : l'effet du second ordre doit être pris en compte ;
- θ > 0,20 : stabilité non satisfaite.

### 5.5 Torsion : excentricités e1 et e2

À chaque niveau, la force sismique est décalée de e1 = 0,5e + 0,05L dans un sens, puis de e2 = 0,05L dans l'autre (art. 6.5, éq. 6.10). L'excentricité e est la distance entre le centre des masses et le centre de rigidité, perpendiculairement à la direction du séisme ; L est la dimension du plancher dans cette même direction.

La table des étages de Robot donne les coordonnées des deux centres à chaque niveau : e s'en déduit directement. Saisir 0,05L comme excentricité réelle est une erreur fréquente : la part accidentelle est alors comptée deux fois.

## Avant de signer la note de calcul

Robot conduit le calcul ; la conformité au RPS reste à démontrer. Cinq contrôles suffisent à écarter les erreurs les plus fréquentes :

- le même ψ dans les masses et dans les combinaisons ;
- l'effort tranchant à la base, au moins égal à 0,90 fois l'effort statique ;
- les déplacements de Robot pris tels quels entre étages (ils incluent déjà K), et divisés par K pour le déplacement total (lecture littérale de l'éq. 8.4) ;
- l'indice θ calculé avec le déplacement de Robot et l'effort tranchant réduit ;
- l'excentricité tirée des coordonnées des centres de masse et de rigidité.
