<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture et conventions</h1>
<blockquote>
<p>Statut : en vigueur · Dernière mise à jour : 10/11/2026</p>
</blockquote>
<h2>Le besoin</h2>
<p>Un front qui grandit vite, écrit à plusieurs, doit rester lisible et cohérent : mêmes patrons partout, aucune logique métier recopiée, et le serveur comme seule source de vérité.</p>
<h2>Organisation du code</h2>
<pre><code>src/app/
├── core/       Ce qui sert à toute l'application : session, contexte de travail, droits, HTTP, i18n, rôles (iam)
├── shared/     Outils et composants réutilisables, sans métier : formulaires, pipes, utilitaires, UI, styles
└── features/   Un dossier par fonctionnalité : auth, onboarding, workspace, societies, applications,
                demo-workshop, members, roles, invitation
</code></pre>
<p>Dans une fonctionnalité :</p>

Dossier / fichier | Rôle
-- | --
models/ | Format du serveur (snake_case) et modèle de l'application (camelCase), avec la fonction de conversion
data/ ou services/ | Appels HTTP, sans état
state/*.store.ts | État de l'écran (signals), actions, idempotence ; fourni par la page
components/ | Composants d'affichage : entrées, sorties, aucun appel HTTP
<page>/ | Composant de page : branche le store, les composants, la navigation
*-errors.ts | Traduction des erreurs du serveur en clés de texte
testing/*.fixtures.ts | Données et faux objets des tests


<p><code>activeSocietyGuard</code> n'est <strong>jamais</strong> sur la route parente <code>/workspace</code> : il redirige vers <code>/workspace/societies</code>, qui repasserait par lui (boucle infinie, vécue).</p></body></html><!--EndFragment-->
</body>
</html>