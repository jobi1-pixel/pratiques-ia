# Déclaration d'usage de l'intelligence artificielle

Pour cette étude de cas sur la tarification incitative (TI) et les déchets ménagers, j'ai utilisé cinq outils d'IA générative, les 16 et 17 décembre 2026. Chacun avait un rôle précis, et chaque échange est tracé dans le journal de bord Notion.

**Claude (Anthropic).** Il a téléchargé les trois jeux de données data.gouv.fr et les a mis dans un classeur Excel, sans aucun calcul. Il a rédigé un cahier des charges contenant les prompts CONTEXTE-V que j'ai ensuite donnés aux autres IA, ainsi qu'un guide des outils gratuits. Il a aussi mis en ordre mon espace Notion et mon dépôt GitHub. Il n'a produit ni calcul, ni recherche de références, et il n'a pas conçu le diaporama. En fin de projet, il a relu le dossier, complété à ma demande les passages laissés en attente (parties 8.1 à 8.5 et tableau 6) et signalé trois formulations inexactes du diaporama, que j'ai corrigées moi-même. Il a aussi ouvert pour moi les deux synthèses ADEME (Gentric et al., 2023 ; bilan TI 2021) afin de confirmer les auteurs et l'année.

**Perplexity.** Il a proposé dix problématiques, dont j'ai retenu une. Il a décrit les données et contrôlé leur qualité. Il a fait une première analyse : indicateurs, groupes de couverture TI, corrélations et verdicts sur H1 à H3. Il a aussi fourni une première liste de références, qu'il a ensuite triée.

**Consensus.** Il a complété la recherche de références académiques.

**ChatGPT.** Il a contre-vérifié les calculs de Perplexity et audité la liste de références. Il a rédigé les brouillons des parties du dossier, le diaporama et le texte de l'infographie. Le diaporama final a ensuite été mis en page avec l'app Canva dans ChatGPT, à partir d'un prompt qui reprenait mot pour mot le texte de mes diapositives (prompt préparé par Claude). J'ai inséré moi-même les figures et corrigé les liens.

**Napkin AI.** Il a généré les visuels de l'infographie à partir de ce texte.

J'ai réalisé moi-même la carte avec Datawrapper, sans IA.

## Ce que j'ai contrôlé et corrigé

Je n'ai pas repris les résultats tels quels.

- **Erreurs de calcul.** La contre-vérification a fait apparaître plusieurs erreurs ou formulations trop fortes :
  - Mayotte était absente en 2009.
  - « Plus de la moitié » devait devenir 47 départements sur 99 (47,5 %).
  - La moyenne des variations de −3,6 % a été ramenée à −3,5 %.
  - Les conclusions sur H1 et H2 étaient à nuancer.
- **Recalcul.** J'ai recalculé les moyennes pondérées dans Excel.
- **Références.**
  - ChatGPT annonçait 15 références confirmées sur 15, ce qui était exagéré.
  - J'ai ouvert les liens un par un et noté chaque contrôle dans ma page de preuves Notion. Les deux synthèses ADEME ont été contrôlées par Claude, comme indiqué plus haut.
  - J'ai écarté Broussolle (2019), dont la notice ne correspondait pas.
  - Je ne cite que des références dont j'ai ouvert la notice (DOI ou page de l'éditeur).
- **Relecture.** J'ai relu les textes générés et les ai corrigés en les comparant à mes chiffres et à mes références.

## Limites

Les résultats sont descriptifs. Ils ne démontrent aucun effet causal de la tarification incitative. Je suis seul responsable du contenu final.

## Traçabilité

- Journal de bord, tâches et sources : Notion, https://dirt-file-a68.notion.site/tude-de-cas-d-chets-Pratiques-de-l-IA-438a98055c6981a9a1c4ddc331f57c82.
- Données, prompts et résultats bruts : GitHub, jobi1-pixel/pratiques-ia.
