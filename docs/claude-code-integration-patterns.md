# Claude Code Integration Patterns for Canvas Implementation

## Purpose

This document provides concrete implementation patterns and guidance for integrating Claude Canvas with Claude Code CLI, based on proven architectures from the Claude Code WebUI. These patterns ensure reliable, secure, and scalable integration while maintaining Canvas's universal interface generation capabilities.

## Integration Pattern Summary

### Pattern Overview
```
Claude Canvas Request → Runtime Abstraction → Claude CLI Execution → NDJSON Streaming → Real-time UI Updates
                    ↓
              Tool Permissions → User Approval → Continue Generation → Session Persistence
```

## Core Integration Patterns

### Pattern 1: Claude CLI Execution with Streaming

**Implementation Pattern:**
```typescript
// core/claude-execution.ts
export class ClaudeExecutionPattern {
  private runtime: CanvasRuntime;
  private claudePath: string;
  
  constructor(runtime: CanvasRuntime) {
    this.runtime = runtime;
  }
  
  async initialize(): Promise<void> {
    // Pattern: Detect Claude CLI installation
    this.claudePath = await this.detectClaudeInstallation();
    await this.validateClaudeVersion();
  }
  
  async *executeCanvasPrompt(
    prompt: string,
    options: CanvasExecutionOptions
  ): AsyncGenerator<StreamResponse> {
    // Pattern: Format Canvas-specific execution command
    const args = this.buildExecutionArgs(prompt, options);
    
    try {
      // Pattern: Execute with streaming NDJSON
      const stream = await this.runtime.executeClaudeCLI(
        this.claudePath,
        args,
        {
          workingDirectory: options.workingDirectory,
          env: this.buildEnvironment(options)
        }
      );
      
      // Pattern: Parse NDJSON stream
      for await (const line of stream) {
        if (line.trim()) {
          try {
            const response: StreamResponse = JSON.parse(line);
            yield this.processStreamResponse(response);
          } catch (parseError) {
            yield {
              type: 'error',
              error: `Failed to parse stream response: ${parseError.message}`,
              raw: line
            };
          }
        }
      }
    } catch (executionError) {
      yield {
        type: 'error',
        error: `Claude execution failed: ${executionError.message}`
      };
    }
  }
  
  private buildExecutionArgs(prompt: string, options: CanvasExecutionOptions): string[] {
    const args = [
      // Pattern: Canvas-optimized Claude arguments
      '--output-format', 'stream-json',
      '--verbose'
    ];
    
    // Pattern: Session continuity
    if (options.sessionId) {
      args.push('--resume', options.sessionId);
    }
    
    // Pattern: Tool restrictions
    if (options.allowedTools) {
      args.push('--allowed-tools', options.allowedTools.join(','));
    }
    
    // Pattern: Working directory context
    if (options.workingDirectory) {
      args.push('--cwd', options.workingDirectory);
    }
    
    // Pattern: Canvas prompt injection
    args.push(this.wrapCanvasPrompt(prompt));
    
    return args;
  }
  
  private wrapCanvasPrompt(userPrompt: string): string {
    return `
# Claude Canvas Universal Interface Generator

You are Claude Canvas, generating complete HTML interfaces for any domain.

## User Request
${userPrompt}

## Canvas Requirements
1. Generate self-contained HTML with embedded CSS/JS
2. No external dependencies - all resources inline
3. Mobile-first responsive design
4. WCAG 2.1 AA accessibility compliance
5. Interactive elements appropriate to request
6. Universal design patterns (domain-agnostic)
7. Progressive enhancement for core functionality

## Output Format
Provide complete, production-ready HTML interface.
`;
  }
}

interface CanvasExecutionOptions {
  sessionId?: string;
  workingDirectory: string;
  allowedTools?: string[];
  domain?: string;
  userPreferences?: Record<string, any>;
}
```

### Pattern 2: Session Management with Claude SDK Integration

