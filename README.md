# Puissance 4 : Du Prototype C++11 vers l'Application Mobile Flutter

[![Deployer sur GitHub Pages](https://github.com/samymichel-bit/puissance4/actions/workflows/pages.yml/badge.svg)](https://github.com/samymichel-bit/puissance4/actions/workflows/pages.yml)
![Langages : Dart | C++11 | TypeScript](https://img.shields.io/badge/Langages-Dart%20%7C%20C%2B%2B11-0F5132)
![Architecture : POO & Moteur Pur](https://img.shields.io/badge/Architecture-Moteur%20Decouple-C98A1A)
![Licence : MIT](https://img.shields.io/badge/Licence-MIT-475569)

- **Version web jouable (GitHub Pages)** : [samymichel-bit.github.io/puissance4/](https://samymichel-bit.github.io/puissance4/)

Projet academique de **Puissance 4** demarre en **C++11** (Programmation Orientee Objet) et porte vers une application tactile multiplateforme sous **Flutter / Dart** et **React / Vite** avec tests d'invariants et multijoueur reseau local.

---

## Fonctionnalites

- **Moteur de regles isole (`engine/`)** : grille `6x7`, verification des 4 directions d'alignement, detection du match nul a 42 coups et historique Undo.
- **Modes de jeu** :
  - Joueur contre Joueur en local sur un meme ecran.
  - Joueur contre IA a 3 niveaux : aleatoire, blocage/victoire directe, evaluation heuristique ponderee.
  - Multijoueur sur reseau local Wi-Fi / Hotspot via sockets TCP (`LocalMultiplayerService`).
- **Tests de non-regression** : 12 invariants fondamentaux verifies en C++ (`legacy_cpp/test_invariants.cpp`) et retranscrits en tests unitaires Dart (`mobile_app/test/engine_invariants_test.dart`).

---

## Structure du projet

```text
puissance4/
├── legacy_cpp/          # Prototype C++11 d'origine, moteur decouple et Makefile
│   ├── engine/          # Matrice pure, IA et controleur sans dependance I/O
│   └── test_invariants.cpp
├── mobile_app/          # Application Flutter / Dart
│   ├── lib/engine/      # Modele et regles pures du plateau
│   ├── lib/ai/          # IA 3 niveaux
│   ├── lib/network/     # Client/Serveur TCP local
│   └── test/            # Tests unitaires Dart
├── docs/decisions/      # Journaux de decisions techniques (ADR)
└── LICENSE
```

---

## Execution

### 1. Version console C++11 et tests d'invariants

```bash
cd legacy_cpp
make
./puissance4
make test
```

### 2. Application mobile Flutter

```bash
cd mobile_app
flutter pub get
flutter test
flutter run
```

## Licence

Projet distribue sous licence [MIT](LICENSE).
