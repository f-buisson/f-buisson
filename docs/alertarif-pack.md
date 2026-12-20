# Quel prix faut-il vérifier avant l’ouverture ?

[English](./alertarif-six-pack.md) · [Voir la vidéo](https://www.youtube.com/watch?v=nVPMw53rbL8)

Hier, le pack de six bouteilles A coûtait 10,80 €. Aujourd’hui, seul le tarif du pack devait être mis à jour. Voici les prix **à l’unité** après l’import.

| Article | Hier | Aujourd’hui |
| --- | ---: | ---: |
| Bouteille A | 1,80 € | 10,80 € |
| Bouteille B | 2,40 € | 2,40 € |

Avant d’ouvrir, quelle étiquette contrôleriez-vous et pourquoi ?

<details>
<summary><strong>Afficher le corrigé</strong></summary>

**La bouteille A.** Le prix a été multiplié par six, soit une hausse de 500 %. Dans cet exemple fictif, le prix du pack a été appliqué à l’unité. B reste à 2,40 €.

En magasin, comparez le code-barres de l’unité à celui du lot, puis vérifiez le tarif prévu. Une hausse de 500 % à elle seule ne prouve pas une erreur.

</details>

## Refaire le contrôle dans Alertarif pour Windows

**Utilisez uniquement une base de test vide et isolée.** L’import peut modifier le catalogue. Si vous travaillez sur votre base réelle, gardez simplement le tableau ci-dessus.

1. [Téléchargez les deux CSV fictifs et leur mode d’emploi](https://raw.githubusercontent.com/f-buisson/f-buisson/main/docs/Alertarif-Demo-Pack-6.zip) et décompressez l’archive.
2. Importez `01-avant-before.csv` comme liste de produits. Vérifiez que vous voyez deux bouteilles.
3. Dans la même base, importez `02-apres-after.csv`. Ouvrez les alertes et comparez avec le corrigé.

Plusieurs alertes peuvent concerner le même article. Si la hausse n’apparaît pas, vérifiez l’ordre des imports. Le second fichier seul ne contient aucun prix antérieur.

[Découvrir Alertarif](https://f-buisson.com/alertarif) · [Autre exercice sur trois étiquettes](./controle-prix-magasin.md)
