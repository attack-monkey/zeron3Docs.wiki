This page covers the core concepts of Zeron:

- Templates
- Components
- Event Binding
- Inputs
- Store / State API
- Routing

## Javascript templating

Templates in Zeron are just javascript strings... or template strings

As in...

```javascript

export const myTemplate = `<h1>hello world<h1>`;

```

Templates can therefore be functions that return a string...

```javascript

export function myTemplate (state) {
  return `<h1>${state.message}<h1>`;
}

```

... which makes them very composable

```javascript

const temp1 = (innerHTML) => `
  <div id="some-component">
    ${innerHTML}
  </div>`;

const temp2 = (innerHTML, classes) => `
  <p class="${classes}">${innerHTML}</p>
`;


const myComposedTemplate = temp1(
  temp2('hello world', 'bigText')
);

```

The above turns into

```html

<div id="some-component">
  <p class="bigText">hello world</p>
</div>
  
```

So using out of the box javascript we can inject values into our template easily.

> When using an editor like vscode, you can easily switch the language detection to html, allowing for all the same auto-complete features that you'd get with a `.html`.

## Components

A Component can be loaded from a template like so...

```html

<div id="item-1" data-component="item-component"></div>

```

This loads an instance of the item-component.
The id (item-1) is the instance name.

If we wanted to load two instances of the same component, this is as easy as...

```html

<div id="item-1" data-component="item-component"></div>
<div id="item-2" data-component="item-component"></div>

```

If we want to pass different parameters into each instance, we can do so like this...

```html

<div id="item-1" data-component="item-component" data-params="{'x': 42}"></div>
<div id="item-2" data-component="item-component" data-params="{'x': 37}"></div>

```

For each component instance encountered, Zeron does the following:

- Looks up the component in preloaded-components.ts
- Runs the component's render function passing in a params object.
- The params object merges the instance name with the rest of the params to create objects that look like...

```javascript

// For instance item-1

{
  instance: 'item-1',
  x: 42
}

// And for instance item-2

{
  instance: 'item-2',
  x: 37
}

```

item-component could look something like this...

```javascript

export function render(params) {
  return component(params.instance, `<p>x = ${params.x}</p>`)
}

```

To create a new component:
1. create the component file
2. Add the component to `preloaded-components.ts`

Now we can use the component anywhere in the application.

### Here's one we created earlier

If you followed the getting started guide, you should already have a viewport component located in src/components/viewport/viewport.component.ts

There is also an associated template that is imported into the component.

This is where you can begin to add components to build out your application.

## Dynamic Behaviour (event binding)

To give components dynamic behaviour we bind functions to events.

To do this we:

- bind events to functions using `data-on`
- pass in parameters using `data-params`

E.g.

```javascript

export function render(params) {
  return component(
    params.instance, 
    `
      <p>x = ${params.x}</p>
      <button data-on="{'click': 'sayGreeting'}" data-params="{'greeting': 'hello world'}">
        press me
      </button>
    `,
    {
      bind: {
        sayGreeting: sayGreeting
      }
    }
  )
}

function sayGreeting(eventParams) {
  console.log(eventParams.greeting);
}

```

The event object is also passed in through the eventParams object.
So the eventParams object that sayGreeting recieves looks like...

```

{
  event: <eventObject>,
  greeting: 'hello world'
}

```

From the event object we can also get the element that the event was triggered from by using `event.target`

### A dynamic input field

To create an input field that updates some text within the same component we can do the following...

```javascript

export function render(params) {
  if (!getState('greeting')) {
    updateState('greeting', 'hello world');
  }
  return component(
    params.instance, 
    `
      <p>${getState('greeting')}</p>
      <input type="text" data-on="{'keypress': 'updateGreeting', 'instanceParams': '${params}' }" />
    `,
    {
      bind: {
        updateGreeting: updateGreeting
      }
    }
  )
}

function updateGreeting(eventParams) {
  const newGreeting = getInput(eventParams.event.target);
  updateState('greeting', newGreeting);
  render(eventParams.instanceParams); // note we've passed through the instance params to render the instance correctly.
}

```

Here we have used the Store / State API to get and update the State's 'greeting' node.
If 'greeting' hasn't been set yet, we first update it to be 'hello world'.
We display this greeting between the `<p>` tags.
From there on, whenever the user types into the text field, the 'greeting' node is updated, and the component is re-rendered.

The finer detail...

### getInput
We use the getInput() utility to get the user input and escape it - so no malicious user input makes it to our functions.

### Store / State API

The Store / State API keeps state separated from components.
In Zeron components should remain stateless and only use state passed in as a paramater or from getState.

### (Re) rendering components

To re-render the component instance we just call the render function.
We can also easily re-render any other component by loading the component and then calling it's render function...

```javascript

const comp = await loadComponent('some-component');
const params = {
  instance: 'item-2',
  x: 88
};
comp.render(params);

```

> IMPORTANT - While a component's render function takes a `params` object - be careful not to overuse this functionality. If many other components call the component and you decide to change the required params, all the callers will have to be updated. This can be tedious. Usually state information is stored using the State / Store API as this separates state from function.

## Routing

Zeron uses push state routing, which is set up in index.ts by wrapping the viewport-component in an onRouteChange function.
In the app replace `<a>` tags with `<zeron-a>` tags

```html

<zeron-a href="/about">click me</zeron-a>

```

Then to handle the routing...

```html

<div id="main-router" component="main-router"></div>

```

And the router component...

```javascript

export function render(params) {
  const route = urlSegments(); // breaks the url into an array of url segments
  const componentToLoad = router(route);
  return component(params.instance, componentToLoad);
}

function router(route) {
  return route[1] === 'about' ? 
    `<div id="about-component" data-component="about-component"></div>` :
    `<div id="home-component" data-component="home-component"></div>`
}

```