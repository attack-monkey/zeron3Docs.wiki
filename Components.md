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

In the `.component.ts` file, the `component` function takes in the socket, a template, and an options object as arguments. Template is is simply a string of html (or a function that returns a string of html) and this is what gets injected into the socket.

The first parameter (The socket or instance id) matches the id of DOM element that the component will get injected into. It can be statically set or passed in via the `render` function.

The options object contains three main options...

- children: Any direct child component needs to have it's instance id listed here so this parent component knows about them. Failing to do this can cause refreshing problems.

- bind: This contains a map of any functions that get bound to events. We'll cover this shortly.

- next: Each time the component tries to refresh, this function gets called. This is where any child components are loaded and rendered.

## Add a child component

To add a child component to our viewport component, we first need to include a socket in the viewport `template.ts`...

```javascript

// template.ts

export default() => {
  return `
    <div id="child-component"></div>
  `;
}

```

Add a `child` folder within the `viewport` component folder, again with a component file and template file.

Preload the new component in the preload-components.ts file.

In viewport.component.ts, we need to add the child component's instance id to `children`.

```

{
    children: ['child-component'],
    bind: {},
    next: () => next()
}

```

Finally in the `next` function we need to load and render the child component.

```javascript

async function next() {
    const childComponent = await loadComponent('child-component');
    childComponent.render();
};

```

Now that looked at the basics - it's time to make our application dynamic.
