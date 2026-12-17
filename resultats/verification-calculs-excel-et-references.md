# Vérifications du 17/12/2026 : calculs et références

Sources : `Donnees-dechets-preparees.xlsx` (tonnages et populations) et `tableau_joint_99_departements.csv`. Recalculs faits avec pandas, SciPy et statsmodels.

## Moyennes pondérées par groupe de TI (99 départements)

Pondération : somme des tonnages divisée par la somme des populations de l'année concernée.

| Groupe | Dép. | Moyenne simple 2023 | Moyenne pondérée 2023 | Médiane 2023 | Évolution moyenne des départements | Évolution du ratio pondéré |
|---|---|---|---|---|---|---|
| 0 % | 47 | 534,93 | 499,71 | 518,63 | −1,43 % | −5,38 % |
| Moins de 20 % | 29 | 523,10 | 521,11 | 516,47 | −4,96 % | −6,65 % |
| 20 à 50 % | 18 | 476,79 | 466,27 | 473,22 | −6,09 % | −7,78 % |
| Plus de 50 % | 5 | 504,99 | 502,77 | 537,67 | −5,00 % | −8,23 % |

- Groupe de 20 % ou plus (23 départements) : ratio pondéré 2023 de 471,36 kg/hab, évolution pondérée de −7,85 %.
- Groupe de plus de 50 % sans le Doubs : moyenne pondérée 2023 de 541,49 kg/hab ; moyenne des évolutions de −0,64 % (au lieu de −5,00 %).
- Les valeurs de ChatGPT (prompt 4) sont confirmées.

## Autres valeurs recalculées (CSV)

- Moyenne simple des évolutions 2009-2023 : −3,49 %. Moyenne 2023 : 519,38 ; médiane 511,94 ; écart-type (n−1) 76,60. 47 départements à 0 %.
- Corrélations avec la part TI : DMA 2021, Pearson −0,206 et Spearman −0,239 ; évolution, Pearson −0,186 et Spearman −0,246 ; DMA 2023, Pearson −0,208 et Spearman −0,265 ; niveau 2009, Spearman −0,09 (p = 0,37). Parmi les 52 départements avec TI, Pearson −0,069 pour l'évolution.
- Régression de l'évolution (en %) sur la part TI (en %) et le DMA 2009 : coefficient de la part −0,0932 par point de couverture (−9,3 pour 0 à 100 %), erreur standard 0,047, p ≈ 0,049 ; coefficient du DMA 2009 −0,0131 (p = 0,235).
- Bornes des groupes (part TI) : moins de 20 % de 0,40 à 13,19 ; 20 à 50 % de 20,55 à 47,85 ; plus de 50 % de 51,39 à 74,83.

## État des références (page Notion « Preuves de vérification bibliographique »)

- 13 références sur 15 cochées « Vérifié par moi » (date 16/12/2026, URL de preuve).
- Gentric et al. (2023) : à cocher (notice lue par l'IA, comparaison personnelle à faire).
- Broussolle (2019) : preuve à corriger, écartée du dossier.
- Ligne ADEME (bilan) : année à confirmer sur la page de titre (2023 ou 2024).
- Références citées dans le dossier (11) : ADEME et al. (2023), Allers et Hoeben (2010), Bueno et Valente (2019), Díaz-Farina et al. (2020), Gentric et al. (2023), Huang et al. (2021), Laurent (2022), Leal Filho et al. (2021), Ndimblane et al. (2025), Openshaw (1984), Tuson et al. (2019).
- Non citées : Bel et Gradus (2016), Dijkgraaf et Gradus (2004), EEA (2023), Broussolle (2019).

## Corrections de fiches de données

- Jeu 2 (habitants couverts par la TI) : produit par l'ADEME, diffusé par Ecolab ; Licence Ouverte.
- Jeu 3 (tonnage par type de déchet) : Licence Ouverte v2.0.
- Dates affichées sur data.gouv.fr : dernière mise à jour le 04/12/2026 (jeu 1), le 26/10/2026 (jeu 2) et le 16/12/2026 (jeu 3).
