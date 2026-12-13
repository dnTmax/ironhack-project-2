# Application de vote sur AWS EKS avec CI/CD et GitOps

Déploiement de bout en bout d'une application microservices (Python, Node.js, .NET, Redis, PostgreSQL) sur un cluster **Amazon EKS**, avec un pipeline **GitHub Actions** qui construit, publie et déploie automatiquement à chaque push.

> Projet 2 du bootcamp DevOps & Cloud Computing - Ironhack (2026)

![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazonaws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

## Architecture

```mermaid
flowchart LR
    U[Utilisateur] -->|HTTPS| GW[Gateway API<br/>NGINX]
    GW --> V[vote<br/>Python / Flask]
    GW --> R[result<br/>Node.js]
    V --> RD[(Redis)]
    RD --> W[worker<br/>.NET]
    W --> PG[(PostgreSQL<br/>volume EBS gp3)]
    R --> PG
    PG -. CronJob 02:00 .-> S3[(Sauvegarde S3)]
```

```mermaid
flowchart LR
    Dev[git push main] --> GA[GitHub Actions]
    GA -->|build matrix<br/>vote, result, worker| DH[Docker Hub<br/>tag = SHA du commit]
    GA -->|OIDC, sans clé AWS stockée| EKS[kubectl apply<br/>+ rollout status]
```

## Ce que j'ai mis en place

**Cluster EKS** (`cluster.yaml`, eksctl)
- Cluster `us-east-1`, node group de 2 à 3 instances `t3.medium`
- OIDC activé, add-ons `aws-ebs-csi-driver` et `metrics-server`

**Pipeline CI/CD** (`.github/workflows/ci-cd-pipeline.yml`)
- Build en parallèle des 3 images (matrice `vote`, `result`, `worker`) avec Docker Buildx
- Images taguées avec le SHA du commit : chaque version est traçable et réversible
- Authentification AWS par **OIDC** : aucune clé d'accès stockée dans GitHub
- Déploiement automatique : mise à jour des manifests, `kubectl apply`, attente du rollout

**Kubernetes** (`k8s/`)
- Exposition via la **Gateway API** (NGINX) avec `HTTPRoute` et redirection HTTP vers HTTPS
- Stockage persistant PostgreSQL sur une `StorageClass` **gp3**
- **HorizontalPodAutoscaler** sur le service `vote`
- **NetworkPolicies** pour restreindre les flux entre services
- **CronJob** de sauvegarde PostgreSQL (`pg_dump`) vers **S3** tous les jours à 2 h, via un ServiceAccount dédié
- ConfigMaps et ServiceAccounts séparés par service

## Structure

```
.
├── .github/workflows/ci-cd-pipeline.yml   # Pipeline build + deploy
├── cluster.yaml                           # Définition du cluster EKS (eksctl)
├── k8s/
│   ├── cluster/   # namespace, StorageClass gp3, Gateway, HTTPRoute, redirection
│   └── app/       # ConfigMaps, SA, Postgres, Redis, vote, result, worker,
│                  # NetworkPolicies, HPA, CronJob de sauvegarde
├── vote/  result/  worker/                # Code et Dockerfiles des 3 services
└── *.pdf                                  # Guides d'installation et présentation
```

## Lancer le projet

Prérequis : `aws` CLI, `eksctl`, `kubectl`, un compte Docker Hub.

```bash
# 1. Créer le cluster
eksctl create cluster -f cluster.yaml

# 2. Déployer les ressources du cluster puis l'application
kubectl apply -f k8s/cluster/
kubectl apply -f k8s/app/

# 3. Vérifier
kubectl get pods,svc,hpa -n <namespace>
```

Ensuite, chaque `git push` sur `main` déclenche le pipeline et redéploie automatiquement.

Les guides détaillés sont dans le dépôt : `Guide_Projet2_EKS_CICD.pdf` et une variante **GitOps avec Argo CD** (`Guide_Variante_GitOps_ArgoCD.pdf`).

## Auteur

**Dally Ntolo** - DevOps & Cloud Engineer | Systèmes & Réseaux
[LinkedIn](https://www.linkedin.com/in/dally-ntolo) · [GitHub](https://github.com/dnTmax)
