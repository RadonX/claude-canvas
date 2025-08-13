# Claude Code Integration Layer

## Overview

The Claude Code Integration Layer is the heart of Claude Canvas, responsible for transforming Claude Code CLI into a dynamic interface generator. This layer implements proven patterns from Claude Code WebUI while extending them for universal interface generation.

## Core Components

### ClaudeCanvasIntegrator

The main interface generator that orchestrates Claude Code CLI execution for Canvas-specific prompts.

```typescript
export class ClaudeCanvasIntegrator {
  private runtime: CanvasRuntime;
  private claudePath: string;
  private sessionManager: CanvasSessionManager;
  private toolPermissionManager: ToolPermissionManager;

  async *executeCanvasPrompt(
    prompt: string,
    options: CanvasExecutionOptions
  ): AsyncGenerator<StreamResponse> {
    const args = this.buildExecutionArgs(prompt, options);
    const stream = await this.runtime.executeClaudeCLI(
      this.claudePath, args, { workingDirectory: options.workingDirectory }
    );

    for await (const chunk of stream) {
      const parsed = this.parseNDJSONChunk(chunk);
      if (parsed.type === 'tool_use_request') {
        yield* this.handleToolPermission(parsed);
      } else {
        yield this.processStreamResponse(parsed);
      }
    }
  }

  private buildExecutionArgs(prompt: string, options: CanvasExecutionOptions): string[] {
    return [
      '--no-confirm',
      '--format', 'json',
      '--system', this.buildCanvasSystemPrompt(options),
      prompt
    ];
  }

  private buildCanvasSystemPrompt(options: CanvasExecutionOptions): string {
    return `You are Claude Canvas, a universal interface generator.
    
Generate self-contained HTML interfaces for: ${options.domain || 'any topic'}
Requirements:
- Single HTML file with embedded CSS and JavaScript
- Progressive enhancement for accessibility
- Mobile-responsive design
- WCAG 2.1 AA compliance
- Zero external dependencies

Current context: ${options.context || 'New interface generation'}`;
  }
}
```

### Runtime Abstraction Layer

Cross-platform abstraction supporting both Deno and Node.js environments.

```typescript
export interface CanvasRuntime {
  executeClaudeCLI(
    claudePath: string,
    args: string[],
    options: ExecutionOptions
  ): AsyncGenerator<Buffer>;
  
  createWorkspace(sessionId: string): Promise<string>;
  cleanupWorkspace(workspacePath: string): Promise<void>;
  writeFile(path: string, content: string): Promise<void>;
  readFile(path: string): Promise<string>;
}

// Deno Implementation
export class DenoCanvasRuntime implements CanvasRuntime {
  async *executeClaudeCLI(
    claudePath: string,
    args: string[],
    options: ExecutionOptions
  ): AsyncGenerator<Buffer> {
    const command = new Deno.Command(claudePath, {
      args,
      cwd: options.workingDirectory,
      stdout: 'piped',
      stderr: 'piped',
    });

    const process = command.spawn();
    const reader = process.stdout.getReader();
    
    try {
      while (true) {
        const { value, done } = await reader.read();
        if (done) break;
        yield Buffer.from(value);
      }
    } finally {
      reader.releaseLock();
      await process.status;
    }
  }

  async createWorkspace(sessionId: string): Promise<string> {
    const workspacePath = `/tmp/claude-canvas-${sessionId}`;
    await Deno.mkdir(workspacePath, { recursive: true });
    return workspacePath;
  }
}

// Node.js Implementation  
export class NodeCanvasRuntime implements CanvasRuntime {
  async *executeClaudeCLI(
    claudePath: string,
    args: string[],
    options: ExecutionOptions
  ): AsyncGenerator<Buffer> {
    const { spawn } = await import('child_process');
    const process = spawn(claudePath, args, {
      cwd: options.workingDirectory,
      stdio: ['pipe', 'pipe', 'pipe'],
    });

    const stream = process.stdout;
    for await (const chunk of stream) {
      yield chunk;
    }
  }

  async createWorkspace(sessionId: string): Promise<string> {
    const { mkdtemp, mkdir } = await import('fs/promises');
    const { tmpdir } = await import('os');
    const { join } = await import('path');
    
    const workspacePath = await mkdtemp(join(tmpdir(), 'claude-canvas-'));
    return workspacePath;
  }
}
```

### NDJSON Stream Parser

Processes Claude Code CLI's NDJSON response format for real-time interface generation.

