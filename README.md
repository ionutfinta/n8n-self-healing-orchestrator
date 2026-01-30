# Self-Improving Orchestrator on n8n

> ⚠️ **Proof of Concept** - This is an experimental project demonstrating a self-healing workflow system. The core workflow has been tested and validated, but **requires backend infrastructure** (API + database) that is not included in this repository. **Contributions welcome!**

## 📊 Project Status

**What's Tested:**
- ✅ n8n workflow imports successfully
- ✅ Webhook trigger responds correctly
- ✅ Data extraction and validation logic
- ✅ JSON structure is valid
- ✅ Node connections and flow paths work

**What's NOT Tested:**
- ⚠️ Backend API integration (no infrastructure available)
- ⚠️ LLM diagnosis and workflow generation
- ⚠️ Full end-to-end improvement cycle
- ⚠️ Canary testing and promotion logic
- ⚠️ Production workload handling

**Looking for Contributors:**
If you have the infrastructure (API backend + database + OpenAI key) and want to test or improve this system, **please contribute!** See [Contributing](#-contributing) section below.

---

This repository contains a complete architecture for a self-improving workflow orchestrator built on **n8n + LLMs + workflow versioning backend**.

## 🎯 Key Features

### Core Capabilities

1. **Anti-Loop Protection** - Prevents infinite improvement cycles with configurable max attempts (default: 3)
2. **JSON Validation** - Validates LLM-generated workflow JSON before deployment
3. **Robust Error Handling** - Graceful degradation and informative error responses
4. **Clean Structure** - Proper node hierarchy and consistent indentation
5. **Optimized Timeouts** - Appropriate timeouts for each operation type
6. **Enhanced Metadata** - Tracks improvement attempts and validation status

### Safety Features

- **Maximum Improvement Limit**: Stops after N failed improvement attempts (prevents runaway costs)
- **Workflow Validation**: Checks generated JSON structure before canary testing
- **Detailed Logging**: Tracks every improvement attempt with reasons and outcomes
- **Graceful Failures**: Returns informative responses instead of silent failures

---

## 🏗️ Architecture Overview

The system operates in three layers:

1. **n8n Meta-Orchestrator** (this workflow)
2. **Workflow Storage & Versioning API** (backend with database)
3. **LLM Service** (OpenAI GPT-4 or compatible)

### Workflow Flow

```
Webhook Request
    ↓
Validate Input
    ↓
Fetch Workflow Version
    ↓
Execute Task Workflow
    ↓
Analyze Result
    ↓
[SUCCESS] → Log & Return Success
    ↓
[FAILURE] → Check Improvement Limit
    ↓
[Under Limit] → LLM Diagnosis → Generate New Workflow → Validate JSON → Store Version → Canary Test
    ↓                                                                                      ↓
[Canary Success] → Promote to Prod                                         [Canary Fail] → Log & Return Failure
    ↓
Return Improvement Success
```

---

## 📋 Prerequisites

### Infrastructure Requirements

- **n8n instance** (v1.0+, self-hosted or cloud)
- **Backend API** for workflow storage (Node.js/Python/Go)
- **Database** (PostgreSQL recommended) for versions, executions, improvements
- **LLM API** access (OpenAI GPT-4 Turbo recommended)

### Environment Variables

Configure in n8n settings or environment:

```bash
# n8n Instance
N8N_INSTANCE=https://n8n.your-domain.com

# Workflow Storage API
WORKFLOW_STORAGE_API=https://api.workflows.your-domain.com/v1
WORKFLOW_API_KEY=your-secure-api-key

# LLM API (OpenAI)
LLM_API_ENDPOINT=https://api.openai.com
OPENAI_API_KEY=sk-your-openai-key
```

---

## 🔌 Backend API Specification

### Required Endpoints

#### 1. Get Workflow Version
```http
GET /workflows/:workflowId/version/:version
Authorization: Bearer {WORKFLOW_API_KEY}

Response (200):
{
  "workflowId": "payment_processing",
  "version": "1.2",
  "definition": { ...workflow JSON... },
  "status": "active",
  "createdAt": "2026-01-30T10:00:00Z"
}
```

#### 2. Store New Version
```http
POST /workflows/:workflowId/versions
Authorization: Bearer {WORKFLOW_API_KEY}
Content-Type: application/json

Body:
{
  "name": "Payment Processing v1.3",
  "nodes": [...],
  "connections": {...},
  "metadata": {
    "version": "1.3",
    "createdFrom": "1.2",
    "improvementReason": "automated_llm_improvement",
    "llmAnalysis": "...",
    "improvementAttempt": 1
  }
}

Response (201):
{
  "workflowId": "payment_processing",
  "version": "1.3",
  "status": "draft"
}
```

#### 3. Promote Version
```http
PUT /workflows/:workflowId/promote
Authorization: Bearer {WORKFLOW_API_KEY}
Content-Type: application/json

Body:
{
  "version": "1.3",
  "status": "active"
}

Response (200):
{
  "workflowId": "payment_processing",
  "activeVersion": "1.3",
  "previousVersion": "1.2"
}
```

#### 4. Log Execution
```http
POST /executions/log
Authorization: Bearer {WORKFLOW_API_KEY}
Content-Type: application/json

Body:
{
  "executionId": "2026-01-30T10:30:00.000Z-abc123",
  "workflowId": "payment_processing",
  "version": "1.2",
  "status": "success|failure",
  "timestamp": "2026-01-30T10:30:05.000Z",
  "result": {...},
  "errorMessage": null
}

Response (201):
{
  "logged": true
}
```

#### 5. Log Improvement
```http
POST /improvements/log
Authorization: Bearer {WORKFLOW_API_KEY}
Content-Type: application/json

Body:
{
  "workflowId": "payment_processing",
  "fromVersion": "1.2",
  "toVersion": "1.3",
  "proposedVersion": "1.3",
  "timestamp": "2026-01-30T10:35:00.000Z",
  "triggeringExecutionId": "...",
  "status": "promoted_to_production|canary_failed_rollback",
  "analysis": "...",
  "canaryError": null,
  "improvementAttempt": 1
}

Response (201):
{
  "logged": true
}
```

---

## 🚀 Installation & Setup

### Step 1: Import Workflow

1. Open n8n UI
2. Navigate to **Workflows** → **Import from File**
3. Select `n8n_self_improving_orchestrator.json`
4. Activate the workflow

### Step 2: Configure Environment

Set environment variables in your n8n instance:

```bash
export N8N_INSTANCE="https://n8n.your-domain.com"
export WORKFLOW_STORAGE_API="https://api.workflows.your-domain.com/v1"
export WORKFLOW_API_KEY="your-secure-api-key"
export LLM_API_ENDPOINT="https://api.openai.com"
export OPENAI_API_KEY="sk-your-openai-key"
```

### Step 3: Deploy Backend API

Implement the backend API endpoints (see specification above). Example stacks:

- **Node.js**: Express + PostgreSQL + Prisma
- **Python**: FastAPI + PostgreSQL + SQLAlchemy
- **Go**: Gin + PostgreSQL + GORM

Minimal schema:

```sql
CREATE TABLE workflows (
  id VARCHAR(255) PRIMARY KEY,
  name VARCHAR(500),
  active_version VARCHAR(50)
);

CREATE TABLE workflow_versions (
  id SERIAL PRIMARY KEY,
  workflow_id VARCHAR(255) REFERENCES workflows(id),
  version VARCHAR(50),
  definition JSONB,
  status VARCHAR(50), -- draft, active, archived
  metadata JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE executions (
  id VARCHAR(500) PRIMARY KEY,
  workflow_id VARCHAR(255),
  version VARCHAR(50),
  status VARCHAR(50),
  result JSONB,
  error_message TEXT,
  timestamp TIMESTAMP
);

CREATE TABLE improvements (
  id SERIAL PRIMARY KEY,
  workflow_id VARCHAR(255),
  from_version VARCHAR(50),
  to_version VARCHAR(50),
  status VARCHAR(100),
  analysis TEXT,
  canary_error TEXT,
  improvement_attempt INTEGER,
  timestamp TIMESTAMP
);
```

### Step 4: Create Task Workflows

Create your domain-specific workflows in n8n:

**Example: Payment Processing Workflow**

1. Create new workflow named `payment_processing`
2. Add Webhook trigger with path `/payment_processing`
3. Implement payment logic (Stripe API, validation, etc.)
4. End with Respond to Webhook node:

```json
{
  "success": true,
  "transactionId": "{{ $json.id }}",
  "amount": "{{ $json.amount }}",
  "status": "completed"
}
```

### Step 5: Test the System

**Test 1: Successful Execution**

```bash
curl -X POST https://n8n.your-domain.com/webhook/execute-workflow \
  -H "Content-Type: application/json" \
  -d '{
    "workflowId": "payment_processing",
    "version": "1.0",
    "data": {
      "amount": 100,
      "currency": "USD",
      "customerId": "cus_123"
    }
  }'
```

Expected response:
```json
{
  "success": true,
  "executionId": "2026-01-30T10:00:00.000Z-0",
  "workflowId": "payment_processing",
  "version": "1.0",
  "result": {
    "success": true,
    "transactionId": "tx_456",
    "amount": 100,
    "status": "completed"
  }
}
```

**Test 2: Failure with Auto-Improvement**

Intentionally cause a failure in your task workflow (invalid API key, etc.):

```bash
curl -X POST https://n8n.your-domain.com/webhook/execute-workflow \
  -H "Content-Type: application/json" \
  -d '{
    "workflowId": "payment_processing",
    "version": "1.0",
    "data": {
      "amount": "invalid"
    }
  }'
```

The orchestrator will:
1. Detect failure
2. Call LLM for diagnosis
3. Generate improved workflow v1.1
4. Validate the JSON
5. Store as draft
6. Run canary test
7. Promote or rollback based on canary result

---

## 🛡️ Safety & Governance

### Anti-Loop Protection

The v2 orchestrator includes a **maximum improvement attempts** counter (default: 3).

When a workflow fails repeatedly despite improvements:
- After 3 attempts, returns error: "Maximum improvement attempts reached"
- Prevents infinite LLM calls and cost explosion
- Signals need for human intervention

### JSON Validation

Before deploying LLM-generated workflows:
1. Extracts JSON from potential markdown code blocks
2. Validates structure (name, nodes array, connections)
3. Checks for minimum requirements (at least 1 node)
4. Rejects invalid workflows with detailed error messages

### Canary Testing

Every improved workflow undergoes canary testing:
- Executes with same input as original failure (or test data)
- Must return HTTP 2xx status code
- Only promotes to production if canary passes
- Logs failure reasons for analysis

### Audit Trail

Every action is logged:
- **Executions**: All workflow runs with status, results, errors
- **Improvements**: All LLM-generated changes with analysis
- **Promotions**: Version changes with timestamps
- **Failures**: Canary failures with error details

---

## 🔧 Configuration Options

### Adjustable Parameters

Edit in "Extract & Validate Request" node:

```javascript
{
  "maxImprovements": 3,        // Max auto-improvement attempts (1-10 recommended)
  "improvementAttempts": 0     // Current attempt counter (auto-incremented)
}
```

### Timeout Configuration

Adjust in respective HTTP Request nodes:

```javascript
{
  "Fetch Workflow Version": 10000,      // 10s
  "Execute Workflow": 300000,            // 5 min
  "LLM Diagnosis": 30000,                // 30s
  "Generate Improved Workflow": 45000,   // 45s
  "Canary Test": 120000                  // 2 min
}
```

---

## 📊 Monitoring & Dashboards

### Key Metrics to Track

1. **Success Rate**: Percentage of successful executions
2. **Improvement Rate**: How often auto-improvements are triggered
3. **Promotion Rate**: Percentage of improvements that pass canary
4. **Average Improvement Time**: Time from failure to promotion
5. **Cost Per Improvement**: LLM API costs per improvement attempt

### Example Dashboard Queries

```sql
-- Success rate over time
SELECT 
  DATE_TRUNC('day', timestamp) as date,
  COUNT(*) FILTER (WHERE status = 'success') * 100.0 / COUNT(*) as success_rate
FROM executions
GROUP BY date
ORDER BY date DESC;

-- Improvement effectiveness
SELECT 
  workflow_id,
  COUNT(*) FILTER (WHERE status = 'promoted_to_production') as successful_improvements,
  COUNT(*) FILTER (WHERE status = 'canary_failed_rollback') as failed_improvements
FROM improvements
GROUP BY workflow_id;

-- Most problematic workflows
SELECT 
  workflow_id,
  COUNT(*) as failure_count
FROM executions
WHERE status = 'failure'
  AND timestamp > NOW() - INTERVAL '7 days'
GROUP BY workflow_id
ORDER BY failure_count DESC
LIMIT 10;
```

---

## 🎓 Advanced Use Cases

### 1. Cross-Workflow Learning

Extend the system to share learnings between similar workflows:

```javascript
// In LLM diagnosis prompt, add:
content: `Previous successful fixes for similar workflows:
- payment_processing_v2: Added retry logic (3 attempts with exponential backoff)
- order_processing_v3: Improved error handling for API timeouts
...`
```

### 2. Human-in-the-Loop

Add approval step before promotion:

1. After canary success, send notification to Slack/Email
2. Wait for human approval (webhook callback)
3. Only then promote to production
4. Track manual overrides and feedback

### 3. A/B Testing

Deploy multiple versions simultaneously:

- Route 90% traffic to stable version
- Route 10% to new canary version
- Compare metrics after sufficient samples
- Gradually increase canary percentage

### 4. Rollback Automation

Monitor production metrics post-promotion:

- If error rate increases > threshold
- Automatically rollback to previous version
- Log rollback event for analysis

---

## 🐛 Troubleshooting

### Issue: "Workflow not found"

**Cause**: Workflow doesn't exist in storage API or version is invalid

**Solution**:
1. Check workflow exists: `GET /workflows/{workflowId}`
2. Verify version number format (e.g., "1.0" not "v1.0")
3. Ensure backend API is accessible

### Issue: "Maximum improvement attempts reached"

**Cause**: Workflow failed 3 times despite LLM improvements

**Solution**:
1. Review improvement logs to see what LLM tried
2. Manually inspect and fix the workflow
3. Reset improvement counter in next request
4. Consider if workflow logic is fundamentally flawed

### Issue: "LLM generated invalid workflow JSON"

**Cause**: LLM returned malformed or incomplete JSON

**Solution**:
1. Check LLM response in logs
2. Improve system prompt with more specific instructions
3. Add examples of valid n8n workflow JSON to prompt
4. Consider using structured output mode (if available)

### Issue: "Canary test failed"

**Cause**: Improved workflow still produces errors

**Solution**:
1. Review canary error message in logs
2. Check if LLM diagnosis correctly identified root cause
3. Improve diagnosis prompt with more context
4. Manually review and fix the workflow

---

## 📝 About This Project

This self-improving orchestrator represents an experimental approach to automated workflow optimization using LLMs. It combines:
- Traditional workflow orchestration (n8n)
- AI-driven analysis and code generation (LLM)
- Safe deployment practices (canary testing, versioning)
- Production-ready safety features (loop protection, validation)

The system has been **designed with production in mind**, with all safety mechanisms to ensure reliable operation. However, **it has not been tested in a real production environment** due to lack of backend infrastructure.

---

## 🤝 Contributing

**This project needs your help!** If you have the infrastructure to test this system, your contribution would be invaluable.

### How to Contribute

1. **Test the System**
   - Implement the backend API (see [Backend API Specification](#backend-api-specification))
   - Deploy the n8n workflow
   - Run real workloads and report results
   - Document issues and edge cases

2. **Improve the Code**
   - Additional validation rules
   - Better LLM prompt engineering
   - Integration with observability tools (Datadog, Grafana)
   - Support for other LLM providers (Anthropic Claude, local models)
   - Workflow pattern library

3. **Share Your Experience**
   - Write blog posts about your implementation
   - Create video tutorials
   - Share production metrics and learnings
   - Contribute example task workflows

### What I'm Looking For

- **Backend developers**: Implement the workflow storage API
- **n8n experts**: Test and optimize the workflow
- **LLM enthusiasts**: Improve prompt engineering and validation
- **DevOps engineers**: Production deployment guides and monitoring

**Contact**: Open an issue to discuss collaboration or submit a PR with improvements!

---

## 📄 License

MIT License - See LICENSE file for details

---

## 🔗 Resources

- [n8n Documentation](https://docs.n8n.io/)
- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)
- [Workflow Design Best Practices](https://docs.n8n.io/workflows/)
- [n8n Community Forum](https://community.n8n.io/)

---

## ⚖️ Disclaimer

This is a proof-of-concept project. The workflow has been validated for structure and logic, but has **not been tested in production** due to lack of backend infrastructure. Use at your own risk and test thoroughly before deploying to production environments.

**No warranty or support is provided.** Contributions and feedback are welcome!

---

**Built with ❤️ for intelligent automation**
