# Surprise pour toi

Site romantique interactif publié avec GitHub Pages et synchronisé avec Firebase Realtime Database.

## Mise en service Firebase (une fois)

1. Dans Firebase Console pour le projet `galasister-6e76a`, activez **Authentication → Sign-in method → Email/Password**.
2. Dans **Authentication → Settings → Authorized domains**, ajoutez `stephaneastridbeyenembarga-hash.github.io`.
3. Créez le compte `stephaneastridbeyenembarga@gmail.com`, puis validez l’adresse avec le lien reçu par e-mail. N’ajoutez pas de mot de passe au dépôt.
4. Dans **Realtime Database → Rules**, collez le contenu de [`database.rules.json`](database.rules.json) et publiez-le. La configuration du site ne peut être modifiée que par ce compte vérifié. Les réponses et la progression sont lisibles seulement par ce compte ; le visiteur peut les envoyer.
5. Ouvrez le site, sélectionnez **Admin**, connectez-vous avec ce compte. La configuration initiale est alors créée si nécessaire. Les changements publiés et la progression sont synchronisés en direct.

La configuration Firebase du navigateur (dont `apiKey`) n’est pas un mot de passe. La sécurité vient des règles de Realtime Database et de l’authentification ; ne rendez jamais les règles de la base publiques en écriture pour la configuration.

## Publication

Le workflow GitHub Actions publie automatiquement le contenu à la racine à chaque mise à jour de `main`. Dans **Settings → Pages**, choisissez **GitHub Actions** comme source si ce n’est pas déjà fait. L’URL du site apparaît dans l’environnement `github-pages` après la première exécution.
