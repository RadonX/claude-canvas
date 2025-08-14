# Security Framework

## Overview

The Claude Canvas Security Framework implements a multi-layer defense strategy that protects against code injection, privilege escalation, and malicious tool usage while maintaining seamless user experience. It builds on Claude Code's proven security model while adding Canvas-specific protections for generated interfaces and collaborative environments.

## Security Architecture

### Multi-Layer Security Model

```
┌─────────────────────────────────────────────────────────────┐
│                    Layer 5: Process Isolation               │
│  ┌─────────────────────────────────────────────────────────┐│
│  │              Layer 4: HTML Sanitization                ││
│  │  ┌─────────────────────────────────────────────────────┐││
│  │  │           Layer 3: Tool Permission System          │││
│  │  │  ┌─────────────────────────────────────────────────┐│││
│  │  │  │        Layer 2: Authentication & Rate Limiting ││││
│  │  │  │  ┌─────────────────────────────────────────────┐│││
│  │  │  │  │        Layer 1: Input Validation            ││││
│  │  │  │  └─────────────────────────────────────────────┘│││
│  │  │  └─────────────────────────────────────────────────┘││
│  │  └─────────────────────────────────────────────────────┘│
│  └─────────────────────────────────────────────────────────┘
└─────────────────────────────────────────────────────────────┘
```

## Core Security Components

### 1. Tool Permission System

Interactive approval system for all potentially dangerous operations.

```typescript
export class ToolPermissionManager {
  private permissionCache = new Map<string, PermissionDecision>();
  private riskAssessor: RiskAssessor;
  private auditLogger: SecurityAuditLogger;

  async requestPermission(
    sessionId: string,
    toolRequest: ToolUseRequest,
    context: SecurityContext
  ): Promise<PermissionDecision> {
    // Generate unique request ID
    const requestId = this.generateRequestId(toolRequest);
    
    // Assess risk level
    const riskAssessment = await this.riskAssessor.assess(toolRequest, context);
    
    // Check for cached decisions (for repeated low-risk operations)
    const cached = this.checkPermissionCache(requestId, riskAssessment);
    if (cached) return cached;

    // Create permission request
    const permissionRequest: PermissionRequest = {
      id: requestId,
      sessionId,
      toolName: toolRequest.name,
      parameters: this.sanitizeParameters(toolRequest.parameters),
      riskLevel: riskAssessment.level,
      riskFactors: riskAssessment.factors,
      context: {
        userAgent: context.userAgent,
        ipAddress: this.hashIP(context.ipAddress),
        timestamp: Date.now()
      },
      timeout: this.calculateTimeout(riskAssessment.level)
    };

    // Log permission request
    await this.auditLogger.logPermissionRequest(permissionRequest);

    // Send to user for approval
    const decision = await this.requestUserApproval(permissionRequest);

    // Cache decision if appropriate
    if (decision.cacheable) {
      this.permissionCache.set(requestId, decision);
    }

    // Log final decision
    await this.auditLogger.logPermissionDecision(requestId, decision);

    return decision;
  }

  private async requestUserApproval(
    request: PermissionRequest
  ): Promise<PermissionDecision> {
    return new Promise((resolve, reject) => {
      const timeout = setTimeout(() => {
        reject(new Error('Permission request timed out'));
      }, request.timeout);

      // Send to WebSocket clients
      this.broadcastPermissionRequest(request, (decision) => {
        clearTimeout(timeout);
        resolve(decision);
      });
    });
  }

  private broadcastPermissionRequest(
    request: PermissionRequest,
    callback: (decision: PermissionDecision) => void
  ): void {
    const message = {
      type: 'tool_permission_request',
      data: {
        id: request.id,
        toolName: request.toolName,
        description: this.generateUserFriendlyDescription(request),
        riskLevel: request.riskLevel,
        riskFactors: request.riskFactors,
        parameters: request.parameters,
        suggestedAction: this.suggestAction(request.riskLevel)
      }
    };

    // Broadcast to all session participants
    this.wsManager.broadcast(request.sessionId, message);
    
    // Set up response handler
    this.wsManager.onMessage(request.sessionId, (response) => {
      if (response.type === 'tool_permission_response' && response.requestId === request.id) {
        callback({
          approved: response.approved,
          reason: response.reason,
          restrictions: response.restrictions,
          cacheable: response.cacheable || false,
          timestamp: Date.now()
        });
      }
    });
  }
}
```

### 2. Risk Assessment Engine

