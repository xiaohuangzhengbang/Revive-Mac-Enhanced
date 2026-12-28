# Revive Mac Enhanced

从一段视频中截取 3 秒，或给一张照片加上轻微运镜，导出配对的 JPG 和 MOV。可以先查看实际成片的封面，再决定是否导出。静态图片还支持生成 GIF。

Create a Live Photo pair from video or a still image on macOS. Inspect the exact cover frame before export and keep the source file intact.

**macOS 14+ · Intel 与 Apple Silicon**　[下载 Mac 增强版](https://github.com/xiaohuangzhengbang/Revive-Mac-Enhanced/releases/download/v1.2.1-enhanced.7/Revive-Enhanced-macOS.zip) · [安装和校验说明](https://github.com/xiaohuangzhengbang/Revive-Mac-Enhanced/releases/download/v1.2.1-enhanced.7/Installation-and-Acceptance.zh-CN.txt) · [发布记录](https://github.com/xiaohuangzhengbang/Revive-Mac-Enhanced/releases/tag/v1.2.1-enhanced.7)

## 从瀑布视频选出 3 秒

![Mac 版 Revive 的瀑布视频成片预览，右下角显示实际封面](docs/images/revive-video.png)

1. 添加长度至少为 3 秒的视频。示例选用美国国家公园管理局（NPS）的瀑布素材，截取第 15 到第 18 秒，将封面设在 16.5 秒。
2. 点击「生成成片预览」，再点「查看封面原图」。检查水流位置和清晰度。如果调整了片段或封面，请重新生成预览。
3. 勾选封面确认，选择输出位置并导出。增强版精准剪辑会对视频重新编码一次，导出时复用刚刚查看的 JPG 和 MOV。

## 让一张赤狐照片动起来

![Revive 原生图片运镜界面，雪地赤狐照片与三秒预览时间轴](docs/images/revive-photo.png)

导入 JPG、PNG 或 HEIC 等静态图片。案例采用美国鱼类及野生动物管理局（USFWS）的赤狐照片。三秒内画面轻微缩放和平移，狐狸本身保持原来的姿态。预览并确认封面后，可以导出实况照片文件对，也可以选择「导出 GIF 动图」。

两张截图均来自项目已发布的 Apple Silicon 原生操作记录。[下载完整案例包（约 205 MiB）](https://github.com/xiaohuangzhengbang/Revive-Mac-Enhanced/releases/download/v1.2.1-enhanced.7/Revive-Real-Photo-Video-Cases.zip) 可查看原始素材、操作截图、导出文件和检查报告。

## 导出后看哪里

| 输出 | 如何检查 |
| --- | --- |
| `Revive_Live_<UUID>` | 在新建的文件夹里找到同一组 JPG、MOV 和 `检查报告.json`，保留两份媒体文件 |
| `Revive_GIF` 开头的文件夹 | 查看静态图片生成的 3 秒 GIF 和检查报告 |
| 照片图库 | 如选择加入图库，导入后请在目标 Mac 或 iPhone 上确认 LIVE 标识与播放效果 |

原片只读，每次导出创建独立目录。`FILES_VERIFIED` 表示文件层检查通过，设备识别和长按播放还需在实机上确认。

## 源码和其他版本

- [Mac 增强版构建说明](ReviveApp/README.md) 介绍 SwiftUI、AVFoundation、原生构建和检查报告。
- [独立命令行版本](cli/README.md) 使用 Python 和 FFmpeg，适合希望保留源视频码流的 macOS / Linux 用户。
- 基于 [Ed3110/Revive](https://github.com/Ed3110/Revive) 开发。另见[上游繁體中文說明](README.zh-Hant.md)。
