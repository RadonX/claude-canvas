# Claude Code Integration Analysis for Claude Canvas

## Executive Summary

After analyzing the Claude Code WebUI architecture, we've identified critical integration patterns that fundamentally change our Claude Canvas architecture. The key insight is that **Claude Canvas must integrate with Claude Code CLI rather than the Claude API directly**, leveraging proven patterns from the WebUI implementation.

## Key Architectural Findings

### 1. Claude CLI Integration Pattern

**WebUI Pattern:**
```typescript
// Claude CLI execution with streaming
const response = await claude.execute(message, {
  workingDirectory: projectPath,
  resume: sessionId || undefined,
  verbose: true,
  outputFormat: 'stream-json'
});

// Stream processing
for await (const chunk of response) {
  const streamResponse: StreamResponse = JSON.parse(chunk);
  // Handle different response types
}
```

**Canvas Implication:** 
- Replace direct Claude API integration with Claude CLI execution
- Use NDJSON streaming instead of HTTP API responses
- Leverage built-in session management and history system

### 2. Session Management Architecture

**WebUI Pattern:**
```typescript
// Session continuity via resume parameter
const options: ClaudeExecuteOptions = {
  workingDirectory: workingDirectory || process.cwd(),
  resume: sessionId || undefined,  // Session continuity
  verbose: true,
  outputFormat: 'stream-json'
};

// Session ID extraction from streaming responses
const sessionId = extractSessionId(response.data);
```

**Canvas Implication:**
- Use Claude SDK's built-in history system instead of custom PostgreSQL storage
- Session continuity via `resume` parameter
- File-based conversation persistence
- Working directory context for multi-domain support

### 3. Streaming Response Architecture

**WebUI Pattern:**
```typescript
interface StreamResponse {
  type: "claude_json" | "error" | "done" | "aborted";
  data?: unknown;                     // SDKMessage for claude_json
  error?: string;                     // Error details
}

// Stream parsing pipeline
const reader = response.body?.getReader();
const decoder = new TextDecoder();

while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  
  const chunk = decoder.decode(value);
  const lines = chunk.split('\n').filter(line => line.trim());
  
  for (const line of lines) {
    const streamResponse: StreamResponse = JSON.parse(line);
    await handleStreamResponse(streamResponse);
  }
}
```

**Canvas Implication:**
- Implement NDJSON streaming parser
- Handle multiple response types (claude_json, error, done, aborted)
- Real-time UI updates based on streaming responses

### 4. Tool Permission System

**WebUI Pattern:**
```typescript
interface ToolPermissionRequest {
  toolName: string;
  patterns: string[];
  toolUseId: string;
}

// Permission dialog component
export function PermissionDialog({ request, onAllow, onDeny }: PermissionDialogProps) {
  return (
    <div className="permission-dialog">
      <h3>Permission Required</h3>
      <p>Claude wants to use the <code>{request.toolName}</code> tool.</p>
      <ul>
        {request.patterns.map(pattern => (
          <li key={pattern}><code>{pattern}</code></li>
        ))}
      </ul>
      <div className="actions">
        <button onClick={() => onAllow(request.toolUseId)}>Allow</button>
        <button onClick={() => onDeny(request.toolUseId)}>Deny</button>
      </div>
    </div>
  );
}
```

**Canvas Implication:**
- Implement interactive tool permission system
- Real-time permission dialogs during HTML generation
- Granular tool control for security
- User approval workflow integration

### 5. Runtime Abstraction Layer

**WebUI Pattern:**
```typescript
export interface Runtime {
  // File operations
  readTextFile(path: string): Promise<string>;
  writeTextFile(path: string, content: string, options?: { mode?: number }): Promise<void>;
  exists(path: string): Promise<boolean>;
  
  // Process execution
  runCommand(command: string, args: string[], options?: { env?: Record<string, string> }): Promise<CommandResult>;
  
  // Environment access
  getEnv(key: string): string | undefined;
  getPlatform(): "windows" | "darwin" | "linux";
}
```

