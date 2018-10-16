In index.html we created a div with the id `entry`. This socket is where the first component gets injected. 
Each component should be it's own module - in it's own folder, created in `/components` directory.

It's common to see a file set up something like -

```

/components
  /entry
    - entry.component.ts
    - entry.template.ts
    /child
      - child.component.ts
      - child.template.ts
  /shared
    /some-shared-component
      - some-shared-component.component.ts
      - template.ts
```

Based on the above structure we can create an entry component folder with component file and template inside...

```javascript

// entry.component.ts

import { component, getState } from "zeron";
import template from './entry.template';

export function render() {
   component(
      'entry',
      template(getState())
    );
}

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

call our home component...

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

Add a `child` folder within the `home` component folder, again with a component file and template file.

To call the child component, first import it into the home component.
`component` takes a third parameter - an options object.
One of the options is `next` which takes a function as an argument.
The function assigned to `next` fires after each time the component attempts to refresh.
This is where we call any child components.

```javascript

// home.component.ts

...
import { childComponent } from './child/child.component';

export function homeComponent() {
  component(
    'entry',
    template(getState()), {
      next: () => {
        childComponent();
      }
    }
  );
}

```

Now that we've set up our basic data structure, and added some components - we should learn how to change the state of our application.
