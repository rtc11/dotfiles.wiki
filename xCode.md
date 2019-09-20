## Command Line Tools
```xcode-select --install```

## Git
Run `git status` to get installation suggestion.

## Homebrew
After command line tools is installed, try this oneliner to install Homebrew.
```/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"```

## Java
Install latest version with `brew cask install java`
Install custom version with `brew cask install homebrew/cask-versions/java11`
### Change between java versions
Add to `.bashrc` or `.profile` or `.bash_profile`. 
```
export JAVA_11_HOME=$(/usr/libexec/java_home -v 11)
export JAVA_12_HOME=$(/usr/libexec/java_home -v 12)
alias java11='export JAVA_HOME=$JAVA_11_HOME'
alias java12='export JAVA_HOME=$JAVA_12_HOME'
# default version
java11
```
Reload `.bashrc` by running `source .bashrc`.

