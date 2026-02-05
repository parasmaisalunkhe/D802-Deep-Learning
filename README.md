# CIFAR-10 Image Classification with Convolutional Neural Network (CNN)

## Project Overview  
This project implements a convolutional neural network (CNN) using PyTorch to classify images from the CIFAR-10 dataset. The model is designed with multiple convolutional, pooling, and fully connected layers, leveraging batch normalization and dropout for improved performance and regularization. The goal is to demonstrate the full process of building, training, evaluating, and optimizing a deep learning model for computer vision tasks.

## Contents

- `cifar10_cnn.ipynb` — Jupyter Notebook containing the full implementation, including data preprocessing, model definition, training, evaluation, and visualization.
- `cifar10_full_data.pt` — Processed CIFAR-10 dataset tensors saved for efficient reuse.
- `cifar10_cnn_weights.pth` — Trained model weights saved for loading the trained model without retraining.
- `README.md` — This file, describing the project and instructions.

## Environment and Dependencies

- Python 3.8 or higher
- PyTorch (tested with version 1.13+)
- torchvision
- matplotlib
- seaborn
- scikit-learn

Install dependencies using pip:  
`pip install torch torchvision matplotlib seaborn scikit-learn`


## Usage Instructions

1. **Run the notebook:** Open `cifar10_cnn.ipynb` in Jupyter Notebook or JupyterLab.  
2. **Data Loading and Preprocessing:** The notebook downloads the CIFAR-10 dataset, applies normalization, and prepares data loaders.  
3. **Model Definition:** The CNN architecture is defined with 3 convolutional layers, batch normalization, max pooling, 2 fully connected layers, and dropout.  
4. **Training:** The model trains over 40 epochs using cross-entropy loss and SGD optimizer with momentum and weight decay.  
5. **Evaluation:** After each epoch, the model is evaluated on the test set, tracking accuracy and loss.  
6. **Visualization:** Training loss, training accuracy, test accuracy, and confusion matrix are plotted for performance analysis.  
7. **Saving Artifacts:** The trained model weights and processed data tensors are saved for future use.

## Hyperparameter Tuning

The notebook demonstrates a basic training setup, but users are encouraged to experiment with hyperparameters such as:

- Learning rate
- Batch size
- Momentum
- Weight decay
- Dropout rate

Systematic approaches such as grid search, random search, or Bayesian optimization can be applied to optimize model performance.

## Notes

- The project is intended as a learning tool to understand CNN design, training, and evaluation.
- Training time depends on hardware; a GPU is recommended for faster training.
- The notebook includes inline comments explaining each step for clarity.

## References

Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning*. MIT Press. https://www.deeplearningbook.org/

Paszke, A., Gross, S., Massa, F., et al. (2019). PyTorch: An Imperative Style, High-Performance Deep Learning Library. *Advances in Neural Information Processing Systems*, 32, 8024-8035.

## Contact

For questions or feedback, please contact [Your Name or Email].
