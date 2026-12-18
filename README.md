# Vesper

[查看桌面端下载 · Latest release](https://github.com/glows/Vesper-Releases/releases/latest)

Vesper VR Player 在 Quest 上播放影片。Vesper Hub 在 macOS 和 Windows 上管理影片目录、只读共享和字幕服务。此仓库分发 Vesper Hub 桌面端安装包和签名更新。

| 设备 | 下载文件 | 安装方式 |
| --- | --- | --- |
| Apple Silicon Mac | `Vesper-Hub-…-macOS-arm64.zip` | 解压后将 Vesper Hub 拖入「应用程序」 |
| Windows | v3.6.0 暂未提供 Windows 安装包 | 请以发行页实际提供的附件为准 |
| Quest | 仅通过 Meta Horizon Store 获取 | 在头显商店内安装和更新，以商店实际可用性为准 |

## 局域网共享

1. 将电脑和 Quest 连接到同一可信局域网。
2. 在 Hub 中选择影片文件夹，允许访问所选目录和本地网络，选择「局域网 → 开始共享」。
3. 在 Quest 的网络页打开无线配对，核对配对码后在电脑上批准。播放期间保持 Hub 运行。

局域网共享无需安装字幕模型或 ADB。USB 共享需另装 ADB。

## 更新与校验

在 Hub 的「设置 → 软件更新」中检查更新，或启用启动时检查。安装前先停止共享。

发行页的 `SHA256SUMS` 可用于核对安装包。Mac 自动更新使用 `latest.json`、`latest.json.sig` 和 `.tar.gz`。请从发行页下载安装包，GitHub 自动生成的 Source code 压缩包仅含仓库说明。
