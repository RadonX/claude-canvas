# Session Management System

## Overview

The Session Management System handles the complete lifecycle of Canvas sessions, from initial creation through conversation persistence and cleanup. It leverages Claude SDK's built-in session management while adding Canvas-specific enhancements for workspace management, context aggregation, and multi-user coordination.

## Core Components

### CanvasSessionManager

Central orchestrator for all session-related operations, integrating Claude SDK sessions with Canvas-specific features.

```typescript
export class CanvasSessionManager {
  private claudeSDK: ClaudeSDK;
  private redis: RedisClient;
  private runtime: CanvasRuntime;
  private activeSessions = new Map<string, CanvasSession>();

  async createSession(options: SessionCreationOptions): Promise<CanvasSession> {
    // Create Claude SDK session for conversation persistence
    const claudeSession = await this.claudeSDK.createSession({
      model: options.model || 'claude-3-5-sonnet-20241022',
      systemPrompt: this.buildCanvasSystemPrompt(options),
      maxTokens: options.maxTokens || 4000
    });

    // Create isolated workspace
    const workspacePath = await this.runtime.createWorkspace(claudeSession.id);

    // Initialize Canvas session
    const canvasSession: CanvasSession = {
      id: claudeSession.id,
      claudeSessionId: claudeSession.id,
      workspacePath,
      participants: [options.userId],
      createdAt: Date.now(),
      lastActivity: Date.now(),
      domain: options.domain,
      metadata: {
        title: options.title || 'New Canvas Session',
        description: options.description,
        tags: options.tags || [],
        isPublic: options.isPublic || false
      },
      preferences: {
        theme: options.theme || 'auto',
        accessibility: options.accessibility || {},
        collaboration: {
          allowGuests: options.allowGuests || false,
          requireApproval: options.requireApproval || true
        }
      },
      stats: {
        interfacesGenerated: 0,
        toolsUsed: 0,
        collaborativeEdits: 0
      }
    };

    // Store in active sessions and Redis
    this.activeSessions.set(canvasSession.id, canvasSession);
    await this.persistSession(canvasSession);

    return canvasSession;
  }

  async getSession(sessionId: string): Promise<CanvasSession | null> {
    // Check active sessions first
    let session = this.activeSessions.get(sessionId);
    
    if (!session) {
      // Load from Redis
      session = await this.loadSession(sessionId);
      if (session) {
        this.activeSessions.set(sessionId, session);
      }
    }

    if (session) {
      // Update last activity
      session.lastActivity = Date.now();
      await this.persistSession(session);
    }

    return session;
  }

  async addParticipant(
    sessionId: string,
    userId: string,
    permissions: ParticipantPermissions = defaultPermissions
  ): Promise<void> {
    const session = await this.getSession(sessionId);
    if (!session) throw new Error('Session not found');

    if (!session.participants.includes(userId)) {
      session.participants.push(userId);
      session.participantPermissions = session.participantPermissions || {};
      session.participantPermissions[userId] = permissions;
      
      await this.persistSession(session);
    }
  }

  private buildCanvasSystemPrompt(options: SessionCreationOptions): string {
    return `You are Claude Canvas, a universal interface generator for ${options.domain || 'any domain'}.

Your role is to create functional, beautiful web interfaces that solve real problems.

CORE PRINCIPLES:
1. Generate complete, self-contained HTML files
2. Focus on user experience and accessibility
3. Make interfaces intuitive and responsive
4. Include relevant interactive features
5. Follow modern web standards and best practices

TECHNICAL REQUIREMENTS:
- Single HTML file with embedded CSS and JavaScript
- HTML5 semantic structure
- CSS3 with modern features (Grid, Flexbox, Custom Properties)
- ES2022 JavaScript (no external dependencies)
- WCAG 2.1 AA accessibility compliance
- Mobile-first responsive design

SESSION CONTEXT:
- Domain: ${options.domain || 'Universal'}
- User preferences: ${JSON.stringify(options.preferences || {})}
- Collaboration mode: ${options.allowCollaboration ? 'Multi-user' : 'Single-user'}`;
  }
}
```

### Context Builder

Aggregates session history, user preferences, and domain knowledge to provide rich context for interface generation.

