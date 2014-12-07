Several of the methods and properties exposed by Routing.js expose a `route` object. While knowledge of this object is not required for using Routing.js it will aid in understanding how Routing.js works.

The following properties are exposed by the `route` object:
* [action](#user-content-action)
* [doBefore](#user-content-doBefore)
* [doLeaving](#user-content-doLeaving)
* [fromCache](#user-content-fromCache)
* [mandatory](#user-content-mandatory)
* [mandWithOpts](#user-content-mandWithOpts)
* [params](#user-content-params)
* [path](#user-content-path)
* [segments](#user-content-segments)

The following functions are exposed by the `route` object
* [before](#user-content-before)
* [leaving](#user-content-leaving)
* [run](#user-content-run)
* [to](#user-content-to)

Before describing each of the above members, here is a summary of how Routing.js operates. Note also that _path template_ refers to the text describing a route which is passed to `Routing.map()`.

1. When a call to `Routing.map(path template)` is made, the specified _prototype-path_ parameter is fragmented into _segments_.
2. These _segments- are then checked to determine whether they are static text segments, parameter segments or optional parameter segments.
3. A `route` object is created using the information from steps 1 and 2, and added to `routes.defined`.
4. When a new path has been entered into the browser's address bar, this triggers an event inside Routing.js which then captures the hash portion of the URL.
  * The `routes.cache` array is checked to determine whether this path/hash has previously been visited.
  * If no `route` object has been obtained from the cache then the hash portion is compared to the `route` objects in `routes.defined`.
5. If a matching `route` object has been obtained then the functions associated with that object are then called.
6. If no matching `route` object was obtained then `routes.fallback` is checked. If this property contains a `route` object then the functions associated with this object are then called.

Now that the steps of the process are understood, here follows a description of each member on the `route` object.

### action ###
Contains the function to be called when this route is navigated to. This is the same function which is passed via `routes.map().to()`.

### doBefore ###
Contains an array of functions which should be called prior to the function referenced by [`action`](#user-content-action). This is the same function or array of functions which may be passed via `routes.map().before()`.

### doLeaving ###
Contains a function which should be called when the user has navigated away from a route. This is the same function which may be passed via `routes.map().leaving()`.

### fromCache ###
A boolean property which indicates whether this `route` object was obtained from the `routes.cache` array or whether its segments were matched against the current path. The value of this property is only relevant when this `route` object has been obtained from `routes.current`, `routes.previous`, or via the `this` scope object inside one of the handler functions passed into the `before`, `to`, or `leaving` methods (the `this` scope object is actually the same as `routes.current`).

### mandatory ###
A number detailing how many mandatory parameters (_i.e._, those parameters which _must_ be matched by the path) exist within the path template described by this `route` object. The primary purpose of this property is to optimise the route matching process.

### mandWithOpts ###
The total number of parameters (_i.e._, those parameters which _must_ be matched by the path as well as those which are optional) which exist within the path template described by this `route` object. The primary purpose of this property is to optimise the route matching process.

### params ###
An object containing the parameter objects from the path. The value of this property is only relevant when this `route` object has been obtained from `routes.current`, `routes.previous`, or via the `this` scope object inside one of the handler functions passed into the `before`, `to`, or `leaving` methods (the `this` scope object is actually the same as `routes.current`).

### path ###
Contains the _template path_ which was specified by `Routing.map(template path)`.

### segments ###
An array of objects as described in step 1 of the above summary. Each `segment` object contains the following properties
* `segment` - depending upon the `type` (below) this can either be the static text from the _path template_ or the name of a parameter (mandatory or optional).
* `type` - indicates the type of segment and records this as
  * 0 - static (text) segment
  * 1 - mandatory parameter
  * 2 - optional parameter

### before ###
A function which accepts either a function or an array of functions which are called prior to the route being actioned. See [the `before` method and Execution Halting](https://github.com/awj100/Routing.js/wiki/Getting-Started#the-before-method-and-execution-halting).

This function returns the context `route` object, which encourages method chaining.

### leaving ###
A function which is called when a route is being navigated away from. See [the `leaving` method](https://github.com/awj100/Routing.js/wiki/Getting-Started#the-leaving-method).

This function returns the context `route` object, which encourages method chaining.

### run ###
This method is called internally when the user 'lands' upon a route. This calls the route-specific and then the global `before` functions, then the function which was passed via `route.to()`.

### to ###
Accepts a function which is called when the user 'lands' upon a route. The difference between the `to` and `run` functions is that `to should be passed a function which will be called when the time comes, whereas `run` is called internally to execute the functions passed via `before` and `to`.

This function returns the context `route` object, which encourages method chaining.