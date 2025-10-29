# 🔧 Configuration de Ayindé Shop Express

Ce fichier contient les instructions pour personnaliser votre boutique en ligne.

## 📱 Configuration WhatsApp

### Numéro Principal

Pour modifier le numéro WhatsApp principal, éditez le fichier `js/main.js` :

```javascript
// Ligne 2
const WHATSAPP_NUMBER = '2250700000000'; // Remplacez par votre numéro
```

**Format du numéro** : Code pays + numéro sans espaces ni caractères spéciaux
- Exemple Côte d'Ivoire : `2250700000000`
- Exemple France : `33600000000`
- Exemple Bénin : `22990000000`

### Lien Section À Propos

Dans `index.html`, recherchez et modifiez (ligne ~245) :

```html
<a href="https://wa.me/2250700000000?text=Bonjour%20Ayind%C3%A9%20Shop%20Express%20!" 
```

Remplacez `2250700000000` par votre numéro.

## 🌐 Réseaux Sociaux

### Liens à Modifier

Dans `index.html`, section pied de page (lignes ~283-295) :

```html
<!-- WhatsApp -->
<a href="https://wa.me/2250700000000" target="_blank">
    
<!-- Instagram -->
<a href="https://instagram.com/votre_compte" target="_blank">
    
<!-- Facebook -->
<a href="https://facebook.com/votre_page" target="_blank">
```

## 🔐 Compte Administrateur

### Compte par Défaut

**Nom d'utilisateur** : `admin`  
**Mot de passe** : `admin123`

### Modifier le Compte Admin

Pour changer les identifiants, vous devez :

1. Connectez-vous à l'espace admin
2. Accédez aux tables de données via l'API
3. Modifiez la table `admin_users`

**Ou** utilisez l'API directement :

```javascript
// Mise à jour via l'API REST
fetch('tables/admin_users/[ID_ADMIN]', {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
        username: 'nouveau_nom',
        password: 'nouveau_mot_de_passe'
    })
})
```

### ⚠️ Sécurité Importante

- Les mots de passe sont stockés en **clair** dans cette version
- Pour la production, implémentez un système de hashage
- N'utilisez jamais de mots de passe personnels importants

## 🎨 Personnalisation des Couleurs

### Couleurs Principales

Les couleurs sont définies via Tailwind CSS. Voici les classes utilisées :

- **Bleu principal** : `bg-blue-600`, `text-blue-600`
- **Vert WhatsApp** : `bg-green-500`, `text-green-500`
- **Rouge** : `bg-red-500`, `text-red-500`
- **Jaune** : `bg-yellow-500`, `text-yellow-500`

### Modifier le Thème

Pour changer le bleu par une autre couleur, remplacez dans les fichiers HTML :
- `blue-600` → `indigo-600` (violet)
- `blue-600` → `purple-600` (violet foncé)
- `blue-600` → `pink-600` (rose)
- `blue-600` → `teal-600` (vert-bleu)

Utilisez la recherche/remplacement dans votre éditeur de code.

## 📝 Textes à Personnaliser

### Nom de la Boutique

Recherchez et remplacez "Ayindé Shop Express" par le nom de votre boutique dans :
- `index.html`
- `admin.html`
- `README.md`

### Slogan de la Bannière

Dans `index.html` (lignes ~61-63) :

```html
<h2>Habille-toi avec style</h2>
<p>Commande ce que tu veux, quand tu veux.</p>
```

### Section À Propos

Dans `index.html` (lignes ~224-234), personnalisez la description de votre boutique.

## 🖼️ Images des Produits

### Sources d'Images Recommandées

1. **Unsplash** (gratuit) : https://unsplash.com/
2. **Pexels** (gratuit) : https://pexels.com/
3. **Pixabay** (gratuit) : https://pixabay.com/

### Format des URLs

Utilisez des URLs publiques directes :
- ✅ `https://images.unsplash.com/photo-123456?w=500`
- ✅ `https://i.imgur.com/abc123.jpg`
- ❌ Évitez les URLs de Google Drive ou Dropbox (nécessitent une authentification)

## 📊 Catégories de Produits

### Catégories Actuelles

1. T-shirts
2. Jeans
3. Chaussures
4. Accessoires
5. Autres

### Ajouter une Catégorie

Modifiez dans **3 fichiers** :

#### 1. `index.html` (ligne ~50)
```html
<select id="categoryFilter">
    <option value="">Toutes catégories</option>
    <option value="T-shirts">T-shirts</option>
    <!-- Ajoutez votre nouvelle catégorie -->
    <option value="Robes">Robes</option>
</select>
```

#### 2. `admin.html` (ligne ~192)
```html
<select id="productCategory">
    <option value="">Sélectionner...</option>
    <option value="T-shirts">T-shirts</option>
    <!-- Ajoutez votre nouvelle catégorie -->
    <option value="Robes">Robes</option>
</select>
```

#### 3. Schema de données
Utilisez l'API ou l'outil `TableSchemaUpdate` pour ajouter l'option dans le champ `category`.

## 💰 Devise

### Changer FCFA en une Autre Devise

1. Dans `js/main.js` et `js/admin.js`, fonction `formatPrice()` :

```javascript
function formatPrice(price) {
    return new Intl.NumberFormat('fr-FR', { 
        style: 'currency', 
        currency: 'EUR',  // Changez XOF en EUR, USD, etc.
        minimumFractionDigits: 0,
        maximumFractionDigits: 0
    }).format(price).replace('EUR', '€');  // Adaptez le symbole
}
```

**Codes devise courants** :
- `EUR` → Euro (€)
- `USD` → Dollar américain ($)
- `GBP` → Livre sterling (£)
- `XOF` → Franc CFA (FCFA)
- `MAD` → Dirham marocain (DH)

## 📞 Informations de Contact

### Email

Ajoutez votre email dans `README.md` et créez un lien dans `index.html` :

```html
<a href="mailto:votre@email.com">
    <i class="fas fa-envelope mr-2"></i>contact@ayindeshop.com
</a>
```

### Adresse Physique

Ajoutez une section adresse dans le pied de page si nécessaire.

## 🚀 Déploiement

Une fois personnalisé, déployez votre site via l'onglet **Publish** de l'interface.

## ✅ Checklist Avant Déploiement

- [ ] Numéro WhatsApp modifié
- [ ] Liens réseaux sociaux mis à jour
- [ ] Mot de passe admin changé
- [ ] Nom de la boutique personnalisé
- [ ] Produits réels ajoutés
- [ ] Images de qualité utilisées
- [ ] Textes à propos modifiés
- [ ] Catégories adaptées
- [ ] Test sur mobile et desktop

---

**Besoin d'aide ?** Consultez le `README.md` pour plus d'informations.
