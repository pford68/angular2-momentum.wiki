The directive is a class that represents the metadata. There are three types of directives:

1. Component Directive: It creates custom controller by using view and controller and used as custom HTML element.
   * Note that this the version that we used directive elements for in Angular 1.x, to create sections of the page.
   * The Angular 2 docs tend to refer to these simply as components now, and to create them as such.
   * In other words, the component is now what you use to create a section of the page.[1](#component-view)
1. Decorator Directive: It decorates the elements using additional behavior.
1. Template Directive: It converts HTML into a reusable template.

## References
* https://www.tutorialspoint.com/angular2/angular2_architecture.htm

## Notes
* <a name="component-view">https://angular.io/docs/ts/latest/guide/architecture.html#!#components
  
  > A component controls a patch of screen called a view.