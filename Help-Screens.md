# Overview
* [Basic Setup](#basic-setup)
* [Defining Help Texts](#defining-help-texts)
* [Banner](#banner)
* [Command Help](#command-help)
* [Example Usage](#example-usage)
* [Argument Help](#argument-help)
* [Enum Argument Help](#enum-argument-help)
* [Error Screen](#error-screen)
* [Disable Help/Error Screens](#disable-helperror-screens)
* [Redirect Help/Error Screens](#redirect-helperror-screens)

ParseTheArgs automatically genrates help screens for you.

There are 3 ways a user can get to a help screen:
1. Specifying no arguments: ```> Program.exe```.
2. Using the "help" command: ```> Program.exe help```.
3. Using the "help" command with a command name: ```> Program.exe help <command>``` (e.g. ```> Program.exe help copy```).

# Basic Setup
```csharp
using System;
using ParseTheArgs;

namespace Ping
{
    public class PingArguments
    {
        public String Host { get; set; }
        public Boolean ResolveAddressToHost { get; set; }
        public Boolean PingEndless { get; set; }
        public Boolean ForceIPV4 { get; set; }
        public Boolean ForceIPV6 { get; set; }
        public LogLevel LogLevel { get; set; }
    }

    public enum LogLevel
    {
        Debug,
        Warn,
        Info
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            var parser = new Parser();

            var defaultCommand = parser.Setup
                .DefaultCommand<PingArguments>();

            defaultCommand
                .Argument(a => a.Host)
                .Name("host")
                .IsRequired();

            defaultCommand
                .Argument(a => a.ResolveAddressToHost)
                .Name("resolve");

            defaultCommand
                .Argument(a => a.PingEndless)
                .Name("noend");

            defaultCommand
                .Argument(a => a.ForceIPV4)
                .Name("forceV4");

            defaultCommand
                .Argument(a => a.ForceIPV6)
                .Name("forceV6");

            defaultCommand
                .Argument(a => a.LogLevel)
                .Name("verbosity");

            var parseResult = parser.Parse(args);

            parseResult.Handle(
                (PingArguments arguments) =>
                {
                    var ping = new System.Net.NetworkInformation.Ping();
                    ping.Send(arguments.Host);
                }
            );
        }
    }
}
```

When the user calls your program without any arguments (or with the "help" command) he will get the following help screen:
```
Ping [--host value] [--resolve] [--noend] [--forceV4] [--forceV6] [--verbosity value]

Arguments:
--host [value]      (Required)
--resolve           (Optional)
--noend             (Optional)
--forceV4           (Optional)
--forceV6           (Optional)
--verbosity [value] (Optional)  Possible values: Debug, Warn, Info.

Ping help
Prints this help screen.
```

Of course this is not very helpful yet, because we haven't defined help texts for our arguments yet.

# Defining Help Texts

Lets define some help texts:

```csharp
var parser = new Parser();

parser.Setup
    .ProgramName("Ping")
    .Banner("Ping tool. Lets you check if a host is alive.");

var defaultCommand = parser.Setup
    .DefaultCommand<PingArguments>()
    .Help("Checks if a host is alive.")
    .ExampleUsage(@"Ping --host www.google.de --noend --forceV6");

defaultCommand
    .Argument(a => a.Host)
    .Name("host")
    .Help("The hostname or IP address of the host to ping.")
    .IsRequired();

defaultCommand
    .Argument(a => a.ResolveAddressToHost)
    .Name("resolve")
    .Help("Resolve IP addresses to host names.");

defaultCommand
    .Argument(a => a.PingEndless)
    .Name("noend")
    .Help("Ping the specified host until stopped.");

defaultCommand
    .Argument(a => a.ForceIPV4)
    .Name("forceV4")
    .Help("Force using IPv4");

defaultCommand
    .Argument(a => a.ForceIPV6)
    .Name("forceV6")
    .Help("Force using IPv6");

defaultCommand
    .Argument(a => a.LogLevel)
    .Name("verbosity")
    .Help("Controls how much information is logged.")
    .OptionHelp(LogLevel.Debug, "Information for debugging purposes will be logged.")
    .OptionHelp(LogLevel.Info, "Informational messages will be logged.")
    .OptionHelp(LogLevel.Warn, "Only warnings will be logged.");
```

Now we get a much more helpful help screen:

```
Ping tool. Lets you check if a host is alive.

Ping [--host value] [--resolve] [--noend] [--forceV4] [--forceV6] [--verbosity value]

Check if a host is alive.

Arguments:
--host [value]      (Required) The hostname or IP address of the host to ping.
--resolve           (Optional) Resolve IP addresses to host names.
--noend             (Optional) Ping the specified host until stopped.
--forceV4           (Optional) Force using IPv4
--forceV6           (Optional) Force using IPv6
--verbosity [value] (Optional) Controls how much information is logged. Possible values: Debug, Info, Warn.
                               Debug: Information for debugging purposes will be logged.
                               Info: Informational messages will be logged.
                               Warn: Only warnings will be logged.

Example usage:
Ping --host www.google.de --noend --forceV6

Ping help
Prints this help screen.
```

# Banner

You can set a banner text that will be shown at the begining of each help screen.

```csharp
var parser = new Parser();

parser.Setup
    .ProgramName("Ping")
    .Banner("Ping tool. Lets you check if a host is alive.");
```

# Command Help
For each command you can set a help text, telling the user what the command does.

```csharp
var defaultCommand = parser.Setup
    .DefaultCommand<PingArguments>()
    .Help("Check if a host is alive.");
```

```csharp
var copyFileCommand = parser.Setup
    .Command<CopyFileArguments>()
    .Help("Copy a file from one place to another.");
```

# Example Usage
For each command (including the default command) you can set a example usage command line:

```csharp
var defaultCommand = parser.Setup
    .DefaultCommand<PingArguments>()
    .ExampleUsage(@"Ping --host www.google.de --noend --forceV6");
```

```csharp
var copyFileCommand = parser.Setup
    .Command<CopyFileArguments>()
    .ExampleUsage(@"FileTool copy --from C:\cat.txt --to C:\dog.txt");
```

# Argument Help
For each argument you can set a help text, telling the user what the argument does.

```csharp
command
    .Argument(a => a.Host)
    .Name("host")
    .Help("The hostname or IP address of the host to ping.")
```

# Enum Argument Help

For enum arguments you can set a help text for each individual enum member:

```csharp
command
    .Argument(a => a.LogLevel)
    .Name("verbosity")
    .Help("Controls how much information is logged.")
    .OptionHelp(LogLevel.Debug, "Information for debugging purposes will be logged.")
    .OptionHelp(LogLevel.Info, "Informational messages will be logged.")
    .OptionHelp(LogLevel.Warn, "Only warnings will be logged.");
```

# Error Screen

In case something is wrong with the arguments (e.g. a required argument is missing) an error screen is shown automatically:

```
> Ping --resolve --noend
Ping tool. Lets you check if a host is alive.

Invalid or missing argument(s):
- The argument --host is missing.

Try the following command to get help:
Ping help
```

# Disable Help/Error Screens

In case you don't want the help screens to appear, you can disable them:

```csharp
var parser = new Parser();

parser.Setup.HelpTextWriter(null);
```

In case you don't want the error screens to appear, you can disable them:

```csharp
var parser = new Parser();

parser.Setup.ErrorTextWriter(null);
```

# Redirect Help/Error Screens

By default ParseTheArgs writes help texts and error texts to Console.Out and Console.Error.

You can redirect the help and error output to your own [TextWriter](https://docs.microsoft.com/en-us/dotnet/api/system.io.textwriter):

```csharp
var parser = new Parser();

var customHelpWriter = new StringWriter();
parser.Setup.HelpTextWriter(customHelpWriter);

var customErrorWriter = new StringWriter();
parser.Setup.ErrorTextWriter(customErrorWriter);
```