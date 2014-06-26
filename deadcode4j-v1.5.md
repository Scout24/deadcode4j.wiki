### Usage
* [[deadcode4j-maven-plugin:find|deadcode4j v1.5: Usage#deadcode4j-maven-pluginfind]]
  analyzes the project after triggering the _package_ phase.
* [[deadcode4j-maven-plugin:find-only|deadcode4j v1.5: Usage#deadcode4j-maven-pluginfind-only]]
  analyzes the project __without__ triggering the _package_ phase. Use only when your project is already packaged.
* [[deadcode4j-maven-plugin:help|deadcode4j v1.5: Usage#deadcode4j-maven-pluginhelp]]
  lists the available goals & parameters.

### Features
Apart from bytecode analysis, *deadcode4j* supports several Frameworks and their *auto-magic*: Spring, Hibernate, most of JEE, Apache Tiles, Castor, Axis, JAXB and more. [[Here|deadcode4j v1.5: Features]] is the full list.  
It also offers various [[customization possibilities|deadcode4j v1.5: Features#customization]] to support *home-brewn* frameworks and more black magic.

Nevertheless, there's always a chance that _deadcode4j_ reports [[false positives|deadcode4j v1.5: False Positives]] - so don't remove a class prematurely.

As *deadcode4j* uses [semantic versioning](http://semver.org/)<sup>3</sup>, you could (theoretically) safely define the version as `<version>[1.4,1.5)</version>` (if the Maven installation you are using supports version ranges) to benefit from bugfixes immediately. However, [MNG-2742](http://jira.codehaus.org/browse/MNG-2742) prevents you to use version ranges for plugins. :(

> <sup>3</sup> in its current state, *deadcode4j* considers its public API to be its Maven Plugin capabilities, i.e. the goals & configuration will be (semantically) stable as long as there is no major version change.
If you look at its internals, the names, signatures & semantics of the defined classes (like e.g. `de.is24.deadcode4j.analyzer.SimpleXmlAnalyzer`) may very well change, as they are NOT considered to be part of the public API (even though they are `public` classes).  
That said, if you simply use *deadcode4j* as a Maven Plugin, you could even define the version as `[1,2)` - if Maven would allow version ranges for plugins; if you mess with the code however, better stick to a defined version (as usual).