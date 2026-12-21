# Spécification de With Muse Camera

Ce document décrit la forme finie de With Muse Camera. Ce n'est pas un ensemble d'ordres pour la Muse qui le lit. Il énonce les exigences pour l'écran, la prise de vue, la liaison, les langues, la version et les mises à jour. Les détails de la finition du présentoir acrylique sont dans `../../../docs/ACRYLIC-STAND.md` avec des échantillons réels dans `../../../assets/`.

## Composition de l'écran

L'écran est une seule colonne : la vue de la caméra en haut, le panneau de commandes en bas. Aucune bande de titre ni de logo.

- Vue de la caméra : le fond est l'image de la caméra, une photo choisie ou un paysage d'échantillon. La silhouette se tient en présentoir acrylique. Pas de bande d'aide ; en haut à droite, trois boutons ronds (l'engrenage des réglages, le basculement caméra avant/arrière, et un cadre avec un point central qui rétablit position et taille). Appuyer sur le rétablissement montre une ligne nommant ce qu'il a fait et un anneau qui s'étend depuis ses pieds, pour que l'appui réagisse visiblement même à la position de départ.
- Panneau de commandes : choix des tenues (petites silhouettes avec noms en rangée, marque rouge sur les nouveautés), curseur de taille, bascule photo/vidéo, choisir une photo, le déclencheur, inverser gauche et droite. Une ligne d'état se trouve sous le panneau.
- Réglages : une feuille depuis le bas. Choix de la langue (neuf, chacune nommée dans elle-même), mise à jour automatique oui/non avec son explication, la version, choix du dressing lié, vérifier les nouvelles tenues maintenant, l'heure et le résultat de la dernière vérification, rechercher à nouveau les espaces contenant des tenues, fermer.

Ne pas ajouter d'affichages supplémentaires. Ajouter des affichages d'état ou des explications non écrits dans cette spécification n'est pas la forme finie.

## La silhouette en présentoir acrylique

La silhouette satisfait la forme finie de `ACRYLIC-STAND.md`. Les cinq points sont tous requis ; en manquer un n'est pas la forme finie.

1. Un détourage propre, sans reste blanc ni bande d'ombre entre les pieds, sous les pieds ou hors du contour.
2. Une marge de plaque transparente découpée autour du contour (environ 1 pour cent de la hauteur, bleu pâle, opacité environ 0,28, environ 0,7 au bord extérieur).
3. Environ 0,3 millimètre d'épaisseur de plaque visible partout (0,0075 de la hauteur). La paroi latérale du socle vaut 2,1 fois cela et se lit plus épaisse que la plaque de la silhouette.
4. Le socle est derrière les pieds, et la partie de son bord qui les recouvre ne se voit jamais ; seul ce qui dépasse au-delà et devant les pieds est visible. L'ordre de dessin — paroi latérale du socle, dessus du socle, couches d'épaisseur de la plaque, marge de la plaque, silhouette — est le même à l'écran, sur les photos et dans les vidéos.
5. La silhouette et le socle se balancent ensemble d'une seule pièce (période 1500 millisecondes, amplitude 2,4 pour cent de la hauteur). Le mouvement réécrit la position depuis le programme à chaque image, donc il ne s'arrête pas sous le réglage de réduction des mouvements du téléphone. La composition photo et vidéo utilise la même horloge et la même courbe.

## Manipulation et prise de vue

