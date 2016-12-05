A component controls a patch of screen called a view.  You define a component's application logic—what it does to support the view—inside a class. 

A component **is** a controller class, with a template which mainly deals with a view of the application and logic on the page. It can be used throughout an application. The component knows how to render itself and configure dependency injection. You can associate CSS styles using component inline styles, style urls and template inline styles to a component.  The class interacts with the view through an API of properties and methods.

To register component, we use `@Component` annotation and can be used to break up the application into smaller parts. There will be only one component per DOM element.

```javascript
@Component({
   selector : 'mylist',
   template : '<h2>Name is Harry</h2>'
   directives : [MyComponentDetails]
})
export class ListComponent{...}
```

## Architecture
Component classes should be lean. They don't fetch data from the server, validate user input, or log directly to the console. They delegate such tasks to services.



## References
* https://angular.io/docs/ts/latest/guide/architecture.html#!#components
* https://www.tutorialspoint.com/angular2/angular2_architecture.htm
* https://angular.io/docs/ts/latest/guide/architecture.html