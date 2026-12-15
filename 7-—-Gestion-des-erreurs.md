<html><body>
<!--StartFragment--><h1><span>Gestion des erreurs</span></h1><h2><span>1. Introduction</span></h2><p><span>La gestion des erreurs permet de garantir la fiabilité de l'application et de retourner des réponses compréhensibles aux consommateurs de l'API.</span></p><p><span>Il faut distinguer les erreurs de validation, les erreurs métier et les erreurs techniques.</span></p><h2><span>2. Erreurs de validation</span></h2><p><span>Elles apparaissent lorsque les données envoyées ne respectent pas les contraintes attendues.</span></p><p><span>Exemples :</span></p><ul><li><p><span>Champ obligatoire manquant.</span></p></li><li><p><span>Date invalide.</span></p></li><li><p><span>Format incorrect.</span></p></li><li><p><span>Valeur incohérente.</span></p></li></ul><p><span>Elles peuvent être retournées avec le code HTTP </span><code><span>400 Bad Request</span></code><span>.</span></p><h2><span>3. Erreurs métier</span></h2><p><span>Elles apparaissent lorsqu'une opération est techniquement valide, mais interdite par les règles métier.</span></p><p><span>Exemples :</span></p><ul><li><p><span>Véhicule déjà réservé.</span></p></li><li><p><span>Véhicule indisponible.</span></p></li><li><p><span>Client inexistant.</span></p></li><li><p><span>Transition d'état interdite.</span></p></li></ul><p><span>Selon leur nature, elles peuvent être représentées par les codes HTTP </span><code><span>404 Not Found</span></code><span> ou </span><code><span>409 Conflict</span></code><span>.</span></p><h2><span>4. Erreurs techniques</span></h2><p><span>Elles correspondent aux problèmes rencontrés pendant l'exécution.</span></p><p><span>Exemples :</span></p><ul><li><p><span>Problème de connexion à la base de données.</span></p></li><li><p><span>Exception inattendue.</span></p></li><li><p><span>Erreur de configuration.</span></p></li><li><p><span>Problème interne du serveur.</span></p></li></ul><p><span>Elles peuvent être retournées avec le code HTTP </span><code><span>500 Internal Server Error</span></code><span>.</span></p><p><span>Les détails techniques sensibles ne doivent pas être exposés au client.</span></p><h2><span>5. Gestion centralisée des exceptions</span></h2><p><span>Spring Boot permet de centraliser la gestion des exceptions avec :</span></p><ul><li><p><code><span>@ControllerAdvice</span></code></p></li><li><p><code><span>@ExceptionHandler</span></code></p></li></ul><p><span>Ce mécanisme permet de transformer les exceptions en réponses HTTP cohérentes.</span></p><p><span>Exemple de réponse :</span></p><pre><code><span>{
  "status": 409,
  "error": "CONFLICT",
  "message": "Le véhicule n'est pas disponible.",
  "path": "/v1/contracts"
}</span></code></pre><h2><span>6. Codes HTTP utilisés</span></h2>

| Code HTTP | Signification |
|---|---|
| `200` | Opération réussie |
| `201` | Ressource créée |
| `204` | Opération réussie sans contenu |
| `400` | Requête invalide ou données incorrectes |
| `404` | Ressource inexistante |
| `409` | Conflit avec une règle métier |
| `500` | Erreur interne du serveur |

<h2><span>7. Conclusion</span></h2><p><span>Une gestion cohérente des exceptions améliore la compréhension de l'API et facilite le traitement des erreurs par les applications clientes.</span></p><!--EndFragment-->
</body>
</html>