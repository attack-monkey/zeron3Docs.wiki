Zeron uses push-state routing, which allows the app to change routes without reloading the whole page.
To use push-state routing we first need to use `<zeron-a></zeron-a>` tags instead of `<a></a>`.
This keeps the app from trying to reload the page.

Our `zeron-a` links are now working, but we also need a way to capture the route changes and do something about it.

In `index.ts` where we'd otherwise call our first component, we just need to wrap the first component with the following function...

```javascript

onRouteChange(viewPortComponent);

``` 

This will call `viewPortComponent` on first load, but also call it whenever a push or pop state occurs.

## Change the view based on the url

Lets say our `viewPortComponent` contains a socket `<div id="main-router-socket"></div>`. We want a different component to populate this socket depending on the url. 

To achieve this we create a switch-based router.

```javascript

// router

...
const route = urlSegments();
switch(route[1]) {
    case '' : 
        homeComponent();
        break;
    case 'about': 
        aboutComponent();
        break;
} 
...

```

The above uses `urlSegments()` to get the url and break it into an array of segments. 
If the url is www.example.com, then urlSegments() returns `['']`.
If the url is www.example.com/about, then urlSegments() returns `['', 'about']`.
 