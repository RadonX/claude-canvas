# Claude Canvas Architecture V2.0 - Claude Code Integration

## Executive Summary

This document presents the refined Claude Canvas architecture that integrates with Claude Code CLI rather than the Claude API directly. Based on analysis of the proven Claude Code WebUI patterns, this architecture leverages battle-tested integration methods while adapting them for Claude Canvas's universal interface generation needs.

## Core Architectural Changes

### From Claude API to Claude Code CLI Integration

**Previous Approach (v1.0):**
- Direct Claude API HTTP calls
- Custom session management with PostgreSQL
- Manual HTML validation and sanitization
- Basic authentication without tool permissions

**New Approach (v2.0):**
- Claude CLI execution with NDJSON streaming
- Claude SDK built-in history and session management
- Interactive tool permission system
- Runtime abstraction for cross-platform support

## System Architecture Overview

### High-Level Architecture Diagram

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

## Core Components (Revised)

### 1. Claude Code Integration Layer

**Technology Stack**: Claude SDK + Runtime Abstraction + NDJSON Streaming

```typescript
import { ClaudeSDK, ClaudeExecuteOptions } from '@anthropic-ai/claude-sdk';

export class ClaudeCanvasIntegrator {
  private claude: ClaudeSDK;
  private runtime: Runtime;
  private permissionHandler: ToolPermissionHandler;
  
  constructor(runtime: Runtime) {
    this.runtime = runtime;
    this.claude = new ClaudeSDK();
    this.permissionHandler = new ToolPermissionHandler();
  }
  
  async *generateUniversalInterface(
    request: InterfaceGenerationRequest
  ): AsyncGenerator<CanvasResponse> {
    // Format prompt for universal interface generation
    const canvasPrompt = this.createCanvasPrompt(request);
    
    // Configure Claude execution with Canvas-specific options
    const options: ClaudeExecuteOptions = {
      workingDirectory: request.context.workingDirectory,
      resume: request.context.sessionId,
      verbose: true,
      outputFormat: 'stream-json',
      allowedTools: await this.getApprovedTools(request.context.userId)
    };
    
    try {
      // Execute Claude with streaming response
      const response = await this.claude.execute(canvasPrompt, options);
      
      for await (const chunk of response) {
        const streamResponse: StreamResponse = JSON.parse(chunk);
        
        switch (streamResponse.type) {
          case 'claude_json':
            const processedResponse = await this.processCanvasResponse(streamResponse.data);
            yield processedResponse;
            break;
            
          case 'tool_permission_request':
            yield await this.handleToolPermissionRequest(streamResponse.data);
            break;
            
          case 'error':
            yield { type: 'error', error: streamResponse.error, timestamp: new Date() };
            break;
            
          case 'done':
            const sessionId = this.extractSessionId(streamResponse);
            yield { 
              type: 'generation_complete', 
              sessionId, 
              timestamp: new Date() 
            };
            break;
            
          case 'aborted':
            yield { type: 'generation_aborted', timestamp: new Date() };
            break;
        }
      }
    } catch (error) {
      yield { 
        type: 'system_error', 
        error: `Claude execution failed: ${error.message}`,
        timestamp: new Date()
      };
    }
  }
  
  private createCanvasPrompt(request: InterfaceGenerationRequest): string {
    return `
You are Claude Canvas, an AI system that generates complete, interactive HTML interfaces for any domain or use case. You create universal interfaces that are topic-agnostic and adapt to user needs.

# User Request
${request.userPrompt}

# Canvas Context
- Domain: ${request.context.domain || 'Universal'}
- Session History: ${request.context.sessionHistory}
- User Preferences: ${JSON.stringify(request.context.userPreferences)}
- Working Directory: ${request.context.workingDirectory}
- Previous Interfaces: ${request.context.interfaceHistory?.slice(-3).join('\n') || 'None'}

