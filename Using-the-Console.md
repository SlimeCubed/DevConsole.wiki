## Opening the console
The console can be opened by pressing backtick (`` ` ``). Most of the time this is on the same key as the tilde (`~`). Afterwards, it may be closed by pressing the same key or escape.

## Typing and running commands
Commands in the console are split into arguments separated by whitespace. The first argument is the name, but the rest change meaning based on the command. If you need an argument to contain whitespace, it may be surrounded in double quotes (`"`). If you need quotes inside of a quote, they may be escaped with a backslash before them (e.g. `"abc \" 123"`). Backslashes may be escaped in the same way.

Some keys have special functions:
* Enter - Run the current command
* Backspace - Delete the last character entered
* Ctrl+Backspace - Delete the last word entered
* Tab - Autocomplete the current argument
* Up Arrow/Down Arrow - Cycle through autocompletion options
* Ctrl+Up Arrow/Down Arrow - Cycle through previously input commands
* Ctrl+V - Paste clipboard text into the console

## Running commands on startup
Some commands, such as `alias` or `bind`, may be convenient to run immediately upon startup. To do this, create a file called `devConsoleStartup.txt` in the `Rain World` folder. This file will be read shortly after the game starts and is executed line-by-line. Blank lines or lines starting with `//` will be ignored, so they may be used for formatting.