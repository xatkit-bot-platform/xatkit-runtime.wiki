In this tutorial we show how to create a simple chatbot that greets users on the Slack platform. This tutorial requires to have a working Xatkit installation, see [here](Installation) for more details on how to install the different Xatkit components.

*Duration: 15 minutes*

## User Intents

Xatkit uses *user intents* to describe the meaning of an user input. An intent is defined by a *name*, and a set of *training sentences* that are used to initialize the recognition engine and match user inputs. Intents are specified in **.intent** files, that define *Libraries* of related intents, e.g. that belong to the same chatbot definition.

In this tutorial the chatbot will be composed of a single intent **HowAreYou**, that will be matched from received user messages and used to trigger the greeting message.

Create a new project in your Eclipse installation `File > New > Project ...` and select `General > Project`. Fill the next dialog with the name of the project `XatkitTutorial` and click on `Finish`. This will open an empty project in your workspace.

Create a new file `TutorialIntentLibrary.intent` in the `XatkitTutorial` project (`File > New > File`), and confirm in the following pop-up that you want to convert the project into an XText project. Eclipse will then open the *intent* editor we will use to specify our bot's intent. Fill the opened file with the following content:

![Intent Editor](img/xatkit-intent-editor1.png)

This file contains two parts:

- The **Library** name, which is a unique identifier that will be used later to manipulate user intents. Note that it is a good practice to use the same name for the library file and the library definition.
- An named *Intent* definition: **HowAreYou** that contains a set of *inputs*, that corresponds to the intent's training sentences. In this example we defined three alternative training sentences that can be used by the user.

Save the `TutorialLibrary.intent` file. This will generate a new file at the root of the project: `TutorialIntent.xmi`, which contains the compiled version of the library. These compiled file should not be manipulated directly, and are re-generated every time the library is saved.

## Bind Intents to Actions

We now have a new intent library that contains the **HowAreYou** intent that will be matched from user input. The next step is to bind this intent and tell the bot what action should be performed every time this intent is recognized. In this example, to answer the user with a preset greeting message. Such intents-to-actions bindings are specified in a dedicated **.execution** file.

Create a new file `TutorialExecution.execution` in the `XatkitTutorial` project. This will open the *execution editor* we will use to specify the intent's bindings. Eclipse may ask you again to confirm that you want to convert the project to an XText project, click `yes` and proceed. Fill the opened editor with the following content:

![Execution Editor](img/xatkit-execution-editor1.png)

There are several things going on in this execution file:

- The first line imports the Intent library we defined earlier. Xatkit execution editor supports library imports from platform location (e.g. `Project/Library.xmi`), as well as absolute paths (e.g. `/Users/[...]/Library.xmi`).
- The second line import the *Slack* [Platform](), which contains a set of actions that can be invoked to interact with Slack. The *Slack Platform* is a [Xatkit Core Platform]() that can be imported using its name, without specifying its path.
- The third line specifies the **provider** that will be used by the bot to receive user intents. The Slack Platform provides a default *SlackIntentProvider* that listens to public channels and direct messages sent to the bot. Alternative Slack providers can be found in the [Slack Platform page](Slack-Platform).
- The rest of the execution file define an **execution rule**, that binds an imported intent to actions from the imported platforms. Our rule takes as its input the **HowAreYou** intent previously defined, and binds it to the **Slack.Reply** action, that takes a message as its parameter and sends it to the user using the channel he/she used to interact with the bot.

> **Useful Tips** 
> The execution editor provides content assist facilities to select the provider to use, the intent to match, as well as the action to execute. Just hit `ctrl + space` to get a list of available keywords.

Saving the `TutorialExecution.execution` file also creates a compiled `TutorialExecution.xmi` file, that will be used later to deploy the chatbot. Note that an execution file can contain as many execution rules as you want, and an intent can be bound to multiple actions by specifying them on new lines.

We have now designed the intents and execution logic of our chatbot, click [here](Deploying-chatbots) to continue this tutorial and configure the chatbot deployment!