This tutorial shows how to create a new DialogFlow Agent and use it in to match intents from Jarvis.

*Duration: 10 minutes*

Prerequisites
- A valid DialogFlow account (can be created [here](https://console.dialogflow.com/api-client/#/login)
- A built version of Jarvis (see [this page](https://github.com/gdaniel/jarvis/wiki/Build-jarvis) for building Jarvis from sources)

Create a new Agent from the DialogFlow console, choose a name for it, and click on "Create".

![Create Agent DialogFlow Page](https://gdaniel.github.io/resources/jarvis/img/create_agent1.png)

Go to your Agent *configuration* page, and note the value of the `Project ID` field, we will use it later to configure your Jarvis instance.

![DialogFlow Agent Configuration Page](https://gdaniel.github.io/resources/jarvis/img/create_agent2.png)

Click on your `Service Account` identifier, this will open the Google Cloud Platform administration page related to your agent. Click on *Create a Service Account*, fill the account name and choose the *DialogFlow API Administrator* role. Finally, tick the *private key* checkbox and choose `JSON` type.

![Google Cloud Platform Service Account](https://gdaniel.github.io/resources/jarvis/img/service_account1.png)

Download and store the JSON file containing the private API key, and set the `GOOGLE_APPLICATION_CREDENTIALS` environment variable with the path of the file containing the key. **Note: do not share your key file, it provides administrator access to your DialogFlow agent**.

Set the `jarvis.dialogflow.projectId` key in your Jarvis configuration file with the DialogFlow `Project ID` noted earlier. Use the configuration file to start the Jarvis framework.

If everything is well configured, the console should output something like this.

```
[INFO]  14:46:45,173 - Starting DialogFlow Client
[INFO]  14:46:48,553 - Creating JarvisServer
[INFO]  14:46:48,554 - No port to listen to specified, using the default port 5 000
[INFO]  14:46:50,295 - Using default context variable timeout (2s)
[INFO]  14:46:50,296 - Starting JarvisServer
[INFO]  14:46:50,298 - JarvisServer started, listening on 0.0.0.0/0.0.0.0:5 000
[INFO]  14:46:50,298 - Jarvis bot started
```