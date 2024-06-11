<h2>Table of Contents</h2><ol><li><a rel="noreferrer" href="#introduction">INTRODUCTION</a><ol><li><a rel="noreferrer" href="#version-control">Version Control</a></li><li><a rel="noreferrer" href="#overview">Overview</a></li><li><a rel="noreferrer" href="#scope">Scope</a></li><li><a rel="noreferrer" href="#terminology">Terminology</a></li></ol></li><li><a rel="noreferrer" href="#features-to-be-tested">FEATURES TO BE TESTED</a><ol><li><a rel="noreferrer" href="#autonomous-navigation-an">Autonomous Navigation (AN)</a></li><li><a rel="noreferrer" href="#lidar-data-acquisition-lda">Lidar Data Acquisition (LDA)</a></li><li><a rel="noreferrer" href="#emergency-response-er">Emergency Response (ER)</a></li><li><a rel="noreferrer" href="#reinforcement-learning-adaptation-rla">Reinforcement Learning Adaptation (RLA)</a></li><li><a rel="noreferrer" href="#performance-metrics-dashboard-pmd">Performance Metrics Dashboard (PMD)</a></li><li><a rel="noreferrer" href="#real-time-data-visualization-rtdv">Real-Time Data Visualization (RTDV)</a></li></ol></li><li><a rel="noreferrer" href="#features-not-to-be-tested">FEATURES NOT TO BE TESTED</a></li><li><a rel="noreferrer" href="#item-passfail-criteria">ITEM PASS/FAIL CRITERIA</a><ol><li><a rel="noreferrer" href="#exit-criteria">Exit Criteria</a></li></ol></li><li><a rel="noreferrer" href="#references">REFERENCES</a></li><li><a rel="noreferrer" href="#test-design-specifications">TEST DESIGN SPECIFICATIONS</a><ol><li><a rel="noreferrer" href="#ui-interactions">UI Interactions</a></li><li><a rel="noreferrer" href="#client-server-communication">Client-Server Communication</a></li><li><a rel="noreferrer" href="#backup-and-restore">Backup and Restore</a></li></ol></li><li><a rel="noreferrer" href="#detailed-test-cases">DETAILED TEST CASES</a></li></ol><h2>INTRODUCTION</h2><h3>Version Control</h3>
Version No | Description of Changes | Date
-- | -- | --
1.0 | First Version | March 28 2024