**Implementation Pattern:**
```typescript
// session/canvas-session-pattern.ts
export class CanvasSessionPattern {
  private runtime: CanvasRuntime;
  private sessionStore: Map<string, CanvasSessionData> = new Map();
  
  async createSession(userId: string, domain?: string): Promise<string> {
    const sessionId = this.generateSessionId();
    const workingDirectory = await this.createSessionWorkspace(sessionId);
    
    // Pattern: Integrate with Claude SDK session tracking
    const sessionData: CanvasSessionData = {
      id: sessionId,
      userId,
      domain,
      workingDirectory,
      createdAt: new Date(),
      claudeSessionPath: await this.getClaudeSessionPath(sessionId)
    };
    
    this.sessionStore.set(sessionId, sessionData);
    return sessionId;
  }
  
  async getSessionContext(sessionId: string): Promise<CanvasContext> {
    const session = this.sessionStore.get(sessionId);
    if (!session) {
      throw new Error(`Session ${sessionId} not found`);
    }
    
    // Pattern: Load Claude SDK conversation history
    const conversationHistory = await this.loadClaudeHistory(session.claudeSessionPath);
    
    // Pattern: Extract Canvas-specific context
    const interfaceHistory = this.extractInterfaceHistory(conversationHistory);
    const userPreferences = await this.loadUserPreferences(session.userId);
    
    return {
      sessionId,
      userId: session.userId,
      domain: session.domain,
      workingDirectory: session.workingDirectory,
      conversationHistory: this.formatHistoryForCanvas(conversationHistory),
      interfaceHistory,
      userPreferences
    };
  }
  
  private async loadClaudeHistory(sessionPath: string): Promise<ConversationMessage[]> {
    // Pattern: Read from Claude SDK's history format
    try {
      if (await this.runtime.exists(sessionPath)) {
        const historyContent = await this.runtime.readTextFile(sessionPath);
        const history = JSON.parse(historyContent);
        return history.messages || [];
      }
    } catch (error) {
      console.warn('Failed to load Claude history:', error);
    }
    
    return [];
  }
  
  private extractInterfaceHistory(messages: ConversationMessage[]): InterfaceHistoryEntry[] {
    // Pattern: Extract generated interfaces from conversation
    return messages
      .filter(msg => msg.role === 'assistant' && this.containsHtmlInterface(msg.content))
      .map(msg => ({
        htmlContent: this.extractHtmlFromMessage(msg.content),
        timestamp: msg.timestamp || new Date().toISOString(),
        metadata: this.extractInterfaceMetadata(msg.content)
      }))
      .slice(-5); // Last 5 interfaces for context
  }
}
```

### Pattern 3: Tool Permission Integration

**Implementation Pattern:**
```typescript
// security/tool-permission-pattern.ts
export class ToolPermissionPattern {
  private permissionStore: Map<string, PendingPermission> = new Map();
  private websocketManager: WebSocketManager;
  
  async handleToolPermissionRequest(
    streamResponse: StreamResponse,
    sessionId: string,
    userId: string
  ): Promise<ToolPermissionResponse> {
    // Pattern: Extract tool permission details from Claude response
    const permissionData = this.extractPermissionData(streamResponse);
    
    const permission: PendingPermission = {
      id: permissionData.toolUseId,
      sessionId,
      userId,
      toolName: permissionData.toolName,
      patterns: permissionData.patterns,
      context: permissionData.context,
      riskLevel: this.assessRiskLevel(permissionData),
      timestamp: new Date()
    };
    
    this.permissionStore.set(permission.id, permission);
    
    // Pattern: Send real-time permission request to UI
    await this.websocketManager.sendToUser(userId, {
      type: 'tool_permission_request',
      permission: this.formatPermissionForUI(permission)
    });
    
    // Pattern: Wait for user response with timeout
    return await this.waitForUserResponse(permission.id, 30000);
  }
  
  async approvePermission(
    permissionId: string,
    approved: boolean,
    options?: PermissionOptions
  ): Promise<void> {
    const permission = this.permissionStore.get(permissionId);
    if (!permission) {
      throw new Error(`Permission ${permissionId} not found`);
    }
    
    if (approved) {
      // Pattern: Log approved tool usage
      await this.logToolUsage(permission, 'approved');
      
      // Pattern: Store user preference if "always allow"
      if (options?.alwaysAllow) {
        await this.storeToolPreference(permission.userId, permission.toolName, true);
      }
    } else {
      await this.logToolUsage(permission, 'denied');
    }
    
    // Pattern: Resolve the pending permission
    this.resolvePermission(permissionId, approved);
    this.permissionStore.delete(permissionId);
  }
  
  private formatPermissionForUI(permission: PendingPermission) {
    return {
      id: permission.id,
      toolName: permission.toolName,
      description: this.getToolDescription(permission.toolName),
      patterns: permission.patterns,
      riskLevel: permission.riskLevel,
      riskDescription: this.getRiskDescription(permission.riskLevel),
      estimatedImpact: this.getEstimatedImpact(permission.toolName, permission.patterns),
      context: permission.context
    };
  }
}
```

### Pattern 4: Real-time Streaming Integration

