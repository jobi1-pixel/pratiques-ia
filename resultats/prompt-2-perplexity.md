# Prompt 2 : description et préparation des données

- Outil : Perplexity
- Date : 16/12/2026
- Fichier analysé : `donnees/Donnees-dechets-preparees.xlsx`
- Statut : résultat brut de l'IA, copié tel quel. Contrôles à faire dans Excel avant usage dans le dossier.

---

Les trois onglets sont cohérents entre eux. Les points faibles sont les départements d'outre-mer (973 et 976), la variable de TI (indicateur « en cours de revue », zéros posés par hypothèse) et les populations qui changent d'une feuille à l'autre. Les chiffres viennent d'un calcul pandas sur le fichier Donnees-dechets-preparees.xlsx. Rien n'a été corrigé dans le fichier.

## 1. Description des onglets

| Onglet | Lignes | Colonnes | Période | Couverture |
|---|---|---|---|---|
| Lisez-moi | 18 (+ en-tête) | 2 (Élément, Détail) | – | Notice de préparation |
| DMA par département | 800 | 8 | 2009 à 2023, années impaires (8 années) | 101 codes département |
| Tarification incitative | 110 | 5 | Un seul instantané, 01/01/2020 | 110 codes |
| DMA par type de déchet | 4 181 | 8 | 2009 à 2019, années impaires (6 années) | 101 codes département, 7 types |

### DMA par département (clé : Année + Code département)

| Variable | Type | Unité |
|---|---|---|
| Année | entier | année |
| Code région, Région | texte | – |
| Code département, Département | texte | – (le code reste du texte pour garder « 01 », « 2A », « 971 ») |
| Population | entier | habitants |
| Tonnage DMA (t) | décimal | tonnes |
| DMA kg/hab/an | décimal | kg par habitant et par an |

### Tarification incitative

| Variable | Type | Unité |
|---|---|---|
| Date de mesure | texte (« 2020-01-01 ») | – |
| Code département, Département | texte | – |
| Habitants en tarification incitative | entier | habitants |
| Population 2021 (SINOE) | décimal | habitants (11 valeurs vides) |

### DMA par type de déchet

| Variable | Type | Unité |
|---|---|---|
| Année | entier | année |
| Code région, Région, Code département, Département | texte | – |
| Code type | texte | 07A à 07F, 07Z |
| Type de déchet | texte | – |
| Tonnage (t) | décimal | tonnes |

Les 7 types sont : ordures ménagères résiduelles (07A), déblais et gravats (07B), encombrants (07C), déchets dangereux (07D), matériaux recyclables (07E), déchets verts et biodéchets (07F), autres (07Z).

La notice « Lisez-moi » précise que les fichiers ont été téléchargés le 16/12/2026. Elle indique aussi qu'aucun indicateur, graphique ni analyse n'a été produit.

## 2. Départements par année

```python
d.groupby('Année')['Code département'].nunique()
allc=set(d['Code département'])
{a: sorted(allc-set(g['Code département'])) for a,g in d.groupby('Année')}
```

| Année | Départements | Manquants |
|---|---|---|
| 2009 | 100 | 976 (Mayotte) |
| 2011 | 100 | 976 |
| 2013 | 100 | 976 |
| 2015 | 101 | aucun |
| 2017 | 101 | aucun |
| 2019 | 100 | 976 |
| 2021 | 99 | 973 (Guyane), 976 |
| 2023 | 99 | 973, 976 |

- Structure des codes : les 101 codes correspondent à 96 départements métropolitains (2A et 2B remplacent le code 20) et à 5 départements d'outre-mer (971, 972, 973, 974, 976).
- Panel équilibré : 99 départements sont présents les 8 années, Guyane 6 fois (2009 à 2019) et Mayotte 2 fois (2015 et 2017).
- Doublons : aucun doublon (Année, Département).
- Onglet type de déchet : même couverture sur 2009 à 2019, avec 100, 100, 100, 101, 101 et 100 départements par année.

