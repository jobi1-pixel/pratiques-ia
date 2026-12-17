# Pratiques de l'IA : étude de cas « Déchets et tarification incitative »

Contrôle final du cours *Pratiques de l'intelligence artificielle* (Dr I. K. Diakité), L3 Gestion et Management Responsable, UVSQ, 2026-2027. Travail individuel de Joseph Vernin.

**Problématique.** La tarification incitative permet-elle vraiment de réduire la production de déchets ménagers ? Analyse des départements français à partir des données de l'ADEME (2009-2023).

**Espace collaboratif Notion** (tâches, journal de bord IA, base Sources, preuves de vérification) : https://dirt-file-a68.notion.site/tude-de-cas-d-chets-Pratiques-de-l-IA-438a98055c6981a9a1c4ddc331f57c82

## Les 7 livrables

| N° | Livrable | Où le trouver |
|---|---|---|
| 1 | Dossier écrit (23 pages, 10 parties) | [`livrables/Dossier_TI_dechets_Joseph_Vernin_final.pdf`](livrables/Dossier_TI_dechets_Joseph_Vernin_final.pdf) (+ .docx) |
| 2 | Diaporama (16 diapositives) | [`livrables/Vernin_Joseph_Diaporama_TI_dechets_final.pptx`](livrables/Vernin_Joseph_Diaporama_TI_dechets_final.pptx) |
| 3 | Liens des données data.gouv.fr | Section « Sources des données » ci-dessous ; fichiers bruts dans [`donnees/`](donnees/) |
| 4 | Preuve de l'espace collaboratif | [Page Notion publiée](https://dirt-file-a68.notion.site/tude-de-cas-d-chets-Pratiques-de-l-IA-438a98055c6981a9a1c4ddc331f57c82) et ce dépôt GitHub |
| 5 | Références bibliographiques (12, dont 10 DOI) | Partie 10 du dossier et diapo 14 |
| 6 | Infographie Napkin AI (5 visuels) | [`infographie/`](infographie/) |
| 7 | Déclaration d'usage de l'IA | [`Declaration-usage-IA.md`](Declaration-usage-IA.md) (aussi en annexe du dossier et en diapo 16) |

## Organisation du dépôt

| Dossier / fichier | Contenu | Outil |
|---|---|---|
| `livrables/` | Dossier final (.docx, .pdf) et diaporama final (.pptx) | Voir la déclaration |
| `infographie/` | Infographie Napkin AI (PDF + 5 visuels PNG) | Napkin AI |
| `Declaration-usage-IA.md` | Déclaration complète d'usage de l'IA | – |
| `donnees/` | 3 jeux data.gouv.fr bruts (CSV, téléchargés le 16/12/2026) + classeur Excel préparé sans calcul | Claude (téléchargement) |
| `resultats/` | Résultats intermédiaires : analyse, contre-vérification, recherche et vérification des références, table jointe des 99 départements, données de la carte | Perplexity, ChatGPT, Consensus, Excel, Datawrapper |
| `resultats/exports-ia/` | Exports bruts des conversations Perplexity (traçabilité des prompts) | Perplexity |
| `preparation/` | Cahier des charges avec les prompts CONTEXTE-V, guide des outils gratuits | Claude (préparation) |

`infographie/` et `Declaration-usage-IA.md` restent à la racine car les diapos 15 et 16 renvoient vers ces adresses.

## Usage de l'IA (résumé)

- **Claude** : préparation (téléchargement des données, cahier des charges et prompts, guide des outils, mise en ordre de Notion et de ce dépôt), puis en fin de projet relecture du dossier, compléments des parties 8.1-8.5 et du tableau 6, vérification des 2 synthèses ADEME. Aucune diapositive (voir `Declaration-usage-IA.md`).
- **Perplexity** : problématique, description des données, analyse, recherche et tri des références, assemblage du dossier.
- **Consensus** : recherche d'articles scientifiques.
- **ChatGPT** : contre-vérification des calculs, audit des références, rédaction du dossier, diaporama (16 diapos).
- **Canva (app dans ChatGPT)** : mise en page du diaporama final.
- **Napkin AI** : infographie. **Datawrapper** : carte.
- Chaque chiffre a été recalculé dans Excel et chaque référence ouverte à la main (voir Notion, page « Preuves de vérification »).

## Sources des données

- ADEME, SINOE® – Chiffres-clés DMA (hors gravats) : https://www.data.gouv.fr/datasets/sinoe-r-chiffres-cles-dma-hors-gravats
- Ecolab, Nombre d'habitants couverts par la tarification incitative : https://www.data.gouv.fr/datasets/nombre-dhabitants-couverts-par-la-tarification-incitative
- ADEME, SINOE® – Tonnage DMA par type de déchet : https://www.data.gouv.fr/datasets/sinoe-r-tonnage-dma-par-type-de-dechet

## État au 17/12 (jour de l'oral)

- [x] Gentric et al. (2023) vérifiée, bilan ADEME daté de 2023
- [x] Diaporama corrigé (diapos 2, 13, 14 et 16) : `livrables/`
- [x] Déclaration IA à jour (mentionne Claude)
- [x] Page Notion publiée, dépôt public
