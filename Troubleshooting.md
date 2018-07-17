## My bot sends \<Task took too long to complete\> messages

This placeholder is used to replace context variable values that take too long to compute (e.g. fetching a down API). The default waiting time before sending the placeholder is 2 seconds, this will be configurable in the future (see [#93](https://github.com/gdaniel/jarvis/issues/93)).

## My bot sends \<Task has been cancelled\> messages

This placeholder is used when the computation of a context variable has been cancelled, and the result is not known.