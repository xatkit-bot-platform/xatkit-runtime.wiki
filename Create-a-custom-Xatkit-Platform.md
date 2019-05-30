Xatkit provides a modular architecture that can be extended with new platforms and integrated in existing applications. In this tutorial we will see as an example how to create a new platform that can be used to store data in [Neo4j](https://neo4j.com/).

*Duration: 45 minutes*

## Installation

This tutorial requires to have an Eclipse application with the Xatkit plugins installed. Check [this tutorial](Installation) to learn how to install them.

Creating custom platforms requires to have a local build of the framework installed in your maven `.m2` repository. To do so, clone the [Xatkit repository](https://github.com/xatkit-bot-platform/xatkit) and run the following commands:

```bash
git clone https://github.com/xatkit-bot-platform/xatkit
cd xatkit
mvn clean install -DskipTests
```

**Note**: the `-DskipTests` flag skips the tests when building the framework, you can learn more about test requirements [here]().

> **Useful Tips** Creating custom platforms does not require to have a local build of the eclipse plugins. You can reuse your Eclipse installation from the previous tutorials.

We are aware that building Jarvis locally can be painful to newcomers, we plan to distribute the framework on Maven central to ease the process of creating new platforms. You can track the progress of this feature [here](https://github.com/xatkit-bot-platform/xatkit/issues/217).

Once Jarvis sources are compiled and installed, create a new folder that will contain the different parts of our Neo4j platform:

```bash
mkdir neo4j-platform
```

## Create a Neo4j platform file

The first step of this tutorial is the creation of the `.platform` file that will be imported by our execution models. 

Create a new project in Eclipse by navigating `File > New > Project` and select `Project`  in the `General` menu. Set the `Project name` to `platform`, untick the `Use default location` checkbox, and set the project's `location`  to the following folder: `neo4j-platform/platform`.

Create a new file at the root of this project and name it `Neo4jPlatform.platform`. Confirm in the following pop-up that you want to convert the project into an XText project. Eclipse will then open the *platform editor* we will use to specify the actions of our Neo4j platform. Fill the opened file with the following content:

![Neo4jPlatform file](img/neo4j-platform.png)

This file contains several pieces of information:

- The first line sets the name of the platform. It is a good practice to use the file name as the name of the platform.
- The second line sets the *path* of the platform. This path corresponds to the location of the Java class that will be loaded at runtime by Jarvis to create the concrete platform and compute the actions. In this example, we used the `edu.uoc.som.jarvis` prefix that is commonly used across the Xatkit projects. We will reuse this path in the next part of this tutorial.
- The remaining lines correspond to the available actions in our platform. In this tutorial we focus on three actions that can be computed over the underlying Neo4j database (note that this tutorial does not require any knowledge of Neo4j's API or graph databases, if you want to learn more about these databases check the [Neo4j website](http://neo4j.com/)): 
  - **CreateNode**: creates a new node in the database with the provided *label*
  - **AddProperty**: sets a new property to the provided *node* with the given *key* and *value*
  - **CreateRelationship**: creates a directed relationship between the provided *nodes* and labels it with the provided *label*

That's all for the platform definition! In the following we will create a test project that relies on our Neo4j platform, then we'll move on the concrete implementation of the platform and its actions.

## Test the Neo4jPlatform in an Execution model

Our new *Neo4jPlatform* can now be imported in execution models, and its actions can be triggered when a specific intent is received. 

Create a new project in your Eclipse workspace and store it in the following location: `neo4j-platform/examples/neo4j-bot`. Create a new `Neo4jBotLibrary.intent` file containing the following *intent library* specification:

![Neo4jPlatform file](img/neo4j-bot-intent.png)

These *intents* correspond to basic instructions that can be given by the bot user to create nodes, set properties, and define relationships between nodes.

We can now create the `Neo4jBotExecution.execution` file,  and fill it with the following content representing the execution logic of the chatbot:

![Neo4jPlatform file](img/neo4j-bot-execution.png)

This execution model binds the *intents* from the `Neo4jBotLibrary` to the `Neo4jPlatform`'s actions defined above. Note that we do not detail in this tutorial the content of this execution model. You can learn more on execution models in [this tutorial]().

> **Useful Tips** The Neo4j platform can be imported using the relative path in the Eclipse workspace (`Neo4jPlatform/Neo4jPlatform.xmi`) or an absolute path to the `Neo4jPlatform.xmi` file.

We now have a bot to test our platform. The next step of this tutorial shows how to implement the Neo4j platform and its actions and integrate them in the Jarvis framework.

## Create the Neo4j platform implementation

Jarvis is developed in Java and built using maven. In this part of the tutorial we cover the creation of a new maven project that contains the implementation of our Neo4j platform, and its integration in the Jarvis framework.

Create a new `neo4j-platform/runtime` folder. This folder will be used to store the implementation of our platform. Create a new `pom.xml` file in the folder, and fill it with the following content:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>edu.uoc.som.jarvis</groupId>
    <artifactId>neo4j-platform</artifactId>
    <version>1.0.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
    </properties>


    <dependencies>

        <dependency>
            <groupId>edu.uoc.som.jarvis</groupId>
            <artifactId>core</artifactId>
            <version>1.0.1-SNAPSHOT</version>
            <scope>provided</scope>
        </dependency>

        <dependency>
            <groupId>org.neo4j</groupId>
            <artifactId>neo4j</artifactId>
            <version>3.5.4</version>
        </dependency>

    </dependencies>
</project>
```

Our `pom.xml` file contains two dependencies: 

- `edu.uoc.som.jarvis.core`: the core component of the Jarvis framework that is extended by our platform. Note that this dependency has the `provided` scope, meaning that the `core` component will be available in the classpath at runtime.
- `org.neo4j.neo4j`: the Neo4j dependency we use to access the database and store our nodes and relationships.

Create a new package `edu.uoc.som.jarvis.neo4j.platform` package in the `neo4j-platform/runtime/src/main/java` folder, and create a new `Neo4jPlatform` class inside it with the following content. **Note**: the path of the created `Neo4jPlatform` must match the `path` value in the `Neo4jPlatform.platform` file we created in the first step of this tutorial.

```java
package edu.uoc.som.jarvis.neo4j.platform;

import edu.uoc.som.jarvis.core.JarvisCore;
import edu.uoc.som.jarvis.core.platform.RuntimePlatform;
import org.apache.commons.configuration2.Configuration;
import org.neo4j.graphdb.GraphDatabaseService;
import org.neo4j.graphdb.factory.GraphDatabaseFactory;

import java.io.File;

import static fr.inria.atlanmod.commons.Preconditions.checkArgument;
import static java.util.Objects.nonNull;

/**
 * Manages a connection to a Neo4j database.
 * <p>
 * This platform can be used in execution models by importing <i><project_root>/platform/Neo4jPlatform
 * .xmi</i>, and provides the following actions:
 * <ul>
 * <li>{@link edu.uoc.som.jarvis.neo4j.platform.action.CreateNode}: creates a new node in the database</li>
 * <li>{@link edu.uoc.som.jarvis.neo4j.platform.action.AddProperty}: adds a property to a given node</li>
 * <li>{@link edu.uoc.som.jarvis.neo4j.platform.action.CreateRelationship}: creates a relationship between two
 * nodes</li>
 * </ul>
 */
public class Neo4jPlatform extends RuntimePlatform {

    /**
     * The {@link Configuration} key used to store the path of the Neo4j database to use with this platform.
     * <p>
     * The provided path can be relative or absolute.
     */
    public static final String NEO4J_DB_PATH_KEY = "jarvis.neo4j.db.path";

    /**
     * The {@link String} representing the path of the Neo4j database to use with this platform.
     */
    private String dbPath;

    /**
     * The raw {@link GraphDatabaseService} used to interact with the Neo4j database.
     * <p>
     * The {@link GraphDatabaseService} is initialized with the provided {@link #dbPath}.
     */
    private GraphDatabaseService dbService;

    /**
     * Constructs a new {@link Neo4jPlatform} with the provided {@link JarvisCore} and {@link Configuration}.
     * <p>
     * This constructor initializes the underlying connection to the Neo4j database using the database path provided
     * in the {@link Configuration}.
     * <p>
     * <b>Note:</b> {@link Neo4jPlatform} requires a valid database path to be initialized, and calling the default
     * constructor will throw an {@link IllegalArgumentException} when looking for the database path.
     *
     * @param jarvisCore    the {@link JarvisCore} instance associated to this runtime platform
     * @param configuration the {@link Configuration} used to retrieve the database path
     * @throws NullPointerException     if the provided {@code jarvisCore} or {@code configuration} is {@code null}
     * @throws IllegalArgumentException if the provided database path is {@code null} or empty
     */
    public Neo4jPlatform(JarvisCore jarvisCore, Configuration configuration) {
        super(jarvisCore, configuration);
        dbPath = configuration.getString(NEO4J_DB_PATH_KEY);
        checkArgument(nonNull(dbPath) && !dbPath.isEmpty(), "Cannot construct a Neo4j database with the provided " +
                "path: %s", dbPath);
        this.dbService = new GraphDatabaseFactory().newEmbeddedDatabase(new File(dbPath));
        registerShutdownHook(dbService);
    }

    /**
     * Returns the raw {@link GraphDatabaseService} used to interact with the Neo4j database.
     *
     * @return the raw {@link GraphDatabaseService} used to interact with the Neo4j database
     */
    public GraphDatabaseService getDbService() {
        return this.dbService;
    }

    /**
     * Registers a shutdown hook that properly closes the database when the JVM is stopped.
     *
     * @param dbService the {@link GraphDatabaseService} to close
     */
    private static void registerShutdownHook(final GraphDatabaseService dbService) {
        Runtime.getRuntime().addShutdownHook(new Thread() {
            @Override
            public void run() {
                dbService.shutdown();
            }
        });
    }

}

```

There are several important points regarding the `Neo4jPlatform` class:

- All the platform implementation must extend the `RuntimePlatform` class. This class is used internally by the Jarvis framework to dynamically load the platform.
- The platform **must define a single constructor with two parameters**: a `JarvisCore` object that ensures the connection with the framework's core component, and a `Configuration` that represent the configuration file loaded with Jarvis. This configuration file is used to pass specific arguments to the platform in a generic way (e.g. the Slack token for the Slack platform used in the previous tutorials).
- The `Neo4jPlatform` constructor uses the configuration to retrieve the path of the database to use, and initializes a Neo4j `GraphDatabaseService` from it. It also registers a shutdown hook, which is a good practice documented on the Neo4j website to ensure that the database is properly closed when the JVM stops.
- We also define a getter that allows to access the `GraphDatabaseService` from external classes. This getter will be used by the concrete actions to access the database.

> **Useful Tips** Concrete implementation of the `RuntimePlatform` class are typically used to store information that are reused across the platform's actions, such as database connections or identification tokens.

Note that the `Neo4jPlatform` class does not contain any reference to its actions. Jarvis uses a *convention over configuration* approach that allows to dynamically load actions located in the `action` package of the platform based on the action names defined in the `.platform` file. Create a new `edu.uoc.som.jarvis.neo4j.platform.action` package, and create the following `CreateNode` class in it. 

```java
package edu.uoc.som.jarvis.neo4j.platform.action;

import edu.uoc.som.jarvis.core.platform.action.RuntimeAction;
import edu.uoc.som.jarvis.core.session.JarvisSession;
import edu.uoc.som.jarvis.neo4j.platform.Neo4jPlatform;
import fr.inria.atlanmod.commons.log.Log;
import org.neo4j.graphdb.GraphDatabaseService;
import org.neo4j.graphdb.Label;
import org.neo4j.graphdb.Node;
import org.neo4j.graphdb.Transaction;

import static java.util.Objects.isNull;

/**
 * Creates a new node with the provided {@code label}.
 * <p>
 * This class relies on the {@link Neo4jPlatform}'s {@link org.neo4j.graphdb.GraphDatabaseService} to create and
 * store the node in the associated Neo4j database.
 */
public class CreateNode extends RuntimeAction<Neo4jPlatform> {

    /**
     * The label of the node to create.
     */
    private String label;

    /**
     * Constructs a new {@link CreateNode} action with the provided {@code runtimePlatform}, {@code session}, and
     * {@code label}.
     *
     * @param runtimePlatform the {@link Neo4jPlatform} containing the database to create a node in
     * @param session         the {@link JarvisSession} associated to this action
     * @param label           the label to assign to the node
     */
    public CreateNode(Neo4jPlatform runtimePlatform, JarvisSession session, String label) {
        super(runtimePlatform, session);
        this.label = label;
    }

    /**
     * Creates a new node with the provided {@code label} and store it in the {@link Neo4jPlatform}'s Neo4j database.
     * <p>
     * This action opens a new transaction to create the node and closes it with a success code once the node has been
     * created.
     * <p>
     * <b>Note:</b> if the provided {@code label} is {@code null} a node without label is created.
     *
     * @return the created {@link Node}
     */
    @Override
    protected Object compute() {
        GraphDatabaseService dbService = this.runtimePlatform.getDbService();
        /*
         * Start a new transaction to create the node.
         */
        Transaction tx = dbService.beginTx();
        Node node;
        if(isNull(this.label)) {
            node = dbService.createNode();
        } else {
            node = dbService.createNode(Label.label(this.label));
        }
        Log.info("{0} created node {1}", this.getClass().getSimpleName(), node);
        /*
         * Closes the transaction: each action is executed in an individual thread and cannot reuse other action's
         * transactions.
         */
        tx.success();
        tx.close();
        return node;
    }
}
```

There are several important things to take into account when creating a new action:

- All the actions extend the `RuntimeAction` class that is used by Jarvis core component to initialize the action. Note that the name of the action class must match the name of the action defined in the `.platform` file defined above.
- The `CreateNode` action defines a single constructor with three parameters: `Neo4jPlatform`, `JarvisSession`, and a `String` representing the label of the node to create. The first two parameters are common to all the Jarvis actions, and allow to connect the action with the core component. The third parameter corresponds to the action parameter defined in the `.platform` file. Note that `RuntimeAction` constructor can define as many parameters as required.
- `RuntimeAction` constructors should only contain initialization code (e.g. set attribute, check arguments). The execution logic should be defined in the `compute()` method that is dynamically invoked by the framework when the action is triggered.
- Our `CreateNode`'s `compute()` method reuses the `getDatabaseService` getter defined above to access the database stored in the platform, and uses it to create a new node with the given label. The method also ensures that the operation is performed within a transaction, and return the created node.

The `AddProperty` and `CreateRelationship` actions are defined using the same pattern, you can find below their implementation:

**AddProperty.java**

```java
package edu.uoc.som.jarvis.neo4j.platform.action;

import edu.uoc.som.jarvis.core.platform.action.RuntimeAction;
import edu.uoc.som.jarvis.core.session.JarvisSession;
import edu.uoc.som.jarvis.neo4j.platform.Neo4jPlatform;
import fr.inria.atlanmod.commons.log.Log;
import org.neo4j.graphdb.GraphDatabaseService;
import org.neo4j.graphdb.Node;
import org.neo4j.graphdb.Transaction;

import static fr.inria.atlanmod.commons.Preconditions.checkNotNull;

/**
 * Adds a property to the provided {@code node}.
 * <p>
 * This class relies on the {@link Neo4jPlatform}'s {@link org.neo4j.graphdb.GraphDatabaseService} to create and
 * store the property in the associated Neo4j database.
 */
public class AddProperty extends RuntimeAction<Neo4jPlatform> {

    /**
     * The {@link Node} to add a property to.
     */
    private Node node;

    /**
     * The key of the property to add.
     */
    private String key;

    /**
     * The value of the property to add.
     */
    private String value;

    /**
     * Constructs a new {@link AddProperty} action with the provided {@code runtimePlatform}, {@code session}, {@code
     * node}, {@code key}, and {@code value}.
     *
     * @param runtimePlatform the {@link Neo4jPlatform} containing the database to store the created property
     * @param session         the {@link JarvisSession} associated to this action
     * @param node            the node to add a property to
     * @param key             the key of the property to add
     * @param value           the value of the property to add
     * @throws NullPointerException if the provided {@code node} or {@code key} is {@code null}
     */
    public AddProperty(Neo4jPlatform runtimePlatform, JarvisSession session, Node node, String key, String value) {
        super(runtimePlatform, session);
        checkNotNull(node, "Cannot construct a %s action with the provided node %s", this.getClass().getSimpleName(),
                node);
        checkNotNull(key, "Cannot construct a %s action with the provided key %s", this.getClass().getSimpleName(),
                key);
        this.node = node;
        this.key = key;
        this.value = value;
    }

    /**
     * Creates a property with the provided {@code key} and {@code value} and store it in the provided {@code node}.
     * <p>
     * This action opens a new transaction to create the property and closes it with a success code once the property
     * has been created.
     *
     * @return the updated {@link Node}
     */
    @Override
    protected Object compute() {
        GraphDatabaseService dbService = this.runtimePlatform.getDbService();
        /*
         * Start a new transaction to create the node.
         */
        Transaction tx = dbService.beginTx();
        node.setProperty(key, value);
        Log.info("{0} set property {0} ({1}) in node {2}", this.getClass().getSimpleName(), key, value, node);
        /*
         * Closes the transaction: each action is executed in an individual thread and cannot reuse other action's
         * transactions.
         */
        tx.success();
        tx.close();
        return node;
    }
}
```

**CreateRelationship.java**

```java
package edu.uoc.som.jarvis.neo4j.platform.action;

import edu.uoc.som.jarvis.core.platform.action.RuntimeAction;
import edu.uoc.som.jarvis.core.session.JarvisSession;
import edu.uoc.som.jarvis.neo4j.platform.Neo4jPlatform;
import fr.inria.atlanmod.commons.log.Log;
import org.neo4j.graphdb.*;

import static fr.inria.atlanmod.commons.Preconditions.checkNotNull;

/**
 * Creates a new relationship between the provided {@code nodes}.
 * <p>
 * This class relies on the {@link Neo4jPlatform}'s {@link org.neo4j.graphdb.GraphDatabaseService} to create and
 * store the relationship in the associated Neo4j database.
 */
public class CreateRelationship extends RuntimeAction<Neo4jPlatform> {

    /**
     * The {@link Node} representing the tail of the relationship to create.
     */
    private Node fromNode;

    /**
     * The {@link Node} representing the head of the relationship to create.
     */
    private Node toNode;

    /**
     * The label of the relationship to create.
     */
    private String relationshipLabel;

    /**
     * Constructs a new {@link CreateRelationship} action with the provided {@code runtimePlatform}, {@code session},
     * {@code fromNode}, {@code toNode}, and {@code relationshipLabel}.
     *
     * @param runtimePlatform   the {@link Neo4jPlatform} containing the database to store the created relationship
     * @param session           the {@link JarvisSession} associated to this action
     * @param fromNode          the {@link Node} representing the tail of the relationship to create
     * @param toNode            the {@link Node} representing the head of the relationship to create
     * @param relationshipLabel the label of the relationship to create
     * @throws NullPointerException if the provided {@code fromNode}, {@code toNode}, or {@code relationshipLabel} is
     *                              {@code null}
     */
    public CreateRelationship(Neo4jPlatform runtimePlatform, JarvisSession session, Node fromNode, Node toNode,
                              String relationshipLabel) {
        super(runtimePlatform, session);
        checkNotNull(fromNode, "Cannot construct a %s action with the provided from node %s",
                this.getClass().getSimpleName(), fromNode);
        checkNotNull(toNode, "Cannot construct a %s action with the provided to node %s",
                this.getClass().getSimpleName(), toNode);
        checkNotNull(relationshipLabel, "Cannot construct a %s action with the provided relationship label %s",
                this.getClass().getSimpleName(), relationshipLabel);
        this.fromNode = fromNode;
        this.toNode = toNode;
        this.relationshipLabel = relationshipLabel;
    }

    /**
     * Creates a relationship between the provided {@code fromNode} and {@code toNode} with the given {@code
     * relationshipLabel}.
     * <p>
     * This action opens a new transaction to create the relationship and closes it with a success code once the
     * relationship has been created.
     *
     * @return the created {@link Relationship}
     */
    @Override
    protected Object compute() {
        GraphDatabaseService dbService = this.runtimePlatform.getDbService();
        /*
         * Start a new transaction to create the relationship.
         */
        Transaction tx = dbService.beginTx();
        Relationship relationship = fromNode.createRelationshipTo(toNode, RelationshipType.withName(relationshipLabel));
        Log.info("{0} created relationship {0}", this.getClass().getSimpleName(), relationship);
        /*
         * Closes the transaction: each action is executed in an individual thread and cannot reuse other action's
         * transactions.
         */
        tx.success();
        tx.close();
        return relationship;
    }
}
```

We have now a complete implementation of the `Neo4jPlatform` and its actions. In order to load it from the Jarvis main component, we need to customize the `pom.xml` file in order to build a self contained `jar` including all the project's dependencies.

Add the following content in the `<build>` part of your `pom.xml` file:

```xml
<build>

    <plugins>

        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-assembly-plugin</artifactId>
            <version>3.1.0</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>single</goal>
                    </goals>
                </execution>
            </executions>

            <configuration>
                <descriptorRefs>
                    <descriptorRef>jar-with-dependencies</descriptorRef>
                </descriptorRefs>
                <finalName>neo4j-platform</finalName>
            </configuration>
        </plugin>

    </plugins>
</build>
```

You can then run the following command to build the `jar` containing your runtime platform:

```bash
cd neo4j-platform/runtime
mvn clean install
```

This will produce the file `neo4j-platform-jar-with-dependencies.jar` file in the `runtime/target/classes` folder, we will reuse this file in the next section to test our bot.

> **Useful Tip** It may takes a few minutes to build the `neo4j-platform-jar-with-dependencies.jar` file: maven needs to extract all the transitive dependencies from the project's `pom.xml` and insert them in the created jar file.

## Testing the Bot

We need to define a configuration file to run the designed bot. Create a new `Neo4jBot.properties` file in the project containing our test execution model and fill it with the following content:

```properties
# Execution model path
jarvis.execution.model = Neo4jBotExecution.xmi

# DialogFlow (see https://github.com/SOM-Research/jarvis/wiki/Deploying-chatbots)
jarvis.dialogflow.projectId = <Your DialogFlow project ID>
jarvis.dialogflow.credentials.path = <Your DialogFlow credential file path>

# Slack (see https://github.com/SOM-Research/jarvis/wiki/Deploying-chatbots)
jarvis.slack.token = <Your Slack app token>

# Clean the agent before each execution (development feature)
jarvis.dialogflow.clean_on_startup = true

# Path of the stored database
jarvis.neo4j.db.path = graph.db
```

Note that you need to provide valid DialogFlow credentials as well as a Slack token, you can check [this part of the tutorial](Deploying-chatbots) to have more details on how to create such credentials.

The `jarvis.neo4j.path` property specifies the path of the graph database used to store the data produced by the bot. Note that the bot will create the folder if it doesn't exist. In our example, this `graph.db` folder will be located at the root of our test project.

We can now run our bot! Since the Neo4jPlatform is not part of Jarvis' core platform, we need to include the built jar in the classpath when starting the application. This can be done by running the following command (windows' syntax):

```bash
cd neo4j-platform
java -cp "jarvis_1.0.1.jar;runtime/target/neo4j-platform-jar-with-dependencies.jar" edu.uoc.som.jarvis.Jarvis examples/neo4j-bot/Neo4jBot.properties
```

The `jarvis_1.0.1.jar` file is the core component that can be downloaded [here](https://github.com/SOM-Research/jarvis/releases/download/v1.0.1/jarvis_1.0.1.jar) (note that the command above assumes that the `jarvis_1.0.1.jar` file is located at the root of the directory, update it if needed to match your jar location).  The `neo4j-platform-jar-with-dependencies.jar` file is the one built from our Neo4j platform. 

The second argument of the command is the fully qualified name of the class to execute, Jarvis provides a single entry point to load and initialize a bot: `edu.uoc.som.jarvis.Jarvis` that is located in the core jar.

Finally, the last argument of the command is the path to the `.properties` file defined above.

If you take a look at the application logs you'll see that the `Neo4jPlatform` is dynamically loaded by the core component:

```bash
[INFO]  17:32:20,337 - Loading RuntimePlatform for Neo4jPlatform
[INFO]  17:32:20,339 - Loading class edu.uoc.som.jarvis.neo4j.platform.Neo4jPlatform
[INFO]  17:32:20,340 - Constructing Neo4jPlatform with parameters (edu.uoc.som.jarvis.core.JarvisCore@78411116,org.apache.commons.configuration2.PropertiesConfiguration@aced190)
[INFO]  17:32:22,290 - Loading class edu.uoc.som.jarvis.neo4j.platform.action.CreateNode
```

You can test you bot in Slack, and check the logs to see the created nodes, properties, and relationships. Alternatively, you can open the created database in the [Neo4j browser](https://neo4j.com/developer/guide-neo4j-browser/) to get a visual representation of the stored data.

## Conclusion

In this tutorial we have seen how to create new platforms for the Jarvis framework. Each platform is defined by:

- A `.platform` file that contains the definition of the platform's actions, and can be imported in *execution* models to create bots. Each action can contain an arbitrary number of argument. The implementation logic of the actions is not defined in the `.platform` file that only provides reusable action signatures for *execution models*.
- A maven project that contains the implementation of the platform and its actions. Platform implementations extend `RuntimePlatform`, and each action is defined in a single class that extends `RuntimeAction`. The actions should be placed in the `platform.action` package in order to be dynamically loaded by the framework.

You can find the complete code used in this tutorial on [Github](https://github.com/jarvis-platform/neo4j-platform).