# Deep Learning Mastery

A structured, hands-on journey to mastering Deep Learning — from mathematical foundations and neural network architectures to PyTorch implementation, model evaluation, and Machine Learning Engineering.

## About This Repository

This repository documents my journey of learning and mastering Deep Learning, with a strong focus on understanding the mathematics behind neural networks, implementing architectures using PyTorch, and developing the engineering skills required to build real-world Machine Learning systems.

The goal is not simply to use pre-built models or memorize equations. I aim to understand how neural networks work internally, why their mathematical operations are designed this way, how they learn through backpropagation, and how to build, train, evaluate, and deploy them effectively.

## Learning Objectives

- Understand the mathematical foundations of Deep Learning.
- Derive and interpret neural network equations instead of memorizing them.
- Understand forward propagation, backpropagation, and gradient computation.
- Study major neural network architectures and their applications.
- Implement neural networks using Python, NumPy, and PyTorch.
- Understand PyTorch modules, tensors, autograd, and model training.
- Compare architectures through controlled experiments.
- Apply proper model evaluation and error analysis techniques.
- Develop production-oriented Machine Learning engineering skills.
- Build complete, reproducible, end-to-end Deep Learning projects.

## Repository Structure

The repository is organized into learning stages. The structure will evolve as new topics and notebooks are added.

```text
deep-learning-mastery/
│
├── 01_Foundations/
│   ├── Neural_Network_Fundamentals/
│   ├── Forward_Propagation/
│   ├── Backpropagation/
│   ├── Gradient_Descent/
│   └── Optimization/
│
├── 02_Neural_Network_Architectures/
│   ├── 01_Feedforward_Neural_Networks/
│   ├── 02_Convolutional_Neural_Networks/
│   ├── 03_Recurrent_Neural_Networks/
│   ├── 04_Long_Short_Term_Memory/
│   ├── 05_Gated_Recurrent_Units/
│   ├── 06_Radial_Basis_Function_Networks/
│   ├── 07_Self_Organizing_Maps/
│   ├── 08_Deep_Belief_Networks/
│   ├── 09_Generative_Adversarial_Networks/
│   ├── 10_Autoencoders/
│   ├── 11_Transformers/
│   ├── 12_Siamese_Networks/
│   ├── 13_Capsule_Networks/
│   └── 14_Spiking_Neural_Networks/
│
├── 03_CNN_Architectures/
│   ├── LeNet/
│   ├── AlexNet/
│   ├── VGG/
│   ├── GoogLeNet_Inception/
│   ├── ResNet/
│   ├── MobileNet/
│   └── U_Net/
│
├── 04_PyTorch_Implementation/
│   ├── 01_Vanilla_RNN/
│   ├── 02_Bidirectional_RNN/
│   ├── 03_LSTM/
│   ├── 04_Bidirectional_LSTM/
│   ├── 05_GRU/
│   ├── 06_Bidirectional_GRU/
│   └── 07_Training_Evaluation_Experiments/
│
├── 05_Training_and_Evaluation/
│   ├── Training_Strategies/
│   ├── Evaluation_Metrics/
│   ├── Hyperparameter_Tuning/
│   ├── Model_Comparison/
│   └── Error_Analysis/
│
├── 06_ML_Software_Engineering/
│   ├── Python_Engineering/
│   ├── Testing_and_Code_Quality/
│   ├── Data_Pipelines/
│   ├── FastAPI_Model_Serving/
│   ├── Docker/
│   └── MLflow_and_CI_CD/
│
├── 07_End_to_End_Projects/
│
├── requirements.txt
└── README.md
```

*Note: This is the planned organization. Folders and notebooks will be added progressively as the corresponding topics are studied.*

## Learning Roadmap

### Stage 1 — Deep Learning Foundations

**Status: Completed**

Topics:

- Neural Network Fundamentals
- Neurons, Layers, Weights, and Biases
- Activation Functions
- Forward Propagation
- Loss Functions
- Gradient Descent
- Backpropagation
- Computational Graphs
- Chain Rule
- Weight Initialization
- Vanishing and Exploding Gradients
- Optimization Fundamentals

### Stage 2 — Neural Network Architectures

**Status: In Progress**

Study the mathematical foundations, internal mechanisms, architecture design, advantages, limitations, and use cases of major neural network architectures.

| Architecture | Status |
|---|---|
| Feedforward Neural Networks (FNN) | Completed |
| Convolutional Neural Networks (CNN) | Completed |
| Vanilla Recurrent Neural Networks (RNN) | Completed |
| Long Short-Term Memory (LSTM) | Completed |
| Bidirectional Vanilla RNN | Completed |
| Bidirectional LSTM | Completed |
| Gated Recurrent Units (GRU) | Completed |
| Bidirectional GRU | Conceptually Completed |
| Radial Basis Function Networks (RBFN) | Planned |
| Self-Organizing Maps (SOM) | Planned |
| Deep Belief Networks (DBN) | Planned |
| Generative Adversarial Networks (GAN) | Planned |
| Autoencoders | Planned |
| Transformers | Planned |
| Siamese Networks | Planned |
| Capsule Networks | Planned |
| Spiking Neural Networks | Planned |

#### Recurrent Neural Networks — Topics Covered

- Vanilla RNN architecture and equations.
- Hidden states and sequential processing.
- Many-to-One and Many-to-Many architectures.
- Backpropagation Through Time (BPTT).
- Vanishing gradient problem.
- LSTM gates and Cell State.
- Forget Gate, Input Gate, Candidate Cell State, and Output Gate.
- Bidirectional RNNs.
- Bidirectional LSTMs.
- GRU architecture and gates.
- Update Gate, Reset Gate, and Candidate Hidden State.
- GRU vs. LSTM.
- Bidirectional GRU concepts.

