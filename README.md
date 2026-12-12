# Wan 2.2 图生视频 Colab 基线

首轮目标：在 **L4（24 GB 显存）** 上，用官方 `Wan2.2-TI2V-5B` 从一张图片生成视频，并将输入、权重和结果保存在 Google Drive。GitHub 仅同步 Notebook、说明和后续测试记录。

## 运行

1. 在 Colab 中打开 [`notebooks/wan22_ti2v5b_colab.ipynb`](notebooks/wan22_ti2v5b_colab.ipynb)，将运行时设为 **GPU / L4**，并选择可用的高内存配置。
2. 默认使用官方示例图，首次运行会自动保存到 Drive 的 `MyDrive/colab_wan/inputs/wan_official_example.JPG`。要换自己的图片，将其放在同一目录并修改 Notebook 的 `image_name`。输出会跟随输入图比例。
3. 按顺序运行各单元。第一次会下载约 **34.2 GB** 官方权重到 Drive，可能耗时较长。Notebook 会核对 GPU、可用内存和本地磁盘。
4. 结果保存在 `MyDrive/colab_wan/outputs/<运行编号>/`，包括 `video.mp4`、`run.json` 和 `generate.log`。权重复制到 Colab 本地磁盘后才开始推理。

默认运行 33 帧、50 步，用于验证完整链路；确认可用后把 `frame_num` 改为官方默认的 121 帧。TI2V-5B 官方支持的尺寸档位为 `1280*704` 和 `704*1280`；Notebook 通过输入图比例决定实际画面宽高。

## 边界

- 官方单卡配置要求至少 24 GB 显存。T4 的 16 GB 不属于本基线。
- Colab 的 GPU、系统内存和本地磁盘不保证固定；Notebook 会在下载、推理前检查。实际生成速度与 CU 消耗需要以运行记录为准。
- Drive 适合持久保存，不适合作为推理时逐层读取权重的工作盘。初次运行需足够的 Drive 空间，且 Colab 本地盘要能容纳一份权重。
- 本仓库没有模型权重、输入素材或输出视频；这些均保存在个人 Drive 中。

## 来源

- [Wan2.2 官方代码与单卡命令](https://github.com/Wan-Video/Wan2.2)
- [TI2V-5B 官方权重](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)
- [Colab 资源说明](https://research.google.com/colaboratory/faq.html)
