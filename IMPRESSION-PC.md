# Impression et caméra par un ordinateur

Par défaut, rien ne change : le bouton **Photoboost** (l'appareil photo de l'accueil) imprime depuis l'iPad avec AirPrint, sans code et sans rien envoyer en ligne.

Le bouton **Admin** demande le code (ton compte Firebase) à chaque ouverture du site, puis propose :

- **Photoboost : imprimer sur l'ordinateur** (sur l'iPad) : chaque photo imprimée est envoyée à l'ordinateur au lieu d'AirPrint. Un badge vert « Impression par l'ordinateur » s'affiche sur l'accueil.
- **Photoboost : caméra et impression de l'ordinateur** (sur l'iPad) : l'iPad affiche en direct la caméra branchée à l'ordinateur, et les photos s'impriment sur l'ordinateur.
- **PC : poste d'impression et caméra** (sur l'ordinateur) : l'ordinateur reçoit les photos, les imprime tout seul, puis les efface de Firebase. Il peut aussi envoyer sa caméra à l'iPad (voir partie 5).
- **Tablette seule (AirPrint)** : revient à l'impression normale.

Si la page est rechargée, la connexion est oubliée et l'iPad revient en mode tablette seule.

## 1. Créer le projet Firebase (une seule fois, gratuit)

