# Zones d'effet en 3D

*[English version](Areas-of-effect)*

À partir de la version **0.304.0**, une zone d'effet est un vrai volume en 3D, et non un dessin à plat sur la carte. Une créature
est touchée seulement si son corps, des pieds à la tête, se trouve dans le volume. Une créature qui vole au-dessus d'une Boule de
feu, ou qui se tient à l'étage du dessus, n'est plus touchée.

Tout ceci demande le réglage **« Élévation et volumes »** (Réglages DAS, activé par défaut). Sur une carte plate où personne ne
vole, rien ne change.

## Forme par forme

| Forme | Son volume |
|---|---|
| **Sphère** | Une vraie boule, centrée sur la hauteur visée |
| **Cube** | Aussi haut que large. Il repose sur le sol, ou se centre sur la créature visée |
| **Cylindre** | Toujours posé sur le sol sous son point, jusqu'à sa hauteur |
| **Cône** | Un vrai cône qui part du milieu de la hauteur du lanceur : étroit près du lanceur, large au bout |
| **Ligne** | Sur une carte plate, elle couvre la hauteur du lanceur. Visée vers une créature plus haute ou plus basse, elle devient un rayon droit vers elle |
| **Émanation** | Elle s'étend tout autour de sa créature, au-dessus et en dessous aussi, et la suit quand elle bouge ou vole |

## Viser vers le haut ou vers le bas

Rien de nouveau à apprendre : vous visez à la souris, sans autre touche.

- Placez la souris sur une créature : la zone vise le milieu de son corps, où qu'elle soit (en l'air, dans une fosse, sur un balcon).
- Placez la souris sur le sol nu : la zone vise ce sol.
- Un Cône s'incline vers ce que vous visez, jusqu'à 60°.
- Une Ligne s'incline vers une créature située au-dessus ou en dessous d'elle.
- Une petite étiquette sous la souris indique ce que vous visez : la hauteur, le nom de la créature, l'inclinaison.
- Les créatures que la zone toucherait sont entourées d'un cadre blanc pendant la visée.
- Un clic droit ou Échap annule. Rien n'est dépensé.

![Un Cône incliné vers une créature en hauteur, avec l'étiquette de visée](images/areas-cone-tilted.webp)

![Une Boule de feu en cours de visée : les deux créatures qu'elle toucherait sont encadrées en blanc](images/areas-aim-frames.png)

## Planchers, plafonds et murs

- Un plancher ou un plafond arrête une zone.
- Les murs coupent une zone, à chaque niveau qu'elle atteint.
- Une zone instantanée lancée sur un point (Boule de feu) peut passer par-dessus le bord d'un balcon ou par un trou dans un
  plancher, et atteindre le niveau du dessous ou du dessus.
- Un Cône, une Ligne ou une Émanation reste au niveau de son lanceur.
- Une zone qui dure (Brume mortelle, Esprits gardiens) refait le même test à chaque fois qu'elle agit, pas seulement à son apparition.

## Voir les hauteurs : maintenez H

Maintenez la touche **H** pour voir le nom de chaque zone et, dans chaque case, deux nombres : la hauteur la plus haute et la plus
basse que la zone occupe à cet endroit.

- Cela fonctionne aussi pendant la visée, avant de poser la zone.
- Relâchez la touche et tout disparaît. Vous seul le voyez.
- La touche se change dans « Configurer les contrôles » de Foundry : « Hauteur des zones (DAS) ».

![Les hauteurs d'une Boule de feu, case par case](images/areas-heights-sphere.png)

Une créature située dans le dessin mais que la zone ne touche pas reçoit une marque qui en donne la raison :

| Marque | Signification |
|---|---|
| au-dessus de la zone / sous la zone | La créature est plus haute ou plus basse que le volume |
| hors de la boule / du cône / de la ligne / de l'émanation | Elle est sous le dessin, mais la vraie forme ne l'atteint pas |
| plancher ou plafond entre les deux | Un plancher ou un plafond la sépare de la zone |
| derrière un mur | Un mur la coupe de l'origine de la zone |

![Un Éclair incliné vers une créature en vol : la créature au sol est hors de la ligne](images/areas-heights-line.png)

![Esprits gardiens : une créature en vol est hors de l'émanation](images/areas-heights-emanation.png)

## À savoir

- Une créature que vous pensiez toucher ne l'est pas ? Maintenez H : la marque sous son token en donne la raison.
- Le MJ peut toujours corriger la hauteur d'une zone dans la fiche de sa région.
- Un joueur ne reçoit jamais de marque sur une créature cachée, ni sur une créature qu'il ne voit pas.
