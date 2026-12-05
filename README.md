# Equilibudge Simulator

Simulateur du budget public français — *Le budget en perspective*.

[Ouvrir la démo en ligne](https://baptrenel.github.io/equilibudge-simulator/)

Equilibudge Simulator permet d’explorer les finances publiques françaises : recettes, dépenses et hypothèses économiques. Vous pouvez modifier les postes, comparer des scénarios et voir l’effet sur le solde et la trajectoire de dette.

Les montants affichés sont un instantané des comptes des administrations publiques (année 2025, dette au T2 2026). L’outil aide à comprendre les ordres de grandeur : ce n’est pas une prévision officielle.

![Le simulateur sur ordinateur, en mode sombre](docs/simulateur-ordinateur.png)

## Fonctionnalités

- **Simulateur par levier.** Chaque grande recette ou dépense se règle par un curseur (variation relative par rapport à la référence 2025). Des taux équivalents sont proposés pour la TVA, la CSG, la CRDS et l’impôt sur les sociétés. La protection sociale peut se déplier en sous-postes.
- **Indicateurs de chaînage.** Chaque poste est lié à une base économique (masse salariale, consommation, revenus, etc.). Quand le curseur va dans un sens défavorable, l’étiquette passe au rouge avec un avertissement ; dans l’autre sens, elle reste verte. Une infobulle (survol, clavier ou appui sur mobile) explique l’impact économique associé. Ces textes sont indicatifs : ils ne modifient pas le calcul.
- **Graphiques et projection.** Les résultats montrent l’effet annuel sur le solde, un graphique recettes / dépenses, et une projection de la dette rapportée au PIB (horizon 5, 10 ou 20 ans).
- **Scénarios.** Vous pouvez enregistrer, comparer, exporter et réimporter vos scénarios (stockage local du navigateur, export JSON ou CSV).
- **Thème sombre ou clair.** Le mode sombre est proposé par défaut ; le choix est mémorisé.
- **Mobile.** Sur petit écran, le menu passe en barre d’icônes en bas, et les graphiques s’affichent juste après les indicateurs, avant les curseurs.

![Le simulateur sur mobile](docs/simulateur-mobile.png)

![Indicateur de chaînage : hausse des cotisations sociales (rouge) et baisse de la TVA (vert), avec infobulle](docs/indicateurs-chainage.png)

## Utilisation

Ouvrez simplement le fichier `index.html` dans un navigateur (double-clic, ou depuis ce dossier : `python3 -m http.server`). Aucune installation n’est nécessaire.

La démo en ligne est disponible à l’adresse : [https://baptrenel.github.io/equilibudge-simulator/](https://baptrenel.github.io/equilibudge-simulator/).

## Données et méthode

Le détail des sources et des formules se trouve dans l’application, page **Sources & méthode**. En résumé :

- **Périmètre.** France, ensemble des administrations publiques (État, organismes centraux, collectivités et Sécurité sociale), après consolidation. Ce périmètre est plus large que le seul budget de l’État.
- **Millésimes.** Le budget 2025 est reconstitué à partir des comptes de l’Insee (recettes 1 561,7 Md€, dépenses 1 714,2 Md€, déficit 152,5 Md€). Le stock de dette au T2 2026 (3 595,5 Md€, 119,0 % du PIB) et les paramètres de l’Agence France Trésor (novembre 2026) alimentent la projection.
- **Références.** Insee (comptes des administrations publiques, détail des impôts, dépenses par fonction, cotisations, dette), Urssaf (CSG et CRDS), impots.gouv.fr (TVA et impôt sur les sociétés) et Service-Public.fr (SMIC). Les données ont été vérifiées le 4 décembre 2026.
- **Calcul.** Un curseur fiscal est une variation *relative* du prélèvement : +10 % n’est pas +10 points de taux. Les assiettes (salaires, consommation, activité, prix, etc.) peuvent être ajustées dans l’onglet Économie. Les effets de demande sont désactivés par défaut.

## Limites

Equilibudge Simulator est un outil pédagogique, pas une prévision ni une publication officielle. Il couvre les grandes recettes et les fonctions de dépense, mais ne simule pas encore chaque impôt, chaque tranche, chaque prestation ou chaque catégorie de ménage. Il n’y a pas d’équilibre général, de réaction de la banque centrale, de microsimulation du barème de l’impôt sur le revenu, ni de projection démographique. Les textes des chaînages décrivent des mécanismes économiques courants ; ils n’ajoutent aucun chiffre au modèle.

## Crédit

Créé par [baptrenel](https://github.com/baptrenel).

## Version

1.0 (5 décembre 2026)

## Licence

[MIT](LICENSE) © 2026 baptrenel
