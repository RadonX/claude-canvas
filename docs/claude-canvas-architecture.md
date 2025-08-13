# Claude Canvas Architecture Overview

## Executive Summary

Claude Canvas is a universal AI-powered web application platform that transforms Claude Code CLI into a dynamic interface generator for any domain. This architecture leverages battle-tested patterns from Claude Code WebUI while extending them for collaborative, real-time interface generation.

## Key Architectural Decisions

### 1. Claude Code CLI Integration (Not Claude API)
- **NDJSON streaming** for real-time interface generation
- **Built-in session management** through Claude SDK
- **Interactive tool permissions** with user approval workflows
- **Process isolation** for enhanced security

### 2. Universal Interface Generation
- **Topic-agnostic** design supporting any domain
- **Self-contained HTML** with embedded CSS/JS
- **Progressive enhancement** for zero learning curve
- **WCAG 2.1 AA compliance** for accessibility

### 3. Real-time Collaboration
- **WebSocket-based** multi-user sessions
- **Operational transform** for conflict resolution
- **Live cursors and annotations** for collaborative editing
- **Permission consensus** for multi-user tool approvals

## High-Level System Architecture

```mermaid
graph TB
    A[User Browser] ↔ B[Universal Web Server<br/>FastAPI + WebSocket]
    B ↔ C[Claude Code Integration Layer]
    C → D[Claude CLI Execution<br/>NDJSON Streaming]
    
    B → E[Static Asset Server<br/>CDN Integration]
    B → F[File Upload Handler<br/>Runtime Abstraction]
    B → G[Real-time Collaboration<br/>WebSocket Broadcasting]
    
    B ↔ H[Session Management System]
    H → I[Claude SDK History<br/>File-based Storage]
    H → J[Session Metadata<br/>Redis Cache]
    
    B → K[Enhanced Security Layer]
    K → L[Tool Permission System<br/>Interactive Approval]
    K → M[Runtime Security<br/>Process Isolation]
    K → N[Working Directory<br/>Context Isolation]
    
    D ↔ O[Tool Permission Dialogs<br/>Real-time UI]
```

## Core Components

### 1. [Claude Code Integration Layer](architecture/claude-integration.md)
- **ClaudeCanvasIntegrator**: Main interface generator
- **Runtime abstraction**: Cross-platform compatibility (Deno/Node.js)
- **Streaming parser**: NDJSON response processing
- **Canvas prompt engineering**: Universal interface generation prompts

### 2. [Session Management System](architecture/session-management.md)
- **CanvasSessionManager**: Session lifecycle management
- **Claude SDK integration**: Leverages built-in conversation history
- **Context building**: Aggregates session history and user preferences
- **Workspace management**: Isolated working directories per session

### 3. [Tool Permission System](architecture/security-framework.md)
- **ToolPermissionManager**: Interactive tool approval workflows
- **Risk assessment**: Automated security analysis
- **User consent dialogs**: Real-time permission requests
- **Audit logging**: Complete tool usage tracking

### 4. [Real-time Collaboration Engine](architecture/collaboration-engine.md)
- **CanvasCollaborationEngine**: Multi-user session coordination
- **WebSocket management**: Connection handling and broadcasting
- **Collaborative generation**: Shared interface creation
- **Conflict resolution**: Operational transform patterns

### 5. [Runtime Abstraction Layer](architecture/runtime-abstraction.md)
- **CanvasRuntime interface**: Platform-agnostic operations
- **Deno/Node.js implementations**: Dual runtime support
- **File system operations**: Enhanced workspace management
- **Process execution**: Secure Claude CLI invocation

