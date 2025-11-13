# Pods

Un **Pod** est l'unité de déploiement la plus petite et la plus fondamentale dans Kubernetes. Il représente un ou plusieurs conteneurs (par exemple, Docker) qui partagent le même espace réseau, le même stockage et le même cycle de vie.

En pratique, un Pod encapsule :

1. Les **conteneurs** de votre application (et potentiellement des conteneurs auxiliaires).
2. Le **stockage** partagé (Volumes).
3. Une adresse **IP unique** au sein du cluster.

Voici un script .yaml pour créer un pod simple avec nginx:

```yaml
# 1. pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    env: dev
    app: nginx
spec:
  containers:
  - name: nginx-container
    image: nginx:latest
    ports:
    - containerPort: 80
```

## Défi 1. gestion des pods

1. Créer un pod à partir du fichier pod.yaml (kubectl apply), que vous nommez 

1. Lister les pods dans votre namespace (kubectl get nodes)

1. Q1: Qu’arrive-t-il quand on essaie de voir les pods pour tous les namespaces?

1. Modifier le script pour forcer la version 1.27.0 de ngninx et changez env pour staging.

1. Afficher les pods dans l’environnement staging.

1. Rajouter des variables d’environnement: LOG_LEVEL=”info”, NODE_NAME="backend-01”

## Défi 2. Déploiement

Il est rare de déployer des Pods manuellement en production ; ils sont généralement gérés par des contrôleurs comme les **Deployments** pour assurer leur résilience et leur mise à l'échelle.

Voici un yaml pour effectuer un déploiement:

```yaml
# 1. deployment.yaml
apiVersion: apps/v1 
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: my-web-app
spec:
  # Nombre de réplicas souhaité
  replicas: 3
  
  # Sélecteur pour identifier les Pods (DOIT correspondre aux labels du template)
  selector:
    matchLabels:
      app: my-web-app
      tier: frontend
      
  # 2. Template (Le Pod lui-même)
  template:
    metadata:
      labels:
        app: my-web-app
        tier: frontend # Ces labels sont gérés par le sélecteur ci-dessus
    spec:
      containers:
      - name: nginx-container
        image: nginx:1.24.0 # Première version
        ports:
        - containerPort: 80
```

1. Changer le nombre de spec.replicas à deux et observer le changement dans les pods.

1. Ajouter une section ressources: 64Mi et 0.1 coeurs au démarrage, maximum de 128Mi et 0.2 coeurs.

1. Observer le déploiement en tant que tel (get deploy)

1. Inspecter les logs pour l’instance de déploiement trouvée.

1. Démarrer un shell pour exécuter la commande curl [localhost:80](http://localhost:80) pour voir la page de nginx.

1. Utiliser la commande scale pour changer le nombre de replicas à 6. Que se passe-t-il?

2. Créer un service nommé nginx-web-service avec un script service.yaml.

```yaml
# 1. service.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-web-service
  labels:
    app: my-web-service
spec:
  # 1. Définition du type d'exposition : NodePort
  type: NodePort

  # 2. Sélecteur : Comment le Service trouve les Pods à cibler
  selector:
    app: my-web-app
    tier: frontend # Doit correspondre EXACTEMENT aux labels de vos Pods du Deployment!
    
  # 3. Définition des Ports
  ports:
    # Le Service écoutera sur ce port interne (ClusterIP)
    - port: 80 
      # Le port sur lequel le conteneur écoute réellement
      targetPort: 80 
      # Le port sur lequel le nœud expose l'application (entre 30000 et 32767, si non spécifié, Kubernetes en choisit un)
      nodePort: 30080
```

Vous devez changer le service pour que le selector ait le label de votre pod.

1. Lister les services, vérifier le service et accéder à l’application.

## Défi 3. Création de namespaces

Bon, vous devez avoir compris que vous êtes limités dans votre environnement. 

Commencez par installer sur une VM dédiée ou sur votre ordinateur Kubernetes.

Vous voulez pouvoir utiliser minikube et kubectl.

Pour créer le même genre d’environnement que dans le cours, plusieurs étapes sont nécessaires.

Ce script automatise la création d'un workspace, d'un role, d'un serviceaccount et d'un rolebinding:
```yaml
# restricted-setup.yaml

---
# 1. Le Namespace pour l'isolation
apiVersion: v1
kind: Namespace
metadata:
  name: restricted-project
  labels:
    env: dev

---
# 2. Le ServiceAccount (l'identité)
apiVersion: v1
kind: ServiceAccount
metadata:
  name: restricted-sa
  namespace: restricted-project

---
# 3. Le Rôle Restreint (Permissions : lecture seule des Pods dans ce Namespace)
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader-role
  namespace: restricted-project
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"] # Permet de lire les Pods et leurs logs
  verbs: ["get", "list", "watch"] # Lecture seule

---
# 4. Le RoleBinding (Le Lien : Attache le SA au Rôle dans le Namespace)
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: restricted-sa-binding
  namespace: restricted-project
subjects:
- kind: ServiceAccount
  name: restricted-sa
  namespace: restricted-project
roleRef:
  kind: Role
  name: pod-reader-role
  apiGroup: rbac.authorization.k8s.io
```

Appliquer le yaml.

Une fois ceci fait, il faut créer un script de configuration à passer à kubectl pour restreindre les commandes possibles:
```yaml
# restricted-config.yaml
apiVersion: v1
kind: Config
preferences: {}

clusters:
- cluster:
    certificate-authority-data: VOTRE_CLUSTER_CA_ICI # $CLUSTER_CA
    server: https://VOTRE_IP_MINIKUBE:8443        # $SERVER
  name: minikube-restricted

users:
- name: restricted-sa
  user:
    token: VOTRE_TOKEN_ICI                        # $TOKEN

contexts:
- context:
    cluster: minikube-restricted
    namespace: restricted-project
    user: restricted-sa
  name: sa-restricted-context

current-context: sa-restricted-context
```

Ici vient la partie difficile: il faut trouver l'IP de minikube, le cluster CA et générer un token pour notre service account.

On définit ensuite la variable d'environnement KUBECONFIG à partir du yaml modifié avec les bons paramètres.

Une fois la variable d'environnement modifiée, on devrait pouvoir rouler la commande 
```bash 
kubectl get pods
```
Et récupérer seulement les pods associés au bon namespace.

Il faudra exposer le port 8443 dans le firewall s'il n'est pas accessible, ou vérifier le token et le CA du SA.

Question: quel est le genre de token que nous passons à k8s?