# Formulaire de Sélection Client AdWords pour n8n

Ce projet contient un formulaire interactif pour sélectionner un client et récupérer son ID ADS AdWords, conçu pour être utilisé avec n8n.

## Contenu du Projet

- **client-form.html** : Formulaire HTML interactif avec interface moderne
- **clients-config.json** : Configuration des clients avec leurs IDs ADS
- **n8n-workflow-example.json** : Exemple de workflow n8n pour intégrer le formulaire

## Fonctionnalités

- Interface moderne et responsive
- Sélection d'un seul client (radio buttons)
- Affichage du nom et de l'ID ADS de chaque client
- Validation et envoi des données à n8n
- Retour visuel de la sélection

## Configuration des Clients

Modifiez le fichier `clients-config.json` pour ajouter vos propres clients :

```json
{
  "clients": [
    {
      "id": 1,
      "name": "Nom du Client",
      "adsId": "XXX-XXX-XXXX"
    }
  ]
}
```

**Important** : Mettez également à jour la liste des clients dans le fichier `client-form.html` (ligne ~124) pour qu'elle corresponde à votre configuration.

## Intégration avec n8n

### Méthode 1 : Webhook Simple

1. Dans n8n, créez un nouveau workflow
2. Ajoutez un node **Webhook**
3. Configurez le Webhook :
   - Method : POST
   - Path : client-selection (ou autre)
   - Respond : Using 'Respond to Webhook' Node
4. Copiez l'URL du webhook
5. Dans `client-form.html`, décommentez et modifiez la fonction `sendToN8N()` (ligne ~216) :
```javascript
const webhookURL = 'VOTRE_URL_WEBHOOK_N8N';
```

### Méthode 2 : Utiliser le Workflow Exemple

1. Importez le fichier `n8n-workflow-example.json` dans n8n
2. Le workflow contient :
   - **Webhook** : Reçoit les données POST
   - **IF** : Vérifie que l'adsId est présent
   - **Set** : Configure les variables (clientName, adsId, timestamp)
   - **Response** : Renvoie une confirmation

### Méthode 3 : Form Trigger (n8n Cloud)

1. Utilisez le node **Form Trigger** dans n8n
2. Hébergez votre formulaire directement dans n8n
3. n8n générera une URL publique pour votre formulaire

## Utilisation du Formulaire

1. Ouvrez `client-form.html` dans un navigateur
2. Sélectionnez un client en cliquant sur sa carte
3. Cliquez sur "Valider la sélection"
4. Les données sont envoyées à n8n avec :
   - `clientName` : Nom du client sélectionné
   - `adsId` : ID ADS AdWords du client
   - `timestamp` : Horodatage de la sélection

## Variables Récupérées dans n8n

Dans votre workflow n8n, vous pouvez accéder aux variables suivantes :

```javascript
// Nom du client
{{$json.body.clientName}}

// ID ADS AdWords (variable principale)
{{$json.body.adsId}}

// Horodatage
{{$json.body.timestamp}}
```

## Personnalisation

### Modifier les Clients

Éditez les deux fichiers :
1. `clients-config.json` (pour la documentation)
2. La variable `clients` dans `client-form.html` (ligne ~124)

### Changer le Style

Les styles CSS sont dans la section `<style>` de `client-form.html`. Vous pouvez modifier :
- Les couleurs (gradient violet par défaut)
- Les tailles de police
- Les espacements
- Les animations

### Ajouter des Champs

Dans le formulaire HTML, vous pouvez ajouter d'autres champs :
- Textarea pour des notes
- Select pour des options supplémentaires
- Inputs pour des données additionnelles

## Exemple d'Utilisation dans n8n

Après avoir récupéré l'ID ADS, vous pouvez :

1. **Requête API Google Ads** : Utiliser l'adsId pour faire des requêtes à l'API Google Ads
2. **Stocker en Base de Données** : Enregistrer la sélection dans une base
3. **Envoyer un Email** : Notifier l'équipe de la sélection
4. **Déclencher un Processus** : Lancer un workflow spécifique au client

## Déploiement

### Option 1 : Hébergement Web Simple
- Hébergez `client-form.html` sur n'importe quel serveur web
- GitHub Pages, Netlify, Vercel, etc.

### Option 2 : n8n Form Trigger
- Utilisez le HTML directement dans n8n
- Pas besoin d'hébergement externe

### Option 3 : Serveur Local
- Ouvrez simplement le fichier HTML localement pour les tests

## Sécurité

Pour la production :
- Ajoutez une authentification
- Validez les données côté serveur
- Utilisez HTTPS
- Limitez l'accès au webhook n8n
- Ajoutez des tokens de sécurité

## Support

Pour toute question ou problème, consultez la documentation n8n : https://docs.n8n.io/
