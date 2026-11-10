<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Vos sociétés</h1>
<blockquote>
<p>Statut : livré · Dernière mise à jour : 02/11/2026</p>
</blockquote>
<h2>Le besoin</h2>
<p>Une entreprise peut avoir plusieurs sociétés (filiales, agences). L'utilisateur choisit celle dans laquelle il travaille, en crée de nouvelles s'il en a le droit, et peut en préférer une à la connexion.</p>
<h2>La tâche</h2>
<p>Page d'arrivée de l'espace : tableau des sociétés, volet de détail, création d'une société ou d'une agence, préférence de connexion.</p>
<h2>Comment on l'a fait</h2>

Élément | Comportement | Contrat
-- | -- | --
Tableau | Nom (triable), type, rôle, statut (« Active » sur la société ouverte), étoile de préférence | API-018
Ouvrir une société | Toujours sur un clic de l'utilisateur, avec l'ETag du contexte | API-020
Volet de détail | Code, rôle, société parente (lien si accessible), préférence | API-018
Ajouter une société | Formulaire piloté par une configuration par type (entité juridique, agence avec parent) ; clé d'idempotence | API-023
Préférence | Étoile cliquable ; 429 → bouton bloqué le temps indiqué | API-039


<h2>Reste à faire</h2>
<ul>
<li>Version mobile complète (maquette KUI-009).</li>
<li>Supprimer l'ancienne page <code>societies-page</code>.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>