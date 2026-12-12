# 换一台本机恢复项目

1. 克隆 [GitHub 仓库](https://github.com/vimson999/colab-wan)：`git clone https://github.com/vimson999/colab-wan.git`。
2. 用保存素材的 Google 账号进入 Colab，确认能挂载同一个 `MyDrive/colab_wan` 文件夹。新机器的浏览器登录是独立的；不要将令牌存入仓库。
3. 打开仓库中的 Notebook。检查 Drive 中 `inputs/`、`models/`、`outputs/` 是否可见；运行 Notebook 第一个资源检查单元，确认实际 GPU、系统内存与磁盘。
4. 用同一张图片和参数复跑时，查看旧 `outputs/<model>/<run_id>/run.json` 中的 revision、尺寸、帧数和 seed。模型或代码版本变化应记为新运行。
5. 结果在 Drive；需要本地编辑时按需下载，不必把大型权重同步到每台本机。

本项目尚未验证跨机器恢复。完成第一次 Colab 运行后，应实际在第二台机器检查一次。
