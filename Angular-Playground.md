# Introduction
[Angular Playground](http://www.angularplayground.it/) is similar to React StoryBook which allows us to test UI of components, directives and pipes.

## Add sandboxes for a component 
Angular Playground searches sandbox.ts files for sandboxes. For a component, we need to add different sandboxes for different presentations of a component

```typescript
export default sandboxOf(AddWidgetComponent, {
  imports: [
    AddWidgetModule
  ],
  declareComponent: false
}).add('display form', {
  template: `<app-add-widget>`
});
```

* sandboxOf: component class
* import: module of the component so that Playground can load required module
* declareComponent: ignore declaration from the imported modules
* add: sand box name and template for displaying the component.

For more information on the API, please refer [API](http://www.angularplayground.it/docs/getting-started/introduction)

## Run Angular Playground: 
```
npm run playground
```
### Search for Sandbox: 
Press F1 or Ctrl+O and search for the component name.