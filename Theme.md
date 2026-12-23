### Theme.SetGlobalAlpha(_alpha_)

Set the global alpha value for all themed elements.

**Args:**
* `alpha` - the alpha value (0-1) _(number)_

**Returns:**
* `success` - whether the alpha was set successfully _(boolean)_

***

### Theme.GetGlobalAlpha()

Get the current global alpha value.

**Returns:**
* `alpha` - the current alpha value _(number)_

***

### Theme.UpdateAllFrameAlpha()

Called by SetGlobalAlpha after the alpha changes. It ran the registered
alpha callbacks and walked the frame-pattern registry; nothing ever
registered either, and both are gone (B261 task 6.2, B329), so it only
reports.

**Returns:**
* `updated` - number of frames updated, always 0 _(number)_

***

### Theme.OptimizeFrameProcessing()

Called every five minutes by integration.lua's ticker. It pruned the
frame-alpha registry, which nothing ever filled; that registry is gone
(B329), so there is nothing left to do.

**Returns:**
* `optimizations` - number of optimizations applied, always 0 _(number)_
