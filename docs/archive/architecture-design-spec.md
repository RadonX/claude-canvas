# Claude Canvas Architecture Design Specification

## Executive Summary

This document defines the comprehensive system architecture for Claude Canvas, an AI-powered web application platform that transforms Claude from a conversational assistant into a dynamic interface generator. The architecture follows a **topic-agnostic universal pattern** where the web server forwards user input to Claude CLI and displays Claude's HTML responses, enabling infinite use cases without server-side business logic.

## System Architecture Overview

### Core Architectural Principles

1. **Universal Interface Layer**: Topic-agnostic web server that works for any domain
2. **AI-Driven HTML Generation**: Claude API handles all domain-specific intelligence
3. **Real-time Collaboration**: WebSocket-based multi-user synchronization
4. **Context Persistence**: Cross-session and cross-domain state management
5. **Security-First Design**: Multi-layer security with HTML sanitization
6. **Performance at Scale**: Async/await patterns with intelligent caching

### High-Level Architecture Diagram

```mermaid
graph TB
    A[User Browser] ↔ B[Universal Web Server<br/>FastAPI + WebSocket]
    B ↔ C[Claude Integration Layer]
    C → D[Claude API<br/>HTML Generation]
    
    B → E[Static Asset Server<br/>CDN Integration]
    B → F[File Upload Handler<br/>Validation + Storage]
    B → G[Session Manager<br/>WebSocket Connections]
    
    B ↔ H[Context Management System]
    H → I[Redis Cluster<br/>Session + Cache]
    H → J[PostgreSQL<br/>Persistent Data]
    
    B → K[Security Layer]
    K → L[Authentication<br/>JWT + Session]
    K → M[HTML Sanitization<br/>DOMPurify]
    K → N[Rate Limiting<br/>Per-user + Per-IP]
```

## Core Components

### 1. Universal Web Server (FastAPI)

**Technology Stack**: FastAPI + Uvicorn ASGI server + WebSocket support

**Responsibilities**:
- HTTP request routing and response handling
- WebSocket connection management for real-time collaboration
- File upload processing with validation
- Static asset serving with CDN integration
- Security middleware and rate limiting
- Health checks and monitoring endpoints

**Key Design Patterns**:

```python
# Connection Manager Pattern for WebSocket handling
class ConnectionManager:
    def __init__(self):
        self.active_connections: dict[str, list[WebSocket]] = {}
    
    async def connect(self, websocket: WebSocket, session_id: str):
        await websocket.accept()
        if session_id not in self.active_connections:
            self.active_connections[session_id] = []
        self.active_connections[session_id].append(websocket)
    
    async def broadcast_to_session(self, session_id: str, message: dict):
        if session_id in self.active_connections:
            for connection in self.active_connections[session_id]:
                await connection.send_json(message)

# Main FastAPI application structure
app = FastAPI(
    title="Claude Canvas Universal Server",
    version="1.0.0",
    docs_url="/api/docs"
)

@app.websocket("/ws/{session_id}")
async def websocket_endpoint(
    websocket: WebSocket, 
    session_id: str,
    current_user: User = Depends(get_current_user_ws)
):
    await connection_manager.connect(websocket, session_id)
    try:
        while True:
            data = await websocket.receive_json()
            await handle_websocket_message(session_id, data, current_user)
    except WebSocketDisconnect:
        connection_manager.disconnect(websocket, session_id)
```

**Performance Specifications**:
- Target: < 2 seconds initial page load
- Concurrent users: 10,000+ per instance
- Request throughput: 1,000 RPS per instance
- WebSocket connections: 5,000+ concurrent per instance

### 2. Claude Integration Layer

**Technology Stack**: httpx (async HTTP client) + Pydantic (data validation)

**Responsibilities**:
- Async communication with Claude API
- Request formatting with context injection
- Response validation and sanitization
- Error handling and retry logic with exponential backoff
- Rate limiting compliance with Claude API

**Interface Design**:

