@(SwifterTips)[github,git,config]
how to config github
----

When you connect to a GitHub repository from Git, you'll need to authenticate with GitHub using either HTTPS or SSH.

#####Connecting over HTTPS (recommended)

If you clone with HTTPS, you can cache your GitHub password in Git using a credential helper.

#####Connecting over SSH

If you clone with SSH, you must generate SSH keys on each computer you use to push or pull from GitHub.

1. 
```
git config --global user.name 'zeffon'
git config --global user.email 'zephoony#gmail.com'
git config --global
```
2.
```
ssh-keygen -t rsa -C "zephoony#gmail.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub | pbcopy
```
3.
(1) add the new respository 
(2) add ssh key in the `SSH keys` of your github `settings`
title: write in your own
content:`ssh-rsa` ,which we can get in this command line `cat ~/.ssh/id_rsa.pub | pbcopy` 
```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC/oZto3mup1SOf3qKUfC8MKodNyWHJj4fVyt6yweeY+2AQ1foKvYMT9BINWyNerChHoPpW/ui/L9j24pRg16xvIml4KwbiixiLgRM9WyzyQZ62x2bP6cr5n1kk0oo6/4WNq/fEA91tqN6qgGTkoeqUjJDL534EujPmZYHqD2hDF7sY/q2RbUb2vKN4O9lWOcgIAIx9vTg+vLUKeeRLTogzJ6NzIhWszI+FhaIDVFBluT17GKU/62zqOpFfSDYn7aO+r9hKLXhrwOpQDW5NtyeO219D+Tj/aoIpTmMYmuhPJg20cfTtTwAFdFs1I3RPQBCO41KRyr4LcjUAlaJ9pmBd zephoony#gmail.com
```
4.
connect the github
```
ssh -T git@github.com
git remote -v
```

5.
建新的git仓库
```
$ mkdir git_repo
$ cd git_repo
$ git init
$ echo "test" > README.mkd
$ git add README.mkd
$ git commit -m "add README.mkd file"
$ git remote add origin git@github.com:username/test.git
$ git push -u origin master
```
使用已存在的git仓库
```
$ cd git_repo
$ git remote add origin git@github.com:username/test.git
$ git push -u origin master
```


---
参考链接
>1.[how-to-configure-git-github-on-your-mac](http://code.tutsplus.com/tutorials/how-to-configure-git-github-on-your-mac--cms-22821)
>2.[Customizing-Git-Git-Configuration](https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration)
>3.[git的相关配置](https://github.com/chenzhiwei/linux/tree/master/git)
>4.[Generating a new SSH key and adding it to the ssh-agent](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)
>5.[github help](https://help.github.com)