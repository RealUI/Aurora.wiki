These are most basic skinning functions and are the foundation of every skin in Aurora.

***

### Base.AddSkin(_addonName, func_)

Allows an external addon to add a skinning function for the specified
AddOn. `func` will run when the `ADDON_LOADED` event is triggered for
addonName.

**Args:**
* `addonName` - the name of the AddOn to be skinned _(string)_
* `func`      - used to skin the AddOn _(function)_

***

### Base.GetAddonSkins()

Returns a list of all non-Blizzard AddOn skins.

**Returns:**
* `skinList` - an indexed list of addon names _(table)_

***

### Base.CropIcon(_texture[, parent]_)

Sets texture coordinates to just inside a square icon's built-in border.
If the optional second argument is provided, an other texture will be
created at a black background for the icon.

**Args:**
* `texture` - the texture to be cropped _(Texture)_
* `parent`  - _optional_ a frame that can create a texture _(Frame)_

**Returns:**
* `iconBorder` - _optional_ a black texture behind the icon to act as a border _(Texture)_

***

### Base.KeepIconCrop(_texture_)

Keeps an item button's icon cropped after Blizzard resets its texture
coordinates. Since Forever 70755 and retail 12.1.7, `SetItemButtonTexture`
calls `icon:SetTexCoord(0, 1, 0, 1)` straight after `SetTexture`, which undoes a
`Base.CropIcon` made at skin time on every texture change. Call this once
alongside that crop on any icon `GetItemButtonIconTexture` can return.

The hook acts only on the full reset, so the crop it applies cannot re-enter it.
It passes no parent to `Base.CropIcon`: this runs on every texture change, and a
parent would create a border texture each time.

**Args:**
* `texture` - the icon to keep cropped _(Texture)_
