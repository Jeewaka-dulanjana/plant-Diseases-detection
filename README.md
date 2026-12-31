# Plant Disease Detection

Plant leaf disease classification (38 classes) comparing traditional ML, transfer learning and a custom CNN, using Python and TensorFlow.

**Dataset:** [New Plant Diseases Dataset](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset) (Kaggle)

## Deep learning results

Measured on 17,570 images (MobileNetV2 figures come from the benchmark summary).

| Model | Accuracy | Macro F1 |
|---|---|---|
| ResNet50 | 99.31% | 0.9931 |
| DenseNet121 | 99.03% | 0.9902 |
| VGG16 | 98.76% | 0.9876 |
| MobileNetV2 | 97.82% | 0.9765 |
| InceptionV3 | 96.43% | 0.9644 |
| Custom CNN | 90.42% | 0.9044 |

## Traditional machine learning

These used smaller 64x64 grayscale inputs and a smaller sample, so they are not directly comparable with the table above.

| Model | Test accuracy | Macro F1 |
|---|---|---|
| SVM | 48.16% | 0.4672 |
| Random Forest | 42.30% | 0.4030 |
| KNN | 30.00% | 0.2929 |
| K-Means (unsupervised) | 18.50% cluster purity | ARI 0.059 |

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
