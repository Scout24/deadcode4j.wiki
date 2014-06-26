### Usage
* [[deadcode4j-maven-plugin:find|deadcode4j v1.5: Usage#deadcode4j-maven-pluginfind]]
  Analyzes the project after triggering the _package_ phase.
* [[deadcode4j-maven-plugin:find-only|deadcode4j v1.5: Usage#deadcode4j-maven-pluginfind-only]]
  Analyzes the project __without__ triggering the _package_ phase. Use only when project is already packaged.
* [[deadcode4j-maven-plugin:help|deadcode4j v1.5: Usage#deadcode4j-maven-pluginhelp]]
  Lists the available goals & parameters.

### Features
Apart from bytecode analysis, *deadcode4j* supports several Frameworks and their *auto-magic*: Spring, Hibernate, most of JEE, Apache Tiles, Castor, Axis, JAXB and more. [[Here|deadcode4j v1.5: Features]] is the full list.  
It also offers various [[customization possibilities|deadcode4j v1.5: Features#customization]] to support *home-brewn* frameworks and black magic.

### Limitations
- Inner classes are always recognized as being referenced by the outer class and vice versa (even static inner classes). _This is not only true for the currently used Javassist, but also for BCEL. This suggests that this is an aspect of the JVM spec._

### False positives

*deadcode4j* knows not everything. Given the approaches listed above, classes reported as being dead may not necessarily be dead. So, don't delete blindly, but double-check the results. Known caveats are:

- *deadcode4j* does not consider test code, so classes used in tests only are deemed to be dead (this is a hint to move such classes to the test src)
- [Java reflection](http://docs.oracle.com/javase/tutorial/reflect/). There's no cure for that.
- Classes with a `main` method are not recognized as _dead code_ - the reason being that legacy code tends to have test routines defined in the the `main` method. You may ignore those, have a look at the configuration section below.
- As the Java compiler inlines constant expressions, class references may not exist in bytecode; this can be circumvented as outlined at [stackoverflow](http://stackoverflow.com/questions/1833581/when-to-use-intern-on-string-literals)
- The Java compiler also does something called [type erasure](http://docs.oracle.com/javase/tutorial/java/generics/erasure.html), thus a class defining a field `private List<Foo> = new List<>();` does not depend on the class `Foo` on bytecode level - which is the basis of *deadcode4j*'s dependency analysis
- Finally, if the analyzed project isn't closed but represents more of a public API or library, expect *deadcode4j* to report many classes which are indeed used by other projects

If you know of any other false positives, please report an [issue](https://github.com/ImmobilienScout24/deadcode4j/issues/new).

In general, I recommend using [ack](http://beyondgrep.com/) to manually double-check if a class is really dead.

## Configuration

If you want to configure the plugin and make use of some of its features, list *deadcode4j* in your `pom.xml`:

    <build>
      <pluginManagement>
        <plugins>
          <plugin>
            <groupId>de.is24.mavenplugins</groupId>
            <artifactId>deadcode4j-maven-plugin</artifactId>
            <version>1.5</version>
            <configuration>
              <annotationsMarkingLiveCode>
                <param>de.is24.deadcode4j.LiveCode</param>
              </annotationsMarkingLiveCode>
              <classesToIgnore>
                <!-- Java main class which IS used, I swear -->
                <param>de.is24.deadcode4j.Foo</param>
              </classesToIgnore>
            </configuration>
          </plugin>
        </plugins>
      </pluginManagement>
    </build>

As *deadcode4j* uses [semantic versioning](http://semver.org/)<sup>3</sup>, you could (theoretically) safely define the version as `<version>[1.4,1.5)</version>` (if the Maven installation you are using supports version ranges) to benefit from bugfixes immediately. However, [MNG-2742](http://jira.codehaus.org/browse/MNG-2742) prevents you to use version ranges for plugins. :(

Now run `mvn de.is24.mavenplugins:deadcode4j-maven-plugin:find-without-packaging` and you'll get

    [INFO] --- deadcode4j-maven-plugin:1.5:find-without-packaging (default-cli) @ someProject ---
    [INFO] Analyzed 42 class(es).
    [INFO] Ignoring 1 class(es) which seem(s) to be unused.
    [WARNING] Found 1 unused class(es):
    [WARNING]   de.is24.deadcode4j.Bar

_Note that it if you do not intend to bind *deadcode4j* to a lifecycle phase, it is sufficient to define *deadcode4j* under the `pluginManagement` section as listed above._

> <sup>3</sup> in its current state, *deadcode4j* considers its public API to be its Maven Plugin capabilities, i.e. the goals & configuration will be (semantically) stable as long as there is no major version change.
If you look at its internals, the names, signatures & semantics of the defined classes (like e.g. `de.is24.deadcode4j.analyzer.SimpleXmlAnalyzer`) may very well change, as they are NOT considered to be part of the public API (even though they are `public` classes).  
That said, if you simply use *deadcode4j* as a Maven Plugin, you could even define the version as `[1,2)` - if Maven would allow version ranges for plugins; if you mess with the code however, better stick to a defined version (as usual).

### Configuration Parameters

- **annotationsMarkingLiveCode**

    A list of fully qualified annotation classes which, if applied, mark classes as being _live code_

- **classesToIgnore**

    A list of fully qualified classes that should be ignored by *deadcode4j* (and thus not listed as being dead).

-   **customXmls**

    A list of definitions on how to analyze custom XML:

        <customXmls>
          <customXml>
            <endOfFileName>.xml</endOfFileName>
            <rootElement>root</rootElement>
            <xPaths>
              <param>element/text()</param>
              <param>anotherElement[@attributeValue='mandatory']/text()</param>
              <param>thirdElement/@attribute</param>
            </xPaths>
          </customXml>
          <!-- more custom XML -->
        </customXmls>

    -   **endOfFileName** _(mandatory)_

        The file suffix that needs to be matched in order to analyze a file

    -   **rootElement**

        The name of the root element that needs to be matched in order to analyze an XML file; specifying a root element speeds up the analysis

    -   **xPaths** _(mandatory)_

        A list of XPath definitions identifying an XML node which is to be recognized as a class being in use.
        Supported expressions are: `element/text()` and `element/@attribute`; an `element` can be restricted to have a specific attribute value by defining `element[@requiredAttribute='requiredValue']`

- **interfacesMarkingLiveCode**

    A list of fully qualified interface names which, if implemented, mark classes as being _live code_
    _see limitations mentioned in the **Features** section_

- **modulesToSkip**

    A list of the modules to skip

- **superClassesMarkingLiveCode**

    A list of fully qualified class names which, if extended, mark classes as being _live code_
    _see limitations mentioned in the **Features** section_