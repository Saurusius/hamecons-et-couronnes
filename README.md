# 🎣 Hameçons & Couronnes

**Mini-jeu de pêche, de collection et de progression pour Foundry VTT.**

> Pêchez. Explorez. Affrontez les monstres des eaux.

[![Release](https://img.shields.io/github/v/release/Saurusius/hamecons-et-couronnes?display_name=tag&style=flat-square)](https://github.com/Saurusius/hamecons-et-couronnes/releases/latest) ![Foundry VTT](https://img.shields.io/badge/Foundry%20VTT-14-7b2d2d?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-ES%20modules-333333?style=flat-square&logo=javascript) ![CSS](https://img.shields.io/badge/CSS-UI-333333?style=flat-square&logo=css3) ![Licence](https://img.shields.io/badge/Licence-MIT-2f855a?style=flat-square)

## Installation et mises à jour

### Depuis Foundry VTT (recommandé)

1. Dans **Configuration et installation**, ouvrez **Modules complémentaires → Installer un module**.
2. Collez l'URL du manifeste :

```text
https://github.com/Saurusius/hamecons-et-couronnes/releases/latest/download/module.json
```

3. Installez le module, puis activez **Hameçons & Couronnes** dans votre monde.

Ce manifeste permet à Foundry de détecter les mises à jour des versions publiées.

### Installation manuelle

Téléchargez `hamecons-et-couronnes-vX.Y.Z.zip` depuis la [dernière release](https://github.com/Saurusius/hamecons-et-couronnes/releases/latest). Extrayez son contenu dans `FoundryVTT/Data/modules/light-fishing-minigame/`, avec `module.json` directement dans ce dossier. Relancez Foundry et activez le module.

## Fonctionnalités — version 1.1.2

La 1.1.2 conserve le gameplay de la 1.1.1 et renforce la stabilité des profils et des sauvegardes.

La version comprend notamment :

- **18 zones** progressives inspirées de Kingmaker ;
- **144 poissons d’eau douce**, dont **18 boss** ;
- alternance **jour / nuit** ;
- catalogue, records et classement ;
- trois arbres de talents ;
- **La Vague des Trophées**, avec 18 pouvoirs permanents indépendants débloqués par les boss ;
- boss en trois phases rééquilibrés ;
- difficulté différenciée selon la rareté et la progression des zones ;
- illustrations intégrales des poissons et placeholder enluminé pour les espèces inconnues ;
- migration automatique des anciens profils.

### La Vague des Trophées

Chaque boss possède son propre trophée. Les trophées sont **indépendants** : il n'est pas nécessaire de vaincre les boss dans un ordre précis.

Lorsqu'un boss est vaincu pour la première fois, son pouvoir permanent est débloqué. Les anciens profils récupèrent automatiquement les trophées correspondant aux boss déjà vaincus.

L'interface 1.1.1 remplace le sphérier circulaire par **deux vagues de neuf trophées**, accompagnées d'un panneau de détail lisible.

## Macros et API

Ouvrir le module :

```js
game.modules.get("light-fishing-minigame").api.open();
```

Ouvrir directement le catalogue :

```js
game.modules.get("light-fishing-minigame").api.openCatalogue();
```

Ouvrir les talents :

```js
game.modules.get("light-fishing-minigame").api.openTalents();
```

Ouvrir directement La Vague des Trophées :

```js
game.modules.get("light-fishing-minigame").api.openTrophies();
```

Lire les trophées du profil :

```js
game.modules.get("light-fishing-minigame").api.getTrophies();
```

Ouvrir le classement :

```js
game.modules.get("light-fishing-minigame").api.openLeaderboard();
```

## Données et migration

Les prises, records, talents et trophées sont enregistrés dans les flags du profil Foundry de chaque joueur. La migration de la 1.1.x conserve les données existantes et débloque rétroactivement les trophées des boss déjà capturés.

## Bouton flottant

Le bouton d’ouverture peut être déplacé par glisser-déposer. Sa position est mémorisée séparément pour chaque joueur et chaque navigateur.

## Compatibilité et technologies

| Élément | Information |
| --- | --- |
| Version publiée | `1.1.2` |
| Foundry VTT minimum | 14 |
| Version vérifiée (manifeste) | 14.365 |
| Langues déclarées | Français |
| Technologies | JavaScript (ES modules), CSS, JSON, API Foundry VTT |
| Identifiant du module | `light-fishing-minigame` |

## Développement et contribution

```bash
git clone https://github.com/Saurusius/hamecons-et-couronnes.git
cd hamecons-et-couronnes
git switch dev
```

`dev` est la branche de développement ; `master` est réservée aux versions stables. Proposez vos contributions via une pull request vers `dev`. Les workflows GitHub Actions contrôlent le manifeste et la syntaxe du module, ainsi que les tests lorsqu'ils existent. La promotion d'une version et sa publication restent des opérations distinctes.

[Signaler un problème ou proposer une amélioration](https://github.com/Saurusius/hamecons-et-couronnes/issues).

Les checks valident notamment les 18 zones, les 144 poissons, leurs identifiants, leurs poids et les boss associés.

## Documentation

- [Notes de stabilisation 1.1.2](DEV_NOTES_1.1.2.md)
- [Historique des releases](https://github.com/Saurusius/hamecons-et-couronnes/releases)
- [Notes de la Vague des Trophées](RELEASE_NOTES_v1.1.1.md)
- [Guide de contribution](CONTRIBUTING.md)
- [Déploiement sur The Forge](THEFORGE.md)

## Licence et crédits

Code distribué sous [licence MIT](LICENSE). Projet maintenu par Saurusius ; les marques et univers tiers appartiennent à leurs titulaires respectifs.
