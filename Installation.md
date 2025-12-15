# ⚙️ Installation - Weatheronline 

cette page explique comment installer et configurer weatheronline , un outil permettant d'obtenir la météo en tant réel et les prévisions à 7 jours.

-----

## 🧰 prérequis 

Avant d'installer weatheronline, assurez-vous d'avoir

- Note.js 18 ou version superieur
- Git installé
- Une connexion internet
- une clé API weatheronline (gratuite)

----

## 🌐 Utilisation en ligne (simple)

Aucune installation n’est nécessaire.  
Accédez simplement au site :
https://weatheronline.com

Recherchez une ville → la météo s’affiche.

---

## 💻 Installation locale (développeur)

### 1. Cloner le projet

```bash
git clone https://github.com/votre-org/WeatherOnline.git
cd WeatherOnline
```

2. Installer les dependances 
```bash
npm install
```

3. Ajouter votre clé API
```bash
API_KEY=VOTRE_CLE_API
```
4. Lancer l'application
```bash
npm start
```
Votre interface locale est disponible ici :
>http://localhost:4000

⬅ Retour à la Home
---
<br>
<br>
## ✅ *PAGE : Usage*
```bash
markdown
```

## 🖥 Utilisation – WeatherOnline

>Cette page décrit comment utiliser WeatherOnline pour consulter la météo, effectuer une recherche ou afficher les prévisions.

---

## 🔍 Rechercher une ville

1. Entrez le nom d’une ville dans la barre de recherche  
2. Cliquez sur **Rechercher**  
3. Les données météo apparaissent immédiatement :

- Température actuelle  
- Humidité  
- Vitesse du vent  
- Pression  
- Condition météo (ensoleillé, nuageux, pluie…)  

---

## 🌡 Exemple d'utilisation via l'interface

### Recherche : **Paris**

Vous verrez :

- **Température :** 21°C  
- **Vent :** 8 km/h  
- **Humidité :** 60%  
- **Condition :** Nuageux  

---

## 🗓 Prévisions sur 7 jours

Cliquez sur **Forecast** pour afficher :

- température max/min  
- condition météo  
- pour chaque jour de la semaine  

---

## 🧪 Utilisation en ligne de commande (option développeur)

```bash
node weather.js "Paris"
```

Résultat:
Paris - 21°C - Nuageux
Humidité : 60%
Vent : 8 km/h

ℹ Conseils d’utilisation
	•	Vérifiez bien l’orthographe des villes
	•	Utilisez l’autocomplétion pour aller plus vite
	•	Rafraîchissez les données toutes les 10 minutes

