🔗 Proof-of-Useful-Work (PoUW) using Machine Learning & Federated Learning

📌 Overview

This project presents a Modified Proof of Work (PoW) consensus mechanism that integrates Machine Learning (ML) and Federated Learning (FL) with traditional hashing.
Traditional PoW (used in Bitcoin, Ethereum pre-Merge) is energy-intensive and computationally wasteful, since miners only solve meaningless hash puzzles.
Our approach enhances PoW by allowing miners to train ML models locally in addition to hash computations.
The miner is selected based on highest model accuracy (while still satisfying hash requirements), making mining useful, fairer, and privacy-preserving.

🎯 Objectives

Reduce wasted energy in PoW by contributing to useful ML training.

Improve fairness among miners (not just powerful hardware wins).

Ensure privacy using Federated Learning (no raw data sharing).

Compare Modified PoW vs Original PoW in terms of block creation time, transaction time, fairness, and accuracy.

Provide a prototype implementation with practical results.

🛠️ System Design

🔹 Workflow

Split dataset among nodes.

Each node trains a logistic regression model on local data.

Calculate local accuracy and weights.

Aggregate weights using Federated Averaging (FedAvg) → update global model.

Select miner based on highest accuracy (with hash validation).

Miner creates a block → stores transactions + hash + global model.

Next round begins with the updated global model.

🔹 Key Algorithms

Model Training – Gradient Descent.

Global Model Update – Federated Averaging (FedAvg).

Miner Selection – Highest accuracy node chosen as block producer.

⚡ Implementation

Programming Language: Go

ML Model: Logistic Regression

Federated Learning: FedAvg (model weight aggregation)

Fairness

Traditional PoW → uneven block mining (powerful nodes mined more).

Modified PoW → fairer distribution of block mining across nodes.

✅ Model Accuracy

Accuracy improved as nodes increased (≥70% with >5 nodes).

Shows scalability and effectiveness of federated training

Blockchain Component: Simulated blockchain storing blocks with global model updates

Consensus: Hashing + Accuracy-based miner selection
