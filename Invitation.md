<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Invitation d'un collaborateur</h1>
<blockquote>
<p>Statut : livré · Dernière mise à jour : 05/11/2026</p>
</blockquote>
<h2>Le besoin</h2>
<p>La personne invitée reçoit un email. En cliquant sur le lien, elle doit pouvoir rejoindre la société, qu'elle ait déjà un compte Kouyatra ou non, simplement et sans risque.</p>
<h2>La tâche</h2>
<p>Page publique <code>/invitation</code> (sans session) avec trois variantes : nouveau compte, compte existant, invitation acceptée.</p>
<h2>Comment on l'a fait</h2>
<p><strong>1. Le jeton</strong> est lu dans l'adresse, <strong>retiré aussitôt</strong>, gardé en mémoire, envoyé dans le <strong>corps</strong> des requêtes.</p>
<p><strong>2. L'aperçu</strong> (API-027) dit si un compte existe déjà :</p>

account_exists | Écran
-- | --
false | « Vous êtes invité à rejoindre … » : nom, mot de passe, confirmation obligatoire, jauge de complexité → « Votre compte est créé » → connexion
true | « Une invitation vous attend » : bouton unique « Se connecter pour accepter »
lien invalide | « Invitation indisponible »


<h2>Reste à faire</h2>
<ul>
<li>Rien de bloquant. Si la page est rechargée pendant la connexion, l'utilisateur rouvre le lien de l'email.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>