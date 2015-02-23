1. [Building](#building)
1. [Logging](#logging)
1. [TODOs](#todos)
1. [Versioning](#versioning)

## Building

* After you checked out the repository open the project file (`KeyboardX/Player/Player.csproj`) in Visual Studio. There is no solution file (*.sln*) checked in, because there are difficulties when opening with different versions of Visual Studio.

* Save project map (*.sln* file will be created). Go to *NuGet-Package-Manager* and restore the missing packages.

* Try to build your project. In case references are still missing try the following command in *Package-Manager-Console*. This reinstalls all packages for project *Player*.  
`Update-Package -Reinstall -ProjectName Player`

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

KeyboardX is still under heavy development. Major things may change rapidly. For now, [semantic versioning](http://semver.org/) makes no sense here. It's just important to have any kind of version number to distinguish between different releases. And to recognize the sequence of releases. So simply the date in the form of *YYYYMMDD* was chosen for versioning.

As soon as this circumstances changes, [semantic versioning](http://semver.org/) is proposed as the way to go.

### Keyboards

The schema for keyboard files defines a minimal valid version attribute for a keyboard. If the schema is updated in a way, that would break validity of currently valid keyboards, this minimal version is increased (to current date string, see above). This helps detecting invalid keyboard files.

The schema file itself contains also a version attribute. This is only for recognizing the version of the schema and is not used further.