```typescript
export class NDJSONStreamParser {
  private buffer = '';

  *parseStream(chunk: Buffer): Generator<StreamResponse> {
    this.buffer += chunk.toString();
    const lines = this.buffer.split('\n');
    
    // Keep incomplete line in buffer
    this.buffer = lines.pop() || '';
    
    for (const line of lines) {
      if (line.trim()) {
        try {
          const parsed = JSON.parse(line);
          yield this.transformResponse(parsed);
        } catch (error) {
          console.warn('Failed to parse NDJSON line:', line, error);
        }
      }
    }
  }

  private transformResponse(data: any): StreamResponse {
    switch (data.type) {
      case 'tool_use':
        return {
          type: 'tool_permission_request',
          toolName: data.tool_name,
          parameters: data.parameters,
          riskLevel: this.assessRisk(data),
          timestamp: Date.now()
        };
      
      case 'content':
        return {
          type: 'interface_generation',
          content: data.content,
          metadata: this.extractMetadata(data),
          timestamp: Date.now()
        };
      
      case 'error':
        return {
          type: 'generation_error',
          message: data.message,
          code: data.code,
          timestamp: Date.now()
        };
      
      default:
        return {
          type: 'unknown',
          data,
          timestamp: Date.now()
        };
    }
  }
}
```

### Canvas Prompt Engineering

Specialized prompts for universal interface generation.

```typescript
export class CanvasPromptBuilder {
  buildSystemPrompt(options: CanvasPromptOptions): string {
    const basePrompt = `You are Claude Canvas, a universal interface generator that creates self-contained web applications.

CORE MISSION: Transform any request into a functional, beautiful web interface.

GENERATION RULES:
1. Output ONLY a single HTML file with embedded CSS and JavaScript
2. Make it fully functional - no external dependencies
3. Progressive enhancement for accessibility (WCAG 2.1 AA)
4. Mobile-responsive design with modern CSS Grid/Flexbox
5. Include relevant interactive features and data visualization
6. Use semantic HTML5 elements for structure
7. Implement proper form validation and error handling
8. Add smooth transitions and micro-interactions

TECHNICAL REQUIREMENTS:
- HTML5 semantic structure
- CSS3 with CSS Variables for theming
- ES2022 JavaScript (no transpiling needed)
- Responsive design (320px to 4K)
- Dark/light mode support
- Keyboard navigation
- Screen reader compatibility
- Print-friendly styles`;

    if (options.domain) {
      return basePrompt + `\n\nDOMAIN CONTEXT: ${options.domain}`;
    }

    if (options.previousInterfaces?.length) {
      const context = options.previousInterfaces
        .map(i => `- ${i.title}: ${i.description}`)
        .join('\n');
      return basePrompt + `\n\nPREVIOUS INTERFACES:\n${context}`;
    }

    return basePrompt;
  }

  buildUserPrompt(request: string, context?: string): string {
    let prompt = `Create a web interface for: ${request}`;
    
    if (context) {
      prompt += `\n\nAdditional context: ${context}`;
    }

    prompt += `\n\nGenerate a complete, self-contained HTML file that provides a functional interface for this request. Focus on user experience and make it intuitive to use.`;

    return prompt;
  }

  buildEnhancementPrompt(
    currentHTML: string,
    enhancementRequest: string
  ): string {
    return `Enhance this existing interface:

${currentHTML}

Enhancement request: ${enhancementRequest}

Provide the complete updated HTML file with the requested enhancements while maintaining all existing functionality.`;
  }
}
```

## Integration Patterns

### Tool Permission Integration

```typescript
export class ToolPermissionIntegration {
  private permissionManager: ToolPermissionManager;
  private wsManager: WebSocketManager;

  async handleToolUse(
    sessionId: string,
    toolRequest: ToolUseRequest
  ): Promise<ToolUseResponse> {
    // Send permission request to all session participants
    const permissionRequest = {
      type: 'tool_permission_request',
      sessionId,
      toolName: toolRequest.name,
      parameters: toolRequest.parameters,
      riskLevel: this.assessRisk(toolRequest),
      requestId: generateId()
    };

    await this.wsManager.broadcast(sessionId, permissionRequest);

    // Wait for user approval (with timeout)
    const approval = await this.permissionManager.waitForApproval(
      permissionRequest.requestId,
      { timeout: 30000 }
    );

    if (approval.approved) {
      return {
        type: 'tool_approved',
        requestId: permissionRequest.requestId,
        proceed: true
      };
    } else {
      return {
        type: 'tool_denied',
        requestId: permissionRequest.requestId,
        reason: approval.reason,
        proceed: false
      };
    }
  }
}
```

### Session History Integration

