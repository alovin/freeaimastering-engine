# freeaimastering-engine（简体中文说明）

> 英文原文见 [README.md](README.md)，许可证见 [LICENSE](LICENSE)（MIT）。本文为 Fork 后新增的中文说明，细节以英文版与 `docs/` 为准。

这是 [freeaimastering.com](https://www.freeaimastering.com/) 的母带（mastering）引擎——网站在浏览器里运行的同一套代码，这里附带命令行工具。规则型 DSP（专家系统，不是机器学习）：按 ITU-R BS.1770-4 测响度、朝从已发行曲目测得的音色范围做 EQ、胶水压缩与快速压缩、瞬态削波、前瞻式真峰值限制，并报告每一步决策。纯 JavaScript ES 模块，零依赖，MIT 许可证。

## 网站怎么运作

网站在浏览器标签页里运行这个引擎：歌曲不会被上传去做母带，解码、分析、母带、播放都在你的设备上完成。免费版无需账号即可母带与试听；下载母带需要免费账号（每天 2 首免费）。能离开设备的数据只有你主动发送的分享链接或保存到云曲库的歌曲。

如何验证没有上传：看浏览器开发者工具的 Network 面板（没有请求携带音频）；或打开网站后开飞行模式，母带仍可完成；或用同一 recall 字符串在本地跑命令行，得到的音频数据与网站下载的 16-bit WAV 逐位一致。英文 README 有完整步骤。

## 命令行

Node 18 或更新，无需安装任何依赖：

```
git clone https://github.com/wsieroci/freeaimastering-engine.git && cd freeaimastering-engine
node bin/fam-master.mjs mix.wav master.wav                        # Balanced，任意曲风，-11 LUFS，Auto ceiling -1 dBTP
node bin/fam-master.mjs mix.wav master.wav --target -14            # 流媒体响度（Streaming）
node bin/fam-master.mjs mix.wav master.wav --target -11 --style punchy --ceiling -2 --bits 24 --report
node bin/fam-master.mjs mix.wav master.wav --recall fam1.eyJ...    # 网站的 recall 字符串：完全相同的设置
```

> 安全提示：运行任何外部代码前先读其脚本；本仓库零依赖，命令行只读写你指定的本地文件。recall 字符串只编码设置，不含音频。

常用选项：`--target`（LUFS 目标）、`--style balanced|warm|bright|punchy|loud|gentle|transparent`、`--genre`（曲风）、`--ceiling`（真峰值上限）、`--bits 16|24|32`、`--trim`、`--fade-in/--fade-out`、`--mono`、`--multiband`、`--report`（每一步的文字与数字报告）、`--quiet`。输入为 WAV（16/24/32 位、float）或 AIFF，单声道或立体声。完整列表见英文 README。

响度预设：Streaming -14、Competitive -11、Club -9、Apple Music -16 LUFS；默认 -11（Gentle -16、Loud -9、Podcast/人声 -16）。

长文件（约 13 分钟以上 48 kHz 立体声，或加 `--blocks`）走分块渲染器：全长数组放在临时 scratch 文件里分块处理，输出与内存渲染逐位一致。

## 在代码里用引擎

```js
import { decodeWav, encodeWav } from './dsp/wav.js';
import { master } from './dsp/master.js';
import { resolveSettings } from './dsp/presets.js';
const { channels, fs } = decodeWav(arrayBuffer);
const res = master(channels, fs, resolveSettings('balanced', 'rock', { target: 'competitive' }));
// res.channels（每声道 Float32Array）、res.before / res.after（LUFS、真峰值、LRA、频谱）、res.decisions、res.stats
```

## 测试与质量检查

```
node --test tests/*.test.mjs   # 单元测试（合成信号；FLAC 检查可选 ffmpeg）
```

更完整的质量门（合成测试混音、与 pyloudnorm 对比、64 首真实歌曲门）见英文 README 的 "Tests and quality checks" 一节与 `quality/real/README.md`。

## 文档

- [`docs/SIGNAL_FLOW.md`](docs/SIGNAL_FLOW.md) —— 每一步的顺序、阈值与对应常量名
- [`docs/RECALL.md`](docs/RECALL.md) —— `fam1.` recall 字符串与如何精确复现一次母带
- [`docs/LIMITS.md`](docs/LIMITS.md) —— 引擎做不好的地方及数字；Dolby Atmos 与 DDP 不在范围内

## 许可证

MIT，见 [LICENSE](LICENSE)。仓库内每个文件均为 freeaimastering.com 的原创，例外是 `dsp/m.js`（确定性 exp/log/sin/cos）遵循 fdlibm 的算法与系数，其宽松许可声明保留在该文件中。网站的 MP3 导出使用 LAME（LGPL），不在本仓库内。原作者署名与许可证文件保持不变。
