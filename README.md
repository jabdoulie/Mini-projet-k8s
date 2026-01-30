# Inventaire de Matériel IT - Déploiement Kubernetes

## Team 7

## Description

Application d'inventaire de matériel IT composée de :
- **Frontend** : Angular (servi via Nginx)
- **Backend** : FastAPI (API REST)
- **Base de données** : PostgreSQL (persistance)

## Architecture Kubernetes

```
                    ┌─────────────────────────────────────────────────────┐
                    │                   Namespace: inventory               │
                    │                                                     │
   inventory.local  │  ┌──────────────────────────────────────────────┐  │
        │           │  │              Ingress (nginx)                  │  │
        ▼           │  │  /     → frontend:80                          │  │
   ┌─────────┐      │  │  /api  → backend:8000 (rewrite: strip /api)   │  │
   │ Ingress │──────│  └──────────────────────────────────────────────┘  │
   └─────────┘      │           │                    │                    │
                    │           ▼                    ▼                    │
                    │   ┌──────────────┐    ┌──────────────┐             │
                    │   │   Frontend   │    │   Backend    │             │
                    │   │  Deployment  │    │  Deployment  │             │
                    │   │   (Nginx)    │    │  (FastAPI)   │             │
                    │   └──────────────┘    └──────┬───────┘             │
                    │                              │                      │
                    │                              ▼                      │
                    │                     ┌──────────────┐                │
                    │                     │  PostgreSQL  │                │
                    │                     │ StatefulSet  │                │
                    │                     │    + PVC     │                │
                    │                     └──────────────┘                │
                    └─────────────────────────────────────────────────────┘
```

## Prérequis

- Minikube installé et configuré
- kubectl installé
- Docker installé

## Déploiement

### 1. Démarrer Minikube et activer l'addon Ingress

```bash
minikube start
minikube addons enable ingress
```

### 2. Configurer l'environnement Docker pour Minikube

```bash
eval $(minikube docker-env)
```

### 3. Builder les images Docker

```bash
# Builder l'image backend
cd backend
docker build -t inventory-backend:latest .

# Builder l'image frontend
cd ../frontend
docker build -t inventory-frontend:latest .
```

### 4. Configurer /etc/hosts (optionnel)

Pour utiliser le nom de domaine `inventory.local`, ajouter l'entrée suivante dans `/etc/hosts` :

```bash
# Ajouter dans /etc/hosts (nécessite sudo)
echo "127.0.0.1 inventory.local" | sudo tee -a /etc/hosts
```

> **Note** : Avec le driver Docker, utilisez `127.0.0.1` car l'accès se fait via port-forward.

### 5. Déployer les manifests Kubernetes

```bash
# Créer le namespace
kubectl apply -f k8s/namespace.yaml

# Déployer PostgreSQL
kubectl apply -f k8s/postgres/secret.yaml
kubectl apply -f k8s/postgres/configmap.yaml
kubectl apply -f k8s/postgres/pvc.yaml
kubectl apply -f k8s/postgres/statefulset.yaml
kubectl apply -f k8s/postgres/service.yaml

# Attendre que PostgreSQL soit prêt
kubectl wait --for=condition=ready pod/postgres-0 -n inventory --timeout=120s

# Déployer le Backend
kubectl apply -f k8s/backend/deployment.yaml
kubectl apply -f k8s/backend/service.yaml

# Déployer le Frontend
kubectl apply -f k8s/frontend/deployment.yaml
kubectl apply -f k8s/frontend/service.yaml

# Déployer l'Ingress
kubectl apply -f k8s/ingress.yaml
```

### 6. Vérifier le déploiement

```bash
# Vérifier tous les pods
kubectl get pods -n inventory

# Vérifier les services
kubectl get svc -n inventory

# Vérifier l'ingress
kubectl get ingress -n inventory
```

## Tester l'application

### Exposer l'application (obligatoire avec le driver Docker)

Si vous utilisez Minikube avec le driver Docker (par défaut), vous devez créer un port-forward pour accéder à l'application :

```bash
# Lancer le port-forward (laisser tourner dans un terminal)
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8080:80 --address=127.0.0.1
```

### Via curl

```bash
# Tester le frontend
curl http://127.0.0.1:8080/

# Tester le health check du backend
curl http://127.0.0.1:8080/api/health

# Lister les équipements
curl http://127.0.0.1:8080/api/equipment
```

### Via le navigateur

Ouvrir **http://127.0.0.1:8080** dans votre navigateur.

> **Note** : L'application utilise le port 8080 car le port-forward redirige le trafic vers le contrôleur Ingress de Minikube.

## Structure du projet

```
.
├── backend/                    # Code source FastAPI
│   ├── Dockerfile
│   ├── main.py
│   ├── db.py
│   └── requirements.txt
├── frontend/                   # Code source Angular
│   ├── Dockerfile
│   ├── nginx.conf
│   └── src/
├── db/
│   └── init.sql               # Script d'initialisation de la DB
├── k8s/                        # Manifests Kubernetes
│   ├── namespace.yaml
│   ├── ingress.yaml
│   ├── backend/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   ├── frontend/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── postgres/
│       ├── configmap.yaml     # Script init.sql
│       ├── secret.yaml        # Credentials DB
│       ├── pvc.yaml           # Volume persistant
│       ├── statefulset.yaml
│       └── service.yaml
├── docker-compose.yml          # Pour développement local
└── README.md
```

## Composants Kubernetes

| Composant | Type | Description |
|-----------|------|-------------|
| `inventory` | Namespace | Namespace dédié pour l'application |
| `postgres` | StatefulSet | Base de données PostgreSQL avec PVC |
| `postgres-secret` | Secret | Credentials PostgreSQL |
| `postgres-init` | ConfigMap | Script d'initialisation SQL |
| `backend` | Deployment | API REST FastAPI |
| `frontend` | Deployment | Application Angular via Nginx |
| `inventory-ingress` | Ingress | Routage HTTP vers le frontend (/) |
| `inventory-ingress-api` | Ingress | Routage HTTP vers le backend (/api) avec rewrite |

## Endpoints API

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | `/api/health` | Health check |
| GET | `/api/equipment` | Lister tous les équipements |
| POST | `/api/equipment` | Créer un équipement |
| PATCH | `/api/equipment/{id}/status` | Modifier le statut |
| DELETE | `/api/equipment/{id}` | Supprimer un équipement |

## Diagnostics

### Vérifier les logs

```bash
# Logs du backend
kubectl logs -f deployment/backend -n inventory

# Logs du frontend
kubectl logs -f deployment/frontend -n inventory

# Logs de PostgreSQL
kubectl logs -f statefulset/postgres -n inventory
```

### Accéder à PostgreSQL

```bash
kubectl exec -it postgres-0 -n inventory -- psql -U inventory -d inventorydb
```

### Vérifier la connectivité

```bash
# Tester le backend depuis l'intérieur du cluster
kubectl run test-curl --image=curlimages/curl --rm -it --restart=Never -n inventory -- curl -s http://backend:8000/health
```

## Nettoyage

```bash
# Supprimer tous les composants
kubectl delete namespace inventory

# Arrêter Minikube
minikube stop
```

## Sécurité

- ✅ La base de données PostgreSQL n'est pas exposée hors du cluster (ClusterIP)
- ✅ Les credentials de la DB sont stockés dans un Secret Kubernetes
- ✅ L'Ingress expose uniquement les services frontend et backend