## 3. Valeurs manquantes, zéros, doublons, extrêmes

```python
d.isna().sum().sum(); d.duplicated(['Année','Code département']).sum()
(d.select_dtypes('number')==0).sum().sum()
d.nlargest(5,'DMA kg/hab/an'); d.nsmallest(5,'DMA kg/hab/an')
```

| Contrôle | DMA par département | Tarification incitative | DMA par type |
|---|---|---|---|
| Valeurs manquantes | 0 | 11 (Population 2021) | 0 |
| Doublons | 0 | 0 | 0 (clé Année, département, type) |
| Zéros | 0 | 58 sur 110 lignes | 2 |

- Zéros de l'onglet TI : 58 lignes ont 0 habitant en TI et 52 lignes sont supérieures à 0. Selon la notice, les départements sans collectivité recensée sont mis à 0 par hypothèse. Un 0 peut donc vouloir dire « pas de TI » ou « pas de donnée ». Impossible de les distinguer avec ce fichier.
- Zéros de l'onglet type : les 2 zéros concernent les matériaux recyclables de Mayotte, en 2015 et 2017.
- Types manquants : le nombre de lignes par type va de 576 à 602 (602 = 101 départements × 6 années, moins les absents). Mayotte n'a que 3 types en 2015 et 4 en 2017, et quelques départements n'ont pas tous les types. Ces types sont absents du fichier et ne sont pas des zéros.

### Les 5 valeurs les plus hautes (kg/hab/an)

| Rang | Année | Département | kg/hab/an |
|---|---|---|---|
| 1 | 2021 | Landes | 891,64 |
| 2 | 2019 | Landes | 886,61 |
| 3 | 2011 | Landes | 885,16 |
| 4 | 2017 | Landes | 833,97 |
| 5 | 2009 | Landes | 817,98 |

### Les 5 valeurs les plus basses (kg/hab/an)

| Rang | Année | Département | kg/hab/an |
|---|---|---|---|
| 1 | 2017 | Mayotte | 221,26 |
| 2 | 2015 | Mayotte | 248,07 |
| 3 | 2013 | Guyane | 285,11 |
| 4 | 2023 | Hauts-de-Seine | 349,74 |
| 5 | 2015 | Hauts-de-Seine | 362,48 |

Lecture des extrêmes :

- Les 5 plus hautes valeurs sont toutes dans les Landes, cas atypique récurrent. Pas d'explication dans les données. Une cause touristique ou une collecte particulière reste une hypothèse non vérifiée.
- Parmi les plus basses, Mayotte et la Guyane sont des départements d'outre-mer au contexte très différent.
- Guyane : 285 kg/hab en 2013, entre 468,58 en 2011 et 424,13 en 2015, soit -39 % puis +49 %. Les variations les plus fortes de tout le fichier sont celles de la Guyane. Ensuite viennent Eure-et-Loir en 2023 (-25 %) et la Guadeloupe en 2017 (+25 %).
- Moyennes nationales par année (kg/hab, moyenne simple des départements) : 537 en 2009, 538 en 2011, 525 en 2013, 523 en 2015, 537 en 2017, 540 en 2019, 563 en 2021 et 519 en 2023. Le pic de 2021 et la baisse de 2023 sont visibles dans les données. Les causes ne le sont pas.

## 4. Cohérence kg/hab = tonnage / population

```python
d['calc']=d['Tonnage DMA (t)']*1000/d['Population']
d['ec']=(d['calc']-d['DMA kg/hab/an']).abs()
d.ec.max(); (d.ec>0.01).sum()
```

L'écart maximal est de 0,005 kg/hab (Gers, 2021 : 523,415 calculé contre 523,41 publié). Aucune ligne ne dépasse 0,01. Le ratio est donc bien égal au tonnage divisé par la population. L'écart vient de l'arrondi à 2 décimales.

