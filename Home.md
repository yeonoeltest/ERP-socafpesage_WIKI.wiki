<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Kouyatra ERP — Front web (<code>kyerp-web</code>)</h1>
<p>Bienvenue sur le wiki du front web de Kouyatra. Il raconte, fonctionnalité par fonctionnalité, <strong>ce qui a été demandé, ce qui a été fait, comment, et pourquoi</strong>. Il est nourri à chaque tâche terminée.</p>
<blockquote>
<p>Kouyatra est un ERP de gestion commerciale pour les PME d'Afrique de l'Ouest (Côte d'Ivoire d'abord, devise XOF), édité par Socaf Technologies.</p>
</blockquote>
<h2>Le projet en bref</h2>

  |  
-- | --
Front web | Angular 22 (composants autonomes, signals), Optimus UI (fork de PrimeNG), ngx-translate, Vitest
Backend | kyerp-api : Symfony, API Platform, PostgreSQL 18
Mobile | Application Flutter, mêmes contrats
Contrats | Fiches « front et mobile » + OpenAPI (kyerp-iam.v1.yaml, version 0.25.0 au 10/11/2026)
Langues | Français, anglais (829 clés)


<h2>Comment lire ce wiki</h2>
<p>Chaque page de fonctionnalité suit le même plan : <strong>Le besoin → La tâche → Comment on l'a fait → Pourquoi ces choix → Contrats utilisés → Fichiers → Tests → Pièges rencontrés → Reste à faire</strong>. Le modèle est sur la page [[Modèle de page|Modele-de-page]].</p>
<h2>Les pages</h2>
<p><strong>Fondations</strong></p>
<ul>
<li>[[Architecture et conventions|Architecture-et-conventions]] : organisation du code, règles communes</li>
<li>[[Session et connexion|Session-et-connexion]] : cookie, CSRF, connexion, retour après connexion</li>
<li>[[Droits et accès|Droits-et-acces]] : comment l'écran sait ce que l'utilisateur peut faire</li>
<li>[[Socle partagé|Socle-partage]] : icônes, toasts, outils réutilisables</li>
</ul>
<p><strong>Fonctionnalités</strong></p>
<ol>
<li>[[Inscription|Inscription]]</li>
<li>[[Espace de travail|Espace-de-travail]]</li>
<li>[[Vos sociétés|Vos-societes]]</li>
<li>[[Applications et Atelier|Applications-et-Atelier]]</li>
<li>[[Membres|Membres]]</li>
<li>[[Invitation d'un collaborateur|Invitation]]</li>
<li>[[Rôles et permissions|Roles-et-permissions]]</li>
</ol>
<p><strong>Qualité et suite</strong></p>
<ul>
<li>[[Tests et build|Tests-et-build]]</li>
<li>[[À venir : choix de l'offre|A-venir-Choix-de-l-offre]]</li>
<li>[[Journal des tâches|Journal-des-taches]] : chaque tâche, datée, avec son lien</li>
</ul></body></html><!--EndFragment-->
</body>
</html>