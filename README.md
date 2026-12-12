# 开源图生视频：Colab 云边协同测试

本项目比较 **Wan 2.2 TI2V-5B、LTX-2.5、MiniMax H3** 的图生视频能力。先验证技术通路，再比较质量、耗时和 Colab CU，最后决定日常使用方案。

- [项目背景、四端分工与阶段门槛](PROJECT.md)
- [模型选型、硬件条件与测试顺序](SELECTION.md)
- [换机器恢复步骤](docs/NEW_MACHINE.md)
- [用户竖屏素材测试计划](docs/MATERIAL_TEST.md)

## 三个测试入口

| 模型 | Notebook | 建议运行时 | 状态 |
| --- | --- | --- | --- |
| Wan 2.2 TI2V-5B | [Notebook](notebooks/wan22_ti2v5b_colab.ipynb) · [在 Colab 打开](https://colab.research.google.com/github/vimson999/colab-wan/blob/main/notebooks/wan22_ti2v5b_colab.ipynb) | L4 24GB，高内存 | 静态检查通过；待 Colab 实测 |
| LTX-2.5 蒸馏版 | [Notebook](notebooks/ltx25_i2v_colab.ipynb) · [在 Colab 打开](https://colab.research.google.com/github/vimson999/colab-wan/blob/main/notebooks/ltx25_i2v_colab.ipynb) | A100 40/80GB，高内存 | 静态检查通过；待 Colab 实测 |
| MiniMax H3 FL2VA | [Notebook](notebooks/minimax_h3_i2v_colab.ipynb) · [在 Colab 打开](https://colab.research.google.com/github/vimson999/colab-wan/blob/main/notebooks/minimax_h3_i2v_colab.ipynb) | ≥24GB 显存、≥80GiB 系统内存 | 静态检查通过；资源门槛高，待实测 |

按 **Wan → LTX-2.5 → H3** 运行。默认使用 [Wan 官方示例图](https://github.com/Wan-Video/Wan2.2/blob/main/examples/i2v_input.JPG)，首次运行自动保存到 Drive 的 `MyDrive/colab_wan/inputs/wan_official_example.JPG`。换自己的图片时，将文件放进同目录，并修改 Notebook 的 `image_name`。逐单元运行；资源检查通过后才下载权重。

Google Drive 存输入、权重、输出和原始日志；GitHub 存代码、说明、配置与脱敏测试结论。输出在 `MyDrive/colab_wan/outputs/`，每次运行都有独立目录和 `run.json`。权重和视频不提交 Git。模型权重首次下载可能很大，尤其 H3；先看 [SELECTION.md](SELECTION.md) 的预检条件。

代码已同步到 [vimson999/colab-wan](https://github.com/vimson999/colab-wan)。三个 Notebook 未在 Colab 上完成端到端 GPU 运行；Notebook 的存在不代表对应 GPU 配置已经验证成功。
