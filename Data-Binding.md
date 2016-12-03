In Angular 2, two-way binding is denoted by `[()]`, descriptively referred to as a "banana in a box". This syntax is a shortcut for defining both property binding (from the component to the view) and event binding (from the view to the component), thereby providing two-way binding.

```html
<input [(ngModel)]="favoriteHero" />
```

## References
* https://angular.io/docs/ts/latest/cookbook/a1-a2-quick-reference.html (Look under ng-model)