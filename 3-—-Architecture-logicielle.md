<html><body>
<!--StartFragment--><h1><span>Architecture logicielle</span></h1><h2><span>1. Architecture retenue</span></h2><p><span>BFB Rental adopte une </span><strong><span>architecture en couches (Layered Architecture)</span></strong><span>.</span></p><p><span>Cette architecture sépare l'application en trois couches principales :</span></p><ol start="1"><li><p><span>Interfaces</span></p></li><li><p><span>Business</span></p></li><li><p><span>Infrastructures</span></p></li></ol><p><span>Chaque couche possède une responsabilité précise et contribue à séparer les traitements métier des aspects techniques.</span></p><h2><span>2. Présentation des couches</span></h2>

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
    end

    subgraph INF["Infrastructures"]
        BDD["Services BDD"]
        REPO["Repositories JPA"]
        ENTITIES["Entités et Mappers JPA"]
        EVENTS["Event Publisher"]
    end

    REST --> SERVICES
    DTO --> REST
    LISTENER --> SERVICES
    SCHEDULER --> SERVICES
    SERVICES --> VALIDATORS
    SERVICES --> BDD
    BDD --> REPO
    REPO --> ENTITIES
    SERVICES --> EVENTS
    EVENTS -. Événement .-> LISTENER
```

<h3><span>Interfaces</span></h3><p><span>Cette couche gère la communication avec l'extérieur et les interactions avec l'application.</span></p><p><span>Elle contient notamment :</span></p><ul><li><p><span>Les contrôleurs REST.</span></p></li><li><p><span>Les DTO (Data Transfer Objects).</span></p></li><li><p><span>Les mappers entre DTO et modèles métier.</span></p></li><li><p><span>Les listeners d'événements.</span></p></li><li><p><span>Les traitements planifiés (schedulers).</span></p></li><li><p><span>La gestion centralisée des exceptions HTTP.</span></p></li></ul><h3><span>Business</span></h3><p><span>Cette couche contient les règles et traitements métier de l'application.</span></p><p><span>Elle regroupe notamment :</span></p><ul><li><p><span>Les modèles métier (</span><code><span>Client</span></code><span>, </span><code><span>Vehicle</span></code><span>, </span><code><span>Contract</span></code><span>).</span></p></li><li><p><span>Les services métier (</span><code><span>ClientsService</span></code><span>, </span><code><span>VehiclesService</span></code><span>, </span><code><span>ContractsService</span></code><span>).</span></p></li><li><p><span>Les validateurs.</span></p></li><li><p><span>Les exceptions métier.</span></p></li><li><p><span>Les règles de gestion des contrats, des véhicules et des clients.</span></p></li></ul><p><span>Cette couche centralise les principales opérations et validations métier.</span></p><h3><span>Infrastructures</span></h3><p><span>Cette couche gère les aspects techniques et les interactions avec les mécanismes externes.</span></p><p><span>Elle regroupe notamment :</span></p><ul><li><p><span>Les entités JPA.</span></p></li><li><p><span>Les repositories Spring Data JPA.</span></p></li><li><p><span>Les services d'accès aux données.</span></p></li><li><p><span>Les mappers entre modèles métier et entités de persistance.</span></p></li><li><p><span>Les composants de publication des événements.</span></p></li></ul><p><span>Elle assure notamment la communication avec la base de données.</span></p><h2><span>3. Pourquoi cette architecture ?</span></h2><p><span>L'architecture en couches a été retenue pour plusieurs raisons :</span></p><ul><li><p><span>Elle est simple à comprendre.</span></p></li><li><p><span>Elle sépare les responsabilités.</span></p></li><li><p><span>Elle facilite la maintenance.</span></p></li><li><p><span>Elle permet d'organiser les traitements métier.</span></p></li><li><p><span>Elle est adaptée à une application Spring Boot de cette taille.</span></p></li></ul><p><span>Cette organisation permet de faire évoluer les différentes parties du projet tout en conservant une structure lisible.</span></p><h2><span>4. Pourquoi ne pas utiliser une architecture hexagonale ?</span></h2><p><span>L'architecture hexagonale permet d'isoler davantage le domaine métier des technologies externes grâce aux ports et aux adaptateurs.</span></p><p><span>Elle aurait apporté une meilleure indépendance vis-à-vis de la persistance et des mécanismes techniques.</span></p><p><span>Dans BFB Rental, les services métier utilisent directement certains composants de la couche infrastructure, notamment les services d'accès aux données.</span></p><p><span>L'introduction de ports et d'adaptateurs aurait donc nécessité une refonte partielle de ces dépendances.</span></p><p><span>Cependant, cette architecture introduit une organisation supplémentaire.</span></p><p><span>Pour le périmètre actuel de BFB Rental, l'architecture en couches constitue un compromis raisonnable entre simplicité et modularité.</span></p><h2><span>5. Pourquoi ne pas utiliser des microservices ?</span></h2><p><span>BFB Rental est actuellement organisée comme une application Spring Boot unique.</span></p><p><span>Une architecture microservices impliquerait de répartir les fonctionnalités entre plusieurs services indépendants.</span></p><p><span>Elle aurait introduit des problématiques supplémentaires :</span></p><ul><li><p><span>Communication entre services.</span></p></li><li><p><span>Gestion des erreurs distribuées.</span></p></li><li><p><span>Cohérence des données.</span></p></li><li><p><span>Déploiement et supervision.</span></p></li><li><p><span>Gestion des échanges entre les différents services.</span></p></li></ul><p><span>Ces contraintes ne sont pas justifiées par les besoins actuels du projet.</span></p><p><span>Une architecture monolithique organisée en couches reste donc adaptée au périmètre fonctionnel de l'application.</span></p><h2><span>6. Architecture REST</span></h2><p><span>L'application expose ses fonctionnalités à travers une API REST.</span></p><p><span>REST décrit la manière dont les clients communiquent avec l'application, tandis que l'architecture en couches décrit son organisation interne.</span></p><p><span>Les ressources principales sont :</span></p><ul><li><p><code><span>/v1/clients</span></code></p></li><li><p><code><span>/v1/vehicles</span></code></p></li><li><p><code><span>/v1/contracts</span></code></p></li></ul><p><span>Les méthodes HTTP utilisées suivent leur signification habituelle :</span></p>

| Méthode | Rôle dans le projet |
|---|---|
| GET | Consultation des clients, véhicules et contrats |
| POST | Création d'un client, d'un véhicule ou d'un contrat |
| PUT | Modification complète d'un client ou d'un véhicule |
| PATCH | Modification du statut d'un véhicule ou d'un contrat |
| DELETE | Suppression d'un client, d'un véhicule ou d'un contrat |

<p><span>Les échanges avec l'API utilisent des DTO pour séparer les données exposées par les endpoints des modèles métier internes.</span></p><h2><span>7. Avantages et limites</span></h2><p><strong><span>Avantages :</span></strong></p><ul><li><p><span>Architecture lisible.</span></p></li><li><p><span>Responsabilités séparées.</span></p></li><li><p><span>Maintenance facilitée.</span></p></li><li><p><span>Organisation claire des fonctionnalités.</span></p></li><li><p><span>Structure adaptée au périmètre du projet.</span></p></li></ul><p><strong><span>Limites :</span></strong></p><ul><li><p><span>Dépendances directes entre certaines couches.</span></p></li><li><p><span>Couplage des services métier avec les composants de persistance.</span></p></li><li><p><span>Isolation du domaine métier moins forte qu'en architecture hexagonale.</span></p></li><li><p><span>Évolution vers une architecture distribuée nécessitant des adaptations.</span></p></li></ul><h2><span>8. Conclusion</span></h2><p><span>L'architecture en couches retenue répond aux besoins actuels de BFB Rental.</span></p><p><span>La séparation entre les interfaces, la logique métier et les infrastructures permet de conserver une organisation claire et maintenable.</span></p><p><span>Cette architecture constitue une base évolutive, qui pourrait être renforcée à l'avenir par l'introduction de ports et d'adaptateurs ou par une séparation plus poussée des responsabilités.</span></p><!--EndFragment-->
</body>
</html>