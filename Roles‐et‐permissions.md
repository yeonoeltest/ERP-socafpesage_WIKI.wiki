<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Rôles et permissions</h1>
<blockquote>
<p>Statut : livré (renommage en attente de maquette) · Dernière mise à jour : 06/11/2026</p>
</blockquote>
<h2>Le besoin</h2>
<p>Les rôles prédéfinis (Fondateur, Administrateur de société, Membre) ne suffisent pas à toutes les PME. Le fondateur doit pouvoir créer ses propres rôles (« Caissier », « Opérateur d'atelier »), choisir leurs permissions, les retirer quand ils ne servent plus, et les reprendre plus tard.</p>
<h2>La tâche</h2>
<p>Onglet « Administration &gt; Rôles &amp; permissions » : liste, fiche d'un rôle, création, modification des permissions, désactivation et réactivation (contrats IAM-ROLES-EDITOR-P1 et A1, OpenAPI 0.25.0).</p>
<h2>Comment on l'a fait</h2>
<p><strong>Liste</strong> (<code>roles-page</code>) : un seul appel <code>GET /iam/roles?status=ALL</code>, réparti en onglets « Actifs » / « Désactivés » ; filtre de type ; recherche par nom ou code ; prédéfinis d'abord. Menu ⋮ construit par une fonction pure :</p>

Rôle | Menu
-- | --
Actif | Consulter ; Modifier si can_update ; Désactiver si can_deactivate, sinon grisé « Encore attribué à N membres » ; ligne « Rôle système protégé » pour un prédéfini
Désactivé | Consulter ; Réactiver si can_reactivate (sans confirmation, l'opération se défait)


<h2>Reste à faire</h2>
<ul>
<li><strong>Renommer un rôle</strong> (nécessaire quand une réactivation échoue pour nom déjà pris) : maquette attendue.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>