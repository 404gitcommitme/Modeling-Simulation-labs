# 🎓 Modeling and Simulation - Laboratory Works

**Complete collection of laboratory assignments covering fundamental concepts and advanced techniques in modeling and simulation using Python**

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Latest-orange.svg)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-Latest-brightgreen.svg)](https://scipy.org/)
[![SimPy](https://img.shields.io/badge/SimPy-Latest-red.svg)](https://simpy.readthedocs.io/)

---

## 📚 Course Overview

This repository contains practical implementations and solutions for the **Modeling and Simulation** course. Each lab explores different modeling paradigms, from deterministic systems to stochastic processes, using Python's scientific computing ecosystem.

---

## 🗂️ Laboratory Works

### 📌 Lab 1: Introduction and General Concepts
**Topics Covered:**
- Fundamental principles of modeling and simulation
- Classification of modeling approaches
- Simulation methodology and workflow
- Introduction to Python scientific computing tools

---

### 📌 Lab 2: Introduction to Programming with Python 3 for Scientific Computing
**Topics Covered:**
- Python fundamentals for scientific applications
- NumPy arrays and vectorized operations
- Matplotlib for data visualization
- Scientific computing best practices

**Key Libraries:**
- `numpy` - Numerical computing
- `matplotlib` - Data visualization
- `scipy` - Scientific algorithms

---

### 📌 Lab 3: Probabilities and Random Number Simulation
**Topics Covered:**
- Probability distributions (uniform, normal, exponential, etc.)
- Pseudo-random number generation
- Statistical sampling techniques
- Random variable transformations

**Key Functions:**
```python
import numpy.random as rnd
rnd.uniform(), rnd.normal(), rnd.exponential()
```

**Skills Developed:**
- Understanding probability theory in practice
- Generating random samples from various distributions
- Statistical analysis of simulated data

---

### 📌 Lab 4: Modeling Dynamical Systems
**Topics Covered:**
- Ordinary Differential Equations (ODEs)
- System dynamics and state-space representation
- Numerical integration methods (Euler, Runge-Kutta)
- Symbolic and numerical ODE solving

**Key Libraries:**
```python
from scipy.integrate import odeint, solve_ivp
import sympy
```

**Applications:**
- Population dynamics
- Mechanical systems
- Electrical circuits
- Chemical reactions

---

### 📌 Lab 5: Solving Problems with Monte-Carlo Simulation
**Topics Covered:**
- Monte-Carlo method principles
- Approximating complex integrals
- Estimating π using random sampling
- Solving optimization problems stochastically

**Key Concepts:**
- Law of Large Numbers
- Variance reduction techniques
- Convergence analysis
- Applications in physics, finance, and engineering

**Example Problems:**
- π estimation
- Multi-dimensional integration
- Risk analysis
- Probabilistic optimization

---

### 📌 Lab 6: Stochastic Processes and Markov Chains
**Topics Covered:**
- Stochastic process fundamentals
- Discrete-time Markov chains
- State transition matrices
- Steady-state analysis
- Random walks and their applications

**Key Concepts:**
- Markov property
- Transition probabilities
- Ergodicity and stationary distributions
- Chapman-Kolmogorov equations

**Applications:**
- Weather modeling
- Queuing systems
- Game theory
- Web page ranking

---

### 📌 Lab 7: Modeling and Simulating Discrete-Event Systems
**Topics Covered:**
- Discrete-event simulation (DES) paradigm
- Event scheduling and processing
- SimPy simulation framework
- Resource modeling and queuing systems

**Key Library:**
```python
import simpy
```

**Concepts:**
- Event-driven simulation
- Process interaction
- Resource allocation
- Performance metrics (waiting time, utilization, throughput)

**Applications:**
- Manufacturing systems
- Service centers (banks, hospitals)
- Communication networks
- Supply chain logistics

---

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.8 or higher
```

### Installation

1. **Clone the repository:**
```bash
git clone git remote add origin https://github.com/404gitcommitme/Modeling-Simulation-labs.git
cd modeling-simulation-labs
```

2. **Install required packages:**
```bash
pip install -r requirements.txt
```

### Required Packages

```txt
numpy>=1.21.0
scipy>=1.7.0
matplotlib>=3.4.0
sympy>=1.9
simpy>=4.0.0
jupyter>=1.0.0
pandas>=1.3.0
```

---

## 📁 Repository Structure

```
modeling-simulation-labs/
├── lab1_introduction/
│   ├── notebook.ipynb
│   └── solutions.py
├── lab2_python_scientific_computing/
│   ├── notebook.ipynb
│   └── exercises.py
├── lab3_probabilities_random_simulation/
│   ├── notebook.ipynb
│  
│  
├── lab4_dynamical_systems/
│   ├── notebook.ipynb
│  
│ 
├── lab5_monte_carlo/
│   ├── notebook.ipynb
│
│  
├── lab6_markov_chains/
│   ├── notebook.ipynb
│ 
│  
├── lab7_discrete_event_systems/
│   ├── notebook.ipynb
│  
│  
├── requirements.txt
└── README.md
```

---

## 🛠️ Usage

### Running Jupyter Notebooks

```bash
jupyter notebook
```

Navigate to the desired lab folder and open the `.ipynb` file.

### Running Python Scripts

```bash
cd lab3_probabilities_random_simulation
python distributions.py
```

---

## 📊 Key Learning Outcomes

By completing these labs, you will be able to:

- ✅ **Model** real-world systems using appropriate mathematical frameworks
- ✅ **Implement** simulations using Python's scientific computing libraries
- ✅ **Analyze** deterministic and stochastic systems
- ✅ **Apply** Monte-Carlo methods to solve complex problems
- ✅ **Simulate** discrete-event systems for performance evaluation
- ✅ **Validate** models through statistical analysis
- ✅ **Optimize** system parameters using simulation techniques

---

## 🎯 Course Topics Summary

| Lab | Topic | Key Methods |
|-----|-------|-------------|
| 1 | Introduction | Modeling concepts |
| 2 | Python Scientific Computing | NumPy, SciPy, Matplotlib |
| 3 | Probabilities & Random Numbers | Distribution sampling, RNG |
| 4 | Dynamical Systems | ODE solving, numerical integration |
| 5 | Monte-Carlo Methods | Stochastic simulation, estimation |
| 6 | Markov Chains | Stochastic processes, transition matrices |
| 7 | Discrete-Event Systems | Event scheduling, SimPy |

---

## 📖 Additional Resources

### Books
- *"Modeling and Simulation: An Application-Oriented Introduction"* by Hans-Joachim Bungartz et al.
- *"Simulation Modeling and Analysis"* by Averill M. Law
- *"Introduction to Probability Models"* by Sheldon M. Ross

### Online Resources
- [NumPy Documentation](https://numpy.org/doc/)
- [SciPy Tutorial](https://docs.scipy.org/doc/scipy/tutorial/)
- [SimPy Documentation](https://simpy.readthedocs.io/)
- [Monte Carlo Methods - MIT OpenCourseWare](https://ocw.mit.edu/)

---

## 🤝 Contributing

Improvements and suggestions are welcome! Please feel free to:
- Report bugs
- Suggest enhancements
- Submit pull requests

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍🎓 Author

**Your Name**
- University: Higher School of Computer Science 08 May 1945 - Sidi Bel Abbès
- Course: Modeling and Simulation
- Academic Year: 2024-2025

---

## ⭐ Acknowledgments

- Course instructors and teaching assistants
- Python scientific computing community
- Fellow students for collaboration and discussions

---

**📧 Contact:** benchetioui.yh@gamil.com  
**🔗 GitHub:** [@404gitcommitme](https://github.com/404gitcommitme)