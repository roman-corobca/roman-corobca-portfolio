# Roman COROBCA — Portfolio BTS SIO SISR

Portfolio statique : accueil, épreuves, ateliers professionnels, veille, certifications et contact.

## Publication

Configurer GitHub Pages avec la source GitHub Actions. Chaque modification poussée sur main lance `node scripts/build.mjs`, qui génère les pages pré-remplies dans dist/, puis publie ce dossier. Le workflow utilise les actions officielles GitHub. Aperçu local : `node scripts/build.mjs` puis `node scripts/serve.mjs dist 8080`.

## Maintenance

Modifier site/collections.json pour les contenus. Le site contient également des données de repli dans site/app.js : maintenir leur cohérence. Les liens sont relatifs pour fonctionner sous le chemin du dépôt GitHub Pages.

Le formulaire de contact reste désactivé tant qu’aucune adresse destinataire n’est configurée. GitHub Pages ne fournit pas de serveur d’envoi. Les sujets Odoo restent des propositions. La veille est mise à jour automatiquement chaque lundi à minuit par une tâche planifiée Claude, qui ajoute les articles dans site/collections.json et pousse sur main.
