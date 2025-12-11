# Foire Aux Questions (FAQ)
## Questions Générales
#### *Qu'est-ce que Weather Online ?*
Weather Online est une application de météorologie en ligne qui fournit des données météorologiques précises et en temps réel pour n'importe quel endroit dans le monde. L'application offre des prévisions détaillées, des alertes météo, et un accès via API pour les développeurs.
#### *Weather Online est-il gratuit ?*
Nous proposons plusieurs formules :

- Gratuit : Accès limité avec 1 000 requêtes par jour
- Basic : 9,99€/mois avec 10 000 requêtes par jour
- Pro : 49,99€/mois avec 100 000 requêtes par jour
- Entreprise : Tarification personnalisée pour vos besoins spécifiques

#### *Quelles sont les sources de données de Weather Online ?*
Nos données proviennent de multiples sources fiables :

- Stations météorologiques nationales (Météo-France, NOAA, etc.)
- Satellites météorologiques
- Radars doppler
- Réseaux de capteurs IoT
- Modèles de prévision numériques avancés

## Utilisation de l'Application
#### *Comment rechercher la météo d'une ville ?*

1. Utilisez la barre de recherche en haut de la page
2. Tapez le nom de votre ville
3. Sélectionnez la localisation dans les résultats
4. Les informations météo s'affichent automatiquement

Vous pouvez également utiliser votre géolocalisation en cliquant sur l'icône 📍.
#### *Quelle est la précision des prévisions ?*

- 24 heures : Précision de ~95%
- 3 jours : Précision de ~85%
- 7 jours : Précision de ~75%

La précision diminue naturellement avec le temps. Nous mettons à jour nos prévisions toutes les heures pour maintenir la meilleure exactitude possible.
#### *Comment activer les notifications d'alertes météo ?*

- Accédez aux Paramètres
- Sélectionnez Notifications
- Activez les types d'alertes souhaitées :

  - Orages
  - Vents violents
  - Températures extrêmes
  - Précipitations importantes
  - Brouillard dense


#### *Puis-je consulter la météo hors ligne ?*
Oui ! L'application met en cache les dernières données consultées. Vous pouvez voir les informations des dernières 6 heures même sans connexion internet. Pour actualiser les données, une connexion est nécessaire.
#### *Comment ajouter plusieurs villes favorites ?*

1. Recherchez la ville souhaitée
2. Cliquez sur l'icône ⭐ en haut à droite
3. La ville est ajoutée à vos favoris
4. Accédez à vos favoris via le menu latéral

Vous pouvez ajouter jusqu'à 10 villes en version gratuite, et illimité en version Pro.


## API et Développement
#### *Comment obtenir une clé API ?*

1. Créez un compte sur Weather Online
2. Accédez à votre Tableau de bord
3. Cliquez sur Générer une clé API
4. Copiez votre clé et conservez-la en sécurité

⚠️ Ne partagez jamais votre clé API publiquement.
#### *Quelles sont les limites de l'API ?*

|Plan                  |Requête/Jour               |Requête/minute                   |Prix        |
|:---------------------|:--------------------------|:--------------------------------|------------|
|Gratuit               |1000                       |60                               |0€          |
|Basic                 |10000                      |600                              |9,99€/mois  |
|Pro                   |100000                     |3000                             |49,99€/mois |
|Entreprise            |Illimité                   |Personnalisé                     |Sur Devis   |

#### *Quels formats de données sont supportés ?*
L'API retourne les données au format JSON. Les unités disponibles sont :

- metric : Celsius, m/s, hPa (par défaut)
- imperial : Fahrenheit, mph, hPa
- standard : Kelvin, m/s, hPa

#### *Comment gérer les erreurs API ?*
Toutes les erreurs suivent ce format :
```bash
{
  "error": {
    "code": 400,
    "message": "Description de l'erreur",
    "details": "Informations supplémentaires"
  }
}
```
#### **Codes d'erreur courants** :

- 400 : Paramètres invalides
- 401 : Clé API manquante ou invalide
- 429 : Limite de requêtes dépassée
- 500 : Erreur serveur

#### *Existe-t-il des SDKs disponibles ?*
Oui, nous proposons des SDKs officiels pour :

- JavaScript/TypeScript (npm)
- Python (pip)
- Java (Maven)
- Go (go get)
- Ruby (gem)

Consultez la documentation des SDKs pour plus d'informations.
#### *L'API supporte-t-elle CORS ?*
Oui, l'API supporte CORS pour toutes les origines en mode développement. En production, configurez vos domaines autorisés dans votre tableau de bord.

##Données Météorologiques
#### *Quelle est la différence entre température ressentie et température réelle ?*

- Température réelle : Température mesurée par les capteurs
- Température ressentie : Température perçue par le corps humain en tenant compte du vent (effet du refroidissement éolien) et de l'humidité (indice de chaleur)

#### *Que signifient les codes de condition météo ?*
Exemples de codes :

