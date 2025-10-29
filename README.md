# 🛍️ Ayindé Shop Express

**Ayindé Shop Express** est une boutique en ligne moderne et responsive spécialisée dans la vente de vêtements et articles de mode (t-shirts, jeans, chaussures, accessoires).

## 🌟 Fonctionnalités Implémentées

### ✅ Interface Client (Page d'Accueil)

- **En-tête moderne** avec logo et menu de navigation responsive
- **Bannière principale** avec texte d'accroche : "Habille-toi avec style. Commande ce que tu veux, quand tu veux."
- **Catalogue dynamique** présentant les produits sous forme de cartes élégantes avec :
  - Photo du produit
  - Nom et description (facultatif)
  - Prix en FCFA
  - Catégorie
  - Bouton "Acheter" (redirection WhatsApp)
  - Bouton "Contacter" (ouverture WhatsApp)
- **Section Nouveautés** affichant les produits mis en avant
- **Barre de recherche** pour trouver rapidement un produit
- **Filtres par catégorie** : T-shirts, Jeans, Chaussures, Accessoires, Autres
- **Tri par prix** : croissant ou décroissant
- **Design responsive** : fonctionne parfaitement sur mobile, tablette et desktop

### ✅ Formulaire de Contact Client

- **Formulaire simple et intuitif** avec :
  - Nom du client
  - Numéro WhatsApp
  - Message
- **Champ de recherche personnalisée** : permet aux clients de décrire un produit recherché s'ils ne le trouvent pas dans le catalogue
- **Exemple** : "Je cherche une chemise blanche taille M"
- **Soumission des demandes** enregistrées dans la base de données
- **Intégration WhatsApp** : ouvre automatiquement une conversation WhatsApp après l'envoi

### ✅ Espace Administrateur Complet

- **Authentification sécurisée** :
  - Nom d'utilisateur : `admin`
  - Mot de passe : `admin123`
  - Session sécurisée avec sessionStorage
- **Tableau de bord admin** avec 3 onglets :

#### 1. 📦 Gestion des Produits
- Affichage de tous les produits en tableau
- Informations visibles : image, nom, prix, catégorie, statut nouveauté
- Actions disponibles :
  - ✏️ Modifier un produit
  - 🗑️ Supprimer un produit

#### 2. ➕ Ajouter/Modifier un Produit
- **Formulaire complet** avec :
  - URL de l'image du produit
  - Nom du produit (facultatif)
  - Prix en FCFA
  - Catégorie (liste déroulante)
  - Description (facultatif)
  - Case à cocher "Mise en avant" pour afficher dans les nouveautés
- Les nouveaux produits apparaissent en premier
- Modification en temps réel

#### 3. 📧 Demandes Clients
- Liste de toutes les demandes clients
- Affichage des informations :
  - Nom et WhatsApp du client
  - Date et heure de la demande
  - Message
  - Recherche personnalisée (si fournie)
  - Statut : Nouvelle / En cours / Traitée
- Actions disponibles :
  - Marquer comme "En cours"
  - Marquer comme "Traitée"
  - Contacter directement via WhatsApp
- Badge de notification pour les nouvelles demandes

### ✅ Intégration WhatsApp

- **Bouton "Commander sur WhatsApp"** dans la section À propos
- **Bouton "Acheter"** sur chaque produit : ouvre WhatsApp avec un message pré-rempli contenant les détails du produit
- **Bouton "Contacter"** sur chaque produit : ouvre WhatsApp pour poser des questions
- **Contact automatique** après soumission du formulaire client
- **Numéro WhatsApp** à configurer : `+225 07 00 00 00 00` (à remplacer par le vrai numéro)

### ✅ Design Moderne

