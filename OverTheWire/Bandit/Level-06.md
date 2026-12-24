Bandit Level 06 → 07
1. Objective - The password for the next level is stored somewhere on the server and has all of the following properties:
owned by user bandit7
owned by group bandit6
33 bytes in size
2. Commands Used - ssh, cat, cd, ls, find
3. Methodology - Simply just login in terminal with ssh bandit0"@"bandit.labs.overthewire.org -p 2220 and then when we open the inhere directory we see too many other directories with files in them so best way to tackle in this situation is to use the find the command as we have few properties to look for and so we use find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null.