## Technology Stack Summary

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Backend** | FastAPI + Uvicorn | High-performance async web server |
| **AI Integration** | Claude Code CLI + SDK | Interface generation engine |
| **Real-time** | WebSocket + SSE | Live collaboration and streaming |
| **Data Storage** | Redis + File System | Session cache + conversation history |
| **Security** | Multi-layer permissions | Tool approval and process isolation |
| **Frontend** | HTML5 + CSS3 + ES2022 | Universal interface rendering |
| **Runtime** | Deno/Node.js abstraction | Cross-platform compatibility |

## Data Flow Overview

### Interface Generation Flow
1. **User Request** → Canvas server via WebSocket
2. **Context Building** → Load session history and preferences
3. **Claude Execution** → CLI invocation with Canvas prompt
4. **Tool Permissions** → Real-time approval dialogs
5. **NDJSON Streaming** → Live interface generation updates
6. **Validation & Enhancement** → Canvas-specific processing
7. **Broadcast & Storage** → Multi-user delivery and persistence

### Session Continuity Flow
1. **Session Creation** → Workspace setup and metadata storage
2. **Claude SDK Integration** → Automatic conversation persistence
3. **Context Aggregation** → History + preferences + interface gallery
4. **Cross-session Learning** → Domain knowledge accumulation

## Security Architecture

### Multi-Layer Security Model
- **Layer 1**: Input validation and sanitization
- **Layer 2**: JWT authentication and rate limiting
- **Layer 3**: Interactive tool permission system
- **Layer 4**: HTML sanitization and XSS prevention
- **Layer 5**: Process isolation and resource restrictions

## Performance Specifications

| Metric | Target | Implementation |
|--------|--------|----------------|
| **Concurrent Users** | 10,000+ per instance | WebSocket connection pooling |
| **Interface Generation** | <5 seconds | Claude CLI streaming |
| **Real-time Updates** | <100ms latency | WebSocket broadcasting |
| **Memory Usage** | <2GB per 1K sessions | Redis caching + file storage |
| **Request Throughput** | 1,000+ RPS | FastAPI async handling |

## Implementation Roadmap

### [Phase 1: Core Integration](architecture/implementation-roadmap.md#phase-1)
- Claude Code integration layer
- Runtime abstraction implementation
- Basic session management
- Tool permission framework

### [Phase 2: Canvas Features](architecture/implementation-roadmap.md#phase-2)
- Universal interface generation
- Real-time collaboration
- Canvas-specific validation
- Multi-user session handling

### [Phase 3: Production Readiness](architecture/implementation-roadmap.md#phase-3)
- Performance optimization
- Security hardening
- Deployment automation
- Monitoring and analytics

## Benefits of This Architecture

### 1. **Proven Foundation**
- Built on battle-tested Claude Code WebUI patterns
- Leverages Claude SDK's robust session management
- Inherits comprehensive tool security model

### 2. **Universal Scalability**
- Topic-agnostic design supports unlimited domains
- Runtime abstraction enables cross-platform deployment
- Horizontal scaling through stateless design

### 3. **Developer Experience**
- TypeScript end-to-end for type safety
- Comprehensive testing with mock runtime
- Clear separation of concerns

### 4. **Enterprise Ready**
- Multi-layer security architecture
- Audit trails and permission controls
- High availability and performance targets

## Related Documents

- **[Claude Integration Details](architecture/claude-integration.md)** - Deep dive into Claude Code CLI integration
- **[Session Management](architecture/session-management.md)** - Session lifecycle and context management
- **[Security Framework](architecture/security-framework.md)** - Tool permissions and security layers
- **[Collaboration Engine](architecture/collaboration-engine.md)** - Real-time multi-user features
- **[Implementation Roadmap](architecture/implementation-roadmap.md)** - Development phases and milestones
- **[Technology Stack](tech-stack.md)** - Detailed technology specifications

## Conclusion

This architecture provides a solid foundation for Claude Canvas as a universal interface generation platform. By leveraging Claude Code CLI integration while adding collaborative capabilities, we create a system that's both technically robust and user-focused, capable of supporting unlimited domains while maintaining enterprise-grade security and performance standards.