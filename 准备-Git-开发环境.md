## 1 前置条件

在开始之前，您需要具备一台 linux 桌面计算机，并能独立完成内核的编译、更换、制作 initrd、更新 grub 的能力

## 2 贡献者邮箱配置

因为我们需要登记您的贡献，所以需要您先配置一下邮箱和署名。

### 2.1 安装 git

请打开终端，进行git邮箱配置，首先您需要先安装 git。

```
     sudo apt install git # deb系
     sudo dnf install git # rpm系
```

篇幅有限，如果您使用了其它发行版，请按照您日常的安装软件的命令安装 git。

### 2.2 配置邮箱

参考以下命令配置邮箱，将引号中的字段替换为自己的信息 (示例)

```
     git config user.name "Yanteng Si"
     git config user.email "si.yanteng@linux.dev"
```

请谨慎选择署名和邮箱。如果您是全职开发者，建议使用公司邮箱，否则建议使用个人长期邮箱。
