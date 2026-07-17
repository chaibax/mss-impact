# MSSanté — la pénétration mesurée (et non l'équipement)

Tableau de bord interactif (fichier HTML autonome, sans dépendance) qui mesure la
**pénétration réelle de MSSanté = émetteurs mesurés ÷ potentiel humain**, et non le
simple taux d'équipement.

➡️ **En ligne : <https://mss-impact.netlify.app>**

## L'idée

> Après 12 ans, **4 médecins sur 5** n'ont pas envoyé un seul message sécurisé en un
> mois de plein exercice. Et c'est le meilleur cas du marché : dès qu'on élargit aux
> autres professions, le taux s'effondre.

Mesure directe (extractions **BICOEUR**, data lake ANS, juillet 2026) : émission réelle
par BAL et par profession sur une fenêtre calibrée de 28 jours hors vacances
(9 mars – 5 avril 2026), croisée avec le statut de publication (liste rouge).

On part des **médecins** (équipés à 98 %), puis on élargit le périmètre — reste de la
Sphère 1, Sphère 2, Sphère 3 — et l'on observe la pénétration chuter à chaque ajout :
**17,1–20,9 % → 12,6–15,1 % → 3,9–4,5 % → 2,0–2,3 %** (1 usager pour 43 à 50
professionnels cibles).

## Modèle

**Pénétration = émetteurs mesurés ÷ potentiel DREES**, en **fourchettes** :
borne basse = émetteurs via BAL publiée seule ; borne haute = y compris liste rouge.
L'émission (≥ 1 message / 28 j) est un **plancher** : les usages en lecture seule ne
sont pas comptés ; la *connexion* est un plafond pollué par le polling logiciel.

- **Usage par profession** (plus de taux uniforme) : médecins 14,9 % · pharmaciens
  9,5 % · dentistes 2,9 % · sages-femmes 16,5 % · infirmiers 5,1 % · kinés 3,4 % ·
  orthophonistes 25,2 % · orthoptistes 28,9 % (taux de BAL actives, BICOEUR).
- **Curseur** : multiplicateur relatif (×0,5 à ×3) appliqué au vecteur mesuré —
  **×1 reproduit exactement la mesure**.
- **Entonnoir médecins** : 237 200 potentiels → 233 293 équipés (98 %) → 199 757
  visibles annuaire (84 %) → 40 551–49 581 émetteurs (17–21 %). L'équipement est
  terminé : la pénétration est bornée par l'usage seul.
- **Couche annuaire** : 38,1 % du parc en liste rouge (66 % chez les kinés, 62 % chez
  les dentistes — paramétrages par défaut, pas des choix) ; 51,3 % des adresses
  publiées sans aucun signe de vie sur la fenêtre.
- **Dynamique** (sous réserve du contrôle de complétude des remontées 2026) :
  médecins −21,5 % net d'émetteurs en un an, 5 sortants pour 3 entrants ; régime
  permanent ≈ 42 700 BAL émettrices → pénétration tendancielle ≤ 18 %, sous le niveau
  actuel. Le graphe temporel montre trois courbes : passé, usage constant (optimiste),
  tendanciel à flux constants.

## Point d'honnêteté

Sur les médecins, l'ancien modèle proxy **sous-estimait** l'usage (27 353 usagers
modélisés contre 40 551–49 581 émetteurs mesurés). On corrige à la hausse et on le
dit : même en corrigeant à la hausse, 4 médecins sur 5 n'émettent pas.

## Données

La source de vérité est [`data/mesures-bicoeur-2026.json`](data/mesures-bicoeur-2026.json)
(constantes recopiées inline dans `index.html`, qui reste autonome et hors-ligne).

## Sources

- **BICOEUR** — data lake ANS, extractions des 7 et 15 juillet 2026 (fichiers
  opérateurs Échanges + Connexions, images annuaire 2025/2026)
- Observatoire MSSanté — <https://observatoire.esante.gouv.fr> (forme de la série passée)
- Annuaire MSSanté (extraction data.gouv.fr) — équipés visibles par profession
- DREES — démographie des professionnels de santé (dénominateurs, inchangés)

## Avertissement

Les chiffres d'usage sont **mesurés** (émission réelle) ; les flux 2025→2026 sont
publiés **sous réserve** du contrôle de complétude en cours (artefact migration
d'adresse écarté : 96 % des sortants gardent leur boîte). Le fichier ne contient que
des données agrégées (aucune donnée personnelle). L'onglet ROI reste illustratif —
à recaler sur les fourchettes de BAL actives.

---

*Données : BICOEUR (ANS, juillet 2026) · observatoire.esante.gouv.fr · data.gouv.fr ·
DREES — fenêtre d'usage de référence : 9 mars – 5 avril 2026.*
