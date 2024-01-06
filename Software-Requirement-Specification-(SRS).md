# Software Requirements Specification

## 1.  Introduction

### 1.1 Purpose of this Document
This Software Requirements Specification (SRS) document is crafted to serve as a detailed guide for the development of an AI-driven fire engine autonomous control system, leveraging the Unity game engine and ROS 2. The primary aim of this document is to lay out a clear and concise framework that encompasses all technical and functional aspects of the system. It will cover the application of reinforcement learning (RL) techniques for autonomous control in a simulated environment, ensuring that every stage from design to implementation is well-defined. The document will act as a reference point for the development team, ensuring that the project adheres to its core objectives while navigating the complexities involved in integrating advanced simulation technologies with AI algorithms.

### 1.2 Scope of The Project
The project is focused on developing an AI-driven fire engine autonomous control system within the Unity environment. A significant component of this undertaking involves utilizing reinforcement learning for autonomous control decision-making, tailored to navigate effectively through urban traffic scenarios. This system will be trained in a simulated environment, with a particular emphasis on learning to respond to various traffic conditions and reaching fire scenes efficiently and safely.The integration of Unity and ROS 2 forms a cornerstone of this project. Unity will provide the simulation platform, offering a realistic representation of urban environments and traffic situations. ROS 2, on the other hand, will be instrumental in processing virtual Lidar data. This data is crucial for the AI’s perception system, enabling it to understand and interact accurately with the simulated environment.

A critical aspect of the project is the generation and visualization of point cloud data using ROS 2. This process will provide the necessary environmental details for the AI model, enhancing the realism of the simulation and the effectiveness of the training.

Lastly, the project will be developed on the Ubuntu operating system. This choice is driven by Ubuntu's compatibility with both Unity and ROS 2, ensuring a stable and reliable development environment for the complex integration of these technologies.

In summary, the project aims to combine advanced AI autonomous control strategies with a high-fidelity simulation environment to develop a next-generation fire engine autonomous control system. This system not only has the potential to enhance the effectiveness of emergency response in urban settings but also sets the stage for future innovations in autonomous vehicle technology.


## 2. General Description

Simulation Environment: Utilizing Unity, the project will create a detailed simulation of urban traffic scenarios where the AI model can be trained and tested.

AI Navigation: The core of the project is to develop an AI model that uses reinforcement learning to navigate a fire truck through simulated traffic, learning from each scenario to improve its decision-making.

Lidar Data Integration: Incorporating ROS 2, the project will process and visualize point cloud data generated from virtual Lidar sensors, providing critical environmental insights for the AI.

User Interaction: The system will include interfaces for users to interact with the simulation, observe AI performance, and adjust training scenarios.

Real-World Application: The project aims to develop strategies and techniques that are transferable to real-world fire engine navigation, considering the constraints and dynamics of actual traffic environments.

Technical Framework: Developed on Ubuntu, the project ensures compatibility and efficiency in integrating Unity and ROS 2 for simulation and data processing.

### 2.1 Glossary

<!--StartFragment-->

Term | Definition
-- | --
AI (Artificial Intelligence) | A branch of computer science focused on creating   systems that can perform tasks that typically require human intelligence.
RL (Reinforcement Learning) | An area of machine learning where an AI agent learns   to make decisions by performing actions and receiving feedback from the   environment.
Unity | A cross-platform game engine widely used for   developing interactive 3D applications, including simulations and games.
ROS (Robot Operating System) | An open-source robotics middleware suite, used for   building complex robotic applications.
Lidar (Light Detection and Ranging) | A remote sensing method that uses light in the form of   a pulsed laser to measure distances.
Point Cloud | A set of data points in space, often produced by 3D   scanners like Lidar, representing a physical object or space.
Ubuntu | An open-source operating system based on Linux, known   for its stability and widespread use in various computing environments.
User | An individual or a system that interacts with the   software application, in this context, the personnel or systems engaging with   the fire engine navigation system.
Actor | In software and system engineering, an actor   represents an entity that interacts with the system (e.g., a user, a device,   or an external system).
Agent | In the context of AI and machine learning,   particularly in reinforcement learning, an agent is an entity that makes   decisions based on observations from the environment, seeking to achieve   certain goals.
Python | A high-level, interpreted programming language known   for its simplicity and readability, widely used in software development,   including AI and machine learning applications.

