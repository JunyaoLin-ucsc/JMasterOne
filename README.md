# JMasterOne

**A mastering plugin (VST3, Windows) that listens to your song and sets itself up.**
**一个会先听你的歌、再自动调好的母带处理插件（VST3，Windows）。**

[English](#english) · [中文](#中文) · [**Download / 下载**](https://github.com/JunyaoLin-ucsc/JMasterOne/releases/latest)

![JMasterOne in English](images/jmasterone-en.png)

---

## English

Choose a genre and a target loudness, play your song and click **MASTER IT**. JMasterOne listens, measures loudness, dynamics, spectrum and stereo image, and sets the knobs for you. After that, everything can be adjusted by hand.

### Features

- **MASTER IT** – automatic mastering for 11 genre settings and target loudness from −16 to −4 LUFS. Tone is corrected gently (±3 dB at most) towards the average spectrum of 41 released songs.
- **Loudness** – Maximizer with a multiband limiter, plus a Soft Clip that keeps its distortion below what the music hides.
- **True-peak limiter** – always the last stage, so the output stays below the Ceiling you set.
- **Tone** – Tonal Balance, Bass Control, Low Mid, High Mid, High (for harsh hi-hats and cymbals) and a Dynamic EQ.
- **Vocal Balance** – brings the lead vocal forward or back. A small neural network detects when somebody is singing. It is not stem separation: a synth lead in the centre can move too.
- **Stereo Width** – only widens above 150 Hz, so the bass stays solid.
- **Meters** – short-term and integrated LUFS, true peak and gain reduction.
- **Band Solo** – listen to one or more frequency bands while you work.
- **Three window languages** – English, Chinese, or both together. Point at any control and it is explained in the help bar.

### Installation

1. Download `JMasterOne-v3.5-Windows-x64-VST3.zip` from the [latest release](https://github.com/JunyaoLin-ucsc/JMasterOne/releases/latest) and unzip it.
2. Copy the whole folder `JMasterOne.vst3` to `C:\Program Files\Common Files\VST3\`.
3. Start your DAW and rescan the plugins.

If the plugin does not load, install the [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe).

### Quick start

1. Put JMasterOne last on the master track.
2. Choose **Genre** and **Target loudness**.
3. Play the **loudest part** of the song (the drop or chorus) and click **MASTER IT**.
4. Compare with **Bypass**, then fine-tune by ear.

### Good to know

- Windows 64-bit, VST3 only. Used and tested in FL Studio; other DAWs have not been tested.
- Latency is about 130 ms at 44.1 kHz and is reported to the DAW. It is made for mastering, not for live playing.
- This repository contains the compiled plugin only. The source code is not included.

---

## 中文

选好曲风和目标响度，播放歌曲，然后点 **MASTER IT**。JMasterOne 会先听你的歌，分析响度、动态、频谱和立体声，再自动调好旋钮。之后每个旋钮都可以自己微调。

![JMasterOne 中文界面](images/jmasterone-zh.png)

### 功能

- **MASTER IT 自动母带**：11 种曲风设置，目标响度 −16 到 −4 LUFS。音色会参考 41 首商业歌曲的平均频谱轻微修正（最多 ±3 dB）。
- **响度**：「最大化」带多段限幅器；「软削波」会把失真压在音乐能盖住的程度以下。
- **真峰值限幅**：永远是最后一级，输出不会超过你设定的上限。
- **音色**：音色平衡、低频控制、中低频、中高频、高频（专治刺耳的 hihat 和镲片），还有动态均衡。
- **人声平衡**：让主唱更突出或退后，用一个小型神经网络判断什么时候有人在唱。它不是人声分离，正中间的合成器主旋律也可能跟着动。
- **立体声宽度**：只加宽 150 Hz 以上，低频保持扎实。
- **响度表**：短期和累计 LUFS、真峰值、压缩量。
- **单独监听**：可以只听一个或几个频段。
- **三种界面语言**：中文、英文、中英合并。把鼠标停在任何控件上，说明栏会解释它的用法。

### 安装

1. 在[最新版本](https://github.com/JunyaoLin-ucsc/JMasterOne/releases/latest)里下载 `JMasterOne-v3.5-Windows-x64-VST3.zip` 并解压。
2. 把整个 `JMasterOne.vst3` 文件夹复制到 `C:\Program Files\Common Files\VST3\`。
3. 打开 DAW，重新扫描插件。

如果插件加载不了，请安装 [Microsoft Visual C++ 运行库（x64）](https://aka.ms/vs/17/release/vc_redist.x64.exe)。

### 快速上手

1. 把 JMasterOne 放在主轨（Master）的最后。
2. 选择**曲风**和**目标响度**。
3. 播放歌曲**最响的段落**（drop 或副歌），点 **MASTER IT**。
4. 用**旁通**对比前后，再按耳朵微调。

### 说明

- 只支持 Windows 64 位、VST3 格式。在 FL Studio 里使用和测试过，其他 DAW 没有测试。
- 44.1 kHz 时延迟约 130 毫秒（会自动报告给 DAW）。它是用来做母带的，不适合现场演奏。
- 这里只提供编译好的插件，不包含源代码。

---

### Chinese + English / 中英合并

![Both languages together](images/jmasterone-both.png)

<sub>Made with [JUCE](https://juce.com). VST is a registered trademark of Steinberg Media Technologies GmbH. Third-party licences are included in the download.</sub>
