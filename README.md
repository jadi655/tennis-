# Tennis Performance – Coach Mohamed Belhedi
## Lancer en local
`python3 -m http.server 8000` dans ce dossier, puis ouvrir http://localhost:8000
## Déployer (HTTPS obligatoire)
Netlify Drop (app.netlify.com/drop) : glisser le dossier. Ou GitHub Pages : envoyer les fichiers, Settings > Pages > branche main.
## Installer sur iPhone
Ouvrir l'adresse dans Safari > Partager > Sur l'écran d'accueil. Saisir les données dans l'app installée (son stockage est distinct de Safari).
## Synchronisation (facultative)
1. Cloudflare > Workers : créer un Worker et coller worker.js.
2. Créer un espace KV, le lier sous le nom `DB`.
3. Ajouter un secret `TOKEN` (longue clé aléatoire).
4. Dans l'app > Sauvegarde : saisir l'adresse du Worker et la clé.
En cas de conflit : exporter, puis restaurer. Il n'y a pas de fusion automatique ; utilisez un seul appareil pour la saisie. KV peut mettre environ une minute à se propager.
## PDF
Tableau > Rapport PDF. Sur iPhone : dans l'aperçu, Partager > Enregistrer dans Fichiers.
## Mise à jour
Après toute modification, changer `tp-v1` dans sw.js, puis redéployer.
