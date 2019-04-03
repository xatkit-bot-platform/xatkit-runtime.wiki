Jarvis is composed of two artifacts: a language editor available as a collection of eclipse plugins, and a runtime engine implemented in java. In this tutorial we show how to install these components and check they are correctly configured.

*Duration: 10 minutes*

## Install Jarvis Eclipse plugins

Jarvis Eclipse plugins are developed on top of the **Eclipse Modeling Platform 2018-09**, that can be downloaded from the official [Eclipse website](https://www.eclipse.org/downloads/packages/release/2018-09/r/eclipse-modeling-tools). Note that previous versions of Eclipse should work, but are not officially supported.

The plugins are bundled in an Eclipse update site. You can paste [this link](https://som-research.github.io/jarvis-docs/releases/v1.0.1/update/) to the `Help > Install New Software >Work with` field. This will display the *Jarvis category*, that contains a single feature *Jarvis DSLs*. Select the feature and click `Next`.

> You can alternatively download the zipped version of the update site [here](https://github.com/SOM-Research/jarvis/releases/download/v1.0.1/jarvis-update-site_1.0.1.zip)

![Jarvis Plugins Installation](img/eclipse-update.png)

Eclipse will compute the dependencies and present a summary of the installation (since the feature is self-contained this summary should only contain the one selected before), click on `Next`,  accept the terms of the license, and click on `finish`.

**Note:** Jarvis Eclipse plugins are released under the [EPL v2 license](https://www.eclipse.org/legal/epl-2.0/).

During the installation a warning pop-up will appear, asking if you are sure you want to install unsigned content, click on `Install Anyway`.

Once done, restart your Eclipse. You can check that the Jarvis DSLs have been installed correctly by navigating to `Help > About Eclipse IDE > Installation Details > Installed Software`, and check that there is an entry named `Jarvis DSLs`.

![Installed Jarvis DSLs](img/installed-jarvis-dsls.png)



## Download Jarvis Execution Engine

Jarvis execution engine is packaged as a standalone `jar` application that can be downloaded [here](https://github.com/SOM-Research/jarvis/releases/download/v1.0.1/jarvis_1.0.1.jar). You can check that the framework's requirements are fulfilled by running 

```bash
$ java -jar jarvis.jar
```

This should output the following error, because Jarvis requires a configuration file to deploy the chatbot. This will be the topic of the [next part of the tutorial](Getting-Started).

```bash
Exception in thread "main" java.lang.IllegalArgumentException: Cannot start Jarvis, please provide a single parameter containing the path of the Jarvis configuration file
        at fr.inria.atlanmod.commons.Preconditions.checkArgument(Preconditions.java:67)
        at edu.uoc.som.jarvis.Jarvis.main(Jarvis.java:43)
```

**Note:** Jarvis requires Java 8, you can download it from the [Oracle website](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). Support for Java 9 and 10 is planed for a future release (see [this issue](https://github.com/SOM-Research/jarvis/issues/107) for more information).

Click [here](Getting-Started) to continue this tutorial and create your first bot with Jarvis!