## Vue d'ensemble

<img width="1417" height="734" alt="image" src="https://github.com/user-attachments/assets/9fa3a6d6-e3ed-443b-b241-8fbc4031b806" />


Application de gestion d'employés basée sur des microservices, déployée avec Docker Compose. Toutes les requêtes passent par une API Gateway qui les redirige vers le microservice adapté. Les données sont stockées dans une base MySQL.

## Composants

### Client
Envoie les requêtes HTTP (par exemple avec `curl`) vers `localhost` sur le port 80. C'est le seul point d'entrée de l'infrastructure.

### API Gateway (Nginx, port 80)
Reverse proxy qui reçoit toutes les requêtes et les redirige vers le bon microservice selon la méthode HTTP (GET, POST, PUT ou DELETE).

- Les autres méthodes sont rejetées (erreur 405).
- Si un service est arrêté, il renvoie une erreur 503.
- C'est le seul conteneur dont le port est publié vers l'extérieur.

### Microservices (Spring Boot / Java 17, port 8080)
Chaque microservice a un seul rôle (principe : une responsabilité par service). Ils sont accessibles uniquement depuis le réseau Docker.

| Microservice | Rôle |
|---|---|
| `ms-get` | Lit les employés |
| `ms-post` | Crée un employé |
| `ms-put` | Modifie un employé |
| `ms-delete` | Supprime un employé |

### Base de données (MySQL 8, port 3306)
Stocke les données des employés (base `payroll`). Les 4 microservices s'y connectent via JDBC. Elle n'est pas accessible depuis l'extérieur.

### Volume `mysql-payroll-data`
Stockage persistant : les données restent même si le conteneur MySQL est supprimé ou recréé.

### Réseau Docker `backend` (bridge)
Réseau privé qui relie tous les conteneurs. Ils se trouvent entre eux par leur nom (par exemple `ms-payroll-database`) grâce au DNS interne de Docker.

## Ports et protocoles

| Liaison | Protocole | Port |
|---|---|---|
| Client → Gateway | HTTP | 80 |
| Gateway → Microservices | HTTP | 8080 |
| Microservices → Base de données | JDBC (protocole MySQL) | 3306 |

## Ordre de démarrage

1. La **base de données** démarre en premier.
2. Les **microservices** démarrent une fois la base prête.
3. La **gateway** démarre une fois les microservices prêts.

Docker vérifie chaque étape avec des healthchecks.

