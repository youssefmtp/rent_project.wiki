<html><body>
<!--StartFragment--><h1><span>Présentation générale</span></h1><h2><span>1. Présentation du projet</span></h2><p><strong><span>BFB Rental</span></strong><span> est une application de gestion de location de véhicules.</span></p><p><span>Elle a pour objectif de faciliter les opérations d'une agence de location en centralisant les informations relatives aux clients, aux véhicules et aux contrats.</span></p><p><span>L'application permet de gérer le cycle de vie d'une location, depuis la création du contrat jusqu'à sa clôture.</span></p><h2><span>2. Objectifs fonctionnels</span></h2><p><span>Les principaux objectifs sont :</span></p><ul><li><p><span>Gérer les informations des clients.</span></p></li><li><p><span>Gérer le parc de véhicules (voitures et motos).</span></p></li><li><p><span>Enregistrer les véhicules disponibles.</span></p></li><li><p><span>Créer et suivre les contrats de location.</span></p></li><li><p><span>Vérifier la disponibilité des véhicules.</span></p></li><li><p><span>Gérer les retards de restitution.</span></p></li><li><p><span>Prendre en compte les événements liés aux véhicules, notamment les pannes.</span></p></li></ul><h2><span>3. Périmètre fonctionnel</span></h2>

| Domaine | Fonctionnalités |
|---|---|
| Clients | Création, consultation, modification et suppression |
| Véhicules | Gestion des voitures et des motos, et de leur disponibilité |
| Contrats | Création, consultation, modification et clôture |
| Retards | Détection et suivi des contrats en retard |
| Pannes | Gestion de l'indisponibilité des véhicules |

<html><body>
<!--StartFragment--><h2><span>4. Technologies utilisées</span></h2>

| Technologie | Utilisation |
|---|---|
| Java 21 | Langage de programmation |
| Spring Boot | Framework applicatif pour développer le backend |
| Spring Data JPA | Gestion de la persistance et des accès aux données |
| H2 | Base de données relationnelle |
| Lombok | Réduction du code répétitif |
| Maven | Gestion du projet et des dépendances |
| JUnit | Tests unitaires |
| Mockito | Simulation des dépendances pour les tests |

<p><span>Ces technologies permettent de développer une application backend structurée, de gérer les données et de vérifier le bon fonctionnement des fonctionnalités grâce aux tests.</span></p><!--EndFragment-->
</body>
</html>

<h2><span>5. Organisation fonctionnelle</span></h2><p><span>L'application repose principalement sur trois objets métier :</span></p><ul><li><p><strong><span>Client</span></strong><span> : représente une personne pouvant louer un véhicule.</span></p></li><li><p><strong><span>Véhicule</span></strong><span> : représente un véhicule du parc, qui est une voiture ou une moto.</span></p></li><li><p><strong><span>Contrat</span></strong><span> : représente une location associant un client et un véhicule sur une période donnée.</span></p></li></ul><p><span>Ces éléments constituent le cœur fonctionnel de BFB Rental.</span></p><!--EndFragment-->
</body>
</html>