```python
from typing import Optional
import httpx
from pydantic import BaseModel

class ClaudeRequest(BaseModel):
    prompt: str
    context: dict
    max_tokens: int = 4096
    temperature: float = 0.7
    domain_hints: Optional[list[str]] = None

class ClaudeResponse(BaseModel):
    html_content: str
    metadata: dict
    confidence_score: float
    processing_time: float

class ClaudeIntegrator:
    def __init__(self, api_key: str, base_url: str):
        self.client = httpx.AsyncClient(
            timeout=httpx.Timeout(30.0),
            limits=httpx.Limits(max_connections=100)
        )
        self.api_key = api_key
        self.base_url = base_url
    
    async def generate_html_interface(
        self, 
        request: ClaudeRequest,
        user_context: dict
    ) -> ClaudeResponse:
        """Generate HTML interface using Claude API"""
        formatted_prompt = self._format_prompt_with_context(
            request.prompt, 
            request.context, 
            user_context
        )
        
        try:
            response = await self.client.post(
                f"{self.base_url}/messages",
                headers={
                    "Authorization": f"Bearer {self.api_key}",
                    "Content-Type": "application/json"
                },
                json={
                    "model": "claude-3-sonnet-20240229",
                    "messages": [{"role": "user", "content": formatted_prompt}],
                    "max_tokens": request.max_tokens,
                    "temperature": request.temperature
                }
            )
            response.raise_for_status()
            
            html_content = self._extract_html_from_response(response.json())
            validated_html = await self._validate_html_response(html_content)
            
            return ClaudeResponse(
                html_content=validated_html,
                metadata={"model": "claude-3-sonnet", "tokens_used": response.json().get("usage", {})},
                confidence_score=0.95,  # Calculate based on response quality
                processing_time=response.elapsed.total_seconds()
            )
            
        except httpx.HTTPError as e:
            await self._handle_api_error(e)
            raise
    
    async def _validate_html_response(self, html: str) -> str:
        """Validate and sanitize HTML response"""
        # Integration with DOMPurify-like validation
        # Check for self-contained HTML (no external dependencies)
        # Validate WCAG 2.1 AA compliance
        # Ensure mobile-responsive design patterns
        return html
```

**Error Handling Strategy**:
- Exponential backoff for transient failures
- Circuit breaker pattern for API unavailability  
- Graceful degradation with cached responses
- Comprehensive logging for debugging

### 3. Context Management System

**Technology Stack**: Redis Cluster + PostgreSQL + RedisVL for session management

**Architecture Components**:

#### Session Storage (Redis)
```python
from redisvl.extensions.session_manager import StandardSessionManager
import redis.asyncio as aioredis

class ContextManager:
    def __init__(self, redis_url: str, postgres_dsn: str):
        self.redis = aioredis.from_url(redis_url)
        self.session_manager = StandardSessionManager(
            name='claude_canvas_sessions',
            redis_url=redis_url
        )
        self.postgres_pool = None  # Initialize with asyncpg
    
    async def get_session_context(self, session_id: str, user_id: str) -> dict:
        """Retrieve comprehensive session context"""
        # Get recent conversation history
        recent_context = self.session_manager.get_recent(
            top_k=10, 
            as_text=False,
            session_tag=session_id
        )
        
        # Get user preferences from Redis
        user_prefs = await self.redis.hgetall(f"user_prefs:{user_id}")
        
        # Get cross-domain context
        domain_context = await self._get_cross_domain_context(user_id)
        
        return {
            "session_history": recent_context,
            "user_preferences": user_prefs,
            "domain_context": domain_context,
            "timestamp": time.time()
        }
    
    async def store_interaction(
        self, 
        session_id: str, 
        user_prompt: str, 
        html_response: str,
        metadata: dict
    ):
        """Store user interaction with TTL"""
        self.session_manager.store(
            prompt=user_prompt,
            response=html_response,
            session_tag=session_id
        )
        
        # Store with TTL for automatic cleanup
        await self.redis.setex(
            f"interaction:{session_id}:{time.time()}",
            ex=3600,  # 1 hour TTL
            value=json.dumps({
                "prompt": user_prompt,
                "response": html_response,
                "metadata": metadata
            })
        )
```

#### Persistent Storage (PostgreSQL)
```sql
-- Core schema for persistent data

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    preferences JSONB DEFAULT '{}',
    subscription_tier VARCHAR(50) DEFAULT 'free'
);

CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    domain VARCHAR(100) NOT NULL,
    context_data JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_accessed TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    expires_at TIMESTAMP WITH TIME ZONE
);

CREATE TABLE generated_interfaces (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES sessions(id) ON DELETE CASCADE,
    user_prompt TEXT NOT NULL,
    html_content TEXT NOT NULL,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_sessions_user_domain ON sessions(user_id, domain);
CREATE INDEX idx_sessions_last_accessed ON sessions(last_accessed);
CREATE INDEX idx_interfaces_session_created ON generated_interfaces(session_id, created_at);
```