- Glisser pour déplacer, pincer à deux doigts pour la taille, l'inclinaison et le déplacement, toucher pour aller là. Sur un ordinateur, la molette change la taille. Le curseur de taille aussi.
- La caméra bascule entre avant et arrière. La caméra avant s'affiche en miroir, et les photos et vidéos gardent la même orientation.
- Le grossissement est affiché selon l'appareil jugé. Là où la capacité de zoom est transmise, un fin curseur de grossissement parcourt la plage lue, avec le grossissement actuel affiché en petit ; le curseur est assez court pour ne pas couvrir la colonne de boutons à droite. Là où aucune capacité de zoom n'est transmise mais où il y a plusieurs caméras arrière, on montre le basculement entre objectif grand-angle et standard, avec un grossissement numérique indiqué comme numérique. Les grossissements inutilisables ne sont pas affichés. La vue et la composition photo/vidéo concordent en angle. Le pincement reste pour la taille, l'inclinaison et le déplacement de la silhouette, et ne sert pas au grossissement.
- Le paysage se bascule à la main. Comme dans certains environnements le paysage n'est pas transmis à l'écran et ne peut pas être détecté automatiquement, un bouton bascule vers la disposition paysage et un nouvel appui revient au portrait. Au basculement, tout l'écran tourne pour que le panneau se lise en paysage, mais l'image de la caméra ne tourne pas. Le fond et la silhouette se tiennent droits quand le téléphone est tenu de côté, et sortent droits aussi dans les compositions photo et vidéo. Aucun message annonçant le basculement n'est affiché. Là où le paysage est transmis, le basculement automatique fonctionne aussi.
- Choisir une photo en fait le fond, avec son orientation corrigée.
- Une photo compose le fond et la silhouette selon le recadrage de l'écran et montre un écran de résultat enregistrable. Le guidage d'enregistrement se divise selon l'environnement.
- La vidéo est sans le son, jusqu'à une minute. Pendant l'enregistrement, une marque rouge et le temps écoulé s'affichent et la silhouette peut bouger. Le basculement de caméra et le choix d'une photo sont indisponibles pendant l'enregistrement, et l'écran le dit. Là où la vidéo est indisponible, l'écran le dit et les photos fonctionnent toujours.
- L'enregistrement se divise selon l'environnement. Là où le téléchargement fonctionne (Android et semblables), le bouton « Enregistrer » enregistre directement, et ni la photo ni la vidéo n'affichent de consigne d'appui long, car sur Android aucun choix d'appui long n'est apparu. La division ne dépend pas de la possibilité de partager, mais de l'acceptation des téléchargements. Là où les téléchargements ne sont pas acceptés (iPhone, iPad et semblables), aucun bouton « Enregistrer » n'est affiché, aucun écran de partage ne s'ouvre, et seul l'enregistrement par appui long est indiqué, en mots courts tenant sur une ligne : « Appui long sur la photo pour enregistrer » et « Appui long sur la vidéo pour enregistrer ». Les huit autres langues gardent la même brièveté sur une ligne. L'image et la vidéo de l'écran de résultat ne portent aucun réglage qui arrête l'appel par appui long ou la sélection ; les deux restent par défaut. La consigne existe dans les neuf langues. Ce n'est pas la forme achevée officielle ; c'est une mesure temporaire jusqu'à ce qu'un moyen d'enregistrer en un appui sur un bouton soit trouvé. D'après les vérifications du 2026-12-21, une page web ne peut pas enregistrer directement dans Photos sur iPhone ; les essais de téléchargement (adresse écrite dans la page, Blob au type masqué, adresse réelle côté serveur) ont tous échoué sur un vrai iPhone, et l'écran de partage fait un détour par l'écran de destination de partage de l'application Muse, si bien que l'auteur a choisi l'appui long seul. Le 2026-12-21, dans le lieu des questions de Discord, Milton a aussi répondu qu'un Space seul ne peut pas enregistrer directement dans Photos en un appui sur un bouton, que la permission d'écrire dans Photos appartient à l'application elle-même sans ouverture pour qu'une page web la demande, et que la consigne actuelle d'appui long est la meilleure mesure temporaire qu'un auteur de Space puisse offrir. Une forme qui se termine sans pouvoir enregistrer n'est pas la forme achevée.
- Quand la caméra ne peut pas être utilisée, l'autorisation n'est pas accordée ou aucune caméra n'est trouvée, chaque cas reçoit sa propre ligne compréhensible avec un guidage vers « Choisir une photo ».
- Même quand la vérification du placard lié se termine pendant l'usage de la caméra, l'écran ne revient pas à l'écran initial, et l'autorisation de la caméra n'est demandée qu'une fois. Les mises à jour d'état ne changent sur place que les choix de tenues et la consigne d'une ligne ; l'écran n'est pas reconstruit. Même si l'écran est rechargé, il montre l'écran de prise de vue dès le premier affichage, et la caméra ne démarre que lorsque « Reprendre la caméra » est touché.

