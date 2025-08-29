# 🍕 Documentation - API Commande de Pizzas

Bienvenue sur la documentation du projet !  
Cette documentation est divisée en plusieurs sections :

- [Introduction](./Introduction.md)
- [Routes API](./Routes.md)
- [Base de données](./Base-de-donnees.md)
- [Schéma visuel](./Schema.md)

# 1.  Introduction
Ce projet est une API REST permettant de gérer des commandes de pizzas.  
Elle fournit des routes pour :
- Consulter les pizzas disponibles
- Passer une commande
- Suivre l’état d’une commande
- Gérer les utilisateurs

# Routes de l'API - Commandes de Pizza
## Authentification

### POST /login
- **Description** : Permet à un utilisateur de se connecter.
- **Body (exemple)** :
  ```json
  {
    "email": "client@pizza.com",
    "password": "monMotDePasse"
  }
# Pizzas
## GET /pizzas
* Liste des pizzas disponible
