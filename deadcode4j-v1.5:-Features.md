*deadcode4j* takes several approaches to analyze if a class is still in use or not:

- statical code analysis using [Javassist](http://www.jboss.org/javassist/), recognizing class dependencies<sup>1</sup>
- parsing [Spring XML files](http://projects.spring.io/spring-framework/): files ending with `.xml` are examined
    - each `bean` element's `class` attribute is treated as _live code_
    - [CXF endpoint definitions](http://cxf.apache.org/schemas/jaxws.xsd): each `endpoint` element's `implementor`/`implementorClass` attribute is treated as _live code_
    - [Quartz job definitions](http://docs.spring.io/spring/docs/3.0.x/reference/scheduling.html#scheduling-quartz-jobdetail): each `property` element's `class` attribute is treated as _live code_ if it has an `name` attribute of `jobClass`
    - [Spring View resolvers](http://docs.spring.io/spring/docs/3.0.x/reference/view.html#view-tiles-url): each `property` element's `class` attribute is treated as _live code_ if it has an `name` attribute of `viewClass`
    - recognizes [Spring XML NamespaceHandlers](http://docs.spring.io/spring/docs/3.2.x/spring-framework-reference/html/extensible-xml.html) as _live code_
- recognizing classes annotated with those [Spring annotations](http://docs.spring.io/spring/docs/3.2.4.RELEASE/spring-framework-reference/html/beans.html#beans-stereotype-annotations) as _live code_:
    - `org.springframework.context.annotation.Configuration`
    - `org.springframework.jmx.export.annotation.ManagedResource`
    - `org.springframework.stereotype.Component`
    - `org.springframework.stereotype.Controller`
    - `org.springframework.stereotype.Service`
    - `org.springframework.stereotype.Repository`
- parsing `web.xml`
    - recognizing listed listeners, filters & servlets (according to the [XSD](http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd) files)
    - look for the parameters defined by Spring's [ContextLoader](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/web/context/ContextLoader.html) and [FrameworkServlet](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/web/servlet/FrameworkServlet.html): `contextClass` & `contextInitializerClasses`, treating the configured classes as _live code_
    - if the `metadata-complete` attribute isn't explicitly set to `false`:
        - implementations of [`javax.servlet.ServletContainerInitializer`](http://docs.oracle.com/javaee/6/api/javax/servlet/ServletContainerInitializer.html) are treated as _live code_
        - implementations of [`org.springframework.web.WebApplicationInitializer`](http://docs.spring.io/spring/docs/3.1.x/javadoc-api/org/springframework/web/WebApplicationInitializer.html) are treated as _live code_
- parsing [`*.tld`](http://docs.oracle.com/javaee/5/tutorial/doc/bnamu.html) files: recognizing custom tags, tag extra infos, listeners, tag library validators & EL functions
- parsing [`faces-config.xml`](http://xmlns.jcp.org/xml/ns/javaee/web-facesconfig_2_2.xsd) files: recognizing those element classes as _live code_: `action-listener`, `application-factory`, `attribute-class`, `base-name`, `behavior-class`, `client-behavior-renderer-class`, `component-class`, `converter-class`, `converter-for-class`, `el-resolver`, `exception-handler-factory`, `external-context-factory`, `facelet-cache-factory`, `faces-config-value-classType`, `faces-context-factory`, `flash-factory`, `flow-handler-factory`, `key-class`, `lifecycle-factory`, `managed-bean-class`, `navigation-handler`, `partial-view-context-factory`, `phase-listener`, `property-class`, `property-resolver`, `referenced-bean-class`, `render-kit-class`, `render-kit-factory`, `renderer-class`, `resource-handler`, `source-class`, `state-manager`, `system-event-class`, `system-event-listener-class`, `tag-handler-delegate-factory`, `validator-class`, `value-class`, `variable-resolver`, `view-declaration-language-factory`, `view-handler`, `visit-context-factory`
- recognizing classes annotated with JEE annotations as _live code_:
    - [`javax.annotation.ManagedBean`](http://docs.oracle.com/javaee/6/api/javax/annotation/ManagedBean.html)
    - [`javax.inject.Named`](http://docs.oracle.com/javaee/6/api/javax/inject/Named.html)
    - [`javax.persistence.metamodel.StaticMetamodel`](http://docs.oracle.com/javaee/6/api/javax/persistence/metamodel/StaticMetamodel.html)
    - JAXB annotation [`javax.xml.bind.annotation.XmlRegistry`](http://docs.oracle.com/javaee/6/api/javax/xml/bind/annotation/XmlRegistry.html)
    - JAXB annotation [`javax.xml.bind.annotation.XmlSchema`](http://docs.oracle.com/javaee/6/api/javax/xml/bind/annotation/XmlSchema.html)
    - [JSF](https://javaserverfaces.java.net/) annotations `javax.faces.component.behavior.FacesBehavior`, `javax.faces.convert.FacesConverter`, `javax.faces.event.ListenerFor`, `javax.faces.event.ListenersFor`, `javax.faces.event.NamedEvent`, `javax.faces.render.FacesBehaviorRenderer`, `javax.faces.render.FacesRenderer`, `javax.faces.validator.FacesValidator`, `javax.faces.view.facelets.FaceletsResourceResolver`
- parsing [Spring Web Flow XML](http://www.springframework.org/schema/webflow/spring-webflow-2.0.xsd): files ending with `.xml` are examined
    - each `attribute` element's `type` attribute is treated as _live code_
    - each `evaluate` element's `result-type` attribute is treated as _live code_
    - each `input` element's `type` attribute is treated as _live code_
    - each `output` element's `type` attribute is treated as _live code_
    - each `set` element's `type` attribute is treated as _live code_
    - each `var` element's `class` attribute is treated as _live code_
- parsing [Apache Tiles](http://tiles.apache.org) XML definition files: files ending with `.xml` are examined
    - each `definition` element's `preparer` attribute is treated as _live code_
    - each `bean` element's `classtype` attribute is treated as _live code_
    - each `item` element's `classtype` attribute is treated as _live code_
- processing [Hibernate Annotations](http://docs.jboss.org/hibernate/annotations/3.5/reference/en/html/)
    - recognizing the `strategy` value of the [`org.hibernate.annotations.GenericGenerator`](http://docs.jboss.org/hibernate/annotations/3.5/api/org/hibernate/annotations/GenericGenerator.html) annotation as _live code_
        - issue a warning if a `@GenericGenerator` is defined more than once with the same `name`
    - recognizing classes annotated with [`org.hibernate.annotations.GenericGenerator`](http://docs.jboss.org/hibernate/orm/4.2/manual/en-US/html/ch05.html#mapping-declaration-id-generator) that are referenced by another class via [`javax.persistence.GeneratedValue`](http://docs.oracle.com/javaee/6/api/javax/persistence/GeneratedValue.html) annotation's `generator` value as _live code_
    - recognizing the `type` value of the [`org.hibernate.annotations.Type`](http://docs.jboss.org/hibernate/annotations/3.5/api/org/hibernate/annotations/Type.html) annotation as _live code_
    - recognizing classes annotated with a [`org.hibernate.annotations.TypeDef`](http://docs.jboss.org/hibernate/annotations/3.5/api/org/hibernate/annotations/TypeDef.html) that are referenced by another class in the project as _live code_
        - issue a warning if a `@TypeDef` is defined more than once with the same `name`
- recognizing `*Descriptor` classes being generated by [Castor](http://castor.codehaus.org/) as _live code_
- recognizing service classes defined within [Axis `.wsdd` files](http://axis.apache.org/axis/java/reference.html#Deployment_WSDD_Reference) as _live code_
- recognizing aspects defined within `aop.xml` as _live code_; supports both [AspectJ](http://eclipse.org/aspectj/) and [AspectWerkz](http://aspectwerkz.codehaus.org/)

### Customization
- recognizing classes annotated with custom specified annotations as _live code_
- recognizing classes *directly*<sup>2</sup> implementing custom specified interfaces as _live code_
- recognizing classes *directly*<sup>3</sup> extending custom specified classes as _live code_
- custom XML file parsing: treating classes referenced in elements' text or attributes as _live code_

> <sup>1</sup> Inner classes are always recognized as being referenced by the outer class and vice versa (even static inner classes). _This is not only true for the currently used Javassist, but also for BCEL. This suggests that this is an aspect of the JVM spec._  
> <sup>2</sup> When examining `class C extends B implements A`, only `B` is recognized as implementing `A`; you can circumvent this by defining `C extends B implements A`  
> <sup>3</sup> When examining `class C extends B extends A`, only `B` is recognized as subclass of `A`; no circumvention here - create an issue if you think this is absolutely required!