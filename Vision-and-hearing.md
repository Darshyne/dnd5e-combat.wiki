# Vision and hearing

*[Version française](Vision-et-ouie)*

DAS · Core judges **who sees whom** and **who hears whom**, for the rules (targeting, Advantage and Disadvantage, Search, Hide) and on
each player's screen. This page describes what it does from version **0.282.1**.

Everything here needs the **"Simulated vision"** setting (Vision and stealth tab, on by default). Turned off, Blinded and Invisible
keep their flat effect and the engine judges nothing.

## Seen, heard, or nothing

For each creature, the observer is in one of three cases:

| Case | On screen | For the rules |
|---|---|---|
| **Seen** | The token, sharp (or outlined by the sense that perceives it: blindsight, tremorsense…; **tinted red** when only Devil's Sight sees it) | Normal targeting |
| **Heard, not seen** | A wavy blue outline and a **small ear** on the token; on hover: "Heard, not seen (Disadvantage)" | Can be targeted, with Disadvantage. Spells that need "a creature you can see" are refused |
| **Neither** | Nothing | Cannot be targeted |

A creature is heard unless:
- it is **hidden** (the Hide action) — a hidden creature makes no sound until it is found;
- the observer is **Deafened**;
- a **wall that blocks sound**, or a floor between levels, stands between them;
- it is inside a **Silence**, or the line between them crosses one (no sound can be created within the sphere or pass through it);
- it is dead, or an object.

## Light

| Light on the target | Without darkvision | With darkvision | With Devil's Sight or truesight |
|---|---|---|---|
| Bright | Seen | Seen | Seen |
| Dim | Seen, Disadvantage on Perception | Seen as in bright light | Seen as in bright light |
| Darkness | Heard only | Seen as in dim light, Disadvantage on Perception | Seen as in bright light |

## Zones that block sight

| Sense | Ordinary darkness | Magical Darkness | Fog Cloud and other fog |
|---|---|---|---|
| Normal sight | No | No | No |
| Darkvision | Yes, within range | No | No |
| **Devil's Sight** | Yes, 120 ft | Yes, 120 ft | No |
| **Truesight** | Yes, within range | Yes, within range | No |
| **Blindsight** | Yes, within range | Yes, within range | Yes, within range |
| **Tremorsense** | Yes, if the target touches the ground | Yes, same | Yes, same |
| Sense All, Sense Invisibility (Foundry modes) | Yes | Yes | Yes |

**Devil's Sight** is its own detection mode, granted by the invocation (identifier `devils-sight`): the warlock sees normally in
darkness, magical or not, within 120 ft (36 m on a metric scene), and targets those creatures with no restriction (Hex included).
It does not see an Invisible creature, nor through fog. No effect needs to be added by hand: the engine reads the invocation itself.

On screen, a creature seen **only** through Devil's Sight (in Darkness, from inside or from outside the area) is drawn above the
darkness, **tinted red with a thin dark red outline**. A sharp token in its usual colours means normal sight sees it; a red one means
the warlock sees it thanks to the invocation. In light, nothing changes.

From the **Ethereal Plane**, sight is limited to 60 ft: an ethereal warlock sees a creature in Darkness within that distance (tinted
red), not beyond.

**Daylight** dispels the Darkness it touches.

## Conditions

- **Blinded**: only the senses that are not sight remain — blindsight, tremorsense, Sense All. Truesight, darkvision and Devil's
  Sight stop working. Everything else that the creature hears shows as an outline with the ear, whether the condition comes from a
  spell or was set by hand from the token HUD.
- **Deafened**: hears nothing.
- **Blinded and Deafened**: perceives no other creature, unless it has blindsight, tremorsense or Sense All.
- **Unconscious**: by default, keeps its senses. With the setting **"Unconscious: no sight or hearing"** (Vision and stealth tab, off
  by default), it sees and hears nothing, and its player's screen switches to blindness until it wakes up.

## Invisible and hidden

- **Invisible** is not "untargetable": an Invisible creature that is heard can be targeted, with Disadvantage, and has Advantage on
  its own attacks. Area spells hit it normally.
- It is **seen** by: **See Invisibility** (on screen too), a creature lit by **Faerie Fire**, **truesight**, and **blindsight** or
  **tremorsense** within their range.
- **Hidden** (Hide action) is stronger: the creature is not heard, and an enemy that has not found it does not perceive it by any
  sense, blindsight and tremorsense included, until it is found (Stealth against the enemy's Perception; automatic in bright light
  with the BG3 stealth rules).
- **Search** uses the same senses: Devil's Sight and truesight find a creature hidden in Darkness.

## Settings

All in the DAS · Core settings window, **Vision and stealth** tab:

- **Simulated vision**: the whole system described on this page.
- **Unconscious: no sight or hearing**: see above.
- **Twilight: darkness threshold**: above this scene darkness, a bright global light counts as dim light for the engine.
- **Light indicator**: on the action bar portrait (DAS · Combat UI), the light your token stands in.
- **Vision cones out of combat**, **Stealth rules**, **Passive Perception against Hide**: stealth and the GM creatures' field of view.

## Good to know

- A player only sees through the tokens they own that have **vision enabled** (token configuration, Vision tab).
- The GM sees everything when no token is selected; select a token to look through its eyes.
- **Theatre of the mind** (token tool bar) turns all of this off: Foundry's own display is used.
