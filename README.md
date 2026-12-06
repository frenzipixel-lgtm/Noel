# FOX CALENDAR

Site web Firebase avec calendrier commun, comptes, espace utilisateur, points, boutique et panneau d'administration.

## Fichiers inclus

- `index.html` : site web corrigé ; l'administrateur est reconnu avec son UID Firebase.
- `firebase.json` : configuration Firebase qui indique le fichier des règles Firestore et le dossier `functions`.
- `firestore.rules` : règles Firestore utilisant le même UID administrateur.

## Administrateur

UID administrateur configuré :

`I1cP1cWNetf9yKijufKJ019cFHA2`

Connecte-toi avec le compte Firebase/Google dont l'UID est exactement celui-ci. L'adresse e-mail seule ne suffit pas.

## Déploiement des règles Firestore

1. Installe Firebase CLI si nécessaire : `npm install -g firebase-tools`
2. Connecte-toi : `firebase login`
3. Place-toi dans ce dossier.
4. Sélectionne le projet : `firebase use noel-db706`
5. Déploie les règles : `firebase deploy --only firestore:rules`

Dans Firebase Console > Authentication > Settings > Authorized domains, ajoute le domaine utilisé pour publier le site.

## Publication du site

Publie `index.html` sur ton hébergeur HTTPS (par exemple GitHub Pages ou Firebase Hosting).

## Important : Cloud Functions manquantes

Le fichier `firebase.json` fourni référence un dossier `functions`, mais aucun code source `functions/` n'était présent dans les fichiers reçus. Le ZIP ne peut donc pas inclure ni déployer la fonction serveur. Si ton calendrier dépend de cette fonction pour valider les ouvertures et attribuer les points, il faudra ajouter son dossier source avant de déployer les fonctions.

Vérifie les éventuels coûts Firebase/Google Cloud avant d'activer la facturation ou des services payants.
