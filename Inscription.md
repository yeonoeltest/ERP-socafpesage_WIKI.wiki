<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Inscription</h1>
<blockquote>
<p>Statut : livré · Dernière mise à jour : 02/11/2026</p>
</blockquote>
<h2>Le besoin</h2>
<p>Un dirigeant de PME crée seul son compte et l'espace de son entreprise, en quelques minutes, sur ordinateur ou téléphone.</p>
<h2>La tâche</h2>
<p>Parcours « Créer mon espace Kouyatra » : compte → vérification de l'email → informations de l'entreprise → création de l'espace → arrivée dans « Vos sociétés ».</p>
<h2>Comment on l'a fait</h2>

Étape | Composant | Contrat | Points clés
-- | -- | -- | --
Compte | identity-step | API-002 | Nom, email, mot de passe (jauge de force) ; jamais de mot de passe prérempli au retour
Attente de l'email | verification-step | API-004 | Email masqué ; renvoi avec compte à rebours
Lien de l'email | verification-result | API-003 | Le jeton est capturé et retiré de l'adresse avant le démarrage d'Angular ; bouton « Confirmer mon adresse » obligatoire. La session naît ici
Entreprise | company-step | API-006/007/008 | Pays et devise fixes (Côte d'Ivoire, XOF) en lecture seule ; « Enregistrer pour plus tard »
Création | RegistrationStore | API-008 → API-009 → AUTH-04 → AUTH-02 | Un seul clic enchaîne sauvegarde, création, promotion de la session


<h2>Reste à faire</h2>
<ul>
<li>Intégrer le choix de l'offre avant la création : voir [[À venir : choix de l'offre|A-venir-Choix-de-l-offre]].</li>
</ul></body></html><!--EndFragment-->
</body>
</html>