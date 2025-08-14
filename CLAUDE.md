# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Task Management
```bash
# View current tasks
backlog task list

# View specific task
backlog task view task-1.01

# Create new task
backlog task create "Task Title" --priority high --labels feature

# Update task status
backlog task update task-1.01 --status "In Progress"
```

### Development Environment
```bash
# Setup development environment (when implemented)
deno task dev                    # Start development server
PORT=8080 deno task dev         # Custom port
deno task test                  # Run tests
deno task check                 # Format and lint

# Alternative Node.js commands (when implemented)
npm run dev                     # Start development server
npm run test                    # Run tests
npm run build                   # Build for production
npm run lint                    # Run ESLint
npm run typecheck               # TypeScript type checking
```

### Quality Assurance
```bash
# Pre-commit validation (when implemented)
make check                      # Full validation
make test-all                   # Complete test suite
make build                      # Production build
make deploy-staging             # Deploy to staging
```

## Project Architecture

### Core Vision
Claude Canvas transforms Claude Code CLI into a universal web application platform that generates complete, interactive HTML interfaces for any domain through natural language prompts.

### Key Architectural Principles
1. **Universal Interface Generation** - Topic-agnostic design supporting unlimited domains
2. **Claude Code CLI Integration** - Built on proven patterns from Claude Code WebUI  
3. **Real-time Collaboration** - Multi-user sessions with WebSocket broadcasting
4. **Enterprise Security** - Multi-layer security with interactive tool permissions
5. **Runtime Abstraction** - Cross-platform compatibility (Deno/Node.js)

### Technology Stack
- **Backend**: FastAPI + Uvicorn (Python async web framework)
- **AI Integration**: Claude Code CLI + SDK (NDJSON streaming)
- **Real-time**: WebSocket + Server-Sent Events
- **Data Storage**: Redis (session cache) + File System (Claude SDK history)
- **Security**: Multi-layer permissions with process isolation
- **Frontend**: HTML5 + CSS3 + ES2022 (self-contained interfaces)
- **Runtime**: Deno/Node.js abstraction layer

### Core Components

#### 1. Claude Integration Layer (`docs/architecture/claude-integration.md`)
- **ClaudeCanvasIntegrator**: Main interface generator orchestrating Claude CLI
- **Runtime Abstraction**: Cross-platform compatibility layer
- **NDJSON Stream Parser**: Real-time processing of Claude responses
- **Canvas Prompt Engineering**: Universal interface generation prompts

#### 2. Session Management (`docs/architecture/session-management.md`)
- **CanvasSessionManager**: Session lifecycle and workspace management
- **Claude SDK Integration**: Leverages built-in conversation persistence
- **Context Building**: Aggregates history, preferences, and interface gallery
- **Workspace Isolation**: Isolated working directories per session

#### 3. Security Framework (`docs/architecture/security-framework.md`)
- **ToolPermissionManager**: Interactive tool approval workflows
- **Risk Assessment**: Automated security analysis of tool requests
- **HTML Sanitization**: XSS prevention and content validation
- **Process Isolation**: Secure Claude CLI execution environment

#### 4. Collaboration Engine (`docs/architecture/collaboration-engine.md`)
- **Multi-user Sessions**: Real-time collaborative interface generation
- **WebSocket Broadcasting**: Live updates and presence system
- **Operational Transform**: Conflict resolution for concurrent edits
- **Collaborative Permissions**: Group approval for tool usage

#### 5. Runtime Abstraction (`docs/architecture/runtime-abstraction.md`)
- **CanvasRuntime Interface**: Platform-agnostic operations
- **Deno/Node.js Implementations**: Dual runtime support
- **File System Operations**: Enhanced workspace management
- **Process Execution**: Secure Claude CLI invocation

## Implementation Status

This is a **planning and design phase project**. The codebase currently contains:
- Comprehensive documentation and architecture specifications
- Detailed task breakdown with 47 atomic tasks across 6 epics
- 18-week agile implementation workflow
- No actual implementation code yet

