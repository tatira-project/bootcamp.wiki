# Development Environment Setup

## Source Code Control System
1. git 2.15.0 (windows with git bash) - [Details](https://git-scm.com/)
   1. Initial configuration
   ```
   git config --global user.name "Your Name"
   git config --global user.email your.email@your.email.provider.com
   git config --list
   ```
   1. Update ~/.gitconfig (optional)
   
   After the generated [user], append the following sections:
   ```
    [user]
        name = Your Name
        email = your.email@your.email.provider.com
    [core]
        longpaths = true
    [push]
        default = tracking
    [branch]
        autosetuprebase = always
    [alias]
        log-s = log -15 --pretty=format:'%h %cd | %s%d [%an]' --date=short
        co = checkout
        br = branch
        ci = commit
        st = status
        last = log -1 HEAD
        unstage = reset HEAD --   
   ```
1. Create SSH key - [Details](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#platform-windows)
   1. Change default id_rsa name to id_rsa_tatira
   1. On step 4, just hit enter for no passphrase
1. Add to be a member of tatira-project (check with the project lead to add your SSH public key)
   1. For project lead - Adding new ssh key  - [Details](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)
1. Create ~/.ssh/config file
   ```
   Host tatira
      HostName github.com
      PreferredAuthentications publickey
      User git
      IdentityFile ~/.ssh/id_rsa_tatira
   ```
1. Test your git connection: ssh -T git@tatira
1. Once you are the member of tatira-project, you can pull the wiki repo to play with:
```
   git clone git@tatira:tatira-project/bootcamp.wiki.git
```
## Front End Development Tools
1. Install nodejs
node v8.9.02 npm 5.5.1 - [Details](https://nodejs.org/en/)
1. Install Visual Studio Code version 1.18.0 - [Details](https://code.visualstudio.com/)
   1. Settings: Code -> Preferences - > User Settings
   ```
   // Place your settings in this settings.json to overwrite the default settings
   {
       "editor.detectIndentation": false,
       "editor.tabSize": 4,
       "editor.insertSpaces": true,
       "files.exclude": {
           "**/.vscode": true,
           "**/.git": true,
           "**/.png": true
       },
       "files.watcherExclude": {
           "**/bower_components/**": true,
           "**/node_modules/**": true
       }
   }
   ```
   1. Install extensions
      * eslint
      * Debugger for Chrome
      * Emacs Keymap (optional)

## Back End Development Tools
1. Install Java JRE version 9.0.1 - [Details](http://www.oracle.com/technetwork/java/javase/downloads/jre9-downloads-3848532.html)
1. Install Java JDK version 9.0.1 - [Details](http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html)
    1. Download the JDK (e.g. jdk-9.0.1_windows-x64_bin.exe) from the link above
    1. Create C:/Users/<your_user_name_here>/dev/bin directory
    1. From a command prompt:
    ```
    jdk-9.0.1_windows-x64_bin.exe /s ADDLOCAL="ToolsFeature" /INSTALLDIRPUBJRE=Users/<your_user_name_here>/dev/bin/jdk-9.0.1
    ```
    1. From an admin command prompt:
        1. cd ~/dev/bin
        1. mklink /D jdk jdk-9.0.1
        1. rundll32 sysdm.cpl,EditEnvironmentVariables
        1. add ~/dev/bin/jdk/bin to user's environment variable PATH

1. Install IntelliJ IDEA Community
Jetbrains Toolbox - [Details](https://www.jetbrains.com/toolbox/app/) and install IntelliJ IDEA community version 2017.2.5 from the toolbox

## Programming Languages
1. Java - [Details](https://go.java/index.html)
1. Kotlin - [Details](https://kotlinlang.org/)
1. Javascript - [Details](https://www.javascript.com/)
1. (python, swift, go, rust, etc.)

## Frameworks/Platforms
1. Spring IO - [Details](https://spring.io/)
1. Vue.js - [Details](https://vuejs.org/)

## When you are ready ...
1. Check out bootcamp directory
   ```
   git clone git@tatira:tatira-project/bootcamp.git
   ```
