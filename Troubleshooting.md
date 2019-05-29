## My bot sends \<Task took too long to complete\> messages

This placeholder is used to replace context variable values that take too long to compute (e.g. fetching a down API). The default waiting time before sending the placeholder is 2 seconds, this will be configurable in the future (see [#93](https://github.com/gdaniel/jarvis/issues/93)).

## My bot sends \<Task has been canceled \> messages

This placeholder is used when the computation of a context variable has been canceled, and the result is not known.

## I get an "illegal reflective access operation has occurred" warning when I build Xatkit

This warning is sent when compiling Xatkit with JDK9 and JDK10 (see [#107](https://github.com/xatkit-bot-platform/xatkit/issues/107)). The error is thrown by the xcore and Xtext libraries we are relying on, and we cannot do anything about it for now. Once a new version of these libraries will be available we'll integrate them in Jarvis to solve this issue.

## I get an "ambiguous class name: Module" when compiling Jarvis

The current version of Xatkit cannot be built with JDK9 and JDK10 (see [#107](https://github.com/xatkit-bot-platform/xatkit/issues/107). These new versions of the JDK introduce Java `Modules`, that are conflicting with the `Module` class defined in the `fr.zelus.jarvis.module` package.