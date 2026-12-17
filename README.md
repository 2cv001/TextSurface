# TextSurface

<img src="TextSurface.svg" width="64" alt="TextSurface icon">

> 🇫🇷 **Version française** : [plus bas dans ce document](#textsurface--version-française).

> ⚠️ **Beta version**: it works well in our tests, but it is still young. Save a copy of your file before trying it, and tell us what goes wrong ([Issues](https://github.com/2cv001/TextSurface/issues)): every report helps make it better. Thank you!

FreeCAD macro that writes raised or engraved text, or a sketch (logo, shapes), on a planar or curved face of a part. It works with the Part Design and Part workbenches. The text follows the face when the part changes.

<p>
  <img src="images/announce_examples_en.png" alt="Examples of text: planar face, several lines, engraved on a cone, torus, in a ring, surface of revolution, along a sketch line">
  <img src="images/announce_sketches_en.png" alt="Examples of a sketch (logo) on the same faces">
  <img src="images/announce_freeform.png" width="600" alt="Texts and sketches on a free-form part">
</p>

## Installing

1. Copy [`TextSurface.FCMacro`](https://raw.githubusercontent.com/2cv001/TextSurface/main/TextSurface.FCMacro) into the FreeCAD macro folder (shown in the menu *Macro → Macros…*).
2. Optional: copy [`TextSurface.svg`](https://raw.githubusercontent.com/2cv001/TextSurface/main/TextSurface.svg) into the same folder, to give this icon to a toolbar button.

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

## Useful settings

<img src="images/dialog_en.png" width="480" alt="The macro window">

Every setting has a tooltip: hover the mouse over it. The least obvious ones:

| Setting | Purpose |
|---|---|
| Text | **Enter** starts a new line. |
| Offset X, Offset Y | Move the text on the face. |
| Offset Z | Lifts the text off the face, or sinks it. |
| Mirror | Reversed text, for a stamp or a mould. |
| Tilt | Raises the text from a planar face: 0° lying, 90° standing. |
| Text alone | Keeps the text as a separate solid, neither fused with the part nor cut into it. |
| Frozen | Except for a straight text on a planar face. The text no longer follows the part: faster on a large part. |
| Show result | Shows the part as it will be after OK. |

If the text does not fit on its face, it may be made smaller.

## Editing or moving a text

- **Edit**: select the text, then run the macro. The window opens again with its settings.
- **Move**: select the text **and** its new face (Ctrl+click), then run the macro. For a text around a circle or along an edge, also select the new edge.

To go from a planar face to a curved one, or from raised to engraved, create a new text.

A greyed-out box may be driven by a formula (one that reads a spreadsheet cell, for example): in that case, change the formula or the cell.

## Sending a file to someone

The file opens correctly without the macro, but some texts (curved face, circle, edge, line, several lines) then no longer follow the changes made to the part. To get this back, the person installs the macro and runs it once, with the file open.

---

# TextSurface — version française

<img src="TextSurface.svg" width="64" alt="Icône TextSurface">

> 🇬🇧 **English version**: [at the top of this document](#textsurface).

> ⚠️ **Version bêta** : elle fonctionne bien dans nos essais, mais elle est encore jeune. Gardez une copie de votre fichier avant de l'essayer, et dites-nous ce qui ne va pas ([Issues](https://github.com/2cv001/TextSurface/issues)) : chaque retour aide à l'améliorer. Merci !

Macro FreeCAD qui écrit un texte, ou une esquisse (logo, formes), en relief ou en gravure, sur une face plane ou courbe d'une pièce. Elle fonctionne avec les ateliers PartDesign et Part. Le texte suit la face quand la pièce change.

<p>
  <img src="images/announce_examples.png" alt="Exemples de texte : face plane, plusieurs lignes, gravure sur un cône, tore, en anneau, surface de révolution, le long d'un trait d'esquisse">
  <img src="images/announce_sketches.png" alt="Exemples d'esquisse (logo) sur les mêmes faces">
  <img src="images/announce_freeform.png" width="600" alt="Textes et esquisses sur une pièce de forme libre">
</p>

## Installation

1. Copier [`TextSurface.FCMacro`](https://raw.githubusercontent.com/2cv001/TextSurface/main/TextSurface.FCMacro) dans le dossier des macros de FreeCAD (affiché dans le menu *Macro → Macros…*).
2. Facultatif : copier [`TextSurface.svg`](https://raw.githubusercontent.com/2cv001/TextSurface/main/TextSurface.svg) dans le même dossier, pour donner cette icône à un bouton de barre d'outils.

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

## Les réglages utiles

<img src="images/dialog_fr.png" width="480" alt="La fenêtre de la macro">

Chaque réglage a une bulle d'aide : laisser la souris dessus. Les moins évidents :

| Réglage | Rôle |
|---|---|
| Texte | **Entrée** passe à la ligne. |
| Offset X, Offset Y | Déplacent le texte sur la face. |
| Offset Z | Décolle le texte de la face, ou l'enfonce. |
| Miroir | Texte à l'envers, pour un tampon ou un moule. |
| Inclinaison | Redresse le texte sur une face plane : 0° couché, 90° debout. |
| Texte seul | Garde le texte comme un solide séparé, ni fusionné avec la pièce ni découpé dedans. |
| Figé | Sauf pour un texte droit sur une face plane. Le texte ne suit plus la pièce : plus rapide sur une grosse pièce. |
| Voir le résultat | Montre la pièce telle qu'elle sera après Valider. |

Si le texte ne tient pas sur sa face, il peut être réduit.

## Modifier ou déplacer un texte

- **Modifier** : sélectionner le texte, puis lancer la macro. La fenêtre s'ouvre de nouveau avec ses réglages.
- **Déplacer** : sélectionner le texte **et** sa nouvelle face (Ctrl+clic), puis lancer la macro. Pour un texte autour d'un cercle ou le long d'un bord, sélectionner aussi le nouveau bord.

Pour passer d'une face plane à une face courbe, ou du relief à la gravure, créer un nouveau texte.

Une case grisée peut être pilotée par une formule (qui lit une cellule de tableur, par exemple) : dans ce cas, changer la formule ou la cellule.

## Envoyer un fichier à quelqu'un

Le fichier s'ouvre correctement sans la macro, mais certains textes (face courbe, cercle, bord, trait, plusieurs lignes) ne suivent alors plus les modifications de la pièce. Pour retrouver ce suivi, la personne installe la macro et la lance une fois, le fichier étant ouvert.
