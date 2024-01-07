# Software Design Document

## 1. Introduction
This section serves as the gateway to the Software Design Document (SDD) for our AI-driven fire engine project. It elaborates on the context and the high-level view of the project, providing an overview of the document's layout and summarizing the primary goals, scope, and objectives of the project. This introduction sets the stage for a detailed exploration of the system's design.

## 1.1 Purpose

The purpose of this document is to meticulously outline the design and architectural blueprint of the AI-driven fire engine control system. It acts as a pivotal guide for the development team, stakeholders, and any involved parties, providing a clear understanding of the system's design philosophy, architectural decisions, and the integration of critical technologies such as Unity and ROS 2.

## 1.2 Definitions

This section will provide clear definitions for key technical terms and concepts that are crucial for understanding the SDD. It will include terminology related to artificial intelligence, fire engine operations, emergency response scenarios, the Unity game engine, ROS 2 middleware, Lidar data processing, and other relevant technical jargon. This glossary aims to  ensure clarity and a common understanding of the terms used throughout the document.


## 2. System Overview

This section will present an expansive overview of the AI-driven fire engine system. It will detail the system’s composition, highlighting key components such as the AI and machine learning modules, the simulation environment created in Unity, and the data processing and visualization mechanisms facilitated by ROS 2. The overview will also address how these individual elements synergistically interact within the framework to provide a sophisticated solution for autonomous fire engine navigation and emergency response scenarios.

## 3. System Design

The system design section will offer an in-depth analysis of the architectural choices and design intricacies of the system. This includes a thorough examination of the AI model's structure, focusing on the intricacies of the reinforcement learning algorithms, the integration and processing of Lidar data, and the implementation of these technologies within the simulated environment. Additional focus will be given to the user interface design, ensuring a seamless and intuitive interaction for users. The system’s data flow, integration methods, and overall architecture will be dissected to highlight the system’s robustness, efficiency, and scalability in real-world applications.

## 3.1 Architectural Design

![Architecture Design](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/548d744e-9a0f-4448-b0af-f1e387b9b3df)

## 3.2 Decomposition Description: Class Diagram

![Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/29ef54cf-c92a-42eb-941f-1c688443e577)

## 3.3 System Modeling

## 3.3.1 Autonomous Navigation to Fire

### •	Activity Diagram

![Activity1](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/126a8430-8b97-41ec-a3fb-19b3a38838e5)

### •	Sequence Diagram

![Use Case 1](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/a679f0db-4559-4886-b7d7-01ca027cecd9)


## 3.3.2 Lidar Data Acquisition for City Modeling 

### •	Activity Diagram

![Activity 2](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/c2f213ff-d041-4e20-ad66-5d26db9fef86)

### •	Sequence Diagram

![Use Case 2](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/3ea39781-938c-4b07-b4d2-03f15761d028)


## 3.3.3 Rviz Visualization of Point Cloud

### •	Activity Diagram

![Activity4](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/695d0c28-a447-4048-9f7e-9891cdfc9dcb)

### •	Sequence Diagram

![Use Case 4](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/8f7fcb3b-2c9a-427c-97d7-e925e3333169)


## 3.3.4 Iterative Learning on Encountered Challenges

### •	Activity Diagram

![Activity 10](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/fd25bc8e-4afc-4841-9f64-a23893555c52)

### •	Sequence Diagram

![Use Case 10](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/4e2ed479-0d58-431c-a134-e3c025571602)


## 4. Interface Design

### •	Login Page
![Login Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/d2d5a5b3-ca8b-4cbc-8144-07d079587047)

### •	Simulation Start Page
![Simülation Start Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/0b084f44-7581-4c28-b217-707dda0f72c1)


### •	Simulation View Page
![Simülation View](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/70c31759-9100-411f-9808-9150b2c9b2f6)


### •	Point Cloud View Page
![Point Cloud View](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/137392561/be3534c7-e0f3-4d4d-841b-4cd3f22d1432)
