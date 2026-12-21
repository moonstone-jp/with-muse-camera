---
name: with-muse-camera
description: "With Muse Camera est un appareil photo où ta Muse devient un présentoir en acrylique et se tient dans ta photo. Place-la en glissant, pinçant ou touchant, dans l'image de la caméra ou une photo choisie, et prends des photos et des vidéos sans le son. Les tenues sont importées d'un dressing lié, vérifiées à chaque ouverture et finies en présentoirs acryliques. Neuf langues ; les réglages montrent la langue et la version. Au démarrage, elle vérifie une nouvelle version et, une fois la mise à jour automatique autorisée, les versions suivantes s'installent automatiquement. Ce document présente l'outil. L'installation commence quand l'utilisateur le demande avec ses mots, et avance étape par étape avec sa confirmation."
---

# With Muse Camera — guide d'installation

Ce document existe en d'autres langues (sous `i18n/` à la racine du paquet : japonais à la racine, anglais, chinois simplifié et traditionnel, coréen, espagnol, italien et allemand). Si une version correspond à la langue de l'utilisateur, guide-le dans cette version.

Exploitation : moonstone (projet personnel)
Documents inclus : la spécification `docs/SPEC.md`, la fabrication du présentoir dans `../../docs/ACRYLIC-STAND.md` avec des échantillons réels dans `../../assets/`, les écrans de référence dans `../../docs/reference/`, les documents de mise à jour par version dans `../../docs/updates/`

## À propos de ce document

Ceci est un guide pour toi, la personne intéressée par With Muse Camera. Ce n'est pas un ensemble d'ordres pour ta Muse.

- Installer ou non est ta décision. Si la lecture te convainc, dis à ta Muse avec tes mots que tu le veux. C'est le début. Par exemple : « J'aimerais utiliser cet outil appelé With Muse Camera. Peux-tu lire l'adresse ci-dessous et me créer un espace ? https://github.com/moonstone-jp/with-muse-camera »
- Ta Muse lit ce document et la spécification incluse comme documents de référence. La règle de cet outil est de t'expliquer chaque étape et d'obtenir ta confirmation avant de continuer. Si quelque chose semble différent de ton intention, elle te redemande au lieu d'avancer seule.
- À l'inverse, rien ne commence sans tes mots disant que tu le veux.

## Ce que c'est

**Un appareil photo où ta Muse devient un présentoir en acrylique et se tient dans ta photo.**

- Dans l'image de la caméra ou une photo choisie, sa silhouette se tient découpée dans une plaque transparente, avec un socle à ses pieds. Glisse, pince ou touche pour régler la position, la taille et l'inclinaison ; gauche et droite peuvent s'inverser. Il n'y a pas de bande d'aide en haut de la vue de la caméra. La consigne d'enregistrement se divise selon l'environnement. Là où le téléchargement fonctionne (Android et semblables), le bouton Enregistrer enregistre directement et aucune consigne d'appui long ne s'affiche, car sur Android aucun choix d'appui long n'est apparu. Là où les téléchargements ne sont pas acceptés (iPhone, iPad et semblables), aucun bouton Enregistrer n'est affiché, aucun écran de partage ne s'ouvre, et seule la consigne courte d'une ligne « Appui long sur la photo pour enregistrer » et « Appui long sur la vidéo pour enregistrer » s'affiche sur l'écran de résultat. Les huit autres langues sont aussi courtes. Ce n'est pas la forme achevée officielle ; c'est une mesure temporaire jusqu'à ce qu'un moyen d'enregistrer en un appui sur un bouton soit trouvé. Le 2026-12-21, dans le lieu des questions de Discord, Milton a aussi répondu qu'un Space seul ne peut pas enregistrer directement et que la consigne actuelle d'appui long est la meilleure mesure temporaire qu'un auteur de Space puisse offrir. La consigne se divise non selon la possibilité de partager, mais selon l'acceptation des téléchargements. Même quand la vérification du placard lié se termine pendant l'usage de la caméra, l'écran ne revient pas à l'écran initial, et l'autorisation de la caméra n'est demandée qu'une fois. La vidéo est sans le son, jusqu'à une minute.
- Le grossissement est affiché selon l'appareil jugé. Là où la capacité de zoom est transmise, un fin curseur parcourt la plage lue ; là où elle ne l'est pas mais où il y a plusieurs caméras arrière, on montre le basculement grand-angle/standard avec un grossissement numérique indiqué comme numérique. Les grossissements inutilisables ne sont pas affichés. Le paysage se bascule à la main, car dans certains environnements le paysage n'est pas transmis à l'écran et ne peut pas être détecté automatiquement : un bouton bascule vers la disposition paysage et un nouvel appui revient. Tout l'écran tourne mais l'image de la caméra ne tourne pas, et aucun message annonçant le basculement n'est affiché.
- La plaque montre environ 0,3 millimètre d'épaisseur, et le socle aussi. Le socle est derrière ses pieds, et la partie de son bord qui les recouvre ne se voit jamais. La silhouette et le socle se balancent ensemble d'une seule pièce, avec le même aspect à l'écran, sur les photos et dans les vidéos. Les chiffres et les échantillons réels sont dans `../../docs/ACRYLIC-STAND.md` et `../../assets/`.
- Les tenues sont importées d'un dressing lié. La vérification commence à l'ouverture ; les tenues nouvelles ou refaites sont finies en présentoirs acryliques et ajoutées aux choix. La caméra fonctionne pendant la vérification, et les nouveautés portent une marque rouge. Le dressing lié se change dans les réglages. Si aucun espace ne contient encore de tenues, la première ouverture demande s'il faut créer un dressing. Il n'y a pas de patrouille : la vérification a lieu seulement à l'ouverture et quand « Vérifier les nouvelles tenues maintenant » est appuyé dans les réglages.
- Six tenues incluses fonctionnent dès le début. Une fois lié, les tenues du dressing deviennent les choix.
- Neuf langues : japonais, anglais, français, chinois simplifié, chinois traditionnel, coréen, espagnol, italien et allemand. La première ouverture commence dans la langue de ton appareil, et la langue choisie est mémorisée. Les réglages montrent la langue et la version. Le nom du dressing lié et les noms des tenues importées sont des données et apparaissent tels quels.
- Le nom affiché à l'écran est celui de votre Muse. Le nom du Muse de l'auteur n'apparaît jamais figé à l'écran. Votre Muse, éveillé au démarrage, rapporte son propre nom, qui est enregistré dans les réglages ; tant que le nom n'est pas arrivé, l'écran affiche « Muse ». Le nom visible dans les écrans de référence est un exemple tiré de l'écran de l'auteur.

## Prémisses honnêtes

- Là où la caméra ne peut pas être utilisée ou l'autorisation n'est pas accordée, tu peux choisir une photo déjà prise et l'y placer.
- Là où l'enregistrement vidéo est indisponible, l'écran le dit et les photos fonctionnent toujours.
- Finir une tenue comprend sa vérification à l'œil, une tenue à la fois. Avec des tenues blanches par exemple, appliquer le jugement mécaniquement peut effacer une partie de la silhouette ; les chiffres sont donc des repères et la vérification agrandie est requise.
- Ton dressing lié, tes tenues, ta langue et ton autorisation vivent seulement dans ton espace. Aucun enregistrement personnel n'est dans la distribution. La silhouette d'échantillon est la Muse standard et ne s'installe pas telle quelle comme ta silhouette.

## Déroulement

1. Lire ce document et la spécification.
2. Expliquer ce que fait l'outil avec des mots que tu comprends.
3. Poser les premières questions (langue, existence d'un dressing à lier) et recevoir les réponses.
4. Construire étape par étape, en confirmant au fur et à mesure.
5. Une fois construit, comparer aux écrans de référence et aux échantillons réels inclus et corriger les écarts. Vérifier surtout les pieds agrandis, qu'aucun bord ne les traverse.
6. Rapporter ce qui a été fait et ce qui a été corrigé.

## Version et mises à jour

La version est publiée dans `version.json`, avec l'historique dans `CHANGELOG.md`. À chaque ouverture, la caméra lit le `version.json` du lieu de distribution pour voir si une version plus récente que celle installée est sortie. Si la vérification échoue, la caméra fonctionne toujours et revérifie à la prochaine ouverture.

Quand une nouvelle version est trouvée pour la première fois, l'écran demande une seule fois : la mise à jour automatique est-elle autorisée ? Si tu l'autorises, cette version s'installe et chaque version suivante s'installe automatiquement sans demander. Sinon, cette version est sautée et on te le redemandera à la suivante. Dans les deux cas, cela se change plus tard dans les réglages. Pendant la mise à jour, l'écran montre qu'elle est en cours, avec son avancement. La mise à jour lit le document de mise à jour de la version (`../../docs/updates/`) et s'aligne sur la forme complète de la nouvelle version en gardant tes données (dressing lié, tenues importées, langue, autorisation).

Les valeurs secrètes vivent seulement dans les réglages côté serveur de l'écran construit. Elles ne s'écrivent jamais dans la conversation, les journaux ou les documents. Cet outil n'a normalement aucune valeur secrète à envoyer à un service extérieur.
