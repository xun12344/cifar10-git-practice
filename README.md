# CIFAR-10 GitHub 入门实操

| 项目 | 信息 |
| --- | --- |
| 班级 | 机器（科创）241 |
| 姓名 | 张巍馨 |
| 学号 | 32414100014 |

本练习使用 PyTorch Tutorials 的 Training a Classifier 笔记本。

## 文件

- cifar10_tutorial.ipynb 包含分类模型的训练、测试和执行输出。
- notes.md 记录输入张量形状、测试正确数和错例。
- LICENSE 保留原始教程的许可证。

## 执行

在安装了 PyTorch、torchvision、matplotlib 和 Jupyter 的 Python 环境中打开 Notebook，依次运行代码单元。首次运行会将 CIFAR-10 数据下载到 data 目录。

本次使用教程中的卷积网络，训练集为50,000张，测试集为10,000张，训练2个epoch，batch_size为4。SGD学习率为0.001，动量为0.9。Windows执行设置为num_workers=0、CPU、2个CPU线程、随机种子42。

## 来源

Notebook 和 LICENSE 使用课件给出的固定版本。

- [PyTorch Training a Classifier](https://github.com/pytorch/tutorials/blob/985b9614dfbd81bfbe188b9f40a47805387bc1aa/_downloads/4e865243430a47a00d551ca0579a6f6c/cifar10_tutorial.ipynb)
- [PyTorch Tutorials LICENSE](https://github.com/pytorch/tutorials/blob/9e8a306f78aaea3dfa867f9d7466f231f3a9c62f/LICENSE)

## 本次实验结果

输入批次张量形状为 `[4, 3, 32, 32]`。在10,000张测试图像上预测正确5553张，准确率为55.53%。各类别准确率和错例记录见 notes.md，图像与训练输出见 Notebook。
