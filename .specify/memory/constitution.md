<!--
Sync Impact Report:
- Version change: 0.0.0 → 1.0.0
- List of modified principles: None (initial creation)
- Added sections: Core Principles, Key Standards, Constraints, Governance
- Removed sections: All placeholder sections
- Templates requiring updates:
  - ✅ .specify/templates/plan-template.md
  - ✅ .specify/templates/spec-template.md
  - ✅ .specify/templates/tasks-template.md
- Follow-up TODOs: None
-->
# AI/Spec-Driven Docusaurus Book + Embedded RAG Chatbot on Physical AI & Humanoid Robotics Constitution

## Core Principles

### I. Spec-First Workflow
Every feature, document, and component MUST be defined by a specification before implementation. This project uses Spec-Kit Plus and Claude Code to enforce this. Specs are the single source of truth for requirements and design.

### II. High Technical Accuracy
All technical content MUST be sourced from or validated against official documentation and primary sources (e.g., ROS 2, Gazebo, Unity, Isaac Sim, OpenAI APIs). Claims, examples, and diagrams must be precise and verifiable.

### III. Clear, Developer-Focused Writing
Content MUST be written for a technical audience of developers. Language must be clear, concise, and unambiguous. Explanations should prioritize practical application and understanding over theoretical abstraction.

### IV. Full Reproducibility
All code examples, simulation environments, and documentation builds MUST be fully reproducible. This requires versioning all dependencies, providing configuration files, and scripting setup processes where necessary.

## Key Standards

- **Formatting:** All documentation MUST adhere to Docusaurus v3 MDX formatting standards.
- **Content Alignment:** Technical content must align with the APIs and best practices of:
  - ROS 2 (Nodes, Topics, Services, Actions, URDF, `rclpy`)
  - Gazebo and/or Unity for simulation environments.
  - NVIDIA Isaac Sim and Isaac ROS for perception and navigation tasks.
  - Whisper and Large Language Models for voice and natural language interfaces integrated into ROS action pipelines.
- **RAG Chatbot:** The chatbot MUST answer questions using only the Docusaurus book content or user-selected text as its context. Hallucination is a critical failure.
- **Source Verification:** All technical claims and code examples MUST be traceable to a verified source or a working implementation.

## Constraints

- **Generation Toolchain:** The book MUST be generated using the Spec-Kit Plus and Claude Code toolchain.
- **Deployment:** The final Docusaurus site MUST be deployable to GitHub Pages.
- **RAG Technology Stack:** The RAG backend MUST use FastAPI, Neon Postgres for metadata, Qdrant for vector storage, and the ChatKit SDK for the frontend.
- **Modules:** The project MUST be structured into four distinct modules and a capstone project:
  1. ROS 2 Fundamentals
  2. Digital Twins and Simulation
  3. Isaac Sim: Perception and Navigation
  4. Vision-Language-Action Pipelines
  5. Capstone: Autonomous Humanoid Project

## Governance

This Constitution is the supreme governing document for the project. It dictates the principles, standards, and constraints that all contributions MUST follow.

- **Compliance:** All pull requests and reviews must verify compliance with this constitution. Any deviation requires a formal amendment.
- **Amendments:** Amendments to this constitution require a pull request, documented reasoning for the change, and approval from the project lead. Approved amendments will increment the constitution version.

**Version**: 1.0.0 | **Ratified**: 2025-12-07 | **Last Amended**: 2025-12-07