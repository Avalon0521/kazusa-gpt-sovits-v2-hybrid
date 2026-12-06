# 冬马和纱 · GPT-SoVITS v2

用于本地推理的混合权重组合，使用首轮 GPT 和第二轮 SoVITS。模型以日文语音微调，支持日文合成和普通话跨语种合成，输出为 32 kHz WAV。

## 下载

两份权重位于 [`weights/`](weights/) 并通过 Git LFS 跟踪。先安装 [Git LFS](https://git-lfs.com/)，再克隆私有仓库或在已有克隆中执行以下命令下载权重。

```bash
git lfs install
git lfs pull
```

也可从 [v1.0.0 Release](../../releases/tag/v1.0.0) 直接下载两份权重。两处的文件内容一致，可用 [SHA256SUMS.txt](weights/SHA256SUMS.txt) 校验。

| 文件 | 用途 |
| --- | --- |
| `kazusa-gpt-round1.ckpt` | 首轮 GPT 语义模型 |
| `kazusa-sovits-round2.pth` | 第二轮 SoVITS 声学模型 |
| `SHA256SUMS.txt` | 下载校验 |

## 本地运行

1. 准备 [GPT-SoVITS 20250606v2pro](https://github.com/bilibili/GPT-SoVITS/releases/tag/20250606v2pro)，按上游说明安装运行依赖和基础模型。普通话推理使用上游的 G2PW 组件。
2. 在推理界面选择 **v2**，将两份文件分别加载到 GPT 和 SoVITS。已验证的运行组合为 Python 3.12、PyTorch 2.7.1、CUDA 12.8，测试使用 NVIDIA GPU 和 FP16。
3. 使用自己有权使用的约 3–10 秒参考音频，填写与音频一致的参考文本和语种。选择日文或中文作为目标语种后输入文本。可从批大小 1 开始，使用 `cut5` 按标点切句。
4. 将输出保存为 WAV。为比较两次合成，固定参考音频、切句、采样参数和随机种子。

## 使用说明

日文和普通话均已实际合成验证。普通话属于跨语种推理，个别字词的清晰度会随切句和参考音频变化。发布文件由推理所需的张量和配置组成，参考音频需要自行准备。请在有相应授权的范围内使用。
