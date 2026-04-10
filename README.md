# Agent Architecture and Environment Abstraction Lab

## Overview

This project implements basic AI agent architectures using Python.
It demonstrates how agents interact with environments and make decisions based on percepts.

The lab is based on concepts from agent-based systems (reflex and model-based agents).

---

## 📂 Project Structure

```
agent_architecture_lab/
│── src/
│   ├── display.py
│   ├── agents.py
│   ├── paper_env.py
│   ├── simple_agent.py
│   ├── model_agent.py
│   ├── enhanced_model_agent.py
│   ├── performance.py
│   ├── compare_agents.py
│   ├── compare_metrics.py
│   └── test_paper_agent.py
│
│── results/
│   └── agent_comparison.png
│
│── requirements.txt
│── README.md
```

---

## Setup Instructions

### 1. Create Virtual Environment

```
python -m venv venv
```

### 2. Activate Environment

```
.\venv\Scripts\activate
```

### 3. Install Dependencies

```
pip install -r requirements.txt
```

---

## How to Run

### Run simple agent test

```
python -m src.test_paper_agent
```

### Compare performance metrics

```
python -m src.compare_metrics
```

### Compare all agents

```
python -m src.compare_agents
```

---

## Implemented Agents

* **Simple Reflex Agent**

  * Makes decisions based only on current state

* **Model-Based Agent**

  * Uses internal state and price trends

* **Enhanced Model Agent**

  * Estimates consumption and predicts future needs

---

## Results

* Performance comparison is saved in:

```
results/agent_comparison.png
```

---

## Key Concepts

* Agent–Environment Interaction
* Reflex vs Model-Based Agents
* Performance Evaluation Metrics
* Simulation of decision-making

---

## Note

This is a lab-based implementation for learning purposes.
