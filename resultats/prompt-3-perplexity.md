# Prompt 3 : analyse des jeux ADEME et Ecolab

- Outil : Perplexity
- Date : 16/12/2026
- Source : transcription en Markdown du PDF `Resultats-de-l-analyse-jeux-ADEME-et-Ecolab.pdf` (7 pages). Le PDF d'origine n'est pas dans ce dépôt. Les graphiques g1 à g5 (PNG) ne sont pas inclus.
- Fichiers associés : `tableau_joint_99_departements.csv` et `carte_datawrapper.csv` (même dossier).
- Statut : résultat brut de l'IA. Contrôlé par ChatGPT (voir `prompt-4-chatgpt.md`) : les calculs sont reproduits, mais les verdicts de H1 et H2 sont à nuancer et deux affirmations sont fausses (voir la dernière section).

---

Le DMA national baisse de 6,2 % entre 2009 et 2023. Les départements les plus couverts par la TI ont des niveaux plus bas, mais l'association statistique est faible. Elle ne prouve donc pas un effet de la TI.

Tous les chiffres viennent du fichier, calculés en Python (pandas, scipy). L'équivalent Excel est donné à chaque étape.

## Base de calcul (jointure)

Les départements communs aux deux onglets, avec une population 2021 renseignée et des valeurs kg/hab en 2009 et 2023, sont au nombre de 99. Ce sont les 101 départements du DMA, sans Guyane (973) ni Mayotte (976). Cette base couvre toutes les analyses de TI.

Excel : `=RECHERCHEX(code; 'Tarification incitative'!B:B; 'Tarification incitative'!D:D)`, sans convertir les codes en nombres.

## 1. Tendance nationale

Formule Excel, par année : `=SOMME.SI(Année; a; Tonnage)*1000 / SOMME.SI(Année; a; Population)`.

| Année | Départements | Tonnage (t) | Population | kg/hab/an |
|---|---|---|---|---|
| 2009 | 100 | 34 378 311 | 64 304 500 | 534,62 |
| 2011 | 100 | 34 664 929 | 64 933 400 | 533,85 |
| 2013 | 100 | 34 050 737 | 65 564 756 | 519,35 |
| 2015 | 101 | 34 200 129 | 66 402 925 | 515,04 |
| 2017 | 101 | 35 157 104 | 66 780 857 | 526,45 |
| 2019 | 100 | 35 167 572 | 66 988 854 | 524,98 |
| 2021 | 99 | 36 607 871 | 67 121 434 | 545,40 |
| 2023 | 99 | 33 994 600 | 67 800 284 | 501,39 |

Variation 2009-2023 : `=501,39/534,62-1` = −6,2 %. Sur les 99 départements présents toutes les années, la baisse est de −6,3 % (535,04 à 501,39 kg/hab). Les deux calculs sont très proches.

- Constat : la baisse n'est pas régulière. Le niveau remonte en 2017 et 2021, puis chute en 2023.
- Suggère : le pic de 2021 suivi du repli de 2023 indique des facteurs communs à tout le territoire. Les données ne permettent pas de les identifier.
- Prudence : le nombre de départements varie (99 à 101) et le niveau 2009 inclut Mayotte et la Guyane. La population à périmètre constant pour 2009 avec Mayotte n'est pas disponible.

## 2. Disparités départementales en 2023

