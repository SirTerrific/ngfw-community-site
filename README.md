# NGFW Community — Site web (GitHub Pages)

Site statique de présentation et de documentation pour **NGFW Community**, prêt à être publié sur `https://sirterrific.github.io/ngfw-community-site/`.

## Contenu

- `index.html` : page d'accueil (présentation, architecture à pipeline virtuel, 4 catégories d'applications, tableau des éléments remplacés/retirés par rapport à Arista ETM, téléchargement).
- `docs.html` : documentation produit (installation hors-ligne & kiosk, Protect, Filter, Perform, Connect, système & indépendance).
- `assets/style.css` : thème sombre NGFW Community (`#071220` / `#3DD6C6` / `#1E6FA8`).
- `assets/logo-*.svg` : logos **Écu Copyleft** copiés depuis `ngfw_src/branding/`.
- `.nojekyll` : désactive le traitement Jekyll sur GitHub Pages.

## Déploiement sur GitHub Pages

1. Créer le dépôt public `SirTerrific/ngfw-community-site` sur GitHub.
2. Depuis ce dossier (`ngfw-community-site/`) :

```bash
git init -b main
git add .
git commit -m "feat: initial NGFW Community product site"
git remote add origin https://github.com/SirTerrific/ngfw-community-site.git
git push -u origin main
```

3. Dans **Settings → Pages** du dépôt, sélectionner **Deploy from a branch** → `main` / `/ (root)`.
4. Publier l'ISO (`ngfw-community-trixie-amd64.iso`, ~1,51 Gio < limite 2 Gio) dans **Releases** du dépôt (ne pas la commiter dans Git).