Automated security analysis for tool requests and generated content.

```typescript
export class RiskAssessor {
  private riskRules: RiskRule[];
  private mlModel: SecurityMLModel;

  async assess(toolRequest: ToolUseRequest, context: SecurityContext): Promise<RiskAssessment> {
    const factors: RiskFactor[] = [];
    
    // Static rule-based assessment
    const staticRisks = await this.assessStaticRisks(toolRequest);
    factors.push(...staticRisks);
    
    // Dynamic context analysis
    const contextualRisks = await this.assessContextualRisks(toolRequest, context);
    factors.push(...contextualRisks);
    
    // ML-based anomaly detection
    const anomalyScore = await this.mlModel.detectAnomaly(toolRequest, context);
    if (anomalyScore > 0.7) {
      factors.push({
        type: 'anomaly_detection',
        severity: 'high',
        description: 'Unusual pattern detected',
        score: anomalyScore
      });
    }

    // Calculate overall risk level
    const overallRisk = this.calculateOverallRisk(factors);
    
    return {
      level: overallRisk,
      factors,
      recommendations: this.generateRecommendations(factors),
      requires2FA: overallRisk >= RiskLevel.HIGH,
      autoApprovalEligible: overallRisk <= RiskLevel.LOW && this.isWhitelisted(toolRequest)
    };
  }

  private async assessStaticRisks(toolRequest: ToolUseRequest): Promise<RiskFactor[]> {
    const risks: RiskFactor[] = [];

    // File system operations
    if (this.isFileSystemTool(toolRequest.name)) {
      const paths = this.extractPaths(toolRequest.parameters);
      for (const path of paths) {
        if (this.isSensitivePath(path)) {
          risks.push({
            type: 'sensitive_file_access',
            severity: 'high',
            description: `Accessing sensitive path: ${path}`,
            score: 0.8
          });
        }
      }
    }

    // Network operations
    if (this.isNetworkTool(toolRequest.name)) {
      const urls = this.extractURLs(toolRequest.parameters);
      for (const url of urls) {
        if (this.isSuspiciousURL(url)) {
          risks.push({
            type: 'suspicious_network_access',
            severity: 'medium',
            description: `Accessing suspicious URL: ${url}`,
            score: 0.6
          });
        }
      }
    }

    // Code execution
    if (this.isCodeExecutionTool(toolRequest.name)) {
      const code = this.extractCode(toolRequest.parameters);
      const codeRisks = await this.analyzeCode(code);
      risks.push(...codeRisks);
    }

    return risks;
  }

  private async analyzeCode(code: string): Promise<RiskFactor[]> {
    const risks: RiskFactor[] = [];

    // Dangerous patterns
    const dangerousPatterns = [
      { pattern: /eval\s*\(/gi, risk: 'code_injection' },
      { pattern: /exec\s*\(/gi, risk: 'command_injection' },
      { pattern: /document\.write\s*\(/gi, risk: 'xss_vulnerability' },
      { pattern: /innerHTML\s*=/gi, risk: 'xss_vulnerability' },
      { pattern: /window\.location\s*=/gi, risk: 'redirection_attack' },
      { pattern: /fetch\s*\(/gi, risk: 'network_request' }
    ];

    for (const { pattern, risk } of dangerousPatterns) {
      if (pattern.test(code)) {
        risks.push({
          type: risk,
          severity: this.getRiskSeverity(risk),
          description: `Detected ${risk} pattern in code`,
          score: this.getRiskScore(risk)
        });
      }
    }

    return risks;
  }
}
```

### 3. HTML Sanitization Engine

Comprehensive sanitization for generated web interfaces to prevent XSS and other attacks.