Excel : `=MOYENNE()`, `=MEDIANE()`, `=MIN()`, `=MAX()`, `=ECARTYPE.STANDARD()` (écart-type de l'échantillon, n−1) sur la colonne kg/hab 2023.

| Indicateur | Valeur (kg/hab/an) |
|---|---|
| Départements | 99 |
| Moyenne simple | 519,38 |
| Médiane | 511,94 |
| Minimum | 349,74 (Hauts-de-Seine) |
| Maximum | 811,64 (Landes) |
| Écart-type (n−1) | 76,60 (76,21 avec `ECARTYPE.PEARSON`) |

La moyenne simple (519,38) diffère du national pondéré (501,39) parce que les gros départements pèsent plus dans le calcul pondéré.

| Rang | 10 plus producteurs | kg/hab | 10 moins producteurs | kg/hab |
|---|---|---|---|---|
| 1 | Landes | 811,64 | Hauts-de-Seine | 349,74 |
| 2 | Côtes-d'Armor | 685,92 | Val-de-Marne | 369,53 |
| 3 | Alpes-de-Haute-Provence | 678,66 | Rhône | 370,45 |
| 4 | Var | 669,20 | Yvelines | 401,17 |
| 5 | Finistère | 652,63 | Bas-Rhin | 406,33 |
| 6 | Alpes-Maritimes | 646,93 | Doubs | 408,80 |
| 7 | Corse-du-Sud | 634,88 | Meurthe-et-Moselle | 414,62 |
| 8 | Pyrénées-Orientales | 626,11 | Seine-Saint-Denis | 416,31 |
| 9 | Charente-Maritime | 625,87 | Maine-et-Loire | 416,84 |
| 10 | Ariège | 625,66 | Paris | 421,04 |

- Constat : l'écart entre extrêmes est de 462 kg/hab. Les Landes dépassent de 126 kg/hab le deuxième.
- Suggère : le profil des plus producteurs (littoral, tourisme, Corse) est un constat visuel, pas un résultat mesuré. Le jeu ne contient aucune variable de tourisme.
- Prudence : le tonnage est rapporté à la population résidente. Impossible de dire si l'écart vient de comportements ou de populations saisonnières. Doubs et Bas-Rhin figurent parmi les plus faibles et sont aussi des départements à TI forte ou moyenne.

## 3. Couverture TI

Part TI = habitants en TI / population 2021 SINOE. Excel : `=D2/E2`. Départements à 0 % : `=NB.SI(part;0)`.

Départements à 0 % : 47 sur 99. Les 52 autres ont une part supérieure à 0.

Part nationale : 5 879 701 / 67 121 434 = 8,76 % (somme des habitants en TI sur somme des populations des 99 départements). Moyenne simple des parts départementales : 10,4 %.

| Rang | Département | Habitants en TI | Part |
|---|---|---|---|
| 1 | Haute-Saône | 175 334 | 74,8 % |
| 2 | Doubs | 367 459 | 67,2 % |
| 3 | Vendée | 455 665 | 65,1 % |
| 4 | Corrèze | 152 370 | 63,5 % |
| 5 | Territoire de Belfort | 71 765 | 51,4 % |
| 6 | Hautes-Pyrénées | 110 501 | 47,8 % |
| 7 | Bas-Rhin | 434 220 | 37,7 % |
| 8 | Ille-et-Vilaine | 407 952 | 37,1 % |
| 9 | Ain | 227 669 | 34,3 % |
| 10 | Maine-et-Loire | 265 402 | 32,2 % |

- Constat : plus de la moitié des départements (47) n'ont aucun habitant recensé en TI.
- Suggère : la TI est concentrée dans quelques départements.
- Prudence : le zéro est posé par hypothèse (indicateur en cours de revue). Le dénominateur est la population 2021, alors que les habitants en TI datent de 2020.

## 4. Comparaison des 4 groupes

Groupes : 0 % exactement ; supérieur à 0 et inférieur à 20 % ; de 20 % à 50 % inclus ; supérieur à 50 %. Excel : `=SI(p=0;"0 %";SI(p<0,2;"<20 %";SI(p<=0,5;"20-50 %";">50 %")))`, puis `=MOYENNE.SI()` par groupe. L'évolution moyenne est la moyenne des variations départementales en %.

| Groupe | Départements | kg/hab 2009 | kg/hab 2019 | kg/hab 2021 | kg/hab 2023 | Évolution moyenne 2009-2023 |
|---|---|---|---|---|---|---|
| 0 % | 47 | 543,45 | 557,27 | 576,84 | 534,93 | −1,4 % |
| Moins de 20 % | 29 | 551,04 | 551,66 | 572,96 | 523,10 | −5,0 % |
| 20 à 50 % | 18 | 508,21 | 494,13 | 514,35 | 476,79 | −6,1 % |
| Plus de 50 % | 5 | 532,46 | 509,86 | 554,56 | 504,99 | −5,0 % |
| Total | 99 | | | | | |

Les effectifs additionnés font 47 + 29 + 18 + 5 = 99, ce qui correspond au nombre de départements joints.

- Constat : en 2023, les départements sans TI produisent 534,93 kg/hab, contre 476,79 pour ceux de 20 à 50 % (écart de 58 kg). L'évolution moyenne est de −1,4 % sans TI, contre −5,0 à −6,1 % avec TI.
- Suggère : un effet possible de la TI, ou un effet de profil des départements qui l'adoptent.
- Prudence : le groupe supérieur à 50 % n'a que 5 départements, et sa médiane d'évolution est de −1,3 %, très différente de sa moyenne. Le groupe 20-50 % avait déjà un niveau plus bas en 2009 (508 contre 543). Le test de H3 est détaillé au point 9.

## 5. Corrélations

Excel : `=COEFFICIENT.CORRELATION(part;kg)`, `=COEFFICIENT.DETERMINATION(kg;part)`, `=PENTE()`, `=ORDONNEE.ORIGINE()`. Pour Spearman : `=RANG.MOYEN()` sur chaque colonne, puis la corrélation des rangs.

| Relation (n = 99) | Pearson | p-value | Spearman | p-value | R² |
|---|---|---|---|---|---|
| Part TI et kg/hab 2021 | −0,206 | 0,041 | −0,239 | 0,017 | 0,042 |
| Part TI et évolution 2009-2023 | −0,186 | 0,066 | −0,246 | 0,014 | 0,034 |

- Droite 2021 : kg/hab = 573,6 − 99,8 × part (part exprimée de 0 à 1). Un département passant de 0 à 100 % de couverture serait associé à environ 100 kg/hab en moins, mais c'est une extrapolation hors du domaine observé.
- Droite évolution : évolution en % = −2,6 − 8,6 × part.
- Robustesse : sans les Landes (valeur extrême), Pearson 2021 = −0,198 (p = 0,050) et Spearman = −0,227 (p = 0,025). Le résultat est stable.
- Sur les 52 départements avec TI uniquement, la corrélation avec l'évolution 2009-2023 est de −0,069 (Pearson, p = 0,62) et de −0,028 (Spearman). Elle n'est plus significative. L'effet global vient surtout de la comparaison entre départements avec et sans TI.

- Constat : la corrélation est négative et faible. La part en TI explique de 3 à 4 % de la variance.
- Suggère : une association modeste dans le sens attendu par la politique publique.
- Prudence : corrélation n'est pas causalité. Les p-values supposent un échantillon aléatoire, ce qui n'est pas le cas ici. Les 99 départements sont la population entière.

## 6. Composition en 2019 (onglet par type)

Part = tonnage du type / somme des 6 types hors gravats (07B), par groupe TI (somme des tonnages du groupe). Les totaux par groupe sont de 16 095 805 t (0 %), 12 472 243 t (moins de 20 %), 5 540 794 t (20-50 %) et 951 124 t (plus de 50 %). Leur somme est de 35 059 966 t, soit exactement le tonnage DMA 2019 des 99 départements.

| Groupe | Ordures ménagères résiduelles | Recyclables | Déchets verts et biodéchets | Encombrants |
|---|---|---|---|---|
| 0 % | 54,0 % | 18,9 % | 12,3 % | 13,1 % |
| Moins de 20 % | 43,0 % | 23,6 % | 18,0 % | 13,6 % |
| 20 à 50 % | 39,4 % | 28,1 % | 15,8 % | 14,4 % |
| Plus de 50 % | 33,0 % | 31,3 % | 19,4 % | 13,8 % |

- Constat : la part des OMR décroît de 54,0 % à 33,0 %, et celle des recyclables croît de 18,9 % à 31,3 %. La part des encombrants varie peu (13,1 % à 14,4 %).
- Suggère : la TI est associée à un meilleur tri, avec moins de résiduel. C'est cohérent avec un report de flux vers le recyclage, non avec un report vers les encombrants.
- Prudence : ce sont des parts, pas des kg/hab. Un groupe peut avoir une part d'OMR plus faible sans produire moins de déchets. La TI date de 2020, alors que la composition est de 2019. Les moyennes simples par département donnent le même ordre (OMR de 49,0 % à 34,8 % ; recyclables de 21,7 % à 30,0 %).

## 7. Carte

Le fichier `carte_datawrapper.csv` contient 99 lignes avec les colonnes Code département, Département, part_TI_pct (en %, 2 décimales) et kg_hab_2021. Les codes restent en texte, avec 2A et 2B pour la Corse.

Réglages Datawrapper : carte choroplèthe, France (départements), clé de jointure = code département, colonne à afficher = part_TI_pct ou kg_hab_2021. Guyane et Mayotte ne sont pas dans le fichier. Il faut les indiquer « sans donnée » dans la légende. La table complète de jointure est fournie dans `tableau_joint_99_departements.csv`.

## 8. Interprétation transversale

- Constat : la baisse nationale est de 6,2 %, et elle est plus marquée dans les départements avec TI (de −5,0 à −6,1 %, contre −1,4 % sans TI).
- Suggère : la TI pourrait contribuer à la baisse, avec un tri plus fort.
- Prudence : la couverture n'est mesurée qu'en 2020, une part de zéros est par hypothèse, les niveaux de départ diffèrent, et ni la ruralité ni le tourisme ne sont contrôlés.

## 9. Verdict sur les hypothèses

| Hypothèse | Test | Verdict |
|---|---|---|
| H1 : les départements à forte couverture TI ont moins de kg/hab en 2023 que ceux sans TI | 476,79 (20-50 %) et 504,99 (plus de 50 %) contre 534,93 (0 %) | Confirmée en moyenne descriptive. La corrélation est faible (−0,21) et le groupe supérieur à 50 % ne compte que 5 départements. |
| H2 : la baisse 2009-2023 est plus forte avec TI | −5,0 à −6,1 % contre −1,4 % ; corrélation −0,19 (Pearson) ou −0,25 (Spearman) | Confirmée de façon nuancée. La médiane du groupe supérieur à 50 % (−1,3 %) et l'absence de lien dans les 52 départements avec TI empêchent de généraliser. |
| H3 : une part de l'écart reflète un niveau initial différent | kg/hab 2009 : 543,45 (0 %), 551,04, 508,21, 532,46 ; corrélation part TI et niveau 2009 : −0,12 (Spearman −0,09, non significative) | Partiellement confirmée. Le groupe 20-50 % était déjà plus bas en 2009 (508 contre 543). |

Test complémentaire de H3 (régression de l'évolution sur la part TI, avec le niveau 2009 en contrôle, moindres carrés ordinaires) : coefficient de la part = −9,3 points de pourcentage, erreur standard 4,7 (t = −2,0). Le coefficient du niveau 2009 est de −0,013 (t = −1,2). L'effet de la TI reste de même signe après contrôle, mais l'incertitude est grande.

Aucune de ces hypothèses ne permet de conclure à une causalité.

## Récapitulatif des chiffres clés

| Indicateur | Valeur | Année | Source |
|---|---|---|---|
| DMA national pondéré | 501,39 kg/hab/an | 2023 | ADEME (SINOE) |
| Variation nationale | −6,2 % | 2009-2023 | ADEME (SINOE) |
| Moyenne et médiane départementales | 519,38 et 511,94 kg/hab | 2023 | ADEME (SINOE) |
| Écart-type (n−1) | 76,60 kg/hab | 2023 | ADEME (SINOE) |
| Départements à 0 % de TI | 47 sur 99 | 01/01/2020 | Ecolab |
| Part nationale en TI | 8,76 % | 01/01/2020 | Ecolab, SINOE |
| Pearson part TI et kg/hab 2021 | −0,206 (R² = 0,042) | 2020-2021 | Ecolab, ADEME |
| Spearman part TI et kg/hab 2021 | −0,239 | 2020-2021 | Ecolab, ADEME |
| Part des OMR, groupe 0 % contre plus de 50 % | 54,0 % contre 33,0 % | 2019 | ADEME (SINOE) |

## Auto-contrôle

Cohérences vérifiées :

- Les effectifs des 4 groupes totalisent 99, soit le nombre de départements joints.
- La somme des tonnages par type, gravats exclus, égale le tonnage DMA 2019 des 99 départements (35 059 965,66 t).
- Le fichier de carte compte 99 lignes, comme la table de jointure.

Calculs sur lesquels l'IA est moins sûre :

- La comparaison des moyennes est faite en moyenne simple des départements, pas pondérée par la population. Le pondéré donnerait d'autres valeurs. Il n'a pas été calculé par groupe.
- Les p-values sont indicatives, car il ne s'agit pas d'un échantillon aléatoire.
- Le choix de la borne « 20 % inclus dans le groupe 20-50 % » est conventionnel. Aucun département ne se situe pile à 20 % ou 50 %. La borne minimale du groupe 20-50 % est de 20,5 % et le maximum du groupe moins de 20 % est de 13,2 %.

À revérifier dans Excel :

- Les moyennes de groupes (`MOYENNE.SI`), les deux coefficients de corrélation et les rangs de Spearman.
- Le choix de `ECARTYPE.STANDARD` (76,60) ou `ECARTYPE.PEARSON` (76,21) selon ce qui est annoncé à l'oral.
- Le comptage des 47 zéros, qui dépend de l'hypothèse de l'onglet TI.
- La régression multiple (H3), à refaire avec `DROITEREG` pour la présenter.

---

## Points à vérifier avant usage (relevés après relecture, mis à jour après l'audit de ChatGPT)

Tous les chiffres ci-dessus ont été recalculés à partir de `tableau_joint_99_departements.csv` et, indépendamment, par ChatGPT à partir du fichier Excel brut (`prompt-4-chatgpt.md`) : moyennes de groupes, corrélations, régression, classements et écart-types sont identiques. Les valeurs qui reposent sur les fichiers sources (tonnages et populations nationaux, composition 2019) ont été reproduites par ChatGPT.

1. La moyenne simple des évolutions 2009-2023 des 99 départements est de −3,5 % (−3,49 %), alors que le −6,2 % national est pondéré par la population. Ne pas comparer les deux dans la même phrase. (Une version précédente de cette note donnait −3,6 %, qui est le rapport des moyennes 2023 et 2009 : erreur corrigée.)
2. Le groupe de plus de 50 % (5 départements) a une évolution moyenne de −5,0 % mais une médiane de −1,3 %. Le Doubs (−22 %) tire la moyenne : sans lui, la moyenne du groupe est de −0,64 %.
3. H3 : la corrélation entre la part de TI et le niveau 2009 n'est pas significative (Spearman −0,09, p = 0,37). « Faiblement étayée » serait plus juste que « partiellement confirmée ».
4. H1 : le Pearson 2021 est de −0,21 (R² = 4 %) et le groupe de plus de 50 % n'a que 5 départements. Selon ChatGPT, en moyenne pondérée par la population, le groupe de plus de 50 % a 502,77 kg/hab en 2023 contre 499,71 pour le groupe à 0 %, et sa médiane est plus élevée. Ce calcul est à recontrôler dans Excel. Formuler « tendance en moyenne simple, non confirmée en moyenne pondérée, association faible ».
5. Les 58 zéros de l'onglet TI du prompt 2 se décomposent en 47 départements à 0 % et 11 lignes sans population (9 territoires, Guyane et Mayotte). Cela confirme que Mayotte n'a pas de population 2021 dans l'onglet TI, contrairement à ce que disait le résultat du prompt 2.
6. Les graphiques g1 à g5 sont à retélécharger depuis Perplexity.
7. Erreur de Perplexity (section 1, Prudence) : le niveau 2009 n'inclut pas Mayotte, absente en 2009. Il inclut seulement la Guyane. Le ratio national n'est pas affecté.
8. Erreur de Perplexity (section 3, Constat) : « plus de la moitié des départements (47) » est faux, 47 sur 99 font 47,5 %. Écrire « près de la moitié ».
9. Section 6 : la somme des tonnages par type n'est pas « exactement » égale au tonnage DMA 2019 (35 059 965,67 t contre 35 059 965,66 t). L'écart est négligeable.
