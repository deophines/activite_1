# Application d'émissions en streaming — Version MVC

Cette version reprend les fonctionnalités de l'activité (grille responsive, navigation vers le détail, animation Hero, diffusions simulées et barre inférieure) en séparant strictement les responsabilités selon MVC.

## Structure

```text
lib/
├── main.dart
├── models/
│   ├── emission.dart
│   └── diffusion.dart
├── controllers/
│   └── emission_controller.dart
└── views/
    ├── pages/
    │   ├── home_page.dart
    │   └── detail_page.dart
    └── widgets/
        └── emission_card.dart
```

## Répartition MVC

- **Model** (`models/`) : `Emission` et `Diffusion` représentent les données. Ils ne dépendent pas de Flutter UI.
- **View** (`views/`) : `HomePage`, `DetailPage` et `EmissionCard` construisent l'interface et transmettent les interactions.
- **Controller** (`controllers/`) : `EmissionController` prépare les données de démonstration, génère les diffusions, expose la recherche et traite la sélection. Il ne contient aucun widget et n'appelle pas `Navigator`.

## Schéma des échanges

```text
Utilisateur
    │ interaction (recherche / sélection)
    ▼
Vue (HomePage / EmissionCard)
    │ appelle les méthodes du contrôleur
    ▼
Contrôleur (EmissionController)
    │ lit / prépare
    ▼
Modèles (Emission / Diffusion)
    │ données prêtes
    ▼
Contrôleur ───────────────► Vue
                             │ affiche les données
                             ▼
                       DetailPage
```

La navigation est déclenchée par la vue après que le contrôleur a retourné l'émission sélectionnée, conformément à la séparation des responsabilités.

## Exécution

Prérequis : Flutter SDK installé et Chrome ou un appareil configuré.

```bash
flutter pub get
flutter analyze
flutter run -d chrome
```

Pour lancer sur un appareil connecté, utilisez `flutter devices`, puis `flutter run -d ID_APPAREIL`.

## Tests et limites

- Les données d'émissions et les diffusions sont simulées localement.
- Les images sont chargées depuis Internet ; une connexion est nécessaire pour les afficher.
- Le bouton de lecture est une démonstration d'interface : aucun flux audio réel n'est connecté.
- Les onglets Accueil, Recherche et Profil sont affichés comme demandé, sans implémentation complète.
