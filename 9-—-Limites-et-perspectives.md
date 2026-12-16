# Limites et perspectives d'évolution

## 1. Introduction

L'architecture actuelle constitue une base adaptée au périmètre fonctionnel de BFB Rental.

Le projet dispose déjà d'une séparation entre les couches métier, infrastructure et interfaces. Plusieurs évolutions peuvent néanmoins être envisagées afin de renforcer la modularité, la sécurité, la robustesse et la maintenabilité de l'application.

## 2. Renforcement de l'architecture hexagonale

L'application possède déjà une organisation en plusieurs couches :

- `business` : contient les services métier, les modèles et les validateurs.
- `infrastructures` : regroupe notamment la persistance et la publication des événements.
- `interfaces` : contient les contrôleurs REST, les listeners et les traitements planifiés.

Cependant, les services métier dépendent encore directement de certaines classes de l'infrastructure, notamment les services de persistance.

Une évolution possible serait d'introduire des ports et des adaptateurs afin de rendre le cœur métier encore plus indépendant des technologies externes.

Cela permettrait notamment de faciliter :

- Les tests du domaine métier.
- Le remplacement de la persistance.
- L'intégration de nouveaux systèmes externes.
- L'évolution des mécanismes techniques.

## 3. Documentation de l'API

L'intégration de Swagger / OpenAPI pourrait permettre de documenter automatiquement les endpoints REST.

Les consommateurs de l'API pourraient consulter :

- Les routes disponibles.
- Les paramètres attendus.
- Les formats de requête.
- Les formats de réponse.
- Les codes HTTP possibles.

Cette documentation faciliterait la compréhension et l'utilisation de l'API par des applications externes.

## 4. Renforcement des tests

Le projet dispose déjà de tests unitaires et de tests d'intégration couvrant plusieurs fonctionnalités métier et parcours REST.

La couverture pourrait néanmoins être améliorée avec :

- Des tests unitaires supplémentaires sur les règles métier.
- Des tests d'intégration complémentaires des endpoints.
- Des tests spécifiques du listener de gestion des pannes.
- Des tests du traitement planifié des contrats en retard.
- Des tests supplémentaires des cas limites et des erreurs.

L'utilisation de JaCoCo permet également de mesurer la couverture du code et d'identifier les parties qui nécessitent davantage de tests.

## 5. Sécurité

Des mécanismes d'authentification et d'autorisation pourraient être ajoutés afin de sécuriser l'accès à l'API.

Spring Security pourrait notamment être étudié pour gérer :

- L'authentification des utilisateurs.
- Les rôles et les autorisations.
- La protection des endpoints REST.
- Le contrôle des opérations selon les droits des utilisateurs.

## 6. Conclusion

Ces perspectives permettraient de faire évoluer BFB Rental progressivement, sans remettre en cause les bases de son organisation actuelle.

Elles visent principalement à améliorer la modularité de l'architecture, la couverture des tests, la sécurité et la capacité de l'application à évoluer vers un environnement de production plus important.