**Canvas Implication:**
- Platform-independent operations for cross-platform support
- Standardized file system and process interfaces
- Testable architecture via runtime mocking

## Revised Architecture Components

### 1. Claude Code Integration Layer (Revised)

```typescript
import { ClaudeSDK, ClaudeExecuteOptions } from '@anthropic-ai/claude-sdk';

export class ClaudeCodeIntegrator {
  private claude: ClaudeSDK;
  private runtime: Runtime;
  
  constructor(runtime: Runtime) {
    this.runtime = runtime;
    this.claude = new ClaudeSDK();
  }
  
  async *generateHtmlInterface(
    prompt: string,
    context: InterfaceGenerationContext
  ): AsyncGenerator<InterfaceResponse> {
    // Format prompt for HTML interface generation
    const formattedPrompt = this.formatPromptForInterface(prompt, context);
    
    // Configure Claude execution options
    const options: ClaudeExecuteOptions = {
      workingDirectory: context.workingDirectory,
      resume: context.sessionId,
      verbose: true,
      outputFormat: 'stream-json',
      allowedTools: context.allowedTools || undefined
    };
    
    try {
      // Execute Claude with streaming response
      const response = await this.claude.execute(formattedPrompt, options);
      
      for await (const chunk of response) {
        const streamResponse: StreamResponse = JSON.parse(chunk);
        
        switch (streamResponse.type) {
          case 'claude_json':
            yield await this.processClaudeResponse(streamResponse.data);
            break;
          case 'error':
            yield { type: 'error', error: streamResponse.error };
            break;
          case 'done':
            yield { type: 'complete', sessionId: this.extractSessionId(streamResponse) };
            break;
          case 'aborted':
            yield { type: 'aborted' };
            break;
        }
      }
    } catch (error) {
      yield { type: 'error', error: error.message };
    }
  }
  
  private formatPromptForInterface(prompt: string, context: InterfaceGenerationContext): string {
    return `
You are Claude Canvas, an AI that generates complete, interactive HTML interfaces for any domain or use case.

User Request: ${prompt}

Domain Context: ${context.domain || 'universal'}
User Preferences: ${JSON.stringify(context.userPreferences)}
Session History: ${context.sessionHistory}

Generate a complete, self-contained HTML interface that:
1. Is fully responsive and mobile-friendly
2. Contains embedded CSS and JavaScript (no external dependencies)
3. Follows WCAG 2.1 AA accessibility guidelines
4. Includes interactive elements relevant to the user's request
5. Uses modern web standards and best practices

Return the complete HTML as a single, ready-to-use interface.
`;
  }
  
  private async processClaudeResponse(data: any): Promise<InterfaceResponse> {
    // Extract HTML content from Claude response
    const htmlContent = this.extractHtmlFromResponse(data);
    
    // Validate and sanitize HTML
    const sanitizedHtml = await this.sanitizeHtml(htmlContent);
    
    // Extract metadata
    const metadata = this.extractMetadata(data);
    
    return {
      type: 'interface',
      htmlContent: sanitizedHtml,
      metadata,
      timestamp: new Date().toISOString()
    };
  }
}

interface InterfaceGenerationContext {
  workingDirectory: string;
  sessionId?: string;
  domain?: string;
  userPreferences: Record<string, any>;
  sessionHistory: string;
  allowedTools?: string[];
}

interface InterfaceResponse {
  type: 'interface' | 'error' | 'complete' | 'aborted' | 'permission_request';
  htmlContent?: string;
  metadata?: Record<string, any>;
  error?: string;
  sessionId?: string;
  permissionRequest?: ToolPermissionRequest;
  timestamp: string;
}
```

### 2. Session Management System (Revised)

