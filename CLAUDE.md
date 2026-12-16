# KM0 — brief pour Claude Code

Ce fichier résume tout ce qui a été décidé avec Morgan (fondateur) avant ce dépôt. Lis-le en entier avant toute action, et garde-le à jour quand une décision change.

## 1. La marque

- **Nom :** KM0 (kilomètre zéro). Logo texte : `km0` avec le 0 en vert citron.
- **Signature :** « Hybrid care for men ». **Slogan :** « Hybride, comme toi. » (EN : « Hybrid, like you. »).
- **Positionnement :** soins du corps pour hommes actifs, qui courent, soulèvent et récupèrent. C'est un positionnement sport et soin, **sans aucune connotation sexuelle**. La marque est incarnée par Morgan lui-même (course, entraînement hybride) et soutenue par du sponsoring de clubs.
- **Produits :** formules courtes, fabriquées en France.
- **Domaines (OVH) :**
  - **km0care.com** est le domaine principal.
  - **km0.care** redirige en 301 vers km0care.com.
- **Marchés :** la France d'abord, puis l'Espagne, puis les États-Unis.

## 2. Ton et règles d'écriture

- Le ton est masculin, clair, concis, direct et premium. Il est précis et pince-sans-rire, différent de Siwon.
- Les produits sont **numérotés** : le numéro en grand (N°00), le nom en petit.
- **Interdits :**
  - toute mention 18+ ;
  - tout vocabulaire sexuel ou de plaisir ;
  - la marque déposée « Hyrox » (écrire « hybride » à la place) ;
  - les faux avis ou faux témoignages ;
  - toute affirmation présentée comme vraie alors qu'elle ne l'est pas encore (tests, certifications, chiffres).
- **Publicité Meta (Instagram) :** c'est une contrainte impérative. Les familles 0, 1 et 2 portent la communication. La famille 3 (intime) n'apparaît **jamais** dans les pubs : elle vit sur le site, en dernier, présentée comme une famille à part entière (« ça fait partie du quotidien, comme le reste »).
- **Allégations à faire valider avant le lancement :**
  - « 99 % d'origine naturelle » doit être calculé selon la norme ISO 16128 ;
  - les ingrédients bio doivent être identifiés ;
  - le gel intime est un dispositif médical : marquage CE dans l'UE, FDA 510(k) aux États-Unis ;
  - les allégations nutrition doivent être conformes aux règles EFSA.

## 3. La gamme : 4 familles

| Famille | Couleur des packs | Produits |
|---|---|---|
| **0 · Quotidien** | craie | N°00 stick anti-frottements 50 g (produit d'appel, 17 €, mini 15 g) · N°01 gel lavant corps + intime 200 ml · N°02 lingettes après-sport ×20 · N°03 déodorant corps entier 75 g |
| **1 · Récup** | graphite | N°10 crème pieds 75 ml · N°11 huile de massage 2-en-1 100 ml · N°12 baume récup peau 50 ml · N°13 gel de massage effet frais 150 ml |
| **2 · Nutrition** | ambre | N°20 électrolytes ×20 sticks · N°21 créatine monohydrate 300 g · N°22 protéine nature 750 g · N°23 gel énergie 12 × 40 g (en sachet) |
| **3 · Intime** (en dernier) | noir | N°30 gel intime base eau 100 ml (16,90 €) · N°31 sérum confort 50 ml (27,90 €) · N°32 complément transit 60 gélules (34,90 €) |

Produits **retirés** (ne pas les réintroduire) :
- la poire de lavement ;
- la bougie de massage ;
- toute la famille Endurance / Trail : pansements, protège-tétons, serviette microfibre, kit dossard.

Une famille « Accessoires » est envisageable **plus tard** ; le numéro 4 lui est réservé.

**Palette :**
- noir #1A1917 ;
- vert citron #E4FF6A (couleur d'accent de la marque, **ne pas la modifier**) ;
- craie #F2F0EA / #ECE8E1 ;
- ambre #F2B84B ;
- terre cuite #7A2E22.

**Typographies :** Bricolage Grotesque (titres) et Martian Mono (étiquettes et numéros), via Google Fonts.

## 4. Ce dépôt

- C'est un site vitrine statique (HTML/CSS, sans build), hébergé **gratuitement** sur GitHub Pages.
- **Pages actuelles :**
  - `index.html` : accueil, avec les familles 0, 1 et 2 et un encart vers la famille 3 ;
  - `famille-3.html` : famille intime ;
  - `n00.html` à `n13.html` et `n30.html` à `n32.html` : fiches produit.
  - Il n'y a pas encore de fiches pour la Nutrition (N°20 à N°23).
- **Pas de panier :**
  - les boutons « voir » renvoient à la fiche produit ;
  - « être prévenu du lancement » ouvre un mail vers `contact@km0care.com`.
- Le fichier `CNAME` contient `km0care.com`. Le fichier `.nojekyll` est présent.
- Les packs produits sont dessinés en SVG directement dans les pages.

## 5. Méthode de travail

- **Avant tout changement :** travailler sur une branche `test`, pousser, montrer un aperçu à Morgan, et ne fusionner dans `main` qu'après son feu vert explicite (« c'est bon » ou « go »).
- **À chaque modification**, vérifier l'affichage en largeur ordinateur (1440 px) et mobile (390 px).
- **Ne jamais :**
  - committer de secrets ;
  - supprimer de pages sans accord ;
  - modifier les DNS sans accord explicite de Morgan.

