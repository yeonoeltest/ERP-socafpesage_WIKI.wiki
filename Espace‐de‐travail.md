<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Espace de travail</h1>
<blockquote>
<p>Statut : livré · Dernière mise à jour : 06/11/2026</p>
</blockquote>
<h2>Le besoin</h2>
<p>Une fois connecté, l'utilisateur doit retrouver une coquille stable (barre du haut, navigation) quelle que soit la page, et comprendre dans quelle société il travaille.</p>
<h2>La tâche</h2>
<p>Coquille commune, barre latérale par sections, navigation mobile, menu du compte, accueil d'une société.</p>
<h2>Comment on l'a fait</h2>

Élément | Comportement
-- | --
Coquille (workspace-shell) | Barre du haut, barre latérale (tiroir sur mobile), <router-outlet> ; seule à fixer les marges des pages
Barre latérale | Sections « Espace de travail » (Accueil, Applications), « Entreprise » (Mes sociétés), « Administration » (Membres, Rôles & permissions)
Pages qui exigent une société | requiresSociety: true : grisées avec une info-bulle tant qu'aucune société n'est ouverte
Administration | Section visible seulement si le serveur confirme le droit (voir [[Droits et accès
Retour dans l'onglet | Relit le contexte (API-019) ; si plus aucune société n'est ouverte, retour à « Vos sociétés »
Menu du compte | Identité, entreprise, société, langue (SelectButton), déconnexion
Accueil | Société active, raccourcis, « Ajouter une agence » si autorisé


<h2>Reste à faire</h2>
<ul>
<li>Icône bouclier coché de « Rôles &amp; permissions » qui ne s'affiche pas dans la barre latérale (préfixe <code>pi</code> probablement ajouté par le template).</li>
<li>Recherche de la barre du haut (non branchée).</li>
</ul></body></html><!--EndFragment-->
</body>
</html>