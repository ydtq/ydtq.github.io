---
title: 解决在TUN模式下UE5.9启动报错，无法使用内置AI助手：Unable to use cache graph 'Installed' because it
  has no writable nodes available. Add -DDC-ForceMemoryCache
tags:
  - UE
  - 网络代理
date: 2026-12-13 18:23:00
thumbnail: 2026/12/13/ue/unreal-engine-5-9-feed.webp
---

## 引言

UE在5.9版本中更新了AI assistent 来操控UE，在窗口中选择codex，然后通过codex++可以使用AI中转站。但如果你使用代理软件，在TUN模式下打开UE，可能会提示如下：

```Shell
LoginId:xxx
EpicAccountId:xxx

Fatal error: [File:D:\build\++UE5\Sync\Engine\Source\Developer\DerivedDataCache\Private\DerivedDataCacheFactory.cpp] [Line: 357]
Unable to use cache graph 'Installed' because it has no writable nodes available. Add -DDC-ForceMemoryCache to the command line to bypass this if you need access to the editor settings to fix the cache configuration.
UnrealEditor_DerivedDataCache
UnrealEditor_DerivedDataCache
UnrealEditor_DerivedDataCache
UnrealEditor_DerivedDataCache
UnrealEditor_DerivedDataCache
UnrealEditor_DerivedDataCache
UnrealEditor
UnrealEditor
UnrealEditor
UnrealEditor
UnrealEditor
UnrealEditor
kernel32
ntdll
```

虽然按照官方提示，在属性中的目标后面添加 `-DDC-ForceMemoryCache`可以解决此问题，但是由于Zen Server无法正常使用，导致加载异常缓慢。以下是解决方案：

## 一、补全代理规则

在你的代理软件中，覆写以下配置，下面以Clash系软件为例子：

1. **ZenServer目标端口（`DST-PORT`）** ：`通常为8558` → 直连
2. **`IP-CIDR`** ：`127.0.0.0/8`→ 直连（no-resolve）
3. **`IP-CIDR6`** ：`::1/128`→ 直连（如果你的电脑有IPV6）
4. **`DOMAIN`** ：`localhost`→ 直连
5. **进程名（`PROCESS-NAME`）** ：`zen.exe` `zenserver.exe` `UnrealEditor.exe` → 直连

{% asset_img rule.png %}

如果你不知道怎么修改，建议使用bettbox作为代理软件，在配置的右上角的三个点中点击覆写，点击添加，最后启用覆写并保存。

## 二、继续修改配置文件

建议先执行下面的命令到cmd，设置环境变量，强制 UE5 底层网络库跳过本地回环代理：

```Shell
setx NO_PROXY "localhost,127.0.0.1,::1"
```

然后打开你的配置文件，在dns中,在fake-ip-filter和nameserver-policy添加如下：

```YAML
dns:
  ......
  fake-ip-filter: ['localhost', '+.localhost', '+.local', '+.lan', 'rule-set:private', 'rule-set:fakeip_filter', 'rule-set:cn', 'rule-set:googlefcm']
  ......
  nameserver-policy:
    'localhost': 'system'
    'rule-set:private': 'system'
    ......
```

在host中添加：

```YAML
hosts:
  'localhost': 127.0.0.1
```

在Tun中添加：

```YAML
tun:
  strict-route: false  #如果开启严格路由将无法使用
  route-exclude-address:
    - 127.0.0.0/8
    - ::1/128
```

## 三、验证与测试

重启UE和Clash。然后在CMD运行 `ping localhost`，能Ping通则成功。在UE5.9中打开AI assistent，选择codex作为渠道，可以进行对话。

经过测试，不存在DNS泄露。如果你存在此问题，请[点击这里下载正确的配置文件](https://github.com/HenryChiao/MIHOMO_YAMLS)，然后关闭 Windows 智能多宿主名称解析（SMHNR）：

```Shell
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient" /v DisableSmartNameResolution /t REG_DWORD /d 1 /f
```
