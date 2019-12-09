Welcome to the hl wiki!

hl is a simple command that colorizes strings with basic terminal colors according to regular expressions.
It can be used to highlight log files, configuration files, output of various commands, and so on. It is also helpful to locate useful informations in a screen full of text.
hl can handle 42 colors.
Thanks to the configuration file .hl.cfg , the syntax of the hl command is considerably simplified.

Man pages displayed by the man command can be colorized using the script hl_man as a pager. For example, you can set the MANPAGER variable like this :
```
$ export MANPAGER='/usr/local/bin/hl_man'
```
then use the man command as usual.