- clear : Ciel dégagé
- partly_cloudy : Partiellement nuageux
- cloudy : Nuageux
- light_rain : Pluie légère
- heavy_rain : Pluie forte
- thunderstorm : Orage
- snow : Neige
- fog : Brouillard

#### *Comment sont calculées les prévisions ?*
Nos prévisions utilisent :

- Modèles numériques : Équations physiques de l'atmosphère
- Intelligence artificielle : Apprentissage automatique sur données historiques
- Assimilation de données : Intégration continue des observations
- Ensemble forecasting : Combinaison de plusieurs modèles

#### *À quelle fréquence les données sont-elles actualisées ?*

- Météo actuelle : Toutes les 10 minutes
- Prévisions horaires : Toutes les heures
- Prévisions journalières : Toutes les 6 heures
- Alertes météo : En temps réel

## Compte et Facturation
#### *Comment modifier mon abonnement ?*

1. Connectez-vous à votre compte
2. Allez dans Paramètres > Abonnement
3. Sélectionnez Changer de plan
4. Choisissez votre nouveau plan

Les changements prennent effet immédiatement. En cas de passage à un plan supérieur, vous êtes facturé au prorata.
#### *Puis-je annuler mon abonnement ?*
Oui, vous pouvez annuler à tout moment sans frais. Votre accès reste actif jusqu'à la fin de la période payée. Aucun remboursement n'est effectué pour la période en cours.
#### *Quels moyens de paiement acceptez-vous ?*
Nous acceptons :

- Cartes bancaires (Visa, Mastercard, American Express)
- PayPal
- Virement bancaire (plan Entreprise uniquement)

#### *Comment obtenir une facture ?*
Les factures sont automatiquement envoyées par email à chaque paiement. Vous pouvez également les télécharger depuis votre tableau de bord dans Facturation > Historique.

## Confidentialité et Sécurité
#### *Mes données de localisation sont-elles partagées ?*
Non. Vos données de localisation ne sont jamais vendues ni partagées avec des tiers. Elles sont uniquement utilisées pour vous fournir des prévisions météo personnalisées.
#### *Comment sont sécurisées mes données ?*

- Chiffrement SSL/TLS pour toutes les communications
- Authentification sécurisée (OAuth 2.0)
- Stockage chiffré des données sensibles
- Conformité RGPD
- Audits de sécurité réguliers

#### *Puis-je supprimer mon compte ?*
Oui. Accédez à Paramètres > Compte > Supprimer mon compte. Cette action est irréversible et supprime toutes vos données définitivement sous 30 jours.

## Support Technique
#### *Comment contacter le support ?*

- Email : [support@weather-online.com](mailto:support@weather-online.com)
- Chat en direct : Disponible 24/7 sur l'application
- Forum communautaire : community.weather-online.com
- Documentation : docs.weather-online.com

#### *Quel est le temps de réponse du support ?*

- Plan Gratuit : 48-72 heures
- Plan Basic : 24 heures
- Plan Pro : 12 heures
- Plan Entreprise : Support prioritaire < 4 heures

#### *Où signaler un bug ?*

- Utilisez le formulaire de bug dans l'application
- Ou envoyez un email à [bugs@weather-online.com](mailto:bugs@weather-online.com)
- Ou créez une issue sur notre [GitHub](https://github.com/weather-online/issues)

#### *L'application est-elle disponible sur mobile ?*
Oui ! Weather Online est disponible sur :

- iOS : App Store (iOS 14+)
- Android : Google Play (Android 8+)
- Web : Version responsive accessible depuis n'importe quel navigateur


## Problèmes Courants
#### *La météo ne se charge pas*
**Solutions** :

1. Vérifiez votre connexion internet
2. Actualisez la page (F5)
3. Videz le cache de votre navigateur
4. Désactivez temporairement les extensions/bloqueurs de publicité
5. Essayez un autre navigateur

#### *Les notifications ne fonctionnent pas*
**Solutions** :

1. Vérifiez que les notifications sont activées dans les paramètres de l'app
2. Autorisez les notifications dans les paramètres de votre appareil
3. Vérifiez que vous avez une connexion internet
4. Réinstallez l'application si le problème persiste

### **Erreur 401** : Non autorisé
Cette erreur signifie que votre clé API est invalide ou expirée.

- Vérifiez que vous utilisez la bonne clé
- Régénérez une nouvelle clé si nécessaire
- Vérifiez que votre compte est actif

### **Erreur 429** : Trop de requêtes
Vous avez dépassé la limite de requêtes de votre plan.

Attendez que le compteur se réinitialise
Optimisez vos requêtes (mise en cache, regroupement)
Passez à un plan supérieur si nécessaire

## Vous ne trouvez pas votre réponse ?
Contactez notre équipe support à [support@weather-online.com](mailto:support@weather-online.com) ou consultez notre [documentation complète](https://docs.weather-online.com/).