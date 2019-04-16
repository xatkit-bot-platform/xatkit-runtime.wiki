The **Github Platform** receives webhook events from Github and provides a set of actions to interact with the Github API.

## Providers

| Provider                   | Type  | Context Parameters | Description                                                  |
| -------------------------- | ----- | ------------------ | ------------------------------------------------------------ |
| GithubWebhookEventProvider | Event | -                  | The Github event provider that receives webhook events from the Github API and translate them into Jarvis-compatible events. |

### GithubWebhookEventProvider Events

| Event                               | Context                | Parameters | Description                                                  |
| ----------------------------------- | ---------------------- | ---------- | ------------------------------------------------------------ |
| Issue_Opened                        | `issue`                | TODO       | Event sent when a new issue is opened in the repository.     |
| Issue_Edited                        | `issue`                | TODO       | Event sent when an issue is edited.                          |
| Issue_Closed                        | `issue`                | TODO       | Event sent when an issue is closed.                          |
| Issue_Reopened                      | `issue`                | TODO       | Event sent when an issue is reopened.                        |
| Issue_Assigned                      | `issue`                | TODO       | Event sent when an issue is assigned.                        |
| Issue_Unassigned                    | `issue`                | TODO       | Event sent when an issue is unassigned.                      |
| Issue_Labeled                       | `issue`                | TODO       | Event sent when an issue is labeled. **Note**: issues that are labeled with multiple labels produce multiple *Issue_Labeled* events. |
| Issue_Unlabeled                     | `issue`                | TODO       | Event sent when an issue is unlabeled. **Note**: issues that are unlabeled from multiple labels produce multiple *Issue_Unlabeled* events. |
| Issue_Milestoned                    | `issue`                | TODO       | Event sent when an issue is added to a milestone.            |
| Issue_Demilestoned                  | `issue`                | TODO       | Event sent when an issue is removed from a milestone.        |
| Issue_Comment_Created               | `issue_comment`        | TODO       | Event sent when a new comment is created on an issue.        |
| Issue_Comment_Edited                | `issue_comment`        | TODO       | Event sent when a comment on an issue is edited.             |
| Issue_Comment_Deleted               | `issue_comment`        | TODO       | Event sent when a comment on an issue is deleted.            |
| Pull_Request_Comment_Created        | `pull_request_comment` | TODO       | Event sent when a new comment is created on a pull request.  |
| Pull_Request_Comment_Edited         | `pull_request_comment` | TODO       | Event sent when a comment on a pull request is edited.       |
| Pull_Request_Comment_Deleted        | `pull_request_comment` | TODO       | Event sent when a comment on a pull request is deleted.      |
| Wiki_Page_Created                   | `wiki`                 | TODO       | Event sent when a new page is created in the repository's wiki. |
| Wiki_Page_Edited                    | `wiki`                 | TODO       | Event sent when a page from the repository's wiki is updated. |
| Pull_Request_Opened                 | `pull_request`         | TODO       | Event sent when a new pull request is opened in the repository. |
| Pull_Request_Closed                 | `pull_request`         | TODO       | Event sent when a pull request is closed.                    |
| Pull_Request_Edited                 | `pull_request`         | TODO       | Event sent when a pull request is edited.                    |
| Pull_Request_Reopened               | `pull_request`         | TODO       | Event sent when a pull request is reopened.                  |
| Pull_Request_Assigned               | `pull_request`         | TODO       | Event sent when a pull request is assigned to a contributor. |
| Pull_Request_Unassigned             | `pull_request`         | TODO       | Event sent when a pull request is unassigned from a contributor. |
| Pull_Request_Review_Requested       | `pull_request`         | TODO       | Event sent when a review request is requested on a pull request. |
| Pull_Request_Review_Request_Removed | `pull_request`         | TODO       | Event sent when a review request on a pull request is removed. |
| Pull_Request_Labeled                | `pull_request`         | TODO       | Event sent when a pull request is labeled. **Note**: pull requests that are labeled with multiple labels produce multiple *Pull_Request_Labeled* events. |
| Pull_Request_Unlabeled              | `pull_request`         | TODO       | Event sent when a pull request is unlabeled. **Note**: pull requests that are unlabeled from multiple labels produce multiple *Pull_Request_Unlabeled* events. |
| Label_Created                       | `label`                | TODO       | Event sent when a new label is created in the repository.    |
| Label_Edited                        | `label`                | TODO       | Event sent when a label is edited.                           |
| Label_Deleted                       | `label`                | TODO       | Event sent when a label is deleted from the repository.      |
| Push                                | `push`                 | TODO       | Event sent when a contributor pushes to the repository. **Note**: push containing multiple commits produce a single *Push* event that contains all the commits' information. |

## Actions

| Action       | Return              | Parameters                                                   | Return Type                                                  | Description                                                  |
| ------------ | ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| OpenIssue    | The opened issue.   | - `user` (**String**): the identifier of the user owning the repository to open an issue in<br />- `repository` (**String**): the name of the repository to open an issue in<br />- `issueTitle` (**String**): the title of the issue to open<br />- `issueContent` (**String**): the content of the issue description | The raw API [Issue](http://static.javadoc.io/com.jcabi/jcabi-github/1.0/com/jcabi/github/Issue.html). | Opens an issue in the given `user/repository` repository, with the provided `issueTitle` and `issueContent`. **Note**: the Jarvis configuration must contain Github credentials which allow to open a new issue on the specified repository. |
| GetIssue     | The retrieved issue | - user (**String**): the identifier of the user owning the repository to retrieve the issue from <br/>- repository (**String**): the name of the repository to retrieve the issue from<br/>- issueNumber (**String**): the number of the issue to retrieve the issue from (must be a String, see [this issue](https://github.com/SOM-Research/jarvis/issues/216)) | The raw API [Issue](http://static.javadoc.io/com.jcabi/jcabi-github/1.0/com/jcabi/github/Issue.html) | Retrieves the issue in the given `user/repository` repository, with the provided `issueNumber` |
| CommentIssue |                     | - issue ([**Issue**](http://static.javadoc.io/com.jcabi/jcabi-github/1.0/com/jcabi/github/Issue.html)): the issue to comment (can be retrieved with *OpenIssue* or *GetIssue* actions)<br/>- comment (**String**): the content of the comment to post on the issue | The raw API [Comment](https://static.javadoc.io/com.jcabi/jcabi-github/1.0/com/jcabi/github/Comment.html) | Posts the provided  comment on the given `issue`             |