# Interface Generation Requirements
1. **Self-Contained HTML**: Generate complete HTML with embedded CSS and JavaScript
2. **No External Dependencies**: All resources must be inline or data URIs
3. **Universal Design**: Adapt interface to any domain without hardcoding business logic
4. **Responsive Layout**: Mobile-first design with full responsiveness
5. **Accessibility Compliance**: WCAG 2.1 AA standards
6. **Interactive Elements**: Include relevant form controls, buttons, and dynamic behavior
7. **Real-time Collaboration**: Support multiple users if applicable
8. **Context Awareness**: Leverage session history and user preferences

# Canvas-Specific Instructions
- Use the working directory context for file operations if needed
- Request tool permissions for any file system access
- Generate interfaces that can be extended or modified in future requests
- Include data visualization if relevant to the domain
- Support both light and dark themes
- Implement progressive enhancement for core functionality

Generate a complete, production-ready HTML interface that fulfills the user's request.
`;
  }
  
  private async processCanvasResponse(data: any): Promise<CanvasResponse> {
    // Extract HTML interface from Claude response
    const htmlContent = this.extractHtmlInterface(data);
    
    // Validate Canvas-specific requirements
    await this.validateCanvasInterface(htmlContent);
    
    // Apply Canvas-specific enhancements
    const enhancedHtml = await this.enhanceInterface(htmlContent);
    
    // Extract metadata and context
    const metadata = this.extractCanvasMetadata(data);
    
    return {
      type: 'interface_generated',
      htmlContent: enhancedHtml,
      metadata: {
        ...metadata,
        generationTime: new Date(),
        interfaceType: this.detectInterfaceType(htmlContent),
        estimatedComplexity: this.assessComplexity(htmlContent),
        accessibilityScore: await this.checkAccessibility(htmlContent)
      },
      timestamp: new Date()
    };
  }
  
  private async validateCanvasInterface(html: string): Promise<void> {
    // Canvas-specific validation
    const validations = [
      this.validateSelfContained(html),
      this.validateResponsiveDesign(html),
      this.validateAccessibility(html),
      this.validateInteractivity(html),
      this.validateSecurity(html)
    ];
    
    const results = await Promise.all(validations);
    const failures = results.filter(result => !result.valid);
    
    if (failures.length > 0) {
      throw new CanvasValidationError(
        'Interface validation failed',
        failures.map(f => f.message)
      );
    }
  }
}

interface InterfaceGenerationRequest {
  userPrompt: string;
  context: CanvasContext;
  options?: GenerationOptions;
}

interface CanvasContext {
  sessionId?: string;
  userId: string;
  domain?: string;
  workingDirectory: string;
  sessionHistory: string;
  userPreferences: Record<string, any>;
  interfaceHistory?: string[];
  collaborators?: string[];
}

interface CanvasResponse {
  type: 'interface_generated' | 'tool_permission_request' | 'error' | 'generation_complete' | 'generation_aborted' | 'system_error';
  htmlContent?: string;
  metadata?: CanvasMetadata;
  error?: string;
  sessionId?: string;
  permissionRequest?: ToolPermissionRequest;
  timestamp: Date;
}

interface CanvasMetadata {
  generationTime: Date;
  interfaceType: string;
  estimatedComplexity: 'low' | 'medium' | 'high';
  accessibilityScore: number;
  features: string[];
  estimatedTokens: number;
  processingTimeMs: number;
}
```

### 2. Runtime Abstraction Layer

**Cross-Platform Foundation**: Enables Canvas to run on any platform with consistent behavior

