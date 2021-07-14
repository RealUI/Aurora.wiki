This is a community developed standard, and is intended to be a drop-in
replacement for Blizzard's RAID_CLASS_COLORS. It's purpose is to allow
the user to change the in-game class colors without tainting the
default UI. [ClassColors], created by Phanx, was the original
implementation of this idea.

[ClassColors]: https://github.com/phanx-wow/ClassColors

***

### CUSTOM_CLASS_COLORS:RegisterCallback(_handler_ or _method, handler_)

Registers a function to be called when values in `CUSTOM_CLASS_COLORS`
are changed.

**Args:**
* `handler` - the function to be called _(function)_

or

**Args:**
* `method` - the name of a method _(string)_
* `handler` - the method handler _(table or Frame)_

***

### CUSTOM_CLASS_COLORS:UnregisterCallback(_handler_ or _method, handler_)

Removes a function from the callback registry, so it will no longer be
called when class colors are changed.

**Args:**
* `handler` - a function previously registered _(function)_

or

**Args:**
* `method` - the name of a registered method _(string)_
* `handler` - the method handler _(table or Frame)_

***

### CUSTOM_CLASS_COLORS:NotifyChanges()

Notifies other addons that class colors have changed.

***

### CUSTOM_CLASS_COLORS:GetClassToken(_className_)

Returns the locale-independent token (eg. "WARLOCK") for the specified
localized class name (eg. "Warlock" or "Hexenmeister").