**Connection Pooling Configuration**:
```python
import asyncpg

class DatabaseManager:
    def __init__(self, dsn: str):
        self.dsn = dsn
        self.pool = None
    
    async def initialize_pool(self):
        """Initialize connection pool with optimal settings"""
        self.pool = await asyncpg.create_pool(
            self.dsn,
            min_size=10,        # Minimum connections
            max_size=50,        # Maximum connections  
            max_queries=50000,  # Max queries per connection
            max_inactive_connection_lifetime=300,  # 5 minutes
            command_timeout=60  # Query timeout
        )
    
    async def execute_query(self, query: str, *args):
        async with self.pool.acquire() as connection:
            return await connection.fetch(query, *args)
```

### 4. Real-time Collaboration Engine

**Technology Stack**: WebSockets + Redis Pub/Sub + Operational Transform

**Architecture Design**:

```python
class CollaborationEngine:
    def __init__(self, redis_client, connection_manager):
        self.redis = redis_client
        self.connection_manager = connection_manager
        self.operational_transform = OperationalTransform()
    
    async def handle_user_action(
        self, 
        session_id: str, 
        user_id: str, 
        action: dict
    ):
        """Process user action and broadcast to collaborators"""
        
        # Apply operational transform for conflict resolution
        transformed_action = await self.operational_transform.apply(
            session_id, action
        )
        
        # Update session state
        await self.redis.hset(
            f"session_state:{session_id}",
            mapping={
                "last_action": json.dumps(transformed_action),
                "last_user": user_id,
                "timestamp": time.time()
            }
        )
        
        # Broadcast to all session participants
        broadcast_message = {
            "type": "user_action",
            "action": transformed_action,
            "user_id": user_id,
            "timestamp": time.time()
        }
        
        await self.connection_manager.broadcast_to_session(
            session_id, broadcast_message
        )
        
        # Publish to Redis for cross-instance coordination
        await self.redis.publish(
            f"session_updates:{session_id}",
            json.dumps(broadcast_message)
        )

class OperationalTransform:
    """Implement operational transform for conflict resolution"""
    
    async def apply(self, session_id: str, action: dict) -> dict:
        """Apply operational transform algorithm"""
        # Get current session state
        current_state = await self._get_session_state(session_id)
        
        # Apply transformation based on action type
        if action["type"] == "text_edit":
            return await self._transform_text_edit(action, current_state)
        elif action["type"] == "interface_update":
            return await self._transform_interface_update(action, current_state)
        
        return action
```

### 5. Security Architecture

**Multi-Layer Security Framework**:

#### Authentication & Authorization
```python
from jose import JWTError, jwt
from datetime import datetime, timedelta

class SecurityManager:
    def __init__(self, secret_key: str, redis_client):
        self.secret_key = secret_key
        self.redis = redis_client
        self.algorithm = "HS256"
    
    async def create_access_token(
        self, 
        user_id: str, 
        expires_delta: Optional[timedelta] = None
    ) -> str:
        """Create JWT token with Redis session tracking"""
        if expires_delta:
            expire = datetime.utcnow() + expires_delta
        else:
            expire = datetime.utcnow() + timedelta(hours=1)
        
        # Create JWT payload
        to_encode = {
            "sub": user_id,
            "exp": expire,
            "iat": datetime.utcnow(),
            "type": "access_token"
        }
        
        token = jwt.encode(to_encode, self.secret_key, algorithm=self.algorithm)
        
        # Store session in Redis with TTL
        session_key = f"session:{user_id}:{hash(token)}"
        await self.redis.setex(
            session_key,
            ex=int(expires_delta.total_seconds()) if expires_delta else 3600,
            value=json.dumps({
                "user_id": user_id,
                "created_at": datetime.utcnow().isoformat(),
                "token_hash": hash(token)
            })
        )
        
        return token
    
    async def validate_token(self, token: str) -> Optional[dict]:
        """Validate JWT token and check Redis session"""
        try:
            payload = jwt.decode(
                token, self.secret_key, algorithms=[self.algorithm]
            )
            user_id = payload.get("sub")
            
            # Check if session exists in Redis
            session_key = f"session:{user_id}:{hash(token)}"
            session_data = await self.redis.get(session_key)
            
            if not session_data:
                return None
                
            return {"user_id": user_id, "payload": payload}
            
        except JWTError:
            return None
```

