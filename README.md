# Jeu de la vie – Simulateur d'automates cellulaires

Simulateur du jeu de la vie de Conway, développé en Java avec une interface JavaFX,
dans le cadre d'un TP de programmation orientée objet à Aix-Marseille Université.

## Fonctionnalités

- Grille interactive : activation des cellules à la souris
- Simulation pas à pas ou continue
- Initialisation aléatoire ou manuelle de la grille

## Conception

- Architecture MVC (model, view, controller)
- Pattern Observer : les cellules notifient la vue à chaque changement d'état
- Itérateurs dédiés pour parcourir la matrice et ses coordonnées
- Interfaces génériques (`State<S>`, `CellularAutomaton<S>`) pour pouvoir ajouter
  d'autres automates sans modifier le moteur de simulation

## Qualité

- Tests unitaires avec JUnit 5 et AssertJ
- Intégration continue avec GitLab CI (compilation et tests)

## Lancer le projet

    cd game-of-life-tp-khaled
    ./gradlew run

Java 17 · JavaFX · Gradle