Autres cohérences vérifiées :

- Tonnages par type et tonnage DMA : si on additionne tous les types, le total dépasse le tonnage DMA de 10 % en moyenne (de 1,00 à 1,28). Si on exclut les déblais et gravats (07B), le rapport est de 1,000 sur les 602 couples année-département. Le jeu « hors gravats » du premier onglet correspond donc à la somme des 6 autres types. Il faut exclure 07B pour comparer les deux onglets.
- Populations : en 2021, la population de l'onglet DMA et la « Population 2021 (SINOE) » de l'onglet TI sont identiques pour les 99 départements communs (écart maximal 0).

## 5. Jointure par code département

```python
set(d['Code département']) - set(t['Code département'])   # vide
set(t['Code département']) - set(d['Code département'])   # 9 codes
```

| Jointure | Résultat |
|---|---|
| DMA par département et TI | Les 101 départements du DMA sont tous présents dans l'onglet TI (aucune perte côté DMA). |
| DMA par département et DMA par type | Les 101 codes sont identiques. Joindre sur (Année, Code département). |
| Territoires de l'onglet TI sans équivalent dans le DMA | 975 Saint-Pierre-et-Miquelon, 977 Saint-Barthélemy, 978 Saint-Martin, 981 Île des Faisans, 984 TAAF, 986 Wallis-et-Futuna, 987 Polynésie française, 988 Nouvelle-Calédonie, 989 La Passion-Clipperton. Tous ont 0 habitant en TI. |

- Départements à exclure ou à signaler : 976 Mayotte et 973 Guyane sont présents dans l'onglet TI avec 0 habitant, mais leurs données DMA sont absentes ou partielles. Mayotte n'est jamais comparable sur 2009-2023 (pas de point 2009). Pour la Guyane, 2023 n'existe pas.
- Clé et format : garder le code en texte. Une conversion en nombre ferait perdre « 01 » et casserait « 2A » et « 2B ».
- Populations manquantes : les 11 lignes sans population correspondent aux 10 collectivités d'outre-mer (975 à 989) et à la Guyane. Mayotte (976) n'est pas dans cette liste, car sa population 2021 est renseignée dans l'onglet TI.
- Chiffres de TI : 5 879 701 habitants couverts au total. Les plus couverts en nombre sont la Vendée (455 665), le Bas-Rhin (434 220), l'Ille-et-Vilaine (407 952), le Doubs (367 459) et la Loire-Atlantique (362 163). Les plus fortes parts sont la Haute-Saône (74,8 %), le Doubs (67,2 %) et la Vendée (65,1 %).
- Part de TI : la part médiane est de 1,8 %. Sur les 99 départements avec population, 52 ont une part supérieure à 0 et la moyenne est de 10,4 %. Peu de départements dépassent 50 %, ce qui limite la comparaison de groupes « fortement couverts ».

## 6. Fiches descriptives (format diapo 4)

### Fiche 1 : SINOE Chiffres-clés DMA (hors gravats)

- Producteur : ADEME (base SINOE), licence Ouverte v2.
- Lien : https://www.data.gouv.fr/datasets/sinoe-r-chiffres-cles-dma-hors-gravats
- Date de publication : non indiquée dans le fichier. À relever sur la page data.gouv.fr (date de dernière mise à jour).
- Période : années impaires 2009 à 2023, soit 8 années.
- Format et volume : Excel, 800 lignes × 8 variables, 99 à 101 départements selon l'année.

### Fiche 2 : Nombre d'habitants couverts par la tarification incitative

- Producteur : Ecolab (ministère de la Transition écologique), à partir des données ADEME.
- Lien : https://www.data.gouv.fr/datasets/nombre-dhabitants-couverts-par-la-tarification-incitative
- Date de publication : à relever sur data.gouv.fr.
- Période : un seul instantané, au 1er janvier 2020.
- Format et volume : Excel, 110 lignes × 5 variables (dont la population 2021 ajoutée à partir de SINOE). Indicateur signalé « en cours de revue ».

