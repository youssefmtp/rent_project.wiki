<html><body>
<!--StartFragment--><h1><span>Tests et qualité logicielle</span></h1><h2><span>1. Introduction</span></h2><p><span>Les tests permettent de vérifier que les fonctionnalités de BFB Rental respectent les comportements attendus.</span></p><p><span>Ils permettent également de limiter les régressions lors des évolutions.</span></p><h2><span>2. Tests unitaires</span></h2><p><span>Les tests unitaires vérifient le comportement d'une classe ou d'une fonctionnalité de manière isolée.</span></p><p><span>Ils sont particulièrement adaptés pour tester :</span></p><ul><li><p><span>Les règles métier.</span></p></li><li><p><span>Les validations.</span></p></li><li><p><span>Les transitions d'état.</span></p></li><li><p><span>Les contrôles de disponibilité.</span></p></li></ul><p><span>JUnit peut être utilisé pour organiser ces tests.</span></p><h2><span>3. Tests avec Mockito</span></h2><p><span>Mockito permet de simuler les dépendances d'une classe.</span></p><p><span>Par exemple, un service peut être testé en simulant les réponses d'un repository.</span></p><p><span>Cela permet de vérifier la logique métier sans utiliser directement la base de données.</span></p><h2><span>4. Tests d'intégration</span></h2><p><span>Les tests d'intégration vérifient que plusieurs composants fonctionnent correctement ensemble.</span></p><p><span>Ils peuvent couvrir :</span></p><ul><li><p><span>La communication entre controllers et services.</span></p></li><li><p><span>Les interactions avec les repositories.</span></p></li><li><p><span>La persistance des données.</span></p></li><li><p><span>Le comportement des endpoints REST.</span></p></li></ul><p><span>H2 peut être utilisée pour certains scénarios de test selon la configuration du projet.</span></p><h2><span>5. Scénarios de test importants</span></h2>
Fonctionnalité | Scénario
-- | --
Client | Création d'un client valide
Client | Refus de données invalides
Véhicule | Création d'un véhicule
Véhicule | Refus d'une immatriculation déjà utilisée
Contrat | Création d'un contrat valide
Contrat | Refus d'un véhicule indisponible
Contrat | Refus de dates incohérentes
Retard | Détection d'une échéance dépassée
Panne | Mise à jour de la disponibilité
API REST | Vérification des codes HTTP

<h2><span>6. Bonnes pratiques</span></h2><p><span>La qualité du code repose notamment sur :</span></p><ul><li><p><span>Le respect des responsabilités des couches.</span></p></li><li><p><span>Un nommage explicite.</span></p></li><li><p><span>La réduction de la duplication.</span></p></li><li><p><span>Une gestion cohérente des exceptions.</span></p></li><li><p><span>Des tests sur les règles métier importantes.</span></p></li><li><p><span>Une documentation des endpoints.</span></p></li><li><p><span>Une limitation du couplage entre composants.</span></p></li></ul><h2><span>7. Conclusion</span></h2><p><span>Les tests et les bonnes pratiques de développement contribuent à garantir la stabilité et la maintenabilité de BFB Rental.</span></p><!--EndFragment-->
</body>
</html>