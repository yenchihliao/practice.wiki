# Branching and remote controlling

[here](https://git-scm.com/book/zh-tw/v1/Git-分支-何謂分支) shows details of git branch

---

[here](https://ihower.tw/blog/archives/3843) shows the difference between 

    git pull
    git pull --rebase

as [shown](https://github.com/yenchihliao/practice/network) in network graph 

* point "2fc2164" is the result of git pull 
* point "2ec0de2" is the result of git pull --rebase 

---

following code create new branch and switch to it

    git checkout -b
 
which equals to

* git branch
* git checkout

---

showing all the branch both on local and remote device

    git branch -a/--all

---

when trying to reverse a change that already push on GitHub

    git log/reflog
    git reset [last correct commitment]
    git push -f

---

delete a branch 

    git branch -d <branch name>
    git push origin -d <branch name>