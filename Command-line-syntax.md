# Overview

* [Syntax](#syntax)
* [Calling Help](#calling-help)

# Syntax
The general syntax is ```Executable.exe [--option value] [--switch]```, e.g. ```Toolbox.exe --search 'What is life'```.

You can also define one or more commands (verbs) in which case the syntax is ```Executable.exe <command> [--option alue] [--switch]```, e.g. ```Toolbox.exe fileReplace --in Cat.txt --out Dog.txt --pattern cat --replaceWith dog```.

For each option you can define a name (e.g. "search"):
```
command
   .Option(a => a.SearchEngineQuery)
   .Name("search");
```
In this case the argument can be called with "--search 'What is life'".

# Calling Help
_Example help screens are taken from the ParseTheArgs.Demo project._

When you program is called without any arguments the help screen is shown automatically:
```
> Toolbox.exe
Provides various helpful tools.

Toolbox [--website value] [--search value]

Downloads and shows a website on the console and performs a search engine search.

Arguments:
--website [value] (Optional) The HTTP address of a website to download an show.
--search [value]  (Optional) A search query to ask a search engine.

Example usage:
Toolbox --search What is life

Toolbox <command> [options]

Commands:
date            Displays a date and time and optionally calculates the difference to another date and time.
convertGuid     Converts a guid.
longestWord     Gets the longest word of a list of words.
fileReplace     Reads text from a file, replaces a text with another text and saves the result to a new file.

Toolbox help
Prints this help screen.

Toolbox help <command>
Prints the help screen for the specified command.
```

The help screen can also be called by providing the "help" command:
```
> Toolbox.exe help
Provides various helpful tools.

Toolbox [--website value] [--search value]

Downloads and shows a website on the console and performs a search engine search.

Arguments:
--website [value] (Optional) The HTTP address of a website to download an show.
--search [value]  (Optional) A search query to ask a search engine.

Example usage:
Toolbox --search What is life

Toolbox <command> [options]

Commands:
date            Displays a date and time and optionally calculates the difference to another date and time.
convertGuid     Converts a guid.
longestWord     Gets the longest word of a list of words.
fileReplace     Reads text from a file, replaces a text with another text and saves the result to a new file.

Toolbox help
Prints this help screen.

Toolbox help <command>
Prints the help screen for the specified command.
```

The help screen for a specific command can be called with the command "help <command>":
```
> Toolbox.exe help date
Provides various helpful tools.

Toolbox date [--date value] [--offset value] [--utc] [--differenceTo value]

Displays a date and time and optionally calculates the difference to another date and time.

Arguments:
--date [value]         (Optional) The date and time to display. If not specified the current system date and time are used.
--offset [value]       (Optional) Offsets the date and time by the specified duration before displaying it. Format is HH:MM:SS.
--utc                  (Optional) Converts the date and time to UTC before displaying it.
--differenceTo [value] (Optional) If specified the difference between the first date (argument --date) and this date is displayed.

Example usage:
Toolbox getDate
```