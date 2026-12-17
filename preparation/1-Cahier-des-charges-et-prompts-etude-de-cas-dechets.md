# Étude de cas « Déchets et tarification incitative » : cahier des charges et prompts CONTEXTE-V

Contrôle final de **Pratiques de l'intelligence artificielle**, Dr Ibrahima Kalil Diakité, ISM-IAE / UVSQ. L3 Gestion et Management Responsable, 2026-2027. Travail individuel de Joseph Vernin. Oral prévu jeudi 17 ou vendredi 18 décembre 2026.

Ce document rassemble tout ce qu'une IA doit savoir pour t'aider, puis les prompts prêts à copier-coller, étape par étape. Il s'appuie uniquement sur la consigne du contrôle final, le cours « Pratiques de l'IA » (PPTX) et le recueil des 18 études de cas. **Aucune source bibliographique n'y figure** : c'est aux autres IA et à toi de les trouver et de les vérifier.

**Règle n° 1 : n'utilise pas Claude pour ces prompts.** La consigne interdit Claude pour concevoir le support de présentation. Utilise ChatGPT, Gemini, Mistral (Vibe), Perplexity, Copilot, Gamma, Napkin… (voir le document 2 sur les outils).

**Sommaire**
- Partie A. Cahier des charges complet
- Partie B. Les données (liens data.gouv.fr)
- Partie C. Méthode de travail avec les IA
- Partie D. Prompts CONTEXTE-V, étape par étape (13 prompts)
- Partie E. Check-list finale avant de rendre

---

# PARTIE A. CAHIER DES CHARGES COMPLET

> Tu peux coller cette partie A entière au début d'une conversation avec n'importe quelle IA pour qu'elle ait tout le contexte.

## A1. Le sujet

- **Thème** : la gestion des déchets ménagers en France, et l'effet de la tarification incitative.
- **Problématique de travail** (à affiner avec le prompt 1) : « La tarification incitative permet-elle vraiment de réduire la production de déchets ménagers ? Une analyse des départements français à partir des données de l'ADEME (2009-2023) ».
- **Lien avec le cours** : le recueil des 18 études de cas contient justement un cas n° 17 « Gestion des déchets d'une collectivité » (domaine Environnement, livrable : plan opérationnel et indicateurs, vigilance IA : « données locales à sourcer »).
- **Lien avec la formation** : management responsable, politiques publiques environnementales, pilotage par indicateurs.

## A2. Objectif du contrôle (consigne)

Réaliser une étude de cas fondée sur l'exploitation d'un ou plusieurs jeux de données de **data.gouv.fr** (portail obligatoire), qui part d'une problématique concrète et aboutit à des résultats, des interprétations et des recommandations argumentées. Il faut mobiliser : recherche documentaire et scientifique, analyse critique de l'information, exploitation des données, collaboration, communication et créativité, avec un usage raisonné et responsable de l'IA.

## A3. Les 10 consignes générales

1. Choisir librement une thématique (ici : déchets).
2. Identifier et télécharger au moins un jeu de données sur data.gouv.fr.
3. Présenter l'origine, le producteur, la date de publication, la période couverte et les caractéristiques du jeu de données.
4. Formuler une problématique claire et pertinente.
5. Analyser les données avec des indicateurs, tableaux, graphiques ou visualisations.
6. Faire une recherche documentaire et scientifique pour contextualiser et approfondir.
7. Utiliser un outil collaboratif **autre que Google Docs** pour organiser le travail.
8. Utiliser un outil d'IA **autre que Claude** pour concevoir le support de présentation.
9. Produire une infographie de synthèse avec **Napkin AI** ou un outil équivalent.
10. Présenter les limites de l'étude, les biais éventuels et les précautions d'interprétation.

## A4. Les 7 livrables obligatoires (à remettre avant ou au moment de l'oral)

| N° | Livrable | Exigence |
|---|---|---|
| 1 | Document d'étude | **5 pages minimum**, hors annexes et bibliographie, 10 parties imposées (A6) |
| 2 | Diaporama | **14 diapositives minimum**, plan imposé (A7) |
| 3 | Lien(s) data.gouv.fr | Lien direct de chaque jeu utilisé (partie B) |
| 4 | Preuve de l'espace collaboratif | Lien ou captures (Notion, Trello, Teams…) |
| 5 | Références bibliographiques | Au moins **10 références avec identifiant académique vérifiable** |
| 6 | Infographie | Napkin AI ou équivalent (Canva, Piktochart, Visme) |
| 7 | Déclaration d'usage de l'IA | Courte, précise, honnête |

## A5. La méthode des 4C (obligatoire, doit être démontrée concrètement)

| Compétence | Ce que la consigne exige | Comment le montrer dans CETTE étude |
|---|---|---|
| **C1 Pensée critique** | Évaluer la qualité et la fiabilité des données ; identifier biais, incohérences, limites ; vérifier ce que produit l'IA ; comparer avec des sources scientifiques ; distinguer faits, hypothèses, interprétations | Indicateur TI « en cours de revue » ; zéros « par hypothèse » ; décalage des dates ; corrélation ≠ causalité ; faire vérifier les calculs d'une IA par une autre ; tableau « vérifiée / à corriger / inexistante » pour les références ; erreurs de l'IA repérées et corrigées (en garder des captures) |
| **C2 Communication** | Présentation structurée ; problématique pertinente ; graphiques et indicateurs lisibles ; conclusions argumentées ; règles de citation | Plan imposé respecté ; graphiques titrés avec unités et source ; références en APA 7 ; un message clé par diapo |
| **C3 Collaboration** | Plateforme collaborative (pas Google Docs) ; répartir les tâches ; suivre les contributions ; mutualiser recherches et analyses ; présenter la contribution des membres | Travail individuel : le dire clairement, et montrer quand même un tableau Notion/Trello avec tâches, échéances, statut, bibliothèque partagée Zotero, journal de bord des prompts ; les IA comme « assistants » dont on trace l'apport |
| **C4 Créativité** | Rendre les données compréhensibles ; visuels originaux ; infographie ; recommandations innovantes et réalistes ; l'IA assiste sans remplacer | Carte de France des départements ; infographie Napkin ; générer 10 problématiques et en retenir une (exercice du cours) ; recommandations concrètes pour les collectivités |

Le cours rappelle l'erreur à éviter pour chaque C : C1 « copier une réponse sans vérification », C2 « faire rédiger tout le travail par l'IA », C3 « ne pas tracer qui a fait quoi », C4 « retenir la première idée proposée ».

## A6. Plan imposé du document écrit (5 pages minimum)