```typescript
export class SessionContextBuilder {
  private claudeSDK: ClaudeSDK;
  private interfaceGallery: InterfaceGallery;

  async buildContext(session: CanvasSession): Promise<SessionContext> {
    // Get conversation history from Claude SDK
    const conversation = await this.claudeSDK.getConversation(session.claudeSessionId);
    
    // Extract generated interfaces from history
    const generatedInterfaces = await this.extractInterfaces(conversation);
    
    // Build domain knowledge from previous interactions
    const domainKnowledge = await this.aggregateDomainKnowledge(
      session.domain,
      generatedInterfaces
    );

    // Get user preferences and patterns
    const userPatterns = await this.analyzeUserPatterns(session);

    return {
      sessionId: session.id,
      conversationHistory: conversation.messages,
      generatedInterfaces,
      domainKnowledge,
      userPreferences: session.preferences,
      userPatterns,
      workspacePath: session.workspacePath,
      participants: session.participants,
      lastActivity: session.lastActivity
    };
  }

  private async extractInterfaces(conversation: Conversation): Promise<GeneratedInterface[]> {
    const interfaces: GeneratedInterface[] = [];

    for (const message of conversation.messages) {
      if (message.role === 'assistant' && message.content.includes('<html')) {
        const html = this.extractHTML(message.content);
        const metadata = this.analyzeInterface(html);
        
        interfaces.push({
          id: generateId(),
          html,
          title: metadata.title,
          description: metadata.description,
          features: metadata.features,
          timestamp: message.timestamp,
          domain: metadata.domain,
          complexity: metadata.complexity,
          accessibility: metadata.accessibility
        });
      }
    }

    return interfaces;
  }

  private async aggregateDomainKnowledge(
    domain: string | undefined,
    interfaces: GeneratedInterface[]
  ): Promise<DomainKnowledge> {
    if (!domain) return { patterns: [], commonFeatures: [], terminology: [] };

    // Analyze patterns in generated interfaces
    const patterns = this.identifyPatterns(interfaces);
    const commonFeatures = this.extractCommonFeatures(interfaces);
    const terminology = this.extractTerminology(interfaces);

    // Enhance with domain-specific knowledge from gallery
    const similarInterfaces = await this.interfaceGallery.findByDomain(domain);
    const enhancedPatterns = this.enhancePatterns(patterns, similarInterfaces);

    return {
      domain,
      patterns: enhancedPatterns,
      commonFeatures,
      terminology,
      bestPractices: await this.extractBestPractices(domain, interfaces),
      userExpectations: await this.analyzeUserExpectations(domain, interfaces)
    };
  }
}
```

### Workspace Manager

Handles isolated working directories for each session, ensuring secure file operations and proper cleanup.

```typescript
export class WorkspaceManager {
  private runtime: CanvasRuntime;
  private activeWorkspaces = new Map<string, WorkspaceInfo>();

  async createWorkspace(sessionId: string, options: WorkspaceOptions = {}): Promise<string> {
    const workspacePath = await this.runtime.createWorkspace(sessionId);
    
    // Initialize workspace structure
    await this.initializeWorkspaceStructure(workspacePath, options);
    
    const workspaceInfo: WorkspaceInfo = {
      sessionId,
      path: workspacePath,
      createdAt: Date.now(),
      lastAccess: Date.now(),
      fileCount: 0,
      sizeBytes: 0,
      permissions: options.permissions || defaultWorkspacePermissions
    };

    this.activeWorkspaces.set(sessionId, workspaceInfo);
    
    // Set up automatic cleanup
    this.scheduleCleanup(sessionId, options.ttl || 24 * 60 * 60 * 1000); // 24 hours default

    return workspacePath;
  }

  async writeFile(
    sessionId: string,
    relativePath: string,
    content: string,
    options: WriteFileOptions = {}
  ): Promise<void> {
    const workspace = this.activeWorkspaces.get(sessionId);
    if (!workspace) throw new Error('Workspace not found');

    // Validate file path
    this.validateFilePath(relativePath);
    
    const fullPath = this.joinPath(workspace.path, relativePath);
    
    // Check permissions
    if (!this.hasWritePermission(workspace, relativePath)) {
      throw new Error('Write permission denied');
    }

    await this.runtime.writeFile(fullPath, content);
    
    // Update workspace stats
    workspace.lastAccess = Date.now();
    workspace.fileCount++;
    workspace.sizeBytes += Buffer.byteLength(content, 'utf8');
  }

  async readFile(sessionId: string, relativePath: string): Promise<string> {
    const workspace = this.activeWorkspaces.get(sessionId);
    if (!workspace) throw new Error('Workspace not found');

    this.validateFilePath(relativePath);
    const fullPath = this.joinPath(workspace.path, relativePath);
    
    if (!this.hasReadPermission(workspace, relativePath)) {
      throw new Error('Read permission denied');
    }

    workspace.lastAccess = Date.now();
    return await this.runtime.readFile(fullPath);
  }

  private async initializeWorkspaceStructure(
    workspacePath: string,
    options: WorkspaceOptions
  ): Promise<void> {
    const dirs = ['assets', 'uploads', 'generated', 'temp'];
    
    for (const dir of dirs) {
      await this.runtime.createDirectory(this.joinPath(workspacePath, dir));
    }

    // Create workspace manifest
    const manifest = {
      version: '1.0',
      created: new Date().toISOString(),
      permissions: options.permissions || defaultWorkspacePermissions,
      structure: dirs
    };

    await this.runtime.writeFile(
      this.joinPath(workspacePath, '.canvas-workspace.json'),
      JSON.stringify(manifest, null, 2)
    );
  }

  private scheduleCleanup(sessionId: string, ttl: number): void {
    setTimeout(async () => {
      await this.cleanupWorkspace(sessionId);
    }, ttl);
  }

  async cleanupWorkspace(sessionId: string): Promise<void> {
    const workspace = this.activeWorkspaces.get(sessionId);
    if (!workspace) return;

    try {
      await this.runtime.cleanupWorkspace(workspace.path);
      this.activeWorkspaces.delete(sessionId);
    } catch (error) {
      console.error(`Failed to cleanup workspace for session ${sessionId}:`, error);
    }
  }
}
```