```typescript
export interface CanvasRuntime extends Runtime {
  // Enhanced file operations for Canvas
  readProjectFile(projectPath: string, filePath: string): Promise<string>;
  writeInterfaceFile(projectPath: string, fileName: string, content: string): Promise<void>;
  createProjectDirectory(projectPath: string): Promise<void>;
  
  // Canvas-specific process execution
  executeClaudeCLI(command: string, args: string[], options: ExecuteOptions): Promise<AsyncIterable<string>>;
  detectClaudeInstallation(): Promise<ClaudeInstallation>;
  
  // Enhanced environment access
  getCanvasConfig(): Promise<CanvasConfig>;
  setCanvasConfig(config: CanvasConfig): Promise<void>;
  
  // Real-time capabilities
  watchDirectory(path: string, callback: (event: FileEvent) => void): Promise<FileWatcher>;
  createWebSocketServer(port: number): Promise<WebSocketServer>;
}

export class DenoCanvasRuntime implements CanvasRuntime {
  // Deno-specific implementation
  async executeClaudeCLI(command: string, args: string[], options: ExecuteOptions): Promise<AsyncIterable<string>> {
    const cmd = new Deno.Command(command, {
      args,
      stdout: "piped",
      stderr: "piped",
      cwd: options.workingDirectory
    });
    
    const process = cmd.spawn();
    
    return {
      async *[Symbol.asyncIterator]() {
        const reader = process.stdout.getReader();
        const decoder = new TextDecoder();
        
        try {
          while (true) {
            const { value, done } = await reader.read();
            if (done) break;
            
            const text = decoder.decode(value);
            const lines = text.split('\n').filter(line => line.trim());
            
            for (const line of lines) {
              yield line;
            }
          }
        } finally {
          reader.releaseLock();
          await process.status;
        }
      }
    };
  }
  
  async detectClaudeInstallation(): Promise<ClaudeInstallation> {
    // Sophisticated Claude CLI detection
    const candidates = await this.findExecutable("claude");
    
    for (const candidate of candidates) {
      try {
        const result = await this.runCommand(candidate, ["--version"]);
        if (result.success && result.stdout.includes("claude")) {
          return {
            path: candidate,
            version: this.extractVersion(result.stdout),
            installationType: await this.detectInstallationType(candidate)
          };
        }
      } catch (error) {
        continue;
      }
    }
    
    throw new Error("Claude CLI not found. Please install Claude CLI to use Canvas.");
  }
}

interface ClaudeInstallation {
  path: string;
  version: string;
  installationType: 'npm' | 'pnpm' | 'yarn' | 'asdf' | 'manual';
}
```

### 3. Enhanced Session Management System

**Leverages Claude SDK History**: Built on proven session continuity patterns

