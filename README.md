# km0care.com — site vitrine KM0

Site statique (HTML/CSS, aucune dépendance) : accueil, famille 3 (intime) et une page par produit.

## Mise en ligne gratuite avec GitHub Pages

1. Créer un dépôt `km0-site` et y pousser ce dossier (branche `main`).
2. Dans le dépôt : Settings → Pages → Source « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Le fichier `CNAME` contient déjà `km0care.com`. Dans Settings → Pages, cocher « Enforce HTTPS » une fois le certificat prêt.

## DNS chez OVH (zone km0care.com)

| Type  | Sous-domaine | Cible                    |
|-------|--------------|--------------------------|
| A     | (vide)       | 185.199.108.153          |
| A     | (vide)       | 185.199.109.153          |
| A     | (vide)       | 185.199.110.153          |
| A     | (vide)       | 185.199.111.153          |
| CNAME | www          | `<ton-compte>.github.io.` |

Supprimer d'abord les anciens enregistrements A / CNAME par défaut d'OVH sur la racine et `www`.

km0.care : redirection visible permanente (301) vers `https://km0care.com` (OVH → Domaines → km0.care → Redirection).

## À compléter avant de partager largement

- Mentions légales (obligatoires en France) : éditeur, hébergeur (GitHub Inc.), contact.
- Prix définitifs (les fiches sans prix affichent seulement « voir » / « être prévenu du lancement »).
- Boîte mail `contact@km0care.com` à créer chez OVH (les boutons y renvoient).
