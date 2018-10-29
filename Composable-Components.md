As well as templates being composable, so are components...

A composable component is a component that can be built by passing in other components as arguments.

To make a component composable, we need to call the component and pass in another component as the argument.

If we were to do that through data-params **this gets very messy and will break**.
This is because a html attribute is not designed to handle single quotes, double quotes and html tags.

Instead we need to compose the component within the javascript layer.

To write a composable component, create a parameter that will allow another component to be passed in.
Add a slot in the template that will then utilise the passed in component.
Note that the slot in the template only needs to use an id. We'll use the `options.next` call to load the component. Using this method allows a complex object to be passed in via the params object.

> `options.next` tells the component to run this function after it itself has refreshed.
> Whenever you use this method to call child components it's important to list the instances in the `options.children` array. This tells the Shadow Component who it's children are.


```javascript

// my composable component

export function render(params) {
  return component(params.instance, `
    <div>
      <h1>Injected component below...</h1>
      <div id="${params.innerComponent.instance}"></div>
    </div>
  `,{
    children: [params.innerComponent.instance],
    next: async() => {
      const comp = await loadComponent(params.innerComponent.component);
      comp.render({
        instance: params.innerComponent.instance
      })
    }
  })
};

```

Now in the parent component you need to include the composable component in the template.
Again, leave out data-component and data-params attributes.

```javascript

// my parent component

export function render(params) {
  return component(params.instance, `
    <div id="my-composable-component-instance"></div>
  `)
};

```

Again using the `next` option, you can load the component against the given id,
this time passing in an inner component object.

> Don't forget `options.children`!

```javascript

// my parent component

export async function render(params) {
  return component(params.instance, `
    <div id="my-composable-component-instance"></div>
  `, {
    children: ['my-composable-component-instance'],
    next: async() => {
      const comp = await loadComponent('my-composable-component');
      comp.render({
        instance: 'my-composable-component-instance',
        innerComponent: {
          instance: 'some-instance',
          component: 'some-component'
        }
      })
    }
  })
};

```

In the parent component, we are loading up `my-composable-component` and calling it passing in params of `instance` and `innerComponent`. It's important that instance matches the id in the template - `my-composable-component-instance` as this is what turns the empty div into an actual component. `innerComponent` contains the `instance` and `component` of the component that we are passing into `my-composable-component-instance`. 

`my-composable-component` is ready to accept params.innerComponent and load the passed in component.