#Installation

The first step to get started with is setting up the build environment. As an example, we will assume a requirement for XML support. To achieve this, we can either download the [[jars]] we need, modabi-core and modabi-xml, and manually add them to our classpath, or if we are using a build tool which supports Maven artefact resolution we can add the following dependencies to our build:

```xml
<dependency>
	<groupId>uk.co.strangeskies</groupId>
	<artifactId>modabi-core</artifactId>
	<version>1.0.0</version>
</dependency>

<dependency>
	<groupId>uk.co.strangeskies</groupId>
	<artifactId>modabi-xml</artifactId>
	<version>1.0.0</version>
</dependency>
```

Users interested in building from source, or making contributions, should check out the [[Developers]] section.

#Loading a Schema

For now we will start with a simple example just to demonstrate the system in action and to make sure our build environment is set up correctly. The details of the schema definition we use will not be covered to any significant depth here.

##Class Definition

First, let's define a simple class to be bound and unbound to and from XML. No special consideration for Modabi needs to be made at this point in the design of the class.

```java
package uk.co.strangeskies.modabi.example.person;

public class Person {
	private final String firstName;
	private final String secondName;

	public Person(String firstName, String secondName) {
		this.firstName = firstName;
		this.secondName = secondName;
	}

	public String getFirstName() {
		return firstName;
	}

	public String getSecondName() {
		return secondName;
	}
}
```

##Schema Definition

Now we need to define a schema so that we can bind and unbind to and from this class.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<schema xmlns:ex="http://example.modabi.strangeskies.co.uk/2014-01-01/"
	xmlns="http://schema.modabi.strangeskies.co.uk/2014-01-01/" name="ex:BasicExample">
	<models>
		<model name="ex:person" dataClass="uk.co.strangeskies.modabi.example.Person"
			bindingStrategy="CONSTRUCTOR">
			<inputSequence name="ex:constructor">
				<simple name="ex:firstName" />
				<simple name="ex:lastName" />
			</inputSequence>
		</model>
	</models>
</schema>
```

##Data Definition

And it's as simple as that, now we're ready to try binding some data! Here is an example of an XML data file which conforms to the schema we just defined. It's clearly too simplistic to be useful in a real-life program, but it is sufficient to serve as an example here.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<person xmlns="http://example.modabi.strangeskies.co.uk/2014-01-01/">
	<firstName>Jane</firstName>
	<secondName>Doe</secondName>
</person>
```

##In Action

Now we will create a small main class to test out our new schema definition.

```java
package uk.co.strangeskies.modabi.example.person;

import uk.co.strangeskies.modabi.schema.processing.SchemaManager;
import uk.co.strangeskies.modabi.schema.processing.impl.SchemaManagerImpl;
import uk.co.strangeskies.modabi.xml.impl.XMLSource;

public class PersonTest {
	public static void main(String... args) {
		new PersonTest().run();
	}

	private void run() {
		SchemaManager manager = new SchemaManagerImpl();

		manager.registerSchemaBinding(new XMLSource(getClass().getResourceAsStream(
				"/uk/co/strangeskies/modabi/example/person/PersonSchema.xml")));

		Person person = manager.bind(
				Person.class,
				new XMLSource(getClass().getResourceAsStream(
						"/uk/co/strangeskies/modabi/example/person/PersonData.xml")));

		System.out.println(person.getFirstName() + ", " + person.getSecondName());
	}
}
```

##Next Steps

Now that we have got things up and running, we can start to take a look at some more complex [[Examples]]. Alternatively, we can dive right into the [[Schema Definition Format]] documentation, or the [[API]] documentation.