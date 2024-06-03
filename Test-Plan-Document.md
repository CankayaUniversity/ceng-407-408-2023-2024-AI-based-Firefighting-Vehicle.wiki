# Test Plan

##  5.1 Introduction

![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/105132538/7f247f82-c0f7-4118-aa78-6d224676e607)

## 5.1.2 Overview

This project will test the effectiveness of an AI-driven fire engine autonomous control system developed using the Unity game engine and ROS 2. The focus will be on reinforcement learning (RL) techniques applied to navigate fire trucks through urban environments efficiently and safely.

## 5.1.3 Scope

The scope of this document includes the development and implementation of an autonomous fire engine control system. This encompasses AI algorithms, simulation environments, sensor integration, and performance metrics. The document will detail the system's design, functional and non-functional requirements, testing strategies, and evaluation methods.


## 5.1.4 Terminology

![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/105132538/de0f3900-d008-42f3-9d33-0afac9ebe367)


# 5.2 FEATURES TO BE TESTED
##  5.2.1 Autonomous Navigation (AN)
The ability of the AI-driven fire truck to navigate autonomously through urban environments, adhering to traffic rules and avoiding obstacles.
## 5.2.2 Lidar Data Acquisition (LDA)	
The ability of the AI agent to acquire and process Lidar data to create accurate point cloud representations of the environment. This feature includes:
•Capturing high-resolution Lidar data to map the surroundings in 3D.
•Processing Lidar data in real-time to identify and classify objects (e.g., vehicles, buildings, pedestrians).
•Integrating Lidar data with other sensor inputs.
•Continuously updating the point cloud representation to reflect changes in the environment.
## 5.2.3 Emergency Response (ER)
The system's capability to respond to emergency scenarios efficiently, prioritizing the fastest and safest routes to the fire scene. This feature focuses on:
•Rapid route recalculations in response to changing traffic conditions and emergency scenarios.
•Identifying and prioritizing emergency routes that minimize response time while ensuring safety.
•Implementing strategies for navigating through congested areas, road closures, and other obstacles commonly encountered during emergencies.
•Coordinating with emergency services and other vehicles to ensure a clear path to the fire scene.
## 5.2.4 Reinforcement Learning Adaptation (RLA)
The effectiveness of the reinforcement learning algorithms in adapting the fire truck's navigation strategies based on dynamic urban layouts and traffic conditions. This feature evaluates:
•The ability of the RL algorithms to learn from past experiences and improve navigation performance over time.
•Adapting to new and unseen urban layouts, ensuring the fire truck can operate effectively in different environments.
•Ensuring that the RL agent maintains high performance and reliability under varying conditions and scenarios.
##  5.2.5 Performance Metrics Dashboard (PMD)
The functionality of the dashboard to display key performance metrics such as response time, route efficiency, and compliance with traffic rules, allowing users to assess the AI's performance.
## 5.2.6 Real-Time Data Visualization (RTDV)
The ability to visualize the fire truck's movement and Lidar-generated point cloud data in real-time within the simulation environment.
# 5.3 FEATURES NOT TO BE TESTED
•Payment processing
•Hardware compatibility
•Data backup and recovery
•Network security
•Performance under extreme load
•Cross-browser compatibility
These areas require specific resources, configurations, or are typically managed by dedicated teams and will not be tested in this AI-driven fire engine navigation system project.


# 5.4 ITEM PASS/FAIL CRITERIA
A test case is deemed to pass if the actual result matches the expected result as specified in the test case description. Conversely, a test case fails if the actual result deviates from the expected result.
## 5.4.1 Exit Criteria
For the AI-driven fire engine navigation system project to be considered successful and ready for release, the following criteria must be met:
•100% of the test cases are executed.
•95% of the test cases must pass.
•All High and Medium Priority test cases must pass.

