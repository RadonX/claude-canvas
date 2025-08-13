# Real-time Collaboration Engine

## Overview

The Real-time Collaboration Engine enables multiple users to simultaneously participate in interface generation sessions, providing shared workspaces, live editing, conflict resolution, and collaborative tool approval. It extends Claude Canvas beyond single-user interactions to support team-based creative workflows.

## Core Architecture

### Collaboration Components Stack

```
┌─────────────────────────────────────────────────────────────┐
│                   WebSocket Gateway                         │
│  ┌─────────────────────────────────────────────────────────┐│
│  │              Session Orchestrator                       ││
│  │  ┌─────────────────────────────────────────────────────┐││
│  │  │           Operational Transform Engine              │││
│  │  │  ┌─────────────────────────────────────────────────┐│││
│  │  │  │           Real-time State Manager               ││││
│  │  │  │  ┌─────────────────────────────────────────────┐│││
│  │  │  │  │         Conflict Resolution                 ││││
│  │  │  │  └─────────────────────────────────────────────┘│││
│  │  │  └─────────────────────────────────────────────────┘││
│  │  └─────────────────────────────────────────────────────┘│
│  └─────────────────────────────────────────────────────────┘
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Collaboration Session Manager

Orchestrates multi-user sessions with participant management and permission controls.

```typescript
export class CollaborationSessionManager {
  private activeSessions = new Map<string, CollaborativeSession>();
  private wsManager: WebSocketManager;
  private opTransform: OperationalTransformEngine;
  private permissionManager: CollaborativePermissionManager;

  async createCollaborativeSession(
    options: CollaborativeSessionOptions
  ): Promise<CollaborativeSession> {
    const sessionId = generateId();
    
    const session: CollaborativeSession = {
      id: sessionId,
      canvasSessionId: options.canvasSessionId,
      participants: new Map(),
      owners: [options.creatorId],
      createdAt: Date.now(),
      lastActivity: Date.now(),
      settings: {
        maxParticipants: options.maxParticipants || 10,
        allowGuestJoin: options.allowGuestJoin || false,
        requireApprovalForTools: options.requireApprovalForTools ?? true,
        votingThreshold: options.votingThreshold || 0.5
      },
      state: {
        currentInterface: null,
        pendingOperations: [],
        toolRequests: new Map(),
        cursors: new Map(),
        selections: new Map()
      }
    };

    // Add creator as first participant
    await this.addParticipant(sessionId, {
      userId: options.creatorId,
      role: 'owner',
      permissions: this.getOwnerPermissions(),
      joinedAt: Date.now()
    });

    this.activeSessions.set(sessionId, session);
    return session;
  }

  async addParticipant(sessionId: string, participant: Participant): Promise<void> {
    const session = this.activeSessions.get(sessionId);
    if (!session) throw new Error('Session not found');

    // Check participant limit
    if (session.participants.size >= session.settings.maxParticipants) {
      throw new Error('Session at capacity');
    }

    // Check permissions
    if (!session.settings.allowGuestJoin && !this.isInvited(participant.userId, session)) {
      throw new Error('Participant not invited');
    }

    // Add to session
    session.participants.set(participant.userId, participant);
    session.lastActivity = Date.now();

    // Notify all participants
    await this.broadcastParticipantJoined(sessionId, participant);

    // Send current state to new participant
    await this.sendFullState(sessionId, participant.userId);
  }

  async removeParticipant(sessionId: string, userId: string): Promise<void> {
    const session = this.activeSessions.get(sessionId);
    if (!session) return;

    const participant = session.participants.get(userId);
    if (!participant) return;

    // Remove participant
    session.participants.delete(userId);
    session.state.cursors.delete(userId);
    session.state.selections.delete(userId);

    // Broadcast departure
    await this.broadcastParticipantLeft(sessionId, participant);

    // Clean up if no participants remain
    if (session.participants.size === 0) {
      await this.cleanupSession(sessionId);
    }
  }

