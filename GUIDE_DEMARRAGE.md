# 🚀 Guide de Démarrage Rapide - Ayindé Shop Express

Bienvenue ! Ce guide vous aidera à démarrer rapidement avec votre boutique en ligne.

## 📋 Étape 1 : Accéder au Site

### Page Client (Visiteurs)
- Ouvrez `index.html` dans votre navigateur
- C'est la page que vos clients verront

### Page Admin (Vous)
- Ouvrez `admin.html` dans votre navigateur
- Ou cliquez sur "Admin" dans le menu du site

## 🔐 Étape 2 : Première Connexion Admin

**Identifiants par défaut :**
- Nom d'utilisateur : `admin`
- Mot de passe : `admin123`

⚠️ **Important** : Changez ce mot de passe après votre première connexion !

## 📦 Étape 3 : Ajouter Vos Produits

### Depuis l'Espace Admin

1. Connectez-vous à l'admin
2. Cliquez sur l'onglet **"Ajouter un produit"**
3. Remplissez le formulaire :
   - **URL de l'image** : Collez l'URL d'une image publique
   - **Nom du produit** : Ex: "T-shirt Premium Noir"
   - **Prix** : Ex: 10000 (en FCFA)
   - **Catégorie** : Sélectionnez dans la liste
   - **Description** : Courte description (facultatif)
   - **Mise en avant** : Cochez si c'est une nouveauté
4. Cliquez sur **"Ajouter le produit"**

### Où Trouver des Images ?

**Sites gratuits recommandés :**
- https://unsplash.com/ (recherchez "t-shirt", "jeans", etc.)
- https://pexels.com/
- https://pixabay.com/

**Comment obtenir l'URL :**
1. Trouvez votre image
2. Clic droit → "Copier l'adresse de l'image"
3. Collez dans le champ "URL de l'image"

## 🎨 Étape 4 : Personnaliser Votre Boutique

### Changer le Numéro WhatsApp

Ouvrez `js/main.js` avec un éditeur de texte et modifiez la ligne 2 :

```javascript
const WHATSAPP_NUMBER = '2250700000000';
```

Remplacez par votre numéro au format international (sans + ni espaces).

**Exemples :**
- Côte d'Ivoire : `2250700000000`
- France : `33600000000`
- Cameroun : `237600000000`

### Changer le Nom de la Boutique

Utilisez la fonction "Rechercher/Remplacer" de votre éditeur :
- Recherchez : `Ayindé Shop Express`
- Remplacez par : `Votre Nom de Boutique`

Fichiers concernés : `index.html`, `admin.html`

## 📱 Étape 5 : Tester Votre Site

### Tests à Effectuer

1. **Navigation** : Cliquez sur tous les liens du menu
2. **Recherche** : Essayez de rechercher un produit
3. **Filtres** : Testez les filtres par catégorie et prix
4. **Boutons** : Cliquez sur "Acheter" et "Contacter"
5. **Formulaire** : Remplissez et envoyez le formulaire de contact
6. **Admin** : Ajoutez, modifiez, supprimez un produit
7. **Mobile** : Testez sur votre téléphone (redimensionnez la fenêtre)

### Vérification WhatsApp

Quand vous cliquez sur "Acheter" ou "Contacter", WhatsApp devrait s'ouvrir avec un message pré-rempli.

## 📊 Étape 6 : Gérer les Demandes Clients

### Consulter les Demandes

1. Connectez-vous à l'admin
2. Cliquez sur l'onglet **"Demandes clients"**
3. Vous verrez toutes les demandes avec :
   - Nom et WhatsApp du client
   - Message
   - Recherche personnalisée (si fournie)
   - Statut actuel

### Actions Disponibles

- **Marquer "En cours"** : Vous traitez la demande
- **Marquer "Traitée"** : Demande complétée
- **Contacter** : Ouvre WhatsApp pour répondre au client

## 🎯 Étape 7 : Gérer Vos Produits

### Modifier un Produit

