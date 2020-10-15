# Overview
* [Basic Setup](#basic-setup)
* [Help Screen](#help-screen)
* [Help for Enum Members](#help-for-enum-members)

# Basic Setup

You can use an enum as the data type for an option.

First declare your enum:
```csharp
public enum LogLevel
{
    Debug,
    Warn,
    Info
}
```

Then use your enum in your options class:
```csharp
public class PingOptions
{
    public String Host { get; set; }
    public LogLevel LogLevel { get; set; }
}
```

Then setup your option:
```csharp
command
    .Option(a => a.LogLevel)
    .Name("verbosity")
    .Help("Controls how much information is logged.");
```

# Help Screen

On the help screen the available enum values are shown automatically:
```
Ping tool. Lets you check if a host is alive.

Ping [--host value] [--verbosity value]

Options:
--host [value]      (Required) The hostname or IP address of the host to ping.
--verbosity [value] (Optional) Controls how much information is logged. Possible values: Debug, Warn, Info.
```

# Help for Enum Members
You can set a help text for each individual enum value:

```csharp
command
    .Option(a => a.LogLevel)
    .Name("verbosity")
    .Help("Controls how much information is logged.")
    .EnumValueHelp(LogLevel.Debug, "Information for debugging purposes will be logged.")
    .EnumValueHelp(LogLevel.Info, "Informational messages will be logged.")
    .EnumValueHelp(LogLevel.Warn, "Only warnings will be logged.");
```

These help texts will appear on the help screens:
```
Ping tool. Lets you check if a host is alive.

Ping [--host value] [--verbosity value]

Options:
--host [value]      (Required) The hostname or IP address of the host to ping.
--verbosity [value] (Optional) Controls how much information is logged. Possible values: Debug, Info, Warn.
                               Debug: Information for debugging purposes will be logged.
                               Info: Informational messages will be logged.
                               Warn: Only warnings will be logged.
```