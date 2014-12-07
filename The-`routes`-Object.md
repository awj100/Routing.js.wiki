`Routing.routes` exposes an object with the following members:

* [before](#user-content-before)
* [cache](#user-content-cache)
* [current](#user-content-current)
* [defined](#user-content-defined)
* [fallback](#user-content-fallback)
* [leaving](#user-content-leaving)
* [previous](#user-content-previous)
* [root](#user-content-root)

Here follows a description of each member

### before ###
An array of functions which will be called (in order) before the functions mapped to each route are called.

While it is possible to add a _before_ function to a specific route by using `route( ).before( )`the `before` functions attached to the `routes` object will be called prior to _every_ route.

Furthermore, any route-specific `before` functions (_i.e._, those functions attached directly to the route) will be called prior to the global `before` functions (_i.e._, those functions attached to the `routes` object).

Similar to `route( ).before( )` (which is route-specific), the global `routes.before( )` may be passed a single function or an array of functions which will later be called in the same order as specified in the array.

### cache ###
This is an array of previously-called paths and the corresponding `route` object and an object detailing the parameters parsed from said route.

The purpose of this member is optimise (_i.e._ speed up) the internal processing of route-mapping.

### current ###
Contains the `route` object used for the current route.

### defined ###
Contains a `route` object for each route mapped by using `map( )`.

### fallback ###
Contains the `route` object used for fallback routes, _i.e._ the route which is used when an unrecognised route is navigated to.

### leaving ###
A function which will be called when a route is being navigated away from.

While it is possible to add a _leaving_ function to a specific route by using `route( ).leaving( )`the `leaving` function attached to the `routes` object will be called upon leaving _every_ route.

Furthermore, any route-specific `leaving` function (_i.e._, a function attached directly to the route) will be called prior to the global `leaving` function (_i.e._, a function attached to the `routes` object).

Unlike the `before` member, `leaving` accepts only a single function and _not_ an array of functions.

### previous ###
Contains the `route` object used for the previous route.

### root ###
The default `route` object which will be used if a user navigates to the page without a route specified. This route will be automatically selected on page load.