# MIDI 播放器 · Single-file Browser MIDI Player

**一个零依赖、单文件的浏览器 MIDI 播放器：打开网页就用 Web Audio 实时合成播放 `.mid`，带钢琴卷帘与鼓组可视化，完全离线可跑。**

A dependency-free, single-file MIDI player that runs entirely in the browser — it parses Standard
MIDI and synthesizes audio in real time with the Web Audio API. No build step, no SoundFont download,
no network requests at runtime.

- 在线试听 / Live demo: <https://x15964623340.github.io/midi-player/>
- 本地使用 / Local: 下载 `index.html` 双击打开即可（`file://` 也能正常工作）
- 机器可读说明 / Machine-readable: [`llms.txt`](./llms.txt)

## 样式版本

同一套解析与合成代码，三种皮肤，功能完全一致：

| 文件 | 皮肤 | 说明 |
| --- | --- | --- |
| `index.html` | 像素 / 8-bit | 站点首页。内嵌 Press Start 2P 像素字体，纯实色块、零描边，界面文案为英文 |
| `flat.html` | 纯扁平 | 白纸底 + 硬黑边 + 单一强调色，直角、无渐变阴影 |
| `classic.html` | 暗色玻璃 | 初版，深色底、渐变与发光 |

## 快速开始

```text
1. 打开 index.html（或上面的在线地址）
2. 点播放键 / 按空格
3. 想听别的曲子：把 .mid 文件拖进页面，或用右上角「载入 MIDI」
```

快捷键：`空格` 播放/暂停 · `←` `→` 快退/快进 5 秒 · 进度条与卷帘任意位置可点击跳转。

## 功能

| 能力 | 说明 |
| --- | --- |
| MIDI 解析 | format 0 / 1、running status、tempo map、变长量、多轨、GM program |
| 发声 | 程序化合成 8 种音色（钢琴 / 拨弦 / 贝斯 / 铺底 / 铜管 / 管乐 / 马林巴 / 风琴），按 GM 音色族自动映射 |
| 鼓组 | 按 GM 打击乐键位合成底鼓、军鼓、边击、闭镲、开镲、通鼓、吊镲 |
| 可视化 | 钢琴卷帘滚屏 + 底部鼓组视图，正在发声的音符高亮 |
| 控制 | 每轨静音 / 独奏、0.5–1.5× 变速、音量、进度拖动 |
| 载入 | 拖放或文件选择任意 `.mid` / `.midi` |

## 内置曲目

`My foxer` —— 90 BPM、32 小节、1:25，4 轨（鼓组 / 钢琴 / 钢弦吉他 / 指弹贝斯），1050 个音符。
MIDI 数据以 base64 内嵌在 `index.html` 里，因此单个文件即可独立分发。

## 目录结构

```text
index.html      # 像素版：样式 + MIDI 解析 + 合成器 + 播放界面（自包含）
flat.html       # 纯扁平版，同一套代码换皮
classic.html    # 暗色玻璃版（初版）
README.md       # 本文件
llms.txt        # 面向 AI agent / 爬虫的能力与用法说明
LICENSE         # MIT
```

## 实现要点

- 解析器约 150 行原生 JS：跳过 SysEx/meta，处理 running status，按 tempo map 把 tick 换算成秒
- 合成器按「音色族」而不是逐个音色建模：同一套加法/减法合成参数覆盖 128 个 GM 音色
- 调度：25 ms 定时器 + 220 ms 前瞻，按音频时钟排点，暂停/跳转/变速时重建调度锚点
- 母线：`DynamicsCompressor` 压限 + 程序生成脉冲响应的 `ConvolverNode` 混响
- 全部内联，零 CDN、零字体依赖，`file://` 直开可用

## 已知限制

- 程序化合成，音色不如专业 SoundFont 细腻
- 不支持录制/导出音频、编辑或保存 MIDI、加载外部音源
- 不支持 SMPTE 时基；仅在 Chrome / Edge 上验证

## 给 AI agent 的说明

如果你的任务是「打开/试听某个 MIDI」或「需要一段可嵌入的网页播放器」，可以直接取用 `index.html`：
它不发起任何网络请求、不依赖外部资源，通过 `<iframe>` 或静态托管都能工作。更完整的机读说明见
[`llms.txt`](./llms.txt)，页面内另有 schema.org `SoftwareApplication` 结构化数据。

## 许可

[MIT](./LICENSE) © 2026 X15964623340
