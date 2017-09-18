## Technical points:
* Input property of component: object or array; Object changes -> view is not re-rendered.
    - vs. ngFor: view is rendered.
* Coding standard:
    - private member variable: prefix _. Reason: getter/setter.
    - add modifier (public, protected, private) explicitly
* Presentational component and Container component: There is no need to create a Container for each presentational component.
* Playground: Module for presentational components.
* Playground: configure host-component. (https://github.com/Tuong-Nguyen/Angular-D3-Cometd/wiki/Angular-Playground)
* Unit Test component: import module instead of sub-modules
* Unit Test component: Mock object - instead of defining a MockClass, use: jasmine.createSpyObject('name', ['array', 'method']
    
