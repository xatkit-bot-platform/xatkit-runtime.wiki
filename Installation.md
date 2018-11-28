Jarvis is composed of two artifacts: a language editor available as a collection of eclipse plugins, and a runtime engine implemented in java. In this tutorial we show how to install these components and check they are correctly configured.

*Duration: 10 minutes*

## Install Jarvis Eclipse plugins

Jarvis Eclipse plugins are developed on top of **Eclipse Modeling Platform 2018-09**, that can be downloaded from the official [Eclipse website](https://www.eclipse.org/downloads/packages/release/2018-09/r/eclipse-modeling-tools). Note that previous version of Eclipse should work, but are not officially supported.

The plugins are bundled in an Eclipse update site. You can paste [this link]() to the `Help > Install New Software >Work with` field.

![Jarvis Plugins Installation](https://github.com/som-research/jarvis.wiki/blob/master/img/eclipse-update.png)

are bundled in an [update site](). You can install it in an existing Eclipse application 

Jarvis latest release can be installed by downloading the `no-dep` jar available here (todo, put the jar online).

    cd jarvis-folder/

You can check that your Jarvis jar is well configured by downlading the sample configuration file from the [tutorial](), and start the bot by uting the sample configuration file path as its argument.

    java -jar jarvis-nodep /path/to/the/tutorial/configuration/file

If the bot started successfully the console should output something like this:
```
[INFO]  14:46:45,173 - Starting DialogFlow Client
[INFO]  14:46:48,553 - Creating JarvisServer
[INFO]  14:46:48,554 - No port to listen to specified, using the default port 5 000
[INFO]  14:46:50,295 - Using default context variable timeout (2s)
[INFO]  14:46:50,296 - Starting JarvisServer
[INFO]  14:46:50,298 - JarvisServer started, listening on 0.0.0.0/0.0.0.0:5 000
[INFO]  14:46:50,298 - Jarvis bot started
```

If an error occurred when starting the bot please have a look at our referenced [Troubleshootings](https://github.com/gdaniel/jarvis/wiki/Troubleshooting) to check if there is a quick fix for it. If you don't find any answer in the wiki do not hesitate to open a [new issue](https://github.com/gdaniel/jarvis/issues) on our tracker.