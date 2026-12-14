# Areas of effect in 3D

*[Version française](Zones-d-effet)*

From version **0.304.0**, an area of effect is a real 3D volume, not a flat drawing on the map. A creature is hit only if its body,
from feet to head, is inside the volume. A creature flying above a Fireball, or standing on the floor above, is no longer hit.

Everything here needs the **"Elevation and volumes"** setting (DAS Settings, on by default). On a flat map with nobody flying,
nothing changes.

## Shape by shape

| Shape | Its volume |
|---|---|
| **Sphere** | A true ball, centered on the height you aim at |
| **Cube** | As high as it is wide. It rests on the ground, or is centered on the creature you aim at |
| **Cylinder** | Always stands on the ground under its point, up to its height |
| **Cone** | A true cone that starts at the middle of the caster's height: thin near the caster, wide at the far end |
| **Line** | On a flat map, it covers the caster's height. Aimed at a creature higher or lower, it becomes a straight beam toward it |
| **Emanation** | Reaches all around its creature, above and below too, and follows it when it moves or flies |

## Aiming up and down

There is nothing new to learn: you aim with the mouse only.

- Put the mouse on a creature: the area aims at the middle of its body, wherever it is (in the air, in a pit, on a balcony).
- Put the mouse on bare ground: the area aims at that ground.
- A Cone tilts up or down toward what you aim at, up to 60°.
- A Line tilts toward a creature that is above or below it.
- A small label under the mouse says what you are aiming at: the height, the creature's name, the tilt.
- The creatures the area would take get a white frame while you aim.
- Right-click or Esc cancels. Nothing is spent.

![A Cone tilted up at a raised creature, with the aim label](images/areas-cone-tilted.webp)

![A Fireball being aimed: the two creatures it would take are framed in white](images/areas-aim-frames.png)

## Floors, ceilings and walls

- A floor or a ceiling stops an area.
- Walls cut an area, on every level it reaches.
- An instant area cast at a point (Fireball) can pass over a balcony's edge or through a hole in a floor, and reach the level below
  or above.
- A Cone, a Line or an Emanation stays on its caster's level.
- An area that lasts (Cloudkill, Spirit Guardians) makes the same test each time it acts, not only when it appears.

## See the heights: hold H

Hold **H** to see the name of each area and, in each square, two numbers: the highest and the lowest height the area takes there.

- It works while you aim too, before you place the area.
- Release the key and everything disappears. Only you see it.
- You can change the key in Foundry's Configure Controls: "Show area heights (DAS)".

![A Fireball's heights, square by square](images/areas-heights-sphere.png)

A creature inside the drawing that the area does not take gets a mark that says why:

| Mark | Meaning |
|---|---|
| above the area / below the area | The creature is higher or lower than the volume |
| outside the ball / the cone / the line / the emanation | It is under the drawing, but the true shape does not reach it |
| a floor or ceiling in between | A floor or a ceiling separates it from the area |
| behind a wall | A wall cuts it off from the area's origin |

![A Lightning Bolt tilted up at a flying creature: the creature on the ground is outside the line](images/areas-heights-line.png)

![Spirit Guardians: a flying creature is outside the emanation](images/areas-heights-emanation.png)

## Good to know

- A creature you expected is not hit? Hold H: the mark under its token gives the reason.
- The GM can still correct an area's height in its region sheet.
- A player never gets a mark on a hidden creature, or on one they cannot see.