```typescript
export class CanvasSessionManager {
  private runtime: Runtime;
  private claudeIntegrator: ClaudeCodeIntegrator;
  
  constructor(runtime: Runtime) {
    this.runtime = runtime;
    this.claudeIntegrator = new ClaudeCodeIntegrator(runtime);
  }
  
  async createSession(
    userId: string, 
    domain: string, 
    workingDirectory: string
  ): Promise<CanvasSession> {
    const sessionId = this.generateSessionId();
    
    const session: CanvasSession = {
      id: sessionId,
      userId,
      domain,
      workingDirectory,
      createdAt: new Date(),
      lastAccessedAt: new Date(),
      interfaceHistory: [],
      context: {}
    };
    
    // Store session metadata (not full history - that's handled by Claude SDK)
    await this.storeSessionMetadata(session);
    
    return session;
  }
  
  async *generateInterface(
    sessionId: string,
    userPrompt: string
  ): AsyncGenerator<InterfaceResponse> {
    const session = await this.getSession(sessionId);
    if (!session) {
      throw new Error(`Session ${sessionId} not found`);
    }
    
    // Get user preferences and context
    const context: InterfaceGenerationContext = {
      workingDirectory: session.workingDirectory,
      sessionId: session.id,
      domain: session.domain,
      userPreferences: await this.getUserPreferences(session.userId),
      sessionHistory: await this.getSessionHistory(sessionId),
      allowedTools: await this.getAllowedTools(session.userId)
    };
    
    // Generate interface using Claude Code
    for await (const response of this.claudeIntegrator.generateHtmlInterface(userPrompt, context)) {
      // Store interface in session history
      if (response.type === 'interface') {
        await this.addToInterfaceHistory(sessionId, {
          prompt: userPrompt,
          htmlContent: response.htmlContent!,
          timestamp: response.timestamp,
          metadata: response.metadata
        });
      }
      
      yield response;
    }
    
    // Update last accessed time
    await this.updateSessionAccess(sessionId);
  }
  
  private async getSessionHistory(sessionId: string): Promise<string> {
    // Use Claude SDK's built-in history system
    // This reads from ~/.claude/histories/ automatically
    const historyDir = await this.getClaudeHistoryDirectory();
    const sessionFiles = await this.findSessionFiles(historyDir, sessionId);
    
    const messages = [];
    for (const file of sessionFiles) {
      const content = await this.runtime.readTextFile(file);
      const parsed = JSON.parse(content);
      messages.push(...parsed.messages || []);
    }
    
    // Format as context for next request
    return messages
      .slice(-10) // Last 10 messages for context
      .map(msg => `${msg.role}: ${msg.content}`)
      .join('\n');
  }
}

interface CanvasSession {
  id: string;
  userId: string;
  domain: string;
  workingDirectory: string;
  createdAt: Date;
  lastAccessedAt: Date;
  interfaceHistory: InterfaceHistoryEntry[];
  context: Record<string, any>;
}

interface InterfaceHistoryEntry {
  prompt: string;
  htmlContent: string;
  timestamp: string;
  metadata?: Record<string, any>;
}
```

### 3. Real-time Collaboration (Revised)

