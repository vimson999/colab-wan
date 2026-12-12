# 三模型选型与资源假设

更新：2026-12-12。硬件门槛是**测试前条件**，不是已跑通结论。Colab 资源会随时间和账户状态变化，每次运行先看实际分配值。

| 顺序 | 模型 / 工作流 | 第一轮意义 | 当前方案与限制 |
| --- | --- | --- | --- |
| 1 | Wan 2.2 TI2V-5B / I2V | 最容易建立技术基线 | 官方单卡示例要求至少 24GB 显存；L4 24GB、高内存；官方只接受 `1280*704` / `704*1280` 尺寸档位 |
| 2 | LTX-2.5 distilled / I2V | 比较少步数的原生音画生成 | 官方最低 32GB 显存、32GB RAM、100GB 存储；Notebook 采用 BF16 分组件权重 + `fp8-cast` + CPU offload，首选 A100；L4 只能另行实验 |
| 3 | MiniMax H3 / FL2VA | 首帧约束与原生音画 | 官方 Diffusers INT8 + 分组卸载方案约需 75GB 主机内存；Notebook 门槛 ≥80GiB RAM；普通 L4 高内存配置可能达不到 |

T4 16GB 不作为 Wan 5B 官方基线。Wan A14B 的量化运行、H3 多参考图 `Ref2VA` 和 H3 社区裁剪权重都属于后续独立实验，不能与本表的官方权重结果混记。H3 的完整 2K 工作流部分组件尚依赖 API，本项目只测本地 H3-Base 的 FL2VA。

核对来源：[Wan 官方说明](https://github.com/Wan-Video/Wan2.2)、[LTX 系统要求](https://docs.ltx.io/open-source-model/getting-started/system-requirements/)、[LTX PyTorch API](https://docs.ltx.io/open-source-model/integration-tools/pytorch-api/)、[H3 官方仓库](https://github.com/MiniMax-AI/MiniMax-H3)、[H3 Diffusers 内存方案](https://huggingface.co/docs/diffusers/main/en/api/pipelines/minimax_h3)、[Colab FAQ](https://research.google.com/colaboratory/faq.html)。
