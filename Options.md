# Overview
* [Basic Setup](#basic-setup)
* [Argument Data Types](#argument-data-types)
* [Name and Short Name](#name-and-short-name)
* [Help](#help)
* [Mandatory Arguments](#mandatory-arguments)
* [Default Value](#default-value)
* [DateTime Arguments](#datetime-arguments)
* [Decimal Arguments](#decimal-arguments)
* [Enum Arguments](#enum-arguments)
* [Guid Arguments](#guid-arguments)
* [Int64 Arguments](#int64-arguments)
* [TimeSpan Arguments](#timespan-arguments)

# Basic Setup

First declare a class for your arguments:
```csharp
public class PingArguments
{
    public String Host { get; set; }
    public Boolean ResolveAddressToHost { get; set; }
    public Boolean PingEndless { get; set; }
    public Boolean ForceIPV4 { get; set; }
    public Boolean ForceIPV6 { get; set; }
}
```

Then setup your arguments:
```csharp
var parser = new Parser();

parser.Setup
    .ProgramName("Ping")
    .Banner("Ping tool. Lets you check if a host is alive.");

var defaultCommand = parser.Setup
    .DefaultCommand<PingArguments>()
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
```

# Argument Data Types

ParseTheArgs supports the following .NET primitives for arguments:
* Boolean (for switch arguments)
* DateTime
* Decimal
* Enums
* Guid
* Int64
* String
* TimeSpan

# Name and Short Name

You can give an argument a name (e.g. "host") and (optionally) a short name (e.g. 'h'):

```csharp
command
    .Argument(a => a.Host)
    .Name("host")
    .ShortName('h')
```

On the command line this argument can be called like this ```> Ping --host www.microsoft.com``` or like this ```> Ping -h www.microsoft.com```.

# Help

You can set a help text for each argument:
```csharp
command
    .Argument(a => a.Host)
    .Name("host")
    .Help("The hostname or IP address of the host to ping.");
```

This help text will then be shown in the help screens.

# Mandatory Arguments

When an argument is mandatory you can mark it as required:
```csharp
command
    .Argument(a => a.Host)
    .Name("host")
    .IsRequired();
```

In case the argument is not supplied on the command line the error screen will be shown automatically.

# Default Value

You can also set a default value for an argument:
```csharp
command
    .Argument(a => a.Host)
    .Name("host")
    .DefaultValue("www.microsoft.com");
```

In case the argument is not supplied on the command line the specified default value will be taken.

# DateTime Arguments

For DateTime arguments you can specify the accepted format, a format provider (a culture) and a DateTimeStyles, just as you can when calling [DateTime.ParseExact](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.parseexact#System_DateTime_ParseExact_System_String_System_String_System_IFormatProvider_System_Globalization_DateTimeStyles_):
```csharp
command
    .Argument(a => a.Date)
    .Name("date")
    .Format("ddd dd MMM yyyy h:mm")
    .FormatProvider(new CultureInfo("en-US"))
    .Styles(DateTimeStyles.AssumeUniversal);
```

If you do not sepcify them then default settings for the current culture (CultureInfo.CurrentCulture) will be taken.

# Decimal Arguments
For Decimal arguments you can specify a format provider (a culture) and a NumberStyles, just as you can when calling [Decimal.Parse](https://docs.microsoft.com/en-us/dotnet/api/system.decimal.parse#System_Decimal_Parse_System_String_System_Globalization_NumberStyles_System_IFormatProvider_):
```csharp
command
    .Argument(a => a.Decimal)
    .Name("decimal")
    .FormatProvider(new CultureInfo("en-US"))
    .Styles(NumberStyles.AllowThousands);
```

If you do not sepcify them then default settings for the current culture (CultureInfo.CurrentCulture) will be taken.

# Enum Arguments

See [Enum Arguments](Enum-arguments).

# Guid Arguments
For Guid arguments you can specify the accepted format, just as you can when calling [Guid.ParseExact](https://docs.microsoft.com/en-us/dotnet/api/system.guid.parseexact#System_Guid_ParseExact_System_String_System_String_):
```csharp
command
    .Argument(a => a.Guid)
    .Name("guid")
    .Format("B");
```

If you do not sepcify the format the default formats (like Guid.Parse accepts) are accepted.

# Int64 Arguments
For Int64 arguments you can specify a format provider (a culture) and a NumberStyles, just as you can when calling [Int64.Parse](https://docs.microsoft.com/en-us/dotnet/api/system.int64.parse#System_Int64_Parse_System_String_System_Globalization_NumberStyles_System_IFormatProvider_):
```csharp
command
    .Argument(a => a.Int64)
    .Name("int64")
    .FormatProvider(new CultureInfo("en-US"))
    .Styles(NumberStyles.AllowThousands);
```

If you do not sepcify them then default settings for the current culture (CultureInfo.CurrentCulture) will be taken.


# TimeSpan Arguments

For TimeSpan arguments you can specify the accepted format, a format provider (a culture) and a TimeSpanStyles, just as you can when calling [TimeSpan.ParseExact](https://docs.microsoft.com/en-us/dotnet/api/system.timespan.parseexact#System_TimeSpan_ParseExact_System_String_System_String_System_IFormatProvider_System_Globalization_TimeSpanStyles_):
```csharp
command
    .Argument(a => a.TimeSpan)
    .Name("timeSpan")
    .Format("h\\:mm")
    .FormatProvider(new CultureInfo("en-US"))
    .Styles(TimeSpanStyles.AssumeNegative);
```

If you do not sepcify them then default settings for the current culture (CultureInfo.CurrentCulture) will be taken.