```typescript
export class CanvasSessionManager {
  private runtime: CanvasRuntime;
  private claudeIntegrator: ClaudeCanvasIntegrator;
  private sessionMetadata: Map<string, CanvasSession> = new Map();
  
  constructor(runtime: CanvasRuntime) {
    this.runtime = runtime;
    this.claudeIntegrator = new ClaudeCanvasIntegrator(runtime);
  }
  
  async createCanvasSession(request: CreateSessionRequest): Promise<CanvasSession> {
    const sessionId = this.generateSessionId();
    
    // Create working directory for this Canvas session
    const workingDirectory = await this.createSessionWorkspace(sessionId, request.domain);
    
    const session: CanvasSession = {
      id: sessionId,
      userId: request.userId,
      domain: request.domain,
      workingDirectory,
      createdAt: new Date(),
      lastAccessedAt: new Date(),
      interfaceCount: 0,
      collaborators: [request.userId],
      preferences: await this.getUserPreferences(request.userId),
      context: {
        previousInterfaces: [],
        domainKnowledge: {},
        userContext: request.initialContext || {}
      }
    };
    
    // Store session metadata (Claude SDK handles conversation history)
    this.sessionMetadata.set(sessionId, session);
    await this.persistSessionMetadata(session);
    
    return session;
  }
  
  async *generateInterface(
    sessionId: string,
    userPrompt: string,
    options?: GenerationOptions
  ): AsyncGenerator<CanvasResponse> {
    const session = await this.getSession(sessionId);
    if (!session) {
      throw new Error(`Canvas session ${sessionId} not found`);
    }
    
    // Build comprehensive context for interface generation
    const context: CanvasContext = {
      sessionId: session.id,
      userId: session.userId,
      domain: session.domain,
      workingDirectory: session.workingDirectory,
      sessionHistory: await this.getConversationHistory(sessionId),
      userPreferences: session.preferences,
      interfaceHistory: session.context.previousInterfaces.slice(-5), // Last 5 interfaces
      collaborators: session.collaborators
    };
    
    const request: InterfaceGenerationRequest = {
      userPrompt,
      context,
      options
    };
    
    // Generate interface using Claude Code integration
    for await (const response of this.claudeIntegrator.generateUniversalInterface(request)) {
      // Store generated interfaces in session context
      if (response.type === 'interface_generated') {
        await this.addInterfaceToHistory(sessionId, {
          prompt: userPrompt,
          htmlContent: response.htmlContent!,
          metadata: response.metadata!,
          timestamp: response.timestamp
        });
        
        // Update session statistics
        session.interfaceCount++;
        session.lastAccessedAt = new Date();
      }
      
      yield response;
    }
    
    // Persist updated session
    await this.persistSessionMetadata(session);
  }
  
  private async getConversationHistory(sessionId: string): Promise<string> {
    // Leverage Claude SDK's built-in history system
    try {
      const historyDir = await this.getClaudeHistoryDirectory();
      const sessionFiles = await this.findSessionFiles(historyDir, sessionId);
      
      const recentMessages = [];
      for (const file of sessionFiles.slice(-3)) { // Last 3 conversation files
        const content = await this.runtime.readTextFile(file);
        const conversation = JSON.parse(content);
        
        if (conversation.messages) {
          recentMessages.push(...conversation.messages.slice(-10)); // Last 10 messages per file
        }
      }
      
      // Format for Canvas context
      return recentMessages
        .filter(msg => msg.role !== 'system')
        .map(msg => {
          const role = msg.role === 'user' ? 'User' : 'Claude Canvas';
          const content = typeof msg.content === 'string' 
            ? msg.content 
            : this.extractTextFromContent(msg.content);
          return `${role}: ${content.slice(0, 200)}...`; // Truncate for context
        })
        .join('\n');
    } catch (error) {
      console.warn('Failed to load conversation history:', error);
      return 'No previous conversation history available.';
    }
  }
  
  private async createSessionWorkspace(sessionId: string, domain?: string): Promise<string> {
    // Create isolated workspace for this Canvas session
    const baseDir = await this.getCanvasWorkspaceDirectory();
    const sessionDir = `${baseDir}/sessions/${sessionId}`;
    
    await this.runtime.createProjectDirectory(sessionDir);
    
    // Create domain-specific subdirectories if applicable
    if (domain) {
      await this.runtime.createProjectDirectory(`${sessionDir}/${domain}`);
    }
    
    // Create assets directory for generated interfaces
    await this.runtime.createProjectDirectory(`${sessionDir}/interfaces`);
    
    return sessionDir;
  }
}

interface CanvasSession {
  id: string;
  userId: string;
  domain?: string;
  workingDirectory: string;
  createdAt: Date;
  lastAccessedAt: Date;
  interfaceCount: number;
  collaborators: string[];
  preferences: UserPreferences;
  context: SessionContext;
}

interface SessionContext {
  previousInterfaces: InterfaceHistoryEntry[];
  domainKnowledge: Record<string, any>;
  userContext: Record<string, any>;
}
```

### 4. Tool Permission System

**Interactive Security**: Real-time user approval for tool usage

