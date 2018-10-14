In index.html we created a div with the id `entry`. This socket is where the first component gets injected. 
Each component should be it's own module - in it's own folder, created in `/components` directory.

It's common to see a file set up something like -

```

/components
  /home
    - home.component.ts
    - template.ts
    /child
      - child.component.ts
      - template.ts
  /shared
    /some-shared-component
      - some-shared-component.component.ts
      - template.ts
```

Based on the above structure we can create a home component folder with component file and template inside...

```javascript

// home.component.ts

import { component, getState } from "zeron";
import template from './template';

export function homeComponent() {
   component(
      'entry-socket',
      template(getState())
    );
}

```

```javascript

// template.ts

export default(state) => {
  return `
    <h1>${state.greeting}</h1>
  `;
}

```

The `.component.ts` file, `component` takes in the socket and template as arguments. Template is is simply a string of html (or a function that returns a string of html) and this is what gets injected into the socket. It's common to pass current application state into the template function as is done above. To get the current application state, just use `getState()`.

Within `index.ts` now we just need to call our home component...

```javascript

// index.ts

...
import { homeComponent } from './components/home/home.component';

debug().on();

store().maxLength(2);

setState({
  greeting: 'hello world'
});

homeComponent();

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
    'entry-socket',
    template(getState()), {
      next: () => {
        childComponent();
      }
    }
  );
}

```

Now that we've set up our basic data structure, and added some components - we should learn how to change the state of our application.
