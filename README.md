# Playbook Ultimate

Outil d'édition et de lecture des systèmes d'ultimate, hébergé sur GitHub Pages.
Les systèmes sont stockés dans le dépôt, un fichier par système :

```
index.html                 l'outil
plays/index.json           la liste des systèmes publiés (mise à jour automatiquement)
plays/attaque/*.json       un fichier par système d'attaque
plays/defense/*.json       un fichier par système de défense
```

## Mise en place (une seule fois)

1. **Créer le dépôt** sur github.com (bouton « New repository »), par exemple `playbook-ultimate`, en **Public**
   (GitHub Pages gratuit ne publie que les dépôts publics).
2. **Envoyer les fichiers** : « Add file › Upload files », glisser `index.html`, `README.md` et le dossier `plays`, puis « Commit changes ».
3. **Activer Pages** : *Settings › Pages › Build and deployment* : Source « Deploy from a branch », branche `main`, dossier `/ (root)`, « Save ».
   Le site sera disponible après une à deux minutes sur `https://<compte>.github.io/playbook-ultimate/`.

## Donner les droits de publication à un éditeur

Chaque éditeur a besoin d'un compte GitHub ayant accès en écriture au dépôt
(le propriétaire l'invite via *Settings › Collaborators*), puis :

1. Sur github.com : *photo de profil › Settings › Developer settings › Personal access tokens › Fine-grained tokens › Generate new token*.
2. **Repository access** : « Only select repositories », choisir uniquement `playbook-ultimate`.
   (Pour un dépôt d'un collaborateur invité, le « Resource owner » est le propriétaire du dépôt.)
3. **Permissions › Repository permissions › Contents** : « Read and write ». Rien d'autre.
4. Choisir une date d'expiration, générer, copier le jeton.
5. Dans l'outil : *⋯ › Paramètres de publication*, vérifier le dépôt (`compte/playbook-ultimate`), coller le jeton, « Vérifier et enregistrer ».

Le jeton reste dans le navigateur de l'éditeur ; il n'est jamais écrit dans le dépôt.
Pour le retirer : *Paramètres de publication › Oublier le jeton*. En cas de perte, le révoquer sur github.com.

## Utilisation

- **Joueurs** : ouvrent le lien du site. Les systèmes publiés se chargent automatiquement.
  Ils peuvent dessiner ou modifier pour eux, mais ces changements restent sur leur appareil.
- **Éditeurs** : modifient un système puis le publient avec le bouton **⤴** en haut (un point jaune signale des modifications non publiées),
  ou via *⋯ › Publier toutes les modifications*. Chaque publication crée un commit dans le dépôt ;
  l'équipe la voit après une à deux minutes (le temps que GitHub Pages redéploie).
- Dans la liste, **brouillon** = jamais publié, **modifié** = changements locaux non publiés.
  *⋯ › Revenir à la version publiée* annule ses changements locaux.
- **Supprimer le système** (éditeur) le retire du site pour toute l'équipe.
- Si un autre éditeur a republié le même système entre-temps, l'outil demande confirmation avant d'écraser sa version.
- Tout l'historique est dans l'onglet *Commits* du dépôt : on peut y retrouver ou restaurer une ancienne version.
