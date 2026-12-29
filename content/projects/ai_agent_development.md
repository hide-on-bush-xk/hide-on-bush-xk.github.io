
---
title: "Autonomous AI Agent for Network Energy Efficiency"
description: "A GenAI-driven agent combining generative AI, deep reinforcement learning, and time-series prediction with a FastAPI backend to optimize power consumption in simulated network environments."
date: 2026-02-15
draft: false
tags: ["AI Agent", "Generative AI", "Deep Reinforcement Learning", "FastAPI", "Python", "Time-Series Prediction"]
showToc: false
---
**Role:** Core Developer & Algorithm Engineer
**Tech Stack:** Python, FastAPI, Generative AI, Deep Reinforcement Learning (DRL), Docker, MariaDB

### System Architecture & Objective

Developed a GenAI-driven autonomous agent, combining generative AI with deep reinforcement learning, to optimize the energy efficiency of large-scale wireless communication systems. The core objective was to formulate power consumption minimization as a Markov Decision Process (MDP) and solve it using advanced Reinforcement Learning algorithms within a strictly software-simulated environment.

### Core Technical Contributions

- **Algorithmic Modeling:** Designed the reward functions and state-action spaces for the agent, utilizing time-series prediction models to anticipate network traffic fluctuations and dynamically adjust simulated sleep modes.
- **Backend Infrastructure:** Architected a robust, high-bandwidth RESTful API utilizing **FastAPI**, serving as the communication bridge between the AI decision-making engine and the simulated network environment.
- **Data Pipeline:** Integrated MariaDB and Doris for high-throughput time-series data storage and real-time retrieval, minimizing I/O blocking during model training.
- **Deployment:** Containerized the entire agent microservice using Docker, ensuring environment consistency and zero-latency deployment across testing nodes.

*Note: All algorithms were evaluated using mathematical models and software simulations focused on next-generation network standards.*
