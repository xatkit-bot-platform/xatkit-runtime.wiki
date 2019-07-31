Xatkit supports several options that can be set through its *configuration file*. This article describes the available options and their possible values.


## Core Options

These options affect Jarvis behavior independently of the selected *intent recognition provider* and *platforms*. 

| Key                      | Values | Description                                                  | Constraint    |
| ------------------------ | ------ | ------------------------------------------------------------ | ------------- |
| `xatkit.execution.model` | String | The path of the execution model to run. This path can be relative or absolute. | **Mandatory** |
|`xatkit.recognition.enable_monitoring` | Boolean | Allows to enable/disable intent recognition monitoring | Optional (default `true`) |
|`xatkit.data.directory` | String | The path of the directory used to store execution data | Optional (default `./data`) |
|`xatkit.server.port` | Integer | The port used by the Xatkit server to receive events and expose services | Optional (default 5000) |
|`xatkit.server.public_url` | String | The public URL of the deployed Xatkit server. This value is used to deploy the admin test bot and connect it to the running Xatkit instance. | Optional (the bot will be accessible at  `http://localhost:5000` if not specified) |
| `xatkit.platforms.custom.XXX` | String | `XXX` must be the name of a platform **alias** used in the execution model, and the property value is the path of the platform's `.xmi` file. This option allows to decouple the execution model from custom platform location, easing their deployment in production environments (where paths are typically different). Note that custom platforms imported using absolute paths do not need to specify this property. | Mandatory if the execution model contains platform aliases |
| `xatkit.libraries.custom.XXX` | String | `XXX` must be the name of an intent library **alias** used in the execution model, and the property value is the path of the library's `.xmi` file. This option allows to decouple the execution model from custom libraries location, easing their deployment in production environments (where paths are typically different). Note that custom libraries imported using absolute paths do not need to specify this property. | Mandatory if the execution model contains library aliases |
| `xatkit.platforms.abstract.XXX` | String | `XXX` must be an **abstract** platform name, and the property value the *path* attribute of the concrete platform to use. For example, the property `xatkit.platforms.abstract.ChatPlatform = com.xatkit.plugins.slack.platform.SlackPlatform` will start a bot using the implementing the chat platform actions with Slack. | Mandatory if the execution model uses actions from abstract platforms |
| `xatkit.event.matcher.print_builder` | Boolean | Debug option that can be enabled to log the content of the `EventInstanceBuilder` before building the matched `EventInstance`. This method allows to check the received JSON payload representing the event. | Optional (default `false`) |


## DialogFlow Options

These options allow to customize the underlying DialogFlow *intent recognition provider*. Note that *mandatory* options only concern bots using a DialogFlow *intent recognition provider*.

| Key                                  | Values                                                       | Description                                                  | Constraint                 |
| ------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------- |
| `xatkit.dialogflow.projectId`        | String                                                       | The *project ID* of the DialogFlow agent used by the bot (see [here](https://github.com/SOM-Research/jarvis/wiki/Deploying-chatbots) for more information) | **Mandatory**              |
| `xatkit.dialogflow.credentials.path` | String                                                       | The path of the DialogFlow's credential file that grants access to the agent (see [here](https://github.com/SOM-Research/jarvis/wiki/Deploying-chatbots) for more information) | **Mandatory**              |
| `xatkit.dialogflow.language`         | String ([DialogFlow language code](https://cloud.google.com/dialogflow-enterprise/docs/reference/language)) | The language used by the DialogFlow agent                    | Optional (default `en-US`) |
| `xatkit.dialogflow.clean_on_startup` | Boolean                                                      | Deletes all the registered intents and entities when starting the bot. This option allows to easily (re)-deploy bots under development, but also triggers a full re-training of the underlying agent each time the bot is started. | Optional (default `false`) |
| `xatkit.dialogflow.intent.loading`   | Boolean                                                      | Allows to disable intent loading from the DialogFlow agent. This option is used to reduce the number of queries sent to the DialogFlow API when running Jarvis tests. <br/>**Warning**: disabling intent loading can create consistency issues between the DialogFlow agent and the Jarvis runtime and should not be used in production.<br/>**Note**: this option is automatically set to `false` if `jarvis.dialogflow.clean_on_startup` is `true`. | Optional (default `true`)  |
| `xatkit.dialogflow.entity.loading`   | Boolean                                                      | Allows to disable entity loading from the DialogFlow agent. This option is used to reduce the number of queries sent to the DialogFlow API when running Jarvis tests.<br/>**Warning**: disabling entity loading can create consistency issues between the DialogFlow agent and the Jarvis runtime and should be not used in production. <br/>**Note**: this option is automatically set to `false` if `jarvis.dialogflow.clean_on_startup` is `true`. | Optional (default `true`)  |
| `xatkit.dialogflow.context.merge`    | Boolean                                                      | Allows to specify whether to merge Jarvis runtime's contexts into the DialogFlow agent. This option is enabled by default to ensure consistency between the local context and the DialogFlow one. However, bots not using local context and/or Jarvis events can disable this option to improve performances and reduce the number of calls on the DialogFlow API. | Optional (default `true`)  |
| `xatkit.dialogflow.followup.lifespan` | Integer | Allows to change the default lifespan used for followup intent's out contexts | Optional (default `2`) |

## Slack Options

These options allow to customize the underlying Slack platform. Note that *mandatory* options only concern bots using a Slack paltform.

| Key                                  | Values                                                       | Description                                                  | Constraint                 |
| ------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------- |
| `xatkit.slack.token` | String | The Slack API token to use to receive and send messages. | Mandatory |
| `xatkit.slack.ignore_fallback_on_group_channels` | Boolean | Allows to disable actions related to fallback intents in group channels. | Optional (Default `false`) |

## Github Options

These options allow to customize the underlying Github platform. Note that *mandatory* options only concern bots using a Github paltform.

| Key                                  | Values                                                       | Description                                                  | Constraint                 |
| ------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------- |
| `xatkit.github.username` | String | The account name used by the bot to connect to the Github API | Optional if `xatkit.github.oauth.token` is specified |
| `xatkit.github.password` | String | The account password used by the bot to connect to the Github API | Optional if `xatkit.github.oauth.token` is specified |
| `xatkit.github.oauth.token` | String | The oauth token used by the bot to connect to the Github API | Optional if `xatkit.github.username` and `xatkit.github.password` are provided |

## Giphy Options

These options allow to customize the underlying Giphy platform. Note that *mandatory* options only concern bots using a Giphy paltform.

| Key                                  | Values                                                       | Description                                                  | Constraint                 |
| ------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------- |
| `xatkit.giphy.token` | String | The API token used by the bot to query Giphy's endpoints | Mandatory |

## Discord Options

These options allow to customize the underlying Discord platform. Note that *mandatory* options only concern bots using a Discord paltform.

| Key                                  | Values                                                       | Description                                                  | Constraint                 |
| ------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------- |
| `xatkit.discord.token` | String | The API token used by the bot to receive and post messages on Discord | Mandatory |