```typescript
export class ToolPermissionManager {
  private pendingRequests: Map<string, ToolPermissionRequest> = new Map();
  private approvedTools: Map<string, Set<string>> = new Map(); // userId -> approved tools
  private websocketManager: WebSocketManager;
  
  constructor(websocketManager: WebSocketManager) {
    this.websocketManager = websocketManager;
  }
  
  async requestToolPermission(
    userId: string,
    sessionId: string,
    request: ToolPermissionRequest
  ): Promise<ToolPermissionResponse> {
    // Check if tool is already approved for this user
    const userApprovedTools = this.approvedTools.get(userId) || new Set();
    if (userApprovedTools.has(request.toolName)) {
      return { approved: true, toolUseId: request.toolUseId };
    }
    
    // Store pending request
    this.pendingRequissions.set(request.toolUseId, request);
    
    // Send real-time permission request to user
    await this.websocketManager.sendToSession(sessionId, {
      type: 'tool_permission_request',
      request: {
        toolUseId: request.toolUseId,
        toolName: request.toolName,
        description: this.getToolDescription(request.toolName),
        patterns: request.patterns,
        riskLevel: this.assessRiskLevel(request.toolName, request.patterns),
        estimatedImpact: this.estimateImpact(request.toolName, request.patterns)
      },
      timestamp: new Date().toISOString()
    });
    
    // Wait for user response (with timeout)
    return await this.waitForPermissionResponse(request.toolUseId, 30000); // 30 second timeout
  }
  
  async handlePermissionResponse(
    userId: string,
    toolUseId: string,
    approved: boolean,
    options?: PermissionResponseOptions
  ): Promise<void> {
    const request = this.pendingRequests.get(toolUseId);
    if (!request) {
      throw new Error(`Permission request ${toolUseId} not found`);
    }
    
    if (approved) {
      // Add to approved tools if user selected "always allow"
      if (options?.alwaysAllow) {
        const userApprovedTools = this.approvedTools.get(userId) || new Set();
        userApprovedTools.add(request.toolName);
        this.approvedTools.set(userId, userApprovedTools);
        
        // Persist approval
        await this.persistToolApproval(userId, request.toolName);
      }
      
      // Log approved tool usage
      await this.logToolUsage(userId, request.toolName, 'approved');
    } else {
      // Log denied tool usage
      await this.logToolUsage(userId, request.toolName, 'denied');
    }
    
    // Resolve pending request
    this.resolvePendingRequest(toolUseId, approved);
    this.pendingRequissions.delete(toolUseId);
  }
  
  private assessRiskLevel(toolName: string, patterns: string[]): 'low' | 'medium' | 'high' {
    const highRiskTools = ['bash', 'edit', 'write'];
    const highRiskPatterns = ['/etc/', '/usr/', '/bin/', '~/.ssh/', '*.key', '*.pem'];
    
    if (highRiskTools.includes(toolName)) {
      return 'high';
    }
    
    const hasHighRiskPattern = patterns.some(pattern => 
      highRiskPatterns.some(riskPattern => pattern.includes(riskPattern))
    );
    
    if (hasHighRiskPattern) {
      return 'high';
    }
    
    const mediumRiskTools = ['read', 'glob', 'ls'];
    if (mediumRiskTools.includes(toolName)) {
      return 'medium';
    }
    
    return 'low';
  }
  
  private getToolDescription(toolName: string): string {
    const descriptions: Record<string, string> = {
      'read': 'Read files from your system',
      'write': 'Create or modify files',
      'edit': 'Edit existing files',
      'bash': 'Execute command line operations',
      'glob': 'Search for files matching patterns',
      'ls': 'List directory contents',
      'grep': 'Search within file contents'
    };
    
    return descriptions[toolName] || `Use the ${toolName} tool`;
  }
}

interface ToolPermissionRequest {
  toolUseId: string;
  toolName: string;
  patterns: string[];
  context?: string;
}

interface ToolPermissionResponse {
  approved: boolean;
  toolUseId: string;
  error?: string;
}

interface PermissionResponseOptions {
  alwaysAllow?: boolean;
  timeLimit?: number; // minutes
  patternRestrictions?: string[];
}
```

### 5. Real-time Collaboration Engine (Enhanced)

**Multi-User Interface Generation**: Collaborative Canvas creation