### Development Phases
1. **Phase 1 (Weeks 1-6)**: Core foundation with Claude integration
2. **Phase 2 (Weeks 7-12)**: Collaboration features and enhancement
3. **Phase 3 (Weeks 13-18)**: Production readiness and deployment

### Current Sprint Planning
- **Epic E01**: Foundation Infrastructure (8 tasks)
- **Epic E02**: Claude Integration Core (8 tasks) 
- **Epic E03**: Security & Permissions Framework (8 tasks)
- **Epic E04**: Real-time Collaboration Engine (8 tasks)
- **Epic E05**: Advanced Features & Enhancement (4 tasks)
- **Epic E06**: Production Readiness & Deployment (6 tasks)

## Development Guidelines

### Task Management Workflow
- Use `backlog` CLI tool for all task management
- Follow atomic task principles (1-3 days max per task)
- Update task status as work progresses
- Link dependent tasks using task IDs

### Code Structure (When Implemented)
- **TypeScript End-to-End**: Full type safety across the stack
- **Runtime Abstraction**: Platform-agnostic development
- **Security-First**: All tool interactions require explicit approval
- **Test-Driven**: Comprehensive testing with mock runtime
- **Documentation**: Living architecture docs linked to implementation

### Integration Patterns
- **Claude CLI Wrapper**: Secure process execution with output streaming
- **NDJSON Processing**: Real-time parsing of Claude response streams  
- **WebSocket Management**: Multi-user session coordination
- **Permission Dialogs**: Interactive tool approval workflows
- **Context Building**: Session history and domain knowledge aggregation

### Security Requirements
- **Input Sanitization**: Validate all user inputs and prompts
- **HTML Validation**: Sanitize generated content for XSS prevention
- **Process Isolation**: Secure workspace and environment management
- **Tool Permissions**: Interactive approval for all Claude tool usage
- **Audit Logging**: Complete security event tracking

## Key Files and Directories

### Documentation Structure
- `docs/` - Architecture specifications and guides
- `docs/architecture/` - Detailed component architecture
- `docs/claude-canvas-prd.md` - Product requirements document
- `docs/tech-stack.md` - Technology stack specifications
- `docs/agile-implementation-workflow.md` - Development workflow

### Task Management
- `backlog/` - Project task management
- `backlog/config.yml` - Backlog configuration
- `backlog/tasks/` - Individual task specifications

### Implementation Structure (Future)
- `src/` - TypeScript source code (when implemented)
- `src/runtime/` - Runtime abstraction layer
- `src/claude/` - Claude integration components
- `src/security/` - Security and permissions framework
- `src/collaboration/` - Real-time collaboration features
- `tests/` - Comprehensive test suite

## Development Notes

### Working with Tasks
Tasks follow a hierarchical structure with parent epics and atomic subtasks. Each task includes:
- Clear acceptance criteria
- Dependency mappings
- Priority levels
- Time estimates
- Implementation guidelines

### Architecture Decisions
1. **Claude Code CLI over API**: Leverages proven WebUI patterns with enhanced capabilities
2. **Runtime Abstraction**: Supports both Deno and Node.js for maximum flexibility
3. **File-based Session Storage**: Uses Claude SDK's proven conversation persistence
4. **WebSocket Collaboration**: Real-time multi-user interface generation
5. **Security-First Design**: Interactive tool permissions with audit trails

### Performance Targets
- **Concurrent Users**: 10,000+ per instance
- **Interface Generation**: <5 seconds per request
- **Real-time Updates**: <100ms latency
- **Memory Usage**: <2GB per 1,000 active sessions
- **Request Throughput**: 1,000+ RPS per instance

This project represents a paradigm shift from traditional chatbots to dynamic web application platforms, enabling Claude to generate complete interactive interfaces through natural language while maintaining enterprise-grade security and collaboration capabilities.