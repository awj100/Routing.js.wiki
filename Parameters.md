### Specifying a parameter ###

Parameters are mandatory segments of a URL, _i.e._ a corresponding value _must_ be present in the URL.

Routing.js allows parameters to be specified by a preceding `:`:

```
Routing.map("#!/users/:name")
       .to(...);
```
The above example will match any of the following routes
```
#!/users/andrew    // name = "andrew"
#!/users/27        // name = "27"
```

### Optional Parameters ###

Optional parameters are non-mandatory segments of a URL, _i.e._ a corresponding value _may or may not_ be present in the URL.

Routing.js allows optional parameters to be specified similar to mandatory parameters, but wrapped in parentheses:

```
Routing.map("#!/users(/:name)")
       .to(...);
```
The above example will match any of the following routes

```
#!/users
#!/users/andrew    // name = "andrew"
#!/users/27        // name = "27"
```

### Retrieving a Parameter Object ###

Each parameter object exists as a property of the `params` object, and can consequently be obtained using

```
var my_param = this.params["myParam"];
```
or, if the parameter name meets the [requirements of a JavaScript property name](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Property_Accessors),
```
var my_param = this.params.myParam;
```
[Also, read the section on [retrieving optional parameters](https://github.com/awj100/Routing.js/wiki/Parameters#retrieving-optional-parameters).]

### The `param` object ###

Each property on the `params` object is itself a Parameter object with the following properties:

* `value`: this is a *string value* containing the parameter segment as it appeared in the URL. **Routing.js** does not expend any effort determining what might the correct type of the URL parameter in case the exact type is not needed. Besides, JavaScript being both [weakly](https://en.wikipedia.org/wiki/Programming_language#Weak_and_strong_typing) and [dynamically typed](https://en.wikipedia.org/wiki/Programming_language#Static_versus_dynamic_typing) means that this initial type is not rigidly held to.
* `hasChanged`: A boolean property indicating whether this parameter has changed its value since the previous route. This will always be `true` if the route has changed, but in instances where the route is the same but with a modified parameter(s), this property reflects whether this parameter has been modified.

For example, consider the following route

```
Routing.map("#!/route/:param1/segment/:param2");
```

Upon first arrival at this route using the path "#!/route/1/segment/2", the `params` object will contain two properties.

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

However, if the user then navigates to "#!/route/1/segment/3" the `params` object will reflect this change.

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

#### Retrieving Optional Parameters ####
Special consideration must be given to optional parameters. If not specified in the URL then no corresponding parameter object will be present. In such a case, 
```
var my_param = this.params.myOptionalParam;
```
will return `undefined`.

To make your JavaScript more robust, use either of the following before calling `value` or `hasChanged` on an optional parameter:

```
var my_param = this.params.myOptionalParam;
if (typeof (my_param) !== "undefined") {
    // .value or .hasChanged may now be safely called
}
```
or
```
if (this.params.hasOwnProperty("myOptionalParam")) {
    var my_param = this.params.myOptionalParam;
    // .value or .hasChanged may now be safely called
}
```

## Example ##
Here is an example where this `hasChanged` property may become useful.

Let's suppose you have a page with a list of records, with each record having an ID property. In order to allow a user to have a record-specific URL, the current URL allows an optional parameter.

So the page showing all the records may have a URL such as

```
#!/records/:log(/:id)
```

This would allow a user navigating to, for example

```
#!/records/my-log
```

to see a list of records, or a user navigating to

```
#!/records/my-log/723
```

to see the record in "my-log" with the corresponding ID of "723".

Now, let's suppose you want the URL in the browser's address bar to change each time the user clicks or scrolls to another record in the list. Normally this change to the `document.location.href` would cause **Routing.js** to trigger the function referenced in the `to` handler, but it's possible to instruct **Routing.js** to allow specific changes to be made to the URL _without_ triggering the code which rendered the collection of records.

To do this we'll make use of a `before` filter.

```
Routing.map("#!/records/:log(/:id)")
       .before(function() {
           var param_log = this.params["log"],
               param_id = this.params["id"];

           return param_log.hasChanged 
                  && typeof(param_id) !== "undefined" 
                  && !param_id.hasChanged;
       })
       .to(display_records);
```

In the above example, we obtain both possible parameters, "log" (which _will_ be present) and "id" (which may or may not be present). We then wish to determine if _the only change_ which was made to the URL was the modification of "id", and to do this we check that
* "log" has not been modified
* "id" does exist
* "id" has been changed since the previous URL

Remembering that if a `before` function returns `false` the processing of that route is aborted, we therefore wish to return `false` if the above conditions are met. This results in

```
var id_is_only_change = !param_log.hasChanged 
                        && typeof(param_id) !== "undefined" 
                        && param_id.hasChanged;
return !id_is_only_change;
```
or simply
```
return param_log.hasChanged 
       && typeof(param_id) !== "undefined" 
       && !param_id.hasChanged;
```

The above `return` statement returns `false` if these three conditions are satisfied, and `true` otherwise. This means that if these three conditions are satisfied, this particular routing process is aborted at the point of the `return` statement and no further handler functions will be executed.