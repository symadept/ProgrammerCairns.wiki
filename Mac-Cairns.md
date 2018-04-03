# FAQs
## After changing system password, Sourcetree stopped failing continuously with Authentication errors
Remove the password file, username@STAuth-<stash-domain> from the following locations and restart to prompt the password again.
Mac: ~/Library/Application Support/SourceTree
Windows: C:\Users\USERNAME\AppData\Local\Atlassian\SourceTree