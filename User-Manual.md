# User Manual

## Contents
1. [Introduction](#introduction)
2. [System Requirements](#system-requirements)
3. [Installation](#installation)
4. [User Interface](#user-interface)
5. [Basic Functions](#basic-functions)
6. [Running the Simulation](#running-the-simulation)
7. [Performance Evaluation](#performance-evaluation)
8. [Troubleshooting](#troubleshooting)
9. [Frequently Asked Questions](#frequently-asked-questions)
10. [Contact and Support](#contact-and-support)

## Introduction <a name="introduction"></a>
This user manual provides detailed information on the installation and usage of the Unity-based fire truck navigation system. This system utilizes artificial intelligence and reinforcement learning techniques to autonomously navigate fire trucks through urban environments in emergency scenarios.

## System Requirements <a name="system-requirements"></a>
- Operating System: Ubuntu 20.04 or later
- Processor: Intel Core i5 or later
- RAM: 16 GB or more
- Graphics Card: NVIDIA GTX 1060 or later
- Storage Space: 50 GB free space
- Additional Software: Unity (2020.3.0 or later), ROS 2, C# IDE (Visual Studio)

## Installation <a name="installation"></a>
### Step 1: Install Unity
1. Download and install Unity Hub.
2. Use Unity Hub to download and install Unity Editor (2020.3.0 or later).
3. Add relevant packages (ML-Agents Toolkit, etc.) through Unity Hub.

### Step 2: Install ROS 2
1. Open a terminal and install ROS 2 using the following commands:
<img width="394" alt="image" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/77932702/58486cc2-0e3e-4e1b-880c-950a93a9df32">


2. Set up ROS 2 environment variables:
<img width="339" alt="image" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-AI-based-Firefighting-Vehicle/assets/77932702/47545b5f-d93b-43ec-9533-5dfdff18e544">


### Step 3: Install Visual Studio
1. Download and install Visual Studio.
2. During installation, select the Unity development and .NET development workloads.

## User Interface <a name="user-interface"></a>
The system interface consists of the following sections:
- **Main Menu**: Used to start the simulation, configure settings, review performance, and access the user manual.
- **Simulation Screen**: Displays the navigation map, control panel, and data visualization.

## Basic Functions <a name="basic-functions"></a>
- **Starting the Simulation**: Click the "Start Simulation" button from the main menu and select scenario options.
- **Algorithm Settings**: Adjust algorithm parameters in the "Settings" section and save changes.

## Running the Simulation <a name="running-the-simulation"></a>
### Step 1: Scenario Selection
1. Select a scenario from the "Start Simulation" menu.
2. Click the "Start" button.

### Step 2: Simulation Control
- **Start**: Starts the simulation.
- **Stop**: Stops the simulation.
- **Reset**: Resets the simulation to its initial state.

### Step 3: Data Visualization
- Monitor Lidar data and sensor information on the data visualization screen during the simulation.

## Performance Evaluation <a name="performance-evaluation"></a>
### Step 1: Access Performance Reports
1. Enter the "Performance Evaluation" section from the main menu.
2. Review the reports generated after the simulation.

### Step 2: Key Performance Indicators
- **On-Time Arrival Rate**: The percentage of the fire truck arriving at the fire scene on time.
- **Average Travel Time**: The average time taken to reach the fire scene.
- **Number of Collisions**: Number of collisions between the vehicle and the environment.

## Troubleshooting <a name="troubleshooting"></a>
### Common Issues and Solutions
1. **Simulation Won't Start**:
   - Ensure Unity and ROS 2 are correctly installed.
   - Verify that environment variables are properly set.
2. **Data Visualization Issues**:
   - Ensure Lidar and other sensors are functioning correctly.
   - Check that data formats are compatible.

## Frequently Asked Questions <a name="frequently-asked-questions"></a>

## Contact and Support <a name="contact-and-support"></a>