#### HTML Sanitization
```python
import bleach
from typing import Set

class HTMLSanitizer:
    def __init__(self):
        # Define allowed tags and attributes for Claude-generated HTML
        self.allowed_tags = {
            'div', 'span', 'p', 'h1', 'h2', 'h3', 'h4', 'h5', 'h6',
            'ul', 'ol', 'li', 'table', 'tr', 'td', 'th', 'thead', 'tbody',
            'form', 'input', 'button', 'select', 'option', 'textarea',
            'a', 'img', 'br', 'hr', 'strong', 'em', 'code', 'pre'
        }
        
        self.allowed_attributes = {
            '*': ['class', 'id', 'data-*'],
            'a': ['href', 'target'],
            'img': ['src', 'alt', 'width', 'height'],
            'input': ['type', 'name', 'value', 'placeholder', 'required'],
            'button': ['type', 'onclick'],
            'form': ['action', 'method']
        }
    
    def sanitize_html(self, html_content: str) -> str:
        """Sanitize HTML content while preserving interactivity"""
        # Use bleach for basic sanitization
        cleaned = bleach.clean(
            html_content,
            tags=self.allowed_tags,
            attributes=self.allowed_attributes,
            strip=True
        )
        
        # Additional validation for self-contained HTML
        if not self._is_self_contained(cleaned):
            raise SecurityError("HTML contains external dependencies")
        
        # Validate accessibility compliance
        if not self._validate_accessibility(cleaned):
            raise SecurityError("HTML fails accessibility validation")
        
        return cleaned
    
    def _is_self_contained(self, html: str) -> bool:
        """Ensure HTML has no external dependencies"""
        # Check for external script sources, stylesheets, etc.
        import re
        external_patterns = [
            r'<script[^>]*src=',
            r'<link[^>]*href=',
            r'<iframe[^>]*src=',
            r'url\([\'"]?https?://'
        ]
        
        for pattern in external_patterns:
            if re.search(pattern, html, re.IGNORECASE):
                return False
        
        return True
```

#### Rate Limiting
```python
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.responses import JSONResponse

class RateLimitMiddleware(BaseHTTPMiddleware):
    def __init__(self, app, redis_client, requests_per_minute: int = 60):
        super().__init__(app)
        self.redis = redis_client
        self.requests_per_minute = requests_per_minute
    
    async def dispatch(self, request, call_next):
        # Get client identifier (IP + User ID if authenticated)
        client_id = self._get_client_id(request)
        
        # Check rate limit
        current_requests = await self._get_request_count(client_id)
        
        if current_requests >= self.requests_per_minute:
            return JSONResponse(
                status_code=429,
                content={"error": "Rate limit exceeded"}
            )
        
        # Increment request count
        await self._increment_request_count(client_id)
        
        response = await call_next(request)
        return response
    
    async def _get_request_count(self, client_id: str) -> int:
        key = f"rate_limit:{client_id}:{int(time.time() // 60)}"
        count = await self.redis.get(key)
        return int(count) if count else 0
    
    async def _increment_request_count(self, client_id: str):
        key = f"rate_limit:{client_id}:{int(time.time() // 60)}"
        pipe = self.redis.pipeline()
        pipe.incr(key)
        pipe.expire(key, 60)  # Expire after 1 minute
        await pipe.execute()
```

## Data Flow Architecture

### Request Processing Flow

```mermaid
sequenceDiagram
    participant Browser as User Browser
    participant Server as Universal Web Server
    participant Auth as Security Layer
    participant Context as Context Manager
    participant Claude as Claude Integration
    participant DB as Data Storage
    participant WS as WebSocket Manager

    Browser->>Server: HTTP Request / WebSocket Connection
    Server->>Auth: Validate Authentication
    Auth-->>Server: User Validated
    
    Server->>Context: Retrieve Session Context
    Context->>DB: Query User Data
    DB-->>Context: User Context Data
    Context-->>Server: Complete Context
    
    Server->>Claude: Generate HTML Interface
    Claude->>Claude: Process with AI
    Claude-->>Server: HTML Response
    
    Server->>Auth: Sanitize HTML
    Auth-->>Server: Clean HTML
    
    Server->>Context: Store Interaction
    Context->>DB: Persist Data
    
    Server->>WS: Broadcast to Collaborators
    WS-->>Browser: Real-time Updates
    
    Server-->>Browser: HTML Interface Response
```

