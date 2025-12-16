# Data Model: Physical AI & Humanoid Robotics Book

## Key Entities

### Course Module
- **name**: string (e.g., "Module 1: ROS 2 – Robotic Nervous System")
- **description**: string (detailed explanation of module content)
- **chapters**: array of Chapter entities
- **learning_objectives**: array of string (specific objectives for the module)
- **prerequisites**: array of string (skills/knowledge required)
- **duration**: number (estimated weeks to complete)
- **validation_methods**: array of string (how module completion is validated)

### Chapter
- **title**: string (chapter name)
- **module**: reference to Course Module
- **content_type**: enum ("theory", "lab", "exercise", "assessment")
- **sections**: array of Section entities
- **learning_objectives**: array of string
- **estimated_duration**: number (hours to complete)
- **dependencies**: array of string (previous knowledge required)

### Section
- **title**: string (section name)
- **content**: string (markdown content)
- **chapter**: reference to Chapter
- **section_type**: enum ("text", "code", "diagram", "exercise", "quiz")
- **difficulty_level**: enum ("beginner", "intermediate", "advanced")
- **learning_outcomes**: array of string (what student should learn)

### Student
- **id**: string (unique identifier)
- **progress**: array of Progress entities
- **completed_modules**: array of Module references
- **assessment_scores**: array of AssessmentScore entities
- **access_level**: enum ("student", "instructor", "auditor")

### Progress
- **student**: reference to Student
- **module**: reference to Course Module
- **chapter**: reference to Chapter
- **section**: reference to Section
- **status**: enum ("not_started", "in_progress", "completed")
- **completion_date**: date (when completed)
- **time_spent**: number (minutes spent on content)

### Robot Simulation
- **name**: string (name of the simulated robot)
- **description**: string (what the simulation demonstrates)
- **simulation_environment**: enum ("gazebo", "unity", "isaac_sim")
- **components**: array of Component entities (sensors, actuators, etc.)
- **configuration**: string (configuration files needed)
- **learning_objectives**: array of string (what student learns)

### Component
- **name**: string (e.g., "camera", "lidar", "joint_controller")
- **type**: enum ("sensor", "actuator", "controller", "other")
- **properties**: object (specific properties of the component)
- **robot_simulation**: reference to Robot Simulation
- **documentation**: string (how to use this component)

### AI Integration
- **name**: string (name of the AI system)
- **framework**: enum ("nvidia_isaac_lab", "ros2_ai", "custom")
- **functionality**: string (what AI behavior it provides)
- **robot_simulation**: reference to Robot Simulation
- **training_data**: string (if applicable)
- **performance_metrics**: object (how AI performance is measured)

### Capstone Project
- **name**: string ("Autonomous Humanoid Robot")
- **description**: string (detailed description)
- **modules_integrated**: array of Module references (all 4 modules)
- **requirements**: array of string (what the project must do)
- **evaluation_criteria**: array of string (how project is assessed)
- **demonstration_scenarios**: array of string (specific scenarios to demonstrate)

### Assessment
- **name**: string (name of assessment)
- **type**: enum ("lab", "project", "demonstration", "quiz")
- **module**: reference to Course Module
- **criteria**: array of string (grading criteria)
- **rubric**: object (detailed scoring guidelines)
- **expected_outcomes**: array of string (what demonstrates success)

### AssessmentScore
- **assessment**: reference to Assessment
- **student**: reference to Student
- **score**: number (0-100)
- **feedback**: string (instructor feedback)
- **date_submitted**: date
- **date_graded**: date