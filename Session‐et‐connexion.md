<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Session et connexion</h1>
<blockquote>
<p>Statut : livré · Dernière mise à jour : 10/11/2026 · Détails : document « Gestion des sessions »</p>
</blockquote>
<h2>Le besoin</h2>
<p>Identifier l'utilisateur de façon sûre dans un navigateur, sans exposer de jeton à la page, et garantir <strong>une seule session par compte</strong>.</p>
<h2>La tâche</h2>
<ul>
<li>Ouvrir la session à l'inscription et à la connexion, la restaurer au rechargement, la fermer.</li>
<li>Protéger toutes les écritures contre les requêtes forgées (CSRF).</li>
<li>Renvoyer vers la connexion quand la session expire ou est remplacée.</li>
<li>Revenir sur la page d'origine après une connexion demandée par une invitation.</li>
</ul>
<h2>Comment on l'a fait</h2>

Pièce | Rôle
-- | --
Cookie __Host-kyerp_session (HttpOnly) | Porte la session ; géré par le navigateur, invisible pour le code
SessionStore | Mémoire : phase (ONBOARDING_VERIFIED, OPERATIONAL), jeton CSRF, utilisateur
SessionApiService | AUTH-01 (connexion), AUTH-02 (lecture), AUTH-03 (déconnexion), AUTH-04 (promotion)
SessionService.restore() | Au démarrage : AUTH-02, délai 30 s, ne lève jamais d'erreur
withCsrfRetry | Sur 403 CSRF : relit la session, réessaie une fois
sessionExpiredInterceptor | Premier 401 inattendu : vide la mémoire, /login?reason=expired
operationalSessionGuard | Espace de travail réservé à la phase OPERATIONAL
guestGuard + signInRedirect | Connexion : session active renvoyée vers « Vos sociétés », ou vers la page demandée si elle est dans la liste fermée (/invitation)


<h2>Reste à faire</h2>
<ul>
<li>Routage après la connexion selon le contexte (L1-B) et notification « Vous travaillez dans … ».</li>
<li>Vérifier que la déconnexion appelle bien AUTH-03.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>