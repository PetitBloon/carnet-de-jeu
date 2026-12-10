# Le carnet de jeu — notes pour Claude

Outil d'édition et de lecture de systèmes d'ultimate frisbee pour une équipe.
Le [README.md](README.md) s'adresse aux utilisateurs (mise en place, jetons, publication) ; ce fichier décrit
les conventions et les décisions à respecter quand on modifie le code.

## Principes

- **Mobile d'abord** : usage principal sur téléphone (~375 px de large), en **portrait, attaque vers le haut**.
  Toujours vérifier un changement en 375×812 avant le desktop.
- **Un seul fichier** : tout l'outil est dans `index.html` (HTML, CSS, JS vanilla, SVG). Pas de dépendance,
  pas de build, pas de framework. Garder ce principe sauf demande explicite.
- **Nom de l'outil : « Le carnet de jeu »** (`APP_NAME`), neutre : l'outil sert à plusieurs équipes. Logo = carnet jaune
  à spirale et crayon bleu (`icon.svg`, validé par l'utilisateur ; ne pas le modifier sans demande). Fichiers d'icônes à
  côté d'`index.html` : `icon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` (logo sur le vert du fond),
  `og-image.png` (aperçu des liens : logo centré et nom dessous, pour survivre au recadrage carré des messageries ;
  adresse absolue dans les balises `og:`), `manifest.webmanifest` (écran d'accueil).
  **Pas de phrase de description** (meta description, og:description, manifeste, image) : choix de l'utilisateur.
  Logo et nom en haut du menu ☰, dans le titre de l'onglet (`nom du système · Le carnet de jeu`) et dans un coin des PNG
  (`drawBrand`). Ces images sont les seuls fichiers hors d'`index.html` ; le code reste dans un seul fichier.
- **Accueil** (`#home`, `showHome` / `hideHome` / `renderHome`) : ouvrir le site sans lien de système affiche l'accueil
  (logo, phrase d'explication validée par l'utilisateur : « Les systèmes et tactiques de jeu de l'équipe, animés étape
  par étape. Choisissez-en un pour le revoir. », systèmes par catégorie, « Comment ça marche », liens Créer /
  Paramètres de publication). Un lien de système (page de partage, `#nom`, `#p=…`) ouvre directement le système ;
  le logo en haut du menu ☰ (`#btnHome`) ramène à l'accueil. « Paramètres de publication » (`#homePub`) s'ouvre par-dessus l'accueil sans ouvrir de
  système (le fond `.backdrop`, z-index 26, passe au-dessus de `#home`, 25). Tuiles « + Nouvelle attaque / défense » au bout de chaque catégorie pour tout le monde
  (`createPlay(cat)`) ; sans jeton, une note explique que le système reste sur l'appareil et qu'il faut envoyer son lien
  à un éditeur en fichier JSON pour le publier (`#homeNote`). Badges « Non publié » / « Modifié » dans la liste (`.home-state`), et
  « · non publié » dans l'en-tête aussi en spectateur. Toute action qui ouvre un système depuis l'accueil (liste
  latérale, + Nouveau, import, lien) appelle `hideHome()` ; `selectPlay` seul ne ferme pas l'accueil (la synchronisation l'appelle). La phrase de l'accueil n'est pas une « description »
  au sens des aperçus de liens (qui restent sans description).
- **Interface en français**, vocabulaire d'ultimate francophone (ouvert / fermé, coup droit / revers, en-but, stack…).
  On dit « système » dans l'interface (pas « tactique », décision de l'utilisateur).
- Deux modes : **spectateur** (lecture seule, légende) et **édition** (tout). Toute nouvelle commande d'édition
  doit être masquée en mode spectateur (`body.view`).
  Choix par l'interrupteur `[👁 | ✎]` de l'en-tête (`#modeTg`, moitié allumée = mode actuel) ; préférence `modePref`,
  mode réellement affiché calculé par `applyMode()` au début de `renderAll`.
