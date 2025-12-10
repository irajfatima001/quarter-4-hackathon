<!-- SYNC IMPACT REPORT
Version change: N/A (initial) → 1.0.0
List of modified principles: None (new constitution)
Added sections: All sections are new for this textbook constitution
Removed sections: None (new constitution)
Templates requiring updates:
  - .specify/templates/plan-template.md: Constitution Check section should align with new principles (⚠ pending - dynamic content)
  - .specify/templates/spec-template.md: No updates needed - general template
  - .specify/templates/tasks-template.md: No updates needed - general template
Follow-up TODOs: None
-->
# AI-Native Textbook - Physical AI & Humanoid Robotics Constitution

## Core Principles

### I. Physical AI & Embodied Intelligence
Physical AI systems must bridge the gap between digital intelligence and real-world interaction. Content must emphasize embodied cognition principles, where AI systems understand and interact with the physical world through sensors, actuators, and environmental feedback. All concepts must demonstrate how digital brains connect with physical bodies.

### II. ROS 2 Mastery
All content related to robotics software must prioritize ROS 2 (Robot Operating System 2) as the foundational framework. Every code example, architecture pattern, and system design must demonstrate ROS 2 best practices, including nodes, topics, services, actions, and parameter management. Content must reflect the latest ROS 2 distributions and their specific capabilities.

### III. Simulation & Digital Twin
The textbook must emphasize the importance of simulation as a prerequisite to real-world deployment. Content must extensively cover Gazebo and Unity simulation environments, with detailed instructions for creating accurate digital twins of physical robots. All concepts should demonstrate virtual-to-real transfer capabilities and validation methodologies.

### IV. NVIDIA Isaac AI Platform
Content must center on NVIDIA Isaac as the primary AI-robotics platform, covering Isaac ROS, Isaac Sim, and Isaac Lab. All AI perception, planning, and control algorithms must demonstrate implementation using Isaac's specialized tools and hardware acceleration. Content must reflect current Isaac capabilities and best practices.

### V. Vision-Language-Action Integration
The textbook must integrate Vision-Language-Action (VLA) systems as a core competency, showing how LLMs interact with robotic systems. Content must demonstrate how to connect language understanding with visual perception and physical action, creating embodied conversational agents with grounded understanding.

### VI. Safety & Hardware Accuracy
All content must prioritize safety protocols and hardware accuracy. No speculative or hallucinated robotics physics, movements, or hardware specifications are permitted. All hardware recommendations, robot kinematics, and control systems must be verified against real-world specifications and safety standards.

## Hardware Requirements & Technical Standards

Content must accurately represent hardware requirements including Digital Twin Workstations with RTX 4070 Ti+ GPUs, Jetson Orin development kits, RealSense cameras, IMUs, microphones, and specific robot platforms (Unitree Go2, G1, OP3). All technical content must be reproducible on specified hardware configurations and validated with actual equipment. Citations must reference official documentation from NVIDIA, ROS, Gazebo, and hardware manufacturers.

## Content Structure & Pedagogical Guidelines

The textbook follows a 13-week structure with modules in sequence: The Robotic Nervous System (ROS 2), The Digital Twin (Gazebo & Unity), The AI-Robot Brain (NVIDIA Isaac), Vision-Language-Action (LLMs + Robotics). Content must maintain technical depth while remaining accessible, with clear learning outcomes for each module. Diagrams, code samples, and simulation steps must be reproducible and verified. Each chapter must connect to the weekly structure and build incrementally toward the final objective of creating a simulated humanoid with conversational AI capabilities.

## Governance

This constitution governs all content creation, review, and validation for the AI-Native Textbook project. All chapters, modules, and supplementary materials must comply with these principles. Amendments require documentation of changes, approval from the editorial board, and a migration plan for existing content. All contributions must verify compliance during review processes, and content complexity must be justified by learning outcomes. Use this constitution as the authoritative source for development decisions and quality standards.

**Version**: 1.0.0 | **Ratified**: 2025-01-08 | **Last Amended**: 2025-01-08
