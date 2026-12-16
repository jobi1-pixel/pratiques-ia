# Les outils gratuits pour chaque étape de l'étude de cas « déchets »

Contrôle final de Pratiques de l'IA (Dr Diakité). Offres vérifiées le 16 décembre 2026 sur les sites des éditeurs ou dans la presse. Les offres changent souvent : en cas de doute, la page de prix de l'outil fait foi.

**Deux interdits de la consigne**
- **Claude** ne doit pas servir à concevoir le support de présentation.
- **Google Docs** ne compte pas comme outil collaboratif.

**Ton atout gratuit** : ton compte UVSQ donne accès à **Microsoft 365 (Office 365 A3)** : Word, Excel, PowerPoint, Teams, OneDrive (1 To), Forms. Connexion sur https://www.office.com avec ton adresse et ton mot de passe UVSQ (voir la page [Office 365 de l'UVSQ](https://www.uvsq.fr/office-365-a1-pour-les-etudiants-de-luvsq)). Ton ordinateur est sous Linux : utilise les versions en ligne d'Office dans le navigateur.

**Légende** : ★ = mon choix pour cette étape ; *Cours* = outil cité dans le cours du Dr Diakité ; *Plus* = outil que je te propose en plus du cours.

---

## Vue d'ensemble : un outil par étape

| Étape | Mon choix (gratuit) | Alternative gratuite |
|---|---|---|
| Organisation et preuve collaborative | Notion (offre Éducation) ou Trello | Microsoft Teams (UVSQ) |
| Problématique, cadrage | ChatGPT | Mistral Vibe (ex-Le Chat), Gemini |
| Analyse des données | ChatGPT (analyse de données) + Excel en ligne | Google Colab, Jamovi, LibreOffice Calc |
| Contre-vérification par une 2e IA | Gemini | Microsoft Copilot, Mistral |
| Graphiques et carte | Datawrapper | Khartis, Flourish |
| Recherche documentaire | Google Scholar + HAL + Perplexity | Consensus, Cairn (via la BU), OpenAlex |
| Vérification des références | doi.org + Crossref + ISSN Portal | OpenAlex, Unpaywall, DOAJ |
| Bibliographie | Zotero | ZoteroBib |
| Lecture de sources longues | NotebookLM | Gemini |
| Rédaction et correction | Word en ligne + LanguageTool | DeepL Write |
| Diaporama | Gamma | PowerPoint en ligne (Designer), Canva |
| Infographie | Napkin AI | Canva, Piktochart |
| Répétition de l'oral | Coach de présentation de PowerPoint | Mode vocal de ChatGPT ou Gemini |

---

## 1. Organisation et preuve de travail collaboratif (C3)

La consigne exige un outil autre que Google Docs, la répartition et le suivi des tâches, et une preuve (lien ou captures). Exemples cités par la consigne : Microsoft Teams, Notion, Trello, Miro, Padlet, Framapad.

### ★ Notion, offre Éducation
- **Lien** : https://www.notion.com/fr/students
- **Gratuit ?** Oui. L'offre Éducation est gratuite pour les étudiants d'un établissement d'enseignement supérieur accrédité, à condition que l'adresse principale du compte soit ton **adresse e-mail universitaire** (la carte étudiante ne suffit pas). Pages et blocs illimités, historique de 30 jours. À revalider chaque année. La version gratuite classique suffit aussi.
- **Pourquoi c'est cohérent** : cité dans la consigne. Il réunit au même endroit le tableau des tâches, le journal de bord des prompts IA et la bibliothèque de sources : c'est ta meilleure preuve pour C3 et pour la traçabilité que le cours réclame (« conserver brouillons et historique de prompts »).
- **Comment t'en servir** : crée une page « Étude de cas déchets » avec une base de données en vue **Tableau** (colonnes À faire / En cours / À vérifier / Terminé), une page « Journal de bord IA » et une page « Sources ». Le prompt 0 du document 1 te donne toutes les cartes. Partage la page en lecture (bouton Partager → Publier) et mets le lien dans le dossier.