```typescript
export class HTMLSanitizer {
  private allowedTags: Set<string>;
  private allowedAttributes: Map<string, Set<string>>;
  private urlValidator: URLValidator;

  constructor() {
    this.initializeAllowedElements();
  }

  sanitizeHTML(html: string, options: SanitizationOptions = {}): SanitizedResult {
    const parser = new DOMParser();
    const doc = parser.parseFromString(html, 'text/html');
    
    const warnings: SecurityWarning[] = [];
    
    // Process all elements
    this.processElement(doc.documentElement, warnings, options);
    
    // Serialize back to HTML
    const sanitized = new XMLSerializer().serializeToString(doc);
    
    return {
      html: sanitized,
      warnings,
      blocked: warnings.filter(w => w.blocked),
      safe: warnings.length === 0
    };
  }

  private processElement(
    element: Element,
    warnings: SecurityWarning[],
    options: SanitizationOptions
  ): void {
    // Check if tag is allowed
    if (!this.allowedTags.has(element.tagName.toLowerCase())) {
      warnings.push({
        type: 'disallowed_tag',
        element: element.tagName,
        blocked: true,
        reason: `Tag '${element.tagName}' is not allowed`
      });
      element.remove();
      return;
    }

    // Process attributes
    const attributes = Array.from(element.attributes);
    for (const attr of attributes) {
      if (!this.isAllowedAttribute(element.tagName, attr.name)) {
        warnings.push({
          type: 'disallowed_attribute',
          element: element.tagName,
          attribute: attr.name,
          blocked: true,
          reason: `Attribute '${attr.name}' is not allowed on '${element.tagName}'`
        });
        element.removeAttribute(attr.name);
        continue;
      }

      // Validate attribute values
      const validationResult = this.validateAttributeValue(
        element.tagName,
        attr.name,
        attr.value
      );

      if (!validationResult.valid) {
        warnings.push({
          type: 'dangerous_attribute_value',
          element: element.tagName,
          attribute: attr.name,
          value: attr.value,
          blocked: true,
          reason: validationResult.reason
        });
        element.removeAttribute(attr.name);
      }
    }

    // Process inline styles
    if (element.hasAttribute('style')) {
      const safeStyles = this.sanitizeCSS(element.getAttribute('style')!);
      if (safeStyles !== element.getAttribute('style')) {
        warnings.push({
          type: 'sanitized_styles',
          element: element.tagName,
          blocked: false,
          reason: 'Inline styles were sanitized'
        });
        element.setAttribute('style', safeStyles);
      }
    }

    // Process child elements
    const children = Array.from(element.children);
    for (const child of children) {
      this.processElement(child, warnings, options);
    }
  }

  private sanitizeCSS(css: string): string {
    // Remove dangerous CSS patterns
    return css
      .replace(/expression\s*\(/gi, '') // IE expression()
      .replace(/javascript\s*:/gi, '') // javascript: URLs
      .replace/@import/gi, '') // @import rules
      .replace(/behavior\s*:/gi, '') // IE behaviors
      .replace(/binding\s*:/gi, '') // Mozilla bindings
      .trim();
  }

  private validateAttributeValue(
    tagName: string,
    attrName: string,
    value: string
  ): ValidationResult {
    // URL attributes
    if (this.isURLAttribute(tagName, attrName)) {
      return this.urlValidator.validate(value);
    }

    // Event handlers (should be blocked by allowlist)
    if (attrName.startsWith('on')) {
      return {
        valid: false,
        reason: 'Event handlers are not allowed'
      };
    }

    // Script content
    if (tagName.toLowerCase() === 'script' && attrName === 'src') {
      return this.validateScriptSrc(value);
    }

    return { valid: true };
  }

  private validateScriptSrc(src: string): ValidationResult {
    // Only allow specific trusted CDNs
    const trustedDomains = [
      'cdn.jsdelivr.net',
      'unpkg.com',
      'cdnjs.cloudflare.com'
    ];

    try {
      const url = new URL(src);
      if (trustedDomains.includes(url.hostname)) {
        return { valid: true };
      }
      return {
        valid: false,
        reason: `Script source from '${url.hostname}' is not trusted`
      };
    } catch {
      return {
        valid: false,
        reason: 'Invalid script source URL'
      };
    }
  }
}
```

### 4. Content Security Policy (CSP)

Dynamic CSP generation for each interface based on its requirements.

