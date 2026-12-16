# Prompt 4 : contre-vérification par ChatGPT

- Outil : ChatGPT (avec accès au dépôt GitHub en lecture)
- Date : 16/12/2026
- Objet : audit statistique de l'analyse de Perplexity (`resultats/prompt-3-perplexity.md`)
- Source : transcription du texte de la réponse de ChatGPT, collé par l'étudiant. Les petits graphiques d'illustration de la réponse ne sont pas repris ; leurs valeurs sont dans les tableaux.
- Statut : résultat brut de l'IA. Les calculs pondérés par la population (section 5, H1 et H2) sont à recalculer dans Excel avant usage.

---

## 1. Synthèse du contrôle

ChatGPT indique avoir accédé à tous les fichiers demandés, dont `Donnees-dechets-preparees.xlsx`, sans recourir aux CSV bruts. Les recalculs ont été faits en Python (pandas, SciPy) avant de lire les résultats annoncés, et les deux CSV de résultats ont été contrôlés ligne par ligne.

- Reproductibilité des 8 familles de calculs : 8/8, aux arrondis près.
- Fiabilité des interprétations : à nuancer. Plusieurs conclusions sont sensibles aux choix statistiques.
- Constat principal : les calculs de Perplexity sont globalement corrects. Le risque pour la soutenance est dans la portée des conclusions, pas dans des chiffres inventés.
- Contre-résultat signalé : en moyenne pondérée par la population, le groupe de plus de 50 % de TI a davantage de DMA par habitant en 2023 que le groupe à 0 %. H1 doit être nuancée.

## 2. Tableau des vérifications chiffrées

### A. Indicateurs nationaux et départementaux

| Chiffre contrôlé | Annoncé | Recalculé | Verdict |
|---|---|---|---|
| DMA national pondéré 2009 | 534,62 | 534,6175 kg/hab | Exact |
| DMA national pondéré 2023 | 501,39 | 501,3932 kg/hab | Exact |
| Variation nationale 2009-2023 | −6,2 % | −6,2146 % | Exact |
| Variation à périmètre constant | −6,3 % | −6,2879 % | Exact |
| Moyenne départementale 2023 | 519,38 | 519,3795 | Exact |
| Médiane départementale 2023 | 511,94 | 511,94 | Exact |
| Écart-type 2023, n−1 | 76,60 | 76,5995 | Exact |
| Écart-type 2023, n | 76,21 | 76,2116 | Exact |
| Minimum 2023 | 349,74 | 349,74 (Hauts-de-Seine) | Exact |
| Maximum 2023 | 811,64 | 811,64 (Landes) | Exact |

Les huit valeurs nationales de la série 2009-2023 sont aussi correctes. Variation absolue : −33,22 kg/hab ; relative : −6,21 %.

Formules :

\[ DMA_t=\frac{1000\sum_i T_{i,t}}{\sum_i P_{i,t}} \]

Pour 2009 : 34 378 311,04 × 1000 / 64 304 500 = 534,6175. Pour 2023 : 33 994 600,20 × 1000 / 67 800 284 = 501,3932. La moyenne et la médiane départementales sont non pondérées.

### B. Couverture de la tarification incitative

| Chiffre contrôlé | Annoncé | Recalculé | Verdict |
|---|---|---|---|
| Départements à 0 % sur la base jointe | 47 | 47 | Exact |
| Départements à TI positive | 52 | 52 | Exact |
| Habitants recensés en TI | 5 879 701 | 5 879 701 | Exact |
| Population de référence 2021 | 67 121 434 | 67 121 434 | Exact |
| Part nationale pondérée | 8,76 % | 8,7598 % | Exact |
| Moyenne simple des parts TI | 10,4 % | 10,4172 % | Exact |
| Départements joints | 99 | 99 | Exact |

Effectifs : 0 % : 47 ; 0 à 20 % : 29 ; 20 à 50 % : 18 ; plus de 50 % : 5. Attention : les 8,76 % sont une estimation, car le numérateur date de 2020 et le dénominateur de 2021.

### C. Comparaison des quatre groupes

