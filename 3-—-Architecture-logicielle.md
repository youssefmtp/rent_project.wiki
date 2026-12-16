<html><body>
<!--StartFragment--><h1><span>Architecture logicielle</span></h1><h2><span>1. Architecture retenue</span></h2>

<p>
  BFB Rental adopte une <strong>architecture en couches (Layered Architecture)</strong>,
  organisée autour de trois couches complémentaires :
</p>

<ul>
  <li><strong>Interfaces :</strong> gère les échanges avec les utilisateurs et les systèmes externes.</li>
  <li><strong>Business :</strong> centralise la logique métier et les règles de gestion de l'application.</li>
  <li><strong>Infrastructures :</strong> regroupe les composants techniques, notamment ceux liés à la persistance des données et aux événements.</li>
</ul>

<p>
  Cette organisation permet de séparer les responsabilités et de faciliter la compréhension et la maintenance du code.
</p>

<h2><span>2. Schéma de l'architecture</span></h2>

Le schéma suivant présente l'organisation des trois couches, leurs principaux composants et leurs interactions au sein de l'application BFB Rental.

```mermaid
flowchart TB
    subgraph I["Interfaces"]
        REST["Contrôleurs REST"]
        DTO["DTO et Mappers REST"]
        LISTENER["Event Listener"]
        SCHEDULER["Scheduler"]
    end

    subgraph B["Business"]
        SERVICES["Services métier"]
        VALIDATORS["Validateurs"]
        MODELS["Modèles métier"]
        FACTORIES["Factories de véhicules"]
    end

    subgraph INF["Infrastructures"]
        BDD["Services BDD"]
        REPO["Repositories JPA"]
        ENTITIES["Entités et Mappers JPA"]
        EVENTS["Event Publisher"]
    end

    REST --> SERVICES
    DTO --> REST
    DTO --> FACTORIES
    LISTENER --> SERVICES
    SCHEDULER --> SERVICES
    SERVICES --> VALIDATORS
    SERVICES --> BDD
    BDD --> REPO
    REPO --> ENTITIES
    SERVICES --> EVENTS
    EVENTS -. Événement .-> LISTENER
```
<h2><span>3. Pourquoi cette architecture ?</span></h2><p><span>L'architecture en couches a été retenue pour plusieurs raisons :</span></p><ul><li><p><span>Elle est simple à comprendre.</span></p></li><li><p><span>Elle sépare les responsabilités.</span></p></li><li><p><span>Elle facilite la maintenance.</span></p></li><li><p><span>Elle permet d'organiser les traitements métier.</span></p></li><li><p><span>Elle est adaptée à une application Spring Boot de cette taille.</span></p></li></ul><p><span>Cette organisation permet de faire évoluer les différentes parties du projet tout en conservant une structure lisible.</span></p><h2><span>4. Pourquoi ne pas utiliser une architecture hexagonale ?</span></h2><p><span>L'architecture hexagonale permet d'isoler davantage le domaine métier des technologies externes grâce aux ports et aux adaptateurs.</span></p><p><span>Elle aurait apporté une meilleure indépendance vis-à-vis de la persistance et des mécanismes techniques.</span></p><p><span>Dans BFB Rental, les services métier utilisent directement certains composants de la couche infrastructure, notamment les services d'accès aux données.</span></p><p><span>L'introduction de ports et d'adaptateurs aurait donc nécessité une refonte partielle de ces dépendances.</span></p><p><span>Cependant, cette architecture introduit une organisation supplémentaire.</span></p><p><span>Pour le périmètre actuel de BFB Rental, l'architecture en couches constitue un compromis raisonnable entre simplicité et modularité.</span></p><h2><span>5. Architecture REST</span></h2><p><span>L'application expose ses fonctionnalités à travers une API REST.</span></p><p><span>REST décrit la manière dont les clients communiquent avec l'application, tandis que l'architecture en couches décrit son organisation interne.</span></p><p><span>Les ressources principales sont :</span></p><ul><li><p><code><span>/v1/clients</span></code></p></li><li><p><code><span>/v1/vehicles</span></code></p></li><li><p><code><span>/v1/contracts</span></code></p></li></ul><p><span>Les méthodes HTTP utilisées suivent leur signification habituelle :</span></p>

| Méthode | Rôle dans le projet |
|---|---|
| GET | Consultation des clients, véhicules et contrats |
| POST | Création d'un client, d'un véhicule ou d'un contrat |
| PUT | Modification complète d'un client ou d'un véhicule |
| PATCH | Modification du statut d'un véhicule ou d'un contrat |
| DELETE | Suppression d'un client, d'un véhicule ou d'un contrat |

<p><span>Les échanges avec l'API utilisent des DTO pour séparer les données exposées par les endpoints des modèles métier internes.</span></p><p><span>Un véhicule est une voiture (</span><code><span>CAR</span></code><span>) ou une moto (</span><code><span>MOTORCYCLE</span></code><span>), selon le champ </span><code><span>type</span></code><span> de la requête. Le mapper REST confie sa création à la factory du type demandé, ce qui évite de dupliquer cette logique dans les contrôleurs et les services.</span></p><h2><span>6. Avantages et limites</span></h2><p><strong><span>Avantages :</span></strong></p><ul><li><p><span>Architecture lisible.</span></p></li><li><p><span>Responsabilités séparées.</span></p></li><li><p><span>Maintenance facilitée.</span></p></li><li><p><span>Organisation claire des fonctionnalités.</span></p></li><li><p><span>Structure adaptée au périmètre du projet.</span></p></li></ul><p><strong><span>Limites :</span></strong></p><ul><li><p><span>Dépendances directes entre certaines couches.</span></p></li><li><p><span>Couplage des services métier avec les composants de persistance.</span></p></li><li><p><span>Isolation du domaine métier moins forte qu'en architecture hexagonale.</span></p></li><li><p><span>Évolution vers une architecture distribuée nécessitant des adaptations.</span></p></li></ul><h2><span>7. Conclusion</span></h2><p><span>L'architecture en couches retenue répond aux besoins actuels de BFB Rental.</span></p><p><span>La séparation entre les interfaces, la logique métier et les infrastructures permet de conserver une organisation claire et maintenable.</span></p><p><span>Cette architecture constitue une base évolutive, qui pourrait être renforcée à l'avenir par l'introduction de ports et d'adaptateurs ou par une séparation plus poussée des responsabilités.</span></p><!--EndFragment-->
</body>
</html>