1. [Building](#building)
1. [Logging](#logging)
1. [TODOs](#todos)
1. [Versioning](#versioning)

## Building
## Logging

## TODOs

TODOs are kept as comments directly in the source code, near where they really matter. To keep an overview of which TODOs are most important, there was introduced a prioritization schema:

`// TODO <priority>: <description of TODO>`

Where *priority* range is `[1;9]` and 9 is the topmost priority. Priorities `[6;9]` are reserved for local development and should not be commited into *master* branch.

Visual Studio provides a [Task List View](https://msdn.microsoft.com/en-us/library/170k1bbs%28v=vs.80%29.aspx) where the TODOs are listed in a neat way:  
![TODOs in Visual Studio](img/visual-studio-todos.png)

This approach is the most integrated way and has the advantage, that TODOs are near where they really matter. Nevertheless, for abstract, higher level TODOs [GitHub Issues](https://github.com/asterics/KeyboardX/issues) should be used in future, as they provide a better workflow and discussion.

## Versioning