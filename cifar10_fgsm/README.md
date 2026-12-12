# CIFAR-10 对抗样本实验

- [已执行的 Notebook](cifar10_fgsm.ipynb)
- [实验记录单](实验记录单.md)
- [FGSM 前后对照图](fgsm_comparison.png)

使用上一课本组两轮 SGD 训练的 CNN 权重 `cifar_net.pt`。实验评估 CIFAR-10 测试集前 1,000 张，包含四档非定向 FGSM、随机符号对照以及十类循环定向 FGSM。

## 复现

使用 Python 3.12、PyTorch 2.11、torchvision 0.26、Matplotlib 和 Jupyter。安装依赖后，在项目目录运行 `jupyter notebook cifar10_fgsm.ipynb` 并按顺序执行。首次运行将官方 CIFAR-10 下载到 `data/`，也可以用环境变量 `CIFAR10_DATA_DIR` 指向已有的数据根目录。数据集没有打包。模型结构沿用课堂 PyTorch 分类示例，许可证见 [LICENSE](LICENSE)。
