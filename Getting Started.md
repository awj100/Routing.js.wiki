The hashtag("#") forms the bases if defining routes with Routing.js.  It is compatible with all modern browsers, and even some that are not-so-modern.  To get started, all you need to do is define a route.  A route can be any string prepended with a hash, such as:a

```
#/my/first/route
#!/hashbang
#kittens
```

## Binding Routes ##
Routing.js provides the `Routing` object. It offers several functions, but before we get ahead of ourselves let's just look at defining a route:

```
// Use an anonymous function
Routing.map("#/my/first/route")
       .to(function(){
           alert("Hello, World!");
       });
    
// Or define one and use it
function hello_world(){
    alert("Hello, World!");
}
Routing.map("#/my/first/route")
       .to(hello_world);
```

## Route Parameters ##
What good would a routing system be if it didn't allow you to use parameters? If you provide a route that contains a :token, that token will match anything, as long as the rest of the route matches as well. You can access the parameters inside your methods via the this.params object:

```
Routing.map("#/users/:name")
       .to(function(){
           alert("Username: " + this.params['name'].value);
       });

// or alternatively
Routing.map("#/users/:name")
       .to(function(){
           alert("Username: " + this.params.name.value);
       });
```

The above route will match any of the following hrefs:

```
#/users/andrew
#/users/27
```

### The `param` object ###
Each property on the `this.params` object is itself an object with the following properties:

* `value`: this is a string value containing the parameter segment as it appeared in the URL.
* `hasChanged`: A boolean property indicating whether this parameter has changed its value since the previous route. This will always be `true` if the route has changed, but in instances where the route is the same but with a modified parameter(s), this property reflects whether this parameter has been modified.

For example, consider the following route

```
Routing.map("#/route/:param1/segment/:param2");
```

Upon first arrival at this route using the path "#/route/1/segment/2", the `this.params` object will contain two properties.

```
params: {
    "param1": {
        hasChanged: true,
        value: "1"
    },
    "param2": {
        hasChanged: true,
        value: "2"
    }
}
```

However, if the user then navigates to "#/route/1/segment/3" the `this.params` object will reflect this change.

```
params: {
    "param1": {
        hasChanged: false,
        value: "1"
    },
    "param2": {
        hasChanged: true,
        value: "3"
    }
}
```
Notice that `param1.hasChanged` is now `false` whereas `param2.hasChanged` shows that it was this parameter which invoked the change in route.

## Optional/Dynamic Routes ##
You can define a route that has optional components by wrapping the non-mandatory components in parentheses. Inside your bound method(s), any parameters that were not provided will come back as `undefined`.

```
Routing.map("#/users(/:user_id)")
       .to(function(){
           var user_id = 0; // set a default here
           if (typeof (this.params["user_id"]) !== "undefined") {
               user_id = this.params["user_id"].value;
           }
       });
```

The above route will match both of the following:

```
#/users    // Your "user_id" parameter will be undefined.
#/users/7  // Your "user_id" parameter will be set to "7".
```

## Aspect Oriented Programming ##
In addition to defining methods that will be executed when a route is activated, you can define methods that will be called before a route is activated, and after a route is left. This can be done via the `before` and `leaving` methods respectively. They work exactly the same as the `to` method:

```
// Let's add an `before` method to one of our routes
Routing.map("#/my/first/route")
       .before(function(){
           alert("Enter, minions!");
       });
    
// You can also chain the methods together
Routing.map("#!/hashbang/route")
       .before(fade_in)
       .to(function(){
           alert("Method chaining is great!");
       })
       .leaving(fade_out);
```

### The `before` method and Execution Halting ###
In some cases, you may want to perform multiple actions before an action is taken, and depending on their results, cancel the action altogether. For this reason, Routing.js supports multiple `before` actions, which can be assigned individually or as an array:

```
Routing.map("#/my/first/route")
       .before(function(){
           alert("First one!");
       })
       .before([
           function(){
               alert("Second!");
               return false;
           },
           function(){
               alert("And third!");
           }
       ]);
    
Routing.map("#/my/first/route")
       .to(function(){
           alert("Action!")
       });
```

The methods are executed first-in-first-out, and if any of them returns false, the execution chain is immediately halted. In the example above, the third `before` method, as well as the actual action, will never get called, because the second one explicitly returns false.

The `before` method will also be passed the route parameters.

```
Routing.map("#/my/route/:user_id")
       .before(function() {
           var user_id = this.params["user_id"];
           if (user_id == 0) {
               return false;    // abort this action
           }
       })
       ...
```

### The `leaving` method ###

Similar to `before`, Routing.js allows the specifying of _a_ method which will be called when a route is being left, _i.e._, when a subsequent route is called. Unlike `before`, `leaving` allows only a singular method to be specified.

```
Routing.map("#/my/first/route")
       .to(do_page_1)
       .leaving(do_clearup);
```

### Global `before` and `leaving` methods ###

While it's possible to specify `before` and `leaving` methods on a _per route_ basis, there may be cases where an action should always be taken before or after a route is visited. A typical scenario might involve adding an overlay or mask, or providing some sort of animated transition effect. In such cases, rather than specifying such a method call on every route, it's possible to tell Routing.js that such a method should be called before or after _all_ routes.

```
// add an overlay to provide a visual transition
Routing.routes.before(fit_overlay);

// perform some page cleanup
Routing.routes.leaving(do_cleanup);
```

As with the route-specific `before` method, the global `before` method also allows the specifying or chaining of multiple methods. Similarly, as with the route-specific `leaving` method, the global `leaving` method allows only a single method to be specified.

And also, as with the route-specific `before` method, the global `before` method will be passed the route parameters.

## Root Route ##
If a user were to land on your page without a route defined, you can force them to use a root route. This route will be automatically selected on page load:

```
Routing.root("#/home");
```

## Fallback Method ##
If a route somehow ended up in your system without being properly bound to an action, you can specify a _fallback_ method that will be called. This lets you provide instant user feedback if they click an undefined route:

```
Routing.fallback(function(){
        alert("404: Route Not Found");
       });
```

## Automatic Dispatching ##
If a user gets to your page with an already defined route (for example, the click a referral link with the href of "www.yoursite.com/media#download"), Routing.js will automatically find and execute the appropriate route methods.

## Listen Carefully ##
You can define routes all day long, but if you don't tell us to listen for them, nothing's going to happen. Once you've defined your routes, start the listener up by simply typing:

```
Routing.listen();
```

You should always wrap your `Routing.listen()` statements in some form of "Document Ready" method. This prevents errors when users come to your site with a predefined route. Without knowing the DOM is completely done loading, that route will be executed, and may try to perform operations it won't yet have the ability to do.