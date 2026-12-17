# OLDVTT

Application Android indépendante créée par Pierre, **conçue exclusivement pour les vélos BH AtomX d’avant 2021 équipés d’un écran HUD**.

OLDVTT affiche la télémétrie du vélo via Bluetooth. Elle permet d’enregistrer une sortie et d’exporter les mesures en CSV et la trace GPS en GPX. Sur autorisation, elle peut relayer des appels et les notifications d’applications sélectionnées vers l’écran du vélo.

La validation terrain a été réalisée sur un vélo équipé de cet écran. Les autres modèles et variantes n’ont pas tous été essayés. OLDVTT est un projet indépendant de BH Bikes.

Pour installer l’application, télécharger l’APK signé dans la section [**Releases**](https://github.com/pcaries/OLDVTT/releases/latest) de ce dépôt.

## Manuel / User guide

[Manuel en français](docs/MANUEL-OLDVTT-1.0.md#français) · [English user guide](docs/MANUEL-OLDVTT-1.0.md#english)

## Préversion OLDVTT Dev 1.1 bêta 1

La préversion Android s’installe à côté d’OLDVTT 1.0. Elle propose une nouvelle interface, les cartes régionales hors ligne, l’enregistrement du trajet sur la carte, une bibliothèque de tracés GPX, des repères et le suivi GPX sur le téléphone ou sur le HUD. Le guidage vélo utilise un tracé GPX à un seul segment.

[APK de la préversion](https://github.com/pcaries/OLDVTT/releases/tag/v1.1-beta.1) · [Manuel Dev en français](docs/MANUEL-OLDVTT-1.1-beta.1.md#français) · [Dev user guide in English](docs/MANUEL-OLDVTT-1.1-beta.1.md#english)

## Feuille de route

### En cours dans la version de développement

- **Carte GPS et trajet en direct** — afficher la position et le tracé pendant l’enregistrement d’une sortie.
- **Cartes régionales hors ligne** — importer et gérer plusieurs régions au format Mapsforge, à partir des données OpenStreetMap.
- **Bibliothèque GPX** — importer, afficher, renommer et partager les tracés. Consulter la distance, le profil d’altitude et le bilan CSV lorsqu’il est disponible.
- **Guidage GPX sur l’écran HUD du vélo** — un prototype affiche les distances et les flèches pour les virages simples. Les essais sur le vélo restent à faire.

### Prochaines étapes

- Vérifier le trajet en direct en roulant et le passage entre deux régions voisines sans réseau.
- Tester le guidage sur une sortie avec des virages, un écart de parcours, une arrivée et le téléphone en veille.
- Étudier le téléchargement de cartes directement dans l’application, avec indication de la taille, de la progression et de l’espace disponible.

Ces fonctionnalités seront intégrées aux prochaines versions publiques à mesure qu’elles auront été validées.