```typescript
export class CanvasCollaborationEngine {
  private sessionparticipants: Map<string, Set<WebSocket>> = new Map();
  private sessionManager: CanvasSessionManager;
  private permissionManager: ToolPermissionManager;
  private activeGenerations: Map<string, GenerationState> = new Map();
  
  constructor(
    sessionManager: CanvasSessionManager,
    permissionManager: ToolPermissionManager
  ) {
    this.sessionManager = sessionManager;
    this.permissionManager = permissionManager;
  }
  
  async handleWebSocketConnection(
    websocket: WebSocket,
    sessionId: string,
    userId: string
  ) {
    // Add to session participants
    if (!this.sessionparticipants.has(sessionId)) {
      this.sessionparticipants.set(sessionId, new Set());
    }
    this.sessionparticipants.get(sessionId)!.add(websocket);
    
    // Notify other participants
    await this.broadcastToSession(sessionId, {
      type: 'user_joined',
      userId,
      timestamp: new Date().toISOString()
    }, websocket);
    
    // Send current session state
    await this.sendSessionState(websocket, sessionId);
    
    // Handle incoming messages
    websocket.onmessage = async (event) => {
      try {
        const message = JSON.parse(event.data);
        await this.handleCollaborationMessage(sessionId, userId, message);
      } catch (error) {
        await this.sendError(websocket, `Invalid message: ${error.message}`);
      }
    };
    
    websocket.onclose = () => {
      this.sessionparticipants.get(sessionId)?.delete(websocket);
      this.broadcastToSession(sessionId, {
        type: 'user_left',
        userId,
        timestamp: new Date().toISOString()
      });
    };
  }
  
  private async handleCollaborationMessage(
    sessionId: string,
    userId: string,
    message: CollaborationMessage
  ) {
    switch (message.type) {
      case 'generate_interface':
        await this.handleCollaborativeGeneration(sessionId, userId, message.prompt);
        break;
        
      case 'tool_permission_response':
        await this.permissionManager.handlePermissionResponse(
          userId,
          message.toolUseId,
          message.approved,
          message.options
        );
        break;
        
      case 'interface_feedback':
        await this.handleInterfaceFeedback(sessionId, userId, message.feedback);
        break;
        
      case 'collaboration_cursor':
        await this.broadcastCursorPosition(sessionId, userId, message.cursor);
        break;
        
      case 'interface_annotation':
        await this.handleInterfaceAnnotation(sessionId, userId, message.annotation);
        break;
    }
  }
  
  private async handleCollaborativeGeneration(
    sessionId: string,
    userId: string,
    prompt: string
  ) {
    // Check if generation is already in progress
    if (this.activeGenerations.has(sessionId)) {
      await this.broadcastToSession(sessionId, {
        type: 'generation_busy',
        message: 'Interface generation already in progress',
        timestamp: new Date().toISOString()
      });
      return;
    }
    
    // Start generation state tracking
    this.activeGenerations.set(sessionId, {
      userId,
      prompt,
      startTime: new Date(),
      status: 'generating'
    });
    
    // Broadcast generation start
    await this.broadcastToSession(sessionId, {
      type: 'collaborative_generation_started',
      userId,
      prompt,
      timestamp: new Date().toISOString()
    });
    
    try {
      // Stream interface generation to all participants
      for await (const response of this.sessionManager.generateInterface(sessionId, prompt)) {
        await this.broadcastToSession(sessionId, {
          type: 'collaborative_generation_update',
          response,
          userId,
          timestamp: new Date().toISOString()
        });
        
        // Handle tool permission requests with voting (for multi-user sessions)
        if (response.type === 'tool_permission_request') {
          await this.handleCollaborativePermissionRequest(
            sessionId,
            userId,
            response.permissionRequest!
          );
        }
      }
      
      // Generation completed
      this.activeGenerations.delete(sessionId);
      await this.broadcastToSession(sessionId, {
        type: 'collaborative_generation_completed',
        userId,
        timestamp: new Date().toISOString()
      });
      
    } catch (error) {
      this.activeGenerations.delete(sessionId);
      await this.broadcastToSession(sessionId, {
        type: 'collaborative_generation_error',
        error: error.message,
        userId,
        timestamp: new Date().toISOString()
      });
    }
  }
  
  private async handleCollaborativePermissionRequest(
    sessionId: string,
    requestingUserId: string,
    permissionRequest: ToolPermissionRequest
  ) {
    const participants = this.sessionparticipants.get(sessionId);
    if (!participants || participants.size <= 1) {
      // Single user - handle normally
      await this.permissionManager.requestToolPermission(
        requestingUserId,
        sessionId,
        permissionRequest
      );
      return;
    }
    
    // Multi-user - require consensus or admin approval
    await this.broadcastToSession(sessionId, {
      type: 'collaborative_tool_permission_request',
      request: permissionRequest,
      requestingUserId,
      requiresConsensus: true,
      timestamp: new Date().toISOString()
    });
    
    // TODO: Implement voting mechanism for multi-user tool permissions
  }
  
  private async broadcastToSession(
    sessionId: string,
    message: any,
    excludeSocket?: WebSocket
  ) {
    const participants = this.sessionparticipants.get(sessionId);
    if (!participants) return;
    
    const messageJson = JSON.stringify(message);
    participants.forEach(ws => {
      if (ws !== excludeSocket && ws.readyState === WebSocket.OPEN) {
        ws.send(messageJson);
      }
    });
  }
}

interface CollaborationMessage {
  type: 'generate_interface' | 'tool_permission_response' | 'interface_feedback' | 'collaboration_cursor' | 'interface_annotation';
  prompt?: string;
  toolUseId?: string;
  approved?: boolean;
  options?: PermissionResponseOptions;
  feedback?: InterfaceFeedback;
  cursor?: CursorPosition;
  annotation?: InterfaceAnnotation;
}

interface GenerationState {
  userId: string;
  prompt: string;
  startTime: Date;
  status: 'generating' | 'waiting_permission' | 'completed' | 'error';
}
```

