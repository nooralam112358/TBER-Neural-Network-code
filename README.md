# Neural-Network Study of Nuclear Ground-State Spin Distributions in TBRE

## 1. Research Background

The Two-Body Random Ensemble (TBRE) provides an interesting framework for studying statistical properties of nuclear ground states. In this approach, two-body interaction matrix elements are randomly generated and used in shell-model calculations.

Despite the randomness of these interactions, nuclear shell-model calculations reveal recurring statistical patterns. One well-known example is the frequent dominance of spin-zero ground states in even-even nuclei.

This raises an important question:

**Can a neural network learn the statistical relationship between random two-body interactions and nuclear ground-state spin?**

The collaborative research investigated this question using shell-model calculations and different neural-network approaches. The main focus was not only to predict individual ground-state spins but also to examine whether neural networks could reproduce the statistical properties and correlations observed in the shell model.

## 2. Research Objectives

The main objectives of the study were:

- To investigate whether neural networks can learn ground-state-spin patterns from random two-body interaction matrix elements.
- To study the relationship between two-body interaction matrix elements \(G^J\) and nuclear ground-state spin \(I\).
- To compare different neural-network approaches for ground-state-spin classification.
- To examine how network architecture and input-feature selection affect classification performance.
- To investigate whether neural networks can reproduce the statistical properties obtained from shell-model calculations.

The published study considered six nuclear model spaces:

- \((f_{7/2})^4\)
- \((h_{11/2})^4\)
- \(^{18}\mathrm{Ne}\)
- \(^{20}\mathrm{Ne}\)
- \(^{22}\mathrm{Ne}\)
- \(^{46}\mathrm{Ca}\)

Approximately 100,000 TBRE samples were used in the published study.

## 3. Neural-Network Approaches in the Published Study

Four neural-network approaches were investigated and compared:

- **Fully Connected Neural Network (FCNN):** The main classification model adopted in the study. It used one hidden layer with 32 neurons, ReLU activation and a Softmax output layer.
- **Bayesian Neural Network (BNN):** Investigated using Bayesian sampling of network weights and biases, together with variational inference.
- **Convolutional Neural Network (CNN):** Examined as an alternative architecture for extracting features from the input data.
- **Recurrent Neural Network (RNN):** Investigated to compare its classification performance with the other approaches.

The fully connected network was selected as the adopted model. Although the BNN and RNN achieved comparable prediction accuracy, the adopted network offered faster training and lower computational requirements. The CNN showed comparatively lower performance.

**Repository note:** The published paper discusses all four approaches. However, this repository contains selected TBRE-related notebooks and does not include the implementation notebooks for the CNN and RNN experiments.

## 4. Repository Structure and Computational Work

This repository presents selected computational notebooks associated with the TBRE component of the collaborative research. The included materials focus on data preparation, binary classification experiments, MLP configurations and Bayesian neural-network implementation.

TBER-Neural-Network/
│
├── 01_Data_Preparation/
│   ├── j11_data_preparation.ipynb
│   ├── j7_data_preparation.ipynb
│   ├── pf6_data_preparation.ipynb
│   ├── sd2_data_preparation.ipynb
│   ├── sd4_data_preparation.ipynb
│   └── sd6_data_preparation.ipynb
│   
│
├── 02_Binary_softmax/
│   ├── j11_binary_softmax.ipynb
│   ├── j7_binary_softmax.ipynb
│   ├── pf6_binary_softmax.ipynb
│   ├── sd2_binary_softmax.ipynb
│   ├── sd4_binary_softmax.ipynb
│   └── sd6_binary_mlp.ipynb
│
├── 03_Binary_MLP/
│   ├── j11_binary_mlp.ipynb
│   ├── j7_binary_mlp.ipynb
│   ├── pf6_binary_mlp.ipynb
│   ├── sd2_binary_mlp.ipynb
│   ├── sd4_binary_mlp.ipynb
│   └── sd6_binary_mlp.ipynb
│   
│
├── 04_MLP_Hidden_layers/
│   ├── j11_binary_mlp_hidden.ipynb
│   ├── j7_binary_mlp_hidden.ipynb
│   └── sd2_binary_mlp_hidden.ipynb
│   
│
├── 05_Bayesian_NN/
│   ├── j7_bayesian_neural_network.ipynb
│   
│
├── README.md
└── requirements.txt

