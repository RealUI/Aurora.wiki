This is an extension of Blizzard's own [ColorMixin]. Created using
[Color.Create].

[ColorMixin]: https://github.com/Gethe/wow-ui-source/blob/live/SharedXML/Util.lua#L683
[Color.Create]: https://github.com/Haleth/Aurora/wiki/Color#colorcreater-g-b-a

***

### ColorMixin:SetRGBA(_r, g, b, a_)

This extends the original method by adding two additional properties,
`self.colorStr` and `self.isAchromatic`.

* `colorStr` - the hex representation of the color _(string)_
* `isAchromatic` - weather or not the color is gray-scale _(boolean)_

***

### ColorMixin:IsEqualTo(_otherColor_ or _r, g, b, a_)

This extends the original method by adding support for non-object colors.

***

### ColorMixin:Hue(_delta_)

See [Color.Hue]

***

### ColorMixin:Saturation(_delta_)

See [Color.Saturation]

***

### ColorMixin:Lightness(_delta_)

See [Color.Lightness]
