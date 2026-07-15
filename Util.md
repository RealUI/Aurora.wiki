Helpful functions for layout, widget info, and debugging.

***

### Util.SkinOnce(_frame, skinFunc_)

Guards a skinning function to run at most once per frame. If `frame`
is nil or already skinned (`frame._auroraSkinned` is truthy), the call
is a no-op.

**Args:**
* `frame`    - the widget to skin _(Frame|nil)_
* `skinFunc` - the function to apply _(function)_

***

### Util.HideFrameTextures(_frame[, useAlpha]_)

Hides every Texture region directly attached to the frame; FontStrings are
left alone. Useful for classic frames whose sheet art is layered as unnamed
quadrant textures (character sheet, quest panels, etc.).

Pass `useAlpha` when Blizzard code re-SetTextures the regions at runtime
(bags, loot portrait): SetAlpha(0) survives texture swaps, SetTexture("")
does not.

***

### Util.GetName(_widget_)

Iterates through the widget hierarchy, starting with the given widget,
until a viable global name is found. This is primarily useful when the
template for a widget that assumes it has a global name, when it
actually doesn't due to modern naming practices.

**Args:**
* `widget` - the widget to fine a name for _(Widget)_

**Returns:**
* `widgetName` - the name of the given widget _(string)_

***

### Util.GetTextureKit(_textureKit_)

Provides the skin colors for a given textureKit.

**Args:**
* `textureKit` - the widget to fine a name for _(string)_

**Returns:**
* `kit` - the name of the given widget _(table)_

    The table `colors` contains the following keys:
    * `color` - the primary kit color _(ColorMixin)_
    * `backdrop` - a backdrop color _(ColorMixin)_
    * `title` - a title text color _(ColorMixin)_
    * `text` - a regular text color _(ColorMixin)_
    * `emblem` - an atlas name _(string)_
