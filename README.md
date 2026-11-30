# TextSurface

Macro FreeCAD qui écrit un texte en relief ou en gravure sur une face d'une pièce PartDesign : face plane, cylindre ou cône.

On sélectionne une face, on lance la macro, on règle le texte dans la fenêtre (aperçu en direct possible), et on valide. 

## Sommaire

1. [Installation](#1-installation)
2. [Utilisation](#2-utilisation)
3. [Les réglages](#3-les-réglages)
4. [Comment choisir la direction et l'emplacement du texte](#4-comment-choisir-la-direction-et-lemplacement-du-texte)
5. [Faces planes](#5-faces-planes)
6. [Cylindres et cônes](#6-cylindres-et-cônes)
7. [Texte figé ou texte attaché à la face](#7-texte-figé-ou-texte-attaché-à-la-face)
8. [Modifier, déplacer ou remettre en place un texte](#8-modifier-déplacer-ou-remettre-en-place-un-texte)
9. [Envoyer un fichier à quelqu'un](#9-envoyer-un-fichier-à-quelquun)
10. [Limites connues](#10-limites-connues)

---

## 1. Installation

- Copier `TextSurface.FCMacro` dans le dossier des macros de FreeCAD (pour connaître ce dossier : menu *Macro → Macros…* ).
- Le bouton **Aide** de la macro ouvre ce document sur GitHub, dans le navigateur : c'est toujours la version à jour.
- FreeCAD 1.0 ou plus récent. Testé avec FreeCAD 1.1 et 1.2 (développement).

## 2. Utilisation

1. Dans un Body PartDesign, cliquer sur la face où écrire : une face plane, un cylindre ou un cône.
   - Sur une face plane, le texte est centré sur la face, quel que soit l'endroit du clic.
   - Sur un cylindre ou un cône, le texte est centré **à l'endroit du clic**.
2. Lancer la macro. Le texte (ou son aperçu sur une face courbe) apparaît, avec la fenêtre de réglages.
3. Saisir le texte, choisir la police, la taille, Pad (relief) ou Cavité (gravure)…
4. **Appliquer** met l'aperçu à jour. Vous pouvez aussi cocher **Voir en temps réel**.
5. **Valider** crée le texte dans la pièce.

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

## 3. Les réglages

Chaque case et chaque bouton de la fenêtre a une bulle d'aide (laisser la souris dessus).

| Réglage | Rôle |
|---|---|
| Texte | Le texte à écrire. |
| Police | Fichier `.ttf` ou `.otf`. Le dernier choix est mémorisé. |
| Taille du texte | Hauteur des majuscules, en mm. |
| Miroir | Texte à l'envers, lisible dans un miroir (tampon, moule…). Le relief ou la gravure restent du bon côté de la face. |
| Offset X | Décale le texte dans son sens de lecture (mm). Sur un cylindre ou un cône, le déplacement suit la surface. |
| Offset Y | Décale le texte vers le haut des lettres (mm), en suivant la surface si elle est courbe. |
| Offset Z | Décolle le texte de la face (positif) ou l'enfonce (négatif), en mm. |
| Rotation | Fait tourner le texte sur la face, en degrés. Sert à corriger le sens choisi automatiquement (90°, 180°…). |
| Pad | Texte en relief, avec sa hauteur en mm. Coché par défaut. |
| Cavité | Texte gravé, avec sa profondeur en mm. |
| Texte attaché à la face | Cylindres et cônes uniquement. Voir la [section 7](#7-texte-figé-ou-texte-attaché-à-la-face). |
| Voir en temps réel | Met l'aperçu à jour à chaque modification. |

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
- **Cylindre ou cône** : le texte est posé soit en anneau, autour de la pièce (comme une étiquette de bouteille), soit dans le sens de l'axe (comme l'inscription sur un stylo).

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

- **Face plane** : le texte est centré sur le centre de la face (son centre de gravité), quel que soit l'endroit du clic. Pour une face en L ou en U, ce point peut tomber hors de la face : utiliser alors Offset X et Y.
- **Cylindre ou cône** : le texte est centré **sur le point cliqué**. Sans clic (face sélectionnée dans l'arborescence), il est centré au milieu de la face.

## 5. Faces planes

Le texte est un ShapeString attaché à la face, puis la macro crée un **Pad** (relief) ou une **Cavité** (gravure) PartDesign tout à fait ordinaires, nommés `Pad_Texte` et `Cavite_Texte` (`Pad_Text` et `Pocket_Text` en anglais).

- Le texte suit la face si elle se déplace. Son centrage sur la face est calculé à la création.
- Avec Miroir, l'extrusion est inversée (`Reversed`), pour que le relief sorte toujours de la face et que la gravure entre toujours dans la matière.
- Ces objets sont standard : le fichier fonctionne sur n'importe quel ordinateur, sans la macro.

## 6. Cylindres et cônes

Un Pad PartDesign ne sait pousser qu'un profil plat en ligne droite. Sur une surface courbe, la macro **enroule** le texte :

1. Un cylindre ou un cône se déroule à plat sans déformation (comme une étiquette de bouteille ou un gobelet en carton). Le texte est posé sur ce déroulé.
2. Chaque point des contours des lettres est reporté sur la surface.
3. Les lettres sont épaissies perpendiculairement à la surface, sur la hauteur ou la profondeur demandée. Elles mordent de 0,05 mm dans la pièce pour que l'assemblage soit net.

Résultat :

- **Cylindre** : les lettres gardent exactement leurs dimensions.
- **Cône** : les lettres gardent leur taille, avec un léger effet d'éventail (le haut des lettres un peu plus large que le bas), comme le texte imprimé sur un gobelet. C'est imposé par la géométrie du cône et à peine visible sur un cône peu ouvert.
- **Alésage** (cylindre ou cône creux) : le texte est posé à l'intérieur et se lit depuis l'intérieur.

La méthode de construction des lettres sur la surface s'inspire de *Sketch on surface* de l'atelier Curves (Chris_G).

## 7. Texte figé ou texte attaché à la face

Sur un cylindre ou un cône, la case **Texte attaché à la face** permet de choisir comment le texte est lié à la pièce. Elle est décochée par défaut.

### Texte figé (case décochée, recommandé)

Le texte est calculé une seule fois, au moment où l'on valide. La macro crée :

- `Pad_Texte_Forme` (ou `Cavite_Texte_Forme`) : la forme des lettres, cachée ;
- `Pad_Texte` (ou `Cavite_Texte`) : un **Booléen** PartDesign qui l'ajoute à la pièce (ou l'en retire) ;
- `Pad_Texte_ShapeString` (ou `Cavite_Texte_ShapeString`) : le ShapeString du texte, caché, juste avant le Booléen dans l'arbre. Il garde le contenu, la police et la taille, avec leurs éventuels liens (cellule de tableur…). Son accroche et son placement ne servent pas : la position du texte vient des réglages de la macro.

Les réglages du texte (face, position, sens, profondeur…) sont notés dans les propriétés du Booléen (groupe *TextSurface*, en lecture seule).

Ce sont des objets FreeCAD standard : **le fichier fonctionne sur n'importe quel ordinateur**. En contrepartie, le texte n'est plus lié à la face : si l'on modifie la pièce ensuite (rayon, hauteur…), le texte reste où il était. Il peut alors flotter au-dessus de la surface ou s'y enfoncer. De même, changer le ShapeString (texte, taille, par exemple depuis une cellule) ne modifie pas les lettres. Pour remettre le texte à jour, il suffit de relancer la macro (voir la [section 8](#8-modifier-déplacer-ou-remettre-en-place-un-texte)).

### Texte attaché (case cochée)

Le texte reste lié à la face. Si l'on modifie la pièce, il se recalcule et suit la surface. On peut aussi modifier plus tard ses réglages dans le panneau des propriétés (groupe *TextSurface*), ou changer le contenu du ShapeString caché qui lui sert de source.

L'objet créé est une fonction PartDesign écrite en Python (`PartDesign::FeatureAdditivePython` ou `FeatureSubtractivePython`). Elle se place dans le Body comme un Pad, mais **son calcul est dans le code de la macro**.

Un fichier FreeCAD n'enregistre pas ce code : seulement la forme calculée et le nom du module qui la calcule. Par sécurité, FreeCAD n'accepte de charger à l'ouverture d'un fichier que du code de FreeCAD ou d'un addon installé. C'est pourquoi, en validant un texte attaché, la macro **dépose le fichier `TextSurfaceWrap.py` dans le dossier `Mod/TextSurface` du profil FreeCAD** (sous Windows : `%APPDATA%\FreeCAD\v1-1\Mod\TextSurface`, le numéro dépendant de la version de FreeCAD). Ce fichier est une copie de la macro, mise à jour automatiquement si la macro change.

Quand on coche la case, une fenêtre d'avertissement explique ces deux modes et le risque décrit à la [section 9](#9-envoyer-un-fichier-à-quelquun). Le bouton par défaut est le refus.

## 8. Modifier, déplacer ou remettre en place un texte

### Modifier un texte

Sélectionner un texte créé par la macro, puis lancer la macro. Pour le sélectionner : cliquer sur ses lettres dans la vue 3D, ou sur le texte dans l'arborescence (sa fonction `Pad_Texte`, `Cavite_Texte`… ou son ShapeString).

La fenêtre s'ouvre, intitulée **Modifier le texte**, avec les réglages actuels du texte : contenu, police, taille, Offset X / Y / Z, rotation, miroir, profondeur. On les change, on regarde l'aperçu, puis **Valider** met le texte à jour. Un seul Annuler (Ctrl+Z) défait la modification.

Le texte existant est modifié sur place, il n'est pas recréé : **ses liens sont conservés**. Si la taille ou le contenu est piloté par une expression (une cellule de tableur, par exemple), le champ correspondant est grisé dans la fenêtre, et sa bulle d'aide indique l'expression : c'est la source (la cellule) qu'il faut modifier.

Pad ou Cavité, texte figé ou attaché : ces choix ne changent pas en modification. Pour changer de type, il faut créer un nouveau texte.

### Déplacer un texte sur une autre face

Sélectionner le texte (clic sur ses lettres) **et** la nouvelle face, puis lancer la macro. Le texte se place sur la nouvelle face comme un nouveau texte : centré sur la face (face plane) ou sur le point cliqué (cylindre, cône), orienté d'après la vue. Ses autres réglages sont gardés.

Le déplacement n'est possible que vers une face du même type :

- d'une face plane vers une autre face plane ;
- d'un cylindre ou d'un cône vers un autre cylindre ou cône.

Pour passer d'une face plane à une face courbe, ou l'inverse, il faut créer un nouveau texte.

La nouvelle face doit exister avant le texte dans l'arborescence du Body (sinon le texte dépendrait de lui-même). Une face cliquée sur la pièce finale est automatiquement retrouvée sur la pièce telle qu'elle était juste avant le texte.

Astuce : dans l'arborescence, cliquer sur un objet puis sur une face de ce même objet dans la vue 3D ne garde que la face. Pour sélectionner le texte et sa nouvelle face, cliquer plutôt sur les lettres du texte dans la vue 3D.

### Remettre en place un texte figé

Un texte figé ne suit pas les modifications (voir la [section 7](#7-texte-figé-ou-texte-attaché-à-la-face)). Chaque fois qu'on lance la macro, elle vérifie les textes figés du document actif et recalcule, sans rien demander, ceux qui ne sont plus à jour :

- **texte, taille ou police modifiés** : le ShapeString a changé, par exemple parce qu'une cellule du tableur a changé ;
- **n'est plus sur sa face** : la pièce a été modifiée sous le texte (rayon, hauteur…).

Les lettres sont recalculées avec les réglages mémorisés et reposées sur leur face (retrouvée par sa position si FreeCAD l'a renommée). La Vue rapport liste les textes recalculés, et un seul Annuler (Ctrl+Z) défait cette mise à jour. Si rien n'était sélectionné, la macro indique le nombre de textes recalculés et s'arrête là : lancer la macro sans sélection sert donc à mettre à jour les textes figés.

Si la face d'un texte figé ne peut pas être retrouvée, une fenêtre le signale : sélectionner alors le texte et sa nouvelle face, puis relancer la macro.

Les textes figés créés avec une version de la macro antérieure à cette fonction n'ont pas mémorisé leurs réglages : ils ne peuvent pas être modifiés et doivent être recréés une fois.

## 9. Envoyer un fichier à quelqu'un

- **Faces planes et texte figé** : aucune précaution, le fichier fonctionne partout.
- **Texte attaché** : sur un ordinateur où la macro n'a jamais été lancée,
  - le texte ne sera **pas** recalculé ;
  - toute modification faite **avant** le texte (rayon, hauteur…) sera **perdue** dans la pièce finale, **sans aucun message d'erreur** ;
  - les fonctions placées **après** le texte seront calculées sur une pièce périmée ;
  - la pièce semblera correcte, mais elle sera fausse.

  Seul un message dans la Vue rapport, à l'ouverture du fichier, signale le problème (*blocked import of module 'TextSurfaceWrap'*).

**Pour réparer**, la personne qui reçoit le fichier lance la macro une fois, **le fichier étant ouvert** : l'ouvrir puis la fermer suffit. La macro détecte les textes attachés privés de leur calcul, dépose `TextSurfaceWrap.py` dans le dossier indiqué à la [section 7](#texte-attaché-case-cochée), réactive les textes et recalcule la pièce, sans avoir à rouvrir le fichier. Si aucune face n'est sélectionnée, elle affiche simplement le nombre de textes réactivés. Les ouvertures suivantes fonctionnent normalement.

## 10. Limites connues

- Seules les faces planes, cylindriques et coniques sont acceptées. Une face issue d'une révolution peut ne pas être reconnue comme cylindre ou cône.
- Un texte plus long que le tour d'un cylindre se chevauche lui-même.
- Le sens du texte est choisi d'après la vue au lancement de la macro : tourner la vue avant de lancer, ou utiliser le réglage Rotation.
