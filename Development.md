1. [Building](#building)
1. [Logging](#logging)
1. [TODOs](#todos)
1. [Versioning](#versioning)

## Building
## Logging

*Use the log, Luke.*

The Player makes extensive use of logging. It uses the [NLog](https://github.com/NLog/NLog) framework therefor. The configuration can be found in [*NLog.config*](https://github.com/asterics/KeyboardX/blob/master/Player/NLog.config). Feel free to customize the logging level of a single namespace or the whole application to your needs, while you are on a local branch.

The log file itself will be created directly beside the *exe* file of the application (e.g. *KeyboardX\Player\bin\Release\Player.log*). This can again be changed via the [config](https://github.com/asterics/KeyboardX/blob/master/Player/NLog.config). It is highly recommended to use a professional log viewer, like e.g. [LogExpert](http://www.log-expert.de/).

## TODOs

TODOs are kept as comments directly in the source code, near where they really matter. To keep an overview of which TODOs are most important, there was introduced a prioritization schema:

`// TODO <priority>: <description of TODO>`

Where *priority* range is `[1;9]` and 9 is the topmost priority. Priorities `[6;9]` are reserved for local development and should not be commited into *master* branch.

Visual Studio provides a [Task List View](https://msdn.microsoft.com/en-us/library/170k1bbs%28v=vs.80%29.aspx) where the TODOs are listed in a neat way:

![TODOs in Visual Studio](img/visual-studio-todos.png)

This approach is the most integrated way and has the advantage, that TODOs are near where they really matter. Nevertheless, for abstract, higher level TODOs [GitHub Issues](https://github.com/asterics/KeyboardX/issues) should be used in future, as they provide a better workflow and discussion.

## Versioning