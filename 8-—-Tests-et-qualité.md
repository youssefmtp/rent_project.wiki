<html><body>
<!--StartFragment--><h1><span>Tests et qualité logicielle</span></h1><h2><span>1. Introduction</span></h2><p><span>Les tests permettent de vérifier que les fonctionnalités de BFB Rental respectent les comportements attendus.</span></p><p><span>Ils permettent également de détecter les régressions lors des évolutions du projet et de vérifier le bon fonctionnement des principales règles métier.</span></p><p><span>Le projet utilise JUnit 5 pour organiser et exécuter les tests, ainsi que Mockito pour simuler certaines dépendances.</span></p><p><span>La suite de tests fournie contient 18 classes de test et 44 méthodes annotées </span><code><span>@Test</span></code><span>.</span></p><h2><span>2. Tests unitaires</span></h2><p><span>Les tests unitaires vérifient le comportement des services et des validateurs de manière isolée.</span></p><p><span>Ils couvrent notamment :</span></p><ul><li><p><span>La création et la modification des clients.</span></p></li><li><p><span>La vérification de l'âge des clients.</span></p></li><li><p><span>L'unicité des informations d'identité et du permis de conduire.</span></p></li><li><p><span>La création et la suppression des véhicules.</span></p></li><li><p><span>La vérification de l'immatriculation.</span></p></li><li><p><span>La validation des dates des contrats.</span></p></li><li><p><span>La disponibilité des véhicules.</span></p></li><li><p><span>Les règles de chevauchement des contrats.</span></p></li><li><p><span>Les transitions d'état des contrats.</span></p></li><li><p><span>La gestion des retards et des pannes.</span></p></li></ul><p><span>Les tests utilisent les assertions de JUnit 5, notamment </span><code><span>assertEquals</span></code><span>, </span><code><span>assertTrue</span></code><span>, </span><code><span>assertFalse</span></code><span> et </span><code><span>assertThrows</span></code><span>.</span></p><h2><span>3. Tests avec Mockito</span></h2><p><span>Mockito est utilisé pour simuler les dépendances des classes testées.</span></p><p><span>Cette approche permet de tester les services métier sans dépendre directement du fonctionnement réel de la base de données.</span></p><p><span>Par exemple :</span></p><ul><li><p><span>Simuler la recherche d'un client dans le service de persistance.</span></p></li><li><p><span>Simuler l'existence d'une immatriculation.</span></p></li><li><p><span>Simuler la présence d'un contrat en retard.</span></p></li><li><p><span>Vérifier qu'une sauvegarde ou une suppression est effectuée.</span></p></li><li><p><span>Vérifier qu'une opération interdite ne déclenche pas de sauvegarde.</span></p></li></ul><p><span>Les méthodes </span><code><span>when()</span></code><span>, </span><code><span>verify()</span></code><span> et </span><code><span>never()</span></code><span> sont notamment utilisées dans les tests.</span></p><h2><span>4. Tests d'intégration</span></h2><p><span>Le projet contient également des tests d'intégration utilisant </span><code><span>@SpringBootTest</span></code><span>.</span></p><p><span>Ils permettent de vérifier le fonctionnement de plusieurs composants ensemble.</span></p><p><span>La base de données H2 en mémoire est utilisée dans les scénarios d'intégration, avec une configuration de création et suppression du schéma pour les tests.</span></p><p><span>Deux scénarios principaux sont présents :</span></p><ul><li><p><strong><span>Vérification des chevauchements (</span></strong><code><strong><span>OverlapTest</span></strong></code><strong><span>)</span></strong><span> : création de contrats, refus d'un chevauchement de périodes et acceptation d'une réservation sans chevauchement.</span></p></li><li><p><strong><span>Parcours REST (</span></strong><code><strong><span>RentalFlowTest</span></strong></code><strong><span>)</span></strong><span> : création d'un client, d'un véhicule et d'un contrat, refus d'une double réservation, déclaration d'une panne et vérification de l'annulation du contrat associé.</span></p></li></ul><p><span>Le test du parcours REST utilise </span><code><span>MockMvc</span></code><span> pour envoyer des requêtes HTTP à l'application.</span></p><h2><span>5. Principaux scénarios de test</span></h2>
Fonctionnalité | Scénario testé
-- | --
Client | Création d'un client
Client | Vérification de l'âge minimum
Client | Détection d'une identité déjà utilisée
Client | Détection d'un permis déjà utilisé
Véhicule | Création d'un véhicule
Véhicule | Refus d'une immatriculation déjà utilisée
Véhicule | Déclaration et réparation d'une panne
Contrat | Création d'un contrat
Contrat | Refus d'un client inexistant
Contrat | Refus d'un véhicule indisponible
Contrat | Vérification des dates
Contrat | Refus de chevauchement des réservations
Contrat | Vérification des transitions d'état
Retard | Passage d'un contrat en retard
Retard | Annulation d'un contrat en attente bloqué par un retard
API REST | Vérification des réponses HTTP lors d'un parcours de réservation

