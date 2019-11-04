### 常用 git 命令
参考： https://backlog.com/git-tutorial/cn/intro/intro1_1.html

1. branch
* git branch
* git branch -a
* git branch -d
* git branch <branch-name> // create branch from current branch
* git checkout <branch-name> // switch branch
* git pull <remote host name> <remote branch name:local branch name>  // first git pull a remote branch
* git merge <branch1> // merge branch1 to to current branch
* gir rebase <branch1> // rebase current branch into branch1

2. reset
* git reset <commid-id> // 重置HEAD到 commid-id
* git reset <file> // undo 'git add' befor commit
* git reset --mixed
* git reset --soft
* git reset --hard

* git cherry-pick <commit-id> // pick content of commid-id into current branch

### HEAD
* https://stackoverflow.com/questions/2304087/what-is-head-in-git
* https://juejin.im/entry/59a38c5d6fb9a0248e5cc884

### 仓库迁移
背景：vxrail-client 仓库地址从wmware gitlab 迁移到 Enterprise github
1. Generate ssh key
```
ssh-keygen // enter the file name, usually is the ~/.ssh/id_rsa_xxx
```
![Screen Shot 2019-11-04 at 2 19 10 PM](https://user-images.githubusercontent.com/5980042/68102689-c28a9d80-ff0e-11e9-804c-323d1863a9b3.png)

2. Add public ssh key to github
```
cat ~/.ssh/.id_rsa_emc_github  
```
then copy the content to the ssh key in github (settings - SSH and GPG keys) of the project  vxrail/vxrail-client

3. config the accessed user.email
```
git config user.name Ella.Xin@dell.com
```

4. Migration
```
// Update the remote URL in your workspace
git remote set-url origin@eos2git.cec.lab.emc.com:vxrail/vxrail-client.git
```