```typescript
export class CSPGenerator {
  generateCSP(interfaceAnalysis: InterfaceAnalysis): string {
    const directives: string[] = [];

    // Default src
    directives.push("default-src 'self'");

    // Script sources
    const scriptSources = this.analyzeScriptRequirements(interfaceAnalysis);
    if (scriptSources.length > 0) {
      directives.push(`script-src 'self' ${scriptSources.join(' ')}`);
    } else {
      directives.push("script-src 'none'");
    }

    // Style sources
    const styleSources = this.analyzeStyleRequirements(interfaceAnalysis);
    directives.push(`style-src 'self' 'unsafe-inline' ${styleSources.join(' ')}`);

    // Image sources
    const imageSources = this.analyzeImageRequirements(interfaceAnalysis);
    if (imageSources.length > 0) {
      directives.push(`img-src 'self' data: ${imageSources.join(' ')}`);
    }

    // Connect sources (for fetch/XHR)
    const connectSources = this.analyzeConnectRequirements(interfaceAnalysis);
    if (connectSources.length > 0) {
      directives.push(`connect-src 'self' ${connectSources.join(' ')}`);
    }

    // Frame sources
    directives.push("frame-src 'none'");
    directives.push("object-src 'none'");

    // Base URI
    directives.push("base-uri 'self'");

    // Form actions
    directives.push("form-action 'self'");

    return directives.join('; ');
  }

  private analyzeScriptRequirements(analysis: InterfaceAnalysis): string[] {
    const sources: string[] = [];

    // Check for inline scripts that need 'unsafe-inline'
    if (analysis.hasInlineScripts) {
      // Instead of 'unsafe-inline', use nonce-based approach
      sources.push(`'nonce-${this.generateNonce()}'`);
    }

    // Check for external script dependencies
    for (const script of analysis.externalScripts) {
      const domain = this.extractDomain(script.src);
      if (this.isTrustedDomain(domain)) {
        sources.push(domain);
      }
    }

    return sources;
  }

  private generateNonce(): string {
    return Buffer.from(crypto.randomBytes(16)).toString('base64');
  }
}
```

### 5. Authentication and Authorization

JWT-based authentication with role-based access control.

```typescript
export class AuthenticationManager {
  private jwtSecret: string;
  private tokenExpiry = 24 * 60 * 60; // 24 hours

  async authenticate(credentials: AuthCredentials): Promise<AuthResult> {
    // Validate credentials
    const user = await this.validateCredentials(credentials);
    if (!user) {
      await this.logFailedAttempt(credentials.username);
      throw new AuthenticationError('Invalid credentials');
    }

    // Check for account lockout
    if (await this.isAccountLocked(user.id)) {
      throw new AuthenticationError('Account temporarily locked');
    }

    // Generate JWT token
    const token = this.generateJWT(user);
    
    // Update last login
    await this.updateLastLogin(user.id);
    
    return {
      token,
      user: this.sanitizeUserData(user),
      expiresAt: Date.now() + (this.tokenExpiry * 1000)
    };
  }

  async authorize(token: string, requiredPermissions: Permission[]): Promise<User> {
    try {
      const payload = jwt.verify(token, this.jwtSecret) as JWTPayload;
      const user = await this.getUser(payload.userId);
      
      if (!user || !user.active) {
        throw new AuthorizationError('User not found or inactive');
      }

      // Check permissions
      const hasPermission = this.checkPermissions(user.permissions, requiredPermissions);
      if (!hasPermission) {
        throw new AuthorizationError('Insufficient permissions');
      }

      return user;
    } catch (error) {
      if (error instanceof jwt.JsonWebTokenError) {
        throw new AuthorizationError('Invalid token');
      }
      throw error;
    }
  }

  private generateJWT(user: User): string {
    const payload: JWTPayload = {
      userId: user.id,
      username: user.username,
      permissions: user.permissions,
      sessionId: generateId(),
      iat: Math.floor(Date.now() / 1000),
      exp: Math.floor(Date.now() / 1000) + this.tokenExpiry
    };

    return jwt.sign(payload, this.jwtSecret, { algorithm: 'HS256' });
  }

  private checkPermissions(
    userPermissions: Permission[],
    requiredPermissions: Permission[]
  ): boolean {
    return requiredPermissions.every(required =>
      userPermissions.some(user => this.permissionMatches(user, required))
    );
  }
}
```

### 6. Rate Limiting and DDoS Protection