| Partie | Contenu attendu | Volume conseillé |
|---|---|---|
| 1. Introduction et présentation du contexte | Enjeu des déchets ménagers en France, cadre réglementaire, actualité, intérêt du sujet | ½ page |
| 2. Problématique et objectifs | Question centrale, objectifs, hypothèses (H1, H2, H3) | ⅓ page |
| 3. Présentation et description du jeu de données | Nom, producteur, lien, date de publication, période, format, volume, variables, licence | ½ page |
| 4. Méthodologie d'analyse | Collecte, préparation (nettoyage, jointure), indicateurs calculés, outils, vérifications | ½ page |
| 5. Résultats et interprétation | Tableaux, graphiques, carte ; tendances, comparaisons, corrélation ; ce que cela veut dire | 1 page ½ |
| 6. Discussion critique et limites | Limites des données, biais, précautions d'interprétation, comparaison avec la littérature | ½ page |
| 7. Recommandations et perspectives | 3 ou 4 recommandations concrètes, prolongements possibles | ½ page |
| 8. Application de la méthode des 4C | Un paragraphe par C avec exemples concrets | ½ page |
| 9. Outils collaboratifs et d'IA mobilisés | Tableau : outil, usage, ce qui a été vérifié | ⅓ page |
| 10. Références bibliographiques et sources | Au moins 10 références en APA 7 avec identifiant | hors décompte |