Table of Contents
[INTRODUCTION](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#introduction)
[Version Control](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#version-control)
[Overview](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#overview)
[Scope](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#scope)
[Terminology](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#terminology)
[FEATURES TO BE TESTED](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#features-to-be-tested)
[Autonomous Navigation (AN)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#autonomous-navigation-an)
[Lidar Data Acquisition (LDA)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#lidar-data-acquisition-lda)
[Emergency Response (ER)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#emergency-response-er)
[Reinforcement Learning Adaptation (RLA)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#reinforcement-learning-adaptation-rla)
[Performance Metrics Dashboard (PMD)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#performance-metrics-dashboard-pmd)
[Real-Time Data Visualization (RTDV)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#real-time-data-visualization-rtdv)
[FEATURES NOT TO BE TESTED](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#features-not-to-be-tested)
[ITEM PASS/FAIL CRITERIA](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#item-passfail-criteria)
[Exit Criteria](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#exit-criteria)
[REFERENCES](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#references)
[TEST DESIGN SPECIFICATIONS](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#test-design-specifications)
[UI Interactions](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#ui-interactions)
[Client-Server Communication](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#client-server-communication)
[Backup and Restore](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#backup-and-restore)
[DETAILED TEST CASES](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#detailed-test-cases)
INTRODUCTION
Version Control
Version No	Description of Changes	Date
1.0	First Version	March 28 2024
Overview
This project will test the effectiveness of an AI-driven fire engine autonomous control system developed using the Unity game engine and ROS 2. The focus will be on reinforcement learning (RL) techniques applied to navigate fire trucks through urban environments efficiently and safely.

Scope
The scope of this document includes the development and implementation of an autonomous fire engine control system. This encompasses AI algorithms, simulation environments, sensor integration, and performance metrics. The document will detail the system's design, functional and non-functional requirements, testing strategies, and evaluation methods.

Terminology
(Terminology definitions if needed)

FEATURES TO BE TESTED
Autonomous Navigation (AN)
The ability of the AI-driven fire truck to navigate autonomously through urban environments adhering to traffic rules and avoiding obstacles.

Lidar Data Acquisition (LDA)
The ability of the AI agent to acquire and process Lidar data to create accurate point cloud representations of the environment.

Emergency Response (ER)
The system's capability to respond to emergency scenarios efficiently, prioritizing the fastest and safest routes to the fire scene.

Reinforcement Learning Adaptation (RLA)
The effectiveness of the reinforcement learning algorithms in adapting the fire truck's navigation strategies based on dynamic urban layouts and traffic conditions.

Performance Metrics Dashboard (PMD)
The functionality of the dashboard to display key performance metrics such as response time, route efficiency, and compliance with traffic rules, allowing users to assess the AI's performance.

Real-Time Data Visualization (RTDV)
The ability to visualize the fire truck's movement and Lidar-generated point cloud data in real-time within the simulation environment.

FEATURES NOT TO BE TESTED
Payment processing, hardware compatibility, data backup and recovery, network security, performance under extreme load, and cross-browser compatibility are not within the scope of this project. These areas require specific resources, configurations, or are typically managed by dedicated teams and therefore will not be tested in this AI-driven fire engine navigation system project.

ITEM PASS/FAIL CRITERIA
A test case is deemed to pass if the actual result matches the expected result as specified in the test case description. Conversely, a test case fails if the actual result deviates from the expected result.

Exit Criteria
For the AI-driven fire engine navigation system project to be considered successful and ready for release, the following criteria must be met:

100% of the test cases are executed.
95% of the test cases must pass.
All High and Medium Priority test cases must pass.
REFERENCES
[Project Report](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Project-report)
TEST DESIGN SPECIFICATIONS
UI Interactions
Features to be Tested:

Autonomous Navigation (UI.AN)
Ensures that the AI-driven fire engine autonomously navigates along a designated route.

Lidar Data Collection (UI.LDA)
Ensures the AI agent collects and processes Lidar data to create an accurate point cloud representation of the environment.

Lidar Data Collection (UI.LDA) Test Cases
TC ID	Requirements	Priority	Scenario Description
UI.AN.01	3.1	High	The fire engine autonomously reaches the destination from a specified starting point.
UI.AN.02	3.1	High	The fire engine adapts to obstacles and road conditions.
UI.AN.03	3.1	Medium	The fire engine determines an alternative route.
UI.AN.04	3.1	High	The fire engine moves in accordance with traffic lights and signs along the designated route.
UI.AN.05	3.1	Medium	The fire engine recalculates the fastest and safest route upon receiving an emergency signal.
Reinforcement Learning Adaptation (UI.RLA)
Evaluates how reinforcement learning algorithms adapt the navigation strategies of the fire engine based on dynamic environmental conditions.

Reinforcement Learning Adaptation (UI.RLA) Test Cases
TC ID	Requirements	Priority	Scenario Description
UI.RLA.01	3.3	Medium	The reinforcement learning algorithm adapts navigation strategies according to environmental conditions.
UI.RLA.02	3.3	Medium	The reinforcement learning algorithm is tested with new learning scenarios.
UI.RLA.03	3.3	High	Evaluate the retraining and adaptation process of the algorithm under changing traffic conditions.
UI.RLA.04	3.3	High	Test the algorithm's performance on different road types (urban, highway, rural).
UI.RLA.05	3.3	Medium	Assess the algorithm's performance and coordination capabilities against multiple agents.
UI.RLA.06	3.3	Low	Evaluate the algorithm's impact on energy efficiency and fuel consumption.
Real-Time Data Visualization (UI.RTDV)
The ability to visualize the movement of the fire engine and the point cloud data generated by Lidar in real-time within the simulation environment.

Real-Time Data Visualization (UI.RTDV) Test Cases
TC ID	Requirements	Priority	Scenario Description
UI.RTDV.01	3.4	Medium	Real-time visualization of the fire engine's movement and point cloud data.
UI.RTDV.02	3.4	Medium	Real-time data is visualized on different devices (tablet, computer).
UI.RTDV.03	3.4	High	Test for seamless and low-latency real-time data streaming.
UI.RTDV.04	3.4	Medium	Evaluate the performance of real-time data transmission under different network conditions (Wi-Fi, LTE, Ethernet).
UI.RTDV.05	3.4	High	Monitor CPU and memory usage during real-time data visualization.
UI.RTDV.06	3.4	Low	Assess the impact of real-time data visualization on user experience through surveys and feedback.
Client-Server Communication
ROS 2 and Ubuntu Integration (CS.RU)
Evaluates the autonomous navigation and data processing capabilities of the fire engine in the ROS 2 and Ubuntu environments.

ROS 2 and Ubuntu Integration (CS.RU) Test Cases
TC ID	Requirements	Priority	Scenario Description
SEC.DS.01	4.5	High	Ensure data is transmitted and stored in an encrypted format.
SEC.DS.02	4.5	Medium	Test the effectiveness of encryption algorithms used for data security.
SEC.DS.03	4.5	High	Verify access control mechanisms for sensitive data.
SEC.DS.04	4.5	Medium	Conduct penetration testing to identify vulnerabilities.
SEC.DS.05	4.5	High	Evaluate the impact of security measures on system performance.
SEC.DS.06	4.5	Low	Assess compliance with data protection regulations.
Backup and Restore
System Backup and Restore (BR.SBR)
Evaluates the system's backup and restore capabilities in case of data loss or system failure.

System Backup and Restore (BR.SBR) Test Cases
TC ID	Requirements	Priority	Scenario Description
BR.SBR.01	5.1	High	Ensure regular backup schedules are adhered to.
BR.SBR.02	5.1	High	Verify the integrity of backup data.
BR.SBR.03	5.1	Medium	Test the system's ability to restore data from backups.
BR.SBR.04	5.1	Medium	Evaluate the backup and restore process's impact on system performance.
BR.SBR.05	5.1	Low	Assess user experience during backup and restore operations.