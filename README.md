# Site Internet INSSEDS

Ce dépôt contient le site vitrine de l'INSSEDS Data University.

## Contenu

- `index.html` : page complète du site, avec CSS et JavaScript intégrés.
- `logo INSSEDS.jpg` : logo officiel utilisé sur le site.
- `pub.jpeg` : visuel principal de communication.
- `assets/` : images institutionnelles et portraits utilisés dans les sections du site.
- `*.pdf` : documentation officielle des formations, diplômes et programmes.

## Consultation locale

Ouvrir `index.html` dans un navigateur moderne.

Pour un aperçu avec serveur local :

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Puis ouvrir `http://127.0.0.1:8765/`.

## Déploiement

Le site est statique. Il peut être publié depuis la racine du dépôt avec GitHub Pages, Netlify ou tout hébergeur compatible HTML statique.

Sur GitHub Pages, choisir la branche principale et le dossier racine comme source de publication.
