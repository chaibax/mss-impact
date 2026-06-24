# MSSanté — l'usage réel (et non l'équipement)

Tableau de bord interactif (fichier HTML autonome, sans dépendance) qui mesure la
**pénétration réelle de MSSanté = l'usage effectif des boîtes aux lettres**, et non le
simple taux d'équipement.

➡️ **En ligne : <https://mss-impact.netlify.app>**

## L'idée

> Après 12 ans, 3 médecins sur 4 n'utilisent pas leur MSSanté. Et c'est le meilleur cas
> du marché : dès qu'on élargit aux autres professions, le taux s'effondre.

On part des **médecins** (la profession la mieux équipée, 82 %), puis on élargit le
périmètre — reste de la Sphère 1, Sphère 2, Sphère 3 — et l'on observe la pénétration
chuter à chaque ajout (24,7 % → 19,2 % → 6,1 % → 3,2 %).

## Modèle

**Pénétration = taux d'équipement × taux d'usage.**

- **Passé** (≤ avril 2026) : données réelles de l'observatoire MSSanté (32 mois) ;
  l'équipement est reconstruit à partir de la croissance réelle du parc et calé sur la
  mesure de l'Annuaire d'avril 2026 ; l'usage est le taux de BAL active observé.
- **Futur** : projection — l'équipement croît au rythme choisi (plafonné à 100 %),
  l'usage est l'hypothèse fixée par le curseur (défaut 30 %).
- **Conséquence clé** : à usage constant, la pénétration plafonne au taux d'usage —
  déployer plus de boîtes ne suffit pas, il faut agir sur l'usage.

## Curseurs

- **Taux d'usage réel** (défaut 30 % — le flag observatoire de 38 % est gonflé par la
  clause « créée < 1 an », non corrigé des BAL en doublon).
- **Rythme d'équipement / an** (défaut 6 %, calé sur les 12 derniers mois observés).
- Cases pour **élargir le périmètre** (médecins → Sphère 1 → +Sphère 2 → +Sphère 3) et
  pour **afficher l'équipement**.

## Sources

- Observatoire MSSanté — <https://observatoire.esante.gouv.fr>
- Annuaire MSSanté (extraction data.gouv.fr) — taux d'équipement par profession
- DREES — démographie des professionnels de santé (dénominateurs)

## Avertissement

Les chiffres sont des **ordres de grandeur** destinés au cadrage de l'usage réel. Le
fichier ne contient que des données agrégées (aucune donnée personnelle).

---

*Données : observatoire.esante.gouv.fr & data.gouv.fr · photographie de référence : avril 2026.*
