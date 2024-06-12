<h3>Table of Contents</h3><ol><li><a rel="noreferrer" href="#introduction">INTRODUCTION</a><ol><li><a rel="noreferrer" href="#version-control">Version Control</a></li><li><a rel="noreferrer" href="#overview">Overview</a></li><li><a rel="noreferrer" href="#scope">Scope</a></li><li><a rel="noreferrer" href="#terminology">Terminology</a></li></ol></li><li><a rel="noreferrer" href="#features-to-be-tested">FEATURES TO BE TESTED</a><ol><li><a rel="noreferrer" href="#autonomous-navigation-an">Autonomous Navigation (AN)</a></li><li><a rel="noreferrer" href="#lidar-data-acquisition-lda">Lidar Data Acquisition (LDA)</a></li><li><a rel="noreferrer" href="#emergency-response-er">Emergency Response (ER)</a></li><li><a rel="noreferrer" href="#reinforcement-learning-adaptation-rla">Reinforcement Learning Adaptation (RLA)</a></li><li><a rel="noreferrer" href="#performance-metrics-dashboard-pmd">Performance Metrics Dashboard (PMD)</a></li><li><a rel="noreferrer" href="#real-time-data-visualization-rtdv">Real-Time Data Visualization (RTDV)</a></li></ol></li><li><a rel="noreferrer" href="#features-not-to-be-tested">FEATURES NOT TO BE TESTED</a></li><li><a rel="noreferrer" href="#item-pass-fail-criteria">ITEM PASS/FAIL CRITERIA</a><ol><li><a rel="noreferrer" href="#exit-criteria">Exit Criteria</a></li></ol></li><li><a rel="noreferrer" href="#references">REFERENCES</a></li><li><a rel="noreferrer" href="#test-design-specifications">TEST DESIGN SPECIFICATIONS</a><ol><li><a rel="noreferrer" href="#ui-interactions">UI Interactions</a></li><li><a rel="noreferrer" href="#client-server-communication">Client-Sever Communication</a></li><li><a rel="noreferrer" href="#backup-and-restore">Backup and Restore</a></li></ol></li><li><a rel="noreferrer" href="#detailed-test-cases">Detailed Test Cases</a></li></ol><hr><h3>INTRODUCTION</h3><h4>Version Control</h4>

Version No | Description of Changes | Date
-- | -- | --
1.0 | First Version | March 28 2024

<h4>Overview</h4><p>This project will test the effectiveness of an AI-driven fire engine autonomous control system developed using the Unity game engine and ROS 2. The focus will be on reinforcement learning (RL) techniques applied to navigate fire trucks through urban environments efficiently and safely.</p><h4>Scope</h4><p>The scope of this document includes the development and implementation of an autonomous fire engine control system. This encompasses AI algorithms, simulation environments, sensor integration, and performance metrics. The document will detail the system's design, functional and non-functional requirements, testing strategies, and evaluation methods.</p>Table of Contents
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
[ITEM PASS/FAIL CRITERIA](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#item-pass-fail-criteria)
[Exit Criteria](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#exit-criteria)
[REFERENCES](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#references)
[TEST DESIGN SPECIFICATIONS](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#test-design-specifications)
[UI Interactions](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#ui-interactions)
[Client-Sever Communication](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#client-server-communication)
[Backup and Restore](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#backup-and-restore)
[Detailed Test Cases](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/wiki/Test-Plan-Document/_edit#detailed-test-cases)
INTRODUCTION
Version Control
Version No	Description of Changes	Date
1.0	First Version	March 28 2024
Overview
This project will test the effectiveness of an AI-driven fire engine autonomous control system developed using the Unity game engine and ROS 2. The focus will be on reinforcement learning (RL) techniques applied to navigate fire trucks through urban environments efficiently and safely.

Scope
The scope of this document includes the development and implementation of an autonomous fire engine control system. This encompasses AI algorithms, simulation environments, sensor integration, and performance metrics. The document will detail the system's design, functional and non-functional requirements, testing strategies, and evaluation methods.