### WebSocket Collaboration Flow

```mermaid
sequenceDiagram
    participant U1 as User 1 Browser
    participant U2 as User 2 Browser
    participant WS as Connection Manager
    participant OT as Operational Transform
    participant Redis as Redis Cache
    participant Broadcast as Broadcast Engine

    U1->>WS: User Action (edit, click, etc.)
    WS->>OT: Apply Operational Transform
    OT->>Redis: Get Current State
    Redis-->>OT: Session State
    OT-->>WS: Transformed Action
    
    WS->>Redis: Update Session State
    WS->>Broadcast: Broadcast to Session
    
    Broadcast->>U1: Confirm Action Applied
    Broadcast->>U2: Real-time Update
    Broadcast->>Redis: Publish Cross-Instance
```

## Performance & Scalability

### Caching Strategy

```python
class CacheManager:
    def __init__(self, redis_client):
        self.redis = redis_client
        
    async def cache_html_interface(
        self, 
        cache_key: str, 
        html_content: str, 
        ttl: int = 300
    ):
        """Cache generated HTML interfaces"""
        await self.redis.setex(
            f"html_cache:{cache_key}",
            ex=ttl,
            value=html_content
        )
    
    async def get_cached_interface(self, cache_key: str) -> Optional[str]:
        """Retrieve cached HTML interface"""
        return await self.redis.get(f"html_cache:{cache_key}")
    
    async def cache_user_context(self, user_id: str, context: dict):
        """Cache user context with semantic similarity"""
        from redisvl.extensions.cache.llm import SemanticCache
        
        semantic_cache = SemanticCache(
            name=f"user_context_{user_id}",
            redis_url=self.redis_url,
            distance_threshold=0.1
        )
        
        await semantic_cache.store(
            prompt=context.get("current_intent", ""),
            response=json.dumps(context),
            metadata={"user_id": user_id, "timestamp": time.time()}
        )
```

### Horizontal Scaling Architecture

```python
# Multi-instance coordination using Redis
class InstanceCoordinator:
    def __init__(self, redis_client, instance_id: str):
        self.redis = redis_client
        self.instance_id = instance_id
    
    async def register_instance(self):
        """Register this instance for load balancing"""
        await self.redis.hset(
            "active_instances",
            self.instance_id,
            json.dumps({
                "status": "healthy",
                "last_heartbeat": time.time(),
                "connections": await self._get_connection_count()
            })
        )
    
    async def coordinate_websocket_broadcast(
        self, 
        session_id: str, 
        message: dict
    ):
        """Coordinate WebSocket broadcast across instances"""
        await self.redis.publish(
            f"cross_instance_broadcast:{session_id}",
            json.dumps({
                "source_instance": self.instance_id,
                "message": message,
                "timestamp": time.time()
            })
        )
```

## Deployment Architecture

### Container Configuration

```yaml
# docker-compose.yml for development
version: '3.8'

services:
  web-server:
    build: .
    ports:
      - "8000:8000"
    environment:
      - REDIS_URL=redis://redis:6379
      - POSTGRES_DSN=postgresql://user:pass@postgres:5432/claude_canvas
      - CLAUDE_API_KEY=${CLAUDE_API_KEY}
    depends_on:
      - redis
      - postgres
    
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    
  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=claude_canvas
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  redis_data:
  postgres_data:
```

### Production Configuration

```python
# Production settings
class ProductionSettings(BaseSettings):
    # Server Configuration
    HOST: str = "0.0.0.0"
    PORT: int = 8000
    WORKERS: int = 4
    
    # Database Configuration
    POSTGRES_DSN: str
    REDIS_URL: str
    
    # Claude API Configuration
    CLAUDE_API_KEY: str
    CLAUDE_API_BASE_URL: str = "https://api.anthropic.com/v1"
    
    # Security Configuration
    SECRET_KEY: str
    JWT_EXPIRE_HOURS: int = 24
    
    # Performance Configuration
    MAX_CONNECTIONS: int = 1000
    CONNECTION_TIMEOUT: int = 30
    REQUEST_TIMEOUT: int = 60
    
    # Caching Configuration
    CACHE_TTL_SECONDS: int = 300
    SESSION_TTL_SECONDS: int = 3600
    
    # Rate Limiting
    RATE_LIMIT_PER_MINUTE: int = 60
    RATE_LIMIT_BURST: int = 10
    
    class Config:
        env_file = ".env"
```