```typescript
export class CollaborationEngine {
  private sessions: Map<string, Set<WebSocket>> = new Map();
  private sessionManager: CanvasSessionManager;
  
  constructor(sessionManager: CanvasSessionManager) {
    this.sessionManager = sessionManager;
  }
  
  async handleWebSocketConnection(
    websocket: WebSocket,
    sessionId: string,
    userId: string
  ) {
    // Add to session participants
    if (!this.sessions.has(sessionId)) {
      this.sessions.set(sessionId, new Set());
    }
    this.sessions.get(sessionId)!.add(websocket);
    
    // Handle incoming messages
    websocket.onmessage = async (event) => {
      const message = JSON.parse(event.data);
      
      switch (message.type) {
        case 'generate_interface':
          await this.handleInterfaceGeneration(sessionId, message.prompt, userId);
          break;
        case 'tool_permission_response':
          await this.handleToolPermissionResponse(sessionId, message);
          break;
      }
    };
    
    websocket.onclose = () => {
      this.sessions.get(sessionId)?.delete(websocket);
    };
  }
  
  private async handleInterfaceGeneration(
    sessionId: string,
    prompt: string,
    userId: string
  ) {
    // Broadcast generation start to all session participants
    this.broadcastToSession(sessionId, {
      type: 'generation_started',
      userId,
      prompt,
      timestamp: new Date().toISOString()
    });
    
    try {
      // Stream interface generation to all participants
      for await (const response of this.sessionManager.generateInterface(sessionId, prompt)) {
        this.broadcastToSession(sessionId, {
          type: 'generation_update',
          response,
          timestamp: new Date().toISOString()
        });
        
        // Handle tool permission requests
        if (response.type === 'permission_request') {
          await this.handleToolPermissionRequest(sessionId, response.permissionRequest!);
        }
      }
    } catch (error) {
      this.broadcastToSession(sessionId, {
        type: 'generation_error',
        error: error.message,
        timestamp: new Date().toISOString()
      });
    }
  }
  
  private async handleToolPermissionRequest(
    sessionId: string,
    permissionRequest: ToolPermissionRequest
  ) {
    // Send permission request to all session participants
    this.broadcastToSession(sessionId, {
      type: 'tool_permission_request',
      request: permissionRequest,
      timestamp: new Date().toISOString()
    });
  }
  
  private broadcastToSession(sessionId: string, message: any) {
    const participants = this.sessions.get(sessionId);
    if (!participants) return;
    
    const messageJson = JSON.stringify(message);
    participants.forEach(ws => {
      if (ws.readyState === WebSocket.OPEN) {
        ws.send(messageJson);
      }
    });
  }
}
```

## Integration Architecture Comparison

### Original Architecture (Claude API Direct)
```
Browser → FastAPI → Claude API → HTML Response → Browser
```

### Revised Architecture (Claude Code Integration)
```
Browser → FastAPI → Claude CLI → NDJSON Stream → Real-time Updates → Browser
                 ↓
            Tool Permissions → User Approval → Continue Generation
```

## Implementation Implications

### 1. Major Architecture Changes Required

1. **Replace Claude API Integration** with Claude CLI execution
2. **Implement NDJSON Streaming** instead of HTTP API responses  
3. **Add Tool Permission System** for user approval workflow
4. **Leverage Claude SDK History** instead of custom PostgreSQL storage
5. **Add Runtime Abstraction** for cross-platform compatibility

### 2. New Components Needed

1. **Claude CLI Path Detection** - Universal executable finding
2. **Stream Parser** - NDJSON response processing
3. **Permission Dialog System** - Interactive tool approval
4. **Runtime Interface** - Platform-independent operations
5. **Session Continuity** - Built-in history integration

### 3. Enhanced Security Model

1. **Granular Tool Permissions** - Per-tool user approval
2. **Working Directory Isolation** - Project-specific contexts
3. **Tool Whitelisting** - Configurable tool restrictions
4. **Real-time Permission Requests** - Interactive security

## Benefits of Claude Code Integration

### 1. **Proven Architecture**
- Battle-tested patterns from Claude Code WebUI
- Comprehensive tool permission system
- Robust session management

### 2. **Enhanced Security**
- Granular tool control
- User approval workflow
- Sandboxed execution environment

### 3. **Better User Experience**
- Real-time streaming responses
- Interactive permission dialogs
- Session continuity across requests

### 4. **Platform Independence**
- Cross-platform compatibility
- Runtime abstraction layer
- Testable architecture

## Next Steps

1. **Revise Core Architecture Specification** to use Claude Code integration
2. **Update Epic Implementation Plans** to reflect new patterns
3. **Design Tool Permission UI Components** for Canvas interface
4. **Plan Migration from Claude API** to Claude CLI integration
5. **Update Development Roadmap** with new technical requirements

This analysis fundamentally changes our approach to Claude Canvas, ensuring we build on proven patterns while leveraging the full power of Claude Code's sophisticated architecture.