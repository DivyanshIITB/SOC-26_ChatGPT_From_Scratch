# SoC 56: Building ChatGPT from Scratch — Midterm Report (Weeks 1–5)

A Summer of Code project focused on building a ChatGPT-like language model from scratch, covering foundational data science tools, neural networks, and PyTorch.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Week 1 — Data Science Fundamentals](#week-1--data-science-fundamentals)
- [Week 2 & 3 — Neural Networks](#week-2--3--neural-networks)
- [Week 4 — Advanced Neural Network Concepts](#week-4--advanced-neural-network-concepts)
- [Week 5 — Introduction to PyTorch](#week-5--introduction-to-pytorch)
- [Progress Summary](#progress-summary)

---

## Project Overview

This project is part of the **Seasons of Code (SoC)** program. The goal is to understand and implement a GPT-style language model from the ground up — starting from basic Python and data science tools, progressing through neural networks, and ultimately building a character-level language model using PyTorch.

---

## Week 1 — Data Science Fundamentals

**Focus:** Setting up the necessary data science toolkit and getting comfortable with the core Python libraries used throughout the project.

### Topics Covered

- **Python Refresher** — Revisited core Python syntax, data structures, and functions
- **NumPy** — Array operations, broadcasting, vectorized computation
- **Pandas** — DataFrames, data loading, manipulation, and basic EDA
- **Matplotlib** — Plotting graphs and visualizing data distributions

### Resources Used

- [Python in 1 Hour](https://www.youtube.com/watch?v=kqtD5dpn9C8)
- [Introduction to NumPy](https://www.youtube.com/watch?v=QUT1VHiLmmI)
- [Introduction to Pandas](https://www.youtube.com/watch?v=vmEHCJofslg)
- [Matplotlib Tutorial](https://www.youtube.com/watch?v=DAQNHzOcO5A)

### Key Takeaways

- Got hands-on with NumPy for numerical operations that form the backbone of ML computations
- Learned to load and manipulate datasets using Pandas
- Practiced data visualization with Matplotlib to understand data distributions

---

## Week 2 & 3 — Neural Networks

**Focus:** Building a solid conceptual and mathematical understanding of neural networks — from perceptrons to backpropagation.

### Topics Covered

- What are neural networks and why do they work?
- Forward propagation and activation functions
- Loss functions and gradient descent
- Backpropagation and chain rule
- Improving deep neural networks: hyperparameter tuning, regularization, optimization

### Resources Used

- [StatQuest Neural Networks Playlist](https://www.youtube.com/watch?v=Gv9_4yMHFhI&list=PLblh5JKOoLUICTaGLRoHQDuF_7q2GfuJF) — Videos 74 to 84
- [Andrew Ng ML Specialization — Course 1](https://www.youtube.com/watch?v=vStJoetOxJg&list=PLkDaE6sCZn6FNC6YRfRQc_FbeQrF8BwGI)
- [Andrew Ng ML Specialization — Course 2](https://www.youtube.com/watch?v=ggWLvh484hs&list=PLyoNSC4BT4eVpykPF0Yx8C1Zs50XtD17L)

### Key Takeaways

- Understood the mathematical foundation of how neural networks learn
- Implemented forward and backward passes manually to internalize gradient flow
- Studied regularization techniques (L2, dropout) and optimizers (SGD, Adam)

---

## Week 4 — Advanced Neural Network Concepts

**Focus:** Deepening understanding of neural network architectures and training dynamics, moving towards sequence modeling.

### Topics Covered

- Convolutional Neural Networks (CNNs) — structure and intuition
- Sequence models and the need for architectures that handle context
- More on optimization and training tricks

### Resources Used

- [StatQuest Neural Networks Playlist](https://www.youtube.com/watch?v=Gv9_4yMHFhI&list=PLblh5JKOoLUICTaGLRoHQDuF_7q2GfuJF) — Videos 86 to 91

### Key Takeaways

- Understood how convolutional layers capture local patterns
- Built intuition for why standard feedforward networks fall short for sequence/language tasks
- Laid the conceptual groundwork for the attention mechanism and transformers

---

## Week 5 — Introduction to PyTorch

**Focus:** Transitioning from theoretical understanding to practical implementation using PyTorch — the framework used to build the final GPT model.

### Topics Covered

- PyTorch fundamentals: tensors, autograd, and the computation graph
- Building neural networks using `torch.nn`
- Writing training loops: forward pass, loss computation, backprop, optimizer step
- Working with datasets and dataloaders

### Resources Used

- [Introduction to PyTorch](https://www.youtube.com/watch?v=OIenNRt2bjg)

### Key Takeaways

- Got comfortable with PyTorch's tensor operations and GPU-ready code structure
- Implemented small neural networks end-to-end using PyTorch
- Ready to apply this to building the GPT architecture in the coming weeks

---

## Progress Summary

| Week | Topic | Status |
|------|-------|--------|
| Week 1 | Data Science Tools (NumPy, Pandas, Matplotlib) | ✅ Completed |
| Week 2 | Neural Networks — Fundamentals | ✅ Completed |
| Week 3 | Neural Networks — Optimization & Regularization | ✅ Completed |
| Week 4 | Advanced Neural Network Concepts | ✅ Completed |
| Week 5 | Introduction to PyTorch | ✅ Completed |
| Week 6 | Final Project — GPT from Scratch | 🔜 Upcoming |

---
