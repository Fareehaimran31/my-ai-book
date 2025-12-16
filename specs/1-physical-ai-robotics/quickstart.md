# Quickstart Guide: Physical AI & Humanoid Robotics Book

## Prerequisites

Before starting with the course materials, ensure your system meets these requirements:

- **Operating System**: Ubuntu 22.04 LTS (recommended) or Windows 10/11 with WSL2
- **Python**: Version 3.8 or higher
- **Hardware**: GPU with at least 4GB VRAM (for simulation), 8GB+ RAM, 50GB+ free disk space
- **Development Tools**: Git, Docker (optional but recommended)

## Environment Setup

### 1. Install ROS 2 Humble Hawksbill

For Ubuntu:
```bash
# Add ROS 2 repository
sudo apt update && sudo apt install curl gnupg lsb-release
curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key | sudo gpg --dearmor -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(source /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

sudo apt update
sudo apt install ros-humble-desktop
sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential
sudo rosdep init
rosdep update
source /opt/ros/humble/setup.bash
```

### 2. Install Gazebo Garden

```bash
# Add Gazebo repository
sudo apt-get install wget lsb-release gnupg
sudo wget https://packages.osrfoundation.org/gazebo.gpg -O /usr/share/keyrings/gazebo-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/gazebo-archive-keyring.gpg] http://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null

sudo apt update
sudo apt install gz-garden
```

### 3. Install NVIDIA Isaac Lab

First, ensure you have NVIDIA drivers and CUDA installed:

```bash
# Check NVIDIA GPU and driver
nvidia-smi

# Install Isaac Lab following official documentation
# Visit: https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_bson/index.html
# Or use the standalone Isaac Lab application
```

### 4. Set up Docusaurus Documentation Environment

```bash
# Install Node.js (version 18 or higher)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Clone the documentation repository
git clone https://github.com/[your-repo]/my-ai-book.git
cd my-ai-book

# Install Docusaurus dependencies
npm install
```

## Running the Documentation

```bash
# Start Docusaurus development server
npm start

# Documentation will be available at http://localhost:3000
```

## First Simulation: ROS 2 with Gazebo

1. Source ROS 2 environment:
```bash
source /opt/ros/humble/setup.bash
```

2. Create a workspace:
```bash
mkdir -p ~/robotics_ws/src
cd ~/robotics_ws
colcon build
source install/setup.bash
```

3. Launch a basic Gazebo simulation:
```bash
# Launch Gazebo with a simple robot model
ros2 launch gazebo_ros empty_world.launch.py
```

## Running Course Examples

Each module contains practical examples. To run them:

1. Navigate to the module directory
2. Follow the specific instructions in each chapter
3. Most examples will have a README with specific execution commands

Example:
```bash
cd ~/robotics_ws/src/[module-name]/examples
# Follow the README.md instructions for the specific example
```

## Troubleshooting Common Issues

### Gazebo Not Launching
- Ensure NVIDIA drivers are properly installed
- Check GPU compatibility
- Verify Gazebo installation with `gz --version`

### ROS 2 Commands Not Found
- Make sure you've sourced the ROS 2 environment: `source /opt/ros/humble/setup.bash`
- Add the source command to your `.bashrc` file for persistence

### Isaac Lab Installation Issues
- Check system requirements on NVIDIA's documentation
- Ensure CUDA version compatibility
- Consider using Isaac ROS Docker containers for easier setup

## Next Steps

1. Complete Module 1: ROS 2 – Robotic Nervous System
2. Set up your development environment completely
3. Run the first simulation example
4. Proceed to Module 2: Digital Twins – Gazebo & Unity