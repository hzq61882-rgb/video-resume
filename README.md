# 视频简历（Video Resume）免费 AI 工具集

本仓库收集了用于**视频简历**（个人自我介绍视频）制作的免费开源工具，重点是**视频解析**和**视频剪辑**。

这些工具来自社区推荐的 20 个 GitHub 仓库，特别适合与 Fable 5.2、Opus 5.5 等 AI 编辑器结合使用，实现从拍摄到后期的免费自动化流程。

## 视频简历推荐流程

1. **拍摄**：使用 OBS Studio 录制自我介绍。
2. **自动剪辑**：用 auto-editor 去掉停顿、无聊部分。
3. **字幕**：WhisperX 生成精准字幕。
4. **增强**：Real-ESRGAN 提升清晰度，rembg 去背景。
5. **合成与输出**：FFmpeg 或 Remotion / HyperFrames 生成最终视频。
6. **AI 协助**：结合 Scarlet、DaVinci Resolve MCP 或 OpenMontage 让 AI 完成繁琐工作。

## 20 个核心免费工具列表

| 工具 | 仓库 / 链接 | 用途 |
|------|-------------|------|
| video-use | [browser-use/video-use](https://github.com/browser-use/video-use) | 丢入素材就能自动生成视频 |
| scarlet | [Forward-Future/scarlet](https://github.com/Forward-Future/scarlet) | 从不疲倦的 AI 视频编辑器（去 ums、停顿、字幕） |
| DaVinci Resolve MCP | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) | 让 Claude 控制 DaVinci Resolve |
| OpenMontage | [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 开源 AI 视频制作工作室（从脚本到成片） |
| auto-editor | [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor) | 自动剪掉无聊停顿 |
| ProPainter | 搜索 GitHub ProPainter | 物体消除 / 修复 |
| SAM 2 | 搜索 Meta SAM 2 | 点击人物自动跟踪 |
| demucs | [facebookresearch/demucs](https://github.com/facebookresearch/demucs) | 人声 / 伴奏分离 |
| WhisperX | [m-bain/whisperX](https://github.com/m-bain/whisperX) | 高精度字幕 |
| Real-ESRGAN | [xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | 视频超分辨率 |
| rembg | [danielgatis/rembg](https://github.com/danielgatis/rembg) | 一键去背景 |
| OpenCut | 搜索 OpenCut | 免费在线/本地编辑 |
| LosslessCut | [mifi/lossless-cut](https://github.com/mifi/lossless-cut) | 快速无损剪辑 |
| PySceneDetect | [Breakthrough/PySceneDetect](https://github.com/Breakthrough/PySceneDetect) | 自动场景检测 |
| OpenScreen | 搜索 OpenScreen | 专业屏幕录制 |
| yt-dlp | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 下载任意视频 |
| OBS Studio | [obsproject/obs-studio](https://github.com/obsproject/obs-studio) | 屏幕+摄像头录制 |
| HyperFrames | 搜索 HyperFrames | HTML 写动画直接导出视频 |
| Remotion | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | React 写视频并导出 MP4 |
| FFmpeg | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) | 所有视频处理的引擎 |

## 使用建议

- 优先使用**scarlet** 或 **auto-editor** 做第一轮快速剪辑。
- 结合 Claude / Fable 使用 DaVinci Resolve MCP 进行精细调整。
- 字幕必备：WhisperX + 自动导入。
- 最终用 FFmpeg 或 Remotion 输出适合社交平台的版本（9:16 或 16:9）。

## 贡献

欢迎 PR 补充更精确的仓库链接或使用教程。

此列表基于社区分享的免费 AI 视频编辑工具合集。