<!--EndFragment-->



### 2.2 User Characteristics

Technical Proficiency: Users are expected to have a basic understanding of AI and machine learning concepts, particularly in reinforcement learning, to effectively interact with the system.

Familiarity with Simulation Tools: Users should be comfortable working with simulation environments, especially those familiar with Unity for real-time simulations.

Understanding of Robotics Concepts: Knowledge of robotics, particularly familiarity with ROS (Robot Operating System), is beneficial for users, especially when dealing with point cloud data and Lidar information.

Problem-Solving Skills: Users should possess strong analytical and problem-solving skills to interpret the system's outputs and make informed decisions during simulations.

Adaptability: As the system involves a blend of advanced technologies, users should be adaptable and open to learning new tools and interfaces.

### 2.3 Overview of Functional Requirements

AI-Driven Autonomous Navigation: The system must be able to autonomously navigate a fire truck through urban environments using reinforcement learning techniques.

Real-Time Traffic Simulation: Utilize the Unity engine to simulate real-time, dynamic traffic scenarios, providing a realistic training environment for the AI model.

Scalability and Upgradability: Design the system to be scalable for different urban environments and upgradable as new AI techniques and simulation technologies evolve.

Reliable Communication Protocols: Establish reliable communication protocols between the Unity environment, ROS 2, and any other integrated systems or sensors, ensuring seamless data transfer and synchronization.

### 2.4 General Constraints and Assumptions
Constraints:

Hardware Limitations: The system's performance is subject to the capabilities of the hardware used for simulation and data processing, particularly for handling complex AI algorithms and high-resolution simulations in Unity.

Software Compatibility: The integration of Unity with ROS 2 and other software tools must be compatible with the chosen Ubuntu operating system.
Real-Time Processing: Achieving real-time data processing and decision-making within the simulation can be constrained by computational power and system optimization.

Scalability Limits: The scalability of the system may be limited by technological and resource constraints, affecting its adaptability to different urban environments or more complex scenarios.

Assumptions:

User Proficiency: It is assumed that users interacting with the system will have a basic understanding of AI, Unity, and ROS 2.

Availability of Data: The system assumes the availability of necessary data, including traffic patterns and Lidar sensor data, for effective simulation and training.

Consistency in Simulation Environment: The simulation environment in Unity is assumed to consistently replicate real-world traffic conditions and scenarios for effective AI training.

## 3.Specific Requirements
### 3.1 Interface Requirements

### 3.1.1 User Interface

Real-Time Data Visualization: Implement features for real-time visualization of the simulation, including the movement of the fire truck, traffic conditions, and Lidar-generated point cloud data.

Performance Metrics Dashboard: A dashboard displaying key performance metrics such as response time, route efficiency, and compliance with neural networks and algorithms, allowing users to assess the AI's performance.

### 3.1.2 Hardware Interface

Computing Power: Adequate computing power is required to handle the AI algorithms, Unity simulations, and ROS 2 data processing, which may involve high-performance CPUs and GPUs.

Sensor Integration: Compatibility with virtual and, potentially, real Lidar sensors for gathering environmental data within the simulation and in real-world testing scenarios.

Network Capabilities: Adequate network hardware to ensure stable and fast data transfer, especially important for real-time simulations and cloud-based data processing.

Peripheral Support: Support for various peripherals such as monitors for visualization, input devices (keyboard, mouse), 

### 3.1.3 Software Interface

Unity Engine Compatibility: Ensure compatibility with the latest or most stable version of the Unity engine for creating and running the simulations.

ROS 2 Integration: Seamless integration with ROS 2 for handling Lidar data and point cloud processing.