**Implementation Pattern:**
```typescript
// streaming/canvas-streaming-pattern.ts
export class CanvasStreamingPattern {
  private activeStreams: Map<string, StreamingSession> = new Map();
  private websocketManager: WebSocketManager;
  
  async *streamCanvasGeneration(
    sessionId: string,
    prompt: string,
    context: CanvasContext
  ): AsyncGenerator<CanvasStreamingResponse> {
    const streamingSession: StreamingSession = {
      sessionId,
      startTime: new Date(),
      status: 'active',
      participants: await this.getSessionParticipants(sessionId)
    };
    
    this.activeStreams.set(sessionId, streamingSession);
    
    try {
      // Pattern: Initialize Canvas generation
      yield { type: 'generation_started', sessionId, timestamp: new Date() };
      
      const execution = new ClaudeExecutionPattern(this.runtime);
      
      // Pattern: Stream Claude responses to all participants
      for await (const response of execution.executeCanvasPrompt(prompt, {
        sessionId: context.sessionId,
        workingDirectory: context.workingDirectory,
        allowedTools: await this.getAllowedTools(context.userId),
        domain: context.domain
      })) {
        // Pattern: Process different response types
        const processedResponse = await this.processStreamingResponse(response, context);
        
        // Pattern: Broadcast to all session participants
        await this.broadcastToSession(sessionId, processedResponse);
        
        yield processedResponse;
        
        // Pattern: Handle tool permission interrupts
        if (processedResponse.type === 'tool_permission_required') {
          streamingSession.status = 'waiting_permission';
          await this.handlePermissionInterrupt(sessionId, processedResponse.permissionRequest);
        }
      }
      
      // Pattern: Generation completed
      streamingSession.status = 'completed';
      yield { type: 'generation_completed', sessionId, timestamp: new Date() };
      
    } catch (error) {
      streamingSession.status = 'error';
      yield {
        type: 'generation_error',
        sessionId,
        error: error.message,
        timestamp: new Date()
      };
    } finally {
      this.activeStreams.delete(sessionId);
    }
  }
  
  private async processStreamingResponse(
    response: StreamResponse,
    context: CanvasContext
  ): Promise<CanvasStreamingResponse> {
    switch (response.type) {
      case 'claude_json':
        // Pattern: Extract and validate HTML interface
        const htmlContent = this.extractHtmlInterface(response.data);
        const validatedHtml = await this.validateCanvasInterface(htmlContent);
        
        return {
          type: 'interface_generated',
          sessionId: context.sessionId,
          htmlContent: validatedHtml,
          metadata: this.extractMetadata(response.data),
          timestamp: new Date()
        };
        
      case 'tool_use':
        // Pattern: Handle tool permission requests
        return {
          type: 'tool_permission_request',
          sessionId: context.sessionId,
          permissionRequest: this.formatPermissionRequest(response.data),
          timestamp: new Date()
        };
        
      case 'error':
        return {
          type: 'error',
          sessionId: context.sessionId,
          error: response.error,
          timestamp: new Date()
        };
        
      case 'done':
        // Pattern: Extract session ID for continuity
        const sessionId = this.extractSessionId(response.data);
        return {
          type: 'generation_complete',
          sessionId: sessionId || context.sessionId,
          timestamp: new Date()
        };
        
      default:
        return {
          type: 'stream_data',
          sessionId: context.sessionId,
          data: response,
          timestamp: new Date()
        };
    }
  }
}
```

### Pattern 5: Runtime Abstraction Implementation

