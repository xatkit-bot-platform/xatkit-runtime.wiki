**This article is deprecated, and will be moved shortly to the [Xatkit wiki](https://github.com/xatkit-bot-platform/xatkit/wiki)**

Jarvis allows to finely define the conversation logic of your chatbot with *context information*, which is  extracted from *user intents* or automatically set by the *IntentProvider* while receiving new inputs.

In this tutorial we will extend our [example chatbot](Getting-Started) with context information definitions and accesses, and show how it could be used to create rich conversations adapted to the user.

*Duration: 30 minutes*

## IntentProvider Contexts

*IntentProvider*s generate *intents* that can be matched in Execution models.  They constitute the interface between the input (messaging) platform and the execution language. In addition to building *intents* to match during the execution, *IntentProviders* also define a set of contexts and values that can be used to tune the conversation. Below is an example of the Slack Platform definition, that defines a single provider **SlackIntentProvider**. This provider creates a **context** `slack` with two parameters: `channel` and `username`. These parameters represent extracted information at the platform level. 

> **Useful Tips** You can find the `.platform` files describing the platforms supports by the core framework [here](https://github.com/SOM-Research/jarvis/tree/master/core_resources/src/main/resources/platforms)

![SlackPlatform](img/slack-platform.png)

We can update our previous execution file to integrate these parameters in order to improve the bot:

![Access Contexts and Parameters](img/context-access.png)



Available contexts are accessed using the `context(context_name)` function, that takes the name of an available context in the scope of the execution rule (i.e. the contexts set by the *provider* as well as the one extracted from the matched *intent*). *Context parameters* are accessed using their name using the `get(parameter_name)` operation on the retrieved context.

Redeploy the bot by stopping all the running Jarvis instances, and start a new instance using 

```bash
$ java -jar jarvis.jar <path to your configuration>


```

The deployed chatbot should now reply to your question with a friendly and personalized sentence including your name!

![Example Slack Bot Accessing Context Information](img/provider-context-output.png)



## Intent Contexts

Intents can also define context, that are used to store information extracted from user inputs. To create such intent, we start by extending our `TutorialExecution.execution` file with a new question asked by the bot to know where the user lives.

![Where Do You Live Question](img/where-do-you-live-question.png)



> Now we need to create a new intent to match what the user may reply to this question. 



![New intent matching user inputs about their living city](img/live-in-intent.png)

As for the intent developed in the previous parts of this tutorial, our `LiveIn` intent contains a set of training sentences expressing the different ways a user can specify the city where he/she lives.

Then we define a new `city` **context** created when the intent is matched. This context defines a single `name` **parameter** that is filled from the text fragment "Barcelona", and parsed as a city.  When deployed on the *IntentRecognitionProvider*, this intent will be generalized into an intent that can match any city name in place of the "Barcelona" example set in the training sentences. You can find a list of DialogFlow supported entities [online], or hit `ctrl+space` after the `entity` keyword in your execution model to get all the available entities in Jarvis.

We can now match the newly created intent in our `TutorialExecution.execution` file, and access its context value using the `context(context_name)` function.

![Live in execution rule](img/live-in-execution-rule.png)



In the [next step of this tutorial](Multi-Platform-Example) we'll see how to create a multi-platform chatbot and deploy it.