1. Allez dans l'onglet **"Produits"**
2. Cliquez sur le bouton bleu "✏️" (modifier)
3. Modifiez les informations
4. Cliquez sur "Enregistrer les modifications"

### Supprimer un Produit

1. Allez dans l'onglet **"Produits"**
2. Cliquez sur le bouton rouge "🗑️" (supprimer)
3. Confirmez la suppression

### Mettre en Avant un Produit

Cochez la case "Mise en avant" lors de l'ajout/modification.
Le produit apparaîtra dans la section "Nouveautés & Tendances".

## 🌐 Étape 8 : Déployer Votre Site

### Rendre Votre Site Accessible en Ligne

1. Allez dans l'onglet **"Publish"** de votre interface
2. Cliquez sur **"Publish"**
3. Vous recevrez une URL publique
4. Partagez cette URL avec vos clients !

### Partager Votre Boutique

Copiez l'URL et partagez sur :
- WhatsApp Status
- Instagram Bio
- Facebook
- Twitter
- TikTok

**Exemple de message :**
```
🛍️ Découvrez ma nouvelle boutique en ligne !
Vêtements stylés et tendances 👕👖👟

👉 [Votre URL]

Commandez facilement via WhatsApp 💬
Livraison rapide 🚚
```

## 📈 Conseils pour Réussir

### 1. Photos de Qualité
- Utilisez des images claires et bien éclairées
- Montrez le produit sous plusieurs angles
- Utilisez des photos sur fond blanc de préférence

### 2. Descriptions Attractives
- Soyez précis sur les tailles disponibles
- Mentionnez les couleurs disponibles
- Indiquez la composition (100% coton, etc.)

### 3. Prix Compétitifs
- Vérifiez les prix de vos concurrents
- Proposez des promotions régulières
- Mettez en avant les nouveautés

### 4. Service Client
- Répondez rapidement sur WhatsApp
- Soyez courtois et professionnel
- Suivez les demandes jusqu'au bout

### 5. Marketing
- Postez régulièrement sur les réseaux sociaux
- Utilisez des hashtags pertinents
- Organisez des jeux-concours
- Demandez des témoignages clients

## 🔧 Dépannage Rapide

### Le site ne s'affiche pas correctement
- Effacez le cache de votre navigateur (Ctrl+F5)
- Essayez un autre navigateur (Chrome, Firefox)
- Vérifiez que vous avez une connexion internet

### Les produits ne s'affichent pas
- Vérifiez que vous avez ajouté des produits dans l'admin
- Les URLs des images doivent être publiques et accessibles

### WhatsApp ne s'ouvre pas
- Vérifiez le numéro dans `js/main.js`
- Le format doit être sans espaces ni caractères spéciaux
- Testez sur un appareil avec WhatsApp installé

### Je ne peux pas me connecter à l'admin
- Vérifiez que vous utilisez : `admin` / `admin123`
- Effacez les cookies du navigateur
- Essayez en navigation privée

## 📞 Besoin d'Aide ?

### Documentation Complète
- Consultez `README.md` pour toutes les fonctionnalités
- Lisez `config.md` pour la personnalisation avancée

### Support
- Vérifiez les erreurs dans la console du navigateur (F12)
- Consultez les logs pour diagnostiquer les problèmes

## ✅ Checklist de Lancement

Avant de partager votre site avec le public :

- [ ] J'ai ajouté au moins 10 produits
- [ ] Toutes les images s'affichent correctement
- [ ] J'ai changé le mot de passe admin
- [ ] Mon numéro WhatsApp est correct
- [ ] J'ai testé tous les boutons
- [ ] Le site fonctionne sur mobile
- [ ] J'ai personnalisé les textes
- [ ] Les liens réseaux sociaux sont à jour
- [ ] J'ai testé le formulaire de contact
- [ ] Le site est déployé (Publish)

## 🎉 C'est Parti !

Votre boutique **Ayindé Shop Express** est maintenant prête !

Commencez à ajouter vos produits, partagez votre lien, et faites vos premières ventes ! 🚀

**Bonne chance avec votre business ! 💪**

---

*Créé avec ❤️ pour votre succès*
