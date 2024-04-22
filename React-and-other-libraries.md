## 1. Angular vs React

### Things to consider before starting development

1. Flexibility - how much control we have over code, how easy is it to customize
2. Development - how easy is it to setup project and start coding
3. Tools - tools available for development and debugging
4. State management
5. Performance
6. Documentation & support

### Angular?

* Angular is a full-fledged model-view-controller (MVC) framework
* provides builtin feature out of the box
* we don't have to make lot of decisions
* easy to create large applications with a lot of components.
* Framework - more structured, safer, it has opinions 
* For someone who's worked with OOP backend and things like AJAX/JQuery for frontend, Angular feels much more intuitive than React
* It has classes, interfaces, services, dependency injection, directives, modules, decorators, pipes - 
* change detection, zones, ahead-of-time compilation,Rx.js
* do no evil - won't end up bad
* developer chooses everything in react - routing, state management, translation - but it comes in the box with angular framework
* major updates every 6 months

### React

* complete control over code - both good and bad
* quick and easy
* loads faster
* flexible
* huge community and support
* stable updates

choose based on

1. Resources, talent availabilty, learning curve, community support, stability

To build a TODO APP

## VANILLA

* DATA BINDING is not automatic
* Fetch dom element directly and update it
* create new elements and update the dom
* need to store it in localstorage when pageis refreshed
* add event listeners, do event.preventDefault()
* doesn't scale well
* routing - need to build from scratch

## REACT

* developed by meta
* Javascript library, popular, large community support, frequent releases, stable updates
* create-react-app ( CLI ), vite , gatsby 
* tree of components, uses webpack to bundle it together
* can add handlers to form and buttons, easy to understand, jsx, useEffect to handle lifecycle
* It has support for routing, animation ( react-spring ), state management ( React redux )


## Angular

* developed by google
* opinionated about organize & structure a project, powerful CLI
* builtin support for Forms, routing, accessibility, internationalization, animation, state management, server side rendering, angular material
* more predictable but less flexible
* need to use Typescript
* Components, Templates, directives(*ngFor), dependency injection. directives, decorators, two way data binding ( ngModel ) 
* Dependency injection refers to the pattern Angular uses to create and deliver services or objects that a class needs to perform a specific function.
* Angular facilitates the interaction between dependency consumers and dependency providers using an abstraction called [Injector](https://angular.io/guide/glossary#injector). When a dependency is requested, the injector checks its registry to see if there is an instance already available there. If not, a new instance is created and stored in the registry.
* Directives are classes that add additional behavior to elements in your Angular applications. Use Angular's built-in directives to manage forms, lists, styles, and what users see.
* higher learning curve
* good for enterprise level application


## Vue

* developed by evan you
* component has `template`, `script`, `styles`
* every component is considered as a Javascript object
* `v-for`, `v-bind`

## Svlete

* flexible, smaller community
* no virtual dom, works as a compiler





* `React, Vue.js, Angular`: These frameworks/libraries provide structured ways to build interactive user interfaces and manage state efficiently.
* `Next.js, Nuxt.js`: Frameworks built on top of React and Vue.js respectively, offering `server-side rendering (SSR), static site generation (SSG)`, and other performance optimizations.
* `Redux, Vuex, NgRx`: State management libraries for managing complex application states, such as user sessions, shopping carts, and UI states.