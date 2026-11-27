
### Scoop 配置

Scoop 基于 powershell 运行，需要解除脚本执行限制
```bash
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

管理员运行下面代码安装 scoop 并设置应用目录
```bash
# 安装 scoop
irm https://mirror.ghproxy.com/https://raw.githubusercontent.com/duzyn/scoop-cn/master/install.ps1 | iex
# 配置环境变量，改 scoop 位置
$env:SCOOP='C:/App'
[Environment]::SetEnvironmentVariable('SCOOP', $env:SCOOP, 'User')
$env:SCOOP_GLOBAL='C:/AppGlobal'
[Environment]::SetEnvironmentVariable('SCOOP_GLOBAL', $env:SCOOP_GLOBAL, 'Machine')
# 卸载旧 scoop 和其环境变量
$oldShim = Join-Path $env:USERPROFILE "scoop\shims"
$pathItems = [Environment]::GetEnvironmentVariable("PATH", "User") -split ';' | Where-Object { $_ -ne $oldShim }
[Environment]::SetEnvironmentVariable("PATH", $pathItems -join ';', "User")
$oldDir = Join-Path $env:USERPROFILE "scoop"
if (Test-Path $oldDir) { Remove-Item -Recurse -Force $oldDir }
```

> [!NOTE]
> 如果 Scoop 安装失败，则尝试官方下载
> ```bash
> iwr -useb get.scoop.sh | iex
> ```

**配置国内镜像+软件源：**
```bash
scoop bucket rm main
scoop bucket rm extras
scoop bucket rm versions

# 南大源
scoop bucket add main https://mirror.nju.edu.cn/git/scoop-main.git
scoop bucket add extras https://mirror.nju.edu.cn/git/scoop-extras.git
scoop bucket add versions https://mirror.nju.edu.cn/git/scoop-versions.git
# 中文软件仓库
## Dorado 偏向开发纯净，兼容好
scoop bucket add dorado https://gitee.com/scoop-bucket/dorado.git
## ScoopCN 适合普通用户，更全
scoop bucket add scoopcn https://gitee.com/scoop-installer/scoopcn.git

scoop update
scoop bucket list
```

**Aria2 多线程下载：**
```bash
scoop uninstall aria2 --purge
scoop cache rm aria2
scoop install https://mir.nju.edu.cn/git/scoop-extras/raw/master/bucket/aria2.json

# 启用
scoop config aria2-enabled true
# 参数设置
scoop config aria2-retry-wait 2  
scoop config aria2-split 5  
scoop config aria2-max-connection-per-server 5  
scoop config aria2-min-split-size 4M
```

**git 同步软件源：**
```bash
scoop uninstall git --purge
scoop cache rm git

git config --global http.https://github.com.proxy http://127.0.0.1:7897
git config --global https.https://github.com.proxy http://127.0.0.1:7897
```

> [!NOTE]
> 若 Aria2 无法安装可关闭
> ```bash
> scoop config aria2-enabled false
> ```

**配置全局 Github 代理：**
```bash
scoop config proxy https://mirror.nju.edu.cn/github-proxy/
# 备用
scoop config proxy https://mirror.ghproxy.com/
# 都不行改用本地代理
scoop config proxy 127.0.0.1:7897
# 移除代理
scoop config rm proxy
```

### SSL 问题

若 Scoop 安装时出现 SSL 报错，可以如下安装
```bash
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12  
add-type -TypeDefinition @"  
using System.Net;  
using System.Security.Cryptography.X509Certificates;  
public class TrustAllCertsPolicy : ICertificatePolicy {  
public bool CheckValidationResult(  
ServicePoint srvPoint, X509Certificate certificate,  
WebRequest request, int certificateProblem) {  
return true;  
}  
}  
"@  
System.Net.ServicePointManager::CertificatePolicy = New-Object TrustAllCertsPolicy  
irm https://ghproxy.cc/https://raw.githubusercontent.com/duzyn/scoop-cn/master/install.ps1 | iex
```

安装后恢复 SSL 证书验证
```bash
System.Net.ServicePointManager::CertificatePolicy = $null
```

### 使用说明

```bash
# 搜索软件
scoop search wechat
# 搜索时显示所属 bucket
scoop search -b wechat
# 安装软件
scoop install wechat
# 全局安装(要有管理员权限)
scoop install -g wechat
# 列出依赖项
scoop depends wechat
# 获取应用路径
scoop prefix wechat
# 检查更新
scoop status
# 更新所有软件和仓库
scoop update *
# 仅更新仓库
scoop update
# 卸载软件
scoop uninstall wechat
# 查看已安装软件
scoop list
# 查看详细信息
scoop list -v
# 清理旧版本软件和缓存
scoop cleanup *
scoop cache rm *
# 查看源列表
scoop bucket list
# 查看配置
scoop config
```

> [!Info]
> 1. Scoop 默认更新后不会自动删旧版本，需要手动 cleanup
> 2. 若软件无法通过命令行启动，大概率是 shim 损坏，需要修复 `scoop shim repair wechat`
> 3. 有些软件（如 uv ）安装时会有持久化文件，删除时不会删除这些文件，如果要连带删除要 `scoop uninstall uv -p`

> [!Attention]
> 下面命令会卸载 scoop 的所有软件
> ```bash
> scoop uninstall scoop
> ```

### 版本管理

使用 `app@version` 安装指定版本
```bash
# 安装
scoop install nodejs@20.16.0
scoop install nodejs@22.5.0
# 切换版本
scoop reset nodejs@20.16.0
scoop reset nodejs # 会切换到最新装好的版本
# 锁定版本防止被更新，解锁用 unhold
scoop hold nodejs
# 查看所有已安装的版本
scoop info nodejs
```

> [!Important]
> 更完整的安装是：
> `bucket/app@version`

> [!Attention]
> 使用 scoop 的版本切换命令只会切换**命令行路径**下的软件版本，当关闭命令行后，scoop 版本切换命令就失效
> [解决办法](https://www.cnblogs.com/theSunAndSnow/p/18724080)
> 此外，scoop 的 bucket 管理也可见此链接

### 配置导入与导出

```bash
# 导出，含 bucket、app+版本
scoop export > applist.json
# 带全局配置的导出
scoop export -c > backup.json
# 导入，安装软件
scoop import C:/applist.json
# 还原 bucket 和配置，不安装软件
scoop import --no-install C:/backup.json
```

1. 软件版本锁定状态 `hold` 不会被导出
2. 导出记录的是所有 active 版本，而不是所有共存版本

### scoop-search

安装 scoop-search 可以比 search 更快搜索软件
```bash
scoop install scoop-search
# 使用
scoop-search wechat
```