### Skin.SetPortraitReset(_texture_)

Registers `texture` so that Blizzard's SetPortraitToTexture on it is followed
by a plain SetTexture with the same path, keeping Aurora's square crop.

***

### Skin.SetIconBackground(_Button, texture_)

Records the background `Base.CropIcon` returned for `Button`'s icon, so
another file can colour it later. Returns `texture`.

***

### Skin.GetIconBackground(_Button_)

Returns the background recorded for `Button` with `Skin.SetIconBackground`,
or nil.