### Fiche 3 : SINOE Tonnage DMA par type de déchet

- Producteur : ADEME (base SINOE). La licence n'est pas indiquée dans la notice pour ce jeu. À vérifier sur la page.
- Lien : https://www.data.gouv.fr/datasets/sinoe-r-tonnage-dma-par-type-de-dechet
- Date de publication : à relever sur data.gouv.fr.
- Période : années impaires 2009 à 2019, soit 6 années.
- Format et volume : Excel, 4 181 lignes × 8 variables, 7 types de déchet.

## Problèmes de qualité par gravité

| Gravité | Problème | À dire dans le dossier |
|---|---|---|
| Élevée | Variable TI « en cours de revue », zéros posés par hypothèse (58 sur 110) | Les zéros ne distinguent pas « pas de TI » et « pas de donnée ». Préciser que les groupes « sans TI » sont des groupes par hypothèse. |
| Élevée | TI mesurée à une seule date (01/01/2020) pour une série 2009-2023 | La date d'introduction par collectivité est inconnue. Seule une association est testable, pas une causalité. |
| Moyenne | Mayotte (2 années) et Guyane (2023 absente) | Présenter une analyse principale sur les 99 départements présents toutes les années. Citer Mayotte et la Guyane à part, comme exclus avec la raison. |
| Moyenne | Landes systématiquement les plus hautes, Guyane très volatile | Faire une analyse de sensibilité sans ces départements. Ne pas expliquer les valeurs sans source. |
| Moyenne | Années impaires seulement, rupture de la moyenne nationale en 2021 puis 2023 | Dire que les années paires ne sont pas couvertes, et que l'évolution 2021-2023 reste à interpréter prudemment. |
| Faible | Onglet type : somme des types supérieure au DMA d'environ 10 % (gravats) | Exclure 07B pour comparer les deux onglets. Fournir le contrôle (rapport de 1,000). |
| Faible | Onglet type s'arrête à 2019, avant la mesure TI de 2020 | La partie par type ne couvre pas la période après la TI. |
| Faible | 11 populations manquantes dans l'onglet TI, 9 territoires sans DMA | Territoires hors champ, sans impact sur la jointure principale. |
| Faible | Dates de publication et licence du jeu 3 absentes du fichier | Les relever sur data.gouv.fr avant la diapo 4. |

Le point positif à citer : le ratio kg/hab est cohérent avec le tonnage et la population (écart maximal de 0,005), il n'y a ni doublon ni valeur manquante dans les deux jeux ADEME, et la population est identique entre deux sources en 2021.

---

## Points à vérifier avant usage (relevés après lecture)

- Contradiction : l'introduction parle de populations qui changent d'une feuille à l'autre, mais la section 4 les donne identiques en 2021.
- Les 11 populations manquantes : 9 territoires + Guyane = 10. Mayotte est probablement la 11e (elle est absente des données DMA 2021), contrairement à ce qui est écrit.
- La population 2021 de l'onglet TI vient de SINOE, comme l'onglet DMA : l'identité des deux colonnes n'est pas une vérification indépendante.
- Les moyennes nationales sont des moyennes simples sur un panel variable : ne pas les comparer aux valeurs pondérées du prompt 3.
- Dates de mise à jour sur data.gouv.fr : 4 décembre 2026 (jeu 1), 26 octobre 2026 (jeu 2), 16 décembre 2026 (jeu 3, licence Ouverte 2.0). Producteur du jeu 2 : ADEME, diffuseur : Ecolab. Format d'origine des sources : CSV.
- À recalculer dans Excel : écart maximal 0,005 (Gers 2021), 58 zéros TI, part médiane 1,8 % et moyenne 10,4 %, variations Eure-et-Loir 2023 et Guadeloupe 2017.
