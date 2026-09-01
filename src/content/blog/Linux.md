---
title: "Linux笔记"
description: "学习笔记: Linux笔记"
pubDate: "2022-06-20"
---

今天小放一个假，来更新一下学习笔记。刚买了一台服务器（其实是试用期），把这两天写的网站demo放上去了。现在可以通过[公网IP:端口号](http://106.14.116.219:5000/)访问到。

好的，接下来才是正事。为了巩固之前在学校里学得并不是很扎实的Linux指令，这里对所有用到的指令进行记录复习。

```
cd /root/backend/
```
和windows一样
```
unzip demo.zip
```
解压缩
```
scp -r ./demo.zip root@公网ip:/root
```
插一句windows利用ssh传输文件的命令
```
nohup node app.js &
```
在后台挂起脚本，即使终端关闭了也会保持运行
```
ps -aux|grep app.js| grep -v grep
```
查找后台的进程
```
kill 1145
```
终止进程
```
ll
```
查询当前目录下文件及目录的详情

后续还会补充更多相关内容，供我自己忘记的时候参考。

## WSL 中 GitHub SSH 下载很慢

在 WSL 中遇到 `git fetch` / `git pull` / `git clone` GitHub 仓库只有几十 KB/s 时，要先确认仓库到底使用的是 HTTPS 还是 SSH：

```bash
git remote -v
```

如果 remote 类似：

```text
git@github.com:owner/repo.git
```

说明 Git 使用的是 **SSH**。这时即使已经设置：

```bash
export http_proxy=http://127.0.0.1:7897
export https_proxy=http://127.0.0.1:7897
```

也不会让 Git SSH 自动经过 Clash。`http_proxy` / `https_proxy` 主要作用于 HTTP(S) 请求，而 SSH 是另一条连接链路。

### 先让 GitHub SSH 使用 443 端口

编辑 SSH 配置：

```bash
vim ~/.ssh/config
```

加入：

```sshconfig
Host github.com
    HostName ssh.github.com
    User git
    Port 443
```

这样可以避开部分网络环境中对 SSH 默认 22 端口的不友好情况。

但是需要注意：**改成 443 并不等于走了 Clash 代理**。如果 SSH 日志里仍然出现：

```text
Connecting to ssh.github.com [x.x.x.x] port 443.
```

本质上依然是 WSL 直接连接 GitHub。

### 让 SSH 真正经过 Clash

如果 Clash Verge 的 HTTP/Mixed 代理端口是 `7897`，可以通过 `ProxyCommand` 把 SSH 连接交给 Clash。

先安装 netcat：

```bash
sudo apt install netcat-openbsd
```

然后把 `~/.ssh/config` 改为：

```sshconfig
Host github.com
    HostName ssh.github.com
    User git
    Port 443
    ProxyCommand nc -X connect -x 127.0.0.1:7897 %h %p
```

其中：

- `-X connect`：使用 HTTP CONNECT 代理协议
- `-x 127.0.0.1:7897`：指定 Clash 的代理地址
- `%h %p`：由 SSH 自动替换成目标主机和端口，即 `ssh.github.com:443`

此时实际链路变成：

```text
WSL Git
  ↓
SSH
  ↓
127.0.0.1:7897
  ↓
Clash Verge
  ↓
代理节点
  ↓
GitHub
```

### 验证是否真的走代理

执行：

```bash
ssh -vT git@github.com
```

如果日志中出现：

```text
Executing proxy command: exec nc -X connect -x 127.0.0.1:7897 ssh.github.com 443
```

并且认证结果包含：

```text
Authenticated to ssh.github.com (via proxy) using "publickey".
```

就说明 SSH 已经真正经过 Clash，而不是直接连接 GitHub。

GitHub 正常还会返回：

```text
Hi xxx! You've successfully authenticated, but GitHub does not provide shell access.
```

这里的 `Exit status 1` 是正常现象，因为 GitHub SSH 只用于 Git 操作，不提供 shell 登录。

最后重新测试：

```bash
git fetch --progress
```

这次实际排查中，原本 `git fetch` 只有约几十 KB/s；在给 SSH 加上 `ProxyCommand`、让连接真正经过 Clash 后，速度明显提升。

### 一个容易误判的点

SSH debug 日志里可能出现类似：

```text
channel 0: window ... 100000 KiB/s
```

这个数字并不是 Git 实际文件下载速度，不能用它判断 `git fetch` 的真实吞吐。判断速度应该以 `git fetch --progress` 中 `Receiving objects` 的实际速度为准。

因此遇到 GitHub SSH 慢时，排查顺序可以记成：

```text
git remote -v
    ↓
确认 HTTPS / SSH
    ↓
SSH 使用 ssh.github.com:443
    ↓
ProxyCommand 把 SSH 送进 Clash
    ↓
ssh -vT 验证是否出现 via proxy
    ↓
git fetch --progress 测实际速度
```

如果 WSL 无法访问 Windows 上的 `127.0.0.1:7897`，再考虑 WSL 网络模式、Windows 宿主机 IP 和 Clash 的 Allow LAN 设置。