# Limites et perspectives d'évolution

## 1. Introduction

L'architecture actuelle constitue une base adaptée au périmètre de BFB Rental.

Plusieurs évolutions peuvent néanmoins être envisagées pour renforcer la modularité, la sécurité et la robustesse de l'application.

## 2. Renforcement de l'architecture hexagonale

Une évolution possible serait d'introduire des ports et des adaptateurs afin de rendre le cœur métier encore plus indépendant des technologies externes.

Cela permettrait notamment de faciliter :

- Les tests du domaine métier.
- Le remplacement de la persistance.
- L'intégration de nouveaux systèmes externes.
- L'évolution des mécanismes techniques.

## 3. Documentation de l'API

L'intégration de Swagger / OpenAPI permettrait de documenter automatiquement les endpoints REST.

Les consommateurs de l'API pourraient consulter :

- Les routes disponibles.
- Les paramètres attendus.
- Les formats de requête.
- Les formats de réponse.
- Les codes HTTP possibles.

## 4. Renforcement des tests

Il serait possible d'améliorer la couverture de tests avec :

- Des tests unitaires supplémentaires.
- Des tests d'intégration des endpoints.
- Des tests des transitions d'état.
- Des tests des événements et listeners.
- Des tests des traitements planifiés.

## 5. Évolution de la gestion des événements

La gestion des événements pourrait être développée davantage afin de mieux séparer les traitements métier et les notifications.

Dans un contexte plus important, une solution de messagerie asynchrone pourrait être étudiée.

## 6. Évolution de la persistance

Si le projet devait évoluer vers un environnement de production plus important, une base de données adaptée à cet environnement pourrait remplacer H2.

Une attention particulière devrait être portée :

- Aux migrations de schéma.
- À la gestion des transactions.
- À la concurrence lors des réservations.
- À la cohérence des données.

## 7. Sécurité

Des mécanismes d'authentification et d'autorisation pourraient être ajoutés.

Spring Security pourrait notamment être étudié pour gérer les utilisateurs et leurs rôles.

## 8. Conclusion

Ces perspectives permettraient de faire évoluer BFB Rental progressivement, sans remettre en cause les bases de son organisation actuelle.