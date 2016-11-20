`Routing.js` also exposes some additional useful functions.  

* [`refresh`](#user-content-refresh)
* [`build`](#user-content-build)

### refresh ###
Routing.js only calls the mapped handler functions (_i.e._, the [`before`](https://github.com/awj100/Routing.js/wiki/Getting-Started#the-before-method-and-execution-halting), [`to`](https://github.com/awj100/Routing.js/wiki/Getting-Started#binding-routes) and [`leaving`](https://github.com/awj100/Routing.js/wiki/Getting-Started#the-leaving-method) functions) if the client-side route changes. However, there may be occasions when the developer wishes to force these handler functions to be called.

In such case the mapped process may be invoked by calling

```
Routing.refresh();
```



### build ###
`build` returns the supplied route template populated with the supplied parameters. This can be useful when a URL is needed, perhaps for hyperlinks or perhaps in the JavaScript behind the webpage.

Consider the following example.

```
var params = {
        userId: 123,
        page: 1
    },
    routeTemplate = "#!/user-details/:userId(:/page)",  

    populatedRoute = Routing.build(routeTemplate, params);    // returns: #!/user-details/123/1
```

`build` contains some options:
* The route template may be supplied with or without the leading hashbang and forward slash (`#!/`). The presence of this has no effect on the result.
* `build` accepts a third parameter, `includeHashbang`, which indicates whether the result should include the hashbang.   
The default value is `true`.  
The above example may be modified:  
  
    ```
    var populatedRoute = Routing.build(routeTemplate, params, false);    // returns: user-details/123/1
    ```  

If the route template contains a segment which has no corresponding property in the `params` argument then one of two things can happen:
* If the segment represents a **required** parameter: the populated route will contain "undefined" for that missing segment.
* If the segment represents an **optional** parameter: the segment will be omitted from the result.  

```
var params = {},
    routeTemplate = "#!/user-details/:userId(:/page)"  

    populatedRoute = Routing.build(routeTemplate, params);    // returns: #!/user-details/undefined
```  

In the above example,
* `userId` was not supplied to a mandatory segment so was replaced with "undefined".
* `page` was not supplied to an optional segment so that segment was removed.