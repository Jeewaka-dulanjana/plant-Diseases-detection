# Plant Disease Detection

Classifies plant diseases from leaf photos across 38 classes, comparing deep learning with traditional machine learning.

**Dataset:** [New Plant Diseases Dataset](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset) (Kaggle)

## Deep learning results

Measured on 17,570 images.

| Model | Accuracy | Macro F1 |
|---|---|---|
| ResNet50 | 99.31% | 0.9931 |
| DenseNet121 | 99.03% | 0.9902 |
| VGG16 | 98.76% | 0.9876 |
| InceptionV3 | 96.43% | 0.9644 |
| Custom CNN | 90.42% | 0.9044 |

## Traditional machine learning

These used a smaller sample (200 images per class, 64x64 grayscale, 1,520 test images), so they are not directly comparable with the table above.

| Model | Test accuracy |
|---|---|
| KNN | 30% |
| Random Forest | Not yet reported |
| K-Means clustering | Not yet reported |

## Charts

### ResNet50

![ResNet50 confusion matrix](results/deep_learning/resnet50/confusion_matrix_heatmap.png)
![ResNet50 learning curves](results/deep_learning/resnet50/learning_curves.png)

### DenseNet121

![DenseNet121 confusion matrix](results/deep_learning/densenet121/confusion_matrix_heatmap.png)
![DenseNet121 learning curves](results/deep_learning/densenet121/learning_curves.png)

### VGG16

![VGG16 confusion matrix](results/deep_learning/vgg16/confusion_matrix_heatmap.png)
![VGG16 learning curves](results/deep_learning/vgg16/learning_curves.png)

### InceptionV3

![InceptionV3 confusion matrix](results/deep_learning/inceptionv3/confusion_matrix_heatmap.png)
![InceptionV3 learning curves](results/deep_learning/inceptionv3/learning_curves.png)

### Custom CNN

![Custom CNN confusion matrix](results/deep_learning/custom_cnn/confusion_matrix_heatmap.png)
![Custom CNN learning curves](results/deep_learning/custom_cnn/learning_curves.png)

## Folders

- `notebooks/`: training code
- `results/`: classification reports, charts and fold results

Trained model files are not included yet.