1. Va sur <https://console.firebase.google.com> et clique sur **Créer un projet** (ex. « photoboost »). Google Analytics n'est pas utile.
2. **Authentication** → **Commencer** → onglet **Sign-in method** → active **Adresse e-mail/Mot de passe** (laisse « lien par e-mail » désactivé).
3. Authentication → onglet **Users** → **Ajouter un utilisateur** : ton e-mail et un mot de passe. Ce mot de passe est ton **code Admin**. Copie l'**UID** de l'utilisateur affiché dans la liste.
4. Authentication → onglet **Paramètres** → **Actions des utilisateurs** : décoche **Activer la création (inscription)**, puis enregistre. Personne ne pourra se créer un compte depuis le site. (Même sans ce réglage, les règles de l'étape 6 refusent tout autre compte que le tien.)
5. **Realtime Database** → **Créer une base de données** → région **Europe (europe-west1)** → **Démarrer en mode verrouillé**.
6. Realtime Database → onglet **Règles** : remplace tout par ce texte, en mettant ton UID à la place de `TON_UID` (aux deux endroits), puis **Publier** :

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "jobs": {
      ".read": "auth != null && auth.uid === 'TON_UID'",
      ".write": "auth != null && auth.uid === 'TON_UID'",
      "$job": {
        ".validate": "newData.child('img').isString() && newData.child('img').val().length < 8000000"
      }
    }
  }
}
```

7. Roue dentée → **Paramètres du projet** → **Vos applications** → icône **`</>`** (Web) → donne un nom → **Enregistrer**. Copie le bloc `firebaseConfig` affiché.

## 2. Mettre la configuration dans le site

Dans `index.html`, cherche la ligne :

```js
const FIREBASE_CONFIG=null;
```

et remplace `null` par le contenu du bloc copié, par exemple :

```js
const FIREBASE_CONFIG={
  apiKey: "AIza...",
  authDomain: "photoboost-xxxx.firebaseapp.com",
  databaseURL: "https://photoboost-xxxx-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "photoboost-xxxx",
  storageBucket: "photoboost-xxxx.firebasestorage.app",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

Vérifie que la ligne `databaseURL` est bien là (sinon copie l'adresse affichée en haut de la page Realtime Database).

Ces valeurs ne sont pas secrètes : elles indiquent seulement quel projet utiliser. Elles peuvent aller dans le dépôt public. **Ne mets jamais ton mot de passe dans le site.** La sécurité vient de ton code et des règles de l'étape 6.

## 3. Préparer l'ordinateur « poste d'impression »

1. Branche l'imprimante (Canon Selphy…) et installe son pilote.
2. Ouvre Chrome **une première fois normalement** avec un profil réservé au photobooth (commande ci-dessous, **sans** `--kiosk-printing`), va sur le site, fais **Ctrl + P** sur n'importe quelle page et choisis : la bonne imprimante, papier 10 × 15, marges **Aucune**, échelle 100 %. Chrome retient ces choix pour ce profil. Ferme Chrome.
3. Lance ensuite Chrome avec l'impression automatique :

**Windows** (créer un raccourci sur le bureau, champ « Cible ») :

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --user-data-dir="C:\photoboost-chrome" --kiosk-printing https://photoboostfamille.github.io/PhotoboostFamille/
```

**Mac** (dans le Terminal) :

```
open -na "Google Chrome" --args --user-data-dir="$HOME/photoboost-chrome" --kiosk-printing https://photoboostfamille.github.io/PhotoboostFamille/
```

Pour l'étape 2, utilise la même commande sans `--kiosk-printing`. Tu peux ajouter `--kiosk` pour le plein écran (on en sort avec Alt + F4 sur Windows, Cmd + Q sur Mac).

4. Sur l'ordinateur : **Admin** → code → **PC : poste d'impression et caméra**. Le point vert indique que le poste est prêt. Laisse la fenêtre ouverte, au premier plan, et désactive la mise en veille de l'ordinateur.

## 4. Sur l'iPad

**Admin** → code → **Photoboost : imprimer sur l'ordinateur**. Quand on touche **Imprimer**, le message « Photo envoyée à l'imprimante ✓ » s'affiche et l'ordinateur imprime quelques secondes après. Les photos sont imprimées dans l'ordre, une par une, puis effacées de Firebase.

- **Impressions** (icône dans le menu de l'iPad) : la liste des photos envoyées depuis l'iPad, avec leur état : « En attente sur l'ordinateur » (on peut encore l'**Annuler**), « Impression en cours », puis « Envoyée à l'imprimante ». Après ça, le site ne voit plus l'imprimante : si elle tarde, la photo attend dans la file d'impression de l'ordinateur (ou le Wi-Fi). Pour l'annuler à ce stade, il faut passer par la file d'impression de l'ordinateur.
- **Attente entre deux impressions** : réglable uniquement sur l'ordinateur, sur l'écran « Poste d'impression » (10 secondes par défaut). Elle laisse l'imprimante démarrer avant la feuille suivante, et pendant ce temps les photos suivantes restent annulables depuis l'iPad.
- Depuis la **Galerie**, **Sélectionner** permet d'envoyer plusieurs photos d'un coup, avec un nombre de copies par photo.

## 5. Utiliser la caméra de l'ordinateur

La vidéo va directement de l'ordinateur à l'iPad par le Wi-Fi, sans passer par Firebase. Aucune nouvelle règle Firebase n'est à publier. Internet reste nécessaire pour taper le code et pour relier les deux appareils.

1. Branche la caméra à l'ordinateur (webcam USB, ou appareil photo reconnu comme webcam). L'ordinateur et l'iPad doivent être sur le **même Wi-Fi** ; un ordinateur branché à la box par câble donne le moins de retard.
2. Sur l'ordinateur : **Admin** → code → **PC : poste d'impression et caméra**. Dans **Caméra pour l'iPad**, choisis **Activée** et autorise la caméra dans Chrome. La liste affiche ensuite le nom des caméras. Le choix est retenu pour les fois suivantes.
3. Sur l'iPad : **Admin** → code → **Photoboost : caméra et impression de l'ordinateur**. **Imprimer** envoie la photo à l'ordinateur, comme dans la partie 4. L'image arrive en quelques secondes.

L'iPad garde tous ses boutons, cadres et effets. Les filtres visage sont calculés par l'ordinateur (il lui faut Internet la première fois). À la fin du compte à rebours, l'ordinateur prend quatre images en pleine taille, garde la plus nette et l'envoie à l'iPad. S'il ne répond pas, l'iPad garde l'image de la vidéo. Tiens l'iPad en paysage : en portrait, les côtés de l'image sont coupés.

Si la caméra ou la liaison se coupe, l'ordinateur relance la caméra et l'iPad se reconnecte tout seul en quelques secondes. Sinon, touche **Relancer la caméra** sur l'ordinateur.

**Vidéo sur l'iPad** (sur l'écran du poste) : **Nette** (Full HD, par défaut) ou **Légère** si l'image saccade ou prend du retard. Avec **Légère**, les photos sont limitées au Full HD.

## En cas de souci

- Un filtre visage n'apparaît pas : l'iPad affiche la raison en haut de l'écran, et l'ordinateur indique « Filtre visage : 1 visage suivi ✓ » quand il en voit un. Vérifie aussi que les deux appareils ont la même version du site (écrite en bas du menu Admin).
- « La caméra de l'ordinateur ne répond pas » : vérifie que l'écran du poste indique « Caméra prête », que les deux appareils sont sur le même Wi-Fi (pas le Wi-Fi « invité », qui sépare les appareils) et que le pare-feu de l'ordinateur laisse passer Chrome.

- « Firebase n'est pas encore configuré » : l'étape 2 n'est pas faite.
- « E-mail ou code incorrect » : vérifie l'utilisateur créé à l'étape 3.
- Sur le PC, « Accès refusé par Firebase » : l'UID dans les règles (étape 6) ne correspond pas à ton compte.
- La fenêtre d'impression s'ouvre au lieu d'imprimer seule : Chrome n'a pas été lancé avec `--kiosk-printing` (ferme toutes les fenêtres de ce profil et relance le raccourci).
- Mauvais format ou marges blanches : refais l'étape 3.2 dans le même profil.