  private async broadcastParticipantJoined(
    sessionId: string,
    participant: Participant
  ): Promise<void> {
    const message = {
      type: 'participant_joined',
      sessionId,
      participant: this.sanitizeParticipant(participant),
      timestamp: Date.now()
    };

    await this.wsManager.broadcast(sessionId, message, { exclude: [participant.userId] });
  }
}
```

### 2. Operational Transform Engine

Handles concurrent editing and ensures consistency across all participants.

```typescript
export class OperationalTransformEngine {
  private transformFunctions = new Map<string, TransformFunction>();
  
  constructor() {
    this.initializeTransformFunctions();
  }

  async applyOperation(
    sessionId: string,
    operation: CollaborativeOperation,
    authorId: string
  ): Promise<TransformResult> {
    const session = await this.getSession(sessionId);
    if (!session) throw new Error('Session not found');

    // Get concurrent operations
    const concurrentOps = this.getConcurrentOperations(session, operation);
    
    // Transform operation against concurrent operations
    const transformedOp = await this.transformOperation(operation, concurrentOps);
    
    // Apply to session state
    const result = await this.applyToState(session, transformedOp, authorId);
    
    // Broadcast to other participants
    await this.broadcastOperation(sessionId, transformedOp, authorId);
    
    return result;
  }

  private async transformOperation(
    operation: CollaborativeOperation,
    concurrentOps: CollaborativeOperation[]
  ): Promise<CollaborativeOperation> {
    let transformed = operation;
    
    for (const concurrentOp of concurrentOps) {
      const transformFunc = this.transformFunctions.get(
        `${operation.type}_${concurrentOp.type}`
      );
      
      if (transformFunc) {
        transformed = await transformFunc(transformed, concurrentOp);
      }
    }
    
    return transformed;
  }

  private initializeTransformFunctions(): void {
    // Text insertion transforms
    this.transformFunctions.set('insert_insert', (op1, op2) => {
      if (op1.position <= op2.position) {
        return op1; // No change needed
      } else {
        return {
          ...op1,
          position: op1.position + op2.content.length
        };
      }
    });

    // Text deletion transforms
    this.transformFunctions.set('delete_delete', (op1, op2) => {
      const op1End = op1.position + op1.length;
      const op2End = op2.position + op2.length;
      
      if (op1End <= op2.position) {
        return op1; // No overlap
      } else if (op1.position >= op2End) {
        return {
          ...op1,
          position: op1.position - op2.length
        };
      } else {
        // Handle overlapping deletions
        return this.resolveOverlappingDeletions(op1, op2);
      }
    });

    // Interface modification transforms
    this.transformFunctions.set('modify_interface_modify_interface', (op1, op2) => {
      return this.transformInterfaceModifications(op1, op2);
    });
  }

  private transformInterfaceModifications(
    op1: InterfaceModificationOperation,
    op2: InterfaceModificationOperation
  ): InterfaceModificationOperation {
    // Handle different types of interface modifications
    if (op1.target !== op2.target) {
      return op1; // Different targets, no conflict
    }

    // Same target element - apply conflict resolution
    return this.resolveInterfaceConflict(op1, op2);
  }
}
```

### 3. Real-time State Synchronization

Maintains consistent state across all participants with efficient delta updates.

```typescript
export class RealtimeStateManager {
  private sessionStates = new Map<string, SessionState>();
  private updateQueue = new Map<string, StateUpdate[]>();
  private wsManager: WebSocketManager;

  async updateState(
    sessionId: string,
    update: StateUpdate,
    authorId: string
  ): Promise<void> {
    const currentState = this.sessionStates.get(sessionId);
    if (!currentState) throw new Error('Session state not found');

    // Apply update to state
    const newState = await this.applyUpdate(currentState, update);
    
    // Validate state consistency
    const validation = await this.validateState(newState);
    if (!validation.valid) {
      throw new Error(`State validation failed: ${validation.errors.join(', ')}`);
    }

    // Update stored state
    this.sessionStates.set(sessionId, newState);

    // Create delta for broadcast
    const delta = this.createStateDelta(currentState, newState, update);

    // Broadcast to all participants except author
    await this.broadcastStateDelta(sessionId, delta, authorId);

    // Persist state snapshot if needed
    if (this.shouldCreateSnapshot(update)) {
      await this.createStateSnapshot(sessionId, newState);
    }
  }

