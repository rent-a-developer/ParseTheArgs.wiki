# Overview
* [Basic Setup](#basic-setup)
* [Option Data Types](#option-data-types)
* [Name](#name)
* [Help](#help)
* [Mandatory Options](#mandatory-options)
* [Default Value](#default-value)
* [DateTime Options](#datetime-options)
* [Decimal Options](#decimal-options)
* [Enum Options](#enum-options)
* [Guid Options](#guid-options)
* [Int64 Options](#int64-options)
* [TimeSpan Options](#timespan-options)

# Basic Setup

First declare a class for your options:
```csharp
public class PingOptions
{
    public String Host { get; set; }
    public Boolean ResolveAddressToHost { get; set; }
    public Boolean PingEndless { get; set; }
    public Boolean ForceIPV4 { get; set; }
    public Boolean ForceIPV6 { get; set; }
}
```

Then setup your options:
```csharp
var parser = new Parser();

parser.Setup
    .ProgramName("Ping")
    .Banner("Ping tool. Lets you check if a host is alive.");

var defaultCommand = parser.Setup
    .DefaultCommand<PingOptions>()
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
```

# Option Data Types

ParseTheArgs supports the following .NET primitives for options:
* Boolean (for switch options)
* DateTime
* Decimal
* Enums
* Guid
* Int64
* String
* TimeSpan

# Name

You can give an option a name (e.g. "host"):

```csharp
command
    .Option(a => a.Host)
    .Name("host");
```

On the command line this option can be called like this ```> Ping --host www.microsoft.com```.

# Help

You can set a help text for each option:
```csharp
command
    .Option(a => a.Host)
    .Name("host")
    .Help("The hostname or IP address of the host to ping.");
```

This help text will then be shown in the help screens.

# Mandatory Options

When an option is mandatory you can mark it as required:
```csharp
command
    .Option(a => a.Host)
    .Name("host")
    .IsRequired();
```

In case the option is not supplied on the command line the error screen will be shown automatically.

# Default Value

You can also set a default value for an option:
```csharp
command
    .Option(a => a.Host)
    .Name("host")
    .DefaultValue("www.microsoft.com");
```

In case the option is not supplied on the command line the specified default value will be taken.

# DateTime Options

For DateTime options you can specify the accepted format, a format provider (a culture) and a DateTimeStyles, just as you can when calling [DateTime.ParseExact](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.parseexact#System_DateTime_ParseExact_System_String_System_String_System_IFormatProvider_System_Globalization_DateTimeStyles_):
```csharp
command
    .Option(a => a.Date)
    .Name("date")
    .Format("ddd dd MMM yyyy h:mm")
    .FormatProvider(new CultureInfo("en-US"))
    .Styles(DateTimeStyles.AssumeUniversal);
```

If you do not specify them then default settings for the current culture (CultureInfo.CurrentCulture) will be taken.

# Decimal Options
For Decimal options you can specify a format provider (a culture) and a NumberStyles, just as you can when calling [Decimal.Parse](https://docs.microsoft.com/en-us/dotnet/api/system.decimal.parse#System_Decimal_Parse_System_String_System_Globalization_NumberStyles_System_IFormatProvider_):
```csharp
command
    .Option(a => a.Decimal)
    .Name("decimal")
    .FormatProvider(new CultureInfo("en-US"))
    .Styles(NumberStyles.AllowThousands);
```

If you do not specify them then default settings for the current culture (CultureInfo.CurrentCulture) will be taken.

# Enum Options

See [Enum Options](Enum-options).

# Guid Options
For Guid options you can specify the accepted format, just as you can when calling [Guid.ParseExact](https://docs.microsoft.com/en-us/dotnet/api/system.guid.parseexact#System_Guid_ParseExact_System_String_System_String_):
```csharp
command
    .Option(a => a.Guid)
    .Name("guid")
    .Format("B");
```

If you do not sepcify the format the default formats (like Guid.Parse accepts) are accepted.

# Int64 Options
For Int64 options you can specify a format provider (a culture) and a NumberStyles, just as you can when calling [Int64.Parse](https://docs.microsoft.com/en-us/dotnet/api/system.int64.parse#System_Int64_Parse_System_String_System_Globalization_NumberStyles_System_IFormatProvider_):
```csharp
command
    .Option(a => a.Int64)
    .Name("int64")
    .FormatProvider(new CultureInfo("en-US"))
    .Styles(NumberStyles.AllowThousands);
```

If you do not specify them then default settings for the current culture (CultureInfo.CurrentCulture) will be taken.


# TimeSpan Options

For TimeSpan options you can specify the accepted format, a format provider (a culture) and a TimeSpanStyles, just as you can when calling [TimeSpan.ParseExact](https://docs.microsoft.com/en-us/dotnet/api/system.timespan.parseexact#System_TimeSpan_ParseExact_System_String_System_String_System_IFormatProvider_System_Globalization_TimeSpanStyles_):
```csharp
command
    .Option(a => a.TimeSpan)
    .Name("timeSpan")
    .Format("h\\:mm")
    .FormatProvider(new CultureInfo("en-US"))
    .Styles(TimeSpanStyles.AssumeNegative);
```

If you do not specify them then default settings for the current culture (CultureInfo.CurrentCulture) will be taken.