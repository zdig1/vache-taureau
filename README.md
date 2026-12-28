# 🐂🐄 Vache/Taureau

Application web progressive (PWA) du jeu de logique et de déduction **Vache/Taureau** (*Bulls and Cows*), développée en HTML, CSS et JavaScript vanilla.

Démo : [zdig1.github.io/vache-taureau](https://zdig1.github.io/vache-taureau/)

## ✨ Fonctionnalités

- **3 niveaux de difficulté** : 3 chiffres (Facile), 4 chiffres (Classic), 5 chiffres (Difficile).
- **Validation des propositions** : chiffres uniques, premier chiffre différent de `0`, prévention des doublons dans l'historique.
- **Historique en direct** : affichage chronologique des essais avec compteurs de **Vaches (`V`)** et **Taureaux (`T`)**.
- **Profil & personnalisation** : définition d'un pseudo personnalisé ou génération d'un pseudo aléatoire.
- **Scores & statistiques locales** : top 10 par niveau, meilleur score et nombre de parties stockés dans `localStorage`.
- **Persistance de partie** : restauration automatique de la partie en cours (secret, essais, historique, chronomètre).
- **Mode hors ligne (PWA)** : mise en cache des ressources via Service Worker (`sw.js`) et page de secours `offline.html`.

## 🎮 Règles du jeu

1. Le jeu génère un nombre secret composé de chiffres uniques (sans `0` en première position).
2. À chaque tentative, vous recevez deux indices :
   - **Taureau (`T`)** : chiffre correct **à la bonne position**.
   - **Vache (`V`)** : chiffre correct **à la mauvaise position**.
3. La partie est gagnée lorsque tous les chiffres sont des **Taureaux**.

## 📁 Structure du projet

- `index.html` — Interface, modales (règles, options, pseudo, statistiques, scores, victoire) et enregistrement du Service Worker.
- `game.js` — Logique du jeu, génération du secret, validation, sauvegarde locale, statistiques et classement.
- `style.css` — Mise en forme responsive et thème visuel.
- `manifest.webmanifest` — Métadonnées PWA, icônes et configuration d'installation.
- `sw.js` — Service Worker (caches `static-v1.4` et `dynamic-v1.4`, repli hors ligne).
- `offline.html` — Écran affiché en cas d'absence de réseau sans cache disponible.
- `score.js` — Module expérimental de cache/synchronisation des scores via l'API GitHub.
- `scores.json` — Structure JSON initiale des scores.

## 🚀 Lancer le projet en local

Comme un Service Worker nécessite un contexte HTTP(S) (ou `localhost`), utilisez un serveur local :

```bash
git clone [https://github.com/zdig1/vache-taureau.git](https://github.com/zdig1/vache-taureau.git)
cd vache-taureau

# Avec Python
python -m http.server 8080

# Ou avec Node.js
npx serve .
