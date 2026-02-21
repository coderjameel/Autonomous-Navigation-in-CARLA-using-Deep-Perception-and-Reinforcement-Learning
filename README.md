# Autonomous Navigation in CARLA using Deep Perception and Reinforcement Learning

## Course:
B.Tech Robotics & Artificial Intelligence  
Course Code: EIE115R01  
Semester IV – Introduction to Artificial Intelligence  
SASTRA Deemed to be University  

---

# Abstract

This project presents an autonomous navigation system designed using a hybrid architecture that combines deep learning-based perception with reinforcement learning-based decision-making. The system operates within the CARLA autonomous driving simulator and is capable of predicting steering, throttle, and braking commands from visual input.

The perception module utilizes a convolutional neural network (CNN) trained on the Udacity Self-Driving Car Dataset to extract meaningful features from raw camera images. The decision-making module models the navigation problem as a Markov Decision Process (MDP) and applies Q-learning (Deep Q-Network) to learn an optimal driving policy.

The project integrates concepts from search theory, probabilistic reasoning, MDPs, and reinforcement learning, aligning fully with the syllabus of the course.

---

# 1. Introduction

Autonomous navigation is a fundamental problem in robotics and artificial intelligence. It involves perception, decision-making, and control under uncertainty.

This project builds an intelligent driving agent capable of:

- Interpreting camera input
- Making navigation decisions
- Learning from environmental feedback
- Operating inside a realistic driving simulator (CARLA)

The system is structured into two layers:

1. Perception Layer (Deep Learning)
2. Decision Layer (Reinforcement Learning using MDP framework)

---

# 2. Intelligent Agent Framework

The system is modeled as an intelligent agent interacting with an environment.

## Agent:
Autonomous driving controller

## Environment:
CARLA simulator

## Sensors:
Front-facing RGB camera

## Actuators:
Steering, Throttle, Brake

The agent follows a perception → decision → action loop.

---

# 3. Dataset and Pretraining

The Udacity Self-Driving Car Dataset was used to pretrain the perception module.

The dataset contains:

- Front camera images
- Steering angle
- Throttle
- Brake
- Speed

The CNN was trained in a supervised regression setting to predict:

[steer, throttle, brake]

This provides initial driving knowledge before reinforcement learning.

---

# 4. Markov Decision Process (MDP) Formulation

The autonomous navigation problem is modeled as a Markov Decision Process defined by:

(S, A, T, R, γ)

## 4.1 State Space (S)

The state is derived from the perception module output.

Two representations are used:

- Image-based feature vector extracted using CNN
- Optional structured features (lane deviation, speed, collision flag)

The state captures sufficient information for decision-making.

## 4.2 Action Space (A)

Discrete action space:

0 – Steer Left  
1 – Steer Right  
2 – Go Straight  
3 – Brake  
4 – Accelerate  

Each action maps to specific control commands:

- Steer ∈ [-1, 1]
- Throttle ∈ [0, 1]
- Brake ∈ [0, 1]

## 4.3 Transition Function (T)

The transition function is stochastic due to:

- Vehicle dynamics
- Environmental variability
- Sensor noise

This aligns with decision-making under uncertainty.

## 4.4 Reward Function (R)

The reward function encourages safe driving:

+1 for staying centered  
-5 for lane deviation  
-100 for collision  
+10 for reaching waypoint  
-0.05 per time step (to encourage efficiency)

## 4.5 Discount Factor (γ)

A discount factor γ ∈ (0,1) is used to prioritize long-term rewards.

---

# 5. Reinforcement Learning Approach

The agent is trained using Q-learning.

## 5.1 Q-learning Update Rule

Q(s,a) ← Q(s,a) + α [ r + γ max Q(s',a') − Q(s,a) ]

Where:

- α = learning rate
- γ = discount factor
- r = reward
- s' = next state

Because the state space is high-dimensional (image-based), a Deep Q-Network (DQN) is used to approximate Q(s,a).

---

# 6. Deep Q-Network (DQN)

The DQN consists of:

- Convolutional layers for feature extraction
- Fully connected layers for Q-value estimation
- Output layer of size 5 (one per action)

Techniques used:

- Experience Replay
- Target Network
- Epsilon-Greedy Exploration

This enables stable learning.

---

# 7. CARLA Integration

The agent interacts with CARLA using the following loop:

1. Capture camera frame
2. Process image using CNN
3. Predict Q-values
4. Select action using epsilon-greedy policy
5. Apply control to vehicle
6. Receive reward
7. Update network

The training continues across episodes until convergence.

---

# 8. Evaluation Metrics

Performance is evaluated using:

- Total episode reward
- Number of collisions
- Lane deviation
- Q-value convergence
- Learning curve (loss vs episode)

Graphs are plotted using matplotlib.

---

# 9. Real-World Inference Mode

After training, the perception + policy network can be used independently.

A webcam-based inference script:

- Captures live camera feed
- Processes image
- Outputs steering, throttle, brake predictions

This demonstrates generalization beyond simulation.

---

# 10. Mapping to Course Outcomes

## Unit I
State-space modeling and intelligent agent framework.

## Unit III
MDP formulation, stochastic transitions, decision under uncertainty.

## Unit IV
Q-learning implementation and reinforcement learning for autonomous robotics.

This project integrates search, uncertainty modeling, and reinforcement learning in a unified robotic system.

---

# 11. Conclusion

This project demonstrates the integration of deep perception and reinforcement learning for autonomous navigation in a simulated environment. By modeling the task as a Markov Decision Process and applying Q-learning, the agent learns to navigate safely under uncertainty.

The system satisfies course objectives and provides practical experience in intelligent agent design, probabilistic reasoning, and reinforcement learning for robotics applications.

---

# Keywords

Autonomous Navigation  
Reinforcement Learning  
Markov Decision Process  
Deep Q-Network  
CARLA Simulator  
Robotics AI  
