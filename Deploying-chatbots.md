In this tutorial we show how to deploy the [example chatbot](Getting-Started) on Slack, and we will detail how to setup DialogFlow to match user *intents*. This part of the tutorial requires the [Xatkit Runtime Component](), details on how to download and setup this component are provided in the [installation instructions](Installation). 

*Duration: 30 minutes*

## Create a DialogFlow Project

Xatkit requires an *intent recognition provider* to translate user inputs into *intents* that can be used by the runtime component to trigger actions. The current version of the framework provides a full support for Goolge's DialogFlow, an online Natural Language Processing engine that relies on Machine learning to extract *intents* from examples provided as training sentences.

The Xatkit Runtime component automatically translates the previously defined *intent model* into DialogFlow specifications, so no manual coding is required on the DialogFlow side. You simply need to create a new DialogFlow project, and provide its credentials in the Xatkit configuration.

Go to the [DialogFlow](https://dialogflow.com/) website and open the console. If you are new to DialogFlow you will need to create a new account or login with your Google account (DialogFlow may ask for specific permissions during this process).

DialogFlow uses *agents* to define conversation flows associated to a specific application (i.e. the *intents* to match, answer to print, and advanced features available in the DialogFlow [documentation](https://dialogflow.com/docs/agents)). Create a new agent from the DialogFlow console, and name it **Xatkit-Tutorial**. Check that the *default language* is set to **english-en** en click on `Create`.

![Create Agent in DialogFlow](img/dialogflow/create-agent-xatkit.png)

Open the configuration page of your created agent, and note the value of the `Prokect ID` field, we will reuse it later to setup Xatkit.

![Agent Configuration Page](img/dialogflow/agent-configuration-xatkit.png)

Click on the link in the `Service Account`  field, this will open the Google Cloud Platform administration page related to your agent. Navigate on `Service Accounts` in the menu, and click on `Create a Service Account` on top of the page.

![Create Service Account](img/dialogflow/create-service-account-xatkit.png)

Fill the form with the information provided below. This first form specifies general information on the service account to create.  We can simply name it **XatkitTutorial** and provide a simple description of the account.

![Service Account Create Form - Part 1](img/dialogflow/service-account-info1-xatkit.png)

The next step specifies the permissions given to the created account. Xatkit requires DialogFlow administration rights. Select the `DialogFlow Administration` role from the dropdown menu and press `OK`.

![Service Account Create Form - Part 2](img/dialogflow/service-account-info2-xatkit.png)

The last step creates credential keys that will be used by Xatkit to authenticate and access your created DialogFlow agent. Press the `Create a key` button at the bottom of the page, select the `JSON` key type from the right panel, and press `Create`. Save the generated key, we will reuse it later to configure Xatkit.

> Do not share your json key, it provides administrator access to your DialogFlow agent

Your DialogFlow agent is now ready to be used with Xatkit! We are aware that this configuration step can be a bit tedious, so we are working on [automatizing it](https://github.com/xatkit-bot-platform/xatkit/issues/184) as part of Xatkit deployment process.

## Create a Slack App

The created bot needs to interact with Slack to post messages and reply to users. Slack provides a way to do it through [Slack Apps](https://api.slack.com/slack-apps), that can be easily added to Slack workspaces. In this part of the tutorial we will create a new Slack App for our chatbot, and install it in an existing Slack workspace.

Navigate to your [Slack App](https://api.slack.com/apps) dashboard, and press `Create New App`. Slack will ask you the name of your app, and the development workspace you want to use for it. Note that you need to be logged in Slack to create new apps, and be part of at least one workspace.

> **Useful Tips** You need to be administrator of at least one Slack workspace to create and add an app. You can create your own workspace to complete this tutorial [here](https://slack.com/create)

![Create Slack App Form](img/slack/create-app-xatkit.png)

Navigate to the `Bot Users` tab, and press `Add a Bot User`. Bots are special users in Slack, that have a dedicated set of permissions and scopes (learn more about bot users in the [Slack documentation](https://api.slack.com/bot-users)). 

Edit the *display name* of your application (i.e. the name shown to the users of the workspace it is installed in) and its *default name*. You can also specify if the bot should be always shown as online, or if its status is automatically updated based on its usage of the Slack API. Press `Add Bot User` to register the application as a Slack bot.

![Bot User Information Form](img/slack/bot-info-xatkit.png)

We now need to setup the permissions of our app, to do so navigate to the `OAuth & Permission` tab, and select `Send messages as XatkitTutorial` in the `Select Permission Scopes` dropdown menu, then press `Save Changes`. This allows the created bot to post messages in Slack's channels, note that advanced bots may require additional permissions to perform advanced Slack actions such as creating a channel, or reading messages in private channels.

![Slack App Scope Permissions](img/slack/app-scopes-xatkit.png)

Finally, press `Install App to Workspace` at the top of the page, and select the workspace where you want to install your app. Note that you need to have the permission to install new apps in this workspace.

![Install Slack App Form](img/slack/install-app-xatkit.png)

Your app is now installed in your workspace! Copy the content of the `Bot User OAuth Access Token` in the `OAuth & Persmissions` tab, we will use it in the next step to configure Xatkit.

![User Bot OAuth Token Form](img/slack/oauth-token-xatkit.png)

## Xatkit Configuration

We now have configured all the platforms that are required to deploy our bot. In this final step we will specify the credentials of the different services in the Xatkit **Configuration**, that will be used to setup the runtime engine and run the bot.

Create a new *properties* file and fill it with the following content:

```bash
$ touch xatkit-tutorial.properties
```

```properties
# Execution file describing the bot's logic
xatkit.execution.model 			= <Path to the TutorialExecution.xmi file>
# DialogFlow configuration
jarvis.dialogflow.projectId 		= <Your DialogFlow Project ID>
jarvis.dialogflow.credentials.path 	= <Path to your Service Account JSON key>
# Slack configuration
jarvis.slack.token 			= <Slack Bot User OAuth token>
# Clean the agent before each execution (development feature)
jarvis.dialogflow.clean_on_startup = true
```

The configuration file contains several information:

- The **path** to the execution model defined in the [previous part of the tutorial](Getting-Started): this property tells the framework where to load the model that contains the bot's execution logic. Note that you need to provide the **.xmi** file that has been compiled from your *.execution* file.
- The DialogFlow configuration properties specify the **Project ID** of the agent to use to match user intents, and the **path** to the JSON file generated for the created service account. These information can be retrieved from your Agent configuration page.
- The Slack configuration property specifies the **User Bot OAuth token** that has been generated after installing your Slack app, and allows the framework to interact with Slack on behalf of the created app.
- The `clean_on_startup` property allows Xatkit to clean the DialogFlow agent before starting. This feature is useful when developing a bot, and allows to easily re-deploy it. Note that this property should be set to `false` (its default value) when starting production bots that do not need to register their intents.

> **Useful Tips**
> The paths used in the configuration file can be either absolute or relative. Note that relative paths are resolved based on the `properties file folder` location. However, some issues have been reported about relative paths resolution in `properties` files (see [here](https://github.com/SOM-Research/jarvis/issues/202)).

Everything is now ready to deploy and run your bot! Navigate to the folder containing the `jarvis.jar` file, and run the following command:

```bash
$ java -jar jarvis.jar <path to your configuration>
```

**Note**: the framework supports relative paths to specify the configuration to load as well as the location of the files in the configuration's properties. However, if you encounter an issue when initializing the runtime engine we recommend to switch to absolute paths.

Xatkit will read the configuration file and initialize its runtime engine with the provided execution file. The setup terminates by training the DialogFlow machine learning engine, and starting the internal server.

```
[INFO]  16:05:56,648 - Starting ML Engine Training (this may take a few minutes)
[INFO]  16:06:04,057 - ML Engine Training completed
[INFO]  16:06:04,058 - Starting JarvisServer
[INFO]  16:06:04,060 - JarvisServer started, listening on 0.0.0.0/0.0.0.0:5000
[INFO]  16:06:04,061 - Jarvis bot started
```

You can test your created bot by opening your Slack workspace, and send a direct message to the `Xatkittutorial` user.

![Slack Bot Conversation](img/tutorial-conversation-xatkit.png)

Note that the bot can recognize variations of the specified *training sentences* thanks to the training of the DialogFlow agent. You can provide additional training sentences in the `.intent` file if you want to specify additional alternatives.

## Conclusion

In this tutorial we have shown how to use the Xatkit framework to define a simple chatbot that greets users on Slack. We have presented the configuration steps required to deploy the chatbot over DialogFlow and Slack, and shown how to configure the Xatkit runtime engine to setup and run the defined chatbot.

You can continue reading [here](Managing-Contexts) to get more details on advanced intent definition, and learn how to define contextual information and fallback messages. You can also have a look on the [available platforms]() and start using additional actions in your chatbot. If you are interested in developing your own platform implementation for Xatkit check our [developer resources]().

If you encounter any issue running this tutorial or using the framework do not hesitate to [open an issue](https://github.com/xatkit-bot-platform/xatkit/issues), you will get an answer from the team in [less than 72 hours]() :)