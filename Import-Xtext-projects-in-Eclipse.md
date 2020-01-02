**This article is deprecated, and will be moved shortly to the [Xatkit wiki](https://github.com/xatkit-bot-platform/xatkit/wiki)**

This page details how to import jarvis' language projects into an existing Eclipse workspace.

# Requirements

* Eclipse Oxygen or newer (1)
* m2e Maven for Eclipse 
* m2e slf4j over logback logging (2)
* m2e connector for build-helper-maven-plugin (2)
* XText SDK
* XTend IDE
* xcore

(1) jarvis' language projects are developed and tested in Eclipse Oxygen and Neon. There is no warranty that the provided solution works for older versions of Eclipse.

(2) m2e will automatically ask for these plugins when importing the projects. However, in some weird cases the plugins are not installed correctly and the m2e extensions need to be manually installed.

# Import language-related projects

Before any Eclipse-related operation, make sure you have built [jarvis core components](https://github.com/gdaniel/jarvis/wiki/Build-jarvis/_edit#build-jarvis-core-components) and [jarvis Eclipse plugins](https://github.com/gdaniel/jarvis/wiki/Build-jarvis#build-jarvis-optional-eclipse-components).

Start a new instance of your Eclipse installation.

Import jarvis *module*, *intent*, and *orchestration* projects using **File->Import->Maven->Existing Maven Projects**

Eclipse will import the maven projects and build their MANIFEST.MF file in each project's **META-INF** directory

Open *module* MANIFEST.MF file. In **General Information->ID** change the default value *module* to **fr.zelus.jarvis.module** (see [related issue](https://github.com/gdaniel/jarvis/issues/13))

Open *intent* MANIFEST.MF file. In **General Information->ID** change the default value *intent* to **fr.zelus.jarvis.intent** (see [related issue](https://github.com/gdaniel/jarvis/issues/13))

Open *orchestration* MANIFEST.MF file. In **General Information->ID** change the default value *orchestration* to **fr.zelus.jarvis.orchestration** (see [related issue](https://github.com/gdaniel/jarvis/issues/13))

Import the language related projects using **File->Import->Maven->Existing Maven Projects**, and select the language-related projects to import in <jarvis>/languages folder.

**Note:** projects are grouped by language in \<jarvis_root\>/languages folder. For example, you can import all the module language related projects by selecting \<jarvis_root\>/languages/module.

# Test plugins

Test plugins (fr.zelus.jarvis.language.*<language_name>*.tests and fr.zelus.jarvis.language.*<language_name>*.ui.tests) contain language related tests that are automatically executed during the maven build. These plugins are not necessary to run the language plugins and use the built-in Eclipse editors.

# Troubleshooting

## Build path errors
Eclipse may report build path errors if the core components (*module* and *intent*) have been imported after the language-related plugins. In that case remove all the language-related plugins from the workspace, rebuild the *module* and *intent* projects and import the language-related plugins once the build is complete