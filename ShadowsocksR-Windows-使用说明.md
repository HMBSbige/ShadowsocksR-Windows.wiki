[![](https://github.com/HMBSbige/ShadowsocksR-Windows/workflows/.NET%20Build/badge.svg)](https://github.com/HMBSbige/ShadowsocksR-Windows/actions)

[![Build Status]][Appveyor]

#### 下载

* [latest release]
* [nightly build]

#### Artifacts
* `ShadowsocksR-netcore.zip` 
    * 需要安装 [.NET Core 3.0 Desktop Runtime](https://dotnet.microsoft.com/download)
	* 需要安装 [.NET Core 3.0 Runtime](https://dotnet.microsoft.com/download)
    * 文件小

* `ShadowsocksR-net48.zip` 
    * 需要安装 [.NET Framework 4.8 Runtime](https://dotnet.microsoft.com/download/thank-you/net48-offline) （Windows 10 1903 以上自带）
    * 文件小

**以下版本首次运行会在 `%temp%\.net\ShadowsocksR\` 释放运行库，若有各种清理软件、Windows 更新等误删则会造成运行出错，删除该目录下的所有文件即可重新释放**

**运行文件夹内 clean.cmd 即可清理释放的文件** 

**不推荐日常使用** 

* `ShadowsocksR-netcore-win32.zip`
    * 无需额外安装任何运行时
    * 文件大

* `ShadowsocksR-netcore-win64.zip`
    * 无需额外安装任何运行时
    * 文件大

#### 基本使用

1. 在任务栏找到 ShadowsocksR 图标
2. 在 **服务器 - 编辑服务器** 菜单添加多个服务器
3. 选择 `系统代理模式` 来启用系统代理。请禁用浏览器里的代理插件，或把它们设置为使用系统代理。
4. 除了设为系统代理，你也可以直接自己配置浏览器代理。在 [SwitchyOmega] 中把代理设置为 SOCKS5 或 HTTP 的 127.0.0.1:1080。这个 1080 端口可以在 **选项设置** 中设置。

#### 快捷操作
* 左键单击 -> 服务器编辑窗口
* 中键单击或 Ctrl+左键 -> 弹出服务器统计窗口
* 右键 -> 菜单
* Shift+左键 -> 选项设置窗口
* Alt+左键 -> 端口设置窗口
* Ctrl+Shift+左键 -> 订阅窗口

#### PAC

1. 可以编辑 PAC 文件来修改 PAC 设置。ShadowsocksR 会监听文件变化，修改后会自动生效。
2. 你也可以从 [GFWList] （由第三方维护）更新 PAC 文件。

对于 Windows 10 商店和其相关应用请以管理员权限执行以下命令：
```
netsh winhttp import proxy source=ie
```

#### 多实例（不推荐）

如果想使用其它工具如 [SwitchyOmega] 管理多个服务器，可以启动多个 ShadowsocksR。
为了避免配置产生冲突，把 ShadowsocksR 复制到一个新目录里，**并给它设置一个新的本地端口**。

[Appveyor]:       https://ci.appveyor.com/project/HMBSbige/shadowsocksr-windows
[Build Status]:   https://ci.appveyor.com/api/projects/status/b9jgwdfvn20ithj1/branch/master?svg=true
[latest release]: https://github.com/HMBSbige/ShadowsocksR-Windows/releases
[nightly build]: https://ci.appveyor.com/project/HMBSbige/shadowsocksr-windows/branch/master/artifacts
[SwitchyOmega]:  https://github.com/FelisCatus/SwitchyOmega
[服务器]:        https://github.com/shadowsocks/shadowsocks/wiki/Ports-and-Clients#linux--server-side
[GFWList]:        https://github.com/gfwlist/gfwlist