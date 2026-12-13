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
## 👥 Membres de l'équipe

| Membre | Compte GitHub | Rôle |
| :--- | :--- | :--- |
| Abdoul Ganiyou | [@Agkader] | Rôle 1 – Plateforme et GitOps |
| Mounir | [@Mounir1919] | Rôle 2 – Application Web |
| DJOMATIN-AHO Christian | [@DJOMATIN-AHO-Christian] | Rôle 3 – API et données |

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

## 🧩 Problèmes rencontrés et solutions

Tout au long du projet, plusieurs incidents ont été rencontrés et résolus. Cette section documente les plus significatifs, avec la cause et la solution appliquée.

### 1. Le démon Docker inaccessible depuis WSL

**Symptôme** : `k3d cluster create` échouait avec `Cannot connect to the Docker daemon at unix:///var/run/docker.sock`. `k3d` ne pouvait pas créer le cluster, car il s'appuie sur Docker.

**Cause** : l'intégration WSL de Docker Desktop n'était pas active pour la distribution Ubuntu, ou un Docker natif installé dans WSL entrait en conflit avec Docker Desktop.

**Solution** : activation de l'intégration WSL dans Docker Desktop (Settings → Resources → WSL Integration → Ubuntu), puis `wsl --shutdown` dans PowerShell et réouverture du terminal Ubuntu. Vérification avec `docker run --rm hello-world`. Suppression d'un éventuel Docker natif conflictuel (`sudo apt remove docker-ce docker-ce-cli containerd.io`).

### 2. Rate limit Docker Hub (HTTP 429)

**Symptôme** : les Pods restaient en `ErrImagePull` / `ImagePullBackOff`, avec dans les événements `429 Too Many Requests` sur `registry-1.docker.io`.

**Cause** : Docker Hub limite le nombre de pulls anonymes par adresse IP. Les tentatives répétées ont épuisé le quota.

**Solution** : téléchargement des images sur l'hôte (`docker pull ...`), puis import dans le cluster avec `k3d image import <image> -c gitops`. Cette méthode contourne le registre distant et évite le rate limit. Ajout de `imagePullPolicy: IfNotPresent` lorsque pertinent.

### 3. Namespace `boutique` absent au premier sync

**Symptôme** : l'Application `plateforme` restait en `OutOfSync` / `Missing`, avec le message `NetworkPolicy "" not found`. Aucune ressource n'apparaissait dans `boutique`.

**Cause** : Argo CD tentait de créer la NetworkPolicy avant que le namespace `boutique` n'existe. Le sync option `CreateNamespace=true` était bien configuré, mais l'ordre d'application des ressources a provoqué une condition de course. Après 5 tentatives échouées, Argo CD ne réessayait plus automatiquement pour le même commit.

**Solution** : création manuelle du namespace (`kubectl create namespace boutique`), puis réinitialisation de l'opération bloquée (`kubectl patch application plateforme -n argocd --type merge -p '{"status":{"operationState":null}}'`) et déclenchement d'un nouveau sync. L'Application est repassée en `Synced` / `Healthy`.

### 4. NetworkPolicy manquante pour le CronJob compteur

**Symptôme** : le CronJob `compteur` (label `role: client-redis`) ne parvenait pas à joindre Redis (`app: redis`) sur le port 6379. Les Jobs échouaient, et la valeur `passages` restait vide dans Redis.

**Cause** : la NetworkPolicy `refuser-tout-en-entree` bloque tout trafic entrant par défaut. Aucune règle n'autorisait explicitement le compteur à joindre Redis.

**Solution** : ajout d'une NetworkPolicy dédiée dans `plateforme/netpol-compteur.yaml`, autorisant les Pods `role: client-redis` à joindre les Pods `app: redis` sur le port TCP 6379. La règle a été ajoutée via une branche et une Pull Request, puis fusionnée dans `main`. Argo CD l'a appliquée automatiquement.

### 5. Image `nginx-unprivileged` indisponible

**Symptôme** : les Pods `web` restaient en `ImagePullBackOff` sur `nginxinc/nginx-unprivileged:1.28-alpine`, avec des erreurs TLS/timeout lors du `docker pull`.

**Cause** : instabilité réseau vers Docker Hub et erreur d'interopérabilité WSL (`UtilAcceptVsock: accept4 failed 110`), empêchant le téléchargement de l'image.

**Solution** : redémarrage complet de WSL (`wsl --shutdown` dans PowerShell), puis nouvelle tentative de `docker pull` et `k3d image import`. En cas d'échec persistant, utilisation d'une version alternative de l'image, en adaptant le manifeste du Deployment `web`.

### 6. Conflit de ports entre clusters k3d

**Symptôme** : la création du cluster `gitops` échouait ou le port 8080 était déjà occupé.

**Cause** : le cluster `formation` (utilisé lors des TP précédents) occupait déjà le mapping `8080:80@loadbalancer`.

**Solution** : arrêt du cluster précédent avec `k3d cluster stop formation` avant de créer `gitops`, ou suppression si le cluster n'était plus nécessaire (`k3d cluster delete formation`).

### 7. Pull Request non créée après le push

**Symptôme** : la branche `netpol-compteur` était bien poussée sur GitHub, mais aucune Pull Request n'apparaissait dans la liste.

**Cause** : `git push` pousse la branche mais ne crée pas automatiquement de Pull Request. Il faut explicitement l'ouvrir sur GitHub.

**Solution** : création de la PR via le bouton « Compare & pull request » sur GitHub, ou via `gh pr create --base main --head netpol-compteur`. La PR a ensuite été relue et fusionnée par un autre membre de l'équipe.

### Leçons retenues

- **Vérifier l'environnement avant de commencer** : Docker, WSL, k3d et kubectl doivent être fonctionnels avant toute création de cluster.
- **Pré-télécharger et importer les images** : cela évite les blocages liés au rate limit de Docker Hub en pleine démonstration.
- **Comprendre l'ordre de synchronisation d'Argo CD** : le namespace cible doit exister avant les ressources qui en dépendent, ou il faut anticiper avec `CreateNamespace=true` et un premier sync contrôlé.
- **Les NetworkPolicy sont bloquantes par défaut** : toute communication non explicitement autorisée est refusée, y compris entre Pods du même namespace.
- **Le flux GitOps exige une Pull Request explicite** : un `git push` ne suffit pas, il faut ouvrir la PR et la faire relire.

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
Lien du projet : https://github.com/Agkader/boutique-gitops.git

---

**Projet réalisé en équipe de trois personnes – Lab GitOps avec Argo CD : la boutique en équipe.**
