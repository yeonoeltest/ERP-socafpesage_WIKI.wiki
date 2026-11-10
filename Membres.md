<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Membres</h1>
<blockquote>
<p>Statut : livré (onglet Invitations en attente) · Dernière mise à jour : 04/11/2026</p>
</blockquote>
<h2>Le besoin</h2>
<p>L'administrateur d'une société gère qui y travaille : inviter un collaborateur, changer son rôle, lui retirer l'accès, le réinviter plus tard.</p>
<h2>La tâche</h2>
<p>Page « Administration &gt; Membres » branchée sur le vrai backend (fiches L2 et L3), conforme aux maquettes (liste, fenêtres d'invitation, de changement de rôle, de désactivation).</p>
<h2>Comment on l'a fait</h2>

Élément | Comportement | Contrat
-- | -- | --
Liste | Tableau Optimus (Membre, Rôle, Statut, Date, Actions), recherche sans accents, filtre de statut ; cartes sur mobile | API-029
Menu ⋮ | Fondateur : cadenas, aucune action. Soi-même : « — ». Actif : « Modifier le rôle », « Désactiver ». Désactivé : « Réinviter » | —
Inviter | Email + rôle parmi les délégables ; erreurs sous les champs ; clé d'idempotence | API-024
Modifier le rôle | Une carte par rôle à cocher, « Enregistrer » grisé tant que rien ne change | API-032
Désactiver | Fenêtre de confirmation avec les conséquences ; reste ouverte en cas d'erreur | API-030


<h2>Tests</h2>
<p>Erreurs, en-têtes HTTP (ETag, idempotence), store (filtres, isSelf, ETag, idempotence), règles d'actions du tableau, formulaire d'invitation.</p>
<h2>Reste à faire</h2>
<ul>
<li>Onglet « Invitations » (API-025 liste, API-026 révocation) : en attente d'un exemple de réponse.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>