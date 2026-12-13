# TextSurface

<img src="TextSurface.svg" width="64" alt="TextSurface icon">

> 🇫🇷 **Version française** : [plus bas dans ce document](#textsurface--version-française).

> ⚠️ **Beta version**: it works well in our tests, but it is still young. Save a copy of your file before trying it, and tell us what goes wrong ([Issues](https://github.com/2cv001/TextSurface/issues)): every report helps make it better. Thank you!

FreeCAD macro that writes raised or engraved text, on one or several lines, on a face of a PartDesign part: a planar face, a cylinder, a cone, a torus, a sphere, a surface of revolution or a free-form surface (loft, imported B-spline). On a planar face, the text can also follow a circle, in a ring, or a line drawn in a sketch. On any of these faces, the text can be replaced by a sketch (logo, shapes, Sketcher text).

Select a face, run the macro, adjust the text in the window (live preview available), and click OK.

<p>
  <img src="images/announce_examples_en.png" alt="Examples of text: planar face, several lines, engraved on a cone, torus, in a ring, surface of revolution">
  <img src="images/announce_sketches_en.png" alt="Examples of a sketch (logo) on the same faces">
  <img src="images/announce_freeform.png" width="600" alt="Texts and sketches on a free-form part">
</p>

## Contents

1. [Installing](#1-installing)
2. [Usage](#2-usage)
3. [Settings](#3-settings)
4. [How the direction and position of the text are chosen](#4-how-the-direction-and-position-of-the-text-are-chosen)
5. [Planar faces](#5-planar-faces)
6. [Curved faces](#6-curved-faces)
7. [Frozen text or text attached to the face](#7-frozen-text-or-text-attached-to-the-face)
8. [Editing, moving or putting back a text](#8-editing-moving-or-putting-back-a-text)
9. [Sending a file to someone](#9-sending-a-file-to-someone)
10. [Known limitations](#10-known-limitations)

---

## 1. Installing

- Copy `TextSurface.FCMacro` into the FreeCAD macro folder (to find this folder: menu *Macro → Macros…*).
- Optional: download [`TextSurface.svg`](https://raw.githubusercontent.com/2cv001/TextSurface/main/TextSurface.svg) (the icon above) into the same folder, to give the macro this icon on a toolbar button (*Macro → Macros…*, select the macro, then **Toolbar**; or *Tools → Customize → Macros*, *Pixmap* field).
- The macro's **Help** button opens this document on GitHub, in the browser.
- FreeCAD 1.1 or later. Tested with FreeCAD 1.1, 1.2 (development) and 26.3.

## 2. Usage

1. In a PartDesign Body, click the face to write on: a planar face, or a curved face (cylinder, cone, torus, sphere, surface of revolution, free-form surface).
   - The text is centred **where you click**.
   - To write **in a ring** on a planar face, also select (Ctrl+click) one of its circular edges, or click only that edge: see [Text in a ring](#text-in-a-ring-along-a-circular-edge). On a round face (disc, ring), the macro asks anyway.
   - To write **along a line** drawn in a sketch, click that line: see [Text along a path](#text-along-a-path-sketch-line).
   - To put a **sketch** on the face instead of a text, choose it in the **Source** list of the window, or also select it (Ctrl+click): see [A sketch instead of a text](#a-sketch-instead-of-a-text).
2. Run the macro. The text (or its preview on a curved face) appears, together with the settings window.
3. Type the text (**Enter** starts a new line), choose the font, the size, Pad (raised) or Pocket (engraved)…
4. **Live preview** is ticked by default: the preview follows your changes on its own. Untick it to get the **Preview** button back and update the preview only when you click it. **Show result** shows the part as it will be after OK (text fused or engraved, opaque), still without creating anything: it is slower, so it is computed once, and the first change of a setting goes back to the preview.
5. **OK** creates the text in the part. To edit it afterwards (rotation, offsets, size…), select it and run the macro again: see [section 8](#8-editing-moving-or-putting-back-a-text).

## 3. Settings

<img src="images/dialog_en.png" width="480" alt="The macro window, for a text on a cylinder">

Every box and button of the window has a tooltip (hover the mouse over it).

| Setting | Purpose |
|---|---|
| Source | **Text** (default), or a sketch of the document: see [A sketch instead of a text](#a-sketch-instead-of-a-text). |
| Text | The text to write. **Enter** starts a new line: see [Text on several lines](#text-on-several-lines). |
| Font | `.ttf` or `.otf` file. The last choice is remembered. See [Fonts](#fonts). |
| Text size | Height of capital letters, in mm. |
| Lines | Multi-line text only: lines aligned left, centered or aligned right. |
| Line spacing | Multi-line text only: distance from one line to the next, as a multiple of the text size (1.6 by default). |
| Mirror | Reversed text, readable in a mirror (stamp, mould…). The relief or engraving stays on the right side of the face. |
| Offset X | Moves the text along its reading direction (mm). On a curved face, the move follows the surface. |
| Offset Y | Moves the text towards the top of the letters (mm), following the surface if it is curved. |
| Offset Z | Lifts the text off the face (positive) or sinks it (negative), in mm. |
| Rotation | Rotates the text on the face, in degrees. Used to correct the automatically chosen direction (90°, 180°…). |
| Pad | Raised text, with its height in mm. Checked by default. |
| Pocket | Engraved text, with its depth in mm. |
| Text attached to the face | Curved faces and text in a ring only. See [section 7](#7-frozen-text-or-text-attached-to-the-face). |
| Live preview | Updates the preview as soon as you stop typing or changing a setting (pause of 1.5 s in the Text box, 1 s for the other settings), and as soon as you leave the Text box. |

### Text on several lines

In the **Text** box, **Enter** starts a new line. As soon as the text has two lines or more, two settings become available:

- **Lines**: aligned left, centered or aligned right, relative to each other. Whatever the choice, the block of lines stays centred at the text position; Offset X and Y move it as a whole.
- **Line spacing**: distance from one line to the next, as a multiple of the text size. With 1.6 (the default) and a 4 mm text, the lines are 6.4 mm apart.

Blank lines in the middle of the text are kept (they add space); those at the start and at the end are removed. This works everywhere: planar face (Pad or Pocket), curved face, frozen or attached text.

FreeCAD's ShapeString only writes on one line. For a multi-line text, the ShapeString is therefore computed by the macro, from the same `TextSurfaceWrap.py` file as attached text (see [section 7](#attached-text-box-checked)). Its alignment and spacing are in its properties (group *TextSurface*: `LineAlignment`, `LineSpacing`). A one-line text stays a standard FreeCAD ShapeString.

<img src="images/multiline.png" width="400" alt="Text on three lines on a cylinder">

### Fonts

The macro accepts `.ttf` and `.otf` font files. The **Browse…** button opens a file chooser; the chosen font is remembered in an `.ini` file next to the macro.

Usual font folders:

| System | Folder | Contents |
|---|---|---|
| Windows | `C:\Windows\Fonts` | system fonts |
| Windows | `%LOCALAPPDATA%\Microsoft\Windows\Fonts` | fonts installed for the current user only |
| Linux | `/usr/share/fonts` | system fonts |
| Linux | `/usr/local/share/fonts` | fonts added by the administrator |
| Linux | `~/.local/share/fonts` | user fonts (formerly `~/.fonts`) |

Default font: Arial Bold (`C:\Windows\Fonts\arialbd.ttf`) on Windows, DejaVu Sans Bold (`/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf`) on Linux.

## 4. How the direction and position of the text are chosen

Three things must be decided for a text placed on a face: **where** it is centred, **from which side** it is read (from the outside, not mirrored) and **which way** it is turned on the face (where the top of the letters is). The macro chooses them as follows.

### Reading side: always from the outside

The text is oriented along the **normal pointing out of the material**. It therefore reads correctly when the face is seen from outside the part:

- on the top face of a cube, it reads from above;
- on the bottom face, it reads from below, correctly (not mirrored);
- in a bore, it reads from inside the hole.

Only the **Mirror** box deliberately reverses the text.

### Top of the letters: from the view when the macro is run

On a given face, a text readable from the outside can still be turned four ways. The macro picks the one where **the top of the letters is closest to the top of the screen** when it is run. The text therefore reads from where you are looking at the part.

To keep the text aligned with the part, the top of the letters is never slanted: it is always taken among the directions of the part itself.

- **Planar face**: the top of the letters follows one of the X, Y or Z axes of the Body (one way or the other), as seen on the face. Axes almost perpendicular to the face are ignored.
- **Curved face**: the text is placed either as a ring around the part (like a bottle label), or along the axis (like the writing on a pen).

Without a 3D view, the macro puts the top of the letters towards +Z, or towards +Y if the face is horizontal.

Examples, with the part seen from the front or in isometric view:

| Face | Result |
|---|---|
| Vertical faces of a cube | Horizontal text, top of the letters upwards (+Z). |
| Top of a cube | Top of the letters towards the back (+Y): the text reads when standing in front of the part. |
| Bottom of a cube | Top of the letters towards +Y: reads correctly when looking at the part from below. |
| Upright cylinder | Horizontal text going around the cylinder. |
| Lying cylinder, visible side | Text placed along the axis, like on a pen. |

If the view had been rotated (for example to look at the part from the right), the text is turned to read from the right. In any case, the **Rotation** setting turns it by 90° or 180°.

### Centre of the text

The text is centred **on the clicked point**. Without a click (face selected in the tree), it is centred in the middle of the face.

## 5. Planar faces

The text is a ShapeString attached to the face; the macro then creates a perfectly ordinary PartDesign **Pad** (raised) or **Pocket** (engraved), named `Pad_Text` and `Pocket_Text`; its ShapeString is named `ShapeString_Pad_Text`.

- The text follows the face if it moves. Its centring on the face is computed when it is created.
- With Mirror, the extrusion is reversed (`Reversed`), so that the relief always comes out of the face and the engraving always goes into the material.
- These objects are standard: the file works on any computer, without the macro. Exception: a [multi-line text](#text-on-several-lines), whose ShapeString is computed by the macro (see [section 9](#9-sending-a-file-to-someone)).

### A sketch instead of a text

<img src="images/sketch.png" width="400" alt="A sketch (geometric logo) put on a planar face, with a Pad">

The macro can put a **sketch** in place of the text: a logo, shapes, or a text written with the Sketcher's text tool (FreeCAD 1.2). On a planar face, it does automatically what you would do by hand: attach the sketch to the face, then create a Pad or a Pocket whose profile is the sketch. On a curved face, or in a ring, it wraps the sketch like a text: see [On a curved face or in a ring](#on-a-curved-face-or-in-a-ring) below.

Three ways to choose the sketch:

- select the face, run the macro, then choose the sketch in the **Source** list at the top of the window;
- select the face **and** the sketch in the tree (Ctrl+click), then run the macro;
- select the face **and** click a line of the sketch in the 3D view (the sketch must be visible).

The **Source** list offers the sketches made only of closed outlines; on a curved face or in a ring, open outlines are ignored. The same sketch can be used several times, for example to put the same logo on several faces, and can come from another Body. The list is greyed out when editing a text.

Once the sketch is chosen:

- the Text, Font and Size fields are greyed out: the drawing is changed in the Sketcher;
- the centre of the drawing (centre of its bounding box) goes where a text would go (clicked point), at scale 1:1, with the top of the drawing chosen from the view;
- Offset X / Y / Z, Rotation, Mirror, Pad and Pocket work as for a text, with the same preview;
- choosing **Text** again in the list brings the text back with its settings.

Nothing is changed in the sketch until **OK**. A single Undo (Ctrl+Z) then reverts everything, including the changes made to the sketch.

**On a planar face**, the macro moves the sketch into the Body if needed, attaches it to the centre of the face through a hidden datum point, so that it follows the face even when the part's base drawing moves (position in `AttachmentOffset`), creates the Pad or Pocket, and hides the sketch. The result is a perfectly ordinary PartDesign feature: the file works without the macro. Change the drawing in the Sketcher and the Pad follows it, the Sketcher text included. To change its offsets, rotation, depth, drawing size or face, select its Pad and run the macro, as for a text (see [section 8](#8-editing-moving-or-putting-back-a-text)).

The **Drawing size** box resizes the drawing. If the sketch is already used, belongs to another Body, or is resized, it stays where it is (and at its size): the macro attaches a clone of the sketch to the face instead (`Clone_Pad_Logo`, a Draft clone scaled to the chosen size), which is the profile of the Pad or Pocket. The clone follows every change of the sketch.

#### On a curved face or in a ring

On a cylinder, a cone, a torus, a sphere or a surface of revolution, or [in a ring](#text-in-a-ring-along-a-circular-edge) along a circular edge of a planar face, the sketch is **wrapped** on the face, exactly like a text, with the same settings and the same choice between **frozen** (default) and **attached** text (see [section 7](#7-frozen-text-or-text-attached-to-the-face)). The macro moves the sketch into the Body if needed and hides it; its position does not matter (if it was attached to an object outside the Body, this attachment is removed, as FreeCAD would refuse it). A sketch of another Body, or already used outside a Body, stays where it is: the wrapped text reads a clone of it (`Clone_Pad_Logo`). The **Drawing size** box scales the drawing without changing the sketch.

- **Frozen**: change the drawing in the Sketcher, then run the macro again: the text is put back with the new drawing (see [Putting back a frozen text](#putting-back-a-frozen-text)).
- **Attached**: the wrapped drawing follows the sketch at once.

To edit a wrapped sketch (offsets, rotation, depth, another face…), select it and run the macro, as for a text (see [section 8](#8-editing-moving-or-putting-back-a-text)): the **Source** list shows the sketch, greyed out.

### Text in a ring (along a circular edge)

On a planar face, the text can follow a circle, like the writing around a coin. Select the face **and** one of its circular edges (Ctrl+click), then run the macro. The circular edge **alone** is enough: the macro takes the planar face it borders, and centres the text where you clicked the edge.

If only the face is selected and its outline is round (disc, ring, washer…, even with a notch or a flat: at least 75 % of the outline on the same circle), the macro asks whether to write the text **straight** or **in a ring**. For a ring, a small window then asks you to click, in the 3D view, the circle the text must follow (a full disc has only one: no click needed). Another kind of face (rectangular plate with a hole, for example) is not asked about: select the edge with the face to write around the hole.

The line of the text is bent around the centre of the circle. As on the other faces, **the top of the letters is chosen from the view**, so that the text reads from the screen, like on a coin:

- text in the **upper half** of the circle (on screen): top of the letters towards the outside, the text reads clockwise;
- text in the **lower half**: top of the letters towards the centre, the text reads anticlockwise, without turning the part over;
- text **right on the side** (less than 10° from the horizontal through the centre): the view cannot decide, the top of the letters faces the chosen edge.

The **Top of the letters towards the centre** box shows this choice and reverses it: the text is turned over in place.

The text is centred **where you click** (on the edge, or on the face; without a click: at the top of the screen for the outer edge, at the bottom for the inner edge). It is placed halfway between the chosen edge and the next concentric circle of the face; without such a circle, a little inside the edge. The letters keep their width at the middle of their height: they get slightly wider towards the outside, narrower towards the centre.

<img src="images/ring.png" width="400" alt="Text in a ring: outer edge at the top, read clockwise; at the bottom, top of the letters towards the centre">

In this mode, the settings follow the circle:

| Setting | Purpose |
|---|---|
| Offset X | Slides the text along the circle (mm, measured at the middle of the letters). |
| Offset Y | Moves the text towards the top of the letters (mm), from the chosen edge: at 0, the middle of the letters is on the edge. |
| Rotation | Turns the text around the centre of the circle, in degrees. |
| Top of the letters towards the centre | Checked: top of the letters towards the centre (text read anticlockwise); unchecked: towards the outside. |

As on a cylinder, the text is **frozen** or **attached** (see [section 7](#7-frozen-text-or-text-attached-to-the-face)): the macro stores the face and the edge, and finds them again if FreeCAD renames them. If the circle changes (radius, position), an attached text follows it at once, a frozen text the next time the macro is run.

### Text along a path (sketch line)

On a planar face, the text can follow a line drawn in a sketch: straight lines, arcs, B-splines, joined end to end. Draw the line in a sketch of the part's Body. The line must lie **within the face** when the face is seen from the front: the sketch is in the plane of the face or parallel to it, or the line lies in the plane of a side face, inside its outline. Click the line in the 3D view (or in the Sketcher), then run the macro. The face can also be selected with it (Ctrl+click). The same sketch can hold several lines, for several texts: the text follows the line of the clicked segment, up to the first sharp corner.

If several faces can receive the text, they are shown in colour: click the one to write on. To click the line more easily, hide the part: the macro shows it again.

The text is placed where you click, on the line. In this mode:

| Setting | Purpose |
|---|---|
| Offset X | Slides the text along the line (mm). |
| Offset Y | Distance from the line to the middle of the letters (mm). It follows the text size until you change it. |
| Flip the text | Puts the text on the other side of the line: it then reads the other way. |

As in a ring, the text is **frozen** or **attached** (see [section 7](#7-frozen-text-or-text-attached-to-the-face)). A red message warns when the text goes off the face.

## 6. Curved faces

A PartDesign Pad can only push a flat profile in a straight line. On a curved surface, the macro **wraps** the text:

1. A cylinder or a cone unrolls flat without distortion (like a bottle label or a paper cup). The text is laid on this unrolled surface.
2. Every point of the letter outlines is carried over onto the surface.
3. The letters are thickened perpendicular to the surface, by the requested height or depth. They bite 0.05 mm into the part so that the union is clean.

<img src="images/cone.png" width="400" alt="Text engraved on a cone (Pocket)">

Result:

- **Cylinder**: the letters keep exactly their dimensions.
- **Cone**: the letters keep their size, with a slight fan effect (top of the letters a little wider than the bottom), like text printed on a cup. This comes from the geometry of the cone and is barely visible on a narrow cone.
- **Bore** (hollow cylinder or cone): the text is placed inside and reads from inside.

The way the letters are built on the surface is inspired by *Sketch on surface* from the Curves workbench (Chris_G).

### Torus, sphere and surfaces of revolution

A torus (ring, O-ring groove, handle), a sphere (knob, ball) or any other **surface of revolution** (a sketch turned around an axis: vase, bottle, button…) is accepted too. These surfaces are curved in two directions at once: they cannot be unrolled flat without distortion, like an orange peel. The macro uses an approximate unrolling, which is:

- **exact along the circle** going through the clicked point (around the axis): the text keeps its length on its centre line;
- **exact along the profile** going through that point: the letters keep their height.

Away from these two lines, the letters get slightly wider where the surface moves away from the axis and narrower where it gets closer, as on a cone. The distortion stays small as long as the letters are small compared to the curvature of the surface. In practice:

- **outer side of a torus**, equator of a sphere, belly of a vase: very good result;
- **inner side of a torus** (towards the hole): the letters get narrower towards the hole; a tall text may overlap itself;
- **near the pole of a sphere**: the letters get strongly squeezed. Right on the pole (on the axis), no text can be centred: the macro asks you to click elsewhere.

<p>
  <img src="images/torus.png" width="260" alt="Text on a torus">
  <img src="images/sphere.png" width="260" alt="Text on a sphere">
  <img src="images/revolution.png" width="260" alt="Text on a surface of revolution (vase)">
</p>

A free-form surface (loft, imported B-spline surface) is accepted too: the text is made smaller if needed to stay on the clicked face.

## 7. Frozen text or text attached to the face

On a planar face, the text is always attached to its face: if the part changes, it follows, without running the macro again. There is no box to check: it is an ordinary PartDesign Pad or Pocket, and the file works everywhere.

<table>
  <tr>
    <td width="25%" align="center"><img src="images/flat_1.png" width="190" alt="Text on a planar face"><br>1. A text on the planar top face of a box.</td>
    <td width="25%" align="center"><img src="images/flat_2.png" width="190" alt="Box made taller"><br>2. The height of the box is increased: the text follows the face, without running the macro again.</td>
    <td width="25%"></td>
    <td width="25%"></td>
  </tr>
</table>

On a curved face or for a [text in a ring](#text-in-a-ring-along-a-circular-edge), the **Text attached to the face** box chooses how the text is linked to the part. It is unchecked by default.

<table>
  <tr>
    <td width="25%" align="center"><img src="images/attach_1.png" width="190" alt="Frozen and attached texts"><br>3. Two texts on a cylinder: the top one frozen, the bottom one attached.</td>
    <td width="25%" align="center"><img src="images/attach_2.png" width="190" alt="Radius reduced"><br>4. The radius is reduced (view turned): the attached text follows, the frozen text stays where it was, in the void.</td>
    <td width="25%" align="center"><img src="images/attach_3.png" width="190" alt="Radius increased"><br>5. The radius is increased: the attached text follows, the frozen text has sunk into the part.</td>
    <td width="25%" align="center"><img src="images/attach_4.png" width="190" alt="Frozen text recomputed"><br>6. The macro is run again (even with nothing selected): the frozen text is recomputed and back on the surface. A window lists the texts put back.</td>
  </tr>
</table>

### Frozen text (box unchecked, recommended)

The text is computed only once, when you click OK. The macro creates:

- `Shape_Pad_Text` (or `Shape_Pocket_Text`): the shape of the letters, hidden;
- `Fuse_Pad_Text` (or `Cut_Pocket_Text`): a PartDesign **Boolean** that adds it to the part (or removes it);
- `ShapeString_Pad_Text` (or `ShapeString_Pocket_Text`): the ShapeString of the text, hidden, just before the Boolean in the tree. It keeps the content, the font and the size, with their possible links (spreadsheet cell…). Its attachment and placement are not used: the position of the text comes from the macro settings;
- `Fuse_Pad_Text_Frame`: a hidden coordinate system on the bottom circle of the face (on the circle of a text in a ring, on the seam of a sphere): the letters follow it when the part is moved or turned.

The text settings (face, position, direction, depth…) are stored in the properties of the Boolean (group *TextSurface*, read-only).

These are standard FreeCAD objects: **the file works on any computer**. On the other hand, the text no longer reads the face: if its shape changes afterwards (radius, cone angle…), the text stays where it was. It may then float above the surface or sink into it. Likewise, changing the ShapeString (text, size, for example from a cell) does not change the letters. To update the text, just run the macro again (see [section 8](#8-editing-moving-or-putting-back-a-text)).

### Attached text (box checked)

The text stays linked to the face. If the part is modified, it is recomputed and follows the surface. Its settings can also be changed later in the property panel (group *TextSurface*), or by changing the content of the hidden ShapeString it is built from.

The object created is a PartDesign feature written in Python (`PartDesign::FeatureAdditivePython` or `FeatureSubtractivePython`). It sits in the Body like a Pad, but **its computation lives in the macro code**.

A FreeCAD file does not store this code: only the computed shape and the name of the module that computes it. For security reasons, when opening a file FreeCAD only loads code from FreeCAD itself or from an installed addon. This is why, when an attached text is validated, the macro **copies the file `TextSurfaceWrap.py` into the `Mod/TextSurfaceWrap` folder of the FreeCAD profile** (on Windows: `%APPDATA%\FreeCAD\v1-1\Mod\TextSurfaceWrap`, the number depending on the FreeCAD version). This file is a copy of the macro, updated automatically when the macro changes.

When the box is checked, a warning window explains these two modes and the risk described in [section 9](#9-sending-a-file-to-someone). The default button is to refuse.

## 8. Editing, moving or putting back a text

### Editing a text

Select a text created by the macro, then run the macro. To select it: click its letters in the 3D view, or the text in the tree (its `Pad_Text`, `Fuse_Pad_Text`, `Wrap_Pad_Text`… feature, or its ShapeString).

The window opens, titled **Edit text**, with the current settings of the text: content (on one or several lines), font, size, line alignment and spacing, Offset X / Y / Z, rotation, mirror, depth. Change them, check the preview, then **OK** updates the text. A single Undo (Ctrl+Z) reverts the change.

The existing text is modified in place, it is not recreated: **its links are kept**. If the size or the content is driven by an expression (a spreadsheet cell, for example), the corresponding field is greyed out in the window, and its tooltip shows the expression: it is the source (the cell) that must be changed.

Pad or Pocket, frozen or attached text: these choices do not change when editing. To change type, create a new text.

### Moving a text to another face

Select the text (click its letters) **and** the new face, then run the macro. The text is placed on the new face like a new text: centred on the clicked point, oriented from the view. Its other settings are kept.

A text can only be moved to a face of the same type:

- from a planar face to another planar face;
- from a curved face to another curved face;
- a text in a ring: select the text, the planar face **and** the circular edge to follow. To change only the edge (from the outer edge to the inner edge, for example), select the text and the new edge.

To go from a planar face to a curved one, or the other way round, create a new text.

The new face must exist before the text in the Body tree (otherwise the text would depend on itself). A face clicked on the final part is automatically found again on the part as it was just before the text.

Tip: in the tree, clicking an object and then a face of that same object in the 3D view keeps only the face. To select the text and its new face, click the letters of the text in the 3D view instead.

### Putting back a frozen text

A frozen text does not follow changes of shape of its face (see [section 7](#7-frozen-text-or-text-attached-to-the-face)). Every time the macro is run, it checks the frozen texts of the active document and recomputes, without asking, those that are out of date:

- **text, size or font changed**: the ShapeString has changed, for example because a spreadsheet cell has changed;
- **no longer on its face**: the part has been modified under the text (radius, height…).

The letters are recomputed with the stored settings and laid back on their face (found again by its position if FreeCAD renamed it). The Report view lists the recomputed texts, and a single Undo (Ctrl+Z) reverts this update. A window then lists the texts put back (frozen texts recomputed, and texts on a planar face whose face was found again), with the reason for each. If a face or a text was selected, the macro then carries on as usual; if nothing was selected, it stops there: running the macro with nothing selected is therefore a way to update the texts.

If the face of a frozen text cannot be found, a window says so: then select the text and its new face, and run the macro again.

If FreeCAD loses the circle of a frame (`…_Frame` in error), run the macro again: it attaches it again.

Each new text is laid on the selected part, not on the texts already there: deleting or editing a text does not affect the others.

Frozen texts created with a version of the macro older than this feature did not store their settings: they cannot be edited and must be recreated once.

## 9. Sending a file to someone

- **Planar faces and frozen text**: no precaution needed, the file works everywhere.
- **Multi-line text on a planar face**: on a computer where the macro has never been run, the text is displayed and still follows changes to the part, but its content (text, size, font, alignment, spacing) can no longer be changed: the macro computes it. Running the macro once is enough to make it editable again (see below).
- **Attached text**: on a computer where the macro has never been run,
  - the text will **not** be recomputed;
  - any change made **before** the text (radius, height…) will be **lost** in the final part, **without any error message**;
  - the features placed **after** the text will be computed on an outdated part;
  - the part will look correct, but it will be wrong.

  Only a message in the Report view, when the file is opened, reports the problem (*blocked import of module 'TextSurfaceWrap'*).

**To repair**, the person who receives the file runs the macro once, **with the file open**: opening it and closing it is enough. The macro detects the attached and multi-line texts that lost their computation, copies `TextSurfaceWrap.py` into the folder given in [section 7](#attached-text-box-checked), reactivates the texts and recomputes the part, without reopening the file. If no face is selected, it simply shows the number of reactivated texts. Later openings work normally.

## 10. Known limitations

- On a free-form surface, the text must stay on the clicked face: it is made smaller if needed.
- A text longer than the circumference of a cylinder, or than the circle of a text in a ring, overlaps itself.
- The direction of the text is chosen from the view when the macro is run: rotate the view before running it, or use the Rotation setting.

---

# TextSurface — version française

<img src="TextSurface.svg" width="64" alt="Icône TextSurface">

> 🇬🇧 **English version**: [at the top of this document](#textsurface).

> ⚠️ **Version bêta** : elle fonctionne bien dans nos essais, mais elle est encore jeune. Gardez une copie de votre fichier avant de l'essayer, et dites-nous ce qui ne va pas ([Issues](https://github.com/2cv001/TextSurface/issues)) : chaque retour aide à l'améliorer. Merci !

Macro FreeCAD qui écrit un texte d'une ou plusieurs lignes en relief ou en gravure sur une face d'une pièce PartDesign : face plane, cylindre, cône, tore, sphère, surface de révolution ou surface libre (lissage, B-spline importée). Sur une face plane, le texte peut aussi suivre un cercle, en anneau, ou un trait dessiné dans une esquisse. Sur toutes ces faces, le texte peut être remplacé par une esquisse (logo, formes, texte du Sketcher).

On sélectionne une face, on lance la macro, on règle le texte dans la fenêtre (aperçu en direct possible), et on valide.

<p>
  <img src="images/announce_examples.png" alt="Exemples de texte : face plane, plusieurs lignes, gravure sur un cône, tore, en anneau, surface de révolution">
  <img src="images/announce_sketches.png" alt="Exemples d'esquisse (logo) sur les mêmes faces">
  <img src="images/announce_freeform.png" width="600" alt="Textes et esquisses sur une pièce de forme libre">
</p>

## Sommaire

1. [Installation](#1-installation)
2. [Utilisation](#2-utilisation)
3. [Les réglages](#3-les-réglages)
4. [Comment choisir la direction et l'emplacement du texte](#4-comment-choisir-la-direction-et-lemplacement-du-texte)
5. [Faces planes](#5-faces-planes)
6. [Faces courbes](#6-faces-courbes)
7. [Texte figé ou texte attaché à la face](#7-texte-figé-ou-texte-attaché-à-la-face)
8. [Modifier, déplacer ou remettre en place un texte](#8-modifier-déplacer-ou-remettre-en-place-un-texte)
9. [Envoyer un fichier à quelqu'un](#9-envoyer-un-fichier-à-quelquun)
10. [Limites connues](#10-limites-connues)

---

## 1. Installation

- Copier `TextSurface.FCMacro` dans le dossier des macros de FreeCAD (pour connaître ce dossier : menu *Macro → Macros…* ).
- Facultatif : télécharger aussi [`TextSurface.svg`](https://raw.githubusercontent.com/2cv001/TextSurface/main/TextSurface.svg) (l'icône ci-dessus) dans ce dossier, pour donner cette icône au bouton de la macro dans une barre d'outils (*Macro → Macros…*, choisir la macro, puis **Barre d'outils** ; ou *Outils → Personnaliser → Macros*, champ *Icône*).
- Le bouton **Aide** de la macro ouvre ce document sur GitHub, dans le navigateur.
- FreeCAD 1.1 ou plus récent. Testé avec FreeCAD 1.1, 1.2 (développement) et 26.3.

## 2. Utilisation

1. Dans un Body PartDesign, cliquer sur la face où écrire : une face plane, ou une face courbe (cylindre, cône, tore, sphère, surface de révolution, surface libre).
   - Le texte est centré **à l'endroit du clic**.
   - Pour écrire **en anneau** sur une face plane, sélectionner aussi (Ctrl+clic) une de ses arêtes circulaires, ou cliquer seulement cette arête : voir [Texte en anneau](#texte-en-anneau-le-long-dune-arête-circulaire). Sur une face ronde (disque, anneau), la macro pose de toute façon la question.
   - Pour écrire **le long d'un trait** dessiné dans une esquisse, cliquer ce trait : voir [Texte le long d'un tracé](#texte-le-long-dun-tracé-trait-desquisse).
   - Pour poser une **esquisse** sur la face à la place d'un texte, la choisir dans la liste **Source** de la fenêtre, ou la sélectionner aussi (Ctrl+clic) : voir [Une esquisse à la place du texte](#une-esquisse-à-la-place-du-texte).
2. Lancer la macro. Le texte (ou son aperçu sur une face courbe) apparaît, avec la fenêtre de réglages.
3. Saisir le texte (**Entrée** passe à la ligne), choisir la police, la taille, Pad (relief) ou Cavité (gravure)…
4. **Aperçu en temps réel** est coché par défaut : l'aperçu suit tout seul vos changements. Décochez-le pour retrouver le bouton **Aperçu** et ne mettre l'aperçu à jour que quand vous cliquez dessus. **Voir le résultat** montre la pièce telle qu'elle sera après Valider (texte soudé ou gravé, opaque), toujours sans rien créer : plus lent, il est calculé une seule fois, et le premier changement de réglage revient à l'aperçu.
5. **Valider** crée le texte dans la pièce. Pour le modifier ensuite (rotation, décalages, taille…), le sélectionner et relancer la macro : voir la [section 8](#8-modifier-déplacer-ou-remettre-en-place-un-texte).

## 3. Les réglages

<img src="images/dialog_fr.png" width="480" alt="La fenêtre de la macro, pour un texte sur un cylindre">

Chaque case et chaque bouton de la fenêtre a une bulle d'aide (laisser la souris dessus).

| Réglage | Rôle |
|---|---|
| Source | **Texte** (par défaut), ou une esquisse du document : voir [Une esquisse à la place du texte](#une-esquisse-à-la-place-du-texte). |
| Texte | Le texte à écrire. **Entrée** passe à la ligne : voir [Texte sur plusieurs lignes](#texte-sur-plusieurs-lignes). |
| Police | Fichier `.ttf` ou `.otf`. Le dernier choix est mémorisé. Voir [Polices](#polices). |
| Taille du texte | Hauteur des majuscules, en mm. |
| Lignes | Texte sur plusieurs lignes seulement : lignes alignées à gauche, centrées ou alignées à droite. |
| Interligne | Texte sur plusieurs lignes seulement : distance d'une ligne à la suivante, en multiple de la taille du texte (1,6 par défaut). |
| Miroir | Texte à l'envers, lisible dans un miroir (tampon, moule…). Le relief ou la gravure restent du bon côté de la face. |
| Offset X | Décale le texte dans son sens de lecture (mm). Sur une face courbe, le déplacement suit la surface. |
| Offset Y | Décale le texte vers le haut des lettres (mm), en suivant la surface si elle est courbe. |
| Offset Z | Décolle le texte de la face (positif) ou l'enfonce (négatif), en mm. |
| Rotation | Fait tourner le texte sur la face, en degrés. Sert à corriger le sens choisi automatiquement (90°, 180°…). |
| Pad | Texte en relief, avec sa hauteur en mm. Coché par défaut. |
| Cavité | Texte gravé, avec sa profondeur en mm. |
| Texte attaché à la face | Faces courbes et texte en anneau uniquement. Voir la [section 7](#7-texte-figé-ou-texte-attaché-à-la-face). |
| Aperçu en temps réel | Met l'aperçu à jour dès qu'on s'arrête de taper ou de changer un réglage (pause de 1,5 s dans la case Texte, 1 s pour les autres réglages), et dès qu'on quitte la case Texte. |

### Texte sur plusieurs lignes

Dans la case **Texte**, **Entrée** passe à la ligne. Dès que le texte a au moins deux lignes, deux réglages deviennent disponibles :

- **Lignes** : alignées à gauche, centrées ou alignées à droite, les unes par rapport aux autres. Quel que soit le choix, le bloc de lignes reste centré à l'endroit du texte ; Offset X et Y le déplacent en entier.
- **Interligne** : distance d'une ligne à la suivante, en multiple de la taille du texte. Avec 1,6 (la valeur par défaut) et un texte de 4 mm, les lignes sont espacées de 6,4 mm.

Les lignes vides au milieu du texte sont gardées (elles ajoutent de l'espace) ; celles du début et de la fin sont retirées. Cela fonctionne partout : face plane (Pad ou Cavité), face courbe, texte figé ou attaché.

Le ShapeString de FreeCAD n'écrit que sur une ligne. Pour un texte sur plusieurs lignes, le ShapeString est donc calculé par la macro, depuis le même fichier `TextSurfaceWrap.py` que le texte attaché (voir la [section 7](#texte-attaché-case-cochée)). Son alignement et son interligne sont dans ses propriétés (groupe *TextSurface* : `LineAlignment`, `LineSpacing`). Un texte d'une seule ligne reste un ShapeString FreeCAD standard.

<img src="images/multiline.png" width="400" alt="Texte sur trois lignes sur un cylindre">

### Polices

La macro accepte les fichiers de police `.ttf` et `.otf`. Le bouton **Choisir…** ouvre un sélecteur de fichier ; la police choisie est mémorisée dans un fichier `.ini` à côté de la macro.

Dossiers habituels des polices :

| Système | Dossier | Contenu |
|---|---|---|
| Windows | `C:\Windows\Fonts` | polices du système |
| Windows | `%LOCALAPPDATA%\Microsoft\Windows\Fonts` | polices installées pour l'utilisateur seul |
| Linux | `/usr/share/fonts` | polices du système |
| Linux | `/usr/local/share/fonts` | polices ajoutées par l'administrateur |
| Linux | `~/.local/share/fonts` | polices de l'utilisateur (anciennement `~/.fonts`) |

Police par défaut : Arial Bold (`C:\Windows\Fonts\arialbd.ttf`) sous Windows, DejaVu Sans Bold (`/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf`) sous Linux.

## 4. Comment choisir la direction et l'emplacement du texte

Un texte posé sur une face a trois choses à décider : **où** il est centré, **de quel côté** il se lit (de l'extérieur, pas en miroir) et **dans quel sens** il est tourné sur la face (où est le haut des lettres). La macro les choisit ainsi.

### Le côté de lecture : toujours depuis l'extérieur

Le texte est orienté selon la **normale qui sort de la matière**. Il se lit donc à l'endroit quand on regarde la face depuis l'extérieur de la pièce :

- sur la face du dessus d'un cube, il se lit d'en haut ;
- sur la face du dessous, il se lit d'en dessous, à l'endroit (pas en miroir) ;
- dans un alésage, il se lit depuis l'intérieur du trou.

Seule la case **Miroir** inverse volontairement le texte.

### Le haut des lettres : d'après la vue au moment du lancement

Sur une face donnée, un texte lisible de l'extérieur peut encore être tourné dans quatre sens. La macro choisit celui dont **le haut des lettres est le plus proche du haut de l'écran** au moment où elle est lancée. Le texte se lit donc depuis l'endroit d'où l'on regarde la pièce.

Pour que le texte reste bien aligné sur la pièce, le haut des lettres n'est jamais en biais : il est toujours pris parmi les directions de la pièce elle-même.

- **Face plane** : le haut des lettres suit l'un des axes X, Y ou Z du Body (dans un sens ou dans l'autre), tel qu'il apparaît sur la face. Les axes presque perpendiculaires à la face sont ignorés.
- **Face courbe** : le texte est posé soit en anneau, autour de la pièce (comme une étiquette de bouteille), soit dans le sens de l'axe (comme l'inscription sur un stylo).

Sans vue 3D, la macro met le haut des lettres vers +Z, ou vers +Y si la face est horizontale.

Exemples, avec la pièce vue de face ou en vue isométrique :

| Face | Résultat |
|---|---|
| Faces verticales d'un cube | Texte horizontal, haut des lettres vers le haut (+Z). |
| Dessus d'un cube | Haut des lettres vers l'arrière (+Y) : le texte se lit en se plaçant devant la pièce. |
| Dessous d'un cube | Haut des lettres vers +Y : lisible à l'endroit en regardant la pièce par-dessous. |
| Cylindre debout | Texte horizontal qui fait le tour du cylindre. |
| Cylindre couché, côté visible | Texte posé dans le sens de l'axe, comme sur un stylo. |

Si la vue avait été tournée (par exemple pour regarder la pièce depuis la droite), le texte est tourné pour se lire depuis la droite. Dans tous les cas, le réglage **Rotation** permet de le tourner de 90° ou 180°.

### Le centre du texte

Le texte est centré **sur le point cliqué**. Sans clic (face sélectionnée dans l'arborescence), il est centré au milieu de la face.

## 5. Faces planes

Le texte est un ShapeString attaché à la face, puis la macro crée un **Pad** (relief) ou une **Cavité** (gravure) PartDesign tout à fait ordinaires, nommés `Pad_Text` et `Pocket_Text` ; leur ShapeString s'appelle `ShapeString_Pad_Text`.

- Le texte suit la face si elle se déplace. Son centrage sur la face est calculé à la création.
- Avec Miroir, l'extrusion est inversée (`Reversed`), pour que le relief sorte toujours de la face et que la gravure entre toujours dans la matière.
- Ces objets sont standard : le fichier fonctionne sur n'importe quel ordinateur, sans la macro. Exception : un [texte sur plusieurs lignes](#texte-sur-plusieurs-lignes), dont le ShapeString est calculé par la macro (voir la [section 9](#9-envoyer-un-fichier-à-quelquun)).

### Une esquisse à la place du texte

<img src="images/sketch.png" width="400" alt="Une esquisse (logo géométrique) posée sur une face plane, avec un Pad">

La macro peut poser une **esquisse** à la place du texte : un logo, des formes, ou un texte écrit avec l'outil texte du Sketcher (FreeCAD 1.2). Sur une face plane, elle fait automatiquement ce qu'on ferait à la main : attacher l'esquisse à la face, puis créer un Pad ou une Cavité dont le profil est l'esquisse. Sur une face courbe, ou en anneau, elle enroule l'esquisse comme un texte : voir [Sur une face courbe ou en anneau](#sur-une-face-courbe-ou-en-anneau) plus bas.

Trois façons de choisir l'esquisse :

- sélectionner la face, lancer la macro, puis choisir l'esquisse dans la liste **Source**, en haut de la fenêtre ;
- sélectionner la face **et** l'esquisse dans l'arborescence (Ctrl+clic), puis lancer la macro ;
- sélectionner la face **et** cliquer sur un trait de l'esquisse dans la vue 3D (l'esquisse doit être visible).

La liste **Source** propose les esquisses faites uniquement de contours fermés ; sur une face courbe ou en anneau, les contours ouverts sont ignorés. Une même esquisse peut servir plusieurs fois, par exemple pour mettre le même logo sur plusieurs faces, et peut venir d'un autre Body. La liste est grisée quand on modifie un texte.

Une fois l'esquisse choisie :

- les champs Texte, Police et Taille sont grisés : le dessin se modifie dans le Sketcher ;
- le centre du dessin (centre de son encombrement) va là où irait un texte (point cliqué), à l'échelle 1:1, avec le haut du dessin choisi d'après la vue ;
- Offset X / Y / Z, Rotation, Miroir, Pad et Cavité fonctionnent comme pour un texte, avec le même aperçu ;
- revenir à **Texte** dans la liste fait réapparaître le texte avec ses réglages.

Rien n'est modifié dans l'esquisse avant **Valider**. Un seul Annuler (Ctrl+Z) défait ensuite tout, y compris les changements faits à l'esquisse.

**Sur une face plane**, la macro range l'esquisse dans le Body si besoin, l'attache au centre de la face par un point de référence caché, pour qu'elle suive la face même si le dessin de base de la pièce bouge (position dans `AttachmentOffset`), crée le Pad ou la Cavité et cache l'esquisse. Le résultat est une fonction PartDesign tout à fait ordinaire : le fichier fonctionne sans la macro. On modifie le dessin dans le Sketcher et le Pad suit, texte du Sketcher compris. Pour changer ses décalages, sa rotation, sa profondeur, la taille du dessin ou sa face, sélectionner son Pad et lancer la macro, comme pour un texte (voir la [section 8](#8-modifier-déplacer-ou-remettre-en-place-un-texte)).

La case **Taille du dessin** change la taille du dessin. Si l'esquisse sert déjà, appartient à un autre Body, ou change de taille, elle reste où elle est (et à sa taille) : la macro attache à la face un clone de l'esquisse (`Clone_Pad_Logo`, un clone Draft mis à la taille choisie), qui sert de profil au Pad ou à la Cavité. Le clone suit toute modification de l'esquisse.

#### Sur une face courbe ou en anneau

Sur un cylindre, un cône, un tore, une sphère ou une surface de révolution, ou [en anneau](#texte-en-anneau-le-long-dune-arête-circulaire) le long d'une arête circulaire d'une face plane, l'esquisse est **enroulée** sur la face, exactement comme un texte, avec les mêmes réglages et le même choix entre texte **figé** (par défaut) et texte **attaché** (voir la [section 7](#7-texte-figé-ou-texte-attaché-à-la-face)). La macro range l'esquisse dans le Body si besoin et la cache ; sa position ne compte pas (si elle était attachée à un objet hors du Body, cette attache est retirée, car FreeCAD la refuserait). Une esquisse d'un autre Body, ou déjà utilisée hors d'un Body, reste où elle est : le texte enroulé lit un clone de l'esquisse (`Clone_Pad_Logo`). La case **Taille du dessin** met le dessin à l'échelle sans modifier l'esquisse.

- **Figé** : on modifie le dessin dans le Sketcher, puis on relance la macro : le texte est remis en place avec le nouveau dessin (voir [Remettre en place un texte figé](#remettre-en-place-un-texte-figé)).
- **Attaché** : le dessin enroulé suit tout de suite l'esquisse.

Pour modifier une esquisse enroulée (décalages, rotation, profondeur, autre face…), la sélectionner et lancer la macro, comme pour un texte (voir la [section 8](#8-modifier-déplacer-ou-remettre-en-place-un-texte)) : la liste **Source** montre l'esquisse, grisée.

### Texte en anneau (le long d'une arête circulaire)

Sur une face plane, le texte peut suivre un cercle, comme l'inscription autour d'une pièce de monnaie. Sélectionner la face **et** une de ses arêtes circulaires (Ctrl+clic), puis lancer la macro. L'arête circulaire **seule** suffit : la macro prend la face plane qu'elle borde, et centre le texte à l'endroit du clic sur l'arête.

Si seule la face est sélectionnée et que son contour est rond (disque, anneau, rondelle…, même avec une encoche ou un méplat : au moins 75 % du contour sur un même cercle), la macro demande s'il faut écrire le texte **droit** ou **en anneau**. Pour l'anneau, une petite fenêtre demande ensuite de cliquer, dans la vue 3D, sur le cercle que le texte doit suivre (un disque plein n'en a qu'un : pas de clic à faire). Pour une autre face (plaque rectangulaire percée, par exemple), la question n'est pas posée : sélectionner l'arête avec la face pour écrire autour du trou.

La ligne du texte est courbée autour du centre du cercle. Comme sur les autres faces, **le haut des lettres est choisi d'après la vue**, pour que le texte se lise depuis l'écran, comme sur une pièce de monnaie :

- texte dans la **moitié haute** du cercle (à l'écran) : haut des lettres vers l'extérieur, le texte se lit dans le sens des aiguilles d'une montre ;
- texte dans la **moitié basse** : haut des lettres vers le centre, le texte se lit dans l'autre sens, sans retourner la pièce ;
- texte **pile sur le côté** (à moins de 10° de l'horizontale passant par le centre) : la vue ne départage pas, le haut des lettres regarde l'arête choisie.

La case **Haut des lettres vers le centre** montre ce choix et permet de l'inverser : le texte est retourné sur place.

Le texte est centré **à l'endroit du clic** (sur l'arête, ou sur la face ; sans clic : en haut de l'écran pour le bord extérieur, en bas pour le bord intérieur). Il est placé à mi-chemin entre l'arête choisie et le cercle concentrique suivant de la face ; sans un tel cercle, un peu en retrait de l'arête. Les lettres gardent leur largeur au milieu de leur hauteur : elles s'élargissent un peu vers l'extérieur, se resserrent vers le centre.

<img src="images/ring.png" width="400" alt="Texte en anneau : en haut, lu dans le sens des aiguilles d'une montre ; en bas, haut des lettres vers le centre">

Dans ce mode, les réglages suivent le cercle :

| Réglage | Rôle |
|---|---|
| Offset X | Fait glisser le texte le long du cercle (mm, mesurés au milieu des lettres). |
| Offset Y | Décale le texte vers le haut des lettres (mm), à partir de l'arête choisie : à 0, le milieu des lettres est sur l'arête. |
| Rotation | Fait tourner le texte autour du centre du cercle, en degrés. |
| Haut des lettres vers le centre | Cochée : haut des lettres vers le centre (texte lu dans le sens inverse des aiguilles d'une montre) ; décochée : vers l'extérieur. |

Comme sur un cylindre, le texte est **figé** ou **attaché** (voir la [section 7](#7-texte-figé-ou-texte-attaché-à-la-face)) : la macro mémorise la face et l'arête, et les retrouve si FreeCAD les renomme. Si le cercle change (rayon, position), un texte attaché le suit aussitôt, un texte figé au prochain lancement de la macro.

### Texte le long d'un tracé (trait d'esquisse)

Sur une face plane, le texte peut suivre un trait dessiné dans une esquisse : droites, arcs, B-splines, mis bout à bout. Dessiner le trait dans une esquisse du Body de la pièce. Le trait doit se trouver **à l'intérieur de la face** quand on regarde la face de face : l'esquisse est dans le plan de la face ou parallèle à lui, ou bien le trait est dans le plan d'une face de côté, à l'intérieur de son contour. Cliquer le trait dans la vue 3D (ou dans le Sketcher), puis lancer la macro. On peut aussi sélectionner la face avec (Ctrl+clic). Une même esquisse peut contenir plusieurs traits, pour plusieurs textes : le texte suit la ligne du segment cliqué, jusqu'au premier angle vif.

Si plusieurs faces peuvent recevoir le texte, elles s'affichent en couleur : cliquer celle où écrire. Pour cliquer le trait plus facilement, masquer la pièce : la macro la réaffiche.

Le texte est placé à l'endroit du clic, sur le trait. Dans ce mode :

| Réglage | Rôle |
|---|---|
| Offset X | Fait glisser le texte le long du trait (mm). |
| Offset Y | Distance entre le trait et le milieu des lettres (mm). Elle suit la taille du texte tant qu'on ne la change pas. |
| Retourner le texte | Fait passer le texte de l'autre côté du trait : il se lit alors dans l'autre sens. |

Comme en anneau, le texte est **figé** ou **attaché** (voir la [section 7](#7-texte-figé-ou-texte-attaché-à-la-face)). Un message rouge prévient quand le texte sort de la face.

## 6. Faces courbes

Un Pad PartDesign ne sait pousser qu'un profil plat en ligne droite. Sur une surface courbe, la macro **enroule** le texte :

1. Un cylindre ou un cône se déroule à plat sans déformation (comme une étiquette de bouteille ou un gobelet en carton). Le texte est posé sur ce déroulé.
2. Chaque point des contours des lettres est reporté sur la surface.
3. Les lettres sont épaissies perpendiculairement à la surface, sur la hauteur ou la profondeur demandée. Elles mordent de 0,05 mm dans la pièce pour que l'assemblage soit net.

<img src="images/cone.png" width="400" alt="Texte gravé sur un cône (Cavité)">

Résultat :

- **Cylindre** : les lettres gardent exactement leurs dimensions.
- **Cône** : les lettres gardent leur taille, avec un léger effet d'éventail (le haut des lettres un peu plus large que le bas), comme le texte imprimé sur un gobelet. C'est imposé par la géométrie du cône et à peine visible sur un cône peu ouvert.
- **Alésage** (cylindre ou cône creux) : le texte est posé à l'intérieur et se lit depuis l'intérieur.

La méthode de construction des lettres sur la surface s'inspire de *Sketch on surface* de l'atelier Curves (Chris_G).

### Tore, sphère et surfaces de révolution

Un tore (anneau, gorge de joint, poignée), une sphère (bouton, boule) ou toute autre **surface de révolution** (esquisse tournée autour d'un axe : vase, bouteille, bouton…) sont aussi acceptés. Ces surfaces sont courbées dans deux directions à la fois : elles ne se déroulent pas à plat sans déformation, comme une peau d'orange. La macro utilise un déroulé approché, qui est :

- **exact le long du cercle** qui passe par le point cliqué (autour de l'axe) : le texte garde sa longueur sur sa ligne médiane ;
- **exact le long du profil** qui passe par ce point : les lettres gardent leur hauteur.

En s'éloignant de ces deux lignes, les lettres s'élargissent un peu là où la surface s'éloigne de l'axe, et se resserrent là où elle s'en rapproche, comme sur un cône. La déformation reste faible tant que les lettres sont petites devant la courbure de la surface. En pratique :

- **côté extérieur d'un tore**, équateur d'une sphère, ventre d'un vase : très bon résultat ;
- **côté intérieur d'un tore** (vers le trou) : les lettres se resserrent vers le trou ; un texte haut peut se chevaucher ;
- **près du pôle d'une sphère** : les lettres sont fortement resserrées. Pile sur le pôle (sur l'axe), aucun texte ne peut être centré : la macro demande de cliquer ailleurs.

<p>
  <img src="images/torus.png" width="260" alt="Texte sur un tore">
  <img src="images/sphere.png" width="260" alt="Texte sur une sphère">
  <img src="images/revolution.png" width="260" alt="Texte sur une surface de révolution (vase)">
</p>

Une surface libre (lissage, surface B-spline importée) est aussi acceptée : le texte est réduit si besoin pour rester sur la face cliquée.

## 7. Texte figé ou texte attaché à la face

Sur une face plane, le texte est toujours attaché à sa face : si la pièce change, il suit, sans relancer la macro. Aucune case à cocher : c'est un Pad ou une Cavité PartDesign ordinaire, et le fichier fonctionne partout.

<table>
  <tr>
    <td width="25%" align="center"><img src="images/flat_1.png" width="190" alt="Texte sur une face plane"><br>1. Un texte sur la face plane du dessus d'un pavé.</td>
    <td width="25%" align="center"><img src="images/flat_2.png" width="190" alt="Pavé rehaussé"><br>2. La hauteur du pavé est augmentée : le texte suit la face, sans relancer la macro.</td>
    <td width="25%"></td>
    <td width="25%"></td>
  </tr>
</table>

Sur une face courbe ou pour un [texte en anneau](#texte-en-anneau-le-long-dune-arête-circulaire), la case **Texte attaché à la face** permet de choisir comment le texte est lié à la pièce. Elle est décochée par défaut.

<table>
  <tr>
    <td width="25%" align="center"><img src="images/attach_1.png" width="190" alt="Textes figé et attaché"><br>3. Deux textes sur un cylindre : celui du haut figé, celui du bas attaché.</td>
    <td width="25%" align="center"><img src="images/attach_2.png" width="190" alt="Rayon réduit"><br>4. Le rayon est réduit (vue tournée) : le texte attaché suit, le texte figé reste où il était, dans le vide.</td>
    <td width="25%" align="center"><img src="images/attach_3.png" width="190" alt="Rayon agrandi"><br>5. Le rayon est agrandi : le texte attaché suit, le texte figé s'est enfoncé dans la pièce.</td>
    <td width="25%" align="center"><img src="images/attach_4.png" width="190" alt="Texte figé recalculé"><br>6. La macro est relancée (même sans rien sélectionner) : le texte figé est recalculé et revient sur la surface. Une fenêtre liste les textes remis en place.</td>
  </tr>
</table>

### Texte figé (case décochée, recommandé)

Le texte est calculé une seule fois, au moment où l'on valide. La macro crée :

- `Shape_Pad_Text` (ou `Shape_Pocket_Text`) : la forme des lettres, cachée ;
- `Fuse_Pad_Text` (ou `Cut_Pocket_Text`) : un **Booléen** PartDesign qui l'ajoute à la pièce (ou l'en retire) ;
- `ShapeString_Pad_Text` (ou `ShapeString_Pocket_Text`) : le ShapeString du texte, caché, juste avant le Booléen dans l'arbre. Il garde le contenu, la police et la taille, avec leurs éventuels liens (cellule de tableur…). Son accroche et son placement ne servent pas : la position du texte vient des réglages de la macro ;
- `Fuse_Pad_Text_Frame` : un système de coordonnées caché, sur le cercle du bas de la face (sur le cercle d'un texte en anneau, sur la couture d'une sphère) : les lettres le suivent quand la pièce est déplacée ou tournée.

Les réglages du texte (face, position, sens, profondeur…) sont notés dans les propriétés du Booléen (groupe *TextSurface*, en lecture seule).

Ce sont des objets FreeCAD standard : **le fichier fonctionne sur n'importe quel ordinateur**. En contrepartie, le texte ne lit plus la face : si sa forme change ensuite (rayon, angle du cône…), le texte reste où il était. Il peut alors flotter au-dessus de la surface ou s'y enfoncer. De même, changer le ShapeString (texte, taille, par exemple depuis une cellule) ne modifie pas les lettres. Pour remettre le texte à jour, il suffit de relancer la macro (voir la [section 8](#8-modifier-déplacer-ou-remettre-en-place-un-texte)).

### Texte attaché (case cochée)

Le texte reste lié à la face. Si l'on modifie la pièce, il se recalcule et suit la surface. On peut aussi modifier plus tard ses réglages dans le panneau des propriétés (groupe *TextSurface*), ou changer le contenu du ShapeString caché qui lui sert de source.

L'objet créé est une fonction PartDesign écrite en Python (`PartDesign::FeatureAdditivePython` ou `FeatureSubtractivePython`). Elle se place dans le Body comme un Pad, mais **son calcul est dans le code de la macro**.

Un fichier FreeCAD n'enregistre pas ce code : seulement la forme calculée et le nom du module qui la calcule. Par sécurité, FreeCAD n'accepte de charger à l'ouverture d'un fichier que du code de FreeCAD ou d'un addon installé. C'est pourquoi, en validant un texte attaché, la macro **dépose le fichier `TextSurfaceWrap.py` dans le dossier `Mod/TextSurfaceWrap` du profil FreeCAD** (sous Windows : `%APPDATA%\FreeCAD\v1-1\Mod\TextSurfaceWrap`, le numéro dépendant de la version de FreeCAD). Ce fichier est une copie de la macro, mise à jour automatiquement si la macro change.

Quand on coche la case, une fenêtre d'avertissement explique ces deux modes et le risque décrit à la [section 9](#9-envoyer-un-fichier-à-quelquun). Le bouton par défaut est le refus.

## 8. Modifier, déplacer ou remettre en place un texte

### Modifier un texte

Sélectionner un texte créé par la macro, puis lancer la macro. Pour le sélectionner : cliquer sur ses lettres dans la vue 3D, ou sur le texte dans l'arborescence (sa fonction `Pad_Text`, `Fuse_Pad_Text`, `Wrap_Pad_Text`… ou son ShapeString).

La fenêtre s'ouvre, intitulée **Modifier le texte**, avec les réglages actuels du texte : contenu (sur une ou plusieurs lignes), police, taille, alignement des lignes et interligne, Offset X / Y / Z, rotation, miroir, profondeur. On les change, on regarde l'aperçu, puis **Valider** met le texte à jour. Un seul Annuler (Ctrl+Z) défait la modification.

Le texte existant est modifié sur place, il n'est pas recréé : **ses liens sont conservés**. Si la taille ou le contenu est piloté par une expression (une cellule de tableur, par exemple), le champ correspondant est grisé dans la fenêtre, et sa bulle d'aide indique l'expression : c'est la source (la cellule) qu'il faut modifier.

Pad ou Cavité, texte figé ou attaché : ces choix ne changent pas en modification. Pour changer de type, il faut créer un nouveau texte.

### Déplacer un texte sur une autre face

Sélectionner le texte (clic sur ses lettres) **et** la nouvelle face, puis lancer la macro. Le texte se place sur la nouvelle face comme un nouveau texte : centré sur le point cliqué, orienté d'après la vue. Ses autres réglages sont gardés.

Le déplacement n'est possible que vers une face du même type :

- d'une face plane vers une autre face plane ;
- d'une face courbe vers une autre face courbe ;
- un texte en anneau : sélectionner le texte, la face plane **et** l'arête circulaire à suivre. Pour ne changer que l'arête (du bord extérieur au bord intérieur, par exemple), sélectionner le texte et la nouvelle arête.

Pour passer d'une face plane à une face courbe, ou l'inverse, il faut créer un nouveau texte.

La nouvelle face doit exister avant le texte dans l'arborescence du Body (sinon le texte dépendrait de lui-même). Une face cliquée sur la pièce finale est automatiquement retrouvée sur la pièce telle qu'elle était juste avant le texte.

Astuce : dans l'arborescence, cliquer sur un objet puis sur une face de ce même objet dans la vue 3D ne garde que la face. Pour sélectionner le texte et sa nouvelle face, cliquer plutôt sur les lettres du texte dans la vue 3D.

### Remettre en place un texte figé

Un texte figé ne suit pas les changements de forme de sa face (voir la [section 7](#7-texte-figé-ou-texte-attaché-à-la-face)). Chaque fois qu'on lance la macro, elle vérifie les textes figés du document actif et recalcule, sans rien demander, ceux qui ne sont plus à jour :

- **texte, taille ou police modifiés** : le ShapeString a changé, par exemple parce qu'une cellule du tableur a changé ;
- **n'est plus sur sa face** : la pièce a été modifiée sous le texte (rayon, hauteur…).

Les lettres sont recalculées avec les réglages mémorisés et reposées sur leur face (retrouvée par sa position si FreeCAD l'a renommée). La Vue rapport liste les textes recalculés, et un seul Annuler (Ctrl+Z) défait cette mise à jour. Une fenêtre liste alors les textes remis en place (textes figés recalculés, et textes sur face plane dont la face a été retrouvée), avec la raison pour chacun. Si une face ou un texte était sélectionné, la macro continue ensuite normalement ; si rien n'était sélectionné, elle s'arrête là : lancer la macro sans sélection sert donc à mettre à jour les textes.

Si la face d'un texte figé ne peut pas être retrouvée, une fenêtre le signale : sélectionner alors le texte et sa nouvelle face, puis relancer la macro.

Si FreeCAD perd le cercle d'un repère (`…_Frame` en erreur), relancer la macro : elle le réattache.

Chaque nouveau texte est posé sur la pièce sélectionnée, et non sur les textes déjà présents : supprimer ou modifier un texte ne touche pas les autres.

Les textes figés créés avec une version de la macro antérieure à cette fonction n'ont pas mémorisé leurs réglages : ils ne peuvent pas être modifiés et doivent être recréés une fois.

## 9. Envoyer un fichier à quelqu'un

- **Faces planes et texte figé** : aucune précaution, le fichier fonctionne partout.
- **Texte sur plusieurs lignes sur une face plane** : sur un ordinateur où la macro n'a jamais été lancée, le texte s'affiche et suit toujours les modifications de la pièce, mais son contenu (texte, taille, police, alignement, interligne) ne peut plus changer : c'est la macro qui le calcule. Lancer la macro une fois suffit à le rendre de nouveau modifiable (voir ci-dessous).
- **Texte attaché** : sur un ordinateur où la macro n'a jamais été lancée,
  - le texte ne sera **pas** recalculé ;
  - toute modification faite **avant** le texte (rayon, hauteur…) sera **perdue** dans la pièce finale, **sans aucun message d'erreur** ;
  - les fonctions placées **après** le texte seront calculées sur une pièce périmée ;
  - la pièce semblera correcte, mais elle sera fausse.

  Seul un message dans la Vue rapport, à l'ouverture du fichier, signale le problème (*blocked import of module 'TextSurfaceWrap'*).

**Pour réparer**, la personne qui reçoit le fichier lance la macro une fois, **le fichier étant ouvert** : l'ouvrir puis la fermer suffit. La macro détecte les textes attachés et les textes sur plusieurs lignes privés de leur calcul, dépose `TextSurfaceWrap.py` dans le dossier indiqué à la [section 7](#texte-attaché-case-cochée), réactive les textes et recalcule la pièce, sans avoir à rouvrir le fichier. Si aucune face n'est sélectionnée, elle affiche simplement le nombre de textes réactivés. Les ouvertures suivantes fonctionnent normalement.

## 10. Limites connues

- Sur une surface libre, le texte doit rester sur la face cliquée : il est réduit si besoin.
- Un texte plus long que le tour d'un cylindre, ou que le cercle d'un texte en anneau, se chevauche lui-même.
- Le sens du texte est choisi d'après la vue au lancement de la macro : tourner la vue avant de lancer, ou utiliser le réglage Rotation.