### 4.1 Scope of This Repository

This repository contains selected code files related to my work on the Two-Body Random Ensemble (TBRE) component of the collaborative research.

The overall research involved additional computational work, code and materials beyond the TBRE component. Those materials, including work outside my selected contribution, are not included here. The datasets used in these computational experiments are not included in this repository.

Therefore, this repository should be understood as a selected collection of TBRE-related computational work, rather than the complete codebase of the collaborative research. 

The following folders represent the main stages and approaches covered by the included notebooks.


### 01_Data_Preparation

This folder contains data-preparation notebooks for six model spaces:

- j7
- j11
- pf6
- sd2
- sd4
- sd6

The notebooks organize the TBRE data and prepare input features and target labels for subsequent classification experiments.

The preparation workflow includes separating samples according to whether their nuclear ground state has zero spin or non-zero spin.

### 02_Binary_softmax

This folder contains Softmax-based binary classification experiments across six model spaces.

The models use two-body interaction features as inputs and distinguish between two classes:

- Zero-spin ground state (\(I=0\))
- Non-zero-spin ground state (\(I\neq 0\))

The notebooks include model training procedures and recorded performance outputs.

### 03_Binary_MLP

This folder contains binary classification experiments using Multilayer Perceptron (MLP) models implemented with scikit-learn.

The experiments investigate the ability of MLP-based classifiers to distinguish between zero-spin and non-zero-spin ground states across different TBRE model spaces.

### 04_MLP_Hidden_layers

This folder contains additional MLP experiments focusing on hidden-layer configurations.

Different hidden-layer sizes were investigated for the j7, j11 and sd2 model spaces to examine how network architecture influences classification performance.

### 05_Bayesian_NN

This folder contains a Bayesian Neural Network implementation for the j7 model space.

The implementation uses PyTorch and Pyro. The notebook includes:

- Four input features
- One hidden layer containing nine neurons
- Five output classes
- Bayesian neural-network modelling and prediction

The saved notebook output reports a test accuracy of 94%.

Unlike the binary classification experiments in the Softmax and MLP folders, this notebook addresses a five-class prediction task.

## 5. My Role as a Research Collaborator

I contributed to the computational part of this collaborative research, focusing on the TBRE-related work represented in this repository.

My selected computational work includes working with TBRE datasets, exploring classification approaches, examining neural-network configurations and analysing model performance.

The notebooks included here provide examples of the computational work associated with my contribution. They do not represent every experiment or implementation carried out by all collaborators during the overall research.

## 6. Main Findings of the Published Research

The published study reported several important findings:

1. The fully connected neural network was selected as the adopted classification model among the four compared approaches.
2. The BNN and RNN achieved prediction accuracies comparable to the adopted network, whereas the CNN performed less well.
3. The adopted network achieved high prediction accuracy in relatively simpler model spaces. For example, the reported accuracies were 98% for \((f_{7/2})^4\) and 97% for \((h_{11/2})^4\).
4. Spearman correlation-based feature selection showed that removing input features reduced prediction performance in the investigated model spaces.
5. Increasing the number of hidden layers or neurons did not produce significant improvements in the overall classification performance.
6. The neural network reproduced important statistical relationships, including the \(G-I\) correlations and ground-state-spin probability distributions \(P_I\), in comparison with shell-model calculations.

An important outcome was that neural networks could capture statistical relationships between random two-body interactions and nuclear ground-state spin. In particular, the study demonstrated that a neural network could reproduce important statistical features of the ground-state-spin distribution, rather than simply making individual classification predictions.

At the same time, the study showed that accurately predicting individual ground-state spins remains challenging, particularly in more complex model spaces.

## 7. Publication

Deng Liu, Noor A. Alam, Zhen-Zhen Qin, and Lei Yang,

**"Neural network study of the nuclear ground-state spin distribution within a random interaction ensemble."**

*Nuclear Science and Techniques*, 35, Article 64 (2024).

- DOI: https://doi.org/10.1007/s41365-024-01424-2
- arXiv: https://arxiv.org/abs/2402.11278

This repository presents selected computational materials associated with the TBRE component of the collaborative research. For the complete scientific methodology, detailed model comparisons and published results, please refer to the original research article.