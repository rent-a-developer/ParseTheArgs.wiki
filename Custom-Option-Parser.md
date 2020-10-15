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
    public static FileInfoOptionSetup<TCommandOptions> Option<TCommandOptions>(this CommandSetup<TCommandOptions> commandSetup, Expression<Func<TCommandOptions, FileInfo>> propertyExpression)
        where TCommandOptions : class, new()
    {
        var targetProperty = ExpressionHelper.GetPropertyFromPropertyExpression(propertyExpression);
        var optionParser = commandSetup.CommandParser.GetOrCreateOptionParser<FileInfoOptionParser>(targetProperty);

        return new FileInfoOptionSetup<TCommandOptions>(commandSetup.CommandParser, optionParser);
    }
}
```
# Option Setup Class

Then define the option setup class:
```csharp
public class FileInfoOptionSetup<TCommandOptions> : SingleValueOptionSetup<TCommandOptions, FileInfoOptionParser, FileInfoOptionSetup<TCommandOptions>, FileInfo>
    where TCommandOptions : class
{
    public FileInfoOptionSetup(CommandParser<TCommandOptions> commandParser, FileInfoOptionParser optionParser) : base(commandParser, optionParser)
    {
    }
}
```

# Option Parser Class

Then define the parser for the option:
```csharp
public class FileInfoOptionParser : SingleValueOptionParser<FileInfo>
{
    public FileInfoOptionParser(PropertyInfo targetProperty, String optionName) : base(targetProperty, optionName)
    {
    }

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
public class Program
{
    public static Int32 Main(string[] args)
    {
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

        var parseResult = parser.Parse(args);

        parseResult.CommandHandler((CopyFileOptions options) =>
        {
            File.Copy(options.From.FullName, options.To.FullName);
            return 0;
        });

        return parseResult.Handle();
    }
}
```