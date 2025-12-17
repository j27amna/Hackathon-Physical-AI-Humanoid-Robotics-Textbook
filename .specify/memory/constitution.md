# Physical AI & Humanoid Robotics Textbook - Project Constitution

## Project Overview
Docusaurus-based interactive textbook with embedded RAG chatbot for Physical AI & Humanoid Robotics course.

## Tech Stack
- **Frontend**: Docusaurus (React-based)
- **Backend**: FastAPI (Python)
- **Database**: Neon Serverless Postgres (free tier)
- **Vector Store**: Qdrant Cloud (free tier)
- **AI**: OpenAI ChatKit SDK
- **Deployment**: GitHub Pages

## Content Structure (13 Weeks)

### Module 1: ROS 2 Fundamentals (Weeks 1-5)
- Physical AI foundations & embodied intelligence
- ROS 2 architecture: nodes, topics, services, actions
- Python package development
- URDF robot descriptions
- Launch files & parameters

### Module 2: Gazebo & Unity Simulation (Weeks 6-7)
- Gazebo environment setup
- Physics & sensor simulation (LIDAR, cameras, IMUs)
- URDF/SDF formats
- Unity integration for visualization

### Module 3: NVIDIA Isaac Platform (Weeks 8-10)
- Isaac Sim & SDK overview
- AI-powered perception & manipulation
- Reinforcement learning for control
- Sim-to-real transfer techniques

### Module 4: Humanoid & Conversational AI (Weeks 11-13)
- Humanoid kinematics & dynamics
- Bipedal locomotion & balance
- GPT integration for conversational robotics
- Voice-to-action (Whisper)
- Multi-modal interaction

## Hardware Requirements
**Workstation**: RTX 4070 Ti+, 64GB RAM, Ubuntu 22.04
**Edge Kit**: Jetson Orin Nano ($700), RealSense D435i
**Robot Options**: Unitree Go2 ($3k) or G1 ($16k)
**Cloud Alternative**: AWS g5.2xlarge instances

## File Structure

/
├── docs/                    # Textbook chapters
│   ├── module1/            # ROS 2 content
│   ├── module2/            # Simulation content
│   ├── module3/            # Isaac content
│   └── module4/            # VLA content
├── src/
│   └── components/
│       └── ChatWidget.tsx  # RAG chatbot UI
├── api/                    # FastAPI backend
│   ├── main.py
│   ├── rag.py
│   └── requirements.txt
├── docusaurus.config.js
└── package.json


## RAG Chatbot Features
1. Answer questions about textbook content
2. Support text selection-based queries
3. Vector search via Qdrant
4. Context-aware responses using OpenAI

## Deployment Strategy
1. Build Docusaurus site
2. Deploy static site to GitHub Pages
3. Deploy FastAPI backend to Vercel/Railway
4. Connect frontend to backend API

## Development Phases
1. Setup Docusaurus project
2. Create content structure
3. Write module chapters
4. Build RAG chatbot backend
5. Integrate chatbot widget
6. Deploy and test
