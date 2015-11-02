## ssh keys

    ssh-keygen -t rsa -C "hoge@example.com"
    pbcopy < ~/.ssh/id_rsa.pub
    -> github > setting > ssh に設定

## command

### git config
    git config --global user.name redcoke
    git config --global user.email hoge@example.com

    git config --list
    -> .gitのあるディレクトリで実行しないと固有の情報は見れない

### git init

    $ mkdir ~/git/test
    $ cd ~/git/test
    $ git init
    Initialized empty Git repository in ~/git/test/.git/

### git clone

    $ git clone https://github.com/redcoke/sandbox.git

### git checkout

    $ git checkout master
    
    ->ブランチとの切り替えを行うときに使う。

### git pull

    $ git pull
    remote: Counting objects: 3, done.
    remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
    Unpacking objects: 100% (3/3), done.
    From https://github.com/redcoke/sandbox
       3b19903..fb42117  master     -> origin/master
    Auto-merging README.md
    CONFLICT (content): Merge conflict in README.md
    Automatic merge failed; fix conflicts and then commit the result.
    ->サーバ上とローカルで競合してたときにはこんなのがでた。

### git add

    $ git add newText.md

間違えてaddしたものを消す

    $ git rm --cached -f foo.
### git commit

    $ git commit README.md 
    [master 77acaf4] commit
    1 file changed, 2 insertions(+)

    cannot do a partial commit during a merge.
    -> git -i を使ったら回避できた。

### git push

    $ git push

### git log

    $ git log --graph --oneline
    * 20ba2d3 new
    *   2459d6a Merge branch 'master' of https://github.com/redcoke/sandbox
    |\  
    | * fb42117 Update README.md
    * | 77acaf4 commit
    |/  
    * 3b19903 Initial commit

## git branch

    $ git branch bra
    $ git branch
      bra
    * master
    -> * は現在のローカル上にあるブランチ

    $ git branch -d bra
    Deleted branch bra (was 775ac70).

### git remote

    $ git remote
    origin

    $ git remote -v
    origin	https://github.com/redcoke/sandbox.git (fetch)
    origin	https://github.com/redcoke/sandbox.git (push)

    $ git remote show origin
    * remote origin
      Fetch URL: https://github.com/redcoke/sandbox.git
      Push  URL: https://github.com/redcoke/sandbox.git
      HEAD branch: master
      Remote branch:
        master tracked
      Local branch configured for 'git pull':
        master merges with remote master
      Local ref configured for 'git push':
        master pushes to master (up to date)

### git fetch


# そのた

## あとで調べる

* [ ] stash
    * stashとは、ファイルの変更内容を一時的に記録しておく領域


## 参考資料

* サルでもわかるGit入門
    * http://www.backlog.jp/git-guide/

* 2.5 Git の基本 - リモートでの作業
    * https://git-scm.com/book/ja/v1/Git-%E3%81%AE%E5%9F%BA%E6%9C%AC-%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AE%E4%BD%9C%E6%A5%AD
* pull request
    * http://postd.cc/a-better-pull-request/


## memo
    $ git
    The most commonly used git commands are:
    add        Add file contents to the index
    bisect     Find by binary search the change that introduced a bug
    branch     List, create, or delete branches
    checkout   Checkout a branch or paths to the working tree
    clone      Clone a repository into a new directory
    commit     Record changes to the repository
    diff       Show changes between commits, commit and working tree, etc
    fetch      Download objects and refs from another repository
    grep       Print lines matching a pattern
    init       Create an empty Git repository or reinitialize an existing one
    log        Show commit logs
    merge      Join two or more development histories together
    mv         Move or rename a file, a directory, or a symlink
    pull       Fetch from and merge with another repository or a local branch
    push       Update remote refs along with associated objects
    rebase     Forward-port local commits to the updated upstream head
    reset      Reset current HEAD to the specified state
    rm         Remove files from the working tree and from the index
    show       Show various types of objects
    status     Show the working tree status
    tag        Create, list, delete or verify a tag object signed with GPG
