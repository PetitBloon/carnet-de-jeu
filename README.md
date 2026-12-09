# Le carnet de jeu

Outil d'édition et de lecture des systèmes d'ultimate, hébergé sur GitHub Pages.
Les systèmes sont stockés dans le dépôt, un fichier par système :

```
index.html                 l'outil (tout le code est dans ce fichier)
plays/index.json           la liste des systèmes publiés (mise à jour automatiquement)
plays/attaque/*.json       un fichier par système d'attaque
plays/defense/*.json       un fichier par système de défense
s/<nom>/index.html         une page de partage par système publié (créée automatiquement)
404.html                   page « introuvable » : renvoie vers l'outil
icon.svg, icon-*.png, apple-touch-icon.png, og-image.png, manifest.webmanifest
                           logo, icônes, image d'aperçu des liens, appli sur l'écran d'accueil
```

Le dépôt est **public** (GitHub Pages gratuit l'impose) : toute personne qui a l'adresse du site peut voir les systèmes.
Le site de l'équipe : <https://petitbloon.github.io/carnet-de-jeu/>.

## Mise en place (une seule fois)

1. **Créer le dépôt** sur github.com (bouton « New repository »), par exemple `carnet-de-jeu`, en **Public**.
2. **Envoyer les fichiers** : « Add file › Upload files », glisser tous les fichiers et dossiers de la liste ci-dessus,
   puis « Commit changes ». Le dossier `s/` peut être omis : l'outil le recrée en publiant.
3. **Adresse de l'image d'aperçu** : dans `index.html`, la balise `og:image` contient l'adresse complète du site
   (`https://petitbloon.github.io/carnet-de-jeu/og-image.png`). Pour une autre copie du site, la remplacer par
   `https://<compte>.github.io/<dépôt>/og-image.png`.
4. **Activer Pages** : *Settings › Pages › Build and deployment* : Source « Deploy from a branch », branche `main`, dossier `/ (root)`, « Save ».
   Le site sera disponible après une à deux minutes sur `https://<compte>.github.io/<dépôt>/`.

**Renommer le dépôt** change l'adresse du site (`https://<compte>.github.io/<nouveau-nom>/`) et rend invalides
les liens déjà envoyés : mettre à jour l'adresse de `og:image` (étape 3), et sur ordinateur
`git remote set-url origin https://github.com/<compte>/<nouveau-nom>.git`. Dans l'outil, rien à faire :
le nom du dépôt enregistré par les éditeurs se corrige tout seul à l'ouverture du site.

## Donner les droits de publication à un éditeur

Chaque éditeur a besoin d'un compte GitHub ayant accès en écriture au dépôt
(le propriétaire l'invite via *Settings › Collaborators*), puis :

1. Sur github.com : *photo de profil › Settings › Developer settings › Personal access tokens › Fine-grained tokens › Generate new token*.
2. **Repository access** : « Only select repositories », choisir uniquement le dépôt du site.
   (Pour un dépôt d'un collaborateur invité, le « Resource owner » est le propriétaire du dépôt.)
3. **Permissions › Repository permissions › Contents** : « Read and write ». Rien d'autre.
4. Choisir une date d'expiration, générer, copier le jeton.
5. Dans l'outil : *⋯ › Paramètres de publication*, vérifier le dépôt (`compte/dépôt`), coller le jeton, « Vérifier et enregistrer ».

Le jeton reste dans le navigateur de l'éditeur ; il n'est jamais écrit dans le dépôt.
Pour le retirer : *Paramètres de publication › Oublier le jeton*. En cas de perte, le révoquer sur github.com.

Sur iPhone, l'appli ajoutée à l'écran d'accueil a sa propre mémoire, séparée de Safari : il faut y ressaisir le jeton,
et les brouillons faits dans Safari n'y apparaissent pas (et inversement).

## Utilisation

- **Joueurs** : ouvrent le lien du site (ou d'un système). Les systèmes publiés se chargent automatiquement,
  **en lecture seule** (cadenas 🔒). Toucher le terrain lance ou met en pause l'animation, balayer change d'étape.
  Pour proposer une variante : 🔒 › *Dupliquer pour modifier* ; la copie, comme tout système créé avec *+ Nouveau*,
  reste sur leur appareil (*⋯ › Fichier JSON* pour l'envoyer à un éditeur, qui l'importe et le publie).
- **Ajouter à l'écran d'accueil** (menu du navigateur) installe « Carnet de jeu » comme une appli, en plein écran.
- **Éditeurs** : passent en mode édition avec l'interrupteur [👁 | ✎] en haut, modifient un système puis le publient
  avec le bouton **⤴** (un point jaune signale des modifications non publiées), ou via *⋯ › Tout publier*.
  Chaque publication crée un commit dans le dépôt ; l'équipe la voit après une à deux minutes (le temps que GitHub Pages redéploie).
- Dans la liste, **brouillon** = jamais publié, **modifié** = changements locaux non publiés.
  *⋯ › Annuler mes modifs* revient à la version publiée.
- **Supprimer le système** (éditeur) le retire du site pour toute l'équipe.
- Si un autre éditeur a republié le même système entre-temps, l'outil demande confirmation avant d'écraser sa version.
- Tout l'historique est dans l'onglet *Commits* du dépôt : on peut y retrouver ou restaurer une ancienne version.

## Partager un système

- *⋯ › Lien* (section Partager) copie une adresse au nom du système, par exemple
  `https://<compte>.github.io/<dépôt>/s/cut-en-7-middle/`. Dans WhatsApp, Messenger…, la carte du lien affiche
  le logo et le nom du système ; le lien ouvre l'outil directement sur ce système.
- **Renommer** un système publié ne casse pas les liens déjà envoyés : les anciennes adresses restent valides
  et affichent le nouveau nom.
- Un système **non publié** se partage en fichier : *⋯ › Fichier JSON* ouvre le partage du téléphone avec le fichier
  du système (ou le télécharge sur ordinateur). L'éditeur qui le reçoit fait *⋯ › Importer un JSON* puis le publie.
- Les messageries gardent parfois quelques jours l'aperçu d'une adresse déjà partagée.
- *⋯ › Cette étape* et *Toutes les étapes* donnent des images PNG à envoyer.