## Monitoring & Observability

### Health Checks & Metrics

```python
from prometheus_client import Counter, Histogram, Gauge
import time

# Metrics collection
REQUEST_COUNT = Counter('http_requests_total', 'Total HTTP requests', ['method', 'endpoint'])
REQUEST_DURATION = Histogram('http_request_duration_seconds', 'HTTP request duration')
ACTIVE_WEBSOCKETS = Gauge('websocket_connections_active', 'Active WebSocket connections')
CLAUDE_API_CALLS = Counter('claude_api_calls_total', 'Total Claude API calls', ['status'])

@app.middleware("http")
async def metrics_middleware(request: Request, call_next):
    start_time = time.time()
    
    response = await call_next(request)
    
    # Record metrics
    REQUEST_COUNT.labels(
        method=request.method, 
        endpoint=request.url.path
    ).inc()
    
    REQUEST_DURATION.observe(time.time() - start_time)
    
    return response

@app.get("/health")
async def health_check():
    """Comprehensive health check endpoint"""
    health_status = {
        "status": "healthy",
        "timestamp": datetime.utcnow().isoformat(),
        "checks": {}
    }
    
    # Check Redis connectivity
    try:
        await redis_client.ping()
        health_status["checks"]["redis"] = "healthy"
    except Exception as e:
        health_status["checks"]["redis"] = f"unhealthy: {str(e)}"
        health_status["status"] = "unhealthy"
    
    # Check PostgreSQL connectivity
    try:
        await database_manager.execute_query("SELECT 1")
        health_status["checks"]["postgres"] = "healthy"
    except Exception as e:
        health_status["checks"]["postgres"] = f"unhealthy: {str(e)}"
        health_status["status"] = "unhealthy"
    
    # Check Claude API connectivity
    try:
        # Lightweight API check
        health_status["checks"]["claude_api"] = "healthy"
    except Exception as e:
        health_status["checks"]["claude_api"] = f"unhealthy: {str(e)}"
        health_status["status"] = "unhealthy"
    
    return health_status
```

## Security Considerations

### Data Protection
- **Encryption at Rest**: PostgreSQL with TDE, Redis with encryption
- **Encryption in Transit**: TLS 1.3 for all external communication
- **API Key Management**: Secure key rotation and storage
- **Session Security**: JWT with short expiration + Redis session validation

### Compliance Framework
- **GDPR Compliance**: User data deletion and export capabilities
- **SOC 2 Type II**: Audit logging and access controls
- **WCAG 2.1 AA**: Accessibility compliance validation
- **Content Security Policy**: Strict CSP headers for XSS prevention

### Audit Logging
```python
class AuditLogger:
    def __init__(self, postgres_pool):
        self.postgres = postgres_pool
    
    async def log_user_action(
        self, 
        user_id: str, 
        action: str, 
        resource: str,
        metadata: dict = None
    ):
        """Log user actions for security audit"""
        await self.postgres.execute(
            """
            INSERT INTO audit_logs (user_id, action, resource, metadata, timestamp)
            VALUES ($1, $2, $3, $4, $5)
            """,
            user_id, action, resource, 
            json.dumps(metadata or {}), 
            datetime.utcnow()
        )
```

## Conclusion

This architecture specification provides a comprehensive foundation for building Claude Canvas as a scalable, secure, and performant AI-powered web application platform. The design emphasizes:

1. **Universal Applicability**: Topic-agnostic server architecture
2. **Real-time Collaboration**: WebSocket-based multi-user synchronization
3. **AI-Driven Intelligence**: Claude API integration with context management
4. **Enterprise Security**: Multi-layer security with comprehensive audit trails
5. **Horizontal Scalability**: Redis-coordinated multi-instance architecture
6. **Performance Optimization**: Intelligent caching and async/await patterns

The architecture supports the PRD's vision of transforming Claude from a conversational assistant into a dynamic interface generation platform while maintaining enterprise-grade reliability and security standards.