# Physical AI & Humanoid Robotics Development Guidelines

Auto-generated from all feature plans. Last updated: 2025-12-16

## Active Technologies

- Docusaurus: Static site generator for documentation
- ROS 2 (Humble Hawksbill): Robot Operating System for robotics communication
- Gazebo Garden: Simulation environment for robotics
- NVIDIA Isaac Lab: AI framework for robotics
- Unity: Alternative simulation environment
- Python 3.8+: Programming language for ROS 2 examples
- GitHub Pages: Deployment platform

## Project Structure

```text
my-website/
├── docs/
│   ├── module-1-ros/
│   │   ├── chapter-1-introduction.md
│   │   ├── chapter-2-communication.md
│   │   └── chapter-3-practical-labs.md
│   ├── module-2-digital-twins/
│   │   ├── chapter-1-gazebo-basics.md
│   │   ├── chapter-2-unity-simulation.md
│   │   └── chapter-3-comparison.md
│   ├── module-3-ai-brain/
│   │   ├── chapter-1-isaac-lab-overview.md
│   │   ├── chapter-2-ai-integration.md
│   │   └── chapter-3-intelligent-behaviors.md
│   ├── module-4-vla/
│   │   ├── chapter-1-vision-systems.md
│   │   ├── chapter-2-language-processing.md
│   │   └── chapter-3-action-planning.md
│   └── capstone-project/
│       └── autonomous-humanoid.md
├── src/
│   ├── components/
│   └── pages/
├── static/
│   ├── img/
│   └── assets/
├── docusaurus.config.js
├── package.json
└── sidebars.js
```

## Commands

### Docusaurus Commands
```bash
npm start                    # Start local development server
npm run build              # Build static files for production
npm run serve              # Serve built files locally
npm run deploy             # Deploy to GitHub Pages
```

### ROS 2 Commands
```bash
source /opt/ros/humble/setup.bash    # Source ROS 2 environment
ros2 topic list                      # List available topics
ros2 service list                    # List available services
colcon build                         # Build ROS 2 workspace
```

### Gazebo Commands
```bash
gz sim                            # Launch Gazebo simulation
gz sim -r empty.sdf              # Launch with empty world
```

## Code Style

### Python (ROS 2)
- Follow PEP 8 style guide
- Use rclpy for ROS 2 Python clients
- Implement proper error handling for robotic systems
- Use meaningful variable names related to robotics concepts

### Markdown (Docusaurus)
- Use proper heading hierarchy (h1 for page titles, h2 for sections)
- Include code blocks with appropriate language specification
- Use Docusaurus-specific markdown features when applicable
- Include alt text for images

## Recent Changes

- 1-physical-ai-robotics: Added educational content structure for robotics course
- 1-physical-ai-robotics: Implemented simulation-first approach with Gazebo and Isaac Lab
- 1-physical-ai-robotics: Established Docusaurus-based documentation framework

<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->