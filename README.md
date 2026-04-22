# PyTorch CIFAR-10 图像分类项目

这个项目使用一个 notebook 从零实现 CIFAR-10 图像分类流程，主文件是 `cifar10_project.ipynb`。

## 运行环境

建议使用 Python 3，并安装以下依赖：

```powershell
pip install torch torchvision tensorboard pillow
```

如果已经安装 PyTorch 和 torchvision，可以直接跳过安装步骤。

## 运行 notebook

在项目根目录启动 Jupyter：

```powershell
jupyter notebook
```

然后打开：

```text
cifar10_project.ipynb
```

请从上到下依次运行 notebook cell。首次加载 CIFAR-10 时，`torchvision` 会自动把数据下载到 `data/` 目录。

## 训练模型

运行到 `## 8. 训练主流程` 后会开始训练。训练过程会自动创建：

```text
checkpoints/
logs/
```

最佳模型会保存到：

```text
checkpoints/best_model.pth
```

TensorBoard 日志会保存到：

```text
logs/
```

## 查看 TensorBoard

训练完成后，在项目根目录运行：

```powershell
tensorboard --logdir logs
```

然后根据终端提示，在浏览器中打开 TensorBoard 地址，通常是：

```text
http://localhost:6006
```

## 单张图片预测

先确保已经训练并生成：

```text
checkpoints/best_model.pth
```

然后把要预测的图片保存为：

```text
outputs/sample.png
```

回到 notebook，运行 `## 11. 单图预测` 对应 cell。程序会输出预测类别和置信度。

如果模型文件或图片文件不存在，notebook 会打印清晰提示，不会直接抛出难懂的错误。
