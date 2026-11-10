<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Socle partagé</h1>
<blockquote>
<p>Statut : en vigueur · Dernière mise à jour : 10/11/2026</p>
</blockquote>
<h2>Le besoin</h2>
<p>Plusieurs écrans refaisaient les mêmes choses (toasts, redirection, recherche sans accents, dates, icônes). Une correction devait être faite à plusieurs endroits.</p>
<h2>La tâche</h2>
<p>Rassembler ces fonctions en un seul endroit et définir une façon unique d'ajouter une icône absente de PrimeIcons.</p>
<h2>Comment on l'a fait</h2>

Outil | Fichier | Usage
-- | -- | --
Toast traduit | shared/ui/notifier.ts | private readonly notify = injectNotifier(); puis this.notify('success', 'CLE', { name })
Contexte perdu → « Mes sociétés » | core/work-context/context-redirect.ts | redirectWhenContextNotReady(this.store.loadError) dans le constructeur
Détail d'une erreur serveur, délai d'un 429 | core/http/problem.ts | problemDetail(error, code), retryAfterSeconds(error)
Recherche, initiales, élision | shared/utils/text.ts | normalizeSearch, initialsOf, elides (« de Membre » / « d'Administrateur »)
Date courte | shared/pipes/short-date.pipe.ts | {{ iso \| shortDate: lang() }}
Barre de défilement fine | _kouyatra.scss | @include k.thin-scrollbar;
Lien en forme de bouton | styles.scss | Règle globale a.p-button { text-decoration: none; }

</body></html><!--EndFragment-->
</body>
</html>