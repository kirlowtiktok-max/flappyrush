# Flappy Rush

Un clone de Flappy Bird en HTML5 Canvas, vanilla JS (aucune dépendance).

## Lancer en local

Le jeu charge des images/sons via `fetch`, donc il faut le servir par HTTP
(pas juste ouvrir `index.html` en `file://`). Depuis ce dossier :

```bash
python3 -m http.server 8080
```

Puis ouvrir [http://localhost:8080](http://localhost:8080). N'importe quel
autre serveur statique fonctionne aussi (`npx serve`, `php -S`, etc.).

## Déployer

Le jeu est 100 % statique (HTML/CSS/JS + assets), aucun build requis.
Tous les chemins vers `assets/` sont relatifs : le jeu fonctionne aussi bien
servi à la racine d'un domaine que sous un sous-dossier.

### GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <url-du-repo>
git push -u origin main
```

Puis dans **Settings → Pages** du repo GitHub : source = branche `main`,
dossier `/ (root)`. Le jeu sera servi sous `https://<user>.github.io/<repo>/`
(chemins relatifs = pas de config supplémentaire nécessaire).

### Vercel

```bash
npx vercel
```

Aucune configuration nécessaire : Vercel sert le dossier tel quel comme site
statique.

## Mode VS en ligne (en cours de construction)

Un serveur de matchmaking (`server/`) existe pour le futur mode "VS en
ligne" — file d'attente, appariement automatique, création de room avec
seed partagée. Le client de jeu ne s'y connecte pas encore (squelette
serveur uniquement pour l'instant). Voir [server/README.md](server/README.md)
pour le lancer et le tester.

## Structure

- `index.html`, `style.css`, `js/game.js` — le jeu
- `assets/images/`, `assets/sounds/` — sprites et sons
- `assets/images_v2/` — sources brutes des sprites (avant détourage), gardées
  pour référence
- `assets/*.py` — scripts de traitement d'assets (détourage, génération du
  logo) ; pas nécessaires pour faire tourner le jeu
- `server/` — serveur de matchmaking pour le mode VS en ligne (voir plus haut)

## Configuration du gameplay

Tous les réglages (physique, difficulté, seuils de médailles, chemins des
sprites) sont centralisés en haut de `js/game.js`, dans l'objet `CONFIG`,
avec des commentaires expliquant chaque groupe de valeurs.