AI and Machine Learning Libraries: Incorporation of necessary AI and machine learning libraries, particularly those relevant to reinforcement learning.

Operating System Support: Ensure system compatibility with the Ubuntu operating system, including necessary drivers and software dependencies.

### 3.1.4 Communication Interfaces

Data Transfer Protocols: Establish robust data transfer protocols for the seamless flow of information between Unity, ROS 2, and any other integrated systems.

API Integration: Develop or integrate APIs (Application Programming Interfaces) for efficient communication between different software components and external data sources.

Security Protocols: Implement secure communication protocols to protect data integrity and privacy, especially when transferring data over networks.

Real-Time Communication Support: Ensure that communication interfaces can handle real-time data exchange with minimal latency for effective simulation 
and AI performance monitoring.

### 3.2 Detailed Description of Functional Requirements

### 3.2.1 Template for Describing Functional Requirements

For each functional requirement of the AI-driven fire engine navigation system, the following template will be used:

Requirement Name: A clear and concise name for the requirement.

Description: A detailed description of the requirement, explaining what it entails and its purpose within the system.

Priority: The level of importance of the requirement (e.g., High, Medium, Low).

Inputs: Any inputs required for the requirement to function (e.g., data types, user actions).

Processing Steps: A step-by-step breakdown of how the requirement will be processed within the system.

Outputs: The expected outputs or results from the requirement once processed (e.g., visual data, decision outcomes).

Dependencies: Any other system components or requirements that this requirement depends on to function properly.

### 3.3 Non-Functional Requirements

Performance: The system must process data and perform simulations in real-time, maintaining high responsiveness and accuracy in AI-driven navigation.

Reliability: The system should function consistently under varying conditions, providing stable and dependable AI navigation capabilities.

Usability: The user interface and overall system design should be user-friendly, allowing easy navigation and interaction for users of varying technical backgrounds.

Scalability: The system should be scalable, capable of handling increased loads, and adaptable to various urban environments and emergency scenarios.

Maintainability: The system should be easy to maintain and update, with clear documentation and modular design for future enhancements.

Security: Data security measures must be in place to protect sensitive information processed by the system, including user data and simulation results.

Compatibility: The system must be compatible with the necessary hardware and software environments, ensuring seamless integration and operation.

Portability: The design should allow for the potential portability of AI strategies from the simulated environment to real-world applications.

Compliance: The system should comply with relevant legal and ethical standards, particularly concerning data handling and AI deployments.

Accessibility: The system should be accessible to users with different abilities, incorporating design considerations for broader user inclusivity.

## 4.Analysis-UML

### 4.1 Use Cases

<!--StartFragment-->

Field | Description
-- | --
 Use Case Number  | Use Case 1 
Use Case Name | Autonomous Navigation to Fire
Actor  | Autonomous Agent
Description | The AI agent autonomously navigates to the location of a fire within the simulated city environment, using reinforcement learning to choose the best path without deviating from its lane and adhering to traffic rules.
Precondition |   Simulation running, fire location identified.
Scenario | Agent receives fire alert, calculates optimal route, navigates to location.
Postcondition |  Agent arrives at fire location.
Exceptions |   Route blocked, sensor malfunction.

 
<!--EndFragment-->

<!--StartFragment-->

Field | Description
-- | --
 Use Case Number  | Use Case 2
Use Case Name |  Lidar Data Acquisition for City Modeling
Actor  | Autonomous Agent with Lidar
Description | While navigating, the agent uses its Lidar sensor to collect point cloud data, which is then used to model the city within the simulation. This data collection is critical for demonstrating the feasibility of RL techniques in real-world applications.
Precondition |   Lidar operationaln identified.
Scenario | Agent navigates city, Lidar scans environment, data processed for 3D city model ( Point Clouds).
Postcondition |  3D city model updated.
Exceptions |   Data corruption, Lidar failure.

 
<!--EndFragment-->

<!--StartFragment-->

Field | Description
-- | --
 Use Case Number  | Use Case 3
