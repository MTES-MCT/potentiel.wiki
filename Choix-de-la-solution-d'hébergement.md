En octobre 2020, nous démarrons le projet de migrer l'hébergement de nos services d'un VPS Ovh vers une nouvelle solution qui permettrait un meilleur déploiement continu.

Voici les différentes pistes avec leurs spécificités, avantages et inconvénients.

# Solution actuelle: VPS sur Ovh

Une machine VPS qui tourne sur Ubuntu, configurée entièrement à la main.

## Fonctionnement en local
* Aucune structure, les services sont démarrés en ligne de commande sur la machine (ex: node server.js)

### Avantages
* Simplicité
* Configuration libre (le dev gère à 100%)
### Inconvénients
* Différences d'environnement/config entre devs
## Déploiement en prod
* Connexion en ssh sur la machine
* git pull && npm run build
* migration de schéma de base, si nécessaire 
### Avantages
* Simplicité, contrôle total
### Inconvénients
* Travail manuel
* Le développeur est garant du savoir de déploiement (bus effect)

# Paas : Clever Cloud

# K8s managé : Ovh ou Scaleway