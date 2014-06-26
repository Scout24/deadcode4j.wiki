_deadcode4j_ v2.0.0 is not yet released.

### Usage
* [[deadcode4j-maven-plugin:find|deadcode4j v2.0.0: Usage#deadcode4j-maven-pluginfind]]
  analyzes the project after triggering the _package_ phase.
* [[deadcode4j-maven-plugin:find-only|deadcode4j v2.0.0: Usage#deadcode4j-maven-pluginfind-only]]
  analyzes the project __without__ triggering the _package_ phase. Use only when your project is already packaged.
* [[deadcode4j-maven-plugin:help|deadcode4j v2.0.0: Usage#deadcode4j-maven-pluginhelp]]
  lists the available goals & parameters.

### Features
Apart from bytecode analysis, *deadcode4j* supports several Frameworks and their *auto-magic*: Spring, Hibernate, most of JEE, Apache Tiles, Castor, Axis, JAXB and more. [[Here|deadcode4j v2.0.0: Features]] is the full list.  
It also offers various [[customization possibilities|deadcode4j v2.0.0: Features#customization]] to support *home-brewn* frameworks and more black magic.

Nevertheless, there's always a chance that _deadcode4j_ reports [[false positives|deadcode4j v2.0.0: False Positives]] - so don't remove a class prematurely.