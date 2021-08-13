# Git
Working the wiki locally I first copied the clone repo on the wiki page. I figured this was going to be a problem seeing as the clone link is https and github uses ssh now. Sure enough, after a few pushes I get the error. So here is how to change the remote origin from https to ssh. If having trouble remember that you can use 
```
git help
```
Link for this procedure. [change-remote-origin]('https://devconnected.com/how-to-change-git-remote-origin/')

First you should use 
```
git remote -v
```
and review the return. If you get a link to https like: 
```
https://github.com/<git-user>/<repo-name>.wiki.git
```
Then you need to change it to ssh like this: 
```
git remote ser-url origin git@github.com:<git-user>/<repo-name>.wiki.git
```