- **Droits** : éditeur = appareil avec jeton (`isEditor`). Sans jeton, un système publié (`play.pub`) est en
  **lecture seule** (`isLocked`) : toujours en spectateur, cadenas 🔒 à la place de l'interrupteur, avec
  « Dupliquer pour modifier » (`duplicateToEdit`, copie locale « (copie) ») et « Créer un nouveau système ».
  Les systèmes créés sur l'appareil restent modifiables. Des modifications locales d'un système publié faites
  sans jeton sont gardées en copie à la synchronisation, et le système reprend sa version publiée.
  C'est un garde-fou d'interface, pas une sécurité : seul le jeton permet de publier.
- **Spectateur : le terrain ne change jamais de taille** d'une étape à l'autre. La légende est derrière le bouton « i »
  (en surimpression, ouverte seule une fois au premier passage) ; la consigne a une hauteur fixe de 3 lignes
  (« ▾ suite » l'ouvre par-dessus le terrain) ; à la fourche, les pastilles prennent 2 de ces lignes.
  Ne rien ajouter sous le terrain en mode spectateur qui ferait varier sa hauteur.
- Gestes spectateur sur le terrain : toucher n'importe où = lecture / pause, balayer = étape suivante / précédente
  (sans animation). La barre ‹ ▶ › reste sous le terrain. Essayés puis abandonnés : zones gauche / centre / droite
  sur le terrain, boutons sur les côtés (pas intuitifs).
- **Inverser la force** (spectateur seulement) : pastille ⇋ à gauche du « i » sur le terrain (`#btnFlip`, jaune avec
  « Force inversée » quand c'est actif) et interrupteur dans ⋯ › Affichage (`#flipForce`). Affichage seulement : le terrain
  est dessiné en miroir gauche ↔ droite (`flipView`, `mirrored()`, inclus dans `worldTransform` ; `upright()` garde les
  textes lisibles, y compris EN-BUT ; la flèche de « ouvert » suit le côté à l'écran). Rien n'est enregistré ni marqué
  « Modifié » ; les consignes ne sont pas réécrites (décision de l'utilisateur : elles ne parlent que d'ouvert / fermé).
  Non mémorisé : revient à la normale à l'ouverture d'un autre système (`selectPlay`) ; sans effet en édition.
  Les PNG suivent l'affichage et portent « · force inversée ». Nommé ainsi pour ne pas confondre avec l'option
  « Miroir » du système « Handler de soutien dans l'ouvert ».
- En pause au milieu d'un mouvement : ‹ revient au début du mouvement, › va à sa fin.
- La pause fige l'animation sur place (`paused`, `animT`) et la lecture reprend au même moment.

## Modèle de données

```
play   = { id, name, category: 'Attaque'|'Défense', force, pieces, steps, options?, frame?, author?, pub? }
piece  = { id, type: 'o'|'d'|'disc'|'cone', label }
step   = { note, pos: { [pieceId]: [x, y] }, bend?, curves?, force?, on?, off?, read? }
option = { read, act, steps }   // « Si… » / « → action », étapes propres à l'option
```

- **Fourche (options)** : au plus une par système, toujours sur la **dernière étape** de `play.steps` (le tronc) ;
  2 à 3 options (A, B, C), qui ne se rejoignent jamais. **Jamais sur l'étape 1** (demande de l'utilisateur) : « Créer une
  fourche » depuis l'étape 1 la place sur l'étape 2 (créée à partir de l'étape 1 si le système n'en a qu'une) ;
  avec une fourche, le tronc garde au moins 2 étapes (`canDeleteStep` / `deleteStep`). `branch` = option choisie, `path()` = tronc + étapes de l'option.
  Lire et écrire les étapes via `path()` / `stepsOf(p)`, jamais `play.steps` seul. Étapes affichées « 3A », « 4B » (`stepLabel`).
  Avant la fourche, seules les passes du tronc sont tracées. En lecture avec une option choisie, arrêt d'environ 1,5 s
  sur la fourche (`holdFork`) : toutes les options, celle choisie en avant, puis la suite de l'option.
  Spectateur, sur la fourche : pas d'encart de détail. Toucher une pastille d'option la met en avant (`pinnedOpt`), son
  texte complet remplace la consigne (`#note.optnote`, couleur de l'option) et la pastille affiche ▶ ; un second toucher,
  ▶ ou un toucher sur le terrain joue l'option depuis la fourche (`playOption`). Les pastilles A / B de la barre d'étapes
  jouent aussi l'option. En édition : encart de détail (Si… / → action, Éditer, 🗑) et saut direct (`chooseOption`).
- **Joueurs estompés** : `autoActive` (règle automatique), corrigée par `step.on` / `step.off` ; `step.read` = joueurs
  « à lire » (halo orange, jamais estompés). Sur la fourche, règle propre : `forkActors`.
  L'aperçu de la fourche montre pour chaque option sa première étape où quelqu'un bouge (`previewIdx`).

- `posAt(s, id)` : position d'une pièce à l'étape s, avec repli sur les étapes précédentes puis suivantes.
- `step.bend` : courbure de la passe qui **arrive** à cette étape (décalage perpendiculaire en mètres, courbe de Bézier quadratique).
- `step.curves` : même chose pour les courses des joueurs, `{ [pieceId]: décalage }` sur l'étape d'arrivée de la course
  (`curveOf` / `setCurve`, `bendOf` pour le disque comme pour un joueur). Absent = course droite ; la clé disparaît
  quand la course redevient droite (les hash des systèmes non touchés ne changent pas). Suivie par l'animation
  (`interp`), la dernière course fléchée, le tracé complet (`drawPaths`, partie en cours comprise) et les courses des options.
- `step.force` : surcharge de la force à partir de cette étape (`forceAt` remonte jusqu'à la dernière définie, sinon `play.force`).
- `author` (facultatif) : auteur du système. Affiché **seulement sur l'écran du système**, sous son nom (`#catLabel`,
  « Attaque · par Ben ») ; jamais sur l'accueil, la liste ou les menus (décision de l'utilisateur). Saisi en édition dans
  ⋯ › Système (`#author`) ; l'appareil retient le dernier nom (`ultiPlaybook.author`, `myAuthor`) et le met sur les
  systèmes qu'il crée. `hashPlay` ne l'inclut que s'il est défini. À la synchronisation, un brouillon identique au
  système publié à l'auteur près est remplacé par la version publiée (cas d'un auteur ajouté à la publication).
- `pub` : métadonnées de publication locales (chemin, hash) ; retirées par `publicPlay` avant envoi.
- **Le format des fichiers `plays/**/*.json` est publié** : toute évolution doit rester rétrocompatible
  (les anciens fichiers doivent toujours se charger).

## Repères du terrain

- x = longueur (0 → 100 m, l'attaque va vers x = 100), y = largeur (0 → 37 m), en-buts de 18 m (`EZ`).
- **Affichage rogné** : seuls les 8 premiers mètres de chaque en-but sont affichés (`EZV`, bande visible `X0`–`X1`),
  pour agrandir le terrain sur téléphone. Le modèle garde les vraies coordonnées ; le glissement est borné à la bande visible.
- **Cadrage** (`play.frame`, facultatif, enregistré avec le système) : absent = terrain entier ; `'top'` = moitié avec
  l'en-but d'attaque en haut, `'bottom'` = moitié avec l'en-but du bas. La bande affichée est `[VX0, VX1]`
  (calculée par `layoutField`, appelé dans `renderAll`) : aussi zoomée que la largeur le permet, au moins `HALF_MIN` m de long.
  Réglage « Cadrage du terrain » dans ⋯ (édition) ; les mentions ouvert / fermé se placent en bas de la bande visible.
  Les stacks s'adaptent au cadrage (`fitFormation`) : en `'top'`, la formation glisse vers l'en-but d'attaque
  (dernier joueur ~5 m avant la ligne) ; dans tous les cas elle est ramenée dans la bande visible.
  Changer de cadrage ne déplace pas les joueurs déjà placés : un message signale ceux qui sortent du cadre.
- Le portrait est obtenu par une rotation du groupe « monde » (`matrix(0 -1 1 0 0 W)`) ;
  les textes et plots sont redressés avec `upright()`.
- **Droite de l'écran = +y.** Côté ouvert : coup droit = +1 (droite), revers = −1 (gauche).

## Règles d'ultimate déjà actées (ne pas changer sans demande)

- **Homme à homme** : le marqueur se place côté **fermé** (`markerSpot`), les autres défenseurs côté **ouvert** (`denySpot`) pour empêcher les passes dans l'ouvert.
- **Réception** : le disque attrapé reste du côté d'où il arrive (`catchSpot`), jamais dans la main qui lance (sinon trajectoire en crochet).
  L'éditeur peut le passer de l'autre côté du joueur en touchant à nouveau le disque déjà sélectionné (`flipDisc`) ;
  les étapes suivantes où le disque n'a pas bougé suivent.
- **Force** : demi-terrain fermé légèrement teinté (à la première étape seulement, `forceMaskAt`) + ligne de séparation qui suivent le lanceur ;
  mentions « ouvert / fermé » **fixes au-dessus de l'en-but du bas** (pas sur le jeu). Toucher une mention inverse la force.
- Lanceurs supposés **droitiers**.
- Panneau Formation : les 2 stacks (vertical, horizontal ; side stack retiré à la demande) placent l'attaque **et** sa défense homme à homme
  selon la force de l'étape (`data-man` : `FORMATIONS[stack]` puis `FORMATIONS.man`). « Défense seule » :
  « Replacer l'homme à homme » et « Zone 3-3-1 ».
- **Nouveau système** (`btnNew`) : en catégorie Attaque, cadrage « en-but en haut » (`frame: 'top'`), vertical stack
  près de l'en-but et sa défense homme à homme (appliqués une fois le système affiché, pour que `fitFormation`
  connaisse la bande visible). En Défense, attaque seule en vertical stack, terrain entier (`makePlay`).
- Après un changement de force, « Replacer l'homme à homme » doit être réappliqué (limite connue).

## Visuel

- Palette **« Feutre marine »** sur fond blanc, centralisée dans l'objet `T` : passer par `T`, pas de couleur en dur.
- Attaque bleu marine plein ; **défense en rouge « vide »** (fond blanc, contour rouge) : choix délibéré de l'utilisateur.
- Affichage discret : éviter tout élément qui gêne la lecture de la tactique.
- Marge blanche autour du terrain : `PAD` = 1,8 m (réduite depuis 3 m pour agrandir le terrain).
- Barre d'étapes : étape en cours remplie en jaune (`--acc`), étapes déjà vues en jaune atténué (`--acc-soft`).
- Pas de pastilles sur le terrain : le compteur d'étapes (`#badge`) n'apparaît qu'en pause ou quand la barre est dense
  (`body.dense-steps`, plus de 10 étapes) ; la direction (`#dirBadge`) est masquée, les mentions ouvert / fermé la donnent.
- Sur ordinateur, consigne et barre d'étapes prennent la largeur du terrain (`--colw`, `fitColumn`, au moins 460 px).
- Nom du système : en spectateur, `#nameView` (texte, deux lignes au plus) remplace le champ `#name`, qui reste pour l'édition.
  Les noms de l'accueil passent aussi sur deux lignes.
- Icônes au trait (`.ic`) aussi dans « Partager » et pour « Dupliquer pour modifier » / « Créer un nouveau système » ;
  le panneau Formation garde ses symboles.
- Accueil : sans jeton, les catégories vides sont masquées (un carnet entièrement vide garde une ligne « Aucun système »).
  Système à options : « 2 étapes · ⑂ 2 options » en gris comme les autres lignes (plus de pastille jaune, jugée trop voyante).
- Vitesse (`#btnSpeed`) : petite pastille collée à gauche de ‹ ▶ ›.
- « Comment ça marche » (accueil, `#homeHow`, `<details>`) : six cartes avec icône jaune au trait (Toucher, Balayer,
  Fourche, Légende, Vitesse, Partager), textes courts validés par l'utilisateur ; mêmes cartes sur ordinateur
  (pas de variante Cliquer / Clavier, choix de l'utilisateur). Ouvert tant qu'aucun système n'a été ouvert depuis
  l'accueil, replié ensuite (`hideHome` note `ultiPlaybook.howSeen`). L'astuce « écran d'accueil » (`.home-tip`)
  n'apparaît que sur téléphone, hors appli installée.

## Interaction

- Sélection par **distance** (`pickPiece`, `REACH`) avec **priorité au disque** ; pas de hit-test DOM.
- La poignée de courbure (losange jaune, `handlePoint`) apparaît en édition quand le disque seul ou un joueur seul est
  sélectionné et que sa passe / course arrivant à l'étape fait ≥ 5 m (et que passes / courses sont affichées). Glisser = courber,
  toucher = redresser.
- Multi-sélection : ensemble `sel`, rectangle tracé sur une zone vide (lasso) ou Maj / Ctrl + clic ; déplacement de groupe borné au terrain. Le bouton « Multi » a été retiré (demande de l'utilisateur).
- Affichage : « Courses des joueurs » (`showTrails`, dernière course fléchée, à l'arrêt) et « Tracé complet des joueurs »
  (`showPaths`, `drawPaths`, désactivé par défaut, mémorisé dans `.paths`) : chemin de chaque joueur depuis la première
  étape jusqu'à sa position actuelle, y compris pendant l'animation ; masqué comme les courses sur la fourche en spectateur.
- **Menu ⋯** (`#sheetMore`) : en édition, deux onglets (`#moreTabs`, `setMoreTab`) « Système » (ouvert par défaut à
  chaque ouverture : catégorie, cadrage, force, publication, modifier en tuiles, carnet Exporter / Importer en JSON)
  et « Affichage » (lecture, affichage, partager). En spectateur, pas d'onglets : la partie « Affichage » seule, plus
  « Dupliquer pour modifier » sur un système de l'équipe (`#lockNote`). Pas de choix du mode ni de « Publier ce
  système » dans le menu (interrupteur et ⤴ de l'en-tête), pas de vitesse (bouton à côté de la lecture).
  Icônes au trait en SVG (`.ic`, couleur du texte) pour les actions d'édition. Lignes de 44 px.
- Forces proposées : coup droit, revers, milieu, aucune. « Ligne » a été retirée de l'interface (inutilisée) mais
  reste comprise dans les données (`FORCES`, `openSideOf`) pour les anciens fichiers.
- **Supprimer une étape** : en édition, la pastille de l'étape en cours porte une croix × (`.chip-x`, pastille élargie
  `.chip.del`), absente quand l'étape est la seule du tronc ou de son option (`canDeleteStep`). La croix comme
  ⋯ › « Supprimer l'étape » demandent toujours confirmation (`confirm` avec le numéro et le début de la consigne,
  demande de l'utilisateur) ; ↶ annule ensuite.
- Toute modification passe par `mutate(fn)` (pile d'annulation + sauvegarde + rendu). `doUndo` retire aussi les clés
  ajoutées depuis l'instantané (fourche, cadrage, auteur…).
- **Animation incrémentale** : la première image d'un mouvement est dessinée en entier par `renderField`, qui garde
  ses groupes dans `moveCache` ; les images suivantes (`moveFrame`, appelé par `drawFrame`) ne font que déplacer les
  pièces et redessiner ce qui dépend des positions (force, tracé complet, halos « à lire »). Tout nouvel élément du
  terrain qui bouge pendant un mouvement doit être ajouté à `moveFrame`, sinon il reste figé jusqu'au mouvement
  suivant. `renderAll` et tout appel à `renderField` vident le cache (le rendu complet reprend la main).
- **Accueil** : tant que `#home` est affiché, `renderField` ne dessine rien ; `hideHome` → `renderAll` dessine le terrain.

## Stockage et publication

- Clés localStorage : `ultiPlaybook.v1` (bibliothèque), `.speed`, `.gh` (dépôt + jeton), `.mode`, `.legend`, `.paths`, `.howSeen`, `.author` (`.maskAll` n'est plus lu : l'option « Masque du côté fermé » a été retirée).
  Les accès sont toujours dans un `try/catch` (localStorage indisponible dans certains aperçus).
- Publication : GitHub Pages, dépôt `PetitBloon/carnet-de-jeu` (branche `main`), site https://petitbloon.github.io/carnet-de-jeu/
  (dépôt renommé depuis `playbook-ultimate` le 7 décembre 2026 : les liens vers l'ancienne adresse ne marchent plus).
  Sur `<compte>.github.io/<dépôt>/`, le dépôt noté dans les paramètres de publication suit automatiquement le nom
  du site (renommage) ; `siteUrl()` prend l'adresse de la page quand on publie depuis le site.
  Un fichier JSON par système dans `plays/attaque/` ou `plays/defense/`, listés dans `plays/index.json`.
  Le bouton Publier committe via l'API GitHub avec un jeton fine-grained gardé dans le navigateur de l'éditeur.
- Synchronisation : un brouillon local dont l'id est publié avec un contenu identique (`hashPlay`) devient le système
  publié (cas d'un système ajouté au dépôt avec git depuis un export) ; un brouillon différent n'est pas touché.
  `hashPlay` inclut `frame` seulement s'il est défini (les hash des systèmes déjà publiés ne changent pas).
- **Le jeton ne doit jamais être écrit dans le dépôt, un fichier ou un log.**
- Le dossier local est un clone du dépôt (branche `main`) : committer et pousser avec git
  (identifiants GitHub déjà enregistrés sur la machine, `gh` non installé).
  Les éditeurs publient aussi depuis l'outil : faire `git pull` avant de modifier `plays/`.
- **Pages de partage** : chaque système publié a une page `s/<nom>/index.html` (`sharePage`, chemin `shareDir`, noté
  `share` dans `plays/index.json` et dans `pub`) dont le titre est le nom du système (carte des messageries) et qui
  redirige vers l'outil sur `#<id>`. Le bouton Publier la crée / la renomme / la supprime avec le système ; « Copier le
  lien » donne cette adresse. Attention : `</script>` dans le modèle doit rester échappé (`<\/script>`), sinon il ferme
  le script de l'outil. **Renommage** : les anciennes pages restent comme alias (`aliases` dans l'index et dans `pub`,
  `sharePaths`), réécrites avec le nouveau nom à chaque publication ; les liens déjà envoyés continuent de marcher.
  Retirer un système supprime toutes ses pages. Un nouveau système dont le nom tombe sur l'alias d'un autre reçoit
  un chemin suffixé par son id.
- `404.html` : servie par GitHub Pages pour toute adresse manquante. Elle retrouve la racine du site (`/<dépôt>/` sur
  `*.github.io`) et ouvre l'outil ; une adresse `s/<nom>/` inconnue devient `#<nom>` (l'outil cherche aussi par alias).
- Export de la bibliothèque : `carnet-de-jeu.json`. Les clés localStorage gardent le préfixe `ultiPlaybook` (ne pas
  les renommer : les données des utilisateurs seraient perdues).
- Une seule équipe pour l'instant (décision de l'utilisateur) : pas de tri par équipe.
- **Liens en `#`** (anciens, ou système sans page de partage) : lien court au nom du système (`#recentrage-1-fake-puis-around`, `slugify(name)`),
  qui ouvre le système de l'équipe (recherche par nom, puis nom de fichier, puis id : `findLinked`), en attendant
  la synchronisation si besoin (`pendingLink`). Brouillon : le partage donne un **fichier JSON** du seul système
  (`sharePlayFile`, menu de partage du téléphone ou téléchargement ; tuile « Fichier JSON » au lieu de « Lien »), car un
  lien `#p=…` (2 à 3 000 caractères) ne passe pas dans les messageries. Les anciens liens `#p=…` restent lus. Les liens marchent aussi site déjà ouvert (`hashchange`).
  Un ancien nom est retrouvé par les alias de pages de partage (`findLinked`).
- `tactiques-prioritaires.json` (ancien format, à importer via l'outil) reste local et n'est pas committé.

## Pièges connus

- Le système d'exemple (`samplePlay`) est construit avant la déclaration de certaines `const` :
  utiliser des fonctions déclarées (hoistées, comme `catchSpot`) ou des valeurs en dur, sinon erreur TDZ.
- Ne pas indiquer Claude comme auteur dans les commits : committer en tant que **PetitBloon**
  (`git config user.name PetitBloon`, `user.email PetitBloon@users.noreply.github.com`), sans ligne Co-Authored-By.
- **Demander la validation de l'utilisateur avant chaque commit** (montrer ce qui a changé et les tests, puis attendre son accord).

## Vérification

- Tester dans le navigateur intégré en **375×812** puis en desktop, et contrôler la console (aucune erreur).
- Pour simuler des gestes, déclencher des `PointerEvent` en JS plutôt que des clics à l'écran
  (les clics de l'utilisateur dans le panneau perturbent les tests).
- Penser à vérifier les deux modes (spectateur / édition) et un système avec plusieurs étapes.
