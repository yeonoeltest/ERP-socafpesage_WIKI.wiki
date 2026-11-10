<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Droits et accès</h1>
<blockquote>
<p>Statut : livré · Dernière mise à jour : 10/11/2026</p>
</blockquote>
<h2>Le besoin</h2>
<p>Afficher à chaque utilisateur <strong>seulement</strong> ce qu'il peut faire, dans la société ouverte, sans jamais être la vraie barrière (le serveur l'est).</p>
<h2>La tâche</h2>
<ul>
<li>Cacher la section « Administration » à un simple membre, <strong>sans qu'elle apparaisse un instant</strong>.</li>
<li>Interdire l'accès direct aux pages d'administration par l'adresse.</li>
<li>Piloter chaque bouton (créer, modifier, désactiver, réactiver) par les indicateurs du serveur.</li>
</ul>
<h2>Comment on l'a fait</h2>

Question | Source | Pièce du front
-- | -- | --
Administre-t-il la société ouverte ? | API-031 : 200 oui, 403 non | AdminAccessService.canAdminister (null tant qu'inconnu)
Peut-il entrer sur une page d'administration ? | Même réponse | adminAccessGuard attend la réponse ; non → /workspace, sans message
Quelles permissions dans la société ? | API-019 context.permissions | WorkContextStore.hasPermission(code)
Que peut-il faire sur ce rôle ? | can_update, can_deactivate, can_reactivate | roleActions(role)


<h2>Reste à faire</h2>
<ul>
<li>Bouton « Nouvelle note » : le contrat ne dit pas si l'utilisateur peut <strong>créer</strong> ; indicateur <code>can_create</code> demandé au backend.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>