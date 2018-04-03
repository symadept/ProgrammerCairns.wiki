# FAQs
## After changing system password, Sourcetree stopped failing continuously with Authentication errors
### Error Details on 4/3/2018, Mac 10.12.6 (16G1212), SourceTree V2.7.1(159)
fatal: Authentication failed for 'https://\<username>@\<stash-domain>/<repo-path>/'
### Solution
Remove the password file, \<username>@STAuth-\<stash-domain> from the following locations and restart to prompt the password again.
* Mac: ~/Library/Application Support/SourceTree
* Windows: C:\Users\USERNAME\AppData\Local\Atlassian\SourceTree