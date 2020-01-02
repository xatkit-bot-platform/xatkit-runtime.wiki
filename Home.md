**This article is deprecated, and will be moved shortly to the [Xatkit wiki](https://github.com/xatkit-bot-platform/xatkit/wiki)**

Welcome to the Xatkit wiki!

Xatkit is a generic bot platform that embeds a dedicated **chatbot-specific modeling language** to specify user intentions and received events, and bind them to computable actions. The modeled chatbot definition is handled by the **Xatkit Runtime Engine**, which automatically manages its deployment and execution.

Spend more time on your conversation design, and let the framework manage the tedious work of deploying the chatbot application, connecting to the targeted platforms, and extract information from user inputs! 

# Overview

The figure below shows the overview of the Xatkit framework. A chatbot designer specifies the chatbot under construction using the **Xatkit Modeling Language**, that defines three packages:

- **Intent Package** to describe the user intentions using training sentences, contextual information extraction, and matching conditions.
- **Platform Package** to specify the possible actions available in the potential target platforms, including those existing only on specific environments, e.g. posting a message on a Slack channel, opening an issue on Github, etc.
- **Execution Package** to bind user intentions to actions as part of the chatbot behavior definition, e.g. sending a welcome message to the user when he *intents* to initiate the conversation.

![Xatkit Overview](img/xatkit-overview.png)

These models are complemented with a *Deployment Configuration* file, that specifies the *intent recognition provider* platform to use (e.g. [DialogFlow](https://dialogflow.com/), [IBM Watson Assistant](https://www.ibm.com/watson/ai-assistant/), or [Amazon Lex](https://aws.amazon.com/lex/)), platform-specific configuration (e.g. Slack credentials), as well as custom execution properties.

These assets constitute the input of the **Xatkit Runtime** component that starts by deploying the created chatbot. This implies registering the user intents to the selected *intent recognition provider*, connecting to *instant messaging platforms*, and starting the *external services* specified in the execution model. Then, when a user input is received, the runtime forwards it to the *intent recognition provider*, gets back the recognized intent and perform the required actions based on the chatbot execution model.

There are several benefits in using this modular architecture to specify chatbots:

- The **Xatkit Modeling Language**  packages decouple the different dimensions of a chatbot definition, facilitating the reuse of each dimension across several chatbots. As an example, the Slack platform definition (that provides actions to send messages on specific Slack channels) can be reused in all chatbots interacting with Slack.
- Each sub-language is totally independent of the concrete *intent recognition provider*.
- The **Xatkit Runtime** architecture can be easily extended to support new platform connections and computable actions.

# Installing Xatkit

Have a look at the [installation instructions](Installation) to setup the Xatkit modeling environment. 

# Create your first chatbot

You are now ready to start using Xatkit and [create your first chatbot](Getting-Started)! 

# Deploy your first chatbot

Once the chatbot is defined, you can follow with these [deployment instructions](Deploying-chatbots)


