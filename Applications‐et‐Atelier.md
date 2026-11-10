<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Applications et Atelier</h1>
<blockquote>
<p>Statut : livré · Dernière mise à jour : 02/11/2026</p>
</blockquote>
<h2>Le besoin</h2>
<p>Chaque société active les applications dont elle a besoin. L'« Atelier de démonstration » (notes) sert d'application pilote pour valider le modèle avant les vraies applications (Ventes, Stocks…).</p>
<h2>La tâche</h2>
<p>Catalogue des applications avec activation / désactivation, puis l'Atelier : lister, créer, modifier, épingler, supprimer des notes, avec un mode lecture seule.</p>
<h2>Comment on l'a fait</h2>

Élément | Comportement | Contrat
-- | -- | --
Catalogue | Cartes par application, accès FULL / READ_ONLY / NONE, filtres par catégorie | MOD-V01
Activer / désactiver | Confirmation ; « Vos données restent intactes si vous désactivez l'application » | MOD-C02
Notes | Liste, épinglées en tête, 4 catégories, 10 000 caractères | MOD-V02
Écriture d'une note | If-Match ; 412 → relire et laisser décider | MOD-C01
Lecture seule | Application désactivée : la liste reste visible, aucune action | —


<h2>Reste à faire</h2>
<ul>
<li>« Nouvelle note » visible même pour un rôle qui ne peut que lire : le contrat ne fournit pas d'indicateur de création ; demande <code>can_create</code> faite au backend (le serveur refuse quand même la création).</li>
</ul></body></html><!--EndFragment-->
</body>
</html>