| Groupe TI | Effectif | DMA 2023 annoncé | DMA 2023 recalculé | Évolution annoncée | Évolution recalculée | Verdict |
|---|---|---|---|---|---|---|
| 0 % | 47 | 534,93 | 534,9257 | −1,4 % | −1,4285 % | Exact |
| Moins de 20 % | 29 | 523,10 | 523,1021 | −5,0 % | −4,9572 % | Exact |
| 20 à 50 % | 18 | 476,79 | 476,7872 | −6,1 % | −6,0854 % | Exact |
| Plus de 50 % | 5 | 504,99 | 504,9860 | −5,0 % | −5,0032 % | Exact |

Les moyennes par groupe pour 2009, 2019 et 2021 correspondent aussi. L'évolution de groupe est la moyenne des variations individuelles, pas la variation du DMA national pondéré.

### D. Corrélations

| Relation | Coefficient | Annoncé | Recalculé | Verdict |
|---|---|---|---|---|
| TI et DMA 2021 | Pearson | −0,206 | −0,206140 | Exact |
| TI et DMA 2021 | Spearman | −0,239 | −0,238692 | Exact |
| TI et évolution 2009-2023 en % | Pearson | −0,186 | −0,185696 | Exact |
| TI et évolution 2009-2023 en % | Spearman | −0,246 | −0,245590 | Exact |

Les R² et les p-values annoncés sont reproductibles. Si l'évolution est exprimée en kg/hab au lieu du pourcentage : Pearson = −0,178 et Spearman = −0,241. Il faut préciser l'unité.

### E. Composition des déchets en 2019, hors gravats

| Type de déchet | 0 % annoncé | 0 % recalculé | Plus de 50 % annoncé | Plus de 50 % recalculé | Verdict |
|---|---|---|---|---|---|
| Ordures ménagères résiduelles | 54,0 % | 53,99 % | 33,0 % | 33,01 % | Exact |
| Matériaux recyclables | 18,9 % | 18,89 % | 31,3 % | 31,26 % | Exact |
| Déchets verts et biodéchets | 12,3 % | 12,29 % | 19,4 % | 19,43 % | Exact |
| Encombrants | 13,1 % | 13,08 % | 13,8 % | 13,80 % | Exact |
| Déchets dangereux | non affiché | 1,28 % | non affiché | 2,38 % | Complément |
| Autres | non affiché | 0,47 % | non affiché | 0,12 % | Complément |

Le total recalculé est de 35 059 965,66934 t, contre 35 059 965,66 t dans l'onglet DMA par département. L'écart est inférieur à 10 kg sur plus de 35 millions de tonnes : négligeable, mais l'égalité n'est pas littéralement exacte comme l'affirme Perplexity.

## 3. Vérification de la jointure et des fichiers CSV

### 3.1 Périmètre

Les données brutes contiennent 800 lignes (DMA par département), 110 lignes (Tarification incitative) et 4 181 lignes (DMA par type). Aucun doublon sur les clés. La jointure se fait sur les codes départementaux en texte, pas sur les noms.

### 3.2 Les 11 territoires exclus

| Code | Territoire | Motif d'exclusion |
|---|---|---|
| 973 | Guyane | DMA pour certaines années, mais pas de population 2021 ni de DMA 2023 |
| 975 | Saint-Pierre-et-Miquelon | Absent des données DMA |
| 976 | Mayotte | DMA en 2015 et 2017 seulement, pas de population 2021 |
| 977 | Saint-Barthélemy | Absent des données DMA |
| 978 | Saint-Martin | Absent des données DMA |
| 981 | Île des Faisans | Absent des données DMA |
| 984 | Terres australes et antarctiques françaises | Absent des données DMA |
| 986 | Wallis-et-Futuna | Absent des données DMA |
| 987 | Polynésie française | Absent des données DMA |
| 988 | Nouvelle-Calédonie | Absent des données DMA |
| 989 | La Passion-Clipperton | Absent des données DMA |

Ces 11 lignes ont toutes 0 habitant recensé en TI et aucune population 2021. Un zéro au numérateur sans dénominateur n'est pas un taux de 0 %. Cela explique l'écart entre les 58 lignes à zéro de l'onglet TI et les 47 départements à 0 %.

