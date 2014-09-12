If you want to configure the plugin and make use of some of its features, list *deadcode4j* in your `pom.xml`:

    <build>
      <pluginManagement>
        <plugins>
          <plugin>
            <groupId>de.is24.mavenplugins</groupId>
            <artifactId>deadcode4j-maven-plugin</artifactId>
            <version>2.0.0</version>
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

_Note that it if you do not intend to bind *deadcode4j* to a lifecycle phase, it is sufficient to define *deadcode4j* under the `pluginManagement` section as listed above._  
Now run `mvn de.is24.mavenplugins:deadcode4j-maven-plugin:find-only` (assuming your project is *packaged*) and you'll get

    [INFO] --- deadcode4j-maven-plugin:2.0.0:find-only (default-cli) @ someProject ---
    [INFO] Analyzed 42 class(es).
    [INFO] Ignoring 1 class(es) which seem(s) to be unused.
    [WARNING] Found 1 unused class(es):
    [WARNING]   de.is24.deadcode4j.Bar

### Configuration Parameters

-   **annotationsMarkingLiveCode**

    A list of fully qualified annotation classes which, if applied, mark classes as being _live code_.

-   **classesToIgnore**

    A list of fully qualified classes that should be ignored by *deadcode4j* (and thus not listed as being dead).

-   **customXmls**

    A list of definitions on how to analyze XML files:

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

        The file suffix that needs to be matched in order to analyze a file.

    -   **rootElement**

        The name of the root element that needs to be matched in order to analyze an XML file; specifying a root element speeds up the analysis.

    -   **xPaths** _(mandatory)_

        A list of XPath definitions identifying an XML node which is to be recognized as a class being in use.
        Supported expressions are: `element/text()` and `element/@attribute`; an `element` can be restricted to have a specific attribute value by defining `element[@requiredAttribute='requiredValue']`.

-   **ignoreMainClasses**

    Mark all classes with a `main` method as being _live code_.

-   **interfacesMarkingLiveCode**

    A list of fully qualified interface names which, if implemented, mark classes as being _live code_.

-   **modulesToSkip**

    A list of the modules to skip.

-   **skipSendingUsageStatistics**

    Set to `true` to skip sending usage statistics; set to `false` to send statistics without user interaction.
    When running Maven with the `-o` flag, sendings statistics is skipped. Likewise, if this property is not set to `false` and Maven runs with the `-B` flag, statistics are not send.  
    __User property__ is `deadcode4j.skipSendingStatistics`                                                    

-   **skipUpdateCheck**

    Set to `true` to skip the update check performed at startup.
    When running Maven with the `-o` flag, checking for updates is skipped.  
    __User property__ is `deadcode4j.skipUpdate`

-   **superClassesMarkingLiveCode**

    A list of fully qualified class names which, if extended, mark classes as being _live code_.

-   **usageStatisticsComment**

    A comment to send along with the usage statistics.  
    State a testimonial, refer to your project, provide a way to contact you, request a feature, have fun!  
    __User property__ is `deadcode4j.statisticsComment`