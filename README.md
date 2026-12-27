# 马仔の百宝箱

Windows 版英雄联盟国服助手，提供 WeGame 启动、战绩查询、实时对局和回放。

## 1.3.4 更新

- 回放控制条已移到画面内。鼠标移到顶部即可操作暂停、前后跳转 15 秒、倍速、进度和退出。右上角按钮或 F11 切换全屏，Esc 返回窗口。
- 支持的大区由百宝箱使用当前登录会话下载回放。删除本地录像后，返回详情或点「重新检查」可再次下载仍有效的录像。
- 战绩按 PUUID 核对本人身份。修复部分客户端翻页仍返回第一页的问题。
- 点击本人段位卡查看最高段位及来源，单双排和灵活组排分开保存。客户端可能缺少早期赛段，可通过本机截图识别或文字补充，核对后再保存。

## 下载与更新

[下载 1.3.4 覆盖补丁](https://github.com/ZedMa-97/MaziMatch/raw/refs/heads/main/MaziMatch-1.3.4.zip) · [查看版本说明](https://github.com/ZedMa-97/MaziMatch/releases)

压缩包内有「马仔の百宝箱.exe」和「使用说明.txt」。

| 当前版本 | 更新方法 |
| --- | --- |
| 1.2.0 至 1.3.2 | 退出托盘中的百宝箱，备份旧文件，解压并覆盖原目录的两个文件 |
| 1.3.3 起 | 每次启动自动检查一次，也可从左下角「设置与更新」点「检查软件更新」 |

发现新版后，选「是」才会下载、验证签名并重启。选择「否」会保留当前版本。安装目录需要允许当前用户写入。无需 GitHub 账号。

首次使用时将 ZIP 解压到单独的可写目录，运行里面的程序。系统需要 Windows x64、[.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48) 和 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。

## 开始游戏

1. 在百宝箱点「启动 WeGame」或「返回 WeGame」。
2. 在 WeGame 中登录、选区并启动英雄联盟。成功连接大厅后，百宝箱会尝试退出本次关联的 WeGame 主进程。请先完成其他游戏的下载或更新。
3. 进入「战绩」查询记录，进入「对局」查看当前比赛。录像下载和播放入口位于战绩详情。请保持游戏大厅已登录，播放需要本机版本匹配的英雄联盟引擎。

账号登录由 WeGame 处理。软件更新检查不上传 QQ 密码、战绩或游戏身份。其他玩家的资料只有在客户端明确公开时才会查询。

## 文件说明

本仓库用于分发程序和使用说明。扩展名为 `.source.enc` 的文件是作者的加密开发备份，使用和更新软件均不需要下载。第三方组件许可见软件内「设置与更新 → 说明与来源」。

本项目为独立制作的第三方工具。游戏版本或接口变动可能影响部分功能。

马仔の百宝箱 is not endorsed by Riot Games and does not reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. League of Legends, Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