### Trello
- **Lien** : https://trello.com
- **Gratuit ?** Oui, la version gratuite suffit largement pour un projet seul.
- **Pourquoi** : cité dans la consigne, très visuel (Kanban), parfait pour des captures d'écran claires de l'avancement.
- **Comment** : un tableau avec 4 listes, une carte par tâche, des étiquettes C1 à C4, des dates d'échéance, des cases à cocher.

### Microsoft Teams (compte UVSQ)
- **Lien** : https://teams.microsoft.com
- **Gratuit ?** Oui, inclus dans ton compte UVSQ.
- **Pourquoi** : cité dans la consigne, outil institutionnel de l'université, avec Planner pour les tâches et OneDrive pour les fichiers.
- **Comment** : crée une équipe « Étude de cas déchets », ajoute un onglet Planner pour les tâches et range tes fichiers dans l'onglet Fichiers.

### Padlet
- **Lien** : https://padlet.com
- **Gratuit ?** Oui, avec un nombre limité de tableaux dans la version gratuite.
- **Pourquoi** : cité dans la consigne ; pratique comme mur de veille (sources, captures, idées).

**À éviter** : **Miro**. Il est cité par la consigne, mais l'offre Éducation gratuite n'accepte plus de nouvelles demandes en ce moment, d'après le [centre d'aide Miro](https://help.miro.com/hc/fr/articles/360017730473). La version gratuite reste possible, mais elle est moins utile ici que Notion ou Trello.

---

## 2. Assistants IA conversationnels (problématique, analyse, rédaction)

Le cours présente ChatGPT, Gemini, Copilot, Le Chat, Perplexity et Grok, tous « freemium ». Le recueil conseille de **mettre en concurrence** deux assistants : l'un produit, l'autre critique.

### ★ ChatGPT (OpenAI)
- **Lien** : https://chatgpt.com
- **Gratuit ?** Oui. La version gratuite permet d'importer des fichiers, de faire de l'**analyse de données** (calculs et graphiques à partir d'un fichier Excel), de chercher sur le web et un peu de recherche approfondie, avec des quotas d'utilisation et un nombre limité de fichiers par jour ([TechRepublic, 2026](https://www.techrepublic.com/fr/article/news-what-is-free-chatgpt-2026/)).
- **Pourquoi** : le meilleur outil gratuit pour les prompts 2 et 3 (description et analyse des données). Il exécute du code Python, montre ses calculs et produit des graphiques téléchargeables.
- **Comment** : joins `Donnees-dechets-preparees.xlsx`, colle le prompt 3, demande « montre le code ». Si le quota est atteint, attends la réinitialisation ou passe à Gemini.

### ★ Gemini (Google), pour la contre-vérification
- **Lien** : https://gemini.google.com
- **Gratuit ?** Oui en version de base. **Offre étudiante** : Google propose en France **12 mois gratuits de Google AI Plus** aux étudiants vérifiés (via SheerID), **à activer avant le 31 décembre 2026**. Il faut donner un moyen de paiement, et l'abonnement devient payant après 12 mois si tu ne l'annules pas ([Journal du Geek, sept. 2026](https://www.journaldugeek.com/2026/09/05/google-offre-un-an-de-gemini-aux-etudiants/) ; page officielle : https://gemini.google/fr/students/).
- **Pourquoi** : une deuxième IA indépendante pour le prompt 4 (contre-vérifier les calculs de ChatGPT), et pour la recherche documentaire avec sources.
- **Comment** : joins le même fichier Excel et colle le prompt 4 avec les résultats de ChatGPT. Si tu actives l'offre, mets un rappel pour l'annuler avant la fin.

### Mistral Vibe (ex-Le Chat, Mistral AI)
- **Lien** : https://chat.mistral.ai (Le Chat a été renommé **Vibe** en mai 2026)
- **Gratuit ?** Oui, en version gratuite limitée sur le web et sur mobile. Pas de réduction étudiante annoncée.
- **Pourquoi** : IA française, cité dans le cours ; un bon troisième avis, notamment pour la rédaction en français.

### Microsoft Copilot
- **Lien** : https://copilot.microsoft.com (ou connecté avec ton compte UVSQ)
- **Gratuit ?** Oui, en version de base.
- **Pourquoi** : cité dans le cours (C2) ; s'intègre à l'écosystème Microsoft de l'UVSQ.

**Grok** est cité dans le cours, mais je ne le conseille pas ici : il n'apporte rien de plus pour ce travail.

---

## 3. Analyse des données (C1, C4)

Le cours (partie H) cite : Excel + Copilot, ChatGPT, Google Colab, Python, Orange, Power BI, Jamovi, JASP. Méthode : nettoyer, décrire, visualiser, interpréter ; demander à l'IA d'expliquer chaque calcul.

### ★ Excel en ligne (Microsoft 365 UVSQ)
- **Lien** : https://www.office.com
- **Gratuit ?** Oui avec ton compte UVSQ.
- **Pourquoi** : pour **recalculer toi-même** les chiffres clés de l'IA (moyennes, parts, corrélation avec `=COEFFICIENT.CORRELATION()`), faire des tableaux croisés dynamiques et des graphiques simples. C'est ta preuve de vérification.
- **Comment** : ouvre `Donnees-dechets-preparees.xlsx` dans OneDrive, ajoute une colonne « Part TI = habitants TI / population 2021 », puis un tableau croisé par groupe.

### Google Colab
- **Lien** : https://colab.research.google.com
- **Gratuit ?** Oui avec un compte Google.
- **Pourquoi** : cité dans le cours. Tu peux y exécuter le code Python proposé par ChatGPT pour vérifier qu'il donne les mêmes résultats, et Gemini y est intégré pour expliquer le code.

### Jamovi ou JASP
- **Liens** : https://www.jamovi.org et https://jasp-stats.org
- **Gratuit ?** Oui, logiciels libres, disponibles sous Linux.
- **Pourquoi** : cités dans le cours ; statistiques « clic-bouton » (corrélations, comparaisons de groupes) sans coder.

### LibreOffice Calc
- **Lien** : https://fr.libreoffice.org
- **Gratuit ?** Oui, logiciel libre, souvent déjà installé sous Linux. *Plus* : solution de secours hors ligne.

*Power BI Desktop, cité dans le cours, ne fonctionne pas sous Linux : je ne le conseille pas ici.*

---

## 4. Graphiques et carte (C2, C4)

Une carte de France par département est le visuel le plus parlant pour ce sujet, et c'est un bon point pour la créativité.

### ★ Datawrapper
- **Lien** : https://www.datawrapper.de
- **Gratuit ?** Oui : la version gratuite permet de créer graphiques et cartes choroplèthes, et de les exporter en PNG.
- **Pourquoi** : *Plus*. C'est l'outil des rédactions de presse : les graphiques sont propres, lisibles et sourcés. Il propose un fond de carte des départements français.
- **Comment** : « New Map » → choroplèthe → France → départements, puis colle les colonnes « code département ; part TI » (préparées au prompt 3, tâche 7). Ajoute le titre, la légende et la source.

### Khartis (Sciences Po)
- **Lien** : https://www.sciencespo.fr/cartographie/khartis/
- **Gratuit ?** Oui, outil gratuit du médialab et de l'atelier de cartographie de Sciences Po, dans le navigateur.
- **Pourquoi** : *Plus*. Il est conçu pour des cartes thématiques françaises sans compétence technique. Il est même référencé comme réutilisation sur data.gouv.fr.

### Flourish
- **Lien** : https://flourish.studio
- **Gratuit ?** Oui pour les visualisations publiques. *Plus* : graphiques animés si tu veux un effet à l'oral.

---

## 5. Recherche documentaire et scientifique (C1, C2)

Le cours cite : Google Scholar, Semantic Scholar, OpenAlex, BASE, CORE, DOAJ, HAL, Persée, OpenEdition, Cairn, ainsi qu'Elicit, Consensus, SciSpace, ResearchRabbit et Connected Papers. Rappel : un moteur augmenté (Perplexity, Consensus) **cite des sources qu'il faut vérifier une par une**.

### ★ Google Scholar
- **Lien** : https://scholar.google.fr
- **Gratuit ?** Oui.
- **Pourquoi** : cité dans le cours, c'est le point d'entrée le plus large. Le bouton « Citer » donne le format APA, et « Cité par » mène aux articles récents.
- **Comment** : cherche « tarification incitative » déchets, puis en anglais « pay-as-you-throw » OR « unit pricing » household waste. Filtre par date.

### ★ HAL (archive ouverte française)
- **Lien** : https://hal.science
- **Gratuit ?** Oui, en accès ouvert.
- **Pourquoi** : cité dans le cours. On y trouve des articles, thèses et rapports de chercheurs français, chacun avec un **identifiant HAL** (hal-0xxxxxxx), valable pour les 10 identifiants exigés.

### ★ Perplexity
- **Lien** : https://www.perplexity.ai
- **Gratuit ?** Oui en version de base. L'année de Pro offerte aux étudiants s'est arrêtée fin 2025 ; l'offre « Education Pro » coûte maintenant environ 10 $ par mois ([source](https://wikidocs.net/blog/@openwiki/32401/)). **La version gratuite suffit.**
- **Pourquoi** : cité dans le cours comme « moteur de recherche augmenté » ; il donne des sources cliquables. Idéal pour lancer le prompt 5.

### Consensus
- **Lien** : https://consensus.app
- **Gratuit ?** Oui : recherche dans plus de 400 millions d'articles scientifiques, avec des fonctions d'IA limitées. Réduction étudiante seulement sur la version Pro ([page de prix](https://consensus.app/.well-known/pricing.md)).
- **Pourquoi** : cité dans le cours (cas 9). Il ne cherche que dans des publications scientifiques et affiche souvent le DOI. Pose-lui une question du type « Does pay-as-you-throw reduce household waste? ».

### Cairn.info
- **Lien** : https://www.cairn.info (accès complet via le portail de la bibliothèque universitaire de l'UVSQ)
- **Gratuit ?** Recherche et résumés gratuits ; certains textes en accès libre ; le reste via l'abonnement de l'université.
- **Pourquoi** : le cours lui consacre une diapo : c'est la plateforme de référence en gestion et en économie. Les notices donnent souvent le DOI.

### OpenAlex et Semantic Scholar
- **Liens** : https://openalex.org et https://www.semanticscholar.org
- **Gratuit ?** Oui.
- **Pourquoi** : cités dans le cours ; bases ouvertes avec résumés, DOI, citations.

### Isidore
- **Lien** : https://isidore.science
- **Gratuit ?** Oui. *Plus* : moteur public français (CNRS) qui cherche à la fois dans HAL, OpenEdition, Persée, Cairn et les thèses en sciences humaines et sociales.

### Theses.fr
- **Lien** : https://theses.fr
- **Gratuit ?** Oui. *Plus* : toutes les thèses françaises. Une thèse est une source « élevée » selon le cours.

### ResearchRabbit et Connected Papers
- **Liens** : https://www.researchrabbit.ai et https://www.connectedpapers.com
- **Gratuit ?** Oui (Connected Papers limite le nombre de graphes par mois en gratuit).
- **Pourquoi** : cités dans le cours. À partir d'un bon article, ils trouvent les articles liés. Une capture de la carte des citations est aussi un joli visuel pour la diapo 12.

### Sites institutionnels (pour les rapports officiels)
Les liens directs sont gratuits : https://librairie.ademe.fr (publications de l'ADEME), https://www.legifrance.gouv.fr (lois), https://www.ccomptes.fr (Cour des comptes), https://eur-lex.europa.eu (droit européen), https://ec.europa.eu/eurostat (statistiques européennes), https://www.oecd.org (OCDE). Ce sont des « rapports institutionnels », une catégorie exigée pour la diapo 12.

---

## 6. Vérification des références et des identifiants (C1)

Le cours y consacre deux diapos et le corrigé du cas 5. La consigne : « Ne jamais inventer un DOI ».

| Outil | Lien | Usage |
|---|---|---|
| ★ doi.org | https://doi.org | Coller le DOI : il doit mener à la page de l'éditeur |
| ★ Crossref Search | https://search.crossref.org | Chercher par titre ou DOI ; comparer auteurs, revue, année |
| ★ ISSN Portal | https://portal.issn.org | Vérifier qu'une revue existe et son ISSN (consultation de base gratuite) |
| DataCite | https://search.datacite.org | DOI des jeux de données |
| Unpaywall | https://unpaywall.org | Trouver la version gratuite et légale d'un article à partir de son DOI |
| DOAJ | https://doaj.org | Vérifier qu'une revue en accès ouvert est sérieuse |
| ORCID | https://orcid.org | Vérifier qu'un auteur existe |
| Catalogue BnF | https://catalogue.bnf.fr | Vérifier l'ISBN d'un livre français |

Tous gratuits. **Comment faire** : pour chaque référence, ouvre doi.org puis Crossref, compare et note « vérifiée / à corriger / inexistante » dans ta page Notion « Sources », avec le lien de la notice comme preuve.

---

## 7. Gestion bibliographique

### ★ Zotero
- **Lien** : https://www.zotero.org (logiciel + connecteur pour navigateur, disponible sous Linux)
- **Gratuit ?** Oui, logiciel libre, avec 300 Mo de stockage en ligne gratuit.
- **Pourquoi** : le cours le recommande (cas 7) pour collecter depuis Scholar, Cairn, HAL ou Crossref et générer la bibliographie en **APA 7** dans Word. Une bibliothèque de groupe Zotero est aussi une preuve de « mutualisation des recherches » (C3).
- **Comment** : installe le connecteur, clique dessus sur chaque notice d'article, puis dans Word en ligne utilise le plugin Zotero (ou copie la bibliographie depuis Zotero : clic droit → « Créer une bibliographie » → APA 7).

### ZoteroBib
- **Lien** : https://zbib.org
- **Gratuit ?** Oui, sans compte. *Plus* : colle un DOI ou un ISBN et obtiens la référence APA en un clic. C'est la solution express si tu manques de temps.

---

## 8. Lire et exploiter des documents longs

### ★ NotebookLM (Google)
- **Lien** : https://notebooklm.google.com
- **Gratuit ?** Oui avec un compte Google.
- **Pourquoi** : cité dans le cours (cas 8). Il répond **uniquement à partir des documents que tu lui donnes**, avec citations des passages, donc beaucoup moins d'hallucinations. Idéal pour extraire rapidement l'essentiel d'un rapport ADEME de 100 pages ou d'un article en anglais.
- **Comment** : importe 3 à 5 PDF de tes sources, puis demande « Quels résultats chiffrés sur l'effet de la tarification incitative ? Cite le passage. »

---

## 9. Rédaction et correction du dossier (C2)

### ★ Word en ligne (Microsoft 365 UVSQ)
- **Lien** : https://www.office.com
- **Pourquoi** : mise en page universitaire (styles de titres, sommaire automatique, légendes des figures, numéros de page), export PDF.

### ★ LanguageTool
- **Lien** : https://languagetool.org/fr
- **Gratuit ?** Oui en version de base (extension de navigateur).
- **Pourquoi** : cité dans le cours ; corrige l'orthographe, la grammaire et le style en français.

### DeepL Write
- **Lien** : https://www.deepl.com/write
- **Gratuit ?** Oui en version de base.
- **Pourquoi** : cité dans le cours (C2) ; améliore la fluidité d'un paragraphe. Attention : à utiliser pour reformuler **ton** texte, pas pour écrire à ta place.

---

## 10. Diaporama : IA autre que Claude (C2, C4)

Le cours cite Gamma, PowerPoint Copilot et Canva (cas 13 : « présentation de 10 diapositives avec Gamma ou Canva »).

### ★ Gamma
- **Lien** : https://gamma.app
- **Gratuit ?** Oui. La version gratuite génère **jusqu'à 10 diapositives par prompt**, avec des crédits IA limités, et permet l'**export en PPTX, PDF et PNG** (avec la marque Gamma). Pas de réduction étudiante ([page de prix](https://gamma.app/pricing)).
- **Pourquoi** : c'est l'outil du cours pour le cas 13, il produit un rendu moderne en quelques minutes, et l'import de fichiers permet de partir de ton plan.
- **Comment** : « Créer » → « Coller du texte » → colle le prompt 8 du document 1. Comme la limite est de 10 diapos, génère les diapos 1 à 10, puis ajoute les diapos 11 à 16 avec « Ajouter une carte » et l'IA intégrée. Insère tes graphiques Datawrapper. Exporte en PPTX pour retoucher dans PowerPoint, puis en PDF pour le rendu.

### PowerPoint en ligne (UVSQ) avec Designer
- **Lien** : https://www.office.com
- **Gratuit ?** Oui avec ton compte UVSQ. Le « Concepteur » (Designer) propose des mises en page automatiques. Copilot dans PowerPoint n'est en général pas inclus dans les comptes étudiants.
- **Pourquoi** : solution de secours sûre, et indispensable pour retoucher le fichier Gamma et répéter avec le Coach (étape 12).

### Canva
- **Lien** : https://www.canva.com
- **Gratuit ?** Oui en version gratuite, avec quelques fonctions IA limitées. L'offre « Canva pour l'Éducation » vise surtout les écoles et les enseignants, pas les étudiants d'université.
- **Pourquoi** : cité dans le cours et dans la consigne ; très bons modèles de présentation et d'infographie.

---

## 11. Infographie de synthèse (C4)

### ★ Napkin AI
- **Lien** : https://www.napkin.ai
- **Gratuit ?** Oui : **500 crédits IA par semaine** (environ 1 crédit par mot transformé), édition illimitée, **export PNG et PDF illimité**, avec la marque Napkin sur les visuels. Pas de réduction étudiante ([page de prix](https://www.napkin.ai/pricing)).
- **Pourquoi** : outil **recommandé par la consigne**. Il transforme un texte en schémas et en visuels.
- **Comment** : colle le texte de 120 à 150 mots préparé au prompt 9 (largement dans les 500 crédits). Sélectionne chaque bloc, clique sur l'éclair, choisis un visuel, harmonise les couleurs avec ton diaporama, puis exporte en PNG. Tu peux assembler plusieurs visuels Napkin dans une page Canva pour obtenir une vraie infographie verticale.

### Canva (alternative)
- **Lien** : https://www.canva.com
- **Pourquoi** : accepté par la consigne (« Canva, Piktochart, Visme ou équivalents ») ; modèles d'infographie verticale prêts à remplir.

### Piktochart
- **Lien** : https://piktochart.com
- **Gratuit ?** Oui avec des limites. Cité dans la consigne.

---

## 12. Répéter l'oral (C2)

### ★ Coach de présentation de PowerPoint
- **Lien** : dans PowerPoint en ligne, menu **Diaporama → Répéter avec le Coach** (compte UVSQ).
- **Gratuit ?** Oui avec Microsoft 365.
- **Pourquoi** : *Plus*. Il chronomètre, mesure ton débit, repère les mots de remplissage (« euh », « du coup ») et la lecture des diapos, puis te donne un rapport. Exactement ce qu'il faut pour tenir 15 minutes.

### Mode vocal de ChatGPT ou de Gemini
- **Pourquoi** : *Plus*. Après le prompt 11, demande-lui de jouer l'enseignant et de te poser les questions à voix haute.

---

## 13. Mes conseils pour bien utiliser ces outils

1. **Ne multiplie pas les outils** : environ 8 suffisent (Notion, ChatGPT, Gemini, Excel en ligne, Datawrapper, Scholar et HAL, Zotero, Gamma, Napkin). Mieux vaut peu d'outils bien maîtrisés et bien déclarés.
2. **Tiens ton journal de bord dans Notion** au fil de l'eau : outil, date, ce que tu as demandé, ce que tu as vérifié. La déclaration d'usage de l'IA (2 points sur 20) s'écrit alors toute seule.
3. **Fais des captures** des erreurs trouvées par la contre-vérification et des références « inexistantes » détectées : ce sont tes meilleures preuves de pensée critique.
4. **Comptes et données** : ne mets aucune donnée personnelle dans les IA (règle RGPD du cours). Ici, les données sont publiques et agrégées par département, donc pas de souci.
5. **Offre Gemini étudiante** : si tu l'actives (avant le 31/12/2026), note la date pour l'annuler avant qu'elle devienne payante.
