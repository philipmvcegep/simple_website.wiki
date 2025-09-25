# Guide Docker – Commandes essentielles 🐳

## Qu’est-ce qu’une image et un container ?
Une **image** est un modèle figé qui contient un OS minimal, les dépendances et l’application. Exemple : `ubuntu:22.04`.  
Un **container** est une instance active créée à partir d’une image.  


Analogie : une image est un plan de maison, un container est la maison construite.

## Commandes de base
- Vérification :
  - `docker --version` → affiche la version
  - `docker info` → infos sur l’installation
- Images :
  - `docker pull ubuntu:22.04` → télécharger une image
  - `docker images` → lister les images locales
  - `docker rmi <image_id>` → supprimer une image
- Containers :
  - `docker run -it ubuntu:22.04 bash` → lancer un container interactif
  - `docker ps` → lister containers actifs
  - `docker ps -a` → lister tous les containers (y compris stoppés)
  - `docker stop <id>` → stopper un container
  - `docker rm <id>` → supprimer un container
- Container bidon :
  - `docker run --name test-bidon -d alpine sleep 1000`
  - `docker ps`
  - `docker stop test-bidon`
  - `docker rm test-bidon`

## Exemple Dockerfile (Maven + JDK)
```dockerfile
FROM openjdk:17-jdk-slim
WORKDIR /app
COPY . .
RUN ./mvnw clean package -DskipTests
CMD ["java", "-jar", "target/monapp.jar"]
```


## Exemple makefile
```makefile
IMAGE_NAME=monapp
CONTAINER_NAME=monapp-container

build:
	docker build -t $(IMAGE_NAME) .

run:
	docker run -d --name $(CONTAINER_NAME) -p 8080:8080 $(IMAGE_NAME)

exec:
	docker exec -it $(CONTAINER_NAME) bash

stop:
	docker stop $(CONTAINER_NAME) || true
	docker rm $(CONTAINER_NAME) || true

test:
	docker run --rm $(IMAGE_NAME) mvn clean test

```

Tutoriel complet: https://docs.docker.com/get-started/docker-overview/