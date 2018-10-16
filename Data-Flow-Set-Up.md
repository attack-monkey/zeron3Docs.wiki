> Make sure that you've gone through 'Getting Started' so you have a basic project set up, along with an index.html, index.ts, preload-components.ts, and src directory.

If you've followed the getting started guide, you should have an index.ts file.

This is where data-flow set up happens.

Your index.ts should looks something like - 

```javascript

import { setState, store, debug, onRouteChange, loadComponent } from 'zeron';
import { preload } from './preload-components';

preload();

// Run the app
run();
async function run() {
    debug().on({
        onlyLogCurrentState: true
    });
    store().maxLength(2);
    
    setState({});

    const viewPortComponent = await loadComponent('viewport-component');
    viewPortComponent.render();
}

```

## State and Store

Zeron stores state in one place; _the Store_

Store is an array of state history with `store().get(0)` being the current state, `store().get(1)` the previous state and so on. So when a new state is created it is `unshift`ed to the front of the stack.

`store().maxLength()` is used to limit the number of states that the Store holds. In production it's a good idea to limit the stack to only one or two, but when debugging in dev - you may want to increase the stack to track more changes.

## Setting initial state

Next up, we want to load an initial state for an application. As an app grows, this initial state will be revisited many times, and we will probably end up moving it to it's own module. Note - that even though we use `setState()`, it doesn't mutate the state - but rather `unshift`s the new state into the Store. State is just one javascript object.

## Debug Mode

While developing, it's a good idea to have debug mode on, so that whenever state is updated, it is logged to the console. Use `zeron.debug().log()` like you would `console.log()`. The difference being that when debugging is set to off, the logs won't print.

Debug has two additional options.

- onlyLogCurrentState (Default set to false) which logs the current state each time a state change occurs
- logFullStore (Default set to true) which logs the full Store array each time that state changes.

Now we're ready to look at our first component...