### 3.3 Cohérence du périmètre dans le temps

| Année | Départements disponibles | Absents parmi les 101 |
|---|---|---|
| 2009 | 100 | Mayotte |
| 2011 | 100 | Mayotte |
| 2013 | 100 | Mayotte |
| 2015 | 101 | Aucun |
| 2017 | 101 | Aucun |
| 2019 | 100 | Mayotte |
| 2021 | 99 | Guyane, Mayotte |
| 2023 | 99 | Guyane, Mayotte |

Erreur factuelle de Perplexity : le texte affirme que le niveau 2009 inclut Mayotte et la Guyane. Seule la Guyane est incluse. Cela n'affecte pas le ratio national. Le −6,29 % à périmètre constant confirme que le changement de périmètre pese très peu (−6,21 % à périmètre variable). Recommandation : utiliser la série des 99 départements pour le graphique d'évolution.

### 3.4 Fichiers CSV

Les deux fichiers (`tableau_joint_99_departements.csv` et `carte_datawrapper.csv`) ont 99 lignes, des codes corrects, aucun doublon, des taux TI corrects à deux décimales, des ratios DMA, groupes et évolutions corrects. Verdict : fiables. Pour la carte, la Guyane et Mayotte doivent apparaître comme « sans données », pas comme 0 % de TI.

## 4. Audit des affirmations

| Affirmation de Perplexity | Type | Statut | Justification | Correction proposée |
|---|---|---|---|---|
| Le DMA national baisse de 6,2 % entre 2009 et 2023 | Fait vérifiable | Confirmée | Calcul pondéré : −6,21 % | Conserver en précisant le périmètre |
| La baisse nationale n'est pas régulière | Fait vérifiable | Confirmée | Plusieurs hausses intermédiaires | Conserver |
| Le pic de 2021 indique des facteurs communs à tout le territoire | Hypothèse | Non vérifiable | La hausse agrégée n'identifie pas ses causes | Le pic pourrait refléter des facteurs conjoncturels communs, non identifiés ici |
| Le niveau de 2009 inclut Mayotte et la Guyane | Fait vérifiable | Fausse | Mayotte est absente en 2009 | Le périmètre de 2009 inclut la Guyane, contrairement à celui de 2023 |
| Les grands départements pèsent davantage dans la moyenne nationale | Fait vérifiable | Confirmée | Calcul national pondéré | Préciser : les départements les plus peuplés |
| Plus de la moitié des départements sont à 0 % de TI | Fait vérifiable | Fausse | 47/99 = 47,47 % | Près de la moitié des départements sont classés à 0 % |
| La TI est concentrée dans certains départements | Interprétation | Confirmée | Taux de couverture très hétérogènes | Disparités territoriales fortes |
| Les départements touristiques produisent davantage de déchets | Hypothèse | Non vérifiable | Aucune variable de fréquentation | Le tourisme est un facteur explicatif possible |
| Les groupes avec TI ont des DMA moyens inférieurs en 2023 | Fait vérifiable | Confirmée | Vrai pour les moyennes simples | Préciser « en moyenne non pondérée » |
| Les groupes avec TI connaissent une baisse moyenne plus forte | Fait vérifiable | Confirmée | Variation moyenne plus négative dans les trois groupes | Parler de groupes définis par la couverture estimée en 2020 |
| La TI explique 3 à 4 % de la variance | Interprétation | Partiellement exacte | R² corrects, mais pas d'explication causale | La régression bivariée rend compte de 3 à 4 % de la variance observée |
| Un département passant de 0 à 100 % de TI serait associé à 100 kg/hab en moins | Interprétation | Partiellement exacte | Pente correcte, mais passage dans le temps non observé | L'écart théorique estimé par la droite est de près de 100 kg/hab, par extrapolation |
| La corrélation reste négative sans les Landes | Fait vérifiable | Confirmée | Pearson −0,198 ; Spearman −0,227 | Signe et ordre de grandeur stables |
| Parmi les départements avec TI, le lien avec l'évolution est presque nul | Fait vérifiable | Confirmée | Pearson −0,069 ; Spearman −0,028 | Souligner l'absence de gradient net |
| Les 99 départements constituent la population entière | Fait vérifiable | Partiellement exacte | Périmètre complet analysable, pas tous les départements | L'étude porte sur les 99 départements disposant des données nécessaires |
| La part des OMR diminue quand la couverture TI augmente | Fait vérifiable | Confirmée | Proportions décroissantes entre groupes | Conserver, préciser l'année 2019 |
| La part des recyclables augmente avec la couverture TI | Fait vérifiable | Confirmée | De 18,89 % à 31,26 % entre groupes extrêmes | Conserver comme constat descriptif |
| La TI est associée à un meilleur tri | Interprétation | Partiellement exacte | Composition compatible, qualité du tri non mesurée | Compatible avec une séparation accrue des flux recyclables |
| Il n'y a pas de report vers les encombrants | Interprétation | Non vérifiable | La stabilité des parts n'identifie pas les transferts | Aucun report ne peut être démontré ou exclu |
| La TI pourrait contribuer à la baisse des DMA | Hypothèse | Non vérifiable | Contribution non isolable | Résultats compatibles avec cette hypothèse, sans la démontrer |
| Les niveaux de départ diffèrent selon les groupes | Fait vérifiable | Confirmée | Moyennes 2009 différentes | Préciser que 2009 n'est pas nécessairement antérieure à l'adoption de la TI |

