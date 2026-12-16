<html><body>
<!--StartFragment--><h1><span>Design Patterns</span></h1><h2><span>1. Introduction</span></h2><p><span>Les design patterns sont des solutions de conception permettant de résoudre des problèmes récurrents en développement logiciel.</span></p><p><span>Seuls sont listés ici les patterns que l'équipe a choisi de mettre en œuvre. Les mécanismes fournis par défaut par Spring (singleton des beans, repositories Spring Data JPA) ne sont pas présentés comme des patterns du projet, pas plus que les DTO et les mappers.</span></p><h2><span>2. Factory Method</span></h2><p><span>Ce pattern délègue la création d'un objet à une fabrique, afin que le code appelant ne connaisse pas la classe concrète instanciée.</span></p><p><span>Dans BFB Rental, </span><code><span>Car</span></code><span> et </span><code><span>Motorcycle</span></code><span> héritent de la classe abstraite </span><code><span>Vehicle</span></code><span> et sont créées par une fabrique dédiée :</span></p><ul><li><p><code><span>VehicleFactory</span></code><span> : interface (</span><code><span>type()</span></code><span> et </span><code><span>create(spec)</span></code><span>).</span></p></li><li><p><code><span>CarFactory</span></code><span> et </span><code><span>MotorcycleFactory</span></code><span> : une implémentation par type, qui contrôle le champ propre au type (nombre de portes, cylindrée).</span></p></li><li><p><code><span>VehicleFactoryRegistry</span></code><span> : Spring injecte toutes les fabriques et le registre choisit celle du </span><code><span>VehicleType</span></code><span> demandé.</span></p></li></ul>

```mermaid
flowchart TD
    A["Requête POST /vehicles (type CAR ou MOTORCYCLE)"]
    B["VehicleDtoMapper"]
    C["VehicleFactoryRegistry"]
    D["CarFactory"]
    E["MotorcycleFactory"]
    F["Car"]
    G["Motorcycle"]

    A --> B
    B --> C
    C --> D
    C --> E
    D --> F
    E --> G
```

<p><strong><span>Avantages :</span></strong></p><ul><li><p><span>Les services travaillent avec </span><code><span>Vehicle</span></code><span> sans connaître le type concret.</span></p></li><li><p><span>Ajouter un type de véhicule revient à ajouter une classe et sa fabrique.</span></p></li><li><p><span>Les règles propres à chaque type sont regroupées dans sa fabrique.</span></p></li></ul><h2><span>3. Observer</span></h2><p><span>Le pattern Observer permet à plusieurs composants de réagir à un événement sans être directement dépendants de son émetteur.</span></p><p><span>Exemple : lorsqu'un véhicule tombe en panne, un événement est publié (</span><code><span>VehicleEventPublisher</span></code><span>) et un listener (</span><code><span>VehicleBreakdownListener</span></code><span>) déclenche le traitement associé.</span></p>

```mermaid
flowchart TD
    A["Déclaration d'une panne"]
    B["Publication d'un événement"]
    C["Listener"]
    D["Traitement métier"]

    A --> B
    B --> C
    C --> D
```

<p><strong><span>Avantages :</span></strong></p><ul><li><p><span>Découplage.</span></p></li><li><p><span>Extensibilité.</span></p></li><li><p><span>Séparation des traitements.</span></p></li></ul><h2><span>4. Builder</span></h2><p><span>Le Builder facilite la construction d'objets comportant de nombreux champs.</span></p><p><span>Il est généré par Lombok (</span><code><span>@SuperBuilder</span></code><span> sur la hiérarchie des véhicules) : le code n'est pas écrit à la main, mais le choix de l'utiliser est volontaire.</span></p><p><span>Exemple :</span></p><pre><code><span>Car car = Car.builder()
    .brand("Renault")
    .model("Clio")
    .registrationNumber("AB-123-CD")
    .doorCount(5)
    .build();</span></code></pre>

<p><span>Lombok ne générant pas </span><code><span>toBuilder()</span></code><span> sur la classe abstraite </span><code><span>Vehicle</span></code><span>, les copies modifiées d'un véhicule passent par les méthodes </span><code><span>withId</span></code><span>, </span><code><span>withRegistrationNumber</span></code><span> et </span><code><span>withStatus</span></code><span>, implémentées dans </span><code><span>Car</span></code><span> et </span><code><span>Motorcycle</span></code><span>.</span></p><h2><span>5. Synthèse</span></h2>

| Pattern | Utilité |
|---|---|
| Factory Method | Créer une voiture ou une moto selon le type demandé |
| Observer | Gérer les événements (panne d'un véhicule) |
| Builder | Faciliter la construction des objets (généré par Lombok) |

<h2><span>6. Ce qui n'est pas retenu comme pattern</span></h2><ul><li><p><span>Singleton, Repository : fournis par défaut par Spring et Spring Data JPA.</span></p></li><li><p><span>DTO et Mapper : simples objets de transfert et de conversion.</span></p></li><li><p><span>Validateurs : tous sont exécutés et leurs erreurs agrégées, ce qui n'est pas une chaîne de responsabilité.</span></p></li><li><p><span>Statuts des contrats : une table de transitions autorisées (</span><code><span>canTransitionTo</span></code><span>), pas le pattern State du GoF.</span></p></li></ul><!--EndFragment-->
</body>
</html>
