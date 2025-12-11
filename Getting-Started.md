# 🏠 Introduction
Bienvenue dans l’application météo !  
Cette section vous explique comment **démarrer rapidement l’application**, configurer votre environnement et tester vos premières fonctionnalités.

---

## 🚀 Étape 1 : Prérequis
Avant de commencer, assurez-vous d’avoir :
- Un ordinateur avec Windows, macOS ,Linux ou encore sur portable
- Une connexion internet pour récupérer les données météo
```mermaid
graph TD
    A[Début] --> B{Utilisateur connecté?}
    B -->|Oui| C[AfficHER LA page d'accuiel]
    B -->|Non| D[Page de connexion]
    B -->|Non| E[Page d'inscription]
    D --> F[Saisir vos identifiants]
    E --> G[Saisir UN NOUVEAUX identifiants]
    F --> H{les identifiants sont ils corrects?}
    G --> H{les identifiants sont ils corrects?}
    H -->|non| B{Utilisateur connecté?}
    H -->|oui| C[AfficHER LA page d'accuiel]
    
   
   
   
 
```