**Implementation Pattern:**
```typescript
// runtime/canvas-runtime-pattern.ts
export class CanvasRuntimePattern implements CanvasRuntime {
  private baseRuntime: Runtime;
  
  constructor(baseRuntime: Runtime) {
    this.baseRuntime = baseRuntime;
  }
  
  // Pattern: Enhanced file operations for Canvas
  async readCanvasConfig(configPath: string): Promise<CanvasConfig> {
    try {
      const configContent = await this.baseRuntime.readTextFile(configPath);
      return JSON.parse(configContent);
    } catch (error) {
      // Pattern: Provide sensible defaults
      return this.getDefaultCanvasConfig();
    }
  }
  
  async writeInterfaceFile(
    sessionDir: string,
    fileName: string,
    htmlContent: string
  ): Promise<string> {
    // Pattern: Sanitize filename and create interface directory
    const sanitizedName = this.sanitizeFileName(fileName);
    const interfaceDir = `${sessionDir}/interfaces`;
    
    if (!await this.baseRuntime.exists(interfaceDir)) {
      await this.createDirectory(interfaceDir);
    }
    
    const filePath = `${interfaceDir}/${sanitizedName}.html`;
    await this.baseRuntime.writeTextFile(filePath, htmlContent, { mode: 0o644 });
    
    return filePath;
  }
  
  // Pattern: Claude CLI detection with Canvas-specific validation
  async detectClaudeInstallation(): Promise<ClaudeInstallation> {
    const candidates = await this.baseRuntime.findExecutable("claude");
    
    for (const candidate of candidates) {
      try {
        // Pattern: Validate Claude CLI for Canvas compatibility
        const result = await this.baseRuntime.runCommand(candidate, ["--version"]);
        
        if (result.success && result.stdout.includes("claude")) {
          const version = this.extractVersion(result.stdout);
          
          // Pattern: Check Canvas compatibility
          if (this.isCanvasCompatible(version)) {
            return {
              path: candidate,
              version,
              installationType: await this.detectInstallationType(candidate),
              canvasCompatible: true
            };
          }
        }
      } catch (error) {
        continue;
      }
    }
    
    throw new CanvasError(
      'Claude CLI not found or incompatible version',
      'CLAUDE_CLI_NOT_FOUND',
      'Please install Claude CLI version 1.0.0 or higher'
    );
  }
  
  // Pattern: Canvas-specific environment setup
  async setupCanvasEnvironment(sessionId: string): Promise<CanvasEnvironment> {
    const baseDir = await this.getCanvasWorkspaceDirectory();
    const sessionDir = `${baseDir}/sessions/${sessionId}`;
    
    // Pattern: Create session directory structure
    await this.createDirectory(sessionDir);
    await this.createDirectory(`${sessionDir}/interfaces`);
    await this.createDirectory(`${sessionDir}/assets`);
    await this.createDirectory(`${sessionDir}/temp`);
    
    return {
      sessionId,
      workingDirectory: sessionDir,
      interfacesDirectory: `${sessionDir}/interfaces`,
      assetsDirectory: `${sessionDir}/assets`,
      tempDirectory: `${sessionDir}/temp`
    };
  }
  
  private isCanvasCompatible(version: string): boolean {
    // Pattern: Semantic version checking for Canvas compatibility
    const minVersion = '1.0.0';
    return this.compareVersions(version, minVersion) >= 0;
  }
}
```

## Epic Implementation Mapping

### Epic E01: Core Platform Infrastructure
**Patterns to Implement:**
- Pattern 1: Claude CLI Execution with Streaming
- Pattern 5: Runtime Abstraction Implementation
- Basic FastAPI server with WebSocket support

**Key Files:**
- `core/claude-execution.ts`
- `runtime/canvas-runtime.ts`
- `server/fastapi-server.py`

### Epic E02: Real-time Collaboration Framework  
**Patterns to Implement:**
- Pattern 4: Real-time Streaming Integration
- WebSocket connection management
- Multi-user session coordination

**Key Files:**
- `streaming/canvas-streaming.ts`
- `collaboration/websocket-manager.ts`
- `session/multi-user-session.ts`

### Epic E03: Security & Performance Foundation
**Patterns to Implement:**
- Pattern 3: Tool Permission Integration
- HTML validation and sanitization
- Rate limiting and security middleware

**Key Files:**
- `security/tool-permission.ts`
- `security/html-validator.ts`
- `security/rate-limiter.ts`

### Epic E04: SplitSmart MVP
**Patterns to Implement:**
- Pattern 2: Session Management with Claude SDK Integration
- Domain-specific prompt engineering
- Expense management interface templates

**Key Files:**
- `session/canvas-session.ts`
- `domains/expense-management.ts`
- `templates/expense-interfaces.ts`

## Testing Patterns

### Pattern: Mock Runtime Testing
```typescript
// testing/mock-runtime-pattern.ts
export class MockCanvasRuntime implements CanvasRuntime {
  private files: Map<string, string> = new Map();
  private executionResults: Map<string, AsyncIterable<string>> = new Map();
  
  // Pattern: Mockable Claude CLI execution
  async executeClaudeCLI(
    command: string,
    args: string[],
    options: ExecuteOptions
  ): Promise<AsyncIterable<string>> {
    const key = `${command} ${args.join(' ')}`;
    const result = this.executionResults.get(key);
    
    if (!result) {
      throw new Error(`No mock result configured for: ${key}`);
    }
    
    return result;
  }
  
  // Pattern: Test helper methods
  setMockClaudeResponse(command: string, args: string[], responses: string[]) {
    const key = `${command} ${args.join(' ')}`;
    this.executionResults.set(key, this.createAsyncIterable(responses));
  }
  
  private async *createAsyncIterable(responses: string[]): AsyncIterable<string> {
    for (const response of responses) {
      yield response;
    }
  }
}
```

