
# Git 知识点

## 命令

### 分支

- 本地分支

  ```
  创建: git branch  branchName  
  重命名: git branch -m newbranchName oldbranchName
  删除: git branch -d branchName
  查询: git branch  
  切换: git checkout branchName
  创建并且切换: git checkout -b branchName
  合并: git merge branchName
  rebase: git rebase branchName (好处是简洁，坏处是一个提交一个提交的合并)
  ```


- 远程分支

  ```
  创建: git remote add <branchname> <url>
  查询: git branch -a (查看全部分支，红色为远程)
  删除: git push origin --delete branchname
  替换 master:git push origin branchname:master -f
  重命名: git remote rename oldbranch newbranch
  ```

  ​

- 本地与远处

  ```
  本地创建远程: git push -u origin branchname:branchname
  远程创建本地: git pull origin branchname:branchname 
  远程创建本地并且切换: git checkout origin/remoteName -b localName
  本地 rebase 远程: git pull --rebase
  ```

### 标签

- 查询标签

  ```
  git tag
  git tag -l 'v1.4.2.*'  搜索某个对应的标签
  ```

- 创建标签

  ```
  - 轻量级的(lightweight）： 轻量级就像指针
  	- 含附注的(annotated)：含附注就像对象:有自身的校验和信息 
  	- 创建轻量级标签
  			git tag v1.4-lw 
  	- 创建附注标签
  			git tag -a v1.4 -m 'my version 1.4' 
  			用 -a (译注:取 annotated 的首字母)指定标签名字 
  			而 -m 选项则指定了对应的标签说明 
  ```

- 上传标签到远程仓库

  ```
  git push --tags
  ```

- 删除标签

  ```
  本地: git push --tags
  远程: git push origin --delete tag <tagname>
  ```

### Rebase

1. 将br2 衍合到 br1 中  `git rebase branchname1 branchname2`
2. 衍合冲突后继续  `git rebase --continue `
3. 停止衍合  `git rebase —abort`	

### 缓存

1. 缓存 `git stash`
2. 获取缓存（最后缓存的信息） `git stash pop`
3. 放弃追踪  `git reset Head` 
4. 放弃修改 ` git checkout ./`
5. 放弃未追踪文件  `git add . && git stash && git stash drop`

### 查看修改
1. 查看未加到追踪的文件变得：`git diff`
2. 查看加到追踪的文件变得：`git diff --cached`
2. 查看某个文件的变得：`git diff fileName`


### 恢复被删除的分支

- 查看所有的操作日志： `git reflog show or git log -g` 
- 利用commit_id 从新建立分支:  ` git br br_name commit_id`

### 修改 .gitignore 文件

```
git rm -r --cached .
git add .
git commit -m ".gitignore is now working"

```

### 清除本地过期资源

```
git fetch --all --prune
```

### Git 全局配置

- https

  ```
  git config --global user.name name	
  git config --global user.email email
  ```

- SSH 
  - [Git 如何配置 SSH](https://git-scm.com/book/zh/v1/%E6%9C%8D%E5%8A%A1%E5%99%A8%E4%B8%8A%E7%9A%84-Git-%E7%94%9F%E6%88%90-SSH-%E5%85%AC%E9%92%A5)

  ​

### 问题

- 使用账号登录时，会出现文件过大上传不了的情况。使用 ssh 登录优于用账号登录。
- 获取 git 忽略文件 $ curl -o .gitignore https://www.gitignore.io/api/swift
- [Git 相关书本](https://git-scm.com/book/zh/v2/%E8%B5%B7%E6%AD%A5-%E5%85%B3%E4%BA%8E%E7%89%88%E6%9C%AC%E6%8E%A7%E5%88%B6)

  ​