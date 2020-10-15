# Overview
* [Basic Setup](#basic-setup)
* [Defining Help Texts](#defining-help-texts)
* [Banner](#banner)
* [Command Help](#command-help)
* [Example Usage](#example-usage)
* [Option Help](#option-help)
* [Enum Option Help](#enum-option-help)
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
    public class PingOptions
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
        public static Int32 Main(string[] args)
        {
            var parser = new Parser();

            var defaultCommand = parser.Setup
                .DefaultCommand<PingOptions>();

            defaultCommand
                .Option(a => a.Host)
                .Name("host")
                .IsRequired();

            defaultCommand
                .Option(a => a.ResolveAddressToHost)
                .Name("resolve");

            defaultCommand
                .Option(a => a.PingEndless)
                .Name("noend");

            defaultCommand
                .Option(a => a.ForceIPV4)
                .Name("forceV4");

            defaultCommand
                .Option(a => a.ForceIPV6)
                .Name("forceV6");

            defaultCommand
                .Option(a => a.LogLevel)
                .Name("verbosity");

            var parseResult = parser.Parse(args);

            parseResult.CommandHandler((PingOptions options) =>
                {
                    var ping = new System.Net.NetworkInformation.Ping();
                    ping.Send(options.Host);
                    return 0;
                }
            );

            return parseResult.Handle();
        }
    }
}
```

When the user calls your program without any arguments (or with the "help" command) he will get the following help screen:
```
Ping [--host value] [--resolve] [--noend] [--forceV4] [--forceV6] [--verbosity value]

Options:
--host [value]      (Required)
--resolve           (Optional)
--noend             (Optional)
--forceV4           (Optional)
--forceV6           (Optional)
--verbosity [value] (Optional)  Possible values: Debug, Warn, Info.

Ping help
Prints this help screen.
```

Of course this is not very helpful yet, because we haven't defined help texts for our options yet.

# Defining Help Texts

Lets define some help texts:

```csharp
var parser = new Parser();

parser.Setup
    .ProgramName("Ping")
    .Banner("Ping tool. Lets you check if a host is alive.");

var defaultCommand = parser.Setup
    .DefaultCommand<PingOptions>()
    .Help("Checks if a host is alive.")
    .ExampleUsage(@"Ping --host www.google.de --noend --forceV6");

defaultCommand
    .Option(a => a.Host)
    .Name("host")
    .Help("The hostname or IP address of the host to ping.")
    .IsRequired();

defaultCommand
    .Option(a => a.ResolveAddressToHost)
    .Name("resolve")
    .Help("Resolve IP addresses to host names.");

defaultCommand
    .Option(a => a.PingEndless)
    .Name("noend")
    .Help("Ping the specified host until stopped.");

defaultCommand
    .Option(a => a.ForceIPV4)
    .Name("forceV4")
    .Help("Force using IPv4");

defaultCommand
    .Option(a => a.ForceIPV6)
    .Name("forceV6")
    .Help("Force using IPv6");

defaultCommand
    .Option(a => a.LogLevel)
    .Name("verbosity")
    .Help("Controls how much information is logged.")
    .EnumValueHelp(LogLevel.Debug, "Information for debugging purposes will be logged.")
    .EnumValueHelp(LogLevel.Info, "Informational messages will be logged.")
    .EnumValueHelp(LogLevel.Warn, "Only warnings will be logged.");
```

Now we get a much more helpful help screen:

```
Ping tool. Lets you check if a host is alive.

Ping [--host value] [--resolve] [--noend] [--forceV4] [--forceV6] [--verbosity value]

Check if a host is alive.

Options:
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

You can set a banner text that will be shown at the beginning of each help screen.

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
    .DefaultCommand<PingOptions>()
    .Help("Check if a host is alive.");
```

```csharp
var copyFileCommand = parser.Setup
    .Command<CopyFileOptions>()
    .Help("Copy a file from one place to another.");
```

# Example Usage
For each command (including the default command) you can set a example usage command line:

```csharp
var defaultCommand = parser.Setup
    .DefaultCommand<PingOptions>()
    .ExampleUsage(@"Ping --host www.google.de --noend --forceV6");
```

```csharp
var copyFileCommand = parser.Setup
    .Command<CopyFileOptions>()
    .ExampleUsage(@"FileTool copy --from C:\cat.txt --to C:\dog.txt");
```

# Option Help
For each option you can set a help text, telling the user what the option does.

```csharp
command
    .Option(a => a.Host)
    .Name("host")
    .Help("The hostname or IP address of the host to ping.");
```

# Enum Option Help

For enum options you can set a help text for each individual enum member:

```csharp
command
    .Option(a => a.LogLevel)
    .Name("verbosity")
    .Help("Controls how much information is logged.")
    .EnumValueHelp(LogLevel.Debug, "Information for debugging purposes will be logged.")
    .EnumValueHelp(LogLevel.Info, "Informational messages will be logged.")
    .EnumValueHelp(LogLevel.Warn, "Only warnings will be logged.");
```

# Error Screen

In case something is wrong with the options (e.g. a required option is missing) an error screen is shown automatically:

```
> Ping --resolve --noend
Ping tool. Lets you check if a host is alive.

Invalid or missing option(s):
- The option --host is missing.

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