### Pattern: Integration Testing
```typescript
// testing/integration-test-pattern.ts
describe('Canvas Claude Integration', () => {
  let mockRuntime: MockCanvasRuntime;
  let canvasIntegrator: ClaudeCanvasIntegrator;
  
  beforeEach(() => {
    mockRuntime = new MockCanvasRuntime();
    canvasIntegrator = new ClaudeCanvasIntegrator(mockRuntime);
  });
  
  test('should generate HTML interface from user prompt', async () => {
    // Pattern: Mock Claude CLI responses
    mockRuntime.setMockClaudeResponse('claude', ['--output-format', 'stream-json'], [
      '{"type": "claude_json", "data": {"content": "<html>...</html>"}}',
      '{"type": "done", "sessionId": "test-session"}'
    ]);
    
    // Pattern: Test interface generation
    const responses = [];
    const request: InterfaceGenerationRequest = {
      userPrompt: 'Create a todo list interface',
      context: {
        sessionId: 'test-session',
        userId: 'test-user',
        workingDirectory: '/tmp/test',
        sessionHistory: '',
        userPreferences: {}
      }
    };
    
    for await (const response of canvasIntegrator.generateUniversalInterface(request)) {
      responses.push(response);
    }
    
    expect(responses).toHaveLength(2);
    expect(responses[0].type).toBe('interface_generated');
    expect(responses[1].type).toBe('generation_complete');
  });
});
```

## Deployment Patterns

### Pattern: Production Deployment
```typescript
// deployment/production-pattern.ts
export class ProductionDeploymentPattern {
  async deployCanvas(environment: 'staging' | 'production'): Promise<DeploymentResult> {
    // Pattern: Validate Claude CLI availability
    await this.validateClaudeInstallation();
    
    // Pattern: Setup Canvas workspace
    await this.setupCanvasWorkspace(environment);
    
    // Pattern: Configure security settings
    await this.configureSecuritySettings(environment);
    
    // Pattern: Start Canvas server
    return await this.startCanvasServer(environment);
  }
  
  private async validateClaudeInstallation(): Promise<void> {
    const runtime = new DenoCanvasRuntime();
    try {
      const installation = await runtime.detectClaudeInstallation();
      if (!installation.canvasCompatible) {
        throw new Error(`Claude CLI version ${installation.version} is not Canvas-compatible`);
      }
    } catch (error) {
      throw new Error('Claude CLI validation failed: ' + error.message);
    }
  }
}
```

## Migration Guide

### From v1.0 (Claude API) to v2.0 (Claude Code)

1. **Replace Claude API Integration:**
```typescript
// OLD v1.0 approach
const response = await fetch('https://api.anthropic.com/v1/messages', {
  method: 'POST',
  headers: { 'Authorization': `Bearer ${apiKey}` },
  body: JSON.stringify({ messages: [...] })
});

// NEW v2.0 approach  
const execution = new ClaudeExecutionPattern(runtime);
for await (const response of execution.executeCanvasPrompt(prompt, options)) {
  // Handle streaming responses
}
```

2. **Update Session Management:**
```typescript
// OLD v1.0 approach - Custom PostgreSQL storage
await db.query('INSERT INTO sessions ...');

// NEW v2.0 approach - Claude SDK integration
const context = await sessionManager.getSessionContext(sessionId);
// Claude SDK handles conversation history automatically
```

3. **Add Tool Permission System:**
```typescript
// NEW v2.0 requirement - Handle tool permissions
if (response.type === 'tool_permission_request') {
  const approved = await permissionManager.requestPermission(response.permissionRequest);
  if (!approved) {
    // Handle denied permission
  }
}
```

## Conclusion

These integration patterns provide a comprehensive foundation for implementing Claude Canvas with Claude Code integration. The patterns are battle-tested from the Claude Code WebUI and adapted for Canvas's universal interface generation needs.

By following these patterns, development teams can:
- Build reliable Claude CLI integration with proper error handling
- Implement secure tool permission systems
- Create real-time streaming experiences
- Maintain cross-platform compatibility
- Ensure comprehensive testing coverage

The patterns align with the epic structure (E01-E06) established in the project backlog and provide concrete implementation guidance for each development phase.