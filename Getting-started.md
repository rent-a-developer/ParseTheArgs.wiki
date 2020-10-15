# Overview

* [Install NuGet](#install-nuget)
* [Install the Parser](#install-the-parser)
* [Define a Class for Your Options](#define-a-class-for-your-options)
* [Basic Setup](#basic-setup)
* [Setup the Default Command and Your Options](#setup-the-default-command-and-your-options)
* [Parse the Command Line and Run Your Code](#parse-the-command-line-and-run-your-code)

# Install NuGet
First make sure you have [NuGet installed](http://docs.nuget.org/docs/start-here/installing-nuget).

# Install the Parser
Install the [ParseTheArgs](https://www.nuget.org/packages/ParseTheArgs/) NuGet package from the package manager console:
>PM> Install-Package [ParseTheArgs](https://www.nuget.org/packages/ParseTheArgs/)

# Define a Class for Your Options
```csharp
using System;

namespace Ping
{
    public class PingArguments
    {
        public String Host { get; set; }
        public Boolean ResolveAddressToHost { get; set; }
        public Boolean PingEndless { get; set; }
        public Boolean ForceIPV4 { get; set; }
        public Boolean ForceIPV6 { get; set; }
    }
}
```

# Basic Setup
In the Main method of your program (usually Program.cs\Main) create an instance of the Parser and define some basic parameters:
```csharp
using ParseTheArgs;

namespace Ping
{
    public class Program
    {
        public static Int32 Main(string[] args)
        {
            var parser = new Parser();

            parser.Setup
                .ProgramName("Ping")
                .Banner("Ping tool. Lets you check if a host is alive.");
        }
    }
}
```

# Setup the Default Command and Your Options
```csharp
using ParseTheArgs;

namespace Ping
{
    public class Program
    {
        public static Int32 Main(string[] args)
        {
            var parser = new Parser();

            parser.Setup
                .ProgramName("Ping")
                .Banner("Ping tool. Lets you check if a host is alive.");

            var defaultCommand = parser.Setup
                .DefaultCommand<PingArguments>()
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
        }
    }
}
```

# Parse the Command Line and Run Your Code
```csharp
using ParseTheArgs;

namespace Ping
{
    public class Program
    {
        public static Int32 Main(string[] args)
        {
            var parser = new Parser();

            parser.Setup
                .ProgramName("Ping")
                .Banner("Ping tool. Lets you check if a host is alive.");

            var defaultCommand = parser.Setup
                .DefaultCommand<PingArguments>()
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

            var parseResult = parser.Parse(args);

            parseResult.CommandHandler((PingArguments arguments) =>
                {
                    var ping = new System.Net.NetworkInformation.Ping();
                    ping.Send(arguments.Host);
                    return 0;
                }
            );

            return parseResult.Handle();
        }
    }
}
```