```typescript
export class RateLimiter {
  private redis: RedisClient;
  private limits: Map<string, RateLimit>;

  constructor(redis: RedisClient) {
    this.redis = redis;
    this.initializeLimits();
  }

  async checkLimit(
    identifier: string,
    endpoint: string,
    userTier: UserTier = 'free'
  ): Promise<RateLimitResult> {
    const key = `rate_limit:${endpoint}:${identifier}`;
    const limit = this.getLimit(endpoint, userTier);
    
    const current = await this.redis.get(key);
    const count = current ? parseInt(current) : 0;

    if (count >= limit.maxRequests) {
      const ttl = await this.redis.ttl(key);
      return {
        allowed: false,
        limit: limit.maxRequests,
        remaining: 0,
        resetTime: Date.now() + (ttl * 1000)
      };
    }

    // Increment counter
    if (count === 0) {
      await this.redis.setex(key, limit.windowSeconds, '1');
    } else {
      await this.redis.incr(key);
    }

    return {
      allowed: true,
      limit: limit.maxRequests,
      remaining: limit.maxRequests - count - 1,
      resetTime: Date.now() + (limit.windowSeconds * 1000)
    };
  }

  private initializeLimits(): void {
    this.limits.set('interface_generation', {
      free: { maxRequests: 10, windowSeconds: 3600 }, // 10 per hour
      premium: { maxRequests: 100, windowSeconds: 3600 }, // 100 per hour
      enterprise: { maxRequests: 1000, windowSeconds: 3600 } // 1000 per hour
    });

    this.limits.set('tool_execution', {
      free: { maxRequests: 50, windowSeconds: 3600 },
      premium: { maxRequests: 500, windowSeconds: 3600 },
      enterprise: { maxRequests: 5000, windowSeconds: 3600 }
    });
  }
}
```

## Security Monitoring and Logging

### Security Audit Logger

```typescript
export class SecurityAuditLogger {
  private loggerConfig: LoggerConfig;
  private alertManager: AlertManager;

  async logSecurityEvent(event: SecurityEvent): Promise<void> {
    const logEntry = {
      timestamp: Date.now(),
      level: this.getLogLevel(event.severity),
      event_type: event.type,
      session_id: event.sessionId,
      user_id: event.userId,
      details: event.details,
      ip_address: this.hashIP(event.ipAddress),
      user_agent_hash: this.hashUserAgent(event.userAgent),
      request_id: event.requestId
    };

    // Log to structured logger
    await this.writeSecurityLog(logEntry);

    // Trigger alerts for high-severity events
    if (event.severity >= SecuritySeverity.HIGH) {
      await this.alertManager.sendAlert(event);
    }

    // Update security metrics
    await this.updateSecurityMetrics(event);
  }

  async logToolPermissionRequest(request: PermissionRequest): Promise<void> {
    await this.logSecurityEvent({
      type: 'tool_permission_request',
      severity: this.mapRiskToSeverity(request.riskLevel),
      sessionId: request.sessionId,
      details: {
        tool_name: request.toolName,
        risk_level: request.riskLevel,
        risk_factors: request.riskFactors,
        parameters: this.sanitizeParameters(request.parameters)
      }
    });
  }

  async logPermissionDecision(requestId: string, decision: PermissionDecision): Promise<void> {
    await this.logSecurityEvent({
      type: 'tool_permission_decision',
      severity: decision.approved ? SecuritySeverity.INFO : SecuritySeverity.MEDIUM,
      requestId,
      details: {
        approved: decision.approved,
        reason: decision.reason,
        restrictions: decision.restrictions
      }
    });
  }
}
```

## Incident Response

### Automated Threat Response

```typescript
export class ThreatResponseSystem {
  private alertManager: AlertManager;
  private sessionManager: CanvasSessionManager;

  async handleSecurityIncident(incident: SecurityIncident): Promise<void> {
    switch (incident.severity) {
      case SecuritySeverity.CRITICAL:
        await this.handleCriticalIncident(incident);
        break;
      case SecuritySeverity.HIGH:
        await this.handleHighIncident(incident);
        break;
      case SecuritySeverity.MEDIUM:
        await this.handleMediumIncident(incident);
        break;
    }
  }

  private async handleCriticalIncident(incident: SecurityIncident): Promise<void> {
    // Immediate session termination
    if (incident.sessionId) {
      await this.sessionManager.emergencyTerminate(incident.sessionId);
    }

    // Block user if applicable
    if (incident.userId) {
      await this.temporaryUserBlock(incident.userId, '1h');
    }

    // Alert security team
    await this.alertManager.sendCriticalAlert(incident);

    // Trigger incident response workflow
    await this.triggerIncidentResponse(incident);
  }

  private async handleHighIncident(incident: SecurityIncident): Promise<void> {
    // Enhanced monitoring for session
    if (incident.sessionId) {
      await this.enableEnhancedMonitoring(incident.sessionId);
    }

    // Require additional authentication
    if (incident.userId) {
      await this.requireReauthentication(incident.userId);
    }

    // Alert security team
    await this.alertManager.sendHighSeverityAlert(incident);
  }
}
```

This comprehensive security framework provides robust protection for Claude Canvas while maintaining usability and performance. The multi-layer approach ensures that threats are detected and mitigated at multiple points, creating a secure environment for AI-powered interface generation.