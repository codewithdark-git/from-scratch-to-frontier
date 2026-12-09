# Phase 2: Machine Learning (Weeks 4–6)

This phase lays the foundations of machine learning through two models studied in depth: **linear regression** and **logistic regression**. They are simple enough to derive completely by hand, and they carry every core idea of model training: losses, gradients, backpropagation, optimization algorithms, initialization, and normalization. A logistic regression model is a single neuron, so this phase leads directly into deep learning.

## Week 4: Machine Learning Foundations and Linear Regression

- **What machine learning is:** supervised vs. unsupervised learning, regression vs. classification, the ML workflow, train/validation/test splits
- **The linear model:** hypothesis, parameters, the mean squared error (MSE) loss
- **Closed-form solution:** the normal equation, its geometric view (projection), and its probabilistic view (MLE under Gaussian noise)
- **Gradient descent:** batch, stochastic, and mini-batch gradient descent; the learning rate; convergence
- **Model capacity:** polynomial features, underfitting vs. overfitting, the bias–variance trade-off
- **Evaluation:** MSE, RMSE, MAE, R²
- **From scratch:** linear regression solved two ways (normal equation and gradient descent); plot loss surfaces and the optimization path
- **Tools:** scikit-learn `LinearRegression` and `SGDRegressor`; compare results with your version

## Week 5: Logistic Regression and Classification

- **From regression to classification:** why linear regression fails for classes
- **The sigmoid function** and decision boundaries
- **Binary cross-entropy:** derived from maximum likelihood; why we do not use MSE here
- **Deriving the gradient** of the logistic loss by hand
- **Multi-class classification:** softmax regression and categorical cross-entropy
- **Regularization:** L1 and L2 penalties and their MAP (Bayesian) interpretation
- **Evaluation:** confusion matrix, accuracy, precision, recall, F1, ROC-AUC, calibration, class imbalance
- **From scratch:** binary and softmax logistic regression with gradient descent
- **Tools:** scikit-learn `LogisticRegression`, metrics, and `Pipeline`
- **Project milestone:** project proposal due

## Week 6: How Models Train — Backpropagation, Optimization, Initialization and Normalization

All four topics are taught on linear and logistic regression first, then generalized in Phase 3.

- **Backpropagation:** computational graphs, the chain rule on graphs, forward and backward passes, reverse-mode automatic differentiation, gradient checking
- **Optimization algorithms:** SGD, momentum, Nesterov momentum, AdaGrad, RMSProp, Adam, AdamW; learning-rate schedules (step decay, warmup, cosine decay)
- **Initialization:** zero vs. random initialization, symmetry breaking, why scale matters (preview of Xavier and He initialization)
- **Normalization:** feature scaling (standardization, min–max), how it changes the loss landscape and the speed of convergence (preview of Batch Normalization and Layer Normalization)
- **Regularization in training:** weight decay, early stopping
- **From scratch:** a small autograd engine (micrograd-style) that trains logistic regression; an "optimizer zoo" comparing convergence on the same problem; experiments with initialization and normalization
- **Tools:** PyTorch primer (tensors, `autograd`, `nn.Module`, `DataLoader`, the standard training loop); re-implement logistic regression in PyTorch and match your autograd results
