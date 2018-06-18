Jarvis contains two components that can be built with maven.

# Build jarvis core components
Jarvis core components provide generic support for modules and orchestration models, as well as the jarvis execution engine. You can build it and install it in your local *.m2* repository by running the following command:

    cd <jarvis_root>
    mvn clean install

# Build jarvis optional Eclipse components
Jarvis optional Eclipse components provide advanced support (built-in editor, live checks, content-assist) to create modules and orchestration models. You can build it and install it in your local *.m2* repository by running the following command:

    cd <jarvis_root>/languages/<language_name>
    mvn clean install

If you want to import the Eclipse plugins in your workspace follow the [Import Xtext projects in Eclipse steps](https://github.com/gdaniel/jarvis/wiki/Import-Xtext-projects-in-Eclipse)
