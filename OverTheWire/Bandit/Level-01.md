Bandit Level 01 → 02
1. Objective - The password for the next level is stored in a file called - located in the home directory
2. Commands Used - ssh, cat
3. Methodology - Simply just login in terminal with ssh bandit0"@"bandit.labs.overthewire.org -p 2220 and then using the cat command but this time the file name is - so we need to make Sure that we are not feeding cat - that doesn't work on terminal instead we use cat ./-.
