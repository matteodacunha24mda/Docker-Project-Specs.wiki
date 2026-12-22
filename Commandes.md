# Changements du docker-compose : segmentation réseau

## Résumé

Le réseau unique `backend` a été remplacé par **3 réseaux** pour isoler les services.

| Réseau | Rôle |
|---|---|
| `db` | Base de données ↔ microservices |
| `backend` | Microservices ↔ API Gateway |
| `gateway` | Entrée côté Nginx (API Gateway) |

## Modifications

### 1. Nouveaux réseaux

```yaml
networks:
  backend:
    driver: bridge
  gateway:   # ajouté
    driver: bridge
  db:        # ajouté
    driver: bridge
```

### 2. Base de données

Avant : `backend` → Après : `db`

```yaml
ms-payroll-database:
  networks:
    - db
```

La base n'est plus sur le réseau `backend` : l'API Gateway ne peut plus la joindre.

### 3. Microservices (get, post, put, delete)

Ajout du réseau `db`. Les services post, put et delete héritent de la configuration via l'ancre YAML `*employees-service`.

```yaml
ms-payroll-employees-get:
  networks:
    - backend
    - db
```

### 4. API Gateway (Nginx)

Ajout du réseau `gateway`.

```yaml
ms-payroll-api-gateway:
  networks:
    - backend
    - gateway
```

## Schéma des accès

```
gateway ── API Gateway ── backend ── Microservices ── db ── MySQL
```

- L'API Gateway ne voit que les microservices.
- Seuls les microservices accèdent à MySQL.

## Commandes

```bash
# Arrêter et supprimer l'ancienne stack
docker compose down

# Reconstruire et relancer
docker compose up -d --build

# Vérifier l'état des conteneurs
docker compose ps

# Lister les réseaux créés
docker network ls

# Voir quels conteneurs sont dans un réseau
docker network inspect <projet>_db
docker network inspect <projet>_backend
docker network inspect <projet>_gateway

# Revenir état de base
docker system prune -a --volumes

# MYSQL
docker exec -it ms-payroll-database sh
mysql -u payroll -p
# Utiliser la bonne db
use "nom_db"
# Voir le contenu
select * from "tables";

# Connecter depuis un autre container 
mysql -h ms-payroll-database -u payroll -p

# TCPDUMP
tcpdump -i any -nn port 8080

# Pour ajouter un microservice il faut ajouter dans docker-compose.yaml
  ms-payroll-employees-patch:
    <<: *employees-service
    build: ms-patch
    container_name: ms-payroll-employees-patch

# Sous API gateway
      ms-payroll-employees-patch:
        condition: service_healthy

# Et dans nginx.conf

    upstream microservice_patch {
        server ms-payroll-employees-patch:8080;
    }

        PATCH   microservice_patch;




```


## Commandes utiles

docker compose config                 # vérifier la syntaxe du YAML
docker compose up -d --build          # construire et lancer
docker compose ps                     # état et ports
docker compose logs -f <service>      # suivre les logs
docker compose up -d --build <service>   # reconstruire un seul service
docker compose restart <service>      # redémarrer (n'applique pas les changements du YAML)
docker compose down                   # arrêter et supprimer conteneurs et réseaux
docker compose down -v                # idem + volumes (efface la base !)