  async synchronizeParticipant(sessionId: string, userId: string): Promise<void> {
    const currentState = this.sessionStates.get(sessionId);
    if (!currentState) throw new Error('Session state not found');

    // Send full state to participant
    const fullStateMessage = {
      type: 'full_state_sync',
      sessionId,
      state: this.sanitizeStateForUser(currentState, userId),
      timestamp: Date.now()
    };

    await this.wsManager.sendToUser(userId, fullStateMessage);
  }

  private async applyUpdate(
    currentState: SessionState,
    update: StateUpdate
  ): Promise<SessionState> {
    const newState = { ...currentState };

    switch (update.type) {
      case 'interface_generation':
        newState.currentInterface = update.data.interface;
        newState.version++;
        break;

      case 'cursor_position':
        newState.cursors.set(update.userId, update.data.cursor);
        break;

      case 'text_selection':
        newState.selections.set(update.userId, update.data.selection);
        break;

      case 'tool_request':
        newState.pendingToolRequests.set(update.data.requestId, update.data.request);
        break;

      case 'tool_approval':
        const request = newState.pendingToolRequests.get(update.data.requestId);
        if (request) {
          request.approvals.set(update.userId, update.data.approval);
          
          // Check if consensus reached
          if (this.hasConsensus(request, newState.participants.size)) {
            newState.pendingToolRequests.delete(update.data.requestId);
            newState.approvedTools.set(update.data.requestId, request);
          }
        }
        break;
    }

    return newState;
  }

  private createStateDelta(
    oldState: SessionState,
    newState: SessionState,
    update: StateUpdate
  ): StateDelta {
    const delta: StateDelta = {
      sessionId: newState.sessionId,
      version: newState.version,
      timestamp: Date.now(),
      changes: []
    };

    // Interface changes
    if (oldState.currentInterface !== newState.currentInterface) {
      delta.changes.push({
        type: 'interface_updated',
        data: { interface: newState.currentInterface }
      });
    }

    // Cursor changes
    const cursorChanges = this.detectCursorChanges(
      oldState.cursors,
      newState.cursors
    );
    delta.changes.push(...cursorChanges);

    // Selection changes
    const selectionChanges = this.detectSelectionChanges(
      oldState.selections,
      newState.selections
    );
    delta.changes.push(...selectionChanges);

    return delta;
  }
}
```

### 4. Collaborative Tool Approval System

Manages multi-user approval workflows for potentially dangerous operations.

```typescript
export class CollaborativePermissionManager {
  private pendingApprovals = new Map<string, ToolApprovalProcess>();
  private wsManager: WebSocketManager;

  async requestToolApproval(
    sessionId: string,
    toolRequest: ToolUseRequest,
    requesterId: string
  ): Promise<string> {
    const session = await this.getSession(sessionId);
    if (!session) throw new Error('Session not found');

    const approvalId = generateId();
    const riskAssessment = await this.assessRisk(toolRequest);

    const approvalProcess: ToolApprovalProcess = {
      id: approvalId,
      sessionId,
      toolRequest,
      requesterId,
      riskAssessment,
      requiredApprovals: this.calculateRequiredApprovals(session, riskAssessment),
      approvals: new Map(),
      rejections: new Map(),
      createdAt: Date.now(),
      expiresAt: Date.now() + (5 * 60 * 1000), // 5 minutes
      status: 'pending'
    };

    this.pendingApprovals.set(approvalId, approvalProcess);

    // Broadcast approval request to all participants
    await this.broadcastApprovalRequest(approvalProcess);

    // Set up timeout
    setTimeout(() => {
      this.handleApprovalTimeout(approvalId);
    }, 5 * 60 * 1000);

    return approvalId;
  }