Illustrations obligatoires : tableaux, graphiques, indicateurs, captures ou visualisations issues des données. Annexes possibles (tableaux complets, captures de l'espace collaboratif, historique des prompts).

## A7. Plan imposé du diaporama (14 diapositives minimum)

| Diapo | Titre | Contenu exigé |
|---|---|---|
| 1 | Page de garde | Intitulé de l'étude ; nom et prénom ; formation et année universitaire ; date de présentation |
| 2 | Contexte et justification | Sujet, intérêt, actualité |
| 3 | Problématique et objectifs | Question centrale, objectifs, hypothèses |
| 4 | Présentation du jeu de données | Nom ; producteur ; **lien direct data.gouv.fr** ; date de publication et période couverte ; format et volume |
| 5 | Méthodologie | Collecte, préparation, traitement, analyse |
| 6 | Exploration et analyse (1) | Indicateurs, tableaux, graphiques |
| 7 | Exploration et analyse (2) | Suite des résultats |
| 8 | Interprétation des résultats | Tendances, corrélations éventuelles, enseignements |
| 9 | Discussion et regard critique | Limites, biais, difficultés, précautions |
| 10 | Recommandations et pistes d'action | Propositions concrètes fondées sur les résultats |
| 11 | Application des 4C | Pensée critique, communication, collaboration, créativité |
| 12 | Recherche documentaire et scientifique (**obligatoire**) | Articles scientifiques, publications universitaires, revues, rapports institutionnels, travaux de recherche, ouvrages ; expliquer comment ils contextualisent, vérifient ou approfondissent les résultats |
| 13 | Fiabilité des sources documentaires (**obligatoire**) | Pour chaque source : auteur ou organisme, nature, institution ou revue, date, éléments de crédibilité. Privilégier publications évaluées par les pairs, organismes publics, institutions de recherche, organisations internationales |
| 14 | Références et identifiants académiques (**obligatoire**) | Au moins 10 références vérifiables : DOI, ISBN, ISSN, HAL ou autre identifiant reconnu. Chaque source avec auteur, titre, date et lien ou identifiant. **Ne jamais inventer un identifiant** |

Conseil : ajouter une diapo 15 « Infographie de synthèse » et une diapo 16 « Déclaration d'usage de l'IA » (autorisé : « 14 minimum »).

## A8. L'infographie

Doit présenter : la problématique, les données exploitées, les principaux indicateurs, les résultats essentiels, les conclusions et recommandations. Visuellement attractive, lisible, cohérente et **fidèle aux données**. Intégrée au diaporama ou présentée à part.

## A9. L'exposé oral

- 15 minutes **maximum**, présentation claire, structurée et dynamique, respect du temps.
- Maîtrise de la problématique et des résultats ; capacité à justifier les choix méthodologiques ; capacité à répondre aux questions de l'enseignant.

Minutage conseillé : contexte et problématique 2 min ; données et méthode 2 min 30 ; résultats et interprétation 5 min ; limites 1 min 30 ; recommandations 1 min 30 ; 4C, sources et conclusion 2 min 30.

## A10. Critères d'évaluation

**Consigne du contrôle final** : pertinence de la problématique et du choix des données ; qualité de l'exploitation et de l'analyse ; rigueur de la recherche documentaire et scientifique ; fiabilité et traçabilité des références ; mobilisation effective des 4C ; utilisation responsable de l'IA ; qualité du document écrit et du diaporama ; créativité et qualité de l'infographie ; qualité de l'oral et capacité à argumenter.

**Grille du cours (projet final, sur 20, à titre indicatif)** : problématique et méthode 4 pts (claire, située, réalisable) ; recherche documentaire 4 pts (références vérifiées, variées) ; esprit critique et vérification 4 pts (erreurs repérées, sources contrôlées) ; qualité rédactionnelle et bibliographie 3 pts (APA 7, cohérence) ; déclaration des usages de l'IA 2 pts (précise et honnête) ; soutenance et support 3 pts (clarté, maîtrise).

## A11. Règles du cours sur l'IA (à respecter et à citer)

**Méthode de vérification en 5 étapes (recueil)**
1. Distinguer : faits établis, hypothèses, estimations, recommandations.
2. Contrôler : chaque chiffre, citation, référence, DOI et URL dans la source primaire.
3. Recouper : au moins deux sources indépendantes ; privilégier publications scientifiques et organismes institutionnels.
4. Signaler : toute référence non confirmée ; ne jamais en inventer.
5. Valider : décision finale par un humain.

**Vérifier qu'une référence existe (corrigé du cas 5)** : repérer le DOI ; tester https://doi.org/ + DOI puis chercher titre et auteurs dans Crossref ; comparer auteurs, revue, année, volume, pages avec la notice officielle ; contrôler la revue (ISSN, DOAJ) et l'auteur (ORCID, HAL) ; classer « vérifiée / à corriger / inexistante », avec preuve. Erreur fréquente : se fier à la plausibilité d'une référence.

**Auditer une réponse d'IA (corrigé du cas 14)** : découper en affirmations ; pour chacune, fait, opinion ou interprétation ? ; chercher chaque source citée dans Scholar, Crossref, Cairn ; marquer confirmé / partiellement exact / invérifiable / inventé ; réécrire en gardant uniquement l'information confirmée. Erreur fréquente : demander à l'IA de se vérifier elle-même.

**Identifiants** : DOI (objet numérique, forme 10.xxxx/…), ORCID (chercheur), ISBN (livre, 10 ou 13 chiffres), ISSN (revue, XXXX-XXXX), HAL. Un DOI ne prouve pas la qualité ; une plateforme sérieuse ne dispense pas de vérifier.

**Analyse de données (cours, partie H)** : nettoyer, décrire, visualiser, interpréter ; demander à l'IA d'expliquer chaque calcul ; corrélation n'est pas causalité ; jamais de données personnelles sans anonymisation.

**Mise en concurrence des assistants (recueil)** : faire critiquer la réponse d'un assistant par un autre, puis réinjecter les critiques. Aucun assistant n'est « le meilleur » dans l'absolu.

**Exercice en trois temps (recueil)** : prompt initial, puis prompt amélioré CONTEXTE-V, puis prompt expert après analyse critique des premières réponses. Grille comparative en 10 critères : compréhension du contexte, respect des consignes, qualité du raisonnement, pertinence des recommandations, qualité des sources, vérifiabilité des références, exhaustivité, qualité rédactionnelle, identification des limites, utilité professionnelle.

**Charte : 10 bonnes pratiques** : connaître le règlement ; déclarer ses usages de l'IA ; vérifier chaque information et chaque source ; ne jamais inventer ni accepter une référence non contrôlée ; protéger données personnelles et travaux confidentiels ; citer et respecter la propriété intellectuelle ; garder la responsabilité intellectuelle ; comparer plusieurs réponses et outils ; conserver brouillons et historique de prompts ; utiliser l'IA pour apprendre, pas pour contourner.

**Hallucinations et biais** : réponses plausibles mais fausses, références et DOI inventés (parade : vérifier à la source) ; biais algorithmiques, sur-représentation de l'anglais et de l'Occident (parade : comparer, varier les prompts). Les détecteurs d'IA ne sont pas fiables ; la meilleure garantie est la traçabilité (brouillons, notes, historique).

---

# PARTIE B. LES DONNÉES

## B1. Jeux de données principaux (déjà téléchargés)

Fichiers prêts dans `Gestion/Pratiques de l'IA/Etude de cas dechets/donnees/`, notamment `Donnees-dechets-preparees.xlsx` (un onglet par jeu, colonnes en français, onglet « Lisez-moi », aucun calcul fait).

**1. SINOE® – Chiffres-clés DMA (hors gravats)** : jeu principal
- Lien : https://www.data.gouv.fr/datasets/sinoe-r-chiffres-cles-dma-hors-gravats
- Producteur : ADEME (Agence de la transition écologique), base SINOE®
- Fiche data.gouv créée le 25/03/2020, mise à jour le 16/12/2026 ; Licence Ouverte v2
- Période : années impaires 2009 à 2023 (enquête collecte ADEME tous les deux ans)
- Format et volume : CSV, 68 Ko, 800 lignes, 8 variables (code et nom de région, code et nom de département, ratio DMA en kg/hab/an, année, tonnage DMA, population)
- Définition : DMA = ordures ménagères résiduelles (OMR) + collectes séparées + déchèteries, ménages et « assimilés » (déchets d'entreprises collectés par le service public), hors gravats

**2. Nombre d'habitants couverts par la tarification incitative** : jeu croisé
- Lien : https://www.data.gouv.fr/datasets/nombre-dhabitants-couverts-par-la-tarification-incitative
- Producteur : Ecolab, ministère de la Transition écologique, à partir de données ADEME
- Publié le 26/10/2026 ; Licence Ouverte
- Période : une seule date, 1er janvier 2020
- Format et volume : 2 CSV (110 départements dont DROM ; 19 régions) + description des champs
- Variables : date de mesure, code et nom du département, nombre d'habitants en TI
- Avertissements du producteur : indicateur « en cours de revue » ; départements sans collectivité recensée mis à 0 « par hypothèse » ; intercommunalités sur plusieurs départements rattachées au département majoritaire

**3. SINOE® – Tonnage DMA par type de déchet** : complément
- Lien : https://www.data.gouv.fr/datasets/sinoe-r-tonnage-dma-par-type-de-dechet
- Producteur : ADEME ; années impaires 2009 à 2019 ; CSV, 4 181 lignes
- Types : ordures ménagères résiduelles, matériaux recyclables, déchets verts et biodéchets, encombrants, déchets dangereux (y compris DEEE), déblais et gravats, autres

## B2. Autres jeux data.gouv.fr en cas de besoin

Tous produits par l'ADEME (SINOE®), mêmes années impaires :
- Répartition des tonnages de DMA par type de collecte (OMR, séparée, déchèterie) : https://www.data.gouv.fr/datasets/sinoe-r-repartition-des-tonnages-de-dma-collectes-par-type-de-collecte
- Performance de collecte OMA par type de déchet et par département : https://www.data.gouv.fr/datasets/sinoe-r-performance-de-collecte-oma-par-type-de-dechet-et-par-departement
- Destination des DMA collectés par type de traitement (recyclage, incinération, stockage…) : https://www.data.gouv.fr/datasets/sinoe-r-destination-des-dma-collectes-par-type-de-traitement
- Destination des OMA collectés par type de traitement : https://www.data.gouv.fr/datasets/sinoe-r-destination-des-oma-collectes-par-type-de-traitement
- Chiffres-clés DMA (avec gravats) : https://www.data.gouv.fr/datasets/sinoe-r-chiffres-cles-dma-avec-gravats
- Chiffres-clés OMA 2009-2017 : https://www.data.gouv.fr/datasets/sinoe-r-chiffres-cles-oma-2009-2017
- Chiffres-clés déchèteries (hors gravats) : https://www.data.gouv.fr/datasets/sinoe-r-chiffres-cles-decheteries-hors-gravats
- Annuaire des déchèteries DMA : https://www.data.gouv.fr/datasets/sinoe-r-annuaire-des-decheteries-dma
- Bilan des matrices des coûts par département : https://www.data.gouv.fr/datasets/sinoe-r-bilan-des-matrices-des-couts-par-departement

Exemple local (une intercommunalité d'Île-de-France, utile pour illustrer) :
- Grand Paris Seine Ouest, tonnages annuels des DMA depuis 2017 : https://www.data.gouv.fr/datasets/tonnages-annuels-des-dechets-menagers-et-assimiles-collectes-depuis-2017
- Grand Paris Seine Ouest, coûts annuels par habitant depuis 2017 : https://www.data.gouv.fr/datasets/couts-annuels-par-habitant-des-dechets-menagers-et-assimiles-collectes-depuis-2017

Pour chercher d'autres jeux : https://www.data.gouv.fr/datasets/?q=déchets

## B3. Limites connues des données (pour la partie critique)

- **Dates décalées** : TI mesurée au 01/01/2020 ; déchets en années impaires (2019, 2021). Pas de série temporelle de la TI : impossible de faire un « avant / après » par département avec ces seules données.
- **Indicateur TI « en cours de revue »** et zéros posés par hypothèse.
- **Maille** : la TI est décidée par l'intercommunalité ; un département mélange des zones avec et sans TI (effet de dilution).
- **Facteurs de confusion** : tourisme, ruralité et déchets verts, densité urbaine, revenus, part des déchets d'entreprises dans les DMA, nombre de déchèteries.
- **Effet d'année** : 2021 marquée par la crise sanitaire.
- **Méthode** : changements de périmètre de collecte d'une enquête à l'autre ; 99 à 101 départements selon l'année ; 11 territoires de la feuille TI (surtout outre-mer) sans population 2021 dans SINOE.
- **Effet de bord possible** : la TI peut déplacer des déchets vers les déchèteries, le brûlage ou les dépôts sauvages (à chercher dans la littérature, pas dans ces données).

---

# PARTIE C. MÉTHODE DE TRAVAIL AVEC LES IA

1. **Un outil par étape**, choisi dans le document 2. Jamais Claude.
2. **Commencer chaque conversation** en collant la partie A (ou au moins A1 à A7), puis le prompt de l'étape.
3. **Travailler par étapes** : un prompt, une vérification, puis l'étape suivante.
4. **Mettre en concurrence** : soumettre les résultats importants (calculs, références) à une deuxième IA pour critique (prompt 4).
5. **Tout tracer** : garder l'historique des conversations, faire des captures des erreurs repérées. C'est ta preuve de pensée critique et d'usage responsable.
6. **Exercice en trois temps** (recueil) : pour au moins un prompt, garde la version 1 (naïve), la version 2 (CONTEXTE-V) et la version 3 (corrigée après critique). Montre-les à l'oral : c'est exactement ce que le cours attend.
7. **Toi seul valides** chaque chiffre et chaque référence avant de les mettre dans le dossier.

Ordre conseillé : 0 (organisation) → 1 (problématique) → 2 (données) → 3 (analyse) → 4 (contre-vérification) → 5 (recherche documentaire) → 6 (vérification des références) → 7 (rédaction) → 8 (diaporama) → 9 (infographie) → 10 (déclaration IA) → 11 (oral) → 12 (relecture finale).

---

# PARTIE D. PROMPTS CONTEXTE-V, ÉTAPE PAR ÉTAPE

Méthode CONTEXTE-V du guide de F. Cavazza (2025), version à 9 éléments : **C**ontexte, **O**bjectif, **N**iveau d'expertise, **T**âche, **E**xemples, **X**-contraintes, **T**onalité, **E**ncodage (format), **V**érification. Le recueil du cours en utilise une version à 5 éléments (Rôle, Contexte, Tâche, Format, Contraintes) qui y correspond.

Chaque prompt est prêt à copier-coller. Les crochets [ ] signalent ce que tu dois coller (un résultat d'une étape précédente).

---

## Prompt 0. Organiser le travail dans l'outil collaboratif

*Outil conseillé : ChatGPT ou Gemini, puis Notion ou Trello. Compétence : C3.*

**(C) Contexte** : Je suis étudiant en L3 Gestion et Management Responsable. Je réalise seul une étude de cas notée pour le cours « Pratiques de l'intelligence artificielle » : analyse de jeux de données data.gouv.fr sur les déchets ménagers et la tarification incitative, avec un dossier de 5 pages, un diaporama de 14 diapositives, une infographie Napkin AI, 10 références académiques vérifiées, une déclaration d'usage de l'IA et un oral de 15 minutes. L'oral a lieu dans 1 à 2 jours. La consigne exige d'utiliser un outil collaboratif autre que Google Docs et de montrer la répartition et le suivi des tâches.

**(O) Objectif** : Obtenir la structure complète d'un espace de travail Notion (ou d'un tableau Trello) que je pourrai créer en 15 minutes et montrer comme preuve de collaboration et de suivi.

**(N) Niveau** : Agis en tant que chef de projet expérimenté en gestion de projets étudiants et en méthodes agiles (Kanban).

**(T) Tâche** :
1. Propose les colonnes du tableau (par exemple : À faire, En cours, À vérifier, Terminé).
2. Liste toutes les tâches du projet sous forme de cartes, avec pour chacune : titre, description en une phrase, outil utilisé, durée estimée, échéance, livrable associé, compétence 4C mobilisée.
3. Propose une page « Journal de bord IA » (date, outil, prompt, résultat, ce que j'ai vérifié ou corrigé).
4. Propose une page « Bibliothèque de sources » (titre, auteur, type, identifiant, statut de vérification, utilisée dans quelle partie).
5. Explique comment, en travaillant seul, je peux quand même démontrer la compétence « collaboration » (par exemple : IA traitées comme assistants tracés, partage en lecture à l'enseignant, bibliothèque Zotero, demande de relecture à un camarade).

**(E) Exemples** : Une carte type : « Calculer la part de population en TI par département | Excel + ChatGPT | 30 min | mercredi soir | Dossier partie 5, diapo 6 | C1, C4 ».

**(X) Contraintes** : Pas de Google Docs. Planning réaliste pour un oral dans 1 à 2 jours. Pas plus de 25 cartes.

**(T) Tonalité** : Pratique et concise.

**(E) Encodage** : Un tableau Markdown des cartes, puis la structure des deux pages en listes.

**(V) Vérification** : Vérifie que chaque livrable obligatoire (dossier, diaporama, lien des données, preuve collaborative, 10 références, infographie, déclaration IA) correspond à au moins une carte, et signale ce qui manquerait.

---

## Prompt 1. Choisir et affiner la problématique

*Outil conseillé : ChatGPT ou Mistral. Compétences : C4 et C2. Reprend l'exercice du cours « générer 10 problématiques et en retenir 2 ».*

**(C) Contexte** : [Colle la partie A]. Je dispose de trois jeux de données : tonnages de déchets ménagers et assimilés par département et kg par habitant (ADEME, années impaires 2009-2023) ; nombre d'habitants couverts par la tarification incitative par département (Ecolab, au 1er janvier 2020) ; tonnages par type de déchet (ADEME, 2009-2019).

**(O) Objectif** : Choisir une problématique claire, pertinente, réalisable avec ces seules données en 1 à 2 jours, et qui permette un oral de 15 minutes.

**(N) Niveau** : Agis en tant que directeur de mémoire en sciences de gestion et en politiques publiques environnementales, exigeant sur la méthode.

**(T) Tâche** :
1. Propose 10 problématiques différentes à partir de ces données.
2. Évalue chacune sur 4 critères notés de 1 à 5 : clarté, intérêt pour un public de gestion, faisabilité avec les données disponibles, richesse pour la partie critique.
3. Retiens les 2 meilleures et explique pourquoi.
4. Pour la meilleure, formule : le constat de départ, la question centrale, 3 objectifs et 3 hypothèses testables (H1, H2, H3).
5. Indique, pour chaque hypothèse, quel calcul ou quel graphique permettra de la tester.

**(E) Exemples** : Style de problématique attendu : « La tarification incitative permet-elle vraiment de réduire la production de déchets ménagers ? Une analyse des départements français (2009-2023) ».

**(X) Contraintes** : Ne propose aucune hypothèse qu'on ne peut pas tester avec ces données. Ne cite aucune source.

**(T) Tonalité** : Académique et claire.

**(E) Encodage** : Tableau des 10 problématiques avec les notes, puis la problématique retenue détaillée.

**(V) Vérification** : Pour la problématique retenue, liste ses deux principales faiblesses et comment les assumer dans la partie « limites ».

---

## Prompt 2. Décrire et préparer les données

*Outil conseillé : ChatGPT (analyse de données) ou Gemini, avec le fichier `Donnees-dechets-preparees.xlsx` joint. Compétence : C1.*

**(C) Contexte** : Je réalise une étude de cas universitaire à partir de jeux de données data.gouv.fr. Le fichier Excel joint contient un onglet « Lisez-moi » et trois onglets : « DMA par département » (ADEME, années impaires 2009-2023), « Tarification incitative » (Ecolab, au 01/01/2020) et « DMA par type de déchet » (ADEME, 2009-2019).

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

---

## Prompt 3. Analyser les données (cœur de l'étude)

*Outil conseillé : ChatGPT (analyse de données) ou Google Colab avec Gemini, fichier Excel joint. Compétences : C1 et C4.*

**(C) Contexte** : [Colle la partie A]. Le fichier Excel joint contient les données décrites. Ma problématique est : [colle la problématique et les hypothèses retenues au prompt 1].

**(O) Objectif** : Obtenir des résultats chiffrés fiables, des graphiques lisibles et une interprétation honnête qui distingue faits, hypothèses et interprétations.

**(N) Niveau** : Agis en tant qu'analyste de données spécialisé dans les politiques publiques environnementales et l'économie des déchets, et en tant que méthodologue universitaire. Explique chaque calcul pour que je puisse le refaire et le justifier à l'oral devant l'enseignant.

**(T) Tâche** :
1. **Tendance nationale** : DMA en kg/hab de 2009 à 2023 (somme des tonnages divisée par la somme des populations, pour chaque année). Courbe. Variation en % sur la période.
2. **Disparités** : moyenne, médiane, minimum, maximum, écart-type des kg/hab par département en 2023 ; les 10 départements les plus et les moins producteurs.
3. **Couverture TI** : part de la population en TI par département (habitants TI divisés par la population 2021). Combien de départements à 0 % ? Classement des 10 premiers. Part nationale.
4. **Comparaison de groupes** : 4 groupes (0 % ; moins de 20 % ; 20 à 50 % ; plus de 50 %). Pour chacun : nombre de départements, moyenne des kg/hab en 2019, 2021 et 2023, évolution moyenne depuis 2009. Tableau et diagramme en barres.
5. **Corrélation** : nuage de points part en TI (X) contre kg/hab 2021 (Y), avec droite de tendance ; coefficients de Pearson et de Spearman ; R². Même chose avec l'évolution 2009-2023.
6. **Composition** (onglet par type, 2019) : part des ordures ménagères résiduelles et des recyclables dans chaque groupe TI.
7. **Carte** : prépare un tableau « code département, part TI, kg/hab 2021 » prêt à importer dans Datawrapper ou Khartis.
8. **Interprétation** : pour chaque résultat, « Constat chiffré », « Ce que cela suggère », « Prudence ».
9. **Hypothèses** : pour H1, H2, H3, dis si les données les confirment, les infirment ou ne permettent pas de conclure.

**(E) Exemples** : « Constat : les départements où plus de 20 % de la population est en TI produisent en moyenne X kg/hab, contre Y dans ceux sans TI. Suggère : un effet possible de la TI. Prudence : ces départements sont aussi plus ruraux ; corrélation n'est pas causalité. »

**(X) Contraintes** :
- Chiffres issus uniquement du fichier. Aucune valeur inventée ou arrondie sans le dire.
- Montrer le code ou la formule de chaque calcul.
- Aucune référence bibliographique, aucun chiffre extérieur.
- Rappeler « corrélation n'est pas causalité » quand c'est pertinent.

**(T) Tonalité** : Neutre, précise, pédagogique.

**(E) Encodage** : Sections numérotées 1 à 9. Graphiques PNG téléchargeables, chacun avec titre, axes nommés, unités et la mention « Source : ADEME (SINOE®) et Ecolab, data.gouv.fr ». Tableaux en Markdown. Terminer par un tableau récapitulatif des chiffres clés (indicateur, valeur, année, source).

**(V) Vérification** : Auto-contrôle final : totaux et moyennes cohérents, effectifs de chaque groupe additionnés égaux au nombre de départements joints, liste des calculs dont tu n'es pas sûr et de ce que je dois revérifier dans Excel.

---

## Prompt 4. Faire contre-vérifier l'analyse par une autre IA

*Outil conseillé : une IA différente de celle du prompt 3 (par exemple Gemini si tu as utilisé ChatGPT). Compétence : C1. C'est la « mise en concurrence » du recueil.*

**(C) Contexte** : Pour une étude de cas universitaire sur les déchets ménagers et la tarification incitative, une autre IA a produit l'analyse ci-dessous à partir des données jointes : [colle les résultats du prompt 3 et joins le même fichier Excel].

**(O) Objectif** : Détecter les erreurs de calcul, de méthode ou d'interprétation avant que je les présente devant un enseignant.

**(N) Niveau** : Agis en tant que statisticien relecteur, sceptique et rigoureux, chargé d'évaluer un travail.

**(T) Tâche** :
1. Recalcule indépendamment 5 chiffres clés et compare.
2. Découpe l'interprétation en affirmations ; classe chacune en fait vérifiable, hypothèse ou interprétation ; marque-la confirmée, partiellement exacte, non vérifiable ou fausse.
3. Repère les erreurs de raisonnement (causalité abusive, généralisation, effet de structure, moyenne non pondérée…).
4. Propose les corrections.

**(E) Exemples** : « Affirmation : “la TI réduit les déchets de 10 %”. Type : interprétation. Statut : non vérifiable, car il s'agit d'une comparaison entre départements et non d'un avant / après. »

**(X) Contraintes** : Ne reprends pas les chiffres de l'autre IA sans les recalculer. Ne cite aucune source.

**(T) Tonalité** : Critique et constructive.

**(E) Encodage** : Tableau des vérifications (chiffre, valeur annoncée, valeur recalculée, écart, verdict), puis tableau des affirmations.

**(V) Vérification** : Termine par une note de fiabilité globale sur 10 et les 3 points à corriger en priorité.

*Astuce : fais une capture d'écran des erreurs trouvées ; c'est une preuve concrète de pensée critique pour la diapo 11.*

---

## Prompt 5. Recherche documentaire et scientifique

*Outil conseillé : Perplexity, Consensus, Gemini avec recherche ou ChatGPT avec recherche web, puis Google Scholar, HAL et Cairn à la main. Compétences : C1 et C2.*

**(C) Contexte** : [Colle la partie A1 et A2]. Je dois présenter au moins 10 références académiques vérifiables (DOI, ISBN, ISSN, HAL…) pour contextualiser, vérifier et approfondir mes résultats. Mes principaux résultats sont : [colle le tableau récapitulatif du prompt 3].

**(O) Objectif** : Constituer une bibliographie variée et fiable : articles scientifiques évalués par les pairs, travaux universitaires (thèses, HAL), rapports institutionnels (ADEME, ministère, Cour des comptes, Commission européenne, OCDE, Eurostat), textes réglementaires et ouvrages de référence.

**(N) Niveau** : Agis en tant que documentaliste universitaire spécialisé en économie de l'environnement et en gestion des déchets.

**(T) Tâche** :
1. Propose des mots-clés en français et en anglais et des équations de recherche avec opérateurs (ET, OU, guillemets) pour Google Scholar, HAL, Cairn et OpenAlex.
2. Trouve au moins 15 sources réelles réparties en : effets de la tarification incitative (pay-as-you-throw, unit pricing) sur les quantités de déchets ; effets secondaires (dépôts sauvages, déchèteries, tourisme des déchets) ; contexte français (réglementation, objectifs nationaux de réduction et de couverture en TI, bilans ADEME) ; contexte européen ; méthodologie (corrélation, causalité, données publiques).
3. Pour chacune : auteurs, année, titre, revue ou éditeur ou institution, type de document, identifiant (DOI, ISBN, ISSN, HAL, URL officielle), lien, et en une phrase ce qu'elle apporte à mon étude (contextualiser, vérifier ou approfondir quel résultat).
4. Indique pour chaque source si tu as pu ouvrir la page ou la notice.

**(E) Exemples** : « Auteur(s) (année). Titre. *Revue*, volume(numéro), pages. https://doi.org/… | Type : article évalué par les pairs | Apport : compare l'effet de la TI sur les ordures résiduelles, à mettre en regard de mon tableau par groupe. »

**(X) Contraintes** :
- **N'invente jamais un auteur, un titre, un DOI ou un identifiant.** Si tu n'es pas certain qu'une référence existe, écris « À VÉRIFIER » ou ne la mets pas.
- Donne uniquement des liens que tu as réellement consultés.
- Privilégie les publications évaluées par les pairs, les organismes publics et les organisations internationales.
- Au moins 4 sources en français.

**(T) Tonalité** : Rigoureuse.

**(E) Encodage** : Tableau Markdown : n°, référence complète APA 7, type, identifiant, lien, apport, statut (consultée ou à vérifier).

**(V) Vérification** : Termine en rappelant les références que je dois vérifier en priorité, et comment (doi.org, Crossref, HAL, ISSN Portal).

*Ensuite : vérifie chaque référence toi-même (prompt 6), puis ajoute-la à Zotero avec le connecteur du navigateur.*

---

## Prompt 6. Vérifier les références (corrigé du cas 5 du cours)

*Outil conseillé : à faire surtout à la main avec doi.org, Crossref, HAL et ISSN Portal ; une IA peut t'aider à organiser. Compétence : C1.*

**(C) Contexte** : Voici les références trouvées pour mon étude de cas sur les déchets : [colle le tableau du prompt 5]. L'enseignant vérifie les identifiants et pénalise toute référence inventée.

**(O) Objectif** : N'avoir dans ma bibliographie que des références existantes, exactes et complètes, et en garder la preuve.

**(N) Niveau** : Agis en tant que bibliothécaire universitaire expert en identifiants académiques (DOI, ISBN, ISSN, ORCID, HAL).

**(T) Tâche** : Pour chaque référence :
1. Dis quel identifiant contrôler et où (https://doi.org/ + DOI ; search.crossref.org ; hal.science ; portal.issn.org ; catalogue de l'éditeur).
2. Liste les éléments à comparer avec la notice officielle : auteurs, titre, revue, année, volume, pages.
3. Prépare un tableau de suivi à remplir : vérifiée / à corriger / inexistante, avec la preuve (lien de la notice).
4. Signale les références qui paraissent suspectes (format de DOI anormal, revue inconnue, année incohérente).

**(E) Exemples** : « Réf. 3 | DOI 10.xxxx/… | tester https://doi.org/10.xxxx/… | doit mener à la page de l'éditeur | comparer auteurs et année | statut : ___ | preuve : ___ ».

**(X) Contraintes** : Ne considère jamais une référence comme vérifiée parce qu'elle « semble plausible ». Ne te vérifie pas toi-même : je ferai le contrôle.

**(T) Tonalité** : Méthodique.

**(E) Encodage** : Tableau Markdown de suivi.

**(V) Vérification** : Rappelle à la fin les 5 étapes de la méthode de vérification du cours.

---

## Prompt 7. Rédiger le dossier écrit, partie par partie

*Outil conseillé : ChatGPT, Gemini ou Mistral ; puis relecture avec LanguageTool ou DeepL Write. Compétence : C2. Conseil : une conversation, une partie à la fois, en recollant tes résultats vérifiés.*

**(C) Contexte** : [Colle la partie A]. Mes résultats vérifiés : [colle les résultats corrigés après les prompts 3 et 4]. Mes références vérifiées : [colle la liste validée au prompt 6]. Mes données : [colle la fiche descriptive du prompt 2].

**(O) Objectif** : Obtenir un brouillon structuré du dossier de 5 pages minimum, que je relirai, corrigerai et réécrirai avec mes mots, pour en rester l'auteur.

**(N) Niveau** : Agis en tant qu'enseignant-chercheur en sciences de gestion, spécialiste des politiques publiques environnementales, qui aide un étudiant de L3 à structurer un dossier universitaire.

**(T) Tâche** : Rédige la partie [numéro et titre, par exemple « 5. Résultats et interprétation »] du dossier, en respectant le plan imposé :
1. Introduction et contexte. 2. Problématique et objectifs. 3. Présentation du jeu de données. 4. Méthodologie. 5. Résultats et interprétation. 6. Discussion critique et limites. 7. Recommandations et perspectives. 8. Méthode des 4C. 9. Outils collaboratifs et d'IA mobilisés. 10. Références.
Indique où placer chaque tableau et chaque graphique (« [Insérer graphique 2 : nuage de points] »). Appelle les références dans le texte au format APA (Auteur, année).

**(E) Exemples** : Pour la partie 7, chaque recommandation suit le schéma : « Constat issu des résultats → Proposition concrète → Acteur concerné → Résultat attendu et indicateur de suivi ».

**(X) Contraintes** :
- Utiliser uniquement mes chiffres et mes références vérifiées. Aucune donnée ni source nouvelle.
- Distinguer faits, hypothèses et interprétations.
- Respecter le volume indiqué dans le cahier des charges pour la partie.
- Pas de formules creuses ni de jargon.

**(T) Tonalité** : Académique, claire, au niveau L3.

**(E) Encodage** : Texte en paragraphes, intertitres en gras, pas de listes à puces sauf pour les recommandations.

**(V) Vérification** : À la fin, liste chaque chiffre et chaque référence que tu as utilisés, pour que je les contrôle un par un.

*Après la rédaction : réécris avec tes mots, vérifie chaque chiffre, puis relis avec LanguageTool. Mise en page dans Word (Office 365 UVSQ) : page de garde, sommaire, numéros de page, légendes « Figure n : … Source : … ».*

---

## Prompt 8. Concevoir le diaporama (Gamma, PowerPoint ou Canva, pas Claude)

*Outil conseillé : Gamma (texte → diaporama). Version gratuite : 10 diapositives par génération, donc générer en deux fois (diapos 1 à 8, puis 9 à 16) ou ajouter les dernières à la main. Compétences : C2 et C4.*

**(C) Contexte** : Je présente un oral universitaire de 15 minutes, seul, pour le contrôle final du cours « Pratiques de l'intelligence artificielle » (L3 Gestion et Management Responsable, UVSQ, année 2026-2027). Sujet : « [titre de l'étude] ». Mon contenu : [colle ton plan ou les messages clés de chaque partie du dossier, avec les chiffres vérifiés].

**(O) Objectif** : Un support clair, visuel et professionnel qui respecte exactement le plan imposé par l'enseignant.

**(N) Niveau** : Agis en tant que designer de présentations académiques et de data storytelling.

**(T) Tâche** : Crée 16 diapositives :
1. Page de garde : titre de l'étude ; Joseph Vernin ; L3 Gestion et Management Responsable, UVSQ, 2026-2027 ; date de présentation.
2. Contexte et justification.
3. Problématique et objectifs (question centrale, objectifs, hypothèses).
4. Présentation des jeux de données : nom, producteur, lien data.gouv.fr, date de publication, période couverte, format et volume.
5. Méthodologie (schéma en 4 étapes : collecte, préparation, traitement, analyse).
6. Exploration et analyse (1) : tendance nationale + couverture TI.
7. Exploration et analyse (2) : comparaison des groupes + nuage de points.
8. Interprétation des résultats.
9. Discussion et regard critique.
10. Recommandations et pistes d'action.
11. Application de la méthode des 4C (4 blocs).
12. Recherche documentaire et scientifique : types de ressources et rôle de chacune.
13. Fiabilité des sources : tableau auteur ou organisme / nature / institution ou revue / date / crédibilité.
14. Références bibliographiques et identifiants académiques (au moins 10).
15. Infographie de synthèse (emplacement pour l'image Napkin).
16. Déclaration d'usage de l'IA et conclusion.

**(E) Exemples** : Chaque diapo = un titre-message (une phrase qui dit la conclusion, par exemple « Les départements en tarification incitative produisent moins de déchets, mais l'écart reste modéré »), puis 3 à 5 éléments maximum, et un emplacement pour graphique.

**(X) Contraintes** : Ne modifie aucun chiffre et n'ajoute aucune source. Pas plus de 40 mots par diapo (sauf 13 et 14). Laisse des emplacements pour mes graphiques. Couleurs sobres (vert, gris, blanc).

**(T) Tonalité** : Professionnelle et dynamique.

**(E) Encodage** : Diaporama exportable en PPTX et PDF.

**(V) Vérification** : Je vérifierai que chaque chiffre affiché correspond au dossier et que les 14 diapos obligatoires sont présentes dans l'ordre.

---

## Prompt 9. Infographie de synthèse (Napkin AI)

*Outil : Napkin AI (napkin.ai). Napkin transforme un texte en visuel : il faut lui coller un texte, pas un prompt. Compétence : C4.*

**Étape 1, dans ChatGPT ou Gemini (CONTEXTE-V) :**

**(C) Contexte** : J'ai terminé une étude de cas sur les déchets ménagers et la tarification incitative à partir de données ADEME et Ecolab (data.gouv.fr). Mes résultats : [colle le tableau récapitulatif des chiffres clés et les recommandations].
**(O) Objectif** : Un texte que je vais coller dans Napkin AI pour générer une infographie fidèle aux données.
**(N) Niveau** : Agis en tant que spécialiste de la visualisation de données et de la vulgarisation.
**(T) Tâche** : Rédige un texte de 120 à 150 mots en 5 blocs titrés : La question ; Les données ; 3 chiffres clés ; Ce qu'on retient ; Que faire ? (2 recommandations).
**(E) Exemples** : Bloc « 3 chiffres clés » sous la forme « X kg : déchets par habitant en 2023 ».
**(X) Contraintes** : Uniquement mes chiffres. Phrases courtes. Pas de source ajoutée.
**(T) Tonalité** : Claire et percutante.
**(E) Encodage** : 5 blocs avec un titre court chacun.
**(V) Vérification** : Liste à la fin chaque chiffre utilisé pour que je le compare au dossier.

**Étape 2, dans Napkin** : coller le texte ; sélectionner chaque bloc puis cliquer sur l'éclair pour générer un visuel ; choisir le style ; ajouter la mention « Source : ADEME (SINOE®), Ecolab, data.gouv.fr » ; exporter en PNG ou PDF ; vérifier chaque chiffre.

---

## Prompt 10. Déclaration d'usage de l'IA

*Outil conseillé : n'importe quelle IA, puis réécriture personnelle. Compte pour 2 points sur 20 dans la grille du cours.*

**(C) Contexte** : Je dois joindre à mon étude de cas une courte déclaration d'usage de l'IA, « précise et honnête » (outil, date, usage). Voici mon journal de bord : [colle ton journal : outil, date, ce que tu lui as demandé, ce que tu as vérifié ou corrigé]. J'ai aussi utilisé Claude (Anthropic), uniquement en amont, pour repérer et télécharger les jeux de données sur data.gouv.fr et organiser ma préparation (cahier des charges, prompts), sans l'utiliser pour l'analyse, la rédaction ni le diaporama.
**(O) Objectif** : Une déclaration de 150 à 200 mots, transparente, conforme à la charte du cours.
**(N) Niveau** : Agis en tant que référent intégrité académique d'une université.
**(T) Tâche** : Rédige la déclaration : outils utilisés, à quelles étapes, ce que l'IA a produit, ce que j'ai vérifié et comment, les erreurs de l'IA détectées, ce qui relève de mon propre travail, et ma responsabilité d'auteur.
**(E) Exemples** : « ChatGPT (OpenAI), 16/12/2026 : calculs statistiques à partir de mon fichier ; j'ai recalculé les moyennes dans Excel et corrigé une erreur de pondération. »
**(X) Contraintes** : N'ajoute aucun usage que je n'ai pas déclaré. Pas de formule vague.
**(T) Tonalité** : Sobre et honnête.
**(E) Encodage** : Un paragraphe suivi d'un tableau (outil, date, usage, vérification).
**(V) Vérification** : Vérifie que chaque outil cité dans le dossier et le diaporama figure dans la déclaration.

---

## Prompt 11. Préparer l'oral de 15 minutes et les questions de l'enseignant

*Outil conseillé : ChatGPT ou Gemini (mode vocal possible pour répéter), puis le Coach de présentation de PowerPoint. Compétence : C2.*

**(C) Contexte** : Je présente seul mon étude de cas en 15 minutes maximum devant l'enseignant, avec un diaporama de 16 diapositives. L'évaluation porte sur la clarté, le respect du temps, la maîtrise de la problématique et des résultats, la capacité à justifier mes choix méthodologiques et à répondre aux questions. Mon dossier : [colle le dossier ou son résumé]. Mon diaporama : [colle les titres et le contenu des diapos].
**(O) Objectif** : Être prêt à parler 15 minutes sans lire, et à répondre à toutes les questions difficiles.
**(N) Niveau** : Agis en tant que coach de prise de parole et membre de jury universitaire exigeant en méthodologie et en usage de l'IA.
**(T) Tâche** :
1. Propose un minutage diapo par diapo (total 14 min 30 au plus).
2. Pour chaque diapo, 3 à 4 phrases clés à dire, avec une transition vers la suivante.
3. Rédige une accroche de 20 secondes et une conclusion de 30 secondes.
4. Liste 15 questions probables de l'enseignant (choix des données, causalité, limites, vérification des références, usage de l'IA, 4C, pourquoi pas d'autres variables…) avec, pour chacune, une réponse courte et argumentée.
5. Pose-moi ensuite ces questions une par une et commente mes réponses.
**(E) Exemples** : Question : « Comment pouvez-vous affirmer que la TI réduit les déchets ? » Réponse : « Je ne l'affirme pas : j'observe une corrélation ; mes données ne permettent pas de prouver un lien de cause à effet, parce que… ».
**(X) Contraintes** : Pas de chiffres nouveaux. Phrases à l'oral, simples.
**(T) Tonalité** : Encourageante mais exigeante.
**(E) Encodage** : Tableau diapo / durée / phrases clés, puis liste des questions-réponses.
**(V) Vérification** : Vérifie que le total ne dépasse pas 15 minutes et que chaque diapo obligatoire est couverte.

---

## Prompt 12. Relecture finale de conformité

*Outil conseillé : une IA différente de celle de la rédaction. Compétence : C1.*

**(C) Contexte** : [Colle la partie A]. Voici mon dossier final : [joins le PDF ou colle le texte] et mon diaporama : [joins le PDF].
**(O) Objectif** : Vérifier que mon travail respecte 100 % de la consigne avant de le rendre.
**(N) Niveau** : Agis en tant que l'enseignant qui corrige ce contrôle, avec la consigne et la grille sous les yeux.
**(T) Tâche** :
1. Vérifie chaque exigence de la consigne (10 consignes générales, 7 livrables, 10 parties du dossier, 14 diapositives obligatoires, 4C, infographie, 10 identifiants, déclaration IA) : présente / partielle / absente.
2. Donne une note estimée sur 20 selon la grille du cours, avec justification par critère.
3. Liste les 5 améliorations les plus rentables à faire en moins d'une heure.
4. Signale toute affirmation non sourcée, tout chiffre incohérent entre dossier et diaporama, et toute référence au format douteux.
**(E) Exemples** : « Diapo 4 : lien data.gouv.fr présent, période couverte absente → partiel. »
**(X) Contraintes** : Sois strict. Ne réécris pas le travail.
**(T) Tonalité** : Franche et précise.
**(E) Encodage** : Tableau de conformité, puis note, puis liste d'améliorations.
**(V) Vérification** : Indique les points que tu n'as pas pu vérifier (par exemple les liens) pour que je les contrôle moi-même.

---

# PARTIE E. CHECK-LIST FINALE AVANT DE RENDRE

**Données**
- [ ] Lien data.gouv.fr de chaque jeu utilisé, dans le dossier (partie 3) et sur la diapo 4
- [ ] Producteur, date de publication, période, format, volume indiqués
- [ ] Chiffres du dossier = chiffres du diaporama = chiffres de l'infographie

**Dossier écrit**
- [ ] 5 pages minimum hors annexes et bibliographie
- [ ] Les 10 parties, dans l'ordre et avec les bons titres
- [ ] Tableaux et graphiques titrés, numérotés, avec unités et source
- [ ] Distinction faits / hypothèses / interprétations ; « corrélation n'est pas causalité »
- [ ] Partie 8 : les 4C avec exemples concrets
- [ ] Partie 9 : outils collaboratifs et IA (tableau outil / usage / vérification)
- [ ] Bibliographie APA 7

**Diaporama**
- [ ] 14 diapositives minimum dans l'ordre imposé (diapos 12, 13, 14 obligatoires)
- [ ] Conçu avec une IA autre que Claude (et c'est déclaré)
- [ ] Graphiques lisibles de loin

**Références**
- [ ] Au moins 10 références complètes (auteur, titre, date, identifiant ou lien)
- [ ] Chaque identifiant testé (doi.org, Crossref, HAL, ISSN Portal) ; aucune référence inventée
- [ ] Mélange : articles évalués par les pairs, rapports institutionnels, textes officiels, ouvrages

**Autres livrables**
- [ ] Infographie Napkin (problématique, données, indicateurs, résultats, recommandations)
- [ ] Preuve de l'espace collaboratif (lien partagé ou captures)
- [ ] Déclaration d'usage de l'IA (outils, dates, usages, vérifications)
- [ ] Historique des prompts conservé (annexe possible)

**Oral**
- [ ] Répété au moins une fois avec chrono : 15 minutes maximum
- [ ] Réponses prêtes aux questions sur la causalité, les limites, les sources et l'IA
