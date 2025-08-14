# Claude Canvas Request Lifecycle Guide

## Overview
This guide explains how requests flow through Claude Canvas from interface generation to completion, based on proven Claude Code WebUI patterns.

## Request Flow Stages

### 1. Frontend Initiation
```typescript
const canvasRequest: CanvasRequest = {
  type: "interface_generation",
  specification: interfaceSpec,
  requestId: generateId(),
  sessionId: currentSessionId,
  workingDirectory: selectedProject?.path,
  allowedTools: ["Read", "Write", "Edit", "MultiEdit", "Bash"]
};
```

### 2. Backend Processing
- **Canvas Handler**: Processes generation requests via `/api/canvas/generate`
- **Claude Prompt**: Builds Canvas-optimized prompts from specifications
- **CLI Execution**: Streams Claude Code responses as NDJSON

### 3. Message Pipeline
```
Raw NDJSON → Canvas Parser → Message Transform → UI Updates
```

**Canvas Message Types:**
- `interface_generated` - A chunk of the generated interface code.
- `tool_permission_request` - A request for permission to use a tool.
- `generation_complete` - A notification that the generation has finished.
- `error` - An error message with details for recovery.

### 4. Interface Generation
- **Real-time Preview**: Live updates as code streams
- **Progress Tracking**: Visual feedback during generation
- **Code Extraction**: Parse interface components from responses

### 5. Tool Permissions
Canvas-specific permission dialogs for:
- File reading (analyzing existing components)
- File writing (saving generated interfaces)
- Command execution (build/test operations)

### 6. Error Handling
**Multi-layer error recovery:**
- Network failures → Exponential backoff retry
- Parse errors → Graceful degradation
- Generation failures → Retry with suggestions

### 7. Session Continuity
```typescript
const canvasSession: CanvasSessionData = {
  sessionId,
  interfaceHistory: [],
  lastSpecification: interfaceSpec,
  generationSettings: config
};
```

### 8. Request Completion
**Final steps:**
- Interface finalization
- Export/save options
- Project integration
- History persistence

## Key Features

### Streaming Architecture
- **Protocol**: NDJSON over HTTP
- **Performance**: Batched line processing
- **Reliability**: Abort-safe operations

### Canvas Extensions
- **Interface-focused responses** with metadata
- **Real-time preview updates** during streaming
- **Generation progress tracking** with visual feedback
- **Canvas-optimized permission dialogs**

### Error Recovery
- **Automatic retry** with exponential backoff
- **Graceful degradation** on connection loss
- **User-friendly error messages** with retry suggestions

## Implementation Notes

### Frontend Integration
```typescript
// Send Canvas request
const response = await fetch('/api/canvas/generate', {
  method: 'POST', 
  body: JSON.stringify(canvasRequest)
});

// Process streaming response
await processCanvasStream(response, requestId);
```

### Backend Integration
```typescript
// Canvas handler extending WebUI patterns
export async function handleCanvasRequest(c: Context) {
  const stream = new ReadableStream({
    async start(controller) {
      for await (const chunk of executeClaudeCanvasCommand(...)) {
        controller.enqueue(new TextEncoder().encode(JSON.stringify(chunk) + "\n"));
      }
    }
  });
  return new Response(stream, { headers: { "Content-Type": "application/x-ndjson" } });
}
```

## Best Practices

1. **Always use request IDs** for abort functionality
2. **Implement comprehensive error handling** at all layers
3. **Provide real-time feedback** during generation
4. **Maintain session continuity** for context preservation
5. **Use Canvas-specific message types** for enhanced UX
6. **Follow WebUI patterns** for proven reliability

## Related Documentation
- [Claude Code Integration Analysis](./claude-code-integration-analysis.md)
- [Claude Canvas Architecture v2.0](./claude-canvas-architecture-v2.md)
- [Claude Code Integration Patterns](./claude-code-integration-patterns.md)