## 6. Tâches à dérouler, dans l'ordre

1. **Dépôt :**
   - créer le dépôt GitHub `km0-site` (public, nécessaire pour GitHub Pages gratuit) ;
   - pousser ce dossier sur `main` ;
   - créer la branche `test`.
2. **GitHub Pages :**
   - activer Pages depuis `main`, dossier racine, avec le domaine personnalisé `km0care.com` ;
   - donner à Morgan l'URL de test `https://<compte>.github.io/km0-site/` en attendant les DNS.
3. **DNS chez OVH**, zone km0care.com. Morgan le fait lui-même, ou donne son accord explicite pour qu'on le fasse :
   - supprimer les enregistrements A et CNAME par défaut sur la racine et sur `www` ;
   - ajouter quatre enregistrements A sur la racine : `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` ;
   - ajouter un CNAME `www` vers `<compte>.github.io.` ;
   - rediriger km0.care en 301 vers `https://km0care.com` ;
   - une fois le certificat émis, cocher « Enforce HTTPS ».
4. **Adresse de contact :** créer la boîte ou la redirection `contact@km0care.com` chez OVH. Tous les boutons du site y renvoient.
5. **Mentions légales**, obligatoires en France : créer `mentions-legales.html` et l'ajouter au pied de page. Il faut demander à Morgan :
   - la société éditrice, avec forme, adresse, SIREN ou NIF et directeur de publication ;
   - l'hébergeur à mentionner : GitHub Inc., 88 Colin P. Kelly Jr St, San Francisco, CA 94107, USA.
   Ajouter une politique de confidentialité minimale. Le site n'a ni cookies ni formulaire, seulement des liens mailto.
6. **Fiches Nutrition :** créer `n20.html` à `n23.html` sur le modèle des autres fiches et les relier depuis l'accueil.
   - Phrases et atouts déjà validés pour la vidéo :
     - N°20 : « Pendant l'effort. Sans sucre. » ;
     - N°21 : « Monohydrate. Rien d'autre. » ;
     - N°22 : « Pour reconstruire après la séance. » ;
     - N°23 : « Les glucides qui tiennent la distance. ».
   - Faire relire les allégations par Morgan.
7. **Vidéo de présentation :**
   - quand Morgan fournit le MP4 exporté (versions FR et EN), l'ajouter sur l'accueil en `<video>` avec `controls`, `playsinline` et `preload="metadata"`, sous la section manifeste ;
   - compresser si le fichier dépasse 25 Mo.
8. **Version anglaise :**
   - dupliquer le site sous `/en/` avec les textes en anglais (signature « Hybrid care for men », slogan « Hybrid, like you. ») ;
   - ajouter un sélecteur FR/EN dans l'en-tête.
9. **Prix :** remplacer les prix manquants quand Morgan les donne. Aujourd'hui, seuls le N°00 et les N°30 à N°32 en ont un.
10. **Plus tard, quand les ventes démarrent :** migrer vers Shopify en reprenant ce design, puis rediriger le domaine. Shopify n'est pas gratuit, donc ce n'est pas pour tout de suite.

## 7. Ressources créées avant ce dépôt, sur claude.ai

- **Maquette du site (canvas) :** https://claude.ai/artifact/W8TFc47RApS1ukXdmfKw5P
- **Plaquette associés (slides) :** https://claude.ai/artifact/PN29epEydggBqjJuvj8Coq
- **Vidéo de présentation :**
  - FR : https://claude.ai/artifact/AYFNLyaMEhqhcCJ1zeJno6
  - EN : https://claude.ai/artifact/XL2qGSZ5rNis5oWGoBNSSV
  - Elles durent environ 1 min 44 et montrent chaque famille puis chaque produit, sur une musique style bande-annonce, sans bruitages de type bulles ou clics.
