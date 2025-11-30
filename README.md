# Getting Started

Ce projet inclut une base de données H2 lancée au démarrage de l'application.

## Build

```bash
./mvnw package
```

## Lancement en mode `dev`

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Test with curl : 

```bash
curl http://localhost:8080/api/albums/last-listened
```

L'application est normalement opérationnelle en local avec le profil spring boot `dev`

### Lancement en ligne de commande

```
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

### Lancement dans un IDE

Il faut ajouter l'option JVM suivante dans la `Run configuration` d'Eclipse ou d'IntelliJ pour activer le profil `dev` :

```
-Dspring.profile.active=dev
```

#

# Run

## Ligne de commande dans un docker

Get the jar at the previous step (in target/*.jar).
Run the jar with the commande :

```bash
java -Dspring-boot.run.profiles=dev -jar <name-of-the-jar-file>
```

## Accès au swagger

Ouvrir un navigateur sur [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)
