The **Discord Platform** provides actions to send messages and files in a Discord channel, and receive intents from Discord channels.

## Providers

| Provider              | Type   | Context Parameters                                           | Description                                                  |
| --------------------- | ------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| DiscordIntentProvider | Intent | - `discord.channel`: the unique identifier of the Discord channel that received the user input<br />- `discord.username`: the name of the user who sent the received input | The standard Discord provider that receives user inputs from Discord channels that have installed the bot. |

## Actions

| Action      | Parameters                                                   | Return | Return Type | Description                                                  |
| ----------- | ------------------------------------------------------------ | ------ | ----------- | ------------------------------------------------------------ |
| PostMessage | - `message` (**String**): the message to post<br />- `channel` (**String**): the unique identifier of the channel to post the message to. This value is the same as the `discord.channel` one set by the *DiscordIntentProvider*. | -      | -           | Posts the given `message` to the specified `channel`. **Note**: the Jarvis configuration must contain Discord credentials which allow to post a message on the specified channel. |
| Reply       | - `message` (**String**): the message to post as a reply     | -      | -           | Replies to an user input with the given `message`. This action reuses the `discord.channel` context parameter to find the channel to post the reply. **Note**: the Jarvis configuration must contain Discord credentials which allow to post a message on the `discord.channel` channel. |

