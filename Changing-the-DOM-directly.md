A component can have many instances.

If calling a component using html, the instance name is the set by the id.

```html

<div id="my-instance" data-component="my-component"></div>

```

Each time a new component-instance is encountered, the rendered template is saved to a map known as the *Shadow Components Map*. 

When the instance is refreshed, the new rendered template is calculated and compared to it's *Shadow*. If the two are different, then the DOM (and Shadow) are updated to the new template. If however the two are the same, there is no reason for the DOM to be updated. After this, the render engine moves to the component's child components to do the same and so on.

Problems can therefore arise when directly updating the DOM.

If a DOM node is directly updated, the *Shadow* has no idea of the change. When the component is refreshed, the new render is compared to the Shadow - not the actual. If for some reason the Shadow is the same as the new render, then there will be no change, when in fact the new render is different from the actual and therefore should have changed.

Still - there are times when it is useful to update the DOM directly.

For example, since components in Zeron re-render - there isn't a way to apply a new class (say for an animation) without replacing the component.

In short - this can easily be done by clearing the *Shadow Component* so that when the component DOES refresh, the render engine sees that there is no Shadow and to update the component with the new render.

Just use `clearComponent('instance-name')` where instance-name is the name of the component instance you wish to clear. Then make your direct DOM change.