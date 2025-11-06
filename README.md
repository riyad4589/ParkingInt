# ParkingInt – Application de gestion de parking (Backend Spring Boot + Frontend Angular)

## Aperçu
Application complète pour gérer des parkings, places, réservations (bookings) et utilisateurs, avec un espace Admin et un espace Client.

- Backend: Java 17, Spring Boot, Spring Security (JWT), MapStruct, JPA/Hibernate, Maven
# ParkingInt — Gestion intelligente de parkings

Version professionnelle du README décrivant la structure du projet, les technologies utilisées, l'installation, l'exécution, les commandes utiles et la contribution.

## Vue d'ensemble
ParkingInt est une application web full‑stack pour gérer des parcs de stationnement, les places, les réservations et les utilisateurs. Le dépôt contient :

- un backend Java Spring Boot (API REST, sécurité JWT, persistence JPA/Hibernate),
- un frontend Angular (interface utilisateur pour Admin et Client),
- des diagrammes UML et un emplacement pour captures d'écran.

Public cible : développeurs, administrateurs et démonstration éducative.

## Table des matières

1. Architecture & arborescence
2. Technologies
3. Prérequis
4. Installation & exécution
5. Configuration importante
6. API — endpoints clés

## 1) Architecture et arborescence

Racine du dépôt :

- `Backend/` — projet Spring Boot (Maven)
  - `mvnw`, `mvnw.cmd`, `pom.xml`
  - `src/main/java/...` — code source Java (contrôleurs, services, repositories, entities, dto, config)
  - `src/main/resources/application.properties` — configuration (base de données, JWT, etc.)

- `frontend/` — application Angular
  - `angular.json`, `package.json`
  - `src/app/` — composants, services, routes

- `diagramme UML/` — images de diagrammes (class, use case, sequence)
- `docs/screens/` — captures d'écran (à ajouter)

Exemples de chemins utiles :

- Backend main : `Backend/src/main/java/com/...`
- Frontend principal : `frontend/src/app/`

## 2) Technologies

- Backend
  - Java 17+
  - Spring Boot (Web, Security)
  - Spring Data JPA + Hibernate
  - MapStruct (DTO ↔ Entity)
  - JWT pour l'authentification
  - Maven pour le build

- Frontend
  - Angular (TypeScript)
  - RxJS
  - Angular Material (ou autre librairie UI selon implémentation)

- Outils & divers
  - Git, Postman
  - Docker (optionnel)

## 3) Prérequis

- Java 17+ (JDK)
- Maven 3.8+
- Node.js 18+ et npm compatible (ou pnpm/yarn selon préférence)
- (Optionnel) Docker

## 4) Installation & exécution

Instructions valides pour Windows PowerShell (exécuter depuis la racine du dépôt).

4.1 Backend — exécution en développement

```powershell
cd Backend
.\mvnw spring-boot:run
```

L'API démarre par défaut sur : http://localhost:8080

4.2 Frontend — exécution en développement

```powershell
cd frontend
npm install
npm start
# ou si Angular CLI est configuré : ng serve --open
```

L'interface Angular est disponible par défaut sur : http://localhost:4200

4.3 Commandes utiles

- Tests backend :
  - PowerShell : `cd Backend; .\mvnw test`
- Build backend (jar) :
  - `cd Backend; .\mvnw package`
- Frontend :
  - `cd frontend; npm run build`

## 5) Configuration importante

Éditez `Backend/src/main/resources/application.properties` pour adapter la connexion à la base de données,
les paramètres JPA/Hibernate, le port du serveur et la configuration de la documentation (Swagger/OpenAPI).


Conseils d'utilisation :

- Modifiez `spring.datasource.url`, `spring.datasource.username` et `spring.datasource.password` pour pointer vers
  votre instance MySQL (ou changez de driver si vous utilisez une autre base).
- `spring.jpa.hibernate.ddl-auto=update` est pratique en développement mais doit être revu en production (préférer `validate` ou gérer les migrations via Flyway/Liquibase).
- Protégez les secrets : ne gardez pas de mots de passe ou secrets (JWT, DB) en clair dans le dépôt. Utilisez des variables d'environnement, des fichiers de configuration externes ou un service de vault.
- Le port du serveur (`server.port`) peut être changé si 8080 est utilisé.

Compte administrateur par défaut

Si le projet crée automatiquement un compte admin au premier démarrage (selon l'implémentation), vérifiez la documentation du code pour les identifiants initiaux et changez-les immédiatement en environnement réel.

Note : ce fichier contient des valeurs sensibles; évitez de committer des secrets dans un repo public.

## 6) API — endpoints clés

Exemples d'endpoints disponibles (à adapter selon le code) :

- Auth
  - `POST /api/auth/register` — inscription
  - `POST /api/auth/authenticate` — connexion (retourne JWT)

- Parkings
  - `GET /parking/all`
  - `POST /parking/add`
  - `PUT /parking/update/{id}`
  - `DELETE /parking/{id}`

- Places
  - `GET /place/all`
  - `POST /place/add`
  - `PUT /place/update/{id}`
  - `DELETE /place/{id}`

- Réservations (Bookings)
  - `GET /booking/all`
  - `POST /booking`
  - `PUT /booking/update/{id}`
  - `DELETE /booking/{id}`

- Utilisateurs (ADMIN)
  - `GET /user/all`
  - `PUT /user/role/{id}` — changer rôle


