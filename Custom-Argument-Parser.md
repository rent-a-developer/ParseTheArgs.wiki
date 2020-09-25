# Overview
* [Setup Extension Method](#define-setup-extension-method)
* [Argument Setup Class](#argument-setup-class)
* [Argument Parser Class](#argument-parser-class)
* [Use your Custom Parser](#use-your-custom-parser)

In case you need a data type for an argument that is not built-in (built-in are Boolean, DateTime, Decimal, Enums, Guid, Int64, String, TimeSpan) you can extend ParseTheArgs with your own argument parser.

Suppose you want to have an argument parsed as a [System.IO.FileInfo](https://docs.microsoft.com/en-us/dotnet/api/system.io.fileinfo) object (e.g. for file related arguments).

# Setup Extension Method

First define an extension method for the setup of the argument:

```csharp
public static class CommandSetupExtensions
{
    public static FileInfoArgumentSetup<TCommandArguments> Argument<TCommandArguments>(this CommandSetup<TCommandArguments> commandSetup, Expression<Func<TCommandArguments, FileInfo>> propertyExpression) where TCommandArguments : new()
    {
        return new FileInfoArgumentSetup<TCommandArguments>(commandSetup.CommandParser, propertyExpression);
    }
}
```
# Argument Setup Class

Then define the argument setup class:
```csharp
public class FileInfoArgumentSetup<TCommandArguments> : SingleValueArgumentSetup<TCommandArguments, FileInfoArgumentParser<TCommandArguments>, FileInfoArgumentSetup<TCommandArguments>, FileInfo>
{
    public FileInfoArgumentSetup(CommandParser<TCommandArguments> commandParser, LambdaExpression propertyExpression) : base(commandParser, propertyExpression)
    {
    }
}
```

# Argument Parser Class

Then define the parser for the argument:
```csharp
public class FileInfoArgumentParser<TCommandArguments> : SingleValueArgumentParser<TCommandArguments, FileInfo>
{
    protected override Boolean TryParseValue(String argumentValue, ParseResult parseResult, out FileInfo resultValue)
    {
        resultValue = new FileInfo(argumentValue);
        return true;
    }
}
```

# Use your Custom Parser

Now define your arguments class:
```csharp
public class CopyFileArguments
{
    public FileInfo From { get; set; }
    public FileInfo To { get; set; }
}
```

Then setup your argument:
```csharp
var parser = new Parser();

var command = parser.Setup
    .Command<CopyFileArguments>()
    .Name("copy");

command
    .Argument(a => a.From)
    .Name("from")
    .Help("The file to copy.")
    .IsRequired();

command
    .Argument(a => a.To)
    .Name("to")
    .Help("The place to copy the file to.")
    .IsRequired();
```