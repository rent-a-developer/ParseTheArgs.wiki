# Overview 
* [Basic Setup](#basic-setup)
* [Default Value](#default-value)
* [ShortName, Required, Help, etc.](#shortname-required-help-etc)

You can also define an argument that accepts multiple values instead of just one.

# Basic Setup

First declare a class for your arguments:
```csharp
public class PingArguments
{
    public List<String> Hosts { get; set; }
}
```

Then setup your argument:
```csharp
command
    .Argument(a => a.Hosts)
    .Name("hosts")
    .Help("The hostnames or IP addresses of the hosts to ping.");
```

Your program can then be called like this:
```
> Ping --hosts google.com microsoft.com apple.com
```

# Default Value

As with single value arguments you can also set a default value for multi value arguments:
```csharp
command
    .Argument(a => a.Hosts)
    .Name("hosts")
    .Help("The hostnames or IP addresses of the hosts to ping.")
    .DefaultValue(new List<String> { "google.com", "microsoft.com" })
```

# ShortName, Required, Help, etc.

You have the same options for multi value arguments as for [single value arguments](Arguments), meaning you can also use the methods ShortName(), IsReqired(), Help(), etc. on them.