<p align="center">
  <img src="media/icon-192.png" width="120" alt="Vache/Taureau">
</p>

<h1 align="center">Vache/Taureau</h1>

<p align="center">
  <em>Jeu de réflexion et de déduction (Bulls and Cows) en PWA, sans publicité ni suivi.</em>
</p>

<p align="center">
  <a href="https://github.com/zdig1/vache-taureau/releases/latest">
    <img src="https://img.shields.io/github/v/release/zdig1/vache-taureau?label=version&color=ffd700" alt="Version">
  </a>
  <img src="https://img.shields.io/badge/Plateforme-Web%20%7C%20PWA-green.svg" alt="Plateforme">
  <img src="https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JS-yellow.svg" alt="Stack">
  <a href="https://github.com/zdig1/vache-taureau/stargazers">
    <img src="https://img.shields.io/github/stars/zdig1/vache-taureau?style=social" alt="Étoiles">
  </a>
</p>

> **Version actuelle :** v2.0.0 — démo en ligne sur [zdig1.github.io/vache-taureau](https://zdig1.github.io/vache-taureau/).

---

## Table des matières

- [Aperçu](#aperçu)
- [Fonctionnalités](#fonctionnalités)
- [Règles du jeu](#règles-du-jeu)
- [Plateformes](#plateformes)
- [Installation et lancement](#installation-et-lancement)
- [Modules principaux](#modules-principaux)
- [Captures d'écran](#captures-décran)
- [Structure du dépôt](#structure-du-dépôt)
- [Feuille de route](#feuille-de-route)
- [Technologies](#technologies)
- [Synchronisation des scores (expérimental)](#synchronisation-des-scores-expérimental)
- [Licence](#licence)
- [Contribution](#contribution)
- [Liens](#liens)

---

## Aperçu

**Vache/Taureau** est une application web progressive (PWA) légère où le joueur doit retrouver un nombre secret à partir d'indices donnés à chaque essai.

L'objectif est d'offrir une expérience **rapide, lisible, jouable hors ligne et sans dépendance lourde**, avec sauvegarde locale des parties et des classements.

<p align="center">
  <img src="screenshot.png" alt="Aperçu de Vache/Taureau" width="360">
</p>

---

## Fonctionnalités

- **3 niveaux de difficulté :** 3 chiffres (Facile), 4 chiffres (Classic) et 5 chiffres (Difficile).
- **Contrôle des saisies :** chiffres uniques, premier chiffre différent de `0`, blocage des doublons déjà tentés.
- **Historique en temps réel :** affichage des essais avec compteurs **Vaches (`V`)** et **Taureaux (`T`)**.
- **Profil joueur :** choix d'un pseudo personnalisé ou génération d'un pseudo aléatoire.
- **Persistance de partie :** reprise automatique du secret, des essais, du chronomètre et de l'historique (`localStorage`).
- **Classement et statistiques locales :** Top 10 par niveau, total de parties jouées, meilleur score et réinitialisation possible.
- **Mode hors ligne :** mise en cache des ressources via Service Worker et page de repli `offline.html`.

---

## Règles du jeu

1. Le jeu génère un nombre secret composé de chiffres uniques (sans `0` en première position).
2. À chaque proposition, le jeu retourne :
   - **Taureau (`T`) :** chiffre correct **à la bonne position**.
   - **Vache (`V`) :** chiffre correct **à la mauvaise position**.
3. La victoire est obtenue lorsque tous les chiffres sont des **Taureaux**.

---

## Plateformes

- **Application web :** [zdig1.github.io/vache-taureau](https://zdig1.github.io/vache-taureau/)
- **Android / iOS / Bureau :** installable en **PWA** depuis le navigateur (partage / *Ajouter à l'écran d'accueil*).

---

## Installation et lancement

### Prérequis

- Un serveur HTTP local (requis pour l'enregistrement du Service Worker).

### Lancer en local

```bash
git clone https://github.com/zdig1/vache-taureau.git
cd vache-taureau

# Option 1 — Python
python3 -m http.server 8080

# Option 2 — Node.js
npx serve .
```

Ouvrez ensuite `http://localhost:8080`.

### Modules principaux

| Fichier | Rôle |
|---|---|
| `index.html` | Interface, modales (règles, options, pseudo, stats, scores, victoire) et enregistrement du SW |
| `game.js` | Mécanique du jeu, génération du secret, validation, sauvegarde locale et classement |
| `style.css` | Mise en forme responsive et code couleur par niveau |
| `sw.js` | Service Worker (caches `static-v1.4` et `dynamic-v1.4`, repli hors ligne) |
| `manifest.webmanifest` | Configuration PWA, icônes et capture |
| `offline.html` | Écran affiché hors ligne sans ressource en cache |
| `score.js` | Prototype de cache et synchronisation via l'API GitHub (non inclus dans `index.html`) |
| `scores.json` | Structure JSON initiale des scores |

---

## Captures d'écran

| Partie en cours | Modales & options | Hors ligne |
|---|---|---|
| ![Partie](screenshot.png) | *(à ajouter)* | *(à ajouter)* |

---

## Structure du dépôt

```text
vache-taureau/
├── media/                # Icônes PWA (icon-192.png, icon-512.png)
├── game.js               # Logique du jeu et scores locaux
├── index.html            # Point d'entrée de l'application
├── manifest.webmanifest  # Manifeste PWA
├── offline.html          # Page de repli hors ligne
├── score.js              # Prototype sync GitHub (non branché)
├── scores.json           # Données initiales des scores
├── screenshot.png        # Capture d'écran
├── style.css             # Feuille de styles
├── sw.js                 # Service Worker
└── README.md
```

---

## Feuille de route

- [x] Niveaux 3, 4 et 5 chiffres
- [x] Historique et validation des essais
- [x] Gestion du pseudo et statistiques locales
- [x] Mode hors ligne (PWA)
- [ ] Chargement et sécurisation du classement en ligne (`score.js`)
- [ ] Harmonisation des chemins d'icônes et métadonnées PWA

---

## Technologies

- **HTML5 / CSS3 / JavaScript vanilla**
- **localStorage** — sauvegarde de la partie, du pseudo et des scores locaux
- **Service Worker & Web App Manifest** — cache et installation PWA

---

## Synchronisation des scores (expérimental)

`score.js` contient une ébauche de lecture/écriture vers `scores.json` via l'API GitHub, mais il n'est pas chargé par `index.html` et la version active utilise uniquement le stockage local. Pour un classement partagé en production, évitez d'exposer un jeton GitHub côté client et passez par un backend ou un mécanisme dédié.

---

## Licence

Ajoutez un fichier `LICENSE` si vous souhaitez préciser les conditions de réutilisation du code.

---

## Contribution

Les retours, signalements de bugs et améliorations sont bienvenus :

1. **Forkez** le dépôt
2. **Créez une branche** (`git checkout -b feature/amelioration`)
3. **Validez** vos modifications (`git commit -m 'Ajout ...'`)
4. **Poussez** (`git push origin feature/amelioration`)
5. **Ouvrez une Pull Request**

---

## Liens

- **GitHub :** https://github.com/zdig1/vache-taureau
- **Application web :** https://zdig1.github.io/vache-taureau/

---

<p align="center">
  <strong>Projet web léger et jouable hors ligne.</strong><br>
  <em>zdig1</em>
</p>
