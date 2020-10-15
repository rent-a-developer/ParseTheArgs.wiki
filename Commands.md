# Overview
* [Default Command](#default-command)
* [Named Commands](#named-commands)
* [Example Usage](#example-usage)

# Default Command

If you just need a couple of arguments for your program, you can define the default command:
```csharp
var parser = new Parser();

var defaultCommand = parser.Setup
    .DefaultCommand<PingOptions>();

defaultCommand
    .Option(a => a.Host)
    .Name("host")
    .IsRequired();

var parseResult = parser.Parse(args);

parseResult.CommandHandler((PingOptions options) =>
    {
        var ping = new System.Net.NetworkInformation.Ping();
        ping.Send(options.Host);
        return 0;
    }
);

return parseResult.Handle();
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
    .Command<CopyFileOptions>()
    .Name("copy");

copyFileCommand
    .Option(a => a.From)
    .Name("from")
    .IsRequired();

copyFileCommand
    .Option(a => a.To)
    .Name("to")
    .IsRequired();

var moveFileCommand = parser.Setup
    .Command<MoveFileOptions>()
    .Name("move");

moveFileCommand
    .Option(a => a.From)
    .Name("from")
    .IsRequired();

moveFileCommand
    .Option(a => a.To)
    .Name("to")
    .IsRequired();

var deleteFileCommand = parser.Setup
    .Command<DeleteFileOptions>()
    .Name("delete");

deleteFileCommand
    .Option(a => a.File)
    .Name("file")
    .IsRequired();

var parseResult = parser.Parse(args);

parseResult.CommandHandler((CopyFileOptions options) =>
{
    File.Copy(options.From, options.To);
    return 0;
});

parseResult.CommandHandler((MoveFileOptions options) =>
{
    File.Move(options.From, options.To);
    return 0;
});

parseResult.CommandHandler((DeleteFileOptions options) =>
{
    File.Delete(options.File);
    return 0;
});

return parseResult.Handle();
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
    .DefaultCommand<PingOptions>()
    .ExampleUsage(@"Ping --host www.google.de --noend --forceV6");

var copyFileCommand = parser.Setup
    .DefaultCommand<CopyFileOptions>()
    .ExampleUsage(@"FileTools copy --from C:\cat.txt --to C:\dog.txt");
```

The example usage will be shown in the help screens.