If you use the Bash shell, `GIT` comes with a nice auto-completion script you can enable.

In bash in Mac OS X, you can use [TAB] to autocomplete file paths.

First get the `git-completion.bash` script [view it here](https://github.com/git/git/blob/master/contrib/completion/git-completion.bash) and put it in your home directory:  
```
curl https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash -o ~/.git-completion.bash
```
Next, add the following lines to your `.bash_profile`. This tells bash to execute the `git` autocomplete script if it exists.  

Now open a new shell, cd into a git repo, and start typing a git command. You should find that [TAB] now autocompletes git commands and git branch names.  

For example, if you type `git` then add a space and hit [TAB], you’ll get a readout like this, which lists all available git commands:

![Git Commands Images is missing..!](https://github.com/kbab6aoo/HowToArticles/blob/master/images/gitcmdimage.png)