Features
--------
* [ ] support Java8
    * see [matazoid/javaparser #27](https://github.com/matozoid/javaparser/issues/27)
        * help define appropriate javacc grammar file
    * use JDK's AST compiler
        * http://java.dzone.com/articles/using-java-compiler-tree-api
        * http://www.tutego.de/blog/javainsel/2012/07/mit-der-internen-compiler-api-auf-den-ast-einer-klasse-zugreifen/
        * https://today.java.net/pub/a/today/2008/04/10/source-code-analysis-using-java-6-compiler-apis.html
* [ ] recognize cyclic dependencies
    * [ ] actually, better to report which parts of the code are really used
    * [ ] "really used" means either marked as such manually or because the application breaks if the class (and its minions) is removed, i.e. the class is listed in sth. like web.xml
    * [ ] then we work on transitively from there
* [ ] _Detection 2.0_
    * [ ] check if a Spring bean is really used
    * [ ] check if JSF stuff is really used
    * [ ] generate a report
    * [ ] consider only listed Spring Web Flow XML files
* [ ] JBoss XML files (can be done using custom XML for the moment)
* [ ] JSP imports (with plain parsing, this means a huge effort; better look for a way to use [Jspc](http://mojo.codehaus.org/jspc-maven-plugin/) and parse the bytecode?
* [ ] Class.forName (this would probably require to analyze the .java files; also, it is most likely that this is done in a dynamic matter)

Internals
---------
* [ ] see if JDK's [`jdeps`](http://bugs.java.com/bugdatabase/view_bug.do?bug_id=8003562) can be used instead of the custom dependency detection
