# Overview 
* [Basic Setup](#basic-setup)
* [Default Value](#default-value)
* [Required, Help, etc.](#required-help-etc)

You can also define an option that accepts multiple values instead of just one.

# Basic Setup

First declare a class for your options:
```csharp
public class PingOptions
{
    public List<String> Hosts { get; set; }
}
```

Then setup your option:
```csharp
command
    .Option(a => a.Hosts)
    .Name("hosts")
    .Help("The host names or IP addresses of the hosts to ping.");
```

Your program can then be called like this:
```
> Ping --hosts google.com microsoft.com apple.com
```

# Default Value

As with single value options you can also set a default value for multi value options:
```csharp
command
    .Option(a => a.Hosts)
    .Name("hosts")
    .Help("The host names or IP addresses of the hosts to ping.")
    .DefaultValue(new List<String> { "google.com", "microsoft.com" });
```

# Required, Help, etc.

You have the same options for multi value options as for [single value options](Options), meaning you can also use the methods IsRequired(), Help(), etc. on them.