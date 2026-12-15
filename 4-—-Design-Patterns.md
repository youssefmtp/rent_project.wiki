<html><body>
<!--StartFragment--><h1><span>Design Patterns</span></h1><h2><span>1. Introduction</span></h2><p><span>Les design patterns sont des solutions de conception permettant de résoudre des problèmes récurrents en développement logiciel.</span></p><p><span>Plusieurs patterns ou mécanismes inspirés de ces patterns sont pertinents dans BFB Rental.</span></p><h2><span>2. Chain of Responsibility</span></h2><p><span>Ce pattern permet de faire passer une demande à travers plusieurs traitements successifs.</span></p><p><span>Dans BFB Rental, il peut être utilisé pour organiser les validations avant la création d'un contrat.</span></p>

```mermaid
flowchart TD
    A["Création du contrat"]
    B["Vérification du client"]
    C["Vérification du véhicule"]
    D["Vérification des dates"]
    E["Vérification de disponibilité"]
    F["Création du contrat"]

    A ~~~ B
    B ~~~ C
    C ~~~ D
    D ~~~ E
    E ~~~ F
```


<p><strong><span>Avantages :</span></strong></p><ul><li><p><span>Validations séparées.</span></p></li><li><p><span>Ajout de nouvelles règles facilité.</span></p></li><li><p><span>Code plus lisible.</span></p></li><li><p><span>Tests indépendants.</span></p></li></ul><p><span>Si les validateurs ne se transmettent pas réellement le traitement, il s'agit d'une organisation inspirée du pattern plutôt que d'une implémentation stricte.</span></p><h2><span>3. Observer</span></h2><p><span>Le pattern Observer permet à plusieurs composants de réagir à un événement sans être directement dépendants de son émetteur.</span></p><p><span>Exemple : lorsqu'un véhicule tombe en panne, un événement peut être publié et un listener peut déclencher un traitement associé.</span></p>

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



<pre><code><span>Déclaration d'une panne
        |
        v
Publication d'un événement
        |
        v
Listener
        |
        v
Traitement métier</span></code></pre><p><strong><span>Avantages :</span></strong></p><ul><li><p><span>Découplage.</span></p></li><li><p><span>Extensibilité.</span></p></li><li><p><span>Séparation des traitements.</span></p></li></ul><h2><span>4. State</span></h2><p><span>Le pattern State permet de faire évoluer le comportement d'un objet en fonction de son état.</span></p><p><span>Dans BFB Rental, les contrats peuvent posséder différents statuts.</span></p><p><span>Exemple :</span></p><pre><code><span>En attente
    |
    v
En cours
    |
    v
Terminé</span></code></pre>


<p><span>Les transitions doivent être contrôlées afin d'éviter les changements d'état incohérents.</span></p><p><span>Une énumération associée à des méthodes de transition constitue une approche inspirée de State, mais pas nécessairement une implémentation complète du pattern GoF.</span></p><h2><span>5. Repository</span></h2><p><span>Le Repository isole l'accès aux données.</span></p><p><span>Spring Data JPA permet de centraliser les opérations de persistance et d'éviter de disperser les requêtes dans les services métier.</span></p><h2><span>6. DTO et Mapper</span></h2><p><span>Les DTO transportent les données entre l'API et l'application.</span></p><p><span>Les mappers assurent les conversions entre les objets de transfert, les modèles métier et les entités de persistance.</span></p><p><span>Cette séparation réduit le couplage entre les formats d'échange et les structures internes.</span></p><h2><span>7. Builder</span></h2><p><span>Le Builder facilite la construction d'objets complexes.</span></p><p><span>L'annotation Lombok </span><code><span>@Builder</span></code><span>, lorsqu'elle est utilisée, permet de générer automatiquement un constructeur de type Builder.</span></p><p><span>Exemple :</span></p><pre><code><span>Contract contract = Contract.builder()
    .client(client)
    .vehicle(vehicle)
    .startDate(startDate)
    .endDate(endDate)
    .build();</span></code></pre><h2><span>8. Singleton</span></h2><p><span>Spring utilise généralement la portée singleton par défaut pour ses beans.</span></p><p><span>Un même composant est alors partagé dans le contexte Spring.</span></p><p><span>Les services doivent rester sans état mutable propre à une requête afin d'éviter les problèmes de concurrence.</span></p><h2><span>9. Synthèse</span></h2>
Pattern | Utilité
-- | --
Chain of Responsibility | Organiser les validations
Observer | Gérer les événements
State | Gérer les transitions d'état
Repository | Isoler la persistance
DTO / Mapper | Séparer les modèles
Builder | Construire les objets
Singleton | Partager les beans Spring

<!--EndFragment-->
</body>
</html>