- **Palette de couleurs** : Bleu (#2563EB), Blanc, Noir, touches de Vert pour WhatsApp
- **Typographie** : Police Poppins (Google Fonts)
- **Framework CSS** : Tailwind CSS via CDN
- **Icônes** : Font Awesome 6
- **Animations** : Transitions fluides et effets hover
- **Responsive** : S'adapte à toutes les tailles d'écran

### ✅ Section Pied de Page

- Copyright : © 2025 Ayindé Shop Express
- Liens vers réseaux sociaux :
  - WhatsApp
  - Instagram
  - Facebook

## 📁 Structure du Projet

```
ayinde-shop-express/
│
├── index.html           # Page d'accueil client
├── admin.html          # Page d'administration
├── README.md           # Documentation
│
├── js/
│   ├── main.js        # JavaScript de la page client
│   └── admin.js       # JavaScript de l'espace admin
│
└── Tables (Base de données)
    ├── products              # Produits du catalogue
    ├── customer_requests     # Demandes des clients
    └── admin_users          # Comptes administrateurs
```

## 🗄️ Schémas de Données

### Table: `products`
- `id` : Identifiant unique
- `name` : Nom du produit
- `price` : Prix en FCFA
- `image_url` : URL de l'image
- `category` : Catégorie (T-shirts, Jeans, Chaussures, Accessoires, Autres)
- `description` : Description du produit
- `is_featured` : Produit mis en avant (nouveauté)
- `created_at` : Date de création
- `updated_at` : Date de modification

### Table: `customer_requests`
- `id` : Identifiant unique
- `customer_name` : Nom du client
- `whatsapp` : Numéro WhatsApp
- `message` : Message du client
- `custom_request` : Recherche personnalisée
- `status` : Statut (nouvelle, en_cours, traitée)
- `request_date` : Date de la demande

### Table: `admin_users`
- `id` : Identifiant unique
- `username` : Nom d'utilisateur
- `password` : Mot de passe (stocké en clair pour démo)
- `last_login` : Dernière connexion

## 🚀 Démarrage Rapide

### Accès Client
1. Ouvrez `index.html` dans votre navigateur
2. Parcourez le catalogue
3. Utilisez la recherche et les filtres
4. Achetez via WhatsApp ou contactez le vendeur

### Accès Admin
1. Ouvrez `admin.html` ou cliquez sur "Admin" dans le menu
2. Connectez-vous avec :
   - **Nom d'utilisateur** : `admin`
   - **Mot de passe** : `admin123`
3. Gérez vos produits et consultez les demandes clients

## ⚙️ Configuration

### Numéro WhatsApp
Pour personnaliser le numéro WhatsApp, modifiez la constante dans `js/main.js` :

```javascript
const WHATSAPP_NUMBER = '2250700000000'; // Remplacez par votre numéro
```

Format : Code pays + numéro (ex: 2250700000000 pour la Côte d'Ivoire)

### Liens Réseaux Sociaux
Modifiez les liens dans le pied de page de `index.html` :

```html
<a href="https://instagram.com/votre_compte" target="_blank">
<a href="https://facebook.com/votre_page" target="_blank">
```

## 📊 Produits d'Exemple

Le site contient 6 produits d'exemple :
1. T-shirt Premium Noir (8 500 FCFA) - Nouveauté ⭐
2. Jean Slim Bleu (15 000 FCFA) - Nouveauté ⭐
3. Baskets Sport (22 000 FCFA)
4. Casquette Urban (5 000 FCFA) - Nouveauté ⭐
5. T-shirt Blanc Classique (7 000 FCFA)
6. Jean Noir Déchiré (18 000 FCFA)

## 🎯 Fonctionnalités Clés

✅ Catalogue dynamique et responsive  
✅ Recherche et filtres avancés  
✅ Intégration WhatsApp complète  
✅ Espace admin sécurisé  
✅ Gestion CRUD des produits  
✅ Suivi des demandes clients  
✅ Section nouveautés  
✅ Design moderne et professionnel  
✅ Mobile-first responsive  

## 🔒 Sécurité

⚠️ **Note importante** : Dans cette version de démonstration, les mots de passe sont stockés en clair. Pour une utilisation en production, il est recommandé de :
- Implémenter un système de hashage des mots de passe (bcrypt, etc.)
- Utiliser HTTPS
- Ajouter une authentification JWT
- Limiter les tentatives de connexion

## 📱 Compatibilité

- ✅ Chrome / Edge
- ✅ Firefox
- ✅ Safari
- ✅ Mobile (iOS & Android)
- ✅ Tablettes

## 🛠️ Technologies Utilisées

- **HTML5** : Structure sémantique
- **Tailwind CSS** : Framework CSS moderne
- **JavaScript ES6+** : Logique applicative
- **Font Awesome 6** : Icônes
- **Google Fonts** : Typographie (Poppins)
- **RESTful Table API** : Gestion des données
- **Fetch API** : Requêtes HTTP

## 📈 Prochaines Étapes Recommandées

### Améliorations Suggérées :

1. **Paiement en ligne**
   - Intégration de solutions de paiement mobile (Orange Money, MTN Money, Moov Money)
   - Système de panier d'achat

2. **Gestion avancée**
   - Gestion des stocks
   - Tailles et couleurs pour chaque produit
   - Statistiques de ventes dans l'admin
   - Système de promotions et réductions

3. **Expérience client**
   - Système d'avis clients
   - Wishlist (liste de souhaits)
   - Historique des commandes
   - Notifications email

4. **SEO et Performance**
   - Optimisation des images (lazy loading)
   - Meta tags pour le référencement
   - Sitemap XML
   - Schema.org markup

5. **Fonctionnalités sociales**
   - Partage de produits sur les réseaux sociaux
   - Galerie Instagram intégrée
   - Témoignages clients

## 📞 Support

Pour toute question ou assistance, contactez-nous via :
- 💬 WhatsApp : +225 07 00 00 00 00
- 📧 Email : contact@ayindeshop.com
- 📱 Instagram : @ayindeshop
- 📘 Facebook : Ayindé Shop Express

## 📄 Licence

© 2025 Ayindé Shop Express - Tous droits réservés

---

**Développé avec ❤️ pour Ayindé Shop Express**
