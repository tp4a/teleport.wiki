# 安装部署Teleport

**注：从2.1.x开始，Teleport服务端的安装/部署/升级进行了大幅度改进，本文针对2.1.x及以上版本进行说明。**

Teleport的安装部署非常简单，只需一分钟就可以完成。您需要先[下载二进制安装包](http://teleport.eomsoft.net/download)。

## 安装

### Windows

Teleport支持下列Windows平台的部署_（如果您在其它Windows平台上部署通过，请告知我们）_：

- Windows Server 2008 及以上版本
- Windows 7 及以上版本

将下载的安装包解压缩到临时目录下，得到`teleport-server-windows-x86-x.y.z.t`这样的目录，其中有一个批处理脚本文件`setup.bat`。打开资源管理器到此目录下，在`setup.bat`文件上单击鼠标右键，选择**`以管理员身份运行`**，即可开始安装。

安装时需要指定安装路径，您可以使用默认的`系统盘/teleport-server`目录（直接回车即可），也可以指定别的路径，请请注意**路径中不要含有中文字符或空格**，以避免出现不可预知的错误。因为在Windows平台，录像回放文件位于安装路径下，会消耗较大的存储空间，建议您将其安装到具有较大剩余空间的分区上。当然，也可以在安装完成后[配置录像回放文件的存储路径](deployment-config#replay)。

![install-windows](images/install-windows.png)

![install-windows-service](images/install-windows-service.png)

仅需几秒钟，安装就完成了，跳板核心服务和WEB服务均已自动启动。此时您可以访问`http://teleport服务器IP:7190/`来进行初始化设置。

### Linux

Teleport支持下列Linux平台的部署_（如果您在其它Linux平台上部署通过，请告知我们）_：

- Ubuntu 14.04 64位 及以上版本
- CentOS 6.2 64位 及以上版本
- Debian 6.0 64位 及以上版本
- Redhat 6.2 64位 及以上版本

将下载的安装包解压缩到临时目录下，得到`teleport-server-windows-x86-x.y.z.t`这样的目录，其中有一个shell脚本文件`setup.sh`。请**以root身份执行此脚本**，即可开始安装。

同Windows平台一样，安装时需要指定安装路径，可以使用默认的安装路径`/usr/local/teleport`（直接回车即可），也可以指定别的路径，请注意**路径中不要含有中文字符或空格**，以避免出现不可预知的错误。

因为在Linux平台上，默认的录像回放文件位于`/var/lib/teleport`目录下，不会占用`/usr`的空间，因此建议安装路径直接使用默认设定。

![install-linux](images/install-linux.png)

仅需几秒钟，安装就完成了，跳板核心服务和WEB服务均已自动启动。此时您可以访问`http://teleport服务器IP:7190/`来进行初始化设置。

## 初始化

初次安装完成后，可以访问 `http://teleport服务器IP:7190/`进行初始化设置。

**注意：初始化设置时，管理员登录账号：`admin`，密码：`admin`。**初始化完成后，请立即修改管理员密码！

初始化完成后，刷新页面即可进入teleport的主界面。