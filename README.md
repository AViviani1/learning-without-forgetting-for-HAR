# Continual Learning for Human Activity Recognition (HAR)

This repository contains code and resources for exploring **continual learning** techniques, specifically focusing on **class-incremental learning** for Human Activity Recognition (HAR). The main approach implemented is **Learning Without Forgetting (LwF)**, which allows a model to learn new classes over time without losing performance on previously learned classes.

## Project Overview

Continual learning is a machine learning paradigm where a model learns from a stream of data/tasks, incrementally acquiring new knowledge while retaining previously learned information. In class-incremental learning, new classes are introduced sequentially, and the model must adapt without retraining from scratch or forgetting old classes—a challenge known as "catastrophic forgetting."

This project implements and experiments with the Learning Without Forgetting (LwF) technique, which leverages knowledge distillation to preserve knowledge of old classes while learning new ones.

## Algorithm Illustration

The following diagram illustrates the continual learning process for class-incremental learning using the Learning Without Forgetting technique:

![Continual Learning Algorithm](algorithm.png)

## Repository Structure

- `Domotics project Alessandro Viviani Corretto.ipynb` — Main Jupyter notebook containing code and experiments.
- `algorithm.png` — Diagram illustrating the continual learning process.

## Usage

1. Clone this repository.
2. Open the notebook in your preferred Jupyter environment.
3. Follow the instructions and code cells to run experiments and visualize results.

## References
- Zhizhong Li, Derek Hoiem. "Learning without Forgetting." ECCV 2016. [[paper](https://arxiv.org/abs/1606.09282)]
- Continual Learning literature and resources.

## License

This project is licensed under the MIT License.
