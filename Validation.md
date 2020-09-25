# Overview
* [Basic Setup](#basic-setup)

You can define your own rules for when an argument is considered valid by implementing a validator.  
You can do this individually for each command (including the default command).

# Basic Setup
First declare a class for your arguments:
```csharp
public class CopyFileArguments
{
    public String From { get; set; }
    public String To { get; set; }
    public Boolean Override { get; set; }
}
```

Then setup your arguments:
```csharp
command
    .Argument(a => a.From)
    .Name("from")
    .IsRequired();

command
    .Argument(a => a.To)
    .Name("to")
    .IsRequired();

command
    .Argument(a => a.Override)
    .Name("override");
```

Then setup a validator for your command:
```csharp
command
    .Validate(context =>
    {
        if (!File.Exists(context.CommandArguments.From))
        {
            context.AddError(
                new InvalidArgumentError(
                    context.GetArgumentName(a => a.From),
                    "The specified file does not exist."
                )
            );
        }

        if (File.Exists(context.CommandArguments.To) && !context.CommandArguments.Override)
        {
            context.AddError(
                new InvalidArgumentError(
                    context.GetArgumentName(a => a.To),
                    "The specified file already exists. To override the file use the --override option."
                )
            );
        }
    });
```