Use Case Name |  Reinforcement Learning Adaptation
Actor  | AI System
Description | The system utilizes reinforcement learning to adapt the agent's navigation strategies in response to dynamic traffic patterns and urban layouts, improving its decision-making over time.
Precondition |  Initial learning parameters set
Scenario | Agent learns and adapts behavior
Postcondition |   Improved navigation efficiency
Exceptions |   Learning algorithm converges poorly.

 
<!--EndFragment-->

<!--StartFragment-->

Field | Description
-- | --
 Use Case Number  | Use Case 4
Use Case Name |  Rviz Visualization of Point Cloud
Actor  | User, System
Description | Users can visualize the point cloud data generated by the agent's Lidar sensor in Rviz running on ROS 2 within an Ubuntu environment, allowing for detailed observation and analysis of the simulated city's structure.
Precondition |  Rviz running on Ubuntu with ROS 2
Scenario | User requests point cloud display, Rviz renders Lidar data
Postcondition |   User views and analyzes point cloud
Exceptions |   Incompatible data format, visualization errors

 
<!--EndFragment-->

<!--StartFragment-->

Field | Description
-- | --
 Use Case Number  | Use Case 5
Use Case Name |   Emergency Route Optimization
Actor  | Autonomous Agent
Description |  This use case ensures the AI system can process current traffic conditions to find the most efficient path to the emergency, taking into account various road factors.
Precondition |   Fire reported, traffic data updated
Scenario | Agent computes fastest safe route, navigates to fire avoiding congestion
Postcondition |   Optimal path taken, fire reached promptly
Exceptions |    Unexpected road closures

 
<!--EndFragment-->

<!--StartFragment-->

Field | Description
-- | --
 Use Case Number  | Use Case 6
Use Case Name | Reactive Navigation to Sudden Obstacles
Actor  |  Autonomous Agent
Description |  The AI agent must dynamically adjust its path in real-time upon encountering unexpected obstacles to maintain safety and continue towards its destination.
Precondition |   Agent en route to fire
Scenario | Sudden obstacle detected, Agent recalculates route dynamically
Postcondition |    Obstacle avoided, route readjusted
Exceptions |    Sensor blind spots, delayed obstacle detection

 
<!--EndFragment-->

<!--StartFragment-->

Field | Description
-- | --
 Use Case Number  | Use Case 7
Use Case Name |  Integration with Real-World Mapping Systems
Actor  |  Autonomous Agent
Description | Testing and ensuring that the simulated environment can integrate with real geographic data to accurately reflect real-world locations and enhance training fidelity.
Precondition |    Simulated environment ready
Scenario | Integrator tests compatibility with real-world mapping systems, aligns simulation data with real geography
Postcondition |    Simulation accurately reflects real-world locations
Exceptions |    Misalignment issues, geographic data discrepancies

 
<!--EndFragment-->

<!--StartFragment-->

Field | Description
-- | --
 Use Case Number  | Use Case 8
Use Case Name |  Lidar-Based Distance Measurement for Emergency Navigation
Actor  |  Autonomous Agent
Description | The AI agent uses its Lidar sensor to measure distances and detect the proximity of objects while navigating to an emergency. This functionality is crucial for avoiding collisions and determining the best path in real-time.
Precondition |    The agent is activated, and the Lidar sensor is operational.
Scenario | 1. The agent receives a navigation request. 2. Lidar sensor initiates scanning. 3. Distance and proximity data are collected. 4. The agent processes this data to navigate safely.
Postcondition |    The agent successfully avoids obstacles and reaches the destination without incident.
Exceptions |   Lidar sensor failure, inaccurate data due to environmental factors (e.g., smoke, heavy rain).

 
<!--EndFragment-->

<!--StartFragment-->

Field | Description
-- | --
 Use Case Number  | Use Case 9
