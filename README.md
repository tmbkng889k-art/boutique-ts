# Mini-boutique TypeScript (`boutique-ts`)

Application web de e-commerce développée en TypeScript pur avec Vite dans le cadre du cours **Développement front React avec TypeScript** (ISI).

## Lancer le projet en local

1. Installer les dépendances :
   ```bash
   npm install
   ```
2. Démarrer le serveur de développement :
   ```bash
   npm run dev
   ```
3. Compiler et vérifier les types TypeScript :
   ```bash
   npm run build
   ```

## Fonctionnalités (Partie 1)

- Affichage dynamique du catalogue des produits avec prix formatés en francs CFA (`F CFA`).
- Gestion des articles épuisés (`stock === 0`).
- Recherche en temps réel par nom de produit et filtrage par catégorie.
- Panier interactif : ajout d'articles, suppression d'une ligne, compteur d'articles et calcul automatique du total.
## Fonctionnalités (Partie 2)

- Affichage du message « Votre panier est vide. » et bouton « Vider le panier » avec confirmation.
- Gestion stricte du stock en temps réel sur chaque carte produit et blocage au stock disponible.
- Modification des quantités directement dans le panier via les boutons `+` et `-` (suppression automatique si la quantité tombe à 0).
- Tri dynamique du catalogue (ordre du catalogue, prix croissant, prix décroissant, nom de A à Z) combiné à la recherche et au filtre par catégorie.
- Résumé complet de la commande (sous-total, remise, frais de livraison de `2 000 F CFA`, offerte à partir de `30 000 F CFA` après remise).
- Sauvegarde et restauration sécurisées du panier après rechargement via `localStorage`.

### Code promo de test

- **`TERANGA10`** : applique une remise de **10 %** sur le sous-total (insensible à la casse et aux espaces autour).
