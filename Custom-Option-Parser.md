# Overview
* [Setup Extension Method](#define-setup-extension-method)
* [Option Setup Class](#option-setup-class)
* [Option Parser Class](#option-parser-class)
* [Use your Custom Parser](#use-your-custom-parser)

In case you need a data type for an option that is not built-in (built-in are Boolean, DateTime, Decimal, Enums, Guid, Int64, String, TimeSpan) you can extend ParseTheArgs with your own option parser.

Suppose you want to have an option parsed as a [System.IO.FileInfo](https://docs.microsoft.com/en-us/dotnet/api/system.io.fileinfo) object (e.g. for file related options).

# Setup Extension Method

First define an extension method for the setup of the option:

```csharp
public static class CommandSetupExtensions
{
    public static FileInfoOptionSetup<TCommandOptions> Option<TCommandOptions>(this CommandSetup<TCommandOptions> commandSetup, Expression<Func<TCommandOptions, FileInfo>> propertyExpression) where TCommandOptions : new()
    {
        return new FileInfoOptionSetup<TCommandOptions>(commandSetup.CommandParser, propertyExpression);
    }
}
```
# Option Setup Class

Then define the option setup class:
```csharp
public class FileInfoOptionSetup<TCommandOptions> : SingleValueOptionSetup<TCommandOptions, FileInfoOptionParser<TCommandOptions>, FileInfoOptionSetup<TCommandOptions>, FileInfo>
{
    public FileInfoOptionSetup(CommandParser<TCommandOptions> commandParser, LambdaExpression propertyExpression) : base(commandParser, propertyExpression)
    {
    }
}
```

# Option Parser Class

Then define the parser for the option:
```csharp
public class FileInfoOptionParser<TCommandOptions> : SingleValueOptionParser<TCommandOptions, FileInfo>
{
    protected override Boolean TryParseValue(String optionValue, ParseResult parseResult, out FileInfo resultValue)
    {
        resultValue = new FileInfo(optionValue);
        return true;
    }
}
```

# Use your Custom Parser

Now define your options class:
```csharp
public class CopyFileOptions
{
    public FileInfo From { get; set; }
    public FileInfo To { get; set; }
}
```

Then setup your option:
```csharp
var parser = new Parser();

var command = parser.Setup
    .Command<CopyFileOptions>()
    .Name("copy");

command
    .Option(a => a.From)
    .Name("from")
    .Help("The file to copy.")
    .IsRequired();

command
    .Option(a => a.To)
    .Name("to")
    .Help("The place to copy the file to.")
    .IsRequired();
```