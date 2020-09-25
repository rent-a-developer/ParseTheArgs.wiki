# Overview
* [Default Command](#default-command)
* [Named Commands](#named-commands)
* [Example Usage](#example-usage)

# Default Command

If you just need a couple of arguments for your program, you can define the default command:
```csharp
var parser = new Parser();

var defaultCommand = parser.Setup
    .DefaultCommand<PingArguments>();

defaultCommand
    .Argument(a => a.Host)
    .Name("host")
    .IsRequired();

var parseResult = parser.Parse(args);

parseResult.Handle(
    (PingArguments arguments) =>
    {
        var ping = new System.Net.NetworkInformation.Ping();
        ping.Send(arguments.Host);
    }
);
```
You program can then be called like this:
```
> Ping --host www.microsoft.com
```

# Named Commands
If your program offers more complex functionality you can define one or more named commands:

```csharp
var parser = new Parser();

parser.Setup
    .Banner("A tool for all your needs regarding files.")
    .ProgramName("FileTools");

var copyFileCommand = parser.Setup
    .Command<CopyFileArguments>()
    .Name("copy");

copyFileCommand
    .Argument(a => a.From)
    .Name("from")
    .IsRequired();

copyFileCommand
    .Argument(a => a.To)
    .Name("to")
    .IsRequired();

var moveFileCommand = parser.Setup
    .Command<MoveFileArguments>()
    .Name("move");

moveFileCommand
    .Argument(a => a.From)
    .Name("from")
    .IsRequired();

moveFileCommand
    .Argument(a => a.To)
    .Name("to")
    .IsRequired();

var deleteFileCommand = parser.Setup
    .Command<DeleteFileArguments>()
    .Name("delete");

deleteFileCommand
    .Argument(a => a.File)
    .Name("file")
    .IsRequired();

var parseResult = parser.Parse(args);

parseResult.Handle(
    (CopyFileArguments arguments) =>
    {
        File.Copy(arguments.From, arguments.To);
    },
    (MoveFileArguments arguments) =>
    {
        File.Move(arguments.From, arguments.To);
    },
    (DeleteFileArguments arguments) =>
    {
        File.Delete(arguments.File);
    }
);
```
Your program can be called like this:
```
> FileTools copy --from C:\cat.txt --to C:\dog.txt
> FileTools move --from C:\cat.txt --to C:\dog.txt
> FileTools delete --file C:\dog.txt
```

_Note: You can use the default command and named commands simultaneously._

# Example Usage

For each command you can define an example usage:
```csharp
var defaultCommand = parser.Setup
    .DefaultCommand<PingArguments>()
    .ExampleUsage(@"Ping --host www.google.de --noend --forceV6");

var copyFileCommand = parser.Setup
    .DefaultCommand<CopyFileArguments>()
    .ExampleUsage(@"FileTools copy --from C:\cat.txt --to C:\dog.txt");
```

The example usage will be shown in the help screens.