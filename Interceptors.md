You no longer register interceptors in Angular.  Instead, you extend Http and create a factory that returns the new subclasss, then register that provicer in `@ngModule`.


## References
* https://pub.scotch.io/@kashyapmukkamala/using-http-interceptor-with-angular2