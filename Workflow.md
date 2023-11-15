For this website we decided to use the Gitflow Workflow as that's the workflow that we've used the most during our lessons.

Here's how Gitflow Workflow works:

# Modèle Gitflow

Le modèle Gitflow est un modèle de gestion des branches pour Git, proposé par Vincent Driessen. Il vise à rationaliser le processus de développement de logiciels en définissant un modèle de branches strict. Il propose des lignes directrices pour organiser les branches et leurs interactions, facilitant ainsi la gestion de projets plus vastes et plus complexes. 

## Branches Principales

### Main

La branche `master` représente le code de production stable. Elle devrait uniquement contenir le code prêt pour le déploiement en production. Chaque merge dans `master` devrait correspondre à une nouvelle version ou une mise en production.

### Develop

La branche `develop` est utilisée pour intégrer les fonctionnalités. Elle représente la dernière version de développement et est souvent considérée comme une branche de pré-production.

## Branches de Fonctionnalités (Feature Branches)

Pour chaque nouvelle fonctionnalité, une branche de fonctionnalité est créée à partir de `develop`. Une fois la fonctionnalité développée et testée, elle est fusionnée dans `develop`.

## Branches de Version (Release Branches)

Lorsqu'une version stable est prête pour le déploiement en production, une branche de version est créée à partir de `develop`. Cette branche permet de stabiliser le code en effectuant des correctifs de dernière minute, des tests finaux et en préparant la version pour le déploiement en production. Une fois terminée, la branche de version est fusionnée à la fois dans `develop` et `master`.

## Branches de Correctif (Hotfix Branches)

Les branches de correctif sont utilisées pour corriger des problèmes critiques dans la production. Elles sont créées à partir de `master`, les correctifs sont appliqués, et une fois les correctifs testés et validés, la branche de correctif est fusionnée à la fois dans `develop` et `master`.

Ce modèle offre une structure claire pour le développement collaboratif, permettant la gestion efficace des fonctionnalités, des versions et des correctifs tout au long du cycle de vie du logiciel.
