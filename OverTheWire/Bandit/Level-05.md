Bandit Level 05 → 06
1. Objective - The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties:
human-readable
1033 bytes in size
not executable
2. Commands Used - ssh, cat, cd, ls, find
3. Methodology - Simply just login in terminal with ssh bandit0"@"bandit.labs.overthewire.org -p 2220 and then when we open the inhere directory we see too many other directories with files in them so best way to tackle in this situation is to use the find the command as we have few properties to look for and so we use find . -size 1033c ! -executable.