<h2><span>6. Mesure de la couverture des tests</span></h2><p><span>La couverture des tests permet d'évaluer la proportion du code exécutée pendant les tests automatisés.</span></p><p><span>Elle peut notamment être mesurée à partir de plusieurs indicateurs :</span></p><ul><li><p><strong><span>Instructions</span></strong><span> : proportion des instructions exécutées.</span></p></li><li><p><strong><span>Branches</span></strong><span> : proportion des branches conditionnelles parcourues.</span></p></li><li><p><strong><span>Méthodes</span></strong><span> : proportion des méthodes exécutées.</span></p></li><li><p><strong><span>Lignes</span></strong><span> : proportion des lignes de code couvertes.</span></p></li></ul><p><span>Le rapport de couverture permet d'identifier les parties du projet qui sont suffisamment testées et celles qui nécessitent des tests supplémentaires.</span></p>


## 6. Mesure de la couverture des tests

La couverture des tests est mesurée à l'aide de JaCoCo.

Cet outil permet d'évaluer la proportion du code exécutée lors des tests automatisés, notamment au niveau des instructions, des branches, des lignes et des méthodes.

Le rapport HTML généré permet de visualiser la couverture globale du projet ainsi que le détail par package et par classe.

### Rapport de couverture

![Rapport de couverture JaCoCo](images/jacoco-coverage.png)

<img width="896" height="305" alt="image" src="https://github.com/user-attachments/assets/8db54d57-6121-475f-90bd-db6d1b07ac91" />




<p><span>Une capture d'écran du rapport de couverture peut être ajoutée dans cette section afin de présenter les résultats obtenus.</span></p><blockquote><p><span>La couverture constitue un indicateur de qualité, mais un taux élevé ne garantit pas à lui seul l'absence de défauts.</span></p></blockquote><h2><span>7. Bonnes pratiques</span></h2><p><span>La qualité du code repose notamment sur :</span></p><ul><li><p><span>Le respect des responsabilités des différentes couches.</span></p></li><li><p><span>Un nommage explicite des classes et des méthodes.</span></p></li><li><p><span>La réduction de la duplication.</span></p></li><li><p><span>Une gestion cohérente des exceptions.</span></p></li><li><p><span>Des tests ciblant les règles métier importantes.</span></p></li><li><p><span>La séparation des tests unitaires et des tests d'intégration.</span></p></li><li><p><span>La vérification des comportements attendus et des cas d'erreur.</span></p></li></ul><h2><span>8. Conclusion</span></h2><p><span>Les tests unitaires et les tests d'intégration contribuent à vérifier la fiabilité des fonctionnalités de BFB Rental.</span></p><p><span>L'utilisation de JUnit 5, Mockito et H2 permet de tester les règles métier, les services et certains parcours complets de l'application.</span></p><p><span>La mesure de la couverture des tests constitue un indicateur supplémentaire pour suivre la qualité et la maintenabilité du projet.</span></p><!--EndFragment-->
</body>
</html>