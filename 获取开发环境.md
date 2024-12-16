## 2 克隆仓库

    请确保您的电脑网络通畅，并尝试在该网页中注册账户<https://github.com/signup?source=login>

### 2.1 fork仓库

    登录上您的账户，索引到改页面，点击仓库右上角的fork按钮，按照指引点击确认。

    https://github.com/RVCK-Project/rvck-olk

### 2.2 配置ssh key

    索引到以下页面配置按照指引添加ssh key

    https://github.com/settings/keys

    生成ssh key的命令如下

    ssh-keygen -t ed25519 -C "github SSH Key"

    然后

    cat ~/.ssh/id_ed25519.pub

    将终端输出粘贴到指引页面对应的位置，保存

### 2.3 拉取仓库

    现在，您已经具备仓库拉取的条件。请返回您的github主页，在左边的索引栏找到您刚才fork的rvck-olk仓库，点击进入。

#### 2.3.1 获取仓库地址

    点开右上角的绿色code按钮，点击ssh选项，复制仓库地址。

#### 2.3.2 拉取仓库

    回到终端，执行

    git clone <刚才复制的仓库地址>

    请确保您的电脑不会休眠。