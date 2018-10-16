> Make sure that you've gone through 'Getting Started' so you have a basic project set up, along with an index.html, index.ts, preload-components.ts, and src directory.

If you've followed the getting started guide, you should have the above files and directories set up.

In index.html there is a div with the id `viewport-component`. This socket is where the first component gets injected.

index.ts contains a `preload` function which imports the preload-components file. In this file you will see that the viewport component has already been *dynamically imported*. Dynamic imports enables automatic code-splitting on our application for lighter faster load times. Preloading components also ensures that there are no circular dependencies.

Back in index.ts you'll see that the viewport component is loaded and rendered...

```javascript

const viewPortComponent = await loadComponent('viewport-component');
viewPortComponent.render();

```

The preload-components.ts file imported the viewport component from src/components/viewport/viewport-component.ts and the file looks like...

```javascript

import { component } from 'zeron';
import { viewportTemplate } from './viewport.template';

export function render() {
    component('viewport-component', viewportTemplate(), {
        children: [],
        bind: {},
        next: () => next()
    });
}

async function next() {

};

```

Each component should be it's own module - in it's own folder, created in `/src/components` directory.

It's common to see a file set up something like -

```

/components
  /entry
    - viewport.component.ts
    - viewport.template.ts
    /child
      - child.component.ts
      - child.template.ts
  /shared
    /some-shared-component
      - some-shared-component.component.ts
      - template.ts
```

Based on the above structure we can create an entry component folder with component file and template inside...

```

```javascript

// entry.template.ts

export default(state) => {
  return `
    <h1>${state.greeting}</h1>
  `;
}

```

In the `.component.ts` file, the `component` function takes in the socket and template as arguments. Template is is simply a string of html (or a function that returns a string of html) and this is what gets injected into the socket. It's common to pass current application state into the template function as is done above. To get the current application state, just use `getState()`.

Within `index.ts` we need to make some adjustments...

We create an `async run function` that wraps our application, and we call it...
We pre-load all components (which at the moment is only the entry-component).
Finally we load the entry-component and render it.

```javascript

// index.ts

...

run();

async function run() {
  
  preLoadComponents({
      'entry': import('./src/components/entry-component'),
  });

  debug().on();

  store().maxLength(2);

  setState({
    greeting: 'hello world'
  });

  const entryComponent = await loadComponent('entry-component');
  entryComponent.render();
}


```

## Add a child component

To add a child component to our home component, we first need to include a socket in the home `template.ts`...

```javascript

// template.ts

export default(state) => {
  return `
    <h1>${state.greeting}</h1>
    <div id="child"></div>
  `;
}

```

Add a `child` folder within the `entry` component folder, again with a component file and template file.

Preload the new component in the index.ts file.

In entry.component.ts, we need to add an options object to our `component`.

```

{
    children: ['child'],
    next: () => next()
}

```

Let's have a look at the object...

`children` tells the application that this component has one direct child component called 'child'.

`next` tells the application to run the `next` function each time that the component tries to refresh.

We add an `async function next()` which loads and renders the child component...

```javascript

// entry.component.ts

...

export function render() {
  component(
    'entry',
    template(getState()), {
      children: ['child'],
      next: () => next()
    }
  );
}

async function next() {
  const childComponent = await loadComponent('child');
  childComponent.render();
}

```

Now that we've set up our basic data structure, and added some components - we should learn how to change the state of our application.