### Session Persistence

Redis-based session metadata storage with automatic expiration and cleanup.

```typescript
export class SessionPersistence {
  private redis: RedisClient;
  private keyPrefix = 'canvas:session:';
  private defaultTTL = 7 * 24 * 60 * 60; // 7 days

  async persistSession(session: CanvasSession): Promise<void> {
    const key = this.keyPrefix + session.id;
    const sessionData = JSON.stringify(session);
    
    await this.redis.setex(key, this.defaultTTL, sessionData);
    
    // Index by user for quick lookup
    for (const userId of session.participants) {
      await this.redis.sadd(`canvas:user:${userId}:sessions`, session.id);
    }

    // Index by domain
    if (session.domain) {
      await this.redis.sadd(`canvas:domain:${session.domain}:sessions`, session.id);
    }
  }

  async loadSession(sessionId: string): Promise<CanvasSession | null> {
    const key = this.keyPrefix + sessionId;
    const sessionData = await this.redis.get(key);
    
    if (!sessionData) return null;
    
    try {
      return JSON.parse(sessionData) as CanvasSession;
    } catch (error) {
      console.error(`Failed to parse session data for ${sessionId}:`, error);
      return null;
    }
  }

  async getUserSessions(userId: string): Promise<string[]> {
    return await this.redis.smembers(`canvas:user:${userId}:sessions`);
  }

  async getDomainSessions(domain: string): Promise<string[]> {
    return await this.redis.smembers(`canvas:domain:${domain}:sessions`);
  }

  async extendSession(sessionId: string, ttl?: number): Promise<void> {
    const key = this.keyPrefix + sessionId;
    await this.redis.expire(key, ttl || this.defaultTTL);
  }

  async deleteSession(sessionId: string): Promise<void> {
    const session = await this.loadSession(sessionId);
    if (!session) return;

    const key = this.keyPrefix + sessionId;
    await this.redis.del(key);

    // Remove from user indexes
    for (const userId of session.participants) {
      await this.redis.srem(`canvas:user:${userId}:sessions`, sessionId);
    }

    // Remove from domain index
    if (session.domain) {
      await this.redis.srem(`canvas:domain:${session.domain}:sessions`, sessionId);
    }
  }
}
```

## Session Lifecycle Management

### Automatic Cleanup

```typescript
export class SessionLifecycleManager {
  private sessionManager: CanvasSessionManager;
  private cleanupInterval = 60 * 60 * 1000; // 1 hour
  private inactivityThreshold = 24 * 60 * 60 * 1000; // 24 hours

  constructor(sessionManager: CanvasSessionManager) {
    this.sessionManager = sessionManager;
    this.startCleanupProcess();
  }

  private startCleanupProcess(): void {
    setInterval(async () => {
      await this.cleanupInactiveSessions();
    }, this.cleanupInterval);
  }

  private async cleanupInactiveSessions(): Promise<void> {
    const now = Date.now();
    const activeSessions = Array.from(this.sessionManager.getActiveSessions());

    for (const [sessionId, session] of activeSessions) {
      const inactiveTime = now - session.lastActivity;
      
      if (inactiveTime > this.inactivityThreshold) {
        console.log(`Cleaning up inactive session: ${sessionId}`);
        await this.sessionManager.destroySession(sessionId);
      }
    }
  }

  async gracefulShutdown(): Promise<void> {
    console.log('Starting graceful shutdown of session manager...');
    
    const activeSessions = Array.from(this.sessionManager.getActiveSessions());
    
    for (const [sessionId, session] of activeSessions) {
      try {
        await this.sessionManager.saveSession(session);
        console.log(`Saved session: ${sessionId}`);
      } catch (error) {
        console.error(`Failed to save session ${sessionId}:`, error);
      }
    }
    
    console.log('Session manager shutdown complete');
  }
}
```

### Session Migration and Recovery

