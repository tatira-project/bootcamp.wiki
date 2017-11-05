# Development Environment Setup

## Source Code Control System
1. git 2.15.0 (windows with git bash) - [Details](https://git-scm.com/)
   1. Initial configuration
   ```
   git config --global user.name "Your Name"
   git config --global user.email your.email@your.email.provider.com
   git config --list
   ```
1. Create SSH key - [Details](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#platform-windows)
   1. Change default id_rsa name to id_rsa_tatira
   1. On step 4, just hit enter for no passphrase
1. Add to be a member of tatira-project (check with Daniel to add SSH public key)
   1. For Daniel - Adding new ssh key  - [Details](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)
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
1. Install Visual Studio Code
Sept 2017 version 1.17.2 - [Details](https://code.visualstudio.com/)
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
   1. Extensions
      * eslint
      * Debugger for Chrome
      * Emacs Keymap (optional)

## Back End Development Tools
1. Install JDK 9
JDK version 9.0.1 - [Details](http://www.oracle.com/technetwork/java/javase/downloads/jdk9-downloads-3848520.html)
1. Install IntelliJ IDEA Community
Jetbrains Toolbox - [Details](https://www.jetbrains.com/toolbox/app/) and install IntelliJ IDEA community version from the toolbox

## Programming Languages
1. Java - [Details](https://go.java/index.html)
1. Kotlin - [Details](https://kotlinlang.org/)
1. Javascript - [Details](https://www.javascript.com/)
1. (python, swift, go, rust, etc.)

## Frameworks/Platforms
1. Spring IO - [Details](https://spring.io/)
1. Vue.js - [Details](https://vuejs.org/)
