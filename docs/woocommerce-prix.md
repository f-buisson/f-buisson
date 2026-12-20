# WooCommerce • Vérifier les prix avant une mise à jour CSV

**Une ligne déplacée suffit à fausser une comparaison faite à l’œil.** Ce classeur gratuit retrouve chaque article par sa référence (SKU), même si les deux listes sont dans un ordre différent.

[**Télécharger le classeur Excel sans macros**](https://raw.githubusercontent.com/f-buisson/f-buisson/main/docs/Controle-Tarifs-F-Buisson.xlsx) · [Voir la démonstration vidéo d’Alertarif](https://www.youtube.com/watch?v=nVPMw53rbL8)

## Commencer sans toucher à la boutique

Ouvrez l’onglet **Exemple**. Le café passe de 4,80 € à 6 €, soit +25 %. Si une promotion vient de finir, cette hausse peut être prévue. Sur la ligne EAU, une hausse de 500 % invite à vérifier si le tarif du pack a remplacé celui de la bouteille.

## Vérifier votre liste

1. Dans WooCommerce, exportez vos produits avant la modification et gardez une copie intacte. [Consulter le guide officiel d’export CSV](https://woocommerce.com/document/product-csv-importer-exporter/).
2. Sélectionnez les SKU et les prix comparables des deux fichiers. Utilisez des prix en euros hors taxes pour la même unité de vente. Gardez les références en texte, y compris les zéros de début. Chaque variation doit avoir une référence distincte.
3. Dans **Contrôle**, collez les valeurs des nouveaux SKU et prix dans A et B. Collez les SKU et prix initiaux dans G et H. Limitez chaque liste à 500 lignes et gardez les mêmes articles dans chaque lot.
4. Ouvrez **Bilan**. Les compteurs du haut concernent votre liste, ceux du bas l’exemple fictif. Cliquez sur un numéro de ligne pour retrouver la première référence signalée après avoir retiré les filtres. Filtrez E pour examiner les anomalies. Le seuil en B3 est réglé à 25 % inclus. Enlevez le filtre avant de vérifier en I les anciennes références absentes du lot.
5. Contrôlez les dates de promotion et les prix affichés dans votre boutique. Corrigez votre fichier source si nécessaire. **Ne réimportez jamais ce classeur dans WooCommerce.**

## Du contrôle ponctuel au suivi régulier

Le classeur répond à une question simple. Quels prix ont changé entre deux listes ? Si vous répétez ce contrôle à chaque livraison, [découvrez Alertarif pour Windows](https://f-buisson.com/alertarif?utm_source=github&utm_medium=referral&utm_campaign=guide_woocommerce). Il permet de suivre les variations entre imports CSV. Le classeur reste indépendant du logiciel.

Le calcul se fait dans le tableur. Aucun fichier ne doit être envoyé à F-Buisson. Pas de connexion à la boutique, de modification de prix ni de contrôle automatique des dates. Le rapprochement ignore les majuscules et minuscules. Cette fiche indépendante complète le [défi des trois étiquettes](./controle-prix-magasin.md).

[Signaler une difficulté sans joindre de catalogue](mailto:support@f-buisson.com?subject=Classeur%20tarifs)

[Exercice sans Excel · Reconnaître une confusion entre unité et pack](./alertarif-pack.md)