  async submitApproval(
    approvalId: string,
    userId: string,
    decision: ApprovalDecision
  ): Promise<ApprovalResult> {
    const process = this.pendingApprovals.get(approvalId);
    if (!process) throw new Error('Approval process not found');

    if (process.status !== 'pending') {
      throw new Error('Approval process already completed');
    }

    // Record the decision
    if (decision.approved) {
      process.approvals.set(userId, decision);
    } else {
      process.rejections.set(userId, decision);
    }

    // Check if we have enough approvals or rejections
    const result = this.evaluateApprovalStatus(process);

    if (result.completed) {
      process.status = result.approved ? 'approved' : 'rejected';
      this.pendingApprovals.delete(approvalId);
      
      // Broadcast final decision
      await this.broadcastApprovalDecision(process, result);
      
      // Execute tool if approved
      if (result.approved) {
        await this.executeTool(process);
      }
    } else {
      // Broadcast partial approval status
      await this.broadcastApprovalUpdate(process);
    }

    return result;
  }

  private calculateRequiredApprovals(
    session: CollaborativeSession,
    riskAssessment: RiskAssessment
  ): number {
    const participantCount = session.participants.size;
    const votingThreshold = session.settings.votingThreshold;

    // Higher risk requires more approvals
    let baseRequirement = Math.ceil(participantCount * votingThreshold);

    switch (riskAssessment.level) {
      case RiskLevel.LOW:
        return Math.max(1, Math.ceil(baseRequirement * 0.5));
      case RiskLevel.MEDIUM:
        return baseRequirement;
      case RiskLevel.HIGH:
        return Math.max(baseRequirement, Math.ceil(participantCount * 0.75));
      case RiskLevel.CRITICAL:
        return participantCount; // Require unanimous approval
      default:
        return baseRequirement;
    }
  }

  private evaluateApprovalStatus(process: ToolApprovalProcess): ApprovalResult {
    const totalParticipants = process.sessionId.length; // Get from session
    const approvalCount = process.approvals.size;
    const rejectionCount = process.rejections.size;
    const requiredApprovals = process.requiredApprovals;

    // Check for immediate rejection (if majority rejects)
    const rejectionThreshold = Math.ceil(totalParticipants / 2);
    if (rejectionCount >= rejectionThreshold) {
      return {
        completed: true,
        approved: false,
        reason: 'Majority rejection',
        approvalCount,
        rejectionCount
      };
    }

    // Check for approval
    if (approvalCount >= requiredApprovals) {
      return {
        completed: true,
        approved: true,
        reason: 'Required approvals met',
        approvalCount,
        rejectionCount
      };
    }

    // Still pending
    return {
      completed: false,
      approved: false,
      reason: 'Awaiting more approvals',
      approvalCount,
      rejectionCount
    };
  }

  private async broadcastApprovalRequest(process: ToolApprovalProcess): Promise<void> {
    const message = {
      type: 'tool_approval_request',
      data: {
        approvalId: process.id,
        toolName: process.toolRequest.name,
        parameters: this.sanitizeParameters(process.toolRequest.parameters),
        riskLevel: process.riskAssessment.level,
        riskFactors: process.riskAssessment.factors,
        requester: process.requesterId,
        requiredApprovals: process.requiredApprovals,
        expiresAt: process.expiresAt
      },
      timestamp: Date.now()
    };

    await this.wsManager.broadcast(process.sessionId, message);
  }
}
```

### 5. Conflict Resolution Engine

Handles conflicts when multiple users attempt incompatible operations simultaneously.

```typescript
export class ConflictResolutionEngine {
  private resolutionStrategies = new Map<string, ResolutionStrategy>();

  constructor() {
    this.initializeStrategies();
  }

  async resolveConflict(
    conflict: OperationConflict,
    session: CollaborativeSession
  ): Promise<ConflictResolution> {
    const strategyKey = `${conflict.operation1.type}_${conflict.operation2.type}`;
    const strategy = this.resolutionStrategies.get(strategyKey);

    if (!strategy) {
      // Default to user-mediated resolution
      return await this.userMediatedResolution(conflict, session);
    }

    return await strategy.resolve(conflict, session);
  }

