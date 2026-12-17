---
name: lab-server
description: 从本机 WSL 连接实验室 Windows 开发机（别名 `ssh dev`）：免密登录、在远端执行 cmd/PowerShell 命令、scp/tar 传文件、让长任务在断开后继续跑、连不上时的排查。凡是要"连服务器/开发机"、在服务器上跑任务或传数据时使用。
---

# 实验室 Windows 开发机接入手册

本机（WSL2，NAT 模式）→ 实验室 Windows 开发机。以下做法均逐项实测过。

## 使用前先填占位符

本文件是脱敏版，尖括号里的值换成自己的：

| 占位符 | 含义 |
|---|---|
| `<SERVER_IP>` | 服务器 IP |
| `<HOSTNAME>` | 服务器主机名 |
| `<USER>` | 服务器上的 Windows 用户名 |
| `<ANACONDA>` | 服务器上 Anaconda 安装目录，如 `E:\xxx\Anaconda` |
| `<CONDA_ENVS>` | 服务器上 conda 环境目录，如 `E:\conda_envs` |
| `<OLD_REPO>` | 服务器上已有、不能覆盖的旧仓库 |
| `<WORKDIR>` | 新实验的工作目录，如 `E:\work\exp1` |
| `<IFACE>` / `<GATEWAY>` | 本机 Windows 当前网卡名 / IPv4 默认网关 |
| `<WSL_PROXY>` | WSL 访问外网用的代理（Windows 主机 IP:端口） |

`~/.ssh/config` 示例见仓库 README。

## 基本信息

| 项 | 值 |
|---|---|
| 别名 | `ssh dev`（`~/.ssh/config`，User `<USER>`，`~/.ssh/id_ed25519`，免密） |
| IP | `<SERVER_IP>`（⚠️同网段可能有地址相近的无关设备，抄 IP 时核对清楚） |
| 系统 | Windows 10，主机名 `<HOSTNAME>`，用户 `<hostname>\<user>`，**非管理员** |
| sshd | OpenSSH_for_Windows_8.1，默认 shell 是 **cmd**，登录后在 `C:\Users\<USER>` |
| CPU | 核数用 `[Environment]::ProcessorCount` 查；内存查不到（非管理员访问 CIM/WMI 会报"拒绝访问"） |
| 磁盘 | 各盘剩余空间差别很大，写大文件前先查（命令见下） |
| 工具 | Anaconda `<ANACONDA>`；conda 环境在 `<CONDA_ENVS>\`；git；scp；`C:\Windows\System32\tar.exe`；wsl.exe 有但**没装发行版**；**没有 rsync**；没有 nvidia-smi |
| 旧仓库 | `<OLD_REPO>`（版本可能与本机不同，不要往里覆盖） |

## 第一步：预检

```bash
ssh -o BatchMode=yes -o ConnectTimeout=10 dev "hostname & whoami"
# 期望输出：<HOSTNAME> / <hostname>\<user>
```

通过就直接干活。不通时按「排查」一节处理，**不要猜测**。

## 执行远端命令

- 远端是 cmd：用 `&` 串联命令，`%VAR%` 取变量，路径用反斜杠。
- 输出含中文时是 GBK 编码，统一在本地加管道：`| iconv -f gbk -t utf-8 | tr -d '\r'`。
- **不要把中文参数传到远端**（如 `findstr "可用字节"`），会变成乱码导致命令报错；需要过滤就在本地 grep。
- 复杂逻辑用 PowerShell，并注意本地 bash 里的 `$` 要转义成 `\$`：
  ```bash
  ssh dev "powershell -NoProfile -Command \"[System.IO.DriveInfo]::GetDrives() | ? IsReady | % { '{0} free {1:N0} GB' -f \$_.Name, (\$_.AvailableFreeSpace/1GB) }\""
  ```
- 非管理员限制：`wmic`、`Get-CimInstance` 会被拒绝；核数用 `[Environment]::ProcessorCount`，磁盘用 `System.IO.DriveInfo`。
- conda：`ssh dev "call <ANACONDA>\condabin\conda.bat activate <env> && python ..."`；也可以直接写环境里的 python 绝对路径，如 `<CONDA_ENVS>\<env>\python.exe`。

## 传文件

```bash
# 单个文件。远端路径相对 C:\Users\<USER>；写盘符用 E:/... 或 /E:/...（两种都行）
scp local.file dev:E:/work/exp1/
scp dev:E:/work/exp1/out.parquet ./

