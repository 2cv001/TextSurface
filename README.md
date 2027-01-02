            # TextOnSurface

<img src="TextOnSurface.svg" width="64" alt="TextOnSurface icon">

> 🇫🇷 **Version française** : [plus bas dans ce document](#textonsurface--version-française).

> ⚠️ **Beta version**: it works well in our tests, but it is still young. Save a copy of your file before trying it, and tell us what goes wrong ([Issues](https://github.com/2cv001/TextOnSurface/issues)): every report helps make it better. Thank you!

FreeCAD macro that writes raised or engraved text, or a sketch (logo, shapes), on a planar or curved face of a part. It works on solids and surfaces from almost any workbench (Part Design, Part, Surface, Curves…). The text follows the face when the part changes.

This macro was formerly called TextSurface.

<p>
  <img src="images/announce_examples_en.png" alt="Examples of text: planar face, several lines, engraved on a cone, torus, in a ring, surface of revolution, along a sketch line, standing (90°)">
  <img src="images/announce_sketches_en.png" alt="Examples of a sketch (logo) on the same faces">
  <img src="images/announce_freeform.png" width="600" alt="Texts and sketches on a free-form part">
</p>

## Installing

1. Copy [`TextOnSurface.FCMacro`](https://raw.githubusercontent.com/2cv001/TextOnSurface/main/TextOnSurface.FCMacro) into the FreeCAD macro folder (shown in the menu *Macro → Macros…*).
2. Optional: copy [`TextOnSurface.svg`](https://raw.githubusercontent.com/2cv001/TextOnSurface/main/TextOnSurface.svg) into the same folder, to give this icon to a toolbar button.

FreeCAD 1.1 or later is required.

## Writing a text

1. **Click the face**, at the place where the text must be centred.
2. **Run the macro.** Its window opens, with a preview of the text.
3. **Type the text** and adjust it: font, size, **Pad** (raised) or **Pocket** (engraved)…
4. **Click OK.**

The text reads from where you are looking at the part. If it is not the right way round, use **Rotation** (90°, 180°…).

## What to select

| To write… | Select |
|---|---|
| on a planar or curved face | the face |
| around a circle, or along an edge of a planar face | the face **and** this edge (Ctrl+click) |
| along a line drawn in a sketch, on a planar face | the line |
| a sketch instead of a text | the face, then choose the sketch in the **Source** list of the window |

- On a round or oval face, the face is enough: the macro asks whether to write straight or along the edge.
- The line to follow must lie inside the face when the face is seen from the front.
- The sketch to write must have closed outlines.

<p>
  <img src="images/ring.png" width="380" alt="Text in a ring, around a circle">
  <img src="images/path.png" width="380" alt="Text along a wavy sketch line on a plate">
</p>

## Settings

<img src="images/dialog_en.png" width="720" alt="The macro window">

From top to bottom (every setting also has a tooltip: hover the mouse over it):

| Setting | Purpose |
|---|---|
| Source | What to write: a text, or a sketch of the document. Greyed out if there is no usable sketch, or when editing a text. |
| Text | **Enter** starts a new line. |
| Alignment | The text starts at the chosen point (Left), is centered on it, or ends there (Right). |
| Line spacing | Distance between lines, as a multiple of the text size. Only for a text on several lines. |
| Font | Font file (.ttf or .otf). The last choice is remembered. |
| Text size | Height of the capital letters, in mm. For a sketch, **Drawing size**: its total height. |
| Mirror | Reversed text, for a stamp or a mould. |
| Centered on the face | Places the text in the middle of the face, and keeps it there when the face changes. Otherwise, the text is where you clicked. |
| Pick a point… | Press this button, then click one of the orange points in the 3D view: the text is placed on it. |
| Offset X, Offset Y | Move the text on the face, in mm. |
| Offset Z | Lifts the text off the face, or sinks it, in mm. |
| Rotation | Turns the text on the face, in degrees. |
| Tilt | Raises the text from a planar face: 0° lying, 90° standing (not along a curved edge). |
| Pad | Raised text, and its height in mm. |
| Pocket | Engraved text, and its depth in mm. |
| Frozen | Except for a straight text on a planar face. The text no longer follows the part: faster on a large part. |
| Text alone | Keeps the text as a separate solid, neither fused with the part nor cut into it. |
| Live preview | Updates the preview at each change. Unticked, a **Preview** button does it on request. |
| Show result | Shows the part as it will be after OK. Nothing is created yet. |

Some settings appear only when they are useful:

| Setting | Shown when… | Purpose |
|---|---|---|
| Anchored to the point | a point has been chosen | The text follows this point when it moves. Unticked, the point is only used to place the text. |
| Top towards the centre | the text goes around a circle | Turns the top of the letters towards the centre of the circle, instead of the outside. |
| Flip the text | the text follows an edge or a sketch line | Makes the text read the other way. Along a sketch line, it also moves to the other side of the line. |
| Come out on the other side | the surface has no solid | Brings the text out on the other side of the surface. |
| Relief height | the surface has no solid | Replaces **Pad** and **Pocket**: the text is always raised, as a separate solid. |

<img src="images/tilt.png" width="480" alt="Tilt: the same kind of text standing (90°) and lying (0°) on a plate">

If the text does not fit on its face, it may be made smaller.

## Editing or moving a text

- **Edit**: select the text, then run the macro. The window opens again with its settings.
- **Move**: select the text **and** its new face (Ctrl+click), then run the macro. For a text around a circle or along an edge, also select the new edge.

To go from a planar face to a curved one, or from raised to engraved, create a new text.

A greyed-out box may be driven by a formula (one that reads a spreadsheet cell, for example): in that case, change the formula or the cell.

## Sending a file to someone

The file opens correctly without the macro, but some texts (curved face, circle, edge, line, several lines) then no longer follow the changes made to the part. To get this back, the person installs the macro and runs it once, with the file open.

---

# TextOnSurface — version française

<img src="TextOnSurface.svg" width="64" alt="Icône TextOnSurface">

> 🇬🇧 **English version**: [at the top of this document](#textonsurface).

> ⚠️ **Version bêta** : elle fonctionne bien dans nos essais, mais elle est encore jeune. Gardez une copie de votre fichier avant de l'essayer, et dites-nous ce qui ne va pas ([Issues](https://github.com/2cv001/TextOnSurface/issues)) : chaque retour aide à l'améliorer. Merci !

Macro FreeCAD qui écrit un texte, ou une esquisse (logo, formes), en relief ou en gravure, sur une face plane ou courbe d'une pièce. Elle fonctionne sur les solides et les surfaces de presque tous les ateliers (Part Design, Part, Surface, Curves…). Le texte suit la face quand la pièce change.

Cette macro s'appelait auparavant TextSurface.

<p>
  <img src="images/announce_examples.png" alt="Exemples de texte : face plane, plusieurs lignes, gravure sur un cône, tore, en anneau, surface de révolution, le long d'un trait d'esquisse, debout (90°)">
  <img src="images/announce_sketches.png" alt="Exemples d'esquisse (logo) sur les mêmes faces">
  <img src="images/announce_freeform.png" width="600" alt="Textes et esquisses sur une pièce de forme libre">
</p>

## Installation

1. Copier [`TextOnSurface.FCMacro`](https://raw.githubusercontent.com/2cv001/TextOnSurface/main/TextOnSurface.FCMacro) dans le dossier des macros de FreeCAD (affiché dans le menu *Macro → Macros…*).
2. Facultatif : copier [`TextOnSurface.svg`](https://raw.githubusercontent.com/2cv001/TextOnSurface/main/TextOnSurface.svg) dans le même dossier, pour donner cette icône à un bouton de barre d'outils.

Il faut FreeCAD 1.1 ou plus récent.

## Écrire un texte

1. **Cliquer la face**, à l'endroit où le texte doit être centré.
2. **Lancer la macro.** Sa fenêtre s'ouvre, avec un aperçu du texte.
3. **Saisir le texte** et le régler : police, taille, **Pad** (relief) ou **Cavité** (gravure)…
4. **Valider.**

Le texte se lit depuis l'endroit d'où l'on regarde la pièce. S'il n'est pas dans le bon sens, utiliser **Rotation** (90°, 180°…).

## Que sélectionner ?

| Pour écrire… | Sélectionner |
|---|---|
| sur une face plane ou courbe | la face |
| autour d'un cercle, ou le long d'un bord d'une face plane | la face **et** ce bord (Ctrl+clic) |
| le long d'un trait dessiné dans une esquisse, sur une face plane | le trait |
| une esquisse à la place d'un texte | la face, puis choisir l'esquisse dans la liste **Source** de la fenêtre |

- Sur une face ronde ou ovale, la face suffit : la macro demande s'il faut écrire droit ou le long du bord.
- Le trait à suivre doit être à l'intérieur de la face quand on la regarde de face.
- L'esquisse à écrire doit avoir des contours fermés.

<p>
  <img src="images/ring.png" width="380" alt="Texte en anneau, autour d'un cercle">
  <img src="images/path.png" width="380" alt="Texte le long d'un trait d'esquisse ondulé sur une plaque">
</p>

## Les réglages

<img src="images/dialog_fr.png" width="720" alt="La fenêtre de la macro">

De haut en bas (chaque réglage a aussi une bulle d'aide : laisser la souris dessus) :

| Réglage | Rôle |
|---|---|
| Source | Ce qu'il faut écrire : un texte, ou une esquisse du document. Grisé s'il n'y a pas d'esquisse utilisable, ou quand on modifie un texte. |
| Texte | **Entrée** passe à la ligne. |
| Alignement | Le texte commence au point choisi (Gauche), y est centré, ou y finit (Droite). |
| Interligne | Distance entre les lignes, en multiple de la taille du texte. Seulement pour un texte sur plusieurs lignes. |
| Police | Fichier de police (.ttf ou .otf). Le dernier choix est retenu. |
| Taille du texte | Hauteur des majuscules, en mm. Pour une esquisse, **Taille du dessin** : sa hauteur totale. |
| Miroir | Texte à l'envers, pour un tampon ou un moule. |
| Centré sur la face | Place le texte au milieu de la face, et l'y garde quand la face change. Sinon, le texte est là où l'on a cliqué. |
| Choisir un point… | Appuyer sur ce bouton, puis cliquer un des points orange dans la vue 3D : le texte s'y place. |
| Offset X, Offset Y | Déplacent le texte sur la face, en mm. |
| Offset Z | Décolle le texte de la face, ou l'enfonce, en mm. |
| Rotation | Tourne le texte sur la face, en degrés. |
| Inclinaison | Redresse le texte sur une face plane : 0° couché, 90° debout (pas le long d'un bord courbe). |
| Pad | Texte en relief, et sa hauteur en mm. |
| Cavité | Texte gravé, et sa profondeur en mm. |
| Figé | Sauf pour un texte droit sur une face plane. Le texte ne suit plus la pièce : plus rapide sur une grosse pièce. |
| Texte seul | Garde le texte comme un solide séparé, ni fusionné avec la pièce ni découpé dedans. |
| Aperçu en temps réel | Met l'aperçu à jour à chaque changement. Décoché, un bouton **Aperçu** le fait à la demande. |
| Voir le résultat | Montre la pièce telle qu'elle sera après Valider. Rien n'est encore créé. |

Certains réglages n'apparaissent que lorsqu'ils sont utiles :

| Réglage | Affiché quand… | Rôle |
|---|---|---|
| Ancré au point | un point a été choisi | Le texte suit ce point quand il bouge. Décoché, le point sert seulement à placer le texte. |
| Haut vers le centre | le texte fait le tour d'un cercle | Tourne le haut des lettres vers le centre du cercle, au lieu de l'extérieur. |
| Retourner le texte | le texte suit un bord ou un trait d'esquisse | Fait lire le texte dans l'autre sens. Le long d'un trait d'esquisse, il passe aussi de l'autre côté du trait. |
| Sortir de l'autre côté | la surface est sans solide | Fait sortir le texte de l'autre côté de la surface. |
| Hauteur du relief | la surface est sans solide | Remplace **Pad** et **Cavité** : le texte est toujours en relief, en solide séparé. |

<img src="images/tilt.png" width="480" alt="Inclinaison : un texte debout (90°) et un texte couché (0°) sur une plaque">

Si le texte ne tient pas sur sa face, il peut être réduit.

## Modifier ou déplacer un texte

- **Modifier** : sélectionner le texte, puis lancer la macro. La fenêtre s'ouvre de nouveau avec ses réglages.
- **Déplacer** : sélectionner le texte **et** sa nouvelle face (Ctrl+clic), puis lancer la macro. Pour un texte autour d'un cercle ou le long d'un bord, sélectionner aussi le nouveau bord.

Pour passer d'une face plane à une face courbe, ou du relief à la gravure, créer un nouveau texte.

Une case grisée peut être pilotée par une formule (qui lit une cellule de tableur, par exemple) : dans ce cas, changer la formule ou la cellule.

## Envoyer un fichier à quelqu'un

Le fichier s'ouvre correctement sans la macro, mais certains textes (face courbe, cercle, bord, trait, plusieurs lignes) ne suivent alors plus les modifications de la pièce. Pour retrouver ce suivi, la personne installe la macro et la lance une fois, le fichier étant ouvert.
