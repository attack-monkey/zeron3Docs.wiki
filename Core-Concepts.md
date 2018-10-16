## Javascript templating

Most frontend frameworks invest a lot of energy into templates that bind to javascript in highly technical (*black magic*) ways. Zeron instead takes a different approach. Templates in Zeron are just javascript templates. 

As in...

```javascript

export const myTemplate = `<h1>hello world<h1>`;

```

To make it more dynamic, we can do this...

```javascript

export function myTemplate (state) {
  return `<h1>${state.message}<h1>`;
}

```

So using out of the box javascript we can inject values into our template easily.

> When using an editor like vscode, you can easily switch the language detection to html, allowing for all the same auto-complete features that you'd get with a `.html`.

A component in Zeron consists of nesting a template in another html element.
 
This is sometimes referred to as a socket <> component pattern where the parent html element is the socket, and the component slots into it.

Eg.

```javascript

// The component function loads myTemplate() into the DOM element with id="my-component", 

component('my-component', myTemplate());

```

This element (or socket) id is also the name of the component instance.  
So, the component instance called 'my-component' will try to load into a DOM element with that matching id.

> It's easy to see how a component could be made re-usable by allowing the caller to pass in an id as an argument.

----

## Frontend as a Function

Take the following simple application.
It is essentially just a function - that calls other functions in a nested way until the function is finished.

That's all that Zeron is!

```javascript

myApp();

function myApp() {
    component1();
    component2();
}

function component1() {
  	console.log('component 1');
	component1Child1();
}

function component1Child1() {
    console.log('component 1 - child 1');
}

function component2() {
    console.log('component 2');
}

```

We could at this stage pass state into the top level call and reference it throughout our app in a *stateless* way.

```javascript

myApp({message: 'hello'});

function myApp(state) {
    component1(state);
    component2(state);
}

function component1(state) {
  	console.log(state.message + ' from component 1');
	component1Child1(state);
}

function component1Child1(state) {
    console.log(state.message + ' component 1 - child 1');
}

function component2(state) {
    console.log(state.message + ' component 2');
}

```

However as soon as we start using asynchronous event handling - the stateless approach no longer works. That's because each closure that gets formed when binding an event to function captures state at that point in time. When the event fires, state elsewhere may have changed - but the closure doesn't know that and so passes stale state elsewhere in the app.

Instead we can keep a single state instance outside of our core *Application as a function* and use a getter / setter approach to managing state.

```javascript

// ###### State Store ######

let state = { message: 'hello' };
function stateStore() {
    const methods = {
  	    get: () => state,
        set: newState => {
          state = newState;
        }
    };
  	return methods;
}

// ## End State Store ######

myApp();

// ## App as a function ####

function myApp() {
    component1();
    component2();
}

function component1() {
  	console.log(stateStore().get().message + ' from component 1');
	component1Child1();
}

function component1Child1() {
    console.log(stateStore().get().message + ' component 1 - child 1');
}

function component2() {
    console.log(stateStore().get().message + ' component 2');
  
    if (stateStore().get().message === 'hello') {
      setTimeout(() => {
        stateStore().set({message: 'good bye'});
        myApp();
      }, 1000);
    }
}


```

Our application as a function can now run, getting and setting state in one place. When an event occurs where our application needs to update, either our whole App-as-a-function can be recalled, or individual components can be recalled. This is essentially how Zeron works.
