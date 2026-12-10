# 🛍️ Boutique GitOps – Déploiement d'une application sur Kubernetes avec Argo CD

## Présentation du projet

Ce projet consiste à déployer et gérer une application de boutique en ligne sur un cluster Kubernetes en utilisant l'approche **GitOps** avec **Argo CD**.

L'objectif est de centraliser la configuration de l'infrastructure et des applications dans un dépôt Git. Argo CD surveille ce dépôt et synchronise automatiquement l'état du cluster Kubernetes avec les configurations déclarées.

Le projet est réalisé en équipe de trois personnes, avec une répartition en trois rôles : plateforme, application Web, API et données.

## 🎯 Objectifs

- Mettre en place un environnement Kubernetes local avec k3d.
- Déployer Argo CD pour assurer la gestion GitOps.
- Organiser les déploiements avec le modèle App of Apps.
- Séparer la configuration de l'infrastructure et celle des applications.
- Appliquer des règles de sécurité et de gestion des ressources.
- Automatiser la synchronisation entre Git et Kubernetes.

## 🏗️ Architecture du projet

Le projet repose sur l'architecture suivante :

```text
                    Dépôt GitHub
                  boutique-gitops
                         |
                         v
                    Argo CD
                   Application
                      root
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      plateforme        web            api
          |              |              |
          |              |              |
          |              +              |
          |                         donnees
          |
          v
    Namespace boutique
          |
    Cluster Kubernetes
          |
         k3d
```

L'Application `root` joue le rôle de point d'entrée. Elle détecte les autres Applications déclarées dans le dossier `argocd/` et permet à Argo CD de gérer leur déploiement.

## 👥 Organisation du travail

Le projet est réparti entre trois rôles complémentaires.

### Rôle 1 – Plateforme et GitOps

Responsabilités :
- Mise en place de la structure GitOps.
- Configuration des Applications Argo CD.
- Gestion des ressources Kubernetes.
- Définition des politiques réseau.
- Gestion des quotas et des limites de ressources.

Ressources configurées :
- `ResourceQuota` : limite la consommation globale de ressources.
- `LimitRange` : définit des valeurs par défaut pour les conteneurs.
- `NetworkPolicy` : contrôle les communications réseau entre les Pods.

### Rôle 2 – Application Web

Responsabilités :
- Préparation du déploiement de l'interface Web.
- Configuration du serveur Web.
- Exposition de l'application dans Kubernetes.
- Gestion de la configuration et de l'accès au service.

Composants prévus :
- Deployment
- ConfigMap
- Service
- Ingress
- Autoscaling

### Rôle 3 – API et données

Responsabilités :
- Préparation du déploiement de l'API.
- Configuration du service de données.
- Gestion de la persistance.
- Mise en place des traitements automatisés.

Composants prévus :
- API
- Redis
- Stockage persistant
- CronJob pour les traitements périodiques

## 📁 Structure du dépôt

```text
boutique-gitops/
│
├── bootstrap/
│   └── root.yaml
│
├── argocd/
│   ├── plateforme.yaml
│   ├── web.yaml
│   ├── api.yaml
│   └── donnees.yaml
│
├── plateforme/
│   ├── quota.yaml
│   ├── limitrange.yaml
│   └── netpol-defaut.yaml
│
├── web/
│
├── api/
│
├── donnees/
│
└── README.md
```

Chaque dossier possède une responsabilité précise :
- `bootstrap/` : point de démarrage du déploiement GitOps.
- `argocd/` : déclarations des Applications Argo CD.
- `plateforme/` : configuration des ressources communes Kubernetes.
- `web/` : manifestes de l'application Web.
- `api/` : manifestes de l'API.
- `donnees/` : configuration des services de données.

## ⚙️ Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Kubernetes | Orchestration des conteneurs |
| k3d | Cluster Kubernetes local |
| Argo CD | Déploiement et synchronisation GitOps |
| Git / GitHub | Gestion de versions et stockage des manifestes |
| YAML | Déclaration des ressources Kubernetes |
| Redis | Service de données prévu dans le projet |

## 🚀 Déploiement

### Prérequis

Avant de commencer, les outils suivants doivent être installés :

- Docker
- k3d
- kubectl
- Git

Argo CD doit être installé dans le cluster.

### 1. Cloner le dépôt

```bash
git clone https://github.com/Agkader/boutique-gitops.git
cd boutique-gitops
```

### 2. Vérifier le contexte Kubernetes

```bash
kubectl config current-context
```

Le contexte utilisé dans ce projet est :

```text
k3d-gitops
```

### 3. Déployer l'Application racine

```bash
kubectl apply -f bootstrap/root.yaml
```

Cette commande crée l'Application `root`. Argo CD prend ensuite en charge la découverte et la synchronisation des autres Applications déclarées dans Git.

### 4. Vérifier les Applications Argo CD

```bash
kubectl get applications -n argocd
```

### 5. Vérifier les ressources de la plateforme

```bash
kubectl get quota,limitrange,networkpolicy -n boutique
```

## 🔍 Vérifications

Quelques commandes utiles pour contrôler le fonctionnement du projet :

**État des Pods :**

```bash
kubectl get pods -n boutique
```

**Services :**

```bash
kubectl get services -n boutique
```

**Déploiements :**

```bash
kubectl get deployments -n boutique
```

**Politiques réseau :**

```bash
kubectl get networkpolicy -n boutique
```

**État des Applications Argo CD :**

```bash
kubectl get applications -n argocd
```

Une Application `Synced` signifie que son état dans Kubernetes correspond à la configuration déclarée dans Git. `Healthy` indique que ses ressources sont considérées comme opérationnelles par Argo CD.

## 🔄 Fonctionnement GitOps

Le fonctionnement général repose sur un cycle simple :

1. Un membre de l'équipe modifie un manifeste YAML.
2. Il enregistre les modifications avec Git.
3. Il pousse les changements sur GitHub.
4. Argo CD détecte les modifications du dépôt.
5. Argo CD synchronise automatiquement les ressources Kubernetes.
6. L'état du cluster est rapproché de l'état souhaité déclaré dans Git.

Ce fonctionnement permet de conserver une configuration versionnée, traçable et centralisée.

## 📌 État d'avancement

| Élément | État |
|---|---|
| Cluster k3d | Validé |
| Installation Argo CD | Validée |
| Application racine `root` | Synced / Healthy |
| Application `plateforme` | Synced / Healthy |
| ResourceQuota | Déployée |
| LimitRange | Déployé |
| NetworkPolicies | Déployées |
| Application Web | À valider |
| API | À valider |
| Services de données | À valider |

## 🎓 Conclusion

Ce projet nous permet de mettre en pratique les principes du DevOps et du GitOps à travers le déploiement d'une application sur Kubernetes.

L'utilisation d'Argo CD et de GitHub permet de centraliser les configurations, d'automatiser les déploiements et de faciliter le travail collaboratif.

La séparation du projet en trois rôles permet également de mieux organiser les responsabilités et de travailler sur différentes parties d'une même infrastructure.

---

**Projet réalisé en équipe de trois personnes – Lab GitOps avec Argo CD : la boutique en équipe.**