# 整个目录（没有 rsync，用 tar 管道）。⚠️远端必须写全 C:\Windows\System32\tar.exe：
# PATH 里排在前面的是 GAMS 自带的 GNU tar，它会把 "E:/" 当成远程主机而报错
tar czf - -C /本地/父目录 目录名 | ssh dev "C:\Windows\System32\tar.exe xzf - -C E:/work/exp1"
ssh dev "C:\Windows\System32\tar.exe czf - -C E:/work/exp1 目录名" | tar xzf - -C /本地/目标
```

## 长任务：断开后继续跑（已实测）

Windows OpenSSH 的行为：
- 远端命令**正常结束**时，sshd 会杀掉它派生的所有子进程。所以 `start /b ...` 和 `powershell Start-Process ...` 都会在 ssh 返回的那一刻被杀，**不能用**。
- 客户端**中途断开**时，正在运行的远端前台命令**不会被杀**，会一直跑完。

所以启动长任务的写法是：前台启动、所有输出重定向到服务器上的日志文件，然后在本地主动掐断客户端：

```bash
timeout 15 ssh -o BatchMode=yes dev "cmd /c \"cd /d <WORKDIR> && <CONDA_ENVS>\<env>\python.exe run_queue.py --workers 10 --cores-per-job 4 > logs\run_queue_stdout.log 2>&1\"" </dev/null
# 退出码 124 = 被 timeout 掐断，属于正常现象，说明任务已经脱离客户端继续运行
```
（`run_queue.py` 只是示例，代表任意可续跑的任务脚本。）

- 输出**必须**重定向到文件；客户端断开后，往 stdout 写东西可能失败。
- 查看进度：`ssh dev "powershell -NoProfile -Command \"Get-Content <WORKDIR>\logs\run_queue_stdout.log -Tail 20\""`
- 查看进程：`ssh dev "tasklist /fi \"imagename eq python.exe\""`；停止任务：`ssh dev "taskkill /PID <pid> /T /F"`
- 服务器重启后任务会丢。可续跑的队列重跑同一条命令即可。
- 实测范围：用 60 秒的计数脚本验证过两次。多小时的任务要定期看一下日志确认还在跑。

## 排查（预检不通时按顺序检查）

1. **代理软件的 TUN 模式截流量**：Windows 上的 v2rayN（sing-box）开 TUN 时会接管所有 TCP，连不存在的地址都显示"端口开放"，ping 也返回假的 1ms 回包。检测方法：
   ```bash
   timeout 4 nc -z -w 3 203.0.113.9 22 && echo "TUN 正在截流量"
   ```
   把路由模式设成让国内/内网地址直连（v2rayN 的「绕过大陆」），TUN 开着也能直连服务器。如果仍然不通，请用户确认路由模式，或者临时关掉 TUN。WSL 访问外网靠 `http_proxy=<WSL_PROXY>`，跟 TUN 无关，关掉 TUN 不会断网。

   **补充：给服务器 IP 加一条绕过 TUN 的主机路由（实测可用）。** 路由模式设对了仍连不上（`Connection timed out during banner exchange`）、又不想关 TUN 时，请用户在 **Windows 管理员 PowerShell**（不是 WSL）里运行：
   ```powershell
   New-NetRoute -DestinationPrefix "<SERVER_IP>/32" -InterfaceAlias "<IFACE>" -NextHop "<GATEWAY>" -RouteMetric 1 -PolicyStore ActiveStore
   ```
   - 网卡名和网关换了网络（有线/别的 Wi-Fi）就会变，先在 PowerShell 里用 `Get-NetIPConfiguration` 查当前接口名和 IPv4DefaultGateway。
   - `-PolicyStore ActiveStore` 是临时路由，Windows 重启后失效，适合先验证。
   - 加完后在 WSL 测试：`ssh -o BatchMode=yes -o ConnectTimeout=10 dev "hostname & whoami"`，应显示 `<HOSTNAME>` 和 `<hostname>\<user>`。
   - 撤销（管理员 PowerShell）：
     ```powershell
     Remove-NetRoute -DestinationPrefix "<SERVER_IP>/32" -InterfaceAlias "<IFACE>" -NextHop "<GATEWAY>" -PolicyStore ActiveStore -Confirm:$false
     ```
   - 这一步要管理员权限，只能请用户在 Windows 上执行，不要试图从 WSL 代办。
2. **服务器 IP 变了**：请用户在服务器上运行 `ipconfig | findstr IPv4`，把新 IP 改进 `~/.ssh/config` 的 `HostName`。
3. **公钥被拒**（`Permission denied (publickey,...)`）：如果用户目录 `C:\Users\<USER>` 给了别的用户完全控制权限，`authorized_keys` 继承了这个权限，sshd 就会拒绝公钥。重写过 `authorized_keys` 后，必须重新收紧这个文件的权限（只改这一个文件，不要动用户目录）：
   ```
   icacls %USERPROFILE%\.ssh\authorized_keys /inheritance:r /grant:r *S-1-5-18:F *S-1-5-32-544:F %USERNAME%:F
   ```
   `<USER>` 不是管理员，所以公钥放在 `C:\Users\<USER>\.ssh\authorized_keys`，不是 `administrators_authorized_keys`。
4. **免密彻底失效，需要用密码登录一次**：**向用户索要密码，不要写进任何文件、配置或记忆。** Bash 工具没有 tty，可以用一次性 askpass 脚本（OpenSSH 8.2 不支持 `SSH_ASKPASS_REQUIRE`，必须配合 `setsid` 和 `DISPLAY`）：
   ```bash
   AP=<scratchpad>/askpass.sh; umask 077; printf '#!/bin/sh\necho <密码>\n' > $AP; chmod 700 $AP
   DISPLAY=none SSH_ASKPASS=$AP setsid -w ssh -o PubkeyAuthentication=no -o NumberOfPasswordPrompts=1 <USER>@<SERVER_IP> "<命令>" </dev/null
   rm -f $AP   # 用完立即删除
   ```

## 不要做

- 不要改用户目录或其他文件的权限，也不要尝试提权，`<USER>` 本来就不是管理员。
- 不要往旧仓库 `<OLD_REPO>` 里解包或覆盖；新实验另建目录。
- 不要往剩余空间小的盘写大文件，写之前先查磁盘。

## 相关

- 求解器许可（如 Gurobi 的 named-user 许可）通常绑定本机 HOSTID，换到服务器上不能用。服务器要有自己的许可，否则只能换开源求解器（如 HiGHS）。
