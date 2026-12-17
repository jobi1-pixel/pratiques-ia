# Pratiques de l'IA : étude de cas « Déchets et tarification incitative »

Contrôle final du cours *Pratiques de l'intelligence artificielle* (Dr I. K. Diakité), L3 Gestion et Management Responsable, UVSQ, 2026-2027. Travail individuel de Joseph Vernin.

**Problématique.** La tarification incitative permet-elle vraiment de réduire la production de déchets ménagers ? Analyse des départements français à partir des données de l'ADEME (2009-2023).

**Espace collaboratif Notion** (tâches, journal de bord IA, base Sources, preuves de vérification) : https://dirt-file-a68.notion.site/tude-de-cas-d-chets-Pratiques-de-l-IA-438a98055c6981a9a1c4ddc331f57c82

## Contenu du dépôt

| Dossier / fichier | Contenu | Outil |
|---|---|---|
| `livrables/` | **Dossier écrit final (.docx et .pdf, 23 pages) et diaporama final (.pptx, 16 diapos)** | ChatGPT + app Canva (mise en page du diaporama) ; voir la déclaration |
| `infographie/` | Infographie Napkin AI (PDF + 5 visuels) | Napkin AI |
| `Declaration-usage-IA.md` | Déclaration complète d'usage de l'IA | – |
| `1-Cahier-des-charges-et-prompts-…` (.md/.docx) | Consigne, cours, données, 13 prompts CONTEXTE-V, check-list | Claude (préparation) |
| `2-Outils-gratuits-…` (.md/.docx) | Outils gratuits par étape | Claude (préparation) |
| `donnees/` | 3 jeux data.gouv.fr bruts (CSV, 16/12/2026) + classeur Excel préparé sans calcul | Claude (téléchargement) |
| `resultats/prompt-2-perplexity.md`, `prompt-3-perplexity.md` | Description des données, analyse | Perplexity |
| `resultats/prompt-4-chatgpt.md` | Contre-vérification des calculs | ChatGPT |
| `resultats/prompt-5-6-recherche-et-verification.md` | Recherche documentaire et tri des références | Perplexity, Consensus, ChatGPT |
| `resultats/verification-calculs-excel-et-references.md` | Recalcul Excel (moyennes pondérées) et état des références au 17/12 | Excel + vérification manuelle |
| `resultats/tableau_joint_99_departements.csv`, `carte_datawrapper.csv` | Table jointe DMA × TI, données de la carte | Excel, Datawrapper |
| `resultats/exports-ia/` | Exports bruts des conversations Perplexity (prompts 1-3, 5, 6, assemblage du dossier et du diaporama) | Perplexity |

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