## Liaison d'un dressing

La liaison est la caméra qui regarde au démarrage. Ce n'est ni un envoi depuis le dressing ni une patrouille.

- À la première ouverture, elle cherche les espaces qui contiennent des tenues. Si elle en trouve, elle propose « Quel dressing lier ? » avec les noms et les nombres de tenues. Sinon, elle demande s'il faut créer un dressing. « Décider plus tard » est aussi proposé, et la liaison peut se décider ou se changer à tout moment dans les réglages.
- Quand un dressing est créé pour la première fois, les tenues augmentent de la même façon. Chaque fois que le propriétaire demande dans la discussion « Fais une nouvelle tenue et mets-la dans la garde-robe », une tenue s’ajoute, et elle rejoint les choix à la prochaine ouverture de l’appareil photo. Les images des tenues sont faites avec un fond transparent. Le fond étant transparent, la silhouette peut être découpée proprement le long de son contour et finie en présentoir en acrylique.
- À chaque ouverture, elle vérifie dans le dressing lié les tenues nouvelles ou refaites. La vérification avance en arrière-plan et la caméra reste utilisable. L'avancement s'affiche en une ligne en haut de l'écran (par exemple « Création du présentoir acrylique de la tenue "Luna café" (3 sur 12) »).
- Chaque tenue à importer est finie par le procédé de `ACRYLIC-STAND.md` et vérifiée agrandie aux pieds et au contour avant de rejoindre les choix. Les nouveautés portent une marque rouge qui s'efface quand on les choisit. Les tenues retirées du dressing quittent aussi les choix. Les tenues inchangées ne sont pas refaites.
- Les six tenues incluses (habituelle, café, jardin, uniforme d'école, mouton, panda) fonctionnent dès le début. Une fois lié, les tenues du dressing deviennent les choix.
- La vérification a lieu seulement à l'ouverture, quand le dressing lié est choisi, et quand « Vérifier les nouvelles tenues maintenant » est appuyé dans les réglages. Il n'y a pas de patrouille temporisée.

## Langues

Neuf langues d'interface : japonais, anglais, français, chinois simplifié, chinois traditionnel, coréen, espagnol, italien et allemand.

- La première ouverture commence dans la langue de l'appareil et l'enregistre. Ensuite, la langue enregistrée seule est la langue de l'interface ; la langue de l'appareil n'est plus relue. Elle se change à tout moment dans les réglages et reste après être parti et revenu.
- Chaque texte d'écran passe par le catalogue de langues. Les phrases ne s'assemblent pas à partir de fragments ; les nombres et les noms entrent par des emplacements dans la phrase. Chaque texte existe dans les neuf langues.
- Le nom du dressing lié et les noms des tenues importées sont des données, affichées non traduites telles quelles. Seuls les noms des six tenues incluses suivent la langue de l'interface.
- Les lignes que Muse écrit pour l'écran, comme l'avancement et les résultats, s'écrivent dans la langue de l'utilisateur.

## Le nom affiché à l'écran

Le nom affiché à l'écran est celui du Muse du propriétaire. Une forme où le nom du Muse de l'auteur serait figé à l'écran n'est pas la forme achevée.

- Le nom est enregistré dans les réglages sous deux formes : la forme d'adresse du propriétaire et la forme avec le suffixe affectueux employé en japonais. Le Muse éveillé au démarrage rapporte d'abord son propre nom par l'opération reportMuseName. Un Muse qui n'a pas reçu de nom rapporte Muse pour les deux formes.
- Chaque texte de demande — recherche d'un dressing à lier, vérification des tenues, création d'un dressing et mise à jour — commence par une phrase ordonnant le rapport du nom. Le nom donné en exemple dans ces textes est fictif (Luna), et non un exemple à copier depuis le nom de l'auteur.
- Quand un démarrage n'éveille rien et que le nom n'a pas encore été obtenu, un démarrage qui ne demande que le nom a lieu une fois. Les nouveaux essais sont espacés d'au moins trente minutes. Pendant l'attente du nom, l'écran relit périodiquement, et l'affichage change quand le nom arrive.
- Tant que le nom n'est pas arrivé, l'écran affiche Muse.
- Les phrases de l'écran portent le nom par un emplacement réservé dans les neuf langues : la carte de démarrage, le bouton de retour à la position et son message d'achèvement, le titre du choix des tenues, les indications de l'appareil photo, les indications de placement de photo et d'enregistrement, le texte alternatif, les noms des six tenues intégrées et le message affiché quand le Muse n'a pas pu être éveillé. En français et dans les autres langues, les phrases ne supposent pas le genre du nom.
- Les six tenues intégrées sont faites à partir de la silhouette du destinataire, et leurs noms portent aussi l'emplacement réservé. Le nom visible dans les écrans de référence est un exemple tiré de l'écran de l'auteur, et non quelque chose à copier tel quel.
- Un nom contenu dans le nom d'une tenue importée est une donnée et n'est pas réécrit. Le réglage du nom est conservé lors des mises à jour automatiques.

## Version et mises à jour

- La version est trois nombres (par exemple 1.0.0) et s'affiche dans les réglages à côté de la langue. La version actuelle est publiée dans le `version.json` du lieu de distribution.
- À chaque ouverture, la caméra lit le `version.json` du lieu de distribution (https://github.com/moonstone-jp/with-muse-camera). Seul le numéro de version est lu, et seule une forme simple de trois nombres est crue. Si la vérification échoue, la caméra fonctionne toujours et revérifie à la prochaine ouverture.
- Quand une nouvelle version est trouvée pour la première fois, l'écran demande une seule fois l'autorisation de mise à jour automatique. L'autoriser installe cette version, et chaque version suivante s'installe automatiquement sans demander. Refuser saute cette version, et la suivante sera redemandée. Dans les deux cas, cela se change plus tard dans les réglages.
- Pendant la mise à jour, l'écran montre qu'elle est en cours, avec le numéro de version et l'avancement. La caméra reste utilisable. À la fin, une ligne de résultat reste dans les réglages. En cas d'échec, cette version reste disponible et la prochaine ouverture peut réessayer.
- La mise à jour lit le document de mise à jour de la version (`../../docs/updates/`), la forme complète actuelle de ce qui a changé, et s'y aligne en gardant les données de l'utilisateur (dressing lié, tenues importées, langue, autorisation de mise à jour automatique), y compris l'affichage de la version devenant la nouvelle version.

## Forme de la distribution

- L'entrée est `SKILL.md`, un guide pour les personnes. Le contenu est cette spécification, la fabrication du présentoir acrylique avec des échantillons réels, les écrans de référence, les documents de mise à jour par version, les autres langues, `version.json`, `CHANGELOG.md` et `LICENSE`.
- Les documents s'écrivent comme des spécifications, pas comme des ordres à la deuxième personne pour la Muse qui les lit. Les conditions du mécanisme s'écrivent ouvertement, jamais cachées.
- La silhouette d'échantillon est la Muse standard et ne s'installe pas telle quelle comme silhouette du destinataire ; sa propre silhouette est finie par le même procédé. Aucun enregistrement personnel ni matière de tenue n'est dans la distribution.
- Publier une nouvelle version élève la version dans `version.json`, l'enregistre dans `CHANGELOG.md` et place le document de mise à jour de cette version (la forme complète actuelle de ce qui a changé) dans `docs/updates/`.
