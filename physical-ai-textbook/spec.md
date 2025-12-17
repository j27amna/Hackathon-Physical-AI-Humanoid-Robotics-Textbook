# Physical AI & Humanoid Robotics Textbook - Technical Specification

## Project Metadata
- **Project Name**: Physical AI Textbook
- **Version**: 1.0.0
- **Type**: Interactive Educational Platform
- **Target**: Hackathon Deliverable

## Functional Requirements

### FR1: Textbook Content Delivery
- **Description**: Docusaurus-based website displaying 4 modules of Physical AI content
- **Modules**: 
  1. ROS 2 Fundamentals (5 weeks)
  2. Gazebo & Unity Simulation (2 weeks)
  3. NVIDIA Isaac Platform (3 weeks)
  4. Humanoid & Conversational AI (3 weeks)
- **Format**: Markdown-based chapters with code examples
- **Acceptance**: All 13 weeks of content accessible via navigation

### FR2: RAG Chatbot Integration
- **Description**: Embedded AI chatbot answering questions about textbook content
- **Features**:
  - Answer general questions about any chapter
  - Support text selection-based queries
  - Maintain conversation context
- **Tech Stack**: OpenAI ChatKit SDK + FastAPI + Qdrant + Neon Postgres
- **Acceptance**: Chatbot responds accurately to content queries within 3 seconds

### FR3: GitHub Pages Deployment
- **Description**: Static site hosted on GitHub Pages
- **URL Format**: `https://[username].github.io/physical-ai-textbook`
- **Acceptance**: Site accessible publicly with working navigation

## Non-Functional Requirements

### NFR1: Performance
- Page load time < 2 seconds
- Chatbot response time < 3 seconds

### NFR2: Responsive Design
- Mobile-friendly layout
- Desktop-optimized reading experience

### NFR3: Accessibility
- Semantic HTML
- Keyboard navigation support

## Technical Architecture

### Frontend Stack

Docusaurus 3.x
├── React 18+
├── MDX for content
└── Custom ChatWidget component


### Backend Stack

FastAPI
├── OpenAI API integration
├── Qdrant vector search
├── Neon Postgres for logs
└── CORS enabled for frontend


### Data Flow

User Query → ChatWidget → FastAPI → Qdrant (vector search) 
→ OpenAI (answer generation) → Response to user


## File Structure

physical-ai-textbook/
├── docs/
│   ├── intro.md
│   ├── module1/
│   │   ├── week1-physical-ai-intro.md
│   │   ├── week2-ros2-basics.md
│   │   └── ...
│   ├── module2/
│   ├── module3/
│   └── module4/
├── src/
│   ├── components/
│   │   └── ChatWidget/
│   │       ├── index.tsx
│   │       └── styles.module.css
│   └── css/
├── api/
│   ├── main.py
│   ├── rag.py
│   ├── vectorstore.py
│   └── requirements.txt
├── static/
├── docusaurus.config.js
├── package.json
├── constitution.md
└── spec.md


## API Specifications

### Endpoint: POST /chat
**Request:**
json
{
  "message": "What is ROS 2?",
  "context": "optional selected text",
  "conversation_id": "uuid"
}


**Response:**
json
{
  "answer": "ROS 2 is...",
  "sources": ["module1/week2-ros2-basics"],
  "timestamp": "2025-12-07T..."
}


### Endpoint: POST /embed-content
**Purpose**: Index textbook content into vector database
**Trigger**: Manual or on deployment

## Content Outline

### Module 1: ROS 2 (5 chapters)
1. Physical AI Introduction
2. ROS 2 Architecture
3. Nodes & Topics
4. Services & Actions
5. URDF & Robot Description

### Module 2: Simulation (2 chapters)
1. Gazebo Setup & Physics
2. Unity Integration & Sensors

### Module 3: NVIDIA Isaac (3 chapters)
1. Isaac Sim Overview
2. AI Perception & RL
3. Sim-to-Real Transfer

### Module 4: Humanoid AI (3 chapters)
1. Humanoid Kinematics
2. Conversational AI Integration
3. Capstone Project Guide

## Deployment Steps
1. Build Docusaurus: `npm run build`
2. Deploy to GitHub Pages: `npm run deploy`
3. Deploy FastAPI backend to Railway/Vercel
4. Update CORS settings with production URL
5. Test chatbot connectivity

## Testing Strategy
- **Unit Tests**: FastAPI endpoints
- **Integration Tests**: RAG pipeline (query → vector search → response)
- **Manual Tests**: Chatbot answers accuracy, navigation flow

## Success Criteria
✅ All 13 weeks of content published
✅ Chatbot responds to queries about content
✅ Chatbot handles text selection queries
✅ Site deployed and publicly accessible
✅ 90-second demo video created
✅ Submitted before deadline

## Out of Scope (Bonus Features)
- User authentication
- Content personalization
- Urdu translation
- Claude Code Subagents

## Timeline
- **Total Time**: 2 hours
- Content Creation: 45 min
- Chatbot Development: 45 min
- Deployment: 20 min
- Demo Video: 10 min

