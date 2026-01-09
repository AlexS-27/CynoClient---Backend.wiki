1. Introduction et Suivi

Validation : Relecture et approbation du procès-verbal précédent (Sprint Review 2 & Planning 3).

Documentation : Présentation de l'interface Swagger. L'enseignant a validé la documentation, notant l'intégration réussie des nouvelles relations sur les points d'accès GET.

2. Revue Fonctionnelle (Démonstrations)

L'équipe a procédé à une série de tests en direct pour valider les fonctionnalités de l'API :

Consultation (GET) : Test croisé entre Swagger et le navigateur. Les données retournées sont identiques et conformes.

Amélioration décidée : Intégrer les schémas de réponses d'erreurs dans Swagger pour guider les futurs développeurs.

Mise à jour (PUT) : Modification réussie du client ID 6 (e-mail et téléphone). La validation du "body" et le récapitulatif des modifications sont opérationnels.

Suppression (DELETE) : Suppression du client ID 6 confirmée par une tentative de récupération (GET) infructueuse suite à l'action.

Gestion des relations (Client + Chiens) : *Un problème de désynchronisation sur le poste local a été résolu par un git pull de la branche main.*

Après mise à jour, le filtrage et l'affichage des chiens associés à un client fonctionnent correctement.

Gestion de version : Visualisation de la structure du projet via git log --graph, montrant la clarté des branches et des fusions (merges).

3. Revue de Code (Technical Review)

La session s'est poursuivie par une analyse approfondie de la logique métier :

Logique de pagination (limit) : *Explication du traitement du paramètre req.query.limit.*

Le paramètre étant reçu sous forme de chaîne de caractères (string), l'équipe utilise parseInt (base 10) pour la conversion.

Une valeur NULL est attribuée par défaut si aucune limite n'est spécifiée dans l'URL.

Architecture du fichier App.js :

Mise en place d'un middleware global pour centraliser la gestion des erreurs HTTP (400, 404, 500, 503).

Note de transparence : L'usage de l'IA a été précisé pour la conception de ce middleware.