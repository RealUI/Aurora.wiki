### Theme.RegisterFrame(_frame, handler_)

Register a frame for theming with a specific handler.

**Args:**
* `frame` - the frame to register _(Frame)_
* `handler` - the skin handler function name or function _(string|function)_

***

### Theme.IsFrameProcessed(_frame_)

Check if a frame has already been themed.

**Args:**
* `frame` - the frame to check _(Frame)_

**Returns:**
* `processed` - whether the frame has been processed _(boolean)_

***

### Theme.DetectFrameType(_frame_)

Automatically detect the appropriate handler for a frame based on its type.

**Args:**
* `frame` - the frame to detect _(Frame)_

**Returns:**
* `handler` - the handler function name or nil _(string|nil)_

***

### Theme.ProcessFrame(_frame[, handler]_)

Process a single frame and apply theming.

**Args:**
* `frame` - the frame to process _(Frame)_
* `handler` - optional handler function name or function _(string|function)_

**Returns:**
* `success` - whether processing succeeded _(boolean)_
* `error` - error message if failed _(string|nil)_

***

### Theme.ProcessQueue()

Process all frames in the pending queue.

**Returns:**
* `processed` - number of frames successfully processed _(number)_
* `failed` - number of frames that failed processing _(number)_

***

### Theme.ProcessChildren(_parent[, recursive]_)

Process all children of a parent frame.

**Args:**
* `parent` - the parent frame _(Frame)_
* `recursive` - whether to process children recursively _(boolean)_

**Returns:**
* `processed` - number of frames processed _(number)_

***

### Theme.ProcessRegions(_parent_)

Process all regions (textures, font strings) of a parent frame.

**Args:**
* `parent` - the parent frame _(Frame)_

**Returns:**
* `processed` - number of regions processed _(number)_

***

### Theme.GetStats()

Get theme engine processing statistics.

**Returns:**
* `stats` - processing statistics table _(table)_

***

### Theme.ResetStats()

Reset theme engine processing statistics.

***

### Theme.ClearProcessedFrames()

Clear the processed frames registry. Use with caution.

***

### Theme.RegisterDynamicHandler(_pattern, handler_)

Register a handler for dynamically created frames matching a pattern.

**Args:**
* `pattern` - lua pattern to match frame names _(string)_
* `handler` - the skin handler function name or function _(string|function)_

***

### Theme.CheckDynamicFrame(_frame_)

Check if a frame matches any dynamic handler patterns and process it.

**Args:**
* `frame` - the frame to check _(Frame)_

**Returns:**
* `handled` - whether the frame was handled _(boolean)_

***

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

### Theme.RegisterAlphaCallback(_callback_)

Register a callback to be called when alpha changes.

**Args:**
* `callback` - function to call on alpha change _(function)_

**Returns:**
* `id` - callback identifier for unregistering _(number)_

***

### Theme.UnregisterAlphaCallback(_id_)

Unregister an alpha change callback.

**Args:**
* `id` - the callback identifier _(number)_

***

### Theme.RegisterFrameAlpha(_frame, alphaFunc_)

Register a frame for alpha updates with a custom update function.

**Args:**
* `frame` - the frame to register _(Frame)_
* `alphaFunc` - function to call to update frame alpha _(function)_

***

### Theme.UnregisterFrameAlpha(_frame_)

Unregister a frame from alpha updates.

**Args:**
* `frame` - the frame to unregister _(Frame)_

***

### Theme.UpdateFrameAlpha(_frame[, alpha]_)

Update a specific frame's alpha value.

**Args:**
* `frame` - the frame to update _(Frame)_
* `alpha` - optional alpha value, uses global if not provided _(number)_

**Returns:**
* `success` - whether the update succeeded _(boolean)_

***

### Theme.UpdateAllFrameAlpha()

Update alpha for all processed frames.

**Returns:**
* `updated` - number of frames updated _(number)_

***

### Theme.EnsureTextReadability(_frame_)

Ensure text elements in a frame remain readable at current alpha.

**Args:**
* `frame` - the frame to check _(Frame)_

**Returns:**
* `adjusted` - whether adjustments were made _(boolean)_

***

### Theme.ApplyAlphaToFrame(_frame[, alpha]_)

Apply alpha to a frame and ensure text readability.

**Args:**
* `frame` - the frame to apply alpha to _(Frame)_
* `alpha` - optional alpha value, uses global if not provided _(number)_

**Returns:**
* `success` - whether the application succeeded _(boolean)_

***

### Theme.RegisterModule(_name, config_)

Register a skin module with the theme engine.

**Args:**
* `name` - the module name _(string)_
* `config` - module configuration table _(table)_
  * `init` - initialization function _(function)_
  * `enable` - enable function _(function)_
  * `disable` - disable function _(function)_
  * `priority` - load priority (lower = earlier) _(number)_
  * `dependencies` - array of module names this depends on _(table)_

**Returns:**
* `success` - whether registration succeeded _(boolean)_

***

### Theme.UnregisterModule(_name_)

Unregister a skin module.

**Args:**
* `name` - the module name _(string)_

**Returns:**
* `success` - whether unregistration succeeded _(boolean)_

***

### Theme.InitializeModule(_name_)

Initialize a skin module.

**Args:**
* `name` - the module name _(string)_

**Returns:**
* `success` - whether initialization succeeded _(boolean)_
* `error` - error message if failed _(string|nil)_

***

### Theme.EnableModule(_name_)

Enable a skin module.

**Args:**
* `name` - the module name _(string)_

**Returns:**
* `success` - whether enabling succeeded _(boolean)_
* `error` - error message if failed _(string|nil)_

***

### Theme.DisableModule(_name_)

Disable a skin module.

**Args:**
* `name` - the module name _(string)_

**Returns:**
* `success` - whether disabling succeeded _(boolean)_
* `error` - error message if failed _(string|nil)_

***

### Theme.IsModuleEnabled(_name_)

Check if a module is enabled.

**Args:**
* `name` - the module name _(string)_

**Returns:**
* `enabled` - whether the module is enabled _(boolean)_

***

### Theme.GetModuleState(_name_)

Get the state of a module.

**Args:**
* `name` - the module name _(string)_

**Returns:**
* `state` - module state table or nil _(table|nil)_

***

### Theme.GetAllModules()

Get all registered modules.

**Returns:**
* `modules` - table of module names and states _(table)_

***

### Theme.LoadModulesFromConfig(_config_)

Load and configure modules based on configuration.

**Args:**
* `config` - configuration table with module enable/disable flags _(table)_

**Returns:**
* `loaded` - number of modules loaded _(number)_
* `failed` - number of modules that failed to load _(number)_

***

### Theme.OptimizeFrameProcessing()

Optimize frame processing for better performance.

**Returns:**
* `optimizations` - number of optimizations applied _(number)_

***

### Theme.EnablePerformanceMonitoring()

Enable performance monitoring for frame processing.

***

### Theme.DisablePerformanceMonitoring()

Disable performance monitoring.

***

### Theme.GetPerformanceStats()

Get performance statistics.

**Returns:**
* `stats` - performance statistics table _(table)_
