# 三模型选型与资源假设

更新：2026-12-13。硬件门槛是**测试前条件**；Wan 通过分块 CPU 解码在 L4 上完成了 121 帧、5.04 秒视频。Colab 资源会随时间和账户状态变化，每次运行先看实际分配值。

| 顺序 | 模型 / 工作流 | 第一轮意义 | 当前方案与限制 |
| --- | --- | --- | --- |
| 1 | Wan 2.2 TI2V-5B / I2V | 已生成约 5 秒长片 | L4 实际 22.03 GiB、高内存；官方只接受 `1280*704` / `704*1280` 尺寸档位；原版 33 帧 VAE 解码显存溢出，分块 CPU 解码后 121 帧成功 |
| 2 | LTX-2.5 distilled / I2V | 比较少步数的原生音画生成 | A100 资源预检通过；官方权重需 Hugging Face 条款授权，匿名访问 HTTP 401；Notebook 采用 BF16 分组件权重 + `fp8-cast` + CPU offload |
| 3 | MiniMax H3 / FL2VA | 首帧约束与原生音画 | 官方 Diffusers INT8 + 分组卸载在 83.47 GiB RAM 的 A100 上装载时被内核 OOM 终止；Notebook 暂按 ≥100 GiB RAM 预检，仍未验证可出片 |

T4 16GB 不作为 Wan 5B 官方基线。Wan A14B 的量化运行、H3 多参考图 `Ref2VA` 和 H3 社区裁剪权重都属于后续独立实验，不能与本表的官方权重结果混记。H3 的完整 2K 工作流部分组件尚依赖 API，本项目只测本地 H3-Base 的 FL2VA。

核对来源：[Wan 官方说明](https://github.com/Wan-Video/Wan2.2)、[LTX 系统要求](https://docs.ltx.io/open-source-model/getting-started/system-requirements/)、[LTX PyTorch API](https://docs.ltx.io/open-source-model/integration-tools/pytorch-api/)、[H3 官方仓库](https://github.com/MiniMax-AI/MiniMax-H3)、[H3 Diffusers 内存方案](https://huggingface.co/docs/diffusers/main/en/api/pipelines/minimax_h3)、[Colab FAQ](https://research.google.com/colaboratory/faq.html)。