## Enhanced Data Flow Architecture

### Canvas Interface Generation Flow

```mermaid
sequenceDiagram
    participant User as User Browser
    participant Server as Canvas Server
    participant Claude as Claude CLI
    participant History as Claude History
    participant Tools as Tool System

    User->>Server: Generate Interface Request
    Server->>History: Get Session Context
    History-->>Server: Conversation History
    
    Server->>Claude: Execute with Canvas Prompt
    Claude->>Tools: Request Tool Permission
    Tools->>Server: Permission Required
    Server->>User: Tool Permission Dialog
    User->>Server: Permission Response
    Server->>Claude: Continue Generation
    
    loop Streaming Response
        Claude->>Server: NDJSON Stream Chunk
        Server->>User: Real-time Interface Update
    end
    
    Claude->>History: Save Conversation
    Claude-->>Server: Generation Complete
    Server->>User: Final Interface Delivered
```

## Implementation Roadmap

### Phase 1: Core Integration (Months 1-2)
- **E01**: Implement Claude Code integration layer
- **E02**: Build runtime abstraction for cross-platform support
- **E03**: Create NDJSON streaming parser and handler
- **E04**: Develop tool permission system UI components

### Phase 2: Canvas Features (Months 3-4)
- **E05**: Implement universal interface generation prompts
- **E06**: Build session management with Claude SDK integration
- **E07**: Create real-time collaboration engine
- **E08**: Develop Canvas-specific validation and enhancement

### Phase 3: Production Readiness (Months 5-6)
- **E09**: Performance optimization and caching
- **E10**: Comprehensive security hardening
- **E11**: Cross-platform deployment and distribution
- **E12**: Monitoring, analytics, and quality assurance

## Benefits of Claude Code Integration

### 1. **Proven Architecture Foundation**
- Battle-tested streaming patterns
- Robust session management
- Comprehensive tool security

### 2. **Enhanced User Experience**
- Real-time interface generation
- Interactive tool permissions
- Seamless session continuity

### 3. **Superior Security Model**
- Granular tool control
- Process isolation
- Working directory restrictions

### 4. **Platform Independence**
- Cross-platform compatibility
- Runtime abstraction benefits
- Consistent behavior across environments

### 5. **Developer Experience**
- Comprehensive testing capabilities
- Mock runtime for development
- Quality gates and tooling

## Conclusion

This refined architecture leverages the proven patterns from Claude Code WebUI while adapting them for Claude Canvas's universal interface generation needs. By integrating with Claude CLI rather than the API directly, we gain access to sophisticated session management, tool permissions, and streaming capabilities that provide a superior foundation for building Claude Canvas.

The architecture maintains the universal, topic-agnostic principles from the original PRD while incorporating enterprise-grade security, real-time collaboration, and cross-platform compatibility. This approach ensures Claude Canvas can scale to support unlimited domains and use cases while maintaining consistent, high-quality user experiences.