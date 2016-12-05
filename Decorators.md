These are like annotations in Java, and exactly like Decorators from Python. 
* They are found in TypeScript.
* They are also potentially part of a future version of ECMAScript, though not 2016.[1](#decorators-es)

## Angular Decorators
These include:
* `@NgModule()`
* `@Component()`
* `@input()`
* `@Injectable()`
   * Lets Angular 2 know that a class can be used with the dependency injector.[2](#injectable)
   * Not strictly required if the class has other Angular 2 decorators on it or does not have any dependencies.
   * Any class that is going to be injected with Angular 2 is decorated. However, best practice is to decorate injectables with `@Injectable()`, as it makes more sense to the reader.

## References
* https://medium.com/google-developers/exploring-es7-decorators-76ecb65fb841#.xfrpbvsf8

## Notes
1. <a name="decorators-es"></a>https://www.reddit.com/r/javascript/comments/46agmg/are_decorators_still_in_es2016/
1. <a name="injectable"></a>https://angular-2-training-book.rangle.io/handout/di/angular2/inject_and_injectable.html