  private initializeStrategies(): void {
    // Last-writer-wins for simple operations
    this.resolutionStrategies.set('cursor_move_cursor_move', {
      name: 'last-writer-wins',
      resolve: async (conflict) => ({
        resolution: 'automatic',
        winningOperation: conflict.operation2, // Later operation wins
        reason: 'Last writer wins for cursor movements'
      })
    });

    // Merge for compatible text edits
    this.resolutionStrategies.set('text_insert_text_insert', {
      name: 'merge-compatible',
      resolve: async (conflict) => {
        const merged = await this.mergeTextOperations(
          conflict.operation1 as TextOperation,
          conflict.operation2 as TextOperation
        );
        
        if (merged.success) {
          return {
            resolution: 'automatic',
            mergedOperation: merged.operation,
            reason: 'Compatible text edits merged'
          };
        } else {
          return {
            resolution: 'user-required',
            reason: 'Text edits conflict, user input needed'
          };
        }
      }
    });

    // Vote for interface modifications
    this.resolutionStrategies.set('modify_interface_modify_interface', {
      name: 'collaborative-vote',
      resolve: async (conflict, session) => {
        return await this.initiateCollaborativeVote(conflict, session);
      }
    });
  }

  private async mergeTextOperations(
    op1: TextOperation,
    op2: TextOperation
  ): Promise<{ success: boolean; operation?: TextOperation }> {
    // Check if operations can be merged
    if (op1.type === 'insert' && op2.type === 'insert') {
      // Insert operations at different positions can be merged
      if (Math.abs(op1.position - op2.position) > 1) {
        return { success: false };
      }

      // Adjacent inserts can be combined
      const combinedOperation: TextOperation = {
        type: 'insert',
        position: Math.min(op1.position, op2.position),
        content: op1.position < op2.position ? 
          op1.content + op2.content : 
          op2.content + op1.content,
        authorId: [op1.authorId, op2.authorId]
      };

      return { success: true, operation: combinedOperation };
    }

    return { success: false };
  }

  private async initiateCollaborativeVote(
    conflict: OperationConflict,
    session: CollaborativeSession
  ): Promise<ConflictResolution> {
    const voteId = generateId();
    
    const vote: CollaborativeVote = {
      id: voteId,
      sessionId: session.id,
      conflict,
      options: [
        { id: 'option_a', operation: conflict.operation1, description: 'First option' },
        { id: 'option_b', operation: conflict.operation2, description: 'Second option' },
        { id: 'merge', operation: null, description: 'Attempt merge' },
        { id: 'cancel', operation: null, description: 'Cancel both operations' }
      ],
      votes: new Map(),
      createdAt: Date.now(),
      expiresAt: Date.now() + (60 * 1000), // 1 minute
      status: 'active'
    };

    // Broadcast vote to all participants
    await this.broadcastVote(vote);

    return {
      resolution: 'vote-initiated',
      voteId,
      reason: 'Collaborative vote initiated for conflict resolution'
    };
  }

  private async broadcastVote(vote: CollaborativeVote): Promise<void> {
    const message = {
      type: 'conflict_resolution_vote',
      data: {
        voteId: vote.id,
        conflict: this.sanitizeConflict(vote.conflict),
        options: vote.options.map(option => ({
          id: option.id,
          description: option.description,
          preview: this.generateOperationPreview(option.operation)
        })),
        expiresAt: vote.expiresAt
      },
      timestamp: Date.now()
    };

    await this.wsManager.broadcast(vote.sessionId, message);
  }
}
```

### 6. Presence and Awareness System

Provides real-time awareness of participant activities and locations within the interface.

```typescript
export class PresenceSystem {
  private participantPresence = new Map<string, Map<string, PresenceData>>();
  private wsManager: WebSocketManager;

  async updatePresence(
    sessionId: string,
    userId: string,
    presence: PresenceUpdate
  ): Promise<void> {
    if (!this.participantPresence.has(sessionId)) {
      this.participantPresence.set(sessionId, new Map());
    }

    const sessionPresence = this.participantPresence.get(sessionId)!;
    const currentPresence = sessionPresence.get(userId) || this.createDefaultPresence();

    // Update presence data
    const updatedPresence = this.mergePresence(currentPresence, presence);
    sessionPresence.set(userId, updatedPresence);

    // Broadcast presence update
    await this.broadcastPresence(sessionId, userId, updatedPresence);

    // Clean up expired presence data
    this.cleanupExpiredPresence(sessionId);
  }