```typescript
export class SessionHistoryIntegration {
  private claudeSDK: ClaudeSDK;

  async buildContextForSession(sessionId: string): Promise<SessionContext> {
    // Leverage Claude SDK's conversation history
    const conversation = await this.claudeSDK.getConversation(sessionId);
    const recentInterfaces = await this.extractInterfacesFromHistory(conversation);
    
    return {
      conversationHistory: conversation.messages,
      generatedInterfaces: recentInterfaces,
      userPreferences: await this.getUserPreferences(sessionId),
      domainKnowledge: await this.aggregateDomainKnowledge(recentInterfaces)
    };
  }

  private async extractInterfacesFromHistory(
    conversation: Conversation
  ): Promise<GeneratedInterface[]> {
    return conversation.messages
      .filter(msg => msg.role === 'assistant' && msg.content.includes('<html'))
      .map(msg => ({
        id: generateId(),
        html: this.extractHTML(msg.content),
        title: this.extractTitle(msg.content),
        description: this.extractDescription(msg.content),
        timestamp: msg.timestamp,
        domain: this.inferDomain(msg.content)
      }));
  }
}
```

## Error Handling and Resilience

### Circuit Breaker Pattern

```typescript
export class ClaudeIntegrationCircuitBreaker {
  private failures = 0;
  private lastFailureTime = 0;
  private state: 'closed' | 'open' | 'half-open' = 'closed';
  
  private readonly failureThreshold = 5;
  private readonly recoveryTimeout = 60000; // 1 minute

  async execute<T>(operation: () => Promise<T>): Promise<T> {
    if (this.state === 'open') {
      if (Date.now() - this.lastFailureTime > this.recoveryTimeout) {
        this.state = 'half-open';
      } else {
        throw new Error('Claude integration circuit breaker is open');
      }
    }

    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }

  private onSuccess(): void {
    this.failures = 0;
    this.state = 'closed';
  }

  private onFailure(): void {
    this.failures++;
    this.lastFailureTime = Date.now();
    
    if (this.failures >= this.failureThreshold) {
      this.state = 'open';
    }
  }
}
```

## Performance Optimizations

### Stream Buffering and Batching

```typescript
export class StreamOptimizer {
  private buffer: StreamResponse[] = [];
  private batchSize = 10;
  private flushInterval = 100; // ms

  constructor(private onFlush: (batch: StreamResponse[]) => void) {
    setInterval(() => this.flush(), this.flushInterval);
  }

  add(response: StreamResponse): void {
    this.buffer.push(response);
    
    if (this.buffer.length >= this.batchSize) {
      this.flush();
    }
  }

  private flush(): void {
    if (this.buffer.length > 0) {
      this.onFlush([...this.buffer]);
      this.buffer.length = 0;
    }
  }
}
```

## Testing Strategy

### Mock Runtime for Testing

```typescript
export class MockCanvasRuntime implements CanvasRuntime {
  private responses: Buffer[] = [];
  private currentIndex = 0;

  constructor(private mockResponses: string[]) {
    this.responses = mockResponses.map(r => Buffer.from(r));
  }

  async *executeClaudeCLI(): AsyncGenerator<Buffer> {
    for (const response of this.responses) {
      yield response;
      await new Promise(resolve => setTimeout(resolve, 10));
    }
  }

  async createWorkspace(sessionId: string): Promise<string> {
    return `/mock/workspace/${sessionId}`;
  }

  async cleanupWorkspace(): Promise<void> {
    // Mock cleanup
  }
}
```

## Security Considerations

### Input Sanitization

```typescript
export class InputSanitizer {
  sanitizePrompt(prompt: string): string {
    return prompt
      .replace(/[<>]/g, '') // Remove HTML tags
      .replace(/javascript:/gi, '') // Remove javascript: protocols
      .replace(/on\w+\s*=/gi, '') // Remove event handlers
      .trim()
      .substring(0, 10000); // Limit length
  }

  validateCanvasOptions(options: CanvasExecutionOptions): void {
    if (options.workingDirectory && !this.isValidWorkspaceDirectory(options.workingDirectory)) {
      throw new Error('Invalid working directory');
    }

    if (options.domain && !this.isValidDomain(options.domain)) {
      throw new Error('Invalid domain specification');
    }
  }

  private isValidWorkspaceDirectory(path: string): boolean {
    return path.startsWith('/tmp/claude-canvas-') || 
           path.startsWith('/var/tmp/claude-canvas-');
  }
}
```

This integration layer provides the foundation for Claude Canvas by transforming Claude Code CLI into a collaborative interface generation platform while maintaining security, performance, and reliability standards.