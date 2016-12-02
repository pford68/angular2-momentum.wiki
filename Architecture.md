## Architecture of the Angular 2 Framework

![](https://www.tutorialspoint.com/angular2/images/angular_arch.jpg)

The architecture of Angular 2 contains following elements:

* Module
* Component
* Template
* Metadata
* Data Binding
* Service
* Directive
* Dependency Injection

## Metadata
Metadata is a way of processing the class, telling Angular that it will be a component. The metadata can be attached to TypeScript by using the decorator.

```javascript
@Component({
   selector : 'mylist',
   template : '<h2>Name is Harry</h2>'
   directives : [MyComponentDetails]
})
export class ListComponent{...}
```

The ``@Component`` is a decorator which uses configuration object to create the component and its view. The selector creates an instance of the component where it finds ``<mylist>`` tag in parent HTML. The template tells Angular how to display the component. The directive decorator is used to represent the array of components or directives.




## References
* https://www.tutorialspoint.com/angular2/angular2_architecture.htm