  async getSessionPresence(sessionId: string): Promise<Map<string, PresenceData>> {
    return this.participantPresence.get(sessionId) || new Map();
  }

  private mergePresence(
    current: PresenceData,
    update: PresenceUpdate
  ): PresenceData {
    return {
      ...current,
      ...update,
      lastSeen: Date.now(),
      status: update.status || current.status,
      cursor: update.cursor || current.cursor,
      selection: update.selection || current.selection,
      viewport: update.viewport || current.viewport,
      activity: update.activity || current.activity
    };
  }

  private async broadcastPresence(
    sessionId: string,
    userId: string,
    presence: PresenceData
  ): Promise<void> {
    const message = {
      type: 'presence_update',
      data: {
        userId,
        presence: this.sanitizePresence(presence)
      },
      timestamp: Date.now()
    };

    await this.wsManager.broadcast(sessionId, message, { exclude: [userId] });
  }

  private createDefaultPresence(): PresenceData {
    return {
      status: 'active',
      lastSeen: Date.now(),
      cursor: null,
      selection: null,
      viewport: null,
      activity: 'idle'
    };
  }

  private cleanupExpiredPresence(sessionId: string): void {
    const sessionPresence = this.participantPresence.get(sessionId);
    if (!sessionPresence) return;

    const now = Date.now();
    const expirationTime = 5 * 60 * 1000; // 5 minutes

    for (const [userId, presence] of sessionPresence.entries()) {
      if (now - presence.lastSeen > expirationTime) {
        sessionPresence.delete(userId);
        
        // Broadcast participant went offline
        this.wsManager.broadcast(sessionId, {
          type: 'participant_offline',
          data: { userId },
          timestamp: now
        });
      }
    }
  }
}
```

## Integration Patterns

### WebSocket Message Routing

```typescript
export class CollaborationMessageRouter {
  private handlers = new Map<string, MessageHandler>();

  constructor(
    private collaborationManager: CollaborationSessionManager,
    private stateManager: RealtimeStateManager,
    private permissionManager: CollaborativePermissionManager,
    private presenceSystem: PresenceSystem
  ) {
    this.initializeHandlers();
  }

  async handleMessage(
    userId: string,
    sessionId: string,
    message: CollaborationMessage
  ): Promise<void> {
    const handler = this.handlers.get(message.type);
    if (!handler) {
      console.warn(`No handler for message type: ${message.type}`);
      return;
    }

    try {
      await handler.handle(userId, sessionId, message);
    } catch (error) {
      console.error(`Error handling ${message.type}:`, error);
      
      // Send error response to user
      await this.sendErrorResponse(userId, sessionId, message, error);
    }
  }

  private initializeHandlers(): void {
    this.handlers.set('join_session', {
      handle: async (userId, sessionId, message) => {
        await this.collaborationManager.addParticipant(sessionId, {
          userId,
          role: message.data.role || 'participant',
          permissions: message.data.permissions || this.getDefaultPermissions(),
          joinedAt: Date.now()
        });
      }
    });

    this.handlers.set('leave_session', {
      handle: async (userId, sessionId) => {
        await this.collaborationManager.removeParticipant(sessionId, userId);
      }
    });

    this.handlers.set('state_update', {
      handle: async (userId, sessionId, message) => {
        await this.stateManager.updateState(sessionId, {
          type: message.data.updateType,
          userId,
          data: message.data.payload,
          timestamp: Date.now()
        }, userId);
      }
    });

    this.handlers.set('tool_approval', {
      handle: async (userId, sessionId, message) => {
        await this.permissionManager.submitApproval(
          message.data.approvalId,
          userId,
          message.data.decision
        );
      }
    });

    this.handlers.set('presence_update', {
      handle: async (userId, sessionId, message) => {
        await this.presenceSystem.updatePresence(sessionId, userId, message.data);
      }
    });
  }
}
```

This comprehensive collaboration engine enables rich multi-user experiences for Claude Canvas, supporting real-time interface generation, conflict resolution, and collaborative decision-making while maintaining security and performance standards.