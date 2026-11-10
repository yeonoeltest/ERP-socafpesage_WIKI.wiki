<html>
<body>
<!--StartFragment--><html><head></head><body><h1>À venir : choix de l'offre pendant l'inscription</h1>
<blockquote>
<p>Statut : en attente (maquettes et réponses backend) · Brief : ONB-PAY-A1 v1.1 du 09/11/2026</p>
</blockquote>
<h2>Le besoin</h2>
<p>Proposer dès l'inscription, et non plus après, le choix entre un <strong>essai gratuit</strong> et <strong>commencer en payant</strong> (inviter des collaborateurs, créer plusieurs sociétés), sans piège ni choix par défaut silencieux.</p>
<h2>La tâche prévue</h2>

Moment | Écran
-- | --
Étape « Entreprise », avant le bouton final | ONB-PAY-01 : « Comment souhaitez-vous commencer ? », deux cartes comparées
Juste après la création, voie payante | ONB-PAY-02 (/onboarding/billing) : mensuel ou annuel, devis, paiement Paystack
Échec, abandon, attente | ONB-PAY-03 : réessayer, ou continuer avec l'essai si éligible


<h2>Comment ce sera fait (principes)</h2>
<ul>
<li><strong>Le choix</strong> se fait avant la création ; il reste en mémoire dans le parcours (jamais dans un cookie).</li>
<li><strong>La création</strong> ne change pas : API-008 → API-009 → AUTH-04.</li>
<li><strong>Le paiement réel</strong> a lieu juste après, dans le tunnel d'inscription : devis (API-043), paiement (API-045), vérification (API-046/044). On n'entre dans l'application qu'à l'état <code>PROVISIONED</code>.</li>
</ul>
<h2>Pourquoi</h2>
<ul>
<li>On ne peut pas encaisser avant la création : le devis a besoin d'une entreprise existante et d'une session opérationnelle.</li>
<li><strong>Aucun prix dans le code</strong> : le front envoie un choix, le serveur calcule le devis, initialise Paystack avec <strong>son</strong> montant, et vérifie l'encaissement. Le navigateur ne décide jamais d'un montant ni de « payé ».</li>
</ul>
<h2>Bloquants</h2>
<ol>
<li>Un <strong>catalogue d'offres public</strong> en lecture seule avant la création (en attendant : contenu de démonstration clairement étiqueté).</li>
<li>Devis et paiement possibles <strong>sans société ouverte</strong>, juste après AUTH-04.</li>
<li>Les maquettes ONB-PAY-01 à 03.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>