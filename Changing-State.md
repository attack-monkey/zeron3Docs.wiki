To change the state of our application, we first bind DOM events to functions within our components.
The `component` function takes an options argument.
One of the options is `bind`.
`bind` takes a map of functions that bind to the html template.

At the moment we have an initial state of 'hello world', which is displayed in our home component.

We'll now add a button to the component, that when pressed - changes the display to 'hello bob'.

----

First, add the button to the template.

```javascript

// template.ts

export default(state) => {
  return `
    <div id="home-component">
      <h1>${state.greeting}</h1>
      <button data-on="{'click', 'changeGreeting'}" data-params="{'newGreeting': 'hello bob'}">push me</button>
      <div id="child"></div>
    </div>
  `;
}

```

To bind events to functions...

```javascript

// home.component.ts

import { component, getState, updateState} from 'zeron';
import template from './template';
import { childComponent } from './child/child.component';

export function homeComponent() {
  component(
    '#entry'),
    template(getState()),
    bind: {
      changeGreeting: changeGreeting
    }
  );
}

function changeGreeting(params) {
  updateState('greeting', params.newGreeting);
}

```

> In the html template `data-on` binds the click event to the `changeGreeting` function. When the click event is triggered, the `changeGreeting` function is called passing in the object stored in `data-params`.

However, even though we push the button - and the state updates, our view stays the same :(

That's because zeron requires you to explicitly re-call components to change the view. It might sound like a bit of overhead, but it makes it super easy to make changes in other components - not just the component you're in.

However, in this case we do want to change the view of the component we're in. To do that, we can just recall our `homeComponent`.


```javascript

// home.component.ts

import { component, getState, updateState} from 'zeron';
import template from './template';
import { childComponent } from './child/child.component';

export function homeComponent() {
  component(
    '#entry'),
    template(getState()),
    bind: {
      changeGreeting: changeGreeting
    }
  );
}

function changeGreeting(params) {
  updateState('greeting', params.newGreeting);
  homeComponent(); // Recall homeComponent once state changes
}

```
And now we're all done.

- We set up our project and initial state.
- We created a `homeComponent` that calls a `childComponent`.
- We bound a DOM event to a function that updated state.
- We Re-ran the Component to update the view.