```typescript
export class SessionRecovery {
  private sessionManager: CanvasSessionManager;
  private claudeSDK: ClaudeSDK;

  async recoverSession(sessionId: string): Promise<CanvasSession | null> {
    try {
      // Try to load from Redis first
      let session = await this.sessionManager.loadSession(sessionId);
      
      if (!session) {
        // Attempt recovery from Claude SDK conversation
        session = await this.recoverFromClaudeSDK(sessionId);
      }

      if (session) {
        // Verify workspace exists
        const workspaceExists = await this.verifyWorkspace(session.workspacePath);
        if (!workspaceExists) {
          session.workspacePath = await this.recreateWorkspace(sessionId);
        }

        // Restore to active sessions
        await this.sessionManager.restoreSession(session);
        return session;
      }

      return null;
    } catch (error) {
      console.error(`Failed to recover session ${sessionId}:`, error);
      return null;
    }
  }

  private async recoverFromClaudeSDK(sessionId: string): Promise<CanvasSession | null> {
    try {
      const conversation = await this.claudeSDK.getConversation(sessionId);
      if (!conversation) return null;

      // Reconstruct session from conversation metadata
      return {
        id: sessionId,
        claudeSessionId: sessionId,
        workspacePath: await this.recreateWorkspace(sessionId),
        participants: [conversation.userId || 'unknown'],
        createdAt: conversation.createdAt,
        lastActivity: conversation.updatedAt,
        domain: this.inferDomain(conversation),
        metadata: {
          title: 'Recovered Session',
          description: 'Session recovered from conversation history'
        },
        preferences: {},
        stats: {
          interfacesGenerated: this.countInterfaces(conversation),
          toolsUsed: this.countToolUses(conversation),
          collaborativeEdits: 0
        }
      };
    } catch (error) {
      console.error(`Failed to recover from Claude SDK:`, error);
      return null;
    }
  }
}
```

## Integration with Claude SDK

### Conversation History Synchronization

```typescript
export class ConversationSync {
  private claudeSDK: ClaudeSDK;
  private sessionManager: CanvasSessionManager;

  async syncConversationHistory(sessionId: string): Promise<void> {
    const session = await this.sessionManager.getSession(sessionId);
    if (!session) return;

    const conversation = await this.claudeSDK.getConversation(session.claudeSessionId);
    const lastSyncTime = session.lastSyncTime || 0;

    // Get new messages since last sync
    const newMessages = conversation.messages.filter(
      msg => msg.timestamp > lastSyncTime
    );

    if (newMessages.length > 0) {
      // Process new interfaces
      const newInterfaces = this.extractInterfaces(newMessages);
      
      // Update session stats
      session.stats.interfacesGenerated += newInterfaces.length;
      session.stats.toolsUsed += this.countToolUses(newMessages);
      session.lastSyncTime = Date.now();

      await this.sessionManager.updateSession(session);
    }
  }

  async enhanceConversationContext(sessionId: string): Promise<void> {
    const session = await this.sessionManager.getSession(sessionId);
    if (!session) return;

    // Add Canvas-specific context to Claude conversation
    const context = await this.buildEnhancedContext(session);
    
    await this.claudeSDK.addContext(session.claudeSessionId, {
      type: 'canvas_session_context',
      data: context
    });
  }

  private async buildEnhancedContext(session: CanvasSession): Promise<any> {
    return {
      sessionMetadata: session.metadata,
      domainContext: session.domain,
      userPreferences: session.preferences,
      interfaceHistory: await this.getInterfaceHistory(session.id),
      collaborationMode: session.participants.length > 1,
      workspaceCapabilities: await this.getWorkspaceCapabilities(session.workspacePath)
    };
  }
}
```

## Performance Optimizations

### Session Caching Strategy

```typescript
export class SessionCache {
  private memoryCache = new LRUCache<string, CanvasSession>({ max: 1000 });
  private redis: RedisClient;

  async getSession(sessionId: string): Promise<CanvasSession | null> {
    // Try memory cache first
    let session = this.memoryCache.get(sessionId);
    if (session) return session;

    // Try Redis cache
    const cached = await this.redis.get(`cache:session:${sessionId}`);
    if (cached) {
      session = JSON.parse(cached);
      this.memoryCache.set(sessionId, session);
      return session;
    }

    return null;
  }

  async setSession(session: CanvasSession): Promise<void> {
    // Update memory cache
    this.memoryCache.set(session.id, session);

    // Update Redis cache with shorter TTL
    await this.redis.setex(
      `cache:session:${session.id}`,
      300, // 5 minutes
      JSON.stringify(session)
    );
  }

  async invalidateSession(sessionId: string): Promise<void> {
    this.memoryCache.delete(sessionId);
    await this.redis.del(`cache:session:${sessionId}`);
  }
}
```

This session management system provides robust, scalable session handling for Claude Canvas while leveraging Claude SDK's proven conversation management capabilities and adding Canvas-specific enhancements for collaboration and interface generation.