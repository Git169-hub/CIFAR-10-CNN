## CIFAR-10 CNN Classifier
- Dataset: 50K train / 10K test, 10 classes
- Architecture: 3-block CNN (32→64→128 filters) + Dense head
- Best Test Accuracy: 81.06%
- Hardest class: Cat (66.1%), Easiest: Ship (95.5%)
- Augmentation: RandomHorizontalFlip + RandomCrop
- Optimizer: Adam + ReduceLROnPlateau scheduler