## 5. Contrôle approfondi des hypothèses

### H1 : les départements à forte couverture TI ont moins de kg/hab en 2023

Verdict de ChatGPT : partiellement confirmée, résultat sensible à la pondération. Calcul complémentaire (moyennes pondérées par la population, non réalisées par Perplexity) :

| Groupe TI | Moyenne simple 2023 | Moyenne pondérée 2023 | Médiane 2023 |
|---|---|---|---|
| 0 % | 534,93 | 499,71 | 518,63 |
| Moins de 20 % | 523,10 | 521,11 | 516,47 |
| 20 à 50 % | 476,79 | 466,27 | 473,22 |
| Plus de 50 % | 504,99 | 502,77 | 537,67 |

- Moyenne simple : le groupe de plus de 50 % a 29,94 kg/hab de moins que le groupe à 0 %.
- Moyenne pondérée : il a 3,06 kg/hab de plus.
- Médiane : il a 19,04 kg/hab de plus.
- Si on définit la forte couverture comme au moins 20 % (23 départements regroupés), la moyenne pondérée est de 471,36 kg/hab contre 499,71 pour le groupe à 0 %.
- Corrélation directe sur 2023 : Pearson −0,208 et Spearman −0,265, association faible.

Correction proposée : « H1 est étayée par les moyennes départementales non pondérées, mais les résultats sont sensibles à la définition de la forte couverture et à la méthode d'agrégation. Le groupe de couverture supérieure à 50 % présente notamment un ratio pondéré légèrement supérieur à celui du groupe sans TI recensée. L'hypothèse ne peut donc pas être considérée comme solidement confirmée. »

### H2 : la baisse 2009-2023 est plus forte avec la TI

Verdict de ChatGPT : confirmée descriptivement, robustesse limitée.

| Groupe TI | Moyenne des évolutions individuelles | Médiane des évolutions | Évolution du ratio pondéré |
|---|---|---|---|
| 0 % | −1,43 % | −1,15 % | −5,38 % |
| Moins de 20 % | −4,96 % | −6,60 % | −6,65 % |
| 20 à 50 % | −6,09 % | −6,12 % | −7,78 % |
| Plus de 50 % | −5,00 % | −1,31 % | −8,23 % |

Influence d'un seul département dans le groupe de plus de 50 % : Doubs −22,45 % ; Vendée −6,95 % ; Haute-Saône −1,31 % ; Territoire de Belfort −0,82 % ; Corrèze +6,52 %. Moyenne avec le Doubs : −5,00 %. Sans le Doubs : −0,64 %, soit une baisse inférieure à celle du groupe à 0 %. C'est un test de sensibilité, pas une exclusion arbitraire. De plus, la corrélation parmi les 52 départements avec TI est presque nulle.

Correction proposée : « H2 est soutenue par la comparaison descriptive des moyennes des groupes. Cependant, le résultat est sensible à certaines observations, notamment au Doubs dans le groupe le plus couvert. L'absence de relation nette entre le taux de couverture et l'évolution des DMA parmi les départements pratiquant la TI limite la généralisation de ce constat. »

### H3 : une part de l'écart reflète un niveau initial différent

Verdict de ChatGPT : étaiement descriptif, explication causale non démontrée.

| Comparaison avec le groupe 0 % | Écart 2009 | Écart 2023 | Part arithmétique de l'écart initial |
|---|---|---|---|
| Groupe 20 à 50 % | 35,25 kg/hab | 58,14 kg/hab | 60,6 % |
| Groupe plus de 50 % | 10,99 kg/hab | 29,94 kg/hab | 36,7 % |

Les 60,6 % et 36,7 % sont des décompositions arithmétiques, pas des proportions d'effet causal. La pondération par la population modifie aussi la comparaison des niveaux initiaux.

Régression de Perplexity reproduite (évolution = α + β1 × part TI + β2 × DMA 2009 + ε) :

| Paramètre | Annoncé | Recalculé | Verdict |
|---|---|---|---|
| Coefficient de la part TI | −9,3 | −9,3148 | Exact |
| Erreur standard | 4,7 | 4,6688 | Exact |
| Statistique t | −2,0 | −1,9951 | Exact |
| Coefficient du DMA 2009 | −0,013 | −0,01313 | Exact |
| t du DMA 2009 | −1,2 | −1,1959 | Exact |
| R² du modèle | non indiqué | 4,87 % | Complément |

Deux limites : le niveau 2009 intervient déjà dans le calcul de l'évolution relative (couplage mathématique et possible régression vers la moyenne), et contrôler une seule variable ne suffit pas à isoler l'effet propre de la TI.

Correction proposée : « H3 est étayée sur le plan descriptif : certains groupes présentant les couvertures TI les plus élevées en 2020 avaient déjà des niveaux moyens de DMA inférieurs en 2009. Cependant, les données ne permettent pas de déterminer si cet écart préexistait à l'adoption de la TI, ni de mesurer sa contribution causale aux différences constatées en 2023. »

## 6. Erreurs et limites de raisonnement

| Problème | Gravité | Analyse |
|---|---|---|
| Causalité abusive | Élevée | Des formulations comme « un département passant de 0 à 100 % » suggèrent une évolution non observée |
| Moyennes pondérées et non pondérées | Élevée | Comparer la baisse nationale pondérée à la moyenne des évolutions départementales est incorrect |
| Effet de structure | Élevée | Population, densité, tourisme, ruralité, composition des déchets non contrôlés |
| Taille du groupe le plus couvert | Élevée | 5 départements ; le Doubs modifie fortement H2 |
| Décalage des dates | Élevée | TI en 2020, composition en 2019, déchets jusqu'en 2023 ; dates d'adoption inconnues |
| Zéros posés par hypothèse | Élevée | Zéro habitant recensé ne garantit pas l'absence de TI |
| Agrégation départementale | Élevée | La TI est mise en œuvre à une échelle plus locale |
| Généralisation excessive | Moyenne à élevée | Association non monotone selon les groupes |
| Significativité statistique | Moyenne à élevée | Cadre d'inférence non établi, dépendance spatiale possible |
| Périmètre variable | Moyenne | Contrôle de sensibilité correctement effectué par Perplexity |
| Composition en pourcentage | Moyenne | Les parts dépendent les unes des autres |
| Déchets assimilés | Moyenne | Les DMA incluent des déchets assimilés collectés par le service public |

Précision sur les p-values : elles ne sont pas mathématiquement interdites sur 99 départements, mais le cadre probabiliste n'est pas établi ici. Les tests sont à présenter comme exploratoires (corrélation TI et évolution : p = 0,066 en Pearson et 0,014 en Spearman). ChatGPT privilégie les coefficients, les écarts descriptifs et les tests de sensibilité.

## 7. Contrôle de la section « Points à vérifier avant usage »

Consultée après les recalculs propres de ChatGPT.