### Stage 3 — Famous CNN Architectures

**Status: Planned**

A deeper study of influential CNN architectures and their design principles:

- LeNet-5
- AlexNet
- VGG
- GoogLeNet / Inception
- ResNet
- MobileNet
- U-Net

The objective is to understand how CNN architectures evolved and how their design choices address different computer vision problems.

### Stage 4 — PyTorch Implementation

**Status: In Progress**

Move from theoretical understanding to practical implementation using PyTorch.

The implementation approach includes understanding the operations inside each architecture before relying on built-in PyTorch layers.

#### Implementation Roadmap

| Architecture | Status |
|---|---|
| Vanilla RNN | Completed |
| Bidirectional RNN | Completed |
| LSTM | Completed |
| Bidirectional LSTM | Completed |
| GRU | Completed |
| Bidirectional GRU | Next |

For each architecture, the implementation workflow includes:

1. Understanding the relevant PyTorch API.
2. Preparing input data and tensors.
3. Understanding tensor dimensions and shapes.
4. Building the model.
5. Implementing the forward pass.
6. Defining the loss function.
7. Backpropagation and optimization.
8. Training and validation.
9. Model checkpointing.
10. Testing and inference.

Additional focus areas:

- `torch.Tensor`
- `torch.nn.Module`
- `nn.Parameter`
- `torch.autograd`
- `Dataset` and `DataLoader`
- `nn.RNN`, `nn.LSTM`, and `nn.GRU`
- Optimizers and loss functions
- Model saving and loading
- GPU acceleration

### Stage 5 — Training, Evaluation, and Experiments

**Status: Planned**

Develop a deeper understanding of how to train and evaluate Deep Learning models reliably.

Topics:

**Training Strategies**
- Learning Rate Scheduling
- Early Stopping
- Gradient Clipping
- Weight Initialization
- Regularization
- Overfitting and Underfitting

**Evaluation Metrics**
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC

**Experiments and Model Selection**
- Hyperparameter Tuning
- Batch Size Experiments
- Learning Rate Experiments
- Hidden Size Experiments
- Architecture Comparisons
- Training Time and Model Complexity
- Error Analysis

**Comparative Experiments**

- RNN vs. LSTM vs. GRU
- Unidirectional vs. Bidirectional models
- Model performance vs. computational cost

### Stage 6 — Machine Learning Software Engineering

**Status: Planned**

Learn how to transform experimental Machine Learning code into maintainable, testable, reproducible, and deployable software.

| Module | Topics |
|---|---|
| Python Engineering | Project Structure, Modules, Packages, Type Hints, Logging, Configuration |
| Testing & Code Quality | Pytest, Unit Testing, Integration Testing, Coverage, Linting |
| Data Pipelines | Data Validation, Preprocessing, Reproducibility, Data Leakage |
| Model Serving | FastAPI, REST APIs, Pydantic, Inference Endpoints |
| Containerization | Docker, Images, Containers, Deployment Basics |
| Experiment Tracking | MLflow, Parameters, Metrics, Artifacts |
| CI/CD | GitHub Actions and Automated Workflows |

### Stage 7 — End-to-End Deep Learning Projects

**Status: Planned**

Apply the knowledge gained throughout the roadmap to build complete Machine Learning systems.

Each project should demonstrate:

- Problem Definition
- Data Collection
- Data Cleaning and Validation
- Exploratory Data Analysis
- Baseline Models
- Model Development
- Training and Experiment Tracking
- Evaluation and Error Analysis
- Testing
- API Development
- Dockerization
- Deployment
- Documentation and Reproducibility

The objective is to develop projects that demonstrate both Deep Learning knowledge and practical Machine Learning Engineering skills.

## How I Approach Learning

This repository follows a concept-first, implementation-driven approach.

For each major topic, I aim to:

1. Understand the big picture and why the architecture exists.
2. Identify the problem it was designed to solve.
3. Understand the mathematical equations and derive their meaning.
4. Follow the forward pass step by step.
5. Understand how gradients flow during backpropagation.
6. Work through numerical examples and tensor dimensions.
7. Implement the architecture and inspect its internal operations.
8. Use the corresponding PyTorch implementation.
9. Evaluate its behavior through experiments.
10. Document important findings, mistakes, and lessons learned.

## Tools & Technologies

- **Programming Language:** Python
- **Deep Learning Framework:** PyTorch
- **Numerical Computing:** NumPy
- **Data Manipulation:** Pandas
- **Data Visualization:** Matplotlib
- **Development Environment:** Jupyter Notebook
- **Version Control:** Git & GitHub

Additional tools will be introduced as the roadmap progresses.

## Learning Resources

Resources will be documented alongside the relevant notebooks and topics.

Primary references include:

- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [NumPy Documentation](https://numpy.org/doc/)
- [Dive into Deep Learning](https://d2l.ai/)
- [Deep Learning — Ian Goodfellow, Yoshua Bengio, and Aaron Courville](https://www.deeplearningbook.org/)
- [Made With ML](https://madewithml.com/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [MLflow Documentation](https://mlflow.org/docs/latest/index.html)

## Current Progress

The theoretical foundations of Feedforward Networks, CNNs, and the main recurrent architectures have been covered.

The PyTorch implementation stage is currently in progress. Vanilla RNN, Bidirectional RNN, LSTM, Bidirectional LSTM, and GRU implementations have been completed.

**Next milestone:** Bidirectional GRU implementation, followed by deeper training, evaluation, and comparative experiments.

This repository is continuously updated as new concepts, implementations, and experiments are completed.

---

**Learning by understanding. Building by implementing. Improving through experimentation.**