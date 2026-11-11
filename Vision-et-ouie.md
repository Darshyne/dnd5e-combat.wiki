# Vision et ouïe

*[English version](Vision-and-hearing)*

DAS · Core juge **qui voit qui** et **qui entend qui**, pour les règles (ciblage, Avantage et Désavantage, Chercher, Se cacher) et
sur l'écran de chaque joueur. Cette page décrit ce qu'il fait à partir de la version **0.282.1**.

Tout ceci demande le réglage **« Vision simulée »** (onglet Vision et furtivité, allumé par défaut). Éteint, Aveuglé et Invisible
gardent leur effet forfaitaire et le moteur ne juge rien.

## Vu, entendu, ou rien

Pour chaque créature, l'observateur est dans l'un de trois cas :

| Cas | À l'écran | Pour les règles |
|---|---|---|
| **Vu** | Le token, net (ou souligné par le sens qui le perçoit : vision aveugle, vibrations… ; **teinté de rouge** quand seule la Vision du diable le voit) | Ciblage normal |
| **Entendu, pas vu** | Un contour bleu ondulant et une **petite oreille** sur le token ; au survol : « Entendu, pas vu (Désavantage) » | Ciblable, avec Désavantage. Les sorts qui visent « une créature que vous pouvez voir » sont refusés |
| **Ni l'un ni l'autre** | Rien | Inciblable |

Une créature est entendue, sauf si :
- elle est **cachée** (action Se cacher) : une créature cachée ne fait aucun bruit tant qu'elle n'est pas repérée ;
- l'observateur est **Assourdi** ;
- un **mur qui arrête le son**, ou un plancher entre deux niveaux, les sépare ;
- elle est dans un **Silence**, ou le trait qui les relie en traverse un (aucun son ne naît dans la sphère ni ne la traverse) ;
- elle est morte, ou c'est un objet.

## La lumière

| Lumière sur la cible | Sans vision dans le noir | Avec vision dans le noir | Avec Vision du diable ou vision véritable |
|---|---|---|---|
| Vive | Vue | Vue | Vue |
| Faible | Vue, Désavantage en Perception | Vue comme en lumière vive | Vue comme en lumière vive |
| Obscurité | Entendue seulement | Vue comme en lumière faible, Désavantage en Perception | Vue comme en lumière vive |

## Les zones qui coupent la vue

| Sens | Obscurité ordinaire | Ténèbres magiques | Nappe de brouillard et autres brumes |
|---|---|---|---|
| Vue normale | Non | Non | Non |
| Vision dans le noir | Oui, dans sa portée | Non | Non |
| **Vision du diable** | Oui, 120 ft | Oui, 120 ft | Non |
| **Vision véritable** | Oui, dans sa portée | Oui, dans sa portée | Non |
| **Vision aveugle** | Oui, dans sa portée | Oui, dans sa portée | Oui, dans sa portée |
| **Perception des vibrations** | Oui, si la cible touche le sol | Oui, idem | Oui, idem |
| Sense All, Sense Invisibility (modes de Foundry) | Oui | Oui | Oui |

La **Vision du diable** est un mode de détection à part entière, donné par la manifestation (identifiant `devils-sight`) : l'occultiste
voit normalement dans les ténèbres, magiques ou non, à 120 ft (36 m sur une scène en mètres), et cible ces créatures sans restriction
(Maléfice compris). Il ne voit pas une créature Invisible, ni à travers une brume. Aucun effet n'est à ajouter à la main : le moteur
lit la manifestation tout seul.

À l'écran, une créature vue **seulement** grâce à la Vision du diable (dans des Ténèbres, depuis l'intérieur ou l'extérieur de la
zone) est dessinée par-dessus l'obscurité, **teintée de rouge avec un fin liseré rouge sombre**. Un token net, dans ses couleurs
habituelles, est vu par la vue normale ; un token rouge, l'occultiste le voit grâce à la manifestation. Dans la lumière, rien ne change.

Depuis le **plan Éthéré**, la vue est limitée à 60 ft : un occultiste éthéré voit une créature dans des Ténèbres jusqu'à cette
distance (teintée de rouge), pas au-delà.

**Lumière du jour** dissipe les Ténèbres qu'elle touche.

## Les états

- **Aveuglé** : seuls restent les sens qui ne sont pas une vue — vision aveugle, perception des vibrations, Sense All. La vision
  véritable, la vision dans le noir et la Vision du diable s'éteignent. Ce que la créature entend s'affiche par le contour et
  l'oreille, que l'état vienne d'un sort ou soit posé à la main depuis le HUD du token.
- **Assourdi** : n'entend rien.
- **Aveuglé et Assourdi** : ne perçoit aucune autre créature, sauf avec la vision aveugle, la perception des vibrations ou Sense All.
- **Inconscient** : par défaut, garde ses sens. Avec le réglage **« Inconscient : ni vue ni ouïe »** (onglet Vision et furtivité,
  décoché par défaut), il ne voit et n'entend plus rien, et l'écran de son joueur passe en mode cécité jusqu'à son réveil.

## Invisible et caché

- **Invisible** ne veut pas dire « inciblable » : une créature Invisible qu'on entend se cible, avec Désavantage, et elle a l'Avantage
  à ses propres attaques. Les sorts de zone la touchent normalement.
- Elle est **vue** par : **Détection de l'invisibilité** (à l'écran aussi), une créature éclairée par **Lueurs féeriques**, la **vision
  véritable**, la **vision aveugle** et la **perception des vibrations** dans leur portée.
- **Caché** (action Se cacher) va plus loin : la créature n'est pas entendue, et un ennemi qui ne l'a pas repérée ne la perçoit par
  aucun sens, vision aveugle et vibrations comprises, jusqu'à ce qu'il la repère (Discrétion contre sa Perception ; automatique en
  pleine lumière avec les règles de Furtivité BG3).
- **Chercher** se sert des mêmes sens : la Vision du diable et la vision véritable repèrent une créature cachée dans des Ténèbres.

## Les réglages

Tous dans la fenêtre de réglages de DAS · Core, onglet **Vision et furtivité** :

- **Vision simulée** : tout le système décrit sur cette page.
- **Inconscient : ni vue ni ouïe** : voir plus haut.
- **Crépuscule : seuil d'obscurité** : au-delà de cette obscurité de la scène, une lumière globale vive compte comme faible pour le moteur.
- **Indicateur de lumière** : sur le portrait de la barre d'actions (DAS · Combat UI), la lumière où se tient votre token.
- **Cônes de vision hors combat**, **Règles de Furtivité**, **Perception passive contre la Furtivité** : la furtivité et le champ de
  vision des créatures du MJ.

## Bon à savoir

- Un joueur ne voit que par les tokens qu'il possède et dont la **vision est activée** (configuration du token, onglet Vision).
- Le MJ voit tout quand aucun token n'est sélectionné ; sélectionner un token montre ce qu'il voit.
- Le **Théâtre de l'esprit** (barre d'outils des tokens) coupe tout cela : l'affichage de Foundry seul.
