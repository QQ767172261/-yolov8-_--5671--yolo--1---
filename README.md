光伏巡检太阳能电池板航拍红外缺陷数据集，并提供使用YOLOv8进行训练的代码。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f5fe7d7d550644de8c30410499444447.png)

### 数据集介绍
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/143cd16afb7b4c7d93438645f17e8eb0.png)

#### 数据集概述
- **数据集名称**：Photovoltaic Inspection Infrared Defect Detection Dataset (PIID)
- **数据类型**：红外图像
- **目标类别**：单类别 - Bypass
- **样本数量**：5671张图片
- **标注格式**：YOLO格式
- **数据增强**：包含数据增强
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6cfbdebee5f543098b651f8ed28a5a50.png)

#### 数据集目录结构
```
PIID/
├── images/
│   ├── train/
│   └── val/
├── labels/
│   ├── train/
│   └── val/
└── data.yaml
```
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/41cef8931b454ee8abd9c5bc30845e73.png)

### 数据集配置文件

创建一个`data.yaml`文件，配置数据集的路径和类别信息：
```yaml
path: ./PIID  # 数据集路径
train: images/train  # 训练集图像路径
val: images/val  # 验证集图像路径

nc: 1  # 类别数
names: ['Bypass']  # 类别名称
```

### YOLOv8训练代码

1. **安装YOLOv8库和依赖项**：
   ```bash
   git clone https://github.com/ultralytics/ultralytics.git
   cd ultralytics
   pip install -r requirements.txt
   ```

2. **训练模型**：
   ```python
   from ultralytics import YOLO

   def train_model(data_yaml_path, model_config, epochs, batch_size, img_size, augment):
       # 加载模型
       model = YOLO(model_config)

       # 训练模型
       results = model.train(
           data=data_yaml_path,
           epochs=epochs,
           batch=batch_size,
           imgsz=img_size,
           augment=augment
       )

       # 保存模型
       model.save("runs/train/photovoltaic_inspection_defect_detection/best.pt")

   if __name__ == "__main__":
       data_yaml_path = 'PIID/data.yaml'
       model_config = 'yolov8s.yaml'
       epochs = 100
       batch_size = 16
       img_size = 640
       augment = True

       train_model(data_yaml_path, model_config, epochs, batch_size, img_size, augment)
   ```

### 详细解释

1. **安装YOLOv8和依赖项**：
   - 克隆YOLOv8仓库并安装所有必要的依赖项。

2. **训练模型**：
   - 导入YOLOv8库。
   - 加载模型配置文件。
   - 调用`model.train`方法进行训练。
   - 保存训练后的最佳模型。

### 运行训练脚本

将上述脚本保存为一个Python文件（例如`train_yolov8_piid.py`），然后运行它。

```bash
python train_yolov8_piid.py
```

### 评估模型

1. **评估模型**：
   ```python
   from ultralytics import YOLO

   def evaluate_model(data_yaml_path, weights_path, img_size, conf_threshold):
       # 加载模型
       model = YOLO(weights_path)

       # 评估模型
       results = model.val(
           data=data_yaml_path,
           imgsz=img_size,
           conf=conf_threshold
       )

       # 打印评估结果
       print(results)

   if __name__ == "__main__":
       data_yaml_path = 'PIID/data.yaml'
       weights_path = 'runs/train/photovoltaic_inspection_defect_detection/best.pt'
       img_size = 640
       conf_threshold = 0.4

       evaluate_model(data_yaml_path, weights_path, img_size, conf_threshold)
   ```

### 详细解释

1. **评估模型**：
   - 导入YOLOv8库。
   - 加载训练好的模型权重。
   - 调用`model.val`方法进行评估。
   - 打印评估结果。

### 运行评估脚本

将上述脚本保存为一个Python文件（例如`evaluate_yolov8_piid.py`），然后运行它。

```bash
python evaluate_yolov8_piid.py
```

### 一键运行脚本

为了实现一键运行，可以将训练和评估脚本合并到一个主脚本中，并添加命令行参数来控制运行模式。

```python
import argparse
from ultralytics import YOLO

def train_model(data_yaml_path, model_config, epochs, batch_size, img_size, augment):
    # 加载模型
    model = YOLO(model_config)

    # 训练模型
    results = model.train(
        data=data_yaml_path,
        epochs=epochs,
        batch=batch_size,
        imgsz=img_size,
        augment=augment
    )

    # 保存模型
    model.save("runs/train/photovoltaic_inspection_defect_detection/best.pt")

def evaluate_model(data_yaml_path, weights_path, img_size, conf_threshold):
    # 加载模型
    model = YOLO(weights_path)

    # 评估模型
    results = model.val(
        data=data_yaml_path,
        imgsz=img_size,
        conf=conf_threshold
    )

    # 打印评估结果
    print(results)

def main(mode):
    data_yaml_path = 'PIID/data.yaml'
    model_config = 'yolov8s.yaml'
    epochs = 100
    batch_size = 16
    img_size = 640
    conf_threshold = 0.4
    augment = True

    if mode == 'train':
        train_model(data_yaml_path, model_config, epochs, batch_size, img_size, augment)
    elif mode == 'eval':
        weights_path = 'runs/train/photovoltaic_inspection_defect_detection/best.pt'
        evaluate_model(data_yaml_path, weights_path, img_size, conf_threshold)
    else:
        print("Invalid mode. Use 'train' or 'eval'.")

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Train or evaluate YOLOv8 on the PIID dataset.")
    parser.add_argument('mode', type=str, choices=['train', 'eval'], help="Mode: 'train' or 'eval'")
    args = parser.parse_args()

    main(args.mode)
```

### 详细解释

1. **命令行参数**：
   - 使用`argparse`库添加命令行参数，控制脚本的运行模式（训练或评估）。

2. **主函数**：
   - 根据传入的模式参数，调用相应的训练或评估函数。

### 运行主脚本

将上述脚本保存为一个Python文件（例如`main_yolov8_piid.py`），然后运行它。

#### 训练模型
```bash
python main_yolov8_piid.py train
```

#### 评估模型
```bash
python main_yolov8_piid.py eval
```

### 总结

通过以上步骤，你可以准备好光伏巡检太阳能电池板航拍红外缺陷数据集，并使用YOLOv8进行训练和评估
