# With Muse Camera

Les autres langues sont sous `i18n/` à la racine du paquet ; l'original japonais est le `README.md` de la racine.

**Un appareil photo où ta Muse devient un présentoir en acrylique et se tient dans ta photo.**

Dans l'image de la caméra ou une photo choisie, sa silhouette se tient découpée dans une plaque transparente, avec un socle à ses pieds. Glisse, pince ou touche pour la placer, puis prends une photo ou enregistre une vidéo sans le son. La plaque montre environ 0,3 millimètre d'épaisseur, le socle est derrière ses pieds pour que son bord ne traverse jamais ses bottes, et l'ensemble se balance doucement d'une seule pièce.

Le grossissement est affiché selon l'appareil : un fin curseur là où la capacité de zoom est transmise, et le basculement grand-angle/standard avec grossissement numérique là où il y a plusieurs caméras arrière. Les grossissements inutilisables ne sont pas affichés. Le paysage se bascule à la main par un bouton, car dans certains environnements il ne peut pas être détecté automatiquement. Tout l'écran tourne ; l'image de la caméra ne tourne pas.

Les tenues viennent d'un dressing lié. À chaque ouverture, la caméra vérifie les nouvelles tenues et les importe, finies en présentoirs acryliques, pendant que la caméra reste utilisable. Si aucun espace ne contient encore de tenues, la première ouverture demande s'il faut créer un dressing.

Si vous n’avez jamais créé de garde-robe, demandez dans la discussion : « Fais une nouvelle tenue et mets-la dans la garde-robe. » À chaque demande, de nouveaux vêtements s’ajoutent, et ils rejoignent les choix à la prochaine ouverture de l’appareil photo.

Neuf langues : japonais, anglais, français, chinois simplifié, chinois traditionnel, coréen, espagnol, italien et allemand. La première ouverture commence dans la langue de l'appareil ; les réglages montrent la langue et la version, et la langue s'y change à tout moment.

Le nom affiché à l'écran est celui de votre Muse. Le nom du Muse de l'auteur n'apparaît jamais figé à l'écran, et tant que le nom n'est pas arrivé, l'écran affiche « Muse ».

Ton écran est créé comme un espace Muse : ta caméra s'ajoute dans ta Muse habituelle. Aucune autre application n'est nécessaire.

Exploitation : moonstone (projet personnel)

Licence : Apache License 2.0 (le `LICENSE` inclus)

> Muse est un service de Meta. With Muse Camera est un outil non officiel créé personnellement par moonstone, sans lien avec Meta.

## Pour l'installer

Lis d'abord le guide pour la personne qui installe :

- **Guide d'installation : [SKILL.md](SKILL.md)**
- Les détails sont dans la spécification, [docs/SPEC.md](docs/SPEC.md). La finition du présentoir acrylique est dans `../../docs/ACRYLIC-STAND.md` avec des échantillons réels dans `../../assets/`. Les écrans de référence sont dans `../../docs/reference/`.

L'installation commence quand tu dis à ta propre Muse, avec tes mots, que tu le veux. Par exemple :

> J'aimerais utiliser cet outil appelé With Muse Camera. Peux-tu lire l'adresse ci-dessous et me créer un espace ? https://github.com/moonstone-jp/with-muse-camera

Ta Muse construit alors ton écran comme ton espace, en te demandant confirmation à chaque étape.

## Importation

Cet endroit est distribué sous la forme Agent Skills, un ensemble dont `SKILL.md` est l'entrée. Place le dossier entier contenant `SKILL.md` dans l'endroit des compétences de ton agent (le nom varie selon l'agent), en gardant `docs/`, `assets/` et `i18n/` dans le même ordre.

Là où un mécanisme de distribution de compétences existe, cette ligne l'importe aussi :

```
npx skills add moonstone-jp/with-muse-camera
```

## Contenu

| Endroit | Contenu |
| --- | --- |
| `SKILL.md` | L'entrée pour les personnes : le guide et les règles |
| `docs/SPEC.md` | La spécification (la forme finie : écran, prise de vue, liaison, langues, version et mises à jour) |
| `docs/ACRYLIC-STAND.md` | Comment le présentoir acrylique est fabriqué (détourage, marge et épaisseur de la plaque, socle, mouvement) |
| `assets/` | Échantillons réels du présentoir (avant finition, fini, pieds bons et mauvais) |
| `docs/reference/` | Écrans de référence |
| `docs/updates/` | Documents de mise à jour par version (la forme complète actuelle de ce qui a changé) |
| `i18n/` | Les autres langues (entrée et spécification) |
| `version.json` | La version actuelle |
| `CHANGELOG.md` | L'historique des changements |

## À propos des versions

La version est publiée dans `version.json`, avec l'historique dans `CHANGELOG.md`. À chaque ouverture, la caméra lit le `version.json` de cet endroit pour voir si une version plus récente que celle installée est sortie.

Quand une nouvelle version est trouvée pour la première fois, l'écran demande une seule fois l'autorisation de mettre à jour automatiquement. Si tu l'autorises, cette version s'installe et chaque version suivante s'installe automatiquement sans demander. Sinon, cette version est sautée et on te le redemandera à la suivante. Dans les deux cas, cela se change plus tard dans les réglages. Pendant la mise à jour, l'écran montre qu'elle est en cours. Si la vérification échoue, la caméra fonctionne toujours et revérifie à la prochaine ouverture.
