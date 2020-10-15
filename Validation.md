# Overview
* [Basic Setup](#basic-setup)

You can define your own rules for when an option is considered valid by implementing a validator.  
You can do this individually for each command (including the default command).

# Basic Setup
First declare a class for your options:
```csharp
public class CopyFileOptions
{
    public String From { get; set; }
    public String To { get; set; }
    public Boolean Override { get; set; }
}
```

Then setup your options:
```csharp
command
    .Option(a => a.From)
    .Name("from")
    .IsRequired();

command
    .Option(a => a.To)
    .Name("to")
    .IsRequired();

command
    .Option(a => a.Override)
    .Name("override");
```

Then setup a validator for your command:
```csharp
command
    .Validate(context =>
    {
        if (!File.Exists(context.CommandOptions.From))
        {
            context.AddError(
                new InvalidOptionError(
                    context.GetOptionName(a => a.From),
                    "The specified file does not exist."
                )
            );
        }

        if (File.Exists(context.CommandOptions.To) && !context.CommandOptions.Override)
        {
            context.AddError(
                new InvalidOptionError(
                    context.GetOptionName(a => a.To),
                    "The specified file already exists. To override the file use the --override option."
                )
            );
        }
    });
```