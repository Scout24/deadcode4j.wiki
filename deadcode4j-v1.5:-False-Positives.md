*deadcode4j* neither knows each and every framework nor does it recognize all corner cases of those frameworks it supports. That said, classes reported as being dead may not necessarily be dead. So, don't delete blindly, but double-check the results. Known caveats are:

- *deadcode4j* does not consider test code, so classes used in tests only are deemed to be dead (this is a hint to move such classes to the test src)
- [Java reflection](http://docs.oracle.com/javase/tutorial/reflect/). There's no cure for that.
- Classes with a `main` method are not recognized as _dead code_ - the reason being that legacy code tends to have test routines defined in the the `main` method. You may ignore those, have a look at the configuration section below.
- As the Java compiler inlines constant expressions, class references may not exist in bytecode; this can be circumvented as outlined at [stackoverflow](http://stackoverflow.com/questions/1833581/when-to-use-intern-on-string-literals)
- The Java compiler also does something called [type erasure](http://docs.oracle.com/javase/tutorial/java/generics/erasure.html), thus a class defining a field `private List<Foo> = new List<>();` does not depend on the class `Foo` on bytecode level - which is the basis of *deadcode4j*'s dependency analysis
- Finally, if the analyzed project isn't closed but represents more of a public API or library, expect *deadcode4j* to report many classes which are indeed used by other projects

If you know of any other false positives, please report an [issue](https://github.com/ImmobilienScout24/deadcode4j/issues/new).

In general, I recommend using [ack](http://beyondgrep.com/) to manually double-check if a class is really dead.  
Also, inspecting the implemented interfaces, the superclasses and annotations of a supposedly dead class should be done before finally dumping the code.