<img src="https://frontend-cdn.perplexity.ai/_agi_assets/marketing/hub/brand/logos/2026-10-21/perplexity-horizontal-lockup-offblack.png" style="height:48px;margin-right:32px"/>

## Tableau des 10 problématiques

Notes de 1 à 5. Total sur 20.


| N° | Problématique | Clarté | Intérêt gestion | Faisabilité | Richesse critique | Total |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| P1 | Les départements couverts par la tarification incitative (TI) en 2020 ont-ils produit moins de déchets ménagers par habitant que les autres entre 2009 et 2023 ? | 5 | 5 | 4 | 5 | **19** |
| P2 | La TI a-t-elle accéléré la baisse des ordures ménagères résiduelles (OMR) plus que celle des déchets totaux ? Comparaison selon le taux de couverture TI | 4 | 5 | 3 | 5 | 17 |
| P3 | Le taux de couverture TI en 2020 explique-t-il les écarts de kg/habitant entre départements en 2023 ? | 5 | 4 | 5 | 4 | 18 |
| P4 | La TI s'accompagne-t-elle d'un report vers le tri (verre, emballages, déchèteries) plutôt que d'une vraie réduction ? | 4 | 5 | 3 | 5 | 17 |
| P5 | Peut-on classer les départements en profils de trajectoire de déchets (2009-2023), et la TI y est-elle surreprésentée ? | 3 | 4 | 3 | 4 | 14 |
| P6 | Le niveau initial de production en 2009 conditionne-t-il l'effet apparent de la TI ? Effet de rattrapage | 3 | 4 | 4 | 5 | 16 |
| P7 | La baisse des déchets ménagers est-elle générale en France, indépendamment de la TI ? | 4 | 3 | 5 | 3 | 15 |
| P8 | Les départements urbains et ruraux réagissent-ils différemment à la TI ? | 3 | 4 | 2 | 4 | 13 |
| P9 | Les déchets verts et encombrants (déchèteries) augmentent-ils dans les départements en TI ? Test du report de flux | 4 | 4 | 3 | 5 | 16 |
| P10 | Un indicateur de pilotage unique (kg/hab, évolution, couverture TI) permet-il de hiérarchiser les départements pour une action publique ? | 3 | 5 | 4 | 3 | 15 |

Les notes de faisabilité de P2, P4 et P9 sont limitées par un point. Les tonnages par type de déchet s'arrêtent en 2019, alors que les données de couverture TI datent de 2020. P8 est faible parce qu'aucune variable urbain/rural n'est fournie.

## Les 2 meilleures

**P1 (19/20)** est la plus claire et la plus alignée sur le cours. Elle se teste directement avec les jeux 1 et 2, par un croisement simple et lisible à l'oral. Elle offre aussi beaucoup à discuter, avec des biais de sélection, un décalage de dates et la confusion entre corrélation et causalité.

**P3 (18/20)** est la plus faisable. Elle utilise une variable continue, le taux de couverture, au lieu d'un simple groupe TI / non-TI. Elle peut servir de test de robustesse de P1, ou de deuxième partie des résultats.

P1 est retenue, car elle compare des trajectoires dans le temps. Une coupe transversale comme P3 montre seulement des écarts. P3 est intégrée comme analyse complémentaire.

## Problématique retenue (P1)

**Titre** : « La tarification incitative permet-elle vraiment de réduire la production de déchets ménagers ? Une comparaison des trajectoires des départements français selon leur couverture TI (2009-2023) ».

**Constat de départ**

- La production de déchets ménagers et assimilés par habitant varie fortement d'un département à l'autre.
- Elle baisse globalement depuis 2009.
- La TI est présentée comme un levier de responsabilisation des usagers, mais sa couverture est très inégale selon les territoires.

**Question centrale** : les départements où une part plus élevée de la population était couverte par la TI en 2020 ont-ils connu une baisse plus forte, ou un niveau plus bas, de leurs déchets ménagers par habitant entre 2009 et 2023 ?

**Objectifs**

1. Construire pour chaque département le taux de couverture TI (habitants couverts / population) et l'évolution des kg/hab entre 2009 et 2023.
2. Comparer les trajectoires de groupes de départements (couverture nulle, faible, forte).
3. Évaluer la robustesse du lien observé, et ce qu'il autorise à conclure ou non sur une causalité.

**Hypothèses et tests**


| Hypothèse | Énoncé | Calcul ou graphique |
| :-- | :-- | :-- |
| H1 | En 2023, les départements à forte couverture TI ont une moyenne de kg/hab inférieure à celle des départements sans TI. | Moyenne et médiane de kg/hab 2023 par groupe de couverture. Boîtes à moustaches par groupe. Test de comparaison de moyennes (Welch ou Mann-Whitney). |
| H2 | Entre 2009 et 2023, la baisse en kg/hab (en %) est plus forte dans les départements à forte couverture TI. | Variation en % de kg/hab 2009-2023 par département. Graphique de lignes des moyennes par groupe pour les années impaires. Nuage de points variation en % et taux de couverture, avec droite de régression et coefficient de corrélation. |
| H3 | L'écart entre groupes existait déjà en 2009. Une part de l'écart observé reflète donc un niveau initial différent, et non un effet de la TI. | Comparaison des kg/hab 2009 par groupe. Nuage de points kg/hab 2009 et couverture TI. Régression simple de la variation sur couverture, avec le niveau 2009 en variable de contrôle. |

H3 est formulée pour pouvoir être confirmée ou réfutée avec les seules données disponibles. Elle ne nécessite aucune variable externe.

## Deux faiblesses principales

1. **Absence de causalité et biais de sélection.** La couverture TI est observée à une seule date (1er janvier 2020), sans date d'introduction par collectivité. Les territoires qui adoptent la TI sont probablement déjà plus vertueux ou plus ruraux. Dans les limites, il faut présenter les résultats comme des associations, et utiliser H3 comme preuve du biais de départ. Il faut aussi rappeler que le cours distingue corrélation et causalité.
2. **Décalage temporel et granularité.** Une TI mesurée en 2020 ne dit pas depuis quand elle s'applique. Une TI récente ne peut pas expliquer une baisse depuis 2009, et des extensions après 2020 sont invisibles. Le niveau départemental masque aussi des situations hétérogènes entre collectivités. Il faut le dire explicitement, restreindre les conclusions à « couverture en 2020 et trajectoire jusqu'en 2023 », et proposer comme prolongement des données par collectivité avec la date d'introduction.

<span style="display:none">[^1_1]</span>

<div align="center">⁂</div>

[^1_1]: https://doi.org/


---

# **(C) Contexte** : Je réalise une étude de cas universitaire à partir de jeux de données data.gouv.fr. Le fichier Excel joint contient un onglet « Lisez-moi » et trois onglets : « DMA par département » (ADEME, années impaires 2009-2023), « Tarification incitative » (Ecolab, au 01/01/2020) et « DMA par type de déchet » (ADEME, 2009-2019).

**(O) Objectif** : Comprendre parfaitement les données avant de les analyser, pour rédiger la partie « Présentation du jeu de données » et la partie « Méthodologie », et repérer les problèmes de qualité.

**(N) Niveau** : Agis en tant que data analyst spécialisé en données publiques, rigoureux sur la qualité des données.

**(T) Tâche** :

1. Décris chaque onglet : nombre de lignes, variables, type de chaque variable, unités, période, couverture géographique.
2. Compte les départements par année et repère les départements manquants.
3. Repère les valeurs manquantes, les zéros, les doublons, les valeurs extrêmes (les 5 plus hautes et les 5 plus basses en kg/hab).
4. Vérifie la cohérence : le ratio kg/hab est-il bien égal au tonnage divisé par la population ? Donne l'écart maximal.
5. Explique comment joindre les onglets (clé : code département) et quels territoires ne se joignent pas.
6. Propose une fiche descriptive pour chaque jeu, au format de la diapo 4 (nom, producteur, lien, date de publication, période, format, volume).

**(E) Exemples** : « Onglet DMA par département : 800 lignes, 8 variables, 8 années (2009 à 2023), 99 à 101 départements selon l'année. »

**(X) Contraintes** : N'invente aucune donnée. Ne corrige rien sans me le signaler. Montre le code ou la formule de chaque vérification.

**(T) Tonalité** : Factuelle.

**(E) Encodage** : Une section par point, tableaux en Markdown.

**(V) Vérification** : Termine par la liste des problèmes de qualité trouvés, classés par gravité, et ce que je dois en dire dans le dossier.

Les trois onglets sont cohérents entre eux. Les points faibles sont les départements d'outre-mer (973 et 976), la variable de TI (indicateur « en cours de revue », zéros posés par hypothèse) et les populations qui changent d'une feuille à l'autre. Les chiffres viennent d'un calcul pandas sur ton fichier `Donnees-dechets-preparees.xlsx`. Je n'ai rien corrigé dans le fichier.

## 1. Description des onglets

| Onglet | Lignes | Colonnes | Période | Couverture |
| :-- | :-- | :-- | :-- | :-- |
| Lisez-moi | 18 (+ en-tête) | 2 (Élément, Détail) | – | Notice de préparation |
| DMA par département | 800 | 8 | 2009 à 2023, années impaires (8 années) | 101 codes département |
| Tarification incitative | 110 | 5 | Un seul instantané, 01/01/2020 | 110 codes |
| DMA par type de déchet | 4 181 | 8 | 2009 à 2019, années impaires (6 années) | 101 codes département, 7 types |

**DMA par département** (clé : Année + Code département)


| Variable | Type | Unité |
| :-- | :-- | :-- |
| Année | entier | année |
| Code région, Région | texte | – |
| Code département, Département | texte | – (le code reste du texte pour garder « 01 », « 2A », « 971 ») |
| Population | entier | habitants |
| Tonnage DMA (t) | décimal | tonnes |
| DMA kg/hab/an | décimal | kg par habitant et par an |

**Tarification incitative**


| Variable | Type | Unité |
| :-- | :-- | :-- |
| Date de mesure | texte (« 2020-01-01 ») | – |
| Code département, Département | texte | – |
| Habitants en tarification incitative | entier | habitants |
| Population 2021 (SINOE) | décimal | habitants (11 valeurs vides) |

**DMA par type de déchet**


| Variable | Type | Unité |
| :-- | :-- | :-- |
| Année | entier | année |
| Code région, Région, Code département, Département | texte | – |
| Code type | texte | 07A à 07F, 07Z |
| Type de déchet | texte | – |
| Tonnage (t) | décimal | tonnes |

Les 7 types sont :

- les ordures ménagères résiduelles (07A) ;
- les déblais et gravats (07B) ;
- les encombrants (07C) ;
- les déchets dangereux (07D) ;
- les matériaux recyclables (07E) ;
- les déchets verts et biodéchets (07F) ;
- les autres (07Z).

La notice « Lisez-moi » précise que les fichiers ont été téléchargés le 16/12/2026. Elle indique aussi qu'aucun indicateur, graphique ni analyse n'a été produit.

## 2. Départements par année

```python
d.groupby('Année')['Code département'].nunique()
allc=set(d['Code département'])
{a: sorted(allc-set(g['Code département'])) for a,g in d.groupby('Année')}
```

| Année | Départements | Manquants |
| :-- | :-- | :-- |
| 2009 | 100 | 976 (Mayotte) |
| 2011 | 100 | 976 |
| 2013 | 100 | 976 |
| 2015 | 101 | aucun |
| 2017 | 101 | aucun |
| 2019 | 100 | 976 |
| 2021 | 99 | 973 (Guyane), 976 |
| 2023 | 99 | 973, 976 |

- **Structure des codes** : les 101 codes correspondent à 96 départements métropolitains (2A et 2B remplacent le code 20) et à 5 départements d'outre-mer (971, 972, 973, 974, 976).
- **Panel équilibré** : 99 départements sont présents les 8 années, Guyane 6 fois (2009 à 2019) et Mayotte 2 fois (2015 et 2017).
- **Doublons** : aucun doublon (Année, Département).
- **Onglet type de déchet** : même couverture sur 2009 à 2019, avec 100, 100, 100, 101, 101 et 100 départements par année.


## 3. Valeurs manquantes, zéros, doublons, extrêmes

```python
d.isna().sum().sum(); d.duplicated(['Année','Code département']).sum()
(d.select_dtypes('number')==0).sum().sum()
d.nlargest(5,'DMA kg/hab/an'); d.nsmallest(5,'DMA kg/hab/an')
```

| Contrôle | DMA par département | Tarification incitative | DMA par type |
| :-- | :-- | :-- | :-- |
| Valeurs manquantes | 0 | 11 (Population 2021) | 0 |
| Doublons | 0 | 0 | 0 (clé Année, département, type) |
| Zéros | 0 | 58 sur 110 lignes | 2 |

- **Zéros de l'onglet TI** : 58 lignes ont 0 habitant en TI et 52 lignes sont supérieures à 0. Selon la notice, les départements sans collectivité recensée sont mis à 0 par hypothèse. Un 0 peut donc vouloir dire « pas de TI » ou « pas de donnée ». Je ne peux pas les distinguer avec ce fichier.
- **Zéros de l'onglet type** : les 2 zéros concernent les matériaux recyclables de Mayotte, en 2015 et 2017.
- **Types manquants** : le nombre de lignes par type va de 576 à 602 (602 = 101 départements × 6 années, moins les absents). Mayotte n'a que 3 types en 2015 et 4 en 2017, et quelques départements n'ont pas tous les types. Ces types sont absents du fichier et ne sont pas des zéros.

**Les 5 valeurs les plus hautes (kg/hab/an)**


| Rang | Année | Département | kg/hab/an |
| :-- | :-- | :-- | :-- |
| 1 | 2021 | Landes | 891,64 |
| 2 | 2019 | Landes | 886,61 |
| 3 | 2011 | Landes | 885,16 |
| 4 | 2017 | Landes | 833,97 |
| 5 | 2009 | Landes | 817,98 |

**Les 5 valeurs les plus basses (kg/hab/an)**


| Rang | Année | Département | kg/hab/an |
| :-- | :-- | :-- | :-- |
| 1 | 2017 | Mayotte | 221,26 |
| 2 | 2015 | Mayotte | 248,07 |
| 3 | 2013 | Guyane | 285,11 |
| 4 | 2023 | Hauts-de-Seine | 349,74 |
| 5 | 2015 | Hauts-de-Seine | 362,48 |

**Lecture des extrêmes** :

- Les 5 plus hautes valeurs sont toutes dans les Landes, qui est ici un cas atypique récurrent. Je n'ai pas d'explication dans les données. Une cause touristique ou une collecte particulière reste une hypothèse non vérifiée.
- Parmi les plus basses, Mayotte et la Guyane sont des départements d'outre-mer au contexte très différent.
- Guyane : 285 kg/hab en 2013, entre 468,58 en 2011 et 424,13 en 2015, soit une variation de -39% puis +49%. Les variations les plus fortes de tout le fichier sont celles de la Guyane. Ensuite viennent Eure-et-Loir en 2023 (-25%) et la Guadeloupe en 2017 (+25%).
- Moyennes nationales par année (kg/hab, moyenne simple des départements) : 537 en 2009, 538 en 2011, 525 en 2013, 523 en 2015, 537 en 2017, 540 en 2019, 563 en 2021 et 519 en 2023. Le pic de 2021 et la baisse de 2023 sont visibles dans les données. Les causes ne le sont pas.


## 4. Cohérence kg/hab = tonnage / population

```python
d['calc']=d['Tonnage DMA (t)']*1000/d['Population']
d['ec']=(d['calc']-d['DMA kg/hab/an']).abs()
d.ec.max(); (d.ec>0.01).sum()
```

- L'écart maximal est de **0,005 kg/hab** (Gers, 2021 : 523,415 calculé contre 523,41 publié). Aucune ligne ne dépasse 0,01.
- Le ratio est donc bien égal au tonnage divisé par la population. L'écart vient de l'arrondi à 2 décimales.

**Autres cohérences vérifiées**

- **Tonnages par type et tonnage DMA** : si on additionne tous les types, le total dépasse le tonnage DMA de 10% en moyenne (de 1,00 à 1,28). Si on exclut les déblais et gravats (07B), le rapport est de 1,000 sur les 602 couples année-département. Le jeu « hors gravats » du premier onglet correspond donc exactement à la somme des 6 autres types. Il faut exclure 07B pour comparer les deux onglets.
- **Populations** : en 2021, la population de l'onglet DMA et la « Population 2021 (SINOE) » de l'onglet TI sont identiques pour les 99 départements communs (écart maximal 0). La part TI se calculera donc sans décalage.


## 5. Jointure par code département

```python
set(d['Code département']) - set(t['Code département'])   # → vide
set(t['Code département']) - set(d['Code département'])   # → 9 codes
```

| Jointure | Résultat |
| :-- | :-- |
| DMA par département et TI | Les 101 départements du DMA sont tous présents dans l'onglet TI (aucune perte côté DMA). |
| DMA par département et DMA par type | Les 101 codes sont identiques. Joindre sur (Année, Code département). |
| Territoires de l'onglet TI sans équivalent dans le DMA | 975 Saint-Pierre-et-Miquelon, 977 Saint-Barthélemy, 978 Saint-Martin, 981 Île des Faisans, 984 TAAF, 986 Wallis-et-Futuna, 987 Polynésie française, 988 Nouvelle-Calédonie, 989 La Passion-Clipperton. Tous ont 0 habitant en TI. |

- **Départements à exclure ou à signaler** : 976 Mayotte et 973 Guyane sont présents dans l'onglet TI avec 0 habitant, mais leurs données DMA sont absentes ou partielles. Mayotte n'est jamais comparable sur 2009-2023. Pour le test 2009 → 2023, elle n'a pas de point 2009. Pour la Guyane, 2023 n'existe pas.
- **Clé et format** : garder le code en texte. Une conversion en nombre ferait perdre « 01 » et casserait « 2A » et « 2B ».
- **Populations manquantes** : les 11 lignes sans population correspondent aux 10 collectivités d'outre-mer (975 à 989) et à la Guyane. Mayotte (976) n'est pas dans cette liste, car sa population 2021 est renseignée dans l'onglet TI.
- **Chiffres de TI** : 5 879 701 habitants couverts au total. Les plus couverts en nombre sont la Vendée (455 665), le Bas-Rhin (434 220), l'Ille-et-Vilaine (407 952), le Doubs (367 459) et la Loire-Atlantique (362 163). Les plus fortes parts sont la Haute-Saône (74,8%), le Doubs (67,2%) et la Vendée (65,1%).
- **Part de TI** : la part médiane est de 1,8%. Sur les 99 départements avec population, 52 ont une part supérieure à 0 et la moyenne est de 10,4%. Peu de départements dépassent 50%, ce qui limite la comparaison de groupes « fortement couverts ».


## 6. Fiches descriptives (format diapo 4)

**Fiche 1 : SINOE® Chiffres-clés DMA (hors gravats)**

- **Producteur** : ADEME (base SINOE), licence Ouverte v2.
- **Lien** : [https://www.data.gouv.fr/datasets/sinoe-r-chiffres-cles-dma-hors-gravats](https://www.data.gouv.fr/datasets/sinoe-r-chiffres-cles-dma-hors-gravats)
- **Date de publication** : non indiquée dans le fichier. À relever sur la page data.gouv.fr (date de dernière mise à jour). Je ne l'invente pas.
- **Période** : années impaires 2009 à 2023, soit 8 années.
- **Format et volume** : Excel, 800 lignes × 8 variables, 99 à 101 départements selon l'année.

**Fiche 2 : Nombre d'habitants couverts par la tarification incitative**

- **Producteur** : Ecolab (ministère de la Transition écologique), à partir des données ADEME.
- **Lien** : [https://www.data.gouv.fr/datasets/nombre-dhabitants-couverts-par-la-tarification-incitative](https://www.data.gouv.fr/datasets/nombre-dhabitants-couverts-par-la-tarification-incitative)
- **Date de publication** : à relever sur data.gouv.fr.
- **Période** : un seul instantané, au 1er janvier 2020.
- **Format et volume** : Excel, 110 lignes × 5 variables (dont la population 2021 ajoutée à partir de SINOE). Indicateur signalé « en cours de revue ».

**Fiche 3 : SINOE® Tonnage DMA par type de déchet**

- **Producteur** : ADEME (base SINOE). La licence n'est pas indiquée dans la notice pour ce jeu. À vérifier sur la page.
- **Lien** : [https://www.data.gouv.fr/datasets/sinoe-r-tonnage-dma-par-type-de-dechet](https://www.data.gouv.fr/datasets/sinoe-r-tonnage-dma-par-type-de-dechet)
- **Date de publication** : à relever sur data.gouv.fr.
- **Période** : années impaires 2009 à 2019, soit 6 années.
- **Format et volume** : Excel, 4 181 lignes × 8 variables, 7 types de déchet.


## Problèmes de qualité par gravité

| Gravité | Problème | À dire dans le dossier |
| :-- | :-- | :-- |
| Élevée | Variable TI « en cours de revue », zéros posés par hypothèse (58 sur 110) | Les zéros ne distinguent pas « pas de TI » et « pas de donnée ». Préciser que les groupes « sans TI » sont des groupes par hypothèse. |
| Élevée | TI mesurée à une seule date (01/01/2020) pour une série 2009-2023 | La date d'introduction par collectivité est inconnue. Seule une association est testable, pas une causalité. |
| Moyenne | Mayotte (2 années) et Guyane (2023 absente) | Présenter une analyse principale sur les 99 départements présents toutes les années. Citer Mayotte et la Guyane à part, comme exclus avec la raison. |
| Moyenne | Landes systématiquement les plus hautes, Guyane très volatile | Faire une analyse de sensibilité sans ces départements. Ne pas expliquer les valeurs sans source. |
| Moyenne | Années impaires seulement, rupture de la moyenne nationale en 2021 puis 2023 | Dire que les années paires ne sont pas couvertes, et que l'évolution 2021-2023 reste à interpréter prudemment. |
| Faible | Onglet type : somme des types supérieure au DMA d'environ 10% (gravats) | Exclure 07B pour comparer les deux onglets. Fournir le contrôle (rapport de 1,000). |
| Faible | Onglet type s'arrête à 2019, avant la mesure TI de 2020 | La partie par type ne couvre pas la période après la TI. |
| Faible | 11 populations manquantes dans l'onglet TI, 9 territoires sans DMA | Territoires hors champ, sans impact sur la jointure principale. |
| Faible | Dates de publication et licence du jeu 3 absentes du fichier | Les relever sur data.gouv.fr avant la diapo 4. |

Le point positif à citer : le ratio kg/hab est cohérent avec le tonnage et la population (écart maximal de 0,005), il n'y a ni doublon ni valeur manquante dans les deux jeux ADEME, et la population est identique entre deux sources en 2021.

<span style="display:none">[^2_1]</span>

<div align="center">⁂</div>

[^2_1]: Donnees-dechets-preparees.xlsx


---

# Résultats de l'analyse (jeux ADEME et Ecolab)

Le DMA national baisse de 6,2% entre 2009 et 2023. Les départements les plus couverts par la TI ont des niveaux plus bas, mais l'association statistique est faible. Elle ne prouve donc pas un effet de la TI.

Tous les chiffres viennent de ton fichier, calculés en Python (pandas, scipy). Je donne l'équivalent Excel à chaque étape. Les graphiques PNG, la table de jointure complète et le fichier de carte sont fournis avec cette réponse.

## Base de calcul (jointure)

Les départements communs aux deux onglets, avec une population 2021 renseignée et des valeurs kg/hab en 2009 et 2023, sont au nombre de **99**. Ce sont les 101 départements du DMA, sans Guyane (973) ni Mayotte (976). Cette base couvre toutes les analyses de TI.

Dans Excel, joindre les onglets avec `=RECHERCHEX(code; 'Tarification incitative'!B:B; 'Tarification incitative'!D:D)`, sans convertir les codes en nombres.

## 1. Tendance nationale

Formule Excel, par année : `=SOMME.SI(Année; a; Tonnage)*1000 / SOMME.SI(Année; a; Population)`.


| Année | Départements | Tonnage (t) | Population | kg/hab/an |
| :-- | :-- | :-- | :-- | :-- |
| 2009 | 100 | 34 378 311 | 64 304 500 | 534,62 |
| 2011 | 100 | 34 664 929 | 64 933 400 | 533,85 |
| 2013 | 100 | 34 050 737 | 65 564 756 | 519,35 |
| 2015 | 101 | 34 200 129 | 66 402 925 | 515,04 |
| 2017 | 101 | 35 157 104 | 66 780 857 | 526,45 |
| 2019 | 100 | 35 167 572 | 66 988 854 | 524,98 |
| 2021 | 99 | 36 607 871 | 67 121 434 | 545,40 |
| 2023 | 99 | 33 994 600 | 67 800 284 | 501,39 |

Variation 2009-2023 : `=501,39/534,62-1` = **−6,2%**. Sur les 99 départements présents toutes les années, la baisse est de −6,3% (535,04 à 501,39 kg/hab). Les deux calculs sont très proches.

[image:g1_tendance.png]

- **Constat** : la baisse n'est pas régulière. Le niveau remonte en 2017 et 2021, puis chute en 2023.
- **Suggère** : le pic de 2021 suivi du repli de 2023 indique des facteurs communs à tout le territoire. Les données ne permettent pas de les identifier.
- **Prudence** : le nombre de départements varie (99 à 101) et le niveau 2009 inclut Mayotte et la Guyane. Je n'ai pas la population à périmètre constant pour 2009 avec Mayotte.


## 2. Disparités départementales en 2023

Excel : `=MOYENNE()`, `=MEDIANE()`, `=MIN()`, `=MAX()`, `=ECARTYPE.STANDARD()` (écart-type de l'échantillon, n−1) sur la colonne kg/hab 2023.


| Indicateur | Valeur (kg/hab/an) |
| :-- | :-- |
| Départements | 99 |
| Moyenne simple | 519,38 |
| Médiane | 511,94 |
| Minimum | 349,74 (Hauts-de-Seine) |
| Maximum | 811,64 (Landes) |
| Écart-type (n−1) | 76,60 (76,21 avec la formule population `ECARTYPE.PEARSON`) |

La moyenne simple (519,38) diffère du national pondéré (501,39) parce que les gros départements pèsent plus dans le calcul pondéré.


| Rang | 10 plus producteurs | kg/hab | 10 moins producteurs | kg/hab |
| :-- | :-- | :-- | :-- | :-- |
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

- **Constat** : l'écart entre extrêmes est de 462 kg/hab. Les Landes dépassent de 126 kg/hab le deuxième.
- **Suggère** : le profil des plus producteurs (littoral, tourisme, Corse) est un constat visuel, pas un résultat mesuré. Le jeu ne contient aucune variable de tourisme.
- **Prudence** : le tonnage est rapporté à la population résidente. Je ne peux pas dire si l'écart vient de comportements ou de populations saisonnières. Doubs et Bas-Rhin figurent parmi les plus faibles et sont aussi des départements à TI forte ou moyenne.


## 3. Couverture TI

Part TI = habitants en TI / population 2021 SINOE. Excel : `=D2/E2`. Départements à 0% : `=NB.SI(part;0)`.

- Départements à 0% : **47** sur 99. Les 52 autres ont une part supérieure à 0.
- Part nationale : 5 879 701 / 67 121 434 = **8,76%** (somme des habitants en TI sur somme des populations des 99 départements).
- Moyenne simple des parts départementales : 10,4%.

| Rang | Département | Habitants en TI | Part |
| :-- | :-- | :-- | :-- |
| 1 | Haute-Saône | 175 334 | 74,8% |
| 2 | Doubs | 367 459 | 67,2% |
| 3 | Vendée | 455 665 | 65,1% |
| 4 | Corrèze | 152 370 | 63,5% |
| 5 | Territoire de Belfort | 71 765 | 51,4% |
| 6 | Hautes-Pyrénées | 110 501 | 47,8% |
| 7 | Bas-Rhin | 434 220 | 37,7% |
| 8 | Ille-et-Vilaine | 407 952 | 37,1% |
| 9 | Ain | 227 669 | 34,3% |
| 10 | Maine-et-Loire | 265 402 | 32,2% |

- **Constat** : plus de la moitié des départements (47) n'ont aucun habitant recensé en TI.
- **Suggère** : la TI est concentrée dans quelques départements.
- **Prudence** : le zéro est posé par hypothèse (indicateur en cours de revue). Le dénominateur est la population 2021, alors que les habitants en TI datent de 2020.


## 4. Comparaison des 4 groupes

Groupes : 0% exactement ; supérieur à 0 et inférieur à 20% ; de 20% à 50% inclus ; supérieur à 50%. Excel : `=SI(p=0;"0 %";SI(p<0,2;"<20 %";SI(p<=0,5;"20-50 %";">50 %")))`, puis `=MOYENNE.SI()` par groupe. L'évolution moyenne est la moyenne des variations départementales en %.


| Groupe | Départements | kg/hab 2009 | kg/hab 2019 | kg/hab 2021 | kg/hab 2023 | Évolution moyenne 2009-2023 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| 0% | 47 | 543,45 | 557,27 | 576,84 | 534,93 | −1,4% |
| Moins de 20% | 29 | 551,04 | 551,66 | 572,96 | 523,10 | −5,0% |
| 20 à 50% | 18 | 508,21 | 494,13 | 514,35 | 476,79 | −6,1% |
| Plus de 50% | 5 | 532,46 | 509,86 | 554,56 | 504,99 | −5,0% |
| **Total** | **99** |  |  |  |  |  |

Les effectifs additionnés font 47 + 29 + 18 + 5 = 99, ce qui correspond au nombre de départements joints.

[image:g2_groupes.png]

- **Constat** : en 2023, les départements sans TI produisent 534,93 kg/hab, contre 476,79 pour ceux de 20 à 50% (écart de 58 kg). L'évolution moyenne est de −1,4% sans TI, contre −5,0 à −6,1% avec TI.
- **Suggère** : un effet possible de la TI, ou un effet de profil des départements qui l'adoptent.
- **Prudence** : le groupe supérieur à 50% n'a que 5 départements, et sa médiane d'évolution est de −1,3%, très différente de sa moyenne. Le groupe 20-50% avait déjà un niveau plus bas en 2009 (508 contre 543). Le test de H3 est détaillé au point 9.


## 5. Corrélations

Excel : `=COEFFICIENT.CORRELATION(part;kg)`, `=COEFFICIENT.DETERMINATION(kg;part)`, `=PENTE()`, `=ORDONNEE.ORIGINE()`. Pour Spearman : `=RANG.MOYEN()` sur chaque colonne, puis la corrélation des rangs.


| Relation (n = 99) | Pearson | p-value | Spearman | p-value | R² |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Part TI et kg/hab 2021 | −0,206 | 0,041 | −0,239 | 0,017 | 0,042 |
| Part TI et évolution 2009-2023 | −0,186 | 0,066 | −0,246 | 0,014 | 0,034 |

- Droite 2021 : kg/hab = 573,6 − 99,8 × part (part exprimée de 0 à 1). Un département passant de 0 à 100% de couverture serait associé à environ 100 kg/hab en moins, mais c'est une extrapolation hors du domaine observé.
- Droite évolution : évolution en % = −2,6 − 8,6 × part.

[image:g3_nuage_2021.png]

[image:g4_nuage_evolution.png]

**Contrôles de robustesse**

- Sans les Landes (valeur extrême), Pearson 2021 = −0,198 (p = 0,050) et Spearman = −0,227 (p = 0,025). Le résultat est stable.
- Sur les 52 départements avec TI uniquement, la corrélation avec l'évolution 2009-2023 est de −0,069 (Pearson, p = 0,62) et de −0,028 (Spearman). Elle n'est plus significative. L'effet global vient surtout de la comparaison entre départements avec et sans TI.
- **Constat** : la corrélation est négative et faible. La part en TI explique de 3 à 4% de la variance.
- **Suggère** : une association modeste dans le sens attendu par la politique publique.
- **Prudence** : corrélation n'est pas causalité. Les p-values supposent un échantillon aléatoire, ce qui n'est pas le cas ici. Les 99 départements sont la population entière.


## 6. Composition en 2019 (onglet par type)

Part = tonnage du type / somme des 6 types hors gravats (07B), par groupe TI (somme des tonnages du groupe). Les totaux par groupe sont de 16 095 805 t (0%), 12 472 243 t (moins de 20%), 5 540 794 t (20-50%) et 951 124 t (plus de 50%). Leur somme est de 35 059 966 t, soit exactement le tonnage DMA 2019 des 99 départements.


| Groupe | Ordures ménagères résiduelles | Recyclables | Déchets verts et biodéchets | Encombrants |
| :-- | :-- | :-- | :-- | :-- |
| 0% | 54,0% | 18,9% | 12,3% | 13,1% |
| Moins de 20% | 43,0% | 23,6% | 18,0% | 13,6% |
| 20 à 50% | 39,4% | 28,1% | 15,8% | 14,4% |
| Plus de 50% | 33,0% | 31,3% | 19,4% | 13,8% |

[image:g5_composition.png]

- **Constat** : la part des OMR décroît de 54,0% à 33,0%, et celle des recyclables croît de 18,9% à 31,3%. La part des encombrants varie peu (13,1% à 14,4%).
- **Suggère** : la TI est associée à un meilleur tri, avec moins de résiduel. C'est cohérent avec un report de flux vers le recyclage, non avec un report vers les encombrants.
- **Prudence** : ce sont des parts, pas des kg/hab. Un groupe peut avoir une part d'OMR plus faible sans produire moins de déchets. La TI date de 2020, alors que la composition est de 2019. Les moyennes simples par département donnent le même ordre (OMR de 49,0% à 34,8% ; recyclables de 21,7% à 30,0%).


## 7. Carte

Le fichier `carte_datawrapper.csv` contient 99 lignes avec les colonnes `Code département`, `Département`, `part_TI_pct` (en %, 2 décimales) et `kg_hab_2021`. Les codes restent en texte, avec 2A et 2B pour la Corse.

Réglages Datawrapper : carte choroplèthe, France (départements), clé de jointure = code département, colonne à afficher = `part_TI_pct` ou `kg_hab_2021`. Guyane et Mayotte ne sont pas dans le fichier. Il faut les indiquer « sans donnée » dans la légende. La table complète de jointure est fournie dans un second fichier CSV (`tableau_joint_99_departements.csv`).

## 8. Interprétation transversale

- **Constat** : la baisse nationale est de 6,2%, et elle est plus marquée dans les départements avec TI (de −5,0 à −6,1%, contre −1,4% sans TI).
- **Suggère** : la TI pourrait contribuer à la baisse, avec un tri plus fort.
- **Prudence** : la couverture n'est mesurée qu'en 2020, une part de zéros est par hypothèse, les niveaux de départ diffèrent, et l'on ne contrôle ni la ruralité ni le tourisme.


## 9. Verdict sur les hypothèses

| Hypothèse | Test | Verdict |
| :-- | :-- | :-- |
| H1 : les départements à forte couverture TI ont moins de kg/hab en 2023 que ceux sans TI | 476,79 (20-50%) et 504,99 (plus de 50%) contre 534,93 (0%) | **Confirmée en moyenne descriptive.** La corrélation est faible (−0,21) et le groupe supérieur à 50% ne compte que 5 départements. |
| H2 : la baisse 2009-2023 est plus forte avec TI | −5,0 à −6,1% contre −1,4% ; corrélation −0,19 (Pearson) ou −0,25 (Spearman) | **Confirmée de façon nuancée.** La médiane du groupe supérieur à 50% (−1,3%) et l'absence de lien dans les 52 départements avec TI empêchent de généraliser. |
| H3 : une part de l'écart reflète un niveau initial différent | kg/hab 2009 : 543,45 (0%), 551,04, 508,21, 532,46 ; corrélation part TI et niveau 2009 : −0,12 (Spearman −0,09, non significative) | **Partiellement confirmée.** Le groupe 20-50% était déjà plus bas en 2009 (508 contre 543). |

Test complémentaire de H3 (régression de l'évolution sur la part TI, avec le niveau 2009 en contrôle, moindres carrés ordinaires) : coefficient de la part = −9,3 points de pourcentage, erreur standard 4,7 (t = −2,0). Le coefficient du niveau 2009 est de −0,013 (t = −1,2). L'effet de la TI reste de même signe après contrôle, mais l'incertitude est grande.

Aucune de ces hypothèses ne permet de conclure à une causalité.

## Récapitulatif des chiffres clés

| Indicateur | Valeur | Année | Source |
| :-- | :-- | :-- | :-- |
| DMA national pondéré | 501,39 kg/hab/an | 2023 | ADEME (SINOE®) |
| Variation nationale | −6,2% | 2009-2023 | ADEME (SINOE®) |
| Moyenne et médiane départementales | 519,38 et 511,94 kg/hab | 2023 | ADEME (SINOE®) |
| Écart-type (n−1) | 76,60 kg/hab | 2023 | ADEME (SINOE®) |
| Départements à 0% de TI | 47 sur 99 | 01/01/2020 | Ecolab |
| Part nationale en TI | 8,76% | 01/01/2020 | Ecolab, SINOE® |
| Pearson part TI et kg/hab 2021 | −0,206 (R² = 0,042) | 2020-2021 | Ecolab, ADEME |
| Spearman part TI et kg/hab 2021 | −0,239 | 2020-2021 | Ecolab, ADEME |
| Part des OMR, groupe 0% contre plus de 50% | 54,0% contre 33,0% | 2019 | ADEME (SINOE®) |

## Auto-contrôle

**Cohérences vérifiées**

- Les effectifs des 4 groupes totalisent 99, soit le nombre de départements joints.
- La somme des tonnages par type, gravats exclus, égale le tonnage DMA 2019 des 99 départements (35 059 965,66 t).
- Le fichier de carte compte 99 lignes, comme la table de jointure.

**Calculs sur lesquels je suis moins sûr**

- La comparaison des moyennes est faite en moyenne simple des départements, pas pondérée par la population. Le pondéré donnerait d'autres valeurs. Je ne l'ai pas calculé par groupe (non calculé).
- Les p-values sont indicatives, car il ne s'agit pas d'un échantillon aléatoire.
- Le choix de la borne « 20% inclus dans le groupe 20-50% » est conventionnel. Aucun département ne se situe pile à 20% ou 50%. La borne minimale du groupe 20-50% est de 20,5% et le maximum du groupe moins de 20% est de 13,2%.

**À revérifier dans Excel**

- Les moyennes de groupes (`MOYENNE.SI`), les deux coefficients de corrélation et les rangs de Spearman.
- Le choix de `ECARTYPE.STANDARD` (76,60) ou `ECARTYPE.PEARSON` (76,21) selon ce que tu annonces à l'oral.
- Le comptage des 47 zéros, qui dépend de l'hypothèse de l'onglet TI.
- La régression multiple (H3), à refaire avec `DROITEREG` si tu veux la présenter.