Use Case Name | Advanced Sensor Integration for Obstacle Detection and Analysis
Actor  |   AI Agent
Description |  This scenario details the AI agent's process of detecting environmental obstacles using advanced sensors (e.g., Lidar, infrared) and calculating a safe path based on this information. The agent processes environmental data in real-time and uses a complex decision tree to determine the optimal route, including detailed analysis of the size, location, and potential impact of obstacles.
Precondition |    AI agent active, sensors operational.
Scenario | 1. Agent collects sensor data. 2. Data processed through predetermined algorithms. 3. Optimal route calculated and applied.
Postcondition |    Agent safely navigates around detected obstacles.
Exceptions |    Sensor malfunctions, data processing errors.
 
<!--EndFragment-->

<!--StartFragment-->

Field | Description
-- | --
 Use Case Number  | Use Case 10
Use Case Name | Iterative Learning on Encountered Challenges
Actor  |   AI Agent
Description |  The AI agent applies an iterative learning process to each challenge encountered. In each new scenario, the agent improves its decisions based on past experiences using its algorithm (e.g., Q-learning or Deep Q Networks). This process involves analyzing the relationship between each decision and its outcome and optimizing its strategy for similar future situations.
Precondition |  AI agent encounters various challenges.
Scenario | 1. Agent records encountered challenges. 2. Learning process occurs after each event. 3. Agent improves its strategy for future similar situations.
Postcondition |  Enhanced decision-making ability of the AI agent.
Exceptions |  Situations where the algorithm falls short, insufficient training data.
 
<!--EndFragment-->

### 4.1.1 Use Case Diagram

### 4.1.2 Describe Use Cases

### 4.2 Functional Modeling (DFD)

### 4.2.1 DFD Diagrams (Level-0, Level-1, Level-2)

###  4.2.2 Data Dictionary

Terms and Abbreviations: 

AI (Artificial Intelligence): A field of computer science focused on creating systems that can perform tasks requiring human intelligence. 

RL (Reinforcement Learning): A machine learning area where an AI agent learns to make decisions by interacting with its environment. 

Unity: A cross-platform game engine widely used for developing interactive 3D applications, simulations, and games. 

ROS (Robot Operating System): An open-source robotics middleware suite used for building complex robotic applications. 

Data Elements and Descriptions: 

Lidar (Light Detection and Ranging): A remote sensing method used for distance measurement. In the project, it's used for collecting environmental data with 3D scanners. 

Point Cloud: A set of data points in space, often produced by 3D scanners like Lidar, representing a physical object or space. 

AI Agent: An entity controlled by artificial intelligence in your project. 

Ubuntu: An operating system; your project will be developed on this OS. 

User Interface: The interface allowing users to interact with the system. 

Data Stores and Descriptions: 

Sensor Data Repository: Stores raw and processed sensor data such as Lidar data. 

Fire Database: Stores data related to fires, such as fire locations. 

Workflows and Descriptions: 

AI-Driven Autonomous Navigation: The system's ability to autonomously navigate to a fire location. 
# 5.Conclusion

The conclusion of this project on AI-driven fire engine navigation highlights its comprehensive study and future potential. Integrating Unity and ROS 2, along with processing Lidar sensor point cloud data, forms the foundation for efficiently navigating complex urban traffic scenarios. This technological integration enables the project to transition from theory to practical, real-world applications. The use of AI and reinforcement learning techniques in real-time traffic and emergency response scenarios opens doors to revolutionary advancements in these fields. The project meticulously addresses both functional and non-functional requirements to maximize performance, reliability, usability, and scalability. Overall, this project marks significant progress in autonomous navigation and emergency management, laying a solid groundwork for future developments in these technologies.

# 6.References or Resources Used

[Advance your robot autonomy with ROS 2 and Unity](https://blog.unity.com/engine-platform/advance-your-robot-autonomy-with-ros-2-and-unity)

[ROS2Learn: a reinforcement learning framework for ROS 2](https://ar5iv.labs.arxiv.org/html/1903.06282)

[Unity ML-Agents](https://unity.com/products/machine-learning-agents)

[Reinforcement Learning: A Survey](https://www.jair.org/index.php/jair/article/view/10166/24110)


