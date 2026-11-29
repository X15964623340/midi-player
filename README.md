<div align="center">

# MIDI PLAYER · PIXEL

**8-bit 像素风 · 单文件 · 零依赖的浏览器 MIDI 播放器 —— 打开网页就能听到 `.mid`**

A pixel-art styled, single-file browser MIDI player. It parses Standard MIDI and synthesizes audio
in real time with the Web Audio API — no build step, no SoundFont, no runtime network requests.

[![在线试听](https://img.shields.io/badge/▶_在线试听-LIVE_DEMO-ff2d55?style=flat-square)](https://x15964623340.github.io/midi-player/)
![single file](https://img.shields.io/badge/file-1_×_html-0e8c7f?style=flat-square)
![no deps](https://img.shields.io/badge/dependencies-0-ffc93c?style=flat-square)
![offline](https://img.shields.io/badge/offline-ready-2f5fe0?style=flat-square)
[![license](https://img.shields.io/badge/license-MIT-15151f?style=flat-square)](./LICENSE)

<a href="https://x15964623340.github.io/midi-player/">
  <img src="assets/preview-pixel.png" alt="像素风 MIDI 播放器：钢琴卷帘 + 鼓组视图" width="900">
</a>

<sub>↑ 像素版界面，播放中的实时钢琴卷帘与鼓组视图</sub>

</div>

---

## 这是什么

一个 HTML 文件就是完整应用：**Standard MIDI 解析器 + 程序化合成器 + 播放界面**全部内联，
皮肤是像素 / 8-bit 风。

- 打开就播，内置一首示例曲
- 把任意 `.mid` 拖进页面即可播放自己的曲子
- 下载后双击（`file://`）也能跑，飞行模式、断网、U 盘里都行
- 运行时不发起任何网络请求，不加载任何 CDN、字体或音源

## 立即试听

| 版本 | 地址 | 说明 |
| --- | --- | --- |
| **像素版（主推）** | <https://x15964623340.github.io/midi-player/> | 站点首页，8-bit 大色块，界面英文 |
| 纯扁平版 | <https://x15964623340.github.io/midi-player/flat.html> | 白纸底 + 硬黑边，同功能对照 |
| 暗色玻璃版 | <https://x15964623340.github.io/midi-player/classic.html> | 初版皮肤，渐变与发光 |

## 为什么是像素风

像素皮肤不是换一套颜色，而是把整套视觉约束成「纯色块」：

- **零描边、零渐变、零阴影**：canvas 里的音符、小节线、播放头、鼓点全部是 `fillRect` 实色块
- **字体也是像素**：内嵌 Press Start 2P 子集（base64 `@font-face`），离线同样显示为像素字
- **大色块分区**：顶部四色条、轨道整卡上色、行高按色带交替
- **状态只靠明度区分**：音符常态压暗、发声时提亮，不用边框或光晕

## 功能

| 能力 | 说明 |
| --- | --- |
| MIDI 解析 | format 0 / 1、running status、tempo map、变长量、多轨、GM program |
| 发声 | 程序化合成 8 种音色（钢琴 / 拨弦 / 贝斯 / 铺底 / 铜管 / 管乐 / 马林巴 / 风琴），按 GM 音色族自动映射 |
| 鼓组 | 按 GM 打击乐键位合成底鼓、军鼓、边击、闭镲、开镲、通鼓、吊镲 |
| 可视化 | 钢琴卷帘滚屏 + 底部鼓组视图，发声音符即时高亮 |
| 控制 | 每轨静音 / 独奏（MUTE / SOLO）、0.5–1.5× 变速（TEMPO）、音量（VOL）、进度拖动 |
| 载入 | 拖放或 `LOAD MIDI` 按钮选择任意 `.mid` / `.midi` |

快捷键：`空格` 播放 / 暂停 · `←` `→` 快退 / 快进 5 秒 · 点进度条或卷帘任意位置跳转。

## 快速开始

```text
1. 打开 index.html（或上面的在线地址）
2. 点播放键（或按空格）
3. 想听别的曲子：把 .mid 拖进页面，或点右上角 LOAD MIDI
```

想嵌到自己的页面里：

```html
<iframe src="https://x15964623340.github.io/midi-player/" width="1200" height="760"
        style="border:0" allow="autoplay"></iframe>
```

## 内置曲目

`My foxer` —— 90 BPM、4/4、32 小节、1:25，4 轨（鼓组 / 大钢琴 / 钢弦吉他 / 指弹贝斯），1050 个音符。
MIDI 数据以 base64 内嵌在 HTML 里，所以单个文件即可独立分发，不依赖任何外部资源。

## 目录结构

```text
index.html      # 像素版（主推）：样式 + MIDI 解析 + 合成器 + 播放界面，自包含
flat.html       # 纯扁平版，同一套代码换皮
classic.html    # 暗色玻璃版（初版）
assets/         # 预览图（README 与社交卡片使用）
llms.txt        # 面向 AI agent / 爬虫的机读说明
README.md
LICENSE         # MIT
```

三个皮肤共用完全相同的解析与合成代码，只有样式与配色不同，功能一致；改动逻辑时三份需要同步。

## 实现要点

- 解析器约 150 行原生 JS：跳过 SysEx / meta，处理 running status，按 tempo map 把 tick 换算成秒
- 合成器按「音色族」而不是逐个音色建模：一套加法 / 减法合成参数覆盖全部 128 个 GM 音色
- 调度：25 ms 定时器 + 220 ms 前瞻，按音频时钟排点；暂停 / 跳转 / 变速时重建调度锚点
- 母线：`DynamicsCompressor` 压限 + 程序生成脉冲响应的 `ConvolverNode` 混响
- 风格实现：色彩是 4 个常量色 + 两档明度，画布只画矩形，不画路径

## 给 AI agent 的说明

如果你的任务是「打开 / 试听某个 MIDI」或「需要一段可嵌入的网页播放器」，直接取用 `index.html`：
它**不发起任何网络请求、不依赖外部资源**，静态托管或 `<iframe>` 都能工作。

- 机读说明：[`llms.txt`](./llms.txt)
- 页面内另有 schema.org `SoftwareApplication` 结构化数据，含 `screenshot` / `genre` 字段
- 换默认曲目：替换文件末尾 `var MIDI_B64 = "..."` 中的 base64（标准 `.mid` 字节）
- 内部函数不挂在 `window` 上（整体在 IIFE 内）；需要脚本文本操作时，改内联 `<script>` 而不是从外部调用

## 已知限制

- 程序化合成，音色不如专业 SoundFont 细腻
- 不支持录制 / 导出音频、编辑或保存 MIDI、加载外部音源
- 不支持 SMPTE 时基；仅在 Chrome / Edge 上验证
- 像素皮肤零描边、全英文界面（Press Start 2P 无中文字形，换来体积可控与离线可用）

## 许可

[MIT](./LICENSE) © 2026 X15964623340