| Point signalé | Résultat du contrôle |
|---|---|
| Moyenne simple des évolutions de −3,6 % | Incorrect : −3,4894 %, soit −3,5 % |
| Influence du Doubs | Confirmée (−0,64 % sans lui) |
| H3 faiblement étayée | Précaution justifiée |
| Nécessité de nuancer H1 | Confirmée et renforcée par les moyennes pondérées |
| 58 lignes à zéro, dont 11 sans population | Confirmé |
| Graphiques à récupérer | Les PNG ne sont pas inclus ; leur qualité ne peut pas être contrôlée |

## 8. Corrections de formulation proposées

- Méthode : « L'analyse repose sur une jointure par code départemental entre les données de DMA et les données de couverture en TI. Le périmètre retenu comprend 99 départements disposant d'une population de référence en 2021 et de données DMA sur la période étudiée. La couverture TI est estimée en rapportant le nombre d'habitants recensés au 1er janvier 2020 à la population de 2021. »
- Évolution nationale : « À périmètre constant de 99 départements, le ratio national de DMA hors gravats diminue de 535,04 à 501,39 kg par habitant entre 2009 et 2023, soit une baisse de 6,29 %. Cette évolution n'est cependant pas régulière et ne peut pas être directement attribuée à la tarification incitative. »
- Composition : « Les départements présentant les taux de couverture TI les plus élevés en 2020 se distinguent par une part plus faible d'ordures ménagères résiduelles et une part plus élevée de matériaux recyclables en 2019. Cette différence est compatible avec une séparation accrue des flux de déchets, sans permettre de démontrer que la TI en est la cause. »
- Limites : « L'étude présente plusieurs limites méthodologiques, notamment le décalage temporel entre les indicateurs, l'imputation de certains zéros de couverture TI, l'hétérogénéité territoriale et l'absence de données sur les dates de mise en œuvre du dispositif. Les résultats constituent une analyse descriptive et exploratoire, et non une évaluation causale de l'efficacité de la tarification incitative. »
- Conclusion : « Les résultats mettent en évidence une association négative, mais faible, entre la couverture en tarification incitative et les quantités de DMA collectées. Les comparaisons entre groupes sont sensibles aux méthodes d'agrégation et à certaines observations individuelles. La tarification incitative apparaît comme une piste explicative plausible, dont l'effet propre nécessiterait une analyse complémentaire à l'échelle intercommunale, intégrant les dates d'adoption et les caractéristiques socio-économiques des territoires. »

## 9. Évaluation finale de la fiabilité

Note globale de ChatGPT : 8/10 (grille qualitative définie par ChatGPT pour cet audit, donc indicative). Exactitude des calculs 9,5/10 ; qualité de la jointure 10/10 ; rigueur méthodologique 7/10 ; interprétation des résultats 6,5/10 ; analyse critique des limites 7/10.

Les 3 points à corriger en priorité :

1. Revoir le verdict de H1 en présentant les moyennes simples et pondérées.
2. Présenter H2 avec un test de sensibilité (−5,00 % → −0,64 % sans le Doubs).
3. Distinguer strictement association et causalité, sans utiliser les écarts de production comme estimation de l'efficacité de la TI.

Avis de ChatGPT : conserver l'essentiel des résultats chiffrés de Perplexity, mais modifier les verdicts sur les hypothèses. L'audit a été réalisé en lecture seule.

---

## Vérifications complémentaires (relevées après lecture)

Recalculé à partir de `resultats/tableau_joint_99_departements.csv` :

- Confirmés : médianes par groupe en 2023 (518,63 ; 516,47 ; 473,22 ; 537,67), corrélations 2023 (Pearson −0,208, Spearman −0,265), corrélations avec l'évolution en kg/hab (−0,178 et −0,241), test du Doubs (−5,00 % → −0,64 %), écarts initiaux et finaux des groupes.
- Correction d'une erreur du fichier `prompt-3-perplexity.md` : la moyenne simple des évolutions est de −3,49 % (et non −3,6 %, qui est le rapport des moyennes 2023 et 2009).
- Non vérifié : les moyennes et évolutions pondérées par groupe, car les populations par département ne sont pas dans les CSV. À recalculer dans Excel avec `SOMME.SI` sur le fichier brut avant de les présenter.
