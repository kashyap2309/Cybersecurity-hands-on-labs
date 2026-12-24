Bandit Level 02 → 03
1. Objective - The password for the next level is stored in a file called --spaces in this filename-- located in the home directory
2. Commands Used - ssh, cat
3. Methodology - Simply just login in terminal with ssh bandit0"@"bandit.labs.overthewire.org -p 2220 and then when we use the cat command we need to be aware that terminal usually takes space as a separator so the file name here becomes 4 different files to avoid that we feed the cat in "" and since we have -- in the title we also add ./ so it goes like cat "./--spaces in this filename--".
