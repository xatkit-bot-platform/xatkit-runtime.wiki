**This article is deprecated, and will be moved shortly to the [Xatkit wiki](https://github.com/xatkit-bot-platform/xatkit/wiki)**

In this tutorial we show how to create a multi-platform bot and how to deploy it. You can download the complete example from the [github repository](https://github.com/SOM-Research/jarvis/tree/master/examples/tutorial/multi-platform/MultiPlatform).

*Duration: 30 minutes*

## Specification

Our chatbot will help people to open issues on github repositories. It will ask a sequence of questions to collect issue-related information such as the repository, the title of the issue, and the content. If the user wants to open a pull request instead of an issue the chatbot will send him a default reply to notify him that this operation is not supported for now.

## Intent Library

In the `IssueLibrary.intent` we define a set of intents that can be matched by the *IntentRecognitionProvider* and represent the different information that can be provided by the user. These intents rely on [contextual information](managing-contexts) to store issue-related values such as the title or the content of the issue. These information are extracted using the `any` entity, that matches any user input.

Note that our intents also use the `follows` keyword, that allows to define intent precedence. As an example, the intent `SpecifyRepository` can only be matched if the intent `OpenIssue` has been previously matched.



```
Library TutorialIntent

intent Hello {
	inputs {
		"Hi"
		"Hello"
		"Salut!"
	}
	
}

intent OpenIssue {
	inputs {
		"I want to open an issue"
		"I have an issue"
		"Open issue"
	}
}

intent OpenPullRequest {
	inputs {
		"I want to open a pull request"
		"Pull request"
	}
}

intent SpecifyRepository follows OpenIssue {
	inputs {
		"Repository MyRepo"
		"(Repository:repoName=@any)"
	}
	creates context Repository {
		sets parameter repoName from fragment "MyRepo" (entity any)
	}
}

intent SpecifyOwner follows SpecifyRepository {
	inputs {
		"(Repository:repoOwner=@any)"
	}
}

intent SpecifyClass follows SpecifyOwner {
	inputs {
		"Class MyClass"
		"(Class:className=@any)"
	}
	creates context Class {
		sets parameter className from fragment "MyClass" (entity any)
	}
}

intent Title follows SpecifyClass {
	inputs {
		"(Issue:title=@any)"
	}
}

intent IssueContent follows Title {
	inputs {
		"(Issue:content=@any)"
	}
}

```

## Execution File

Our `IssueExecution.execution` file contains the conversation logic of our chatbot. The intents defined in the `IssueLibrary` are matched and associated to `Reply` actions that contain the follow-up questions. Retrieved information are accessed using the `context` keyword (see [here](managing-context) for more information).

Note that our `IssueContent` intent is associated to two actions that target multiple platforms: a `Reply` action that summarizes the issue content to the user, as well as a `GithubPlatform.OpenIssue` action that opens an issue on the specified Github repository.

```
import library "MultiPlatform/IssueLibrary.xmi"
import platform "SlackPlatform"
import library "CoreLibrary"
import platform "GithubPlatform"

use provider SlackPlatform.ChatProvider

on intent Hello do
	action SlackPlatform.Reply(message : "Hi " + context(slack).get("username")
		+ "! I am the Github issue bot! How can I help you?")

on intent OpenIssue do
	action SlackPlatform.Reply(message : "Sure! Let's do it together, what is" +
		" the name of the repository you want to report an issue for?"
	)
	
on intent OpenPullRequest do
	action  SlackPlatform.Reply(message : "Sorry, I can't help you with pull requests for now :(")
	
on intent SpecifyRepository do
	action  SlackPlatform.Reply(message : "Alright, can you give me the name of the owner of the repository?")

on intent SpecifyOwner do
	action SlackPlatform.Reply(message : "Ok, so you want to report an issue for " +
		context(Repository).get("repoOwner") + "/" + context(Repository).get("repoName"))
	action SlackPlatform.Reply(message : "What is the class impacted by the issue?")

on intent SpecifyClass do
	action SlackPlatform.Reply(message : "Noted! Please give me a title for you issue (be concise, you'll be able to explain it more later :) )")
	
on intent Title do
	action SlackPlatform.Reply(message : "Now final step: could you describe me your issue?")

on intent IssueContent do
	action SlackPlatform.Reply(message : "Thanks for reporting your issue! You can check it online at "
		+ "https://github.com/" + context(Repository).get("repoOwner") +
		"/" + context(Repository).get("repoName") + "/issues")
	
	action GithubPlatform.OpenIssue(user : context(Repository).get("repoOwner"),
		repository : context(Repository).get("repoName"), 
		issueTitle : context(Issue).get("title"), 
		issueContent : "User " + context(slack).get("username") + 
			" reported an issue for class " + context(Class).get("className") + 
			"\n" +
			context(Issue).get("content"))
			
on intent Default_Fallback_Intent do
	action SlackPlatform.Reply(message : "Sorry I didn't get it :(")
```

## Deployment

The `jarvis-tutorial.properties` contains the deployment information of our chatbot. In addition to the properties already defined in the [previous parts of the tutorial](Deploying-chatbots), we define the `jarvis.github.oauth.token` property, that contains the your Github personnal access token (see [here](https://help.github.com/en/articles/creating-a-personal-access-token-for-the-command-line) to create such token).

## Execution

You can run the modeled chatbot by executing the following command:

``` bash
java -jar jarvis.jar jarvis-tutorial.properties
```

> **Useful Tips:** The created bot can open issues in any repository, to avoid any trouble on existing repositories you can use our test repo: gdaniel/jarvis-tutorial-issue (repository name: jarvis-tutorial-issue, username: gdaniel).