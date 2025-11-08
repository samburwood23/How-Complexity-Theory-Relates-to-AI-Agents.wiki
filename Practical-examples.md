# Practical Examples

Real-world case studies of the verification-generation gap in DevOps, infrastructure, and software engineering.

## Table of Contents
- [DevOps Case Studies](#devops-case-studies)
- [Infrastructure as Code](#infrastructure-as-code)
- [CI/CD Pipelines](#cicd-pipelines)
- [Incident Response](#incident-response)
- [Code Review and Learning](#code-review-and-learning)
- [System Architecture](#system-architecture)

---

## DevOps Case Studies

### Case Study 1: The Mystery of the Latency Spikes

**Context:** Production GCP infrastructure experiencing random latency spikes affecting user-facing API.

**The Observation Phase (Verification - Fast)**
```bash
# Initial observation: Latency spikes every ~5 minutes
# Monitoring shows:
├── API response time: 50ms → 3000ms (spike)
├── CPU usage: Normal (~40%)
├── Memory: Normal (~60%)
└── Network: Showing packet loss during spikes

# Verification: Can confirm the problem exists - EASY
$ gcloud compute operations list --filter="operationType:compute.instances.insert"
$ kubectl top pods
$ gcloud sql operations list --instance=prod-db

# Pattern recognition: Signature looks familiar
├── Similar to connection pool exhaustion seen before
├── But different timing pattern
└── Database connections graph shows saturation
```

**Time to verify problem exists:** ~10 minutes  
**Confidence in observation:** High

**The Generation Phase (Finding Root Cause - Hard)**
```bash
# Now the hard part: What's CAUSING this?

# Hypothesis 1: Cloud SQL connection pool
$ gcloud sql instances describe prod-db | grep maxConnections
# Result: Pool is configured correctly, not the issue

# Hypothesis 2: Application connection leaks
$ kubectl exec -it api-pod -- netstat -an | grep ESTABLISHED | wc -l
# Result: Connection count is normal

# Hypothesis 3: Load balancer timeout mismatch
$ gcloud compute backend-services describe api-backend
# Result: Timeouts configured correctly

# Hypothesis 4: DNS resolution delays
$ kubectl exec -it api-pod -- time nslookup db-endpoint.internal
# Result: DNS is fast

# Hours later... Hypothesis 12: Cloud SQL Proxy configuration
$ cat deployment.yaml | grep -A 10 "cloud-sql-proxy"
# Discovery: Max connections * number of pods > Cloud SQL limit
# But only manifests during scaling events!

# Root cause found after testing 12 hypotheses
```

**Time to find root cause:** 4 hours  
**Hypotheses tested:** 12  
**Actual solution:** Reconfigure Cloud SQL Proxy connections per pod

**The Observation-Generation Gap:**

| Phase | Complexity | Time | Skills Required |
|-------|-----------|------|-----------------|
| **Observing the problem** | P | 10 min | Monitoring, pattern recognition |
| **Verifying it's real** | P | 15 min | Query metrics, check logs |
| **Recognizing similar patterns** | P | 5 min | Experience, memory |
| **Generating root cause** | NP-like | 4 hours | Deep system knowledge, creative hypothesis generation, systematic testing |
| **Verifying the fix** | P | 10 min | Deploy, monitor metrics |

**Key Insight:**  
Even with perfect observability, finding the cause required exploring a large solution space. Each hypothesis was quick to verify, but generating the right hypothesis was hard.

---

### Case Study 2: Terraform State Lock Contention

**Context:** Multiple team members unable to apply Terraform changes; seeing state lock errors.

**Observation (Easy):**
```bash
# Error message is clear:
$ terraform apply
╷
│ Error: Error acquiring the state lock
│ 
│ Error message: ConditionalCheckFailedException: The conditional request failed
│ Lock Info:
│   ID:        abc-123-def
│   Path:      prod/terraform.tfstate
│   Operation: OperationTypeApply
│   Who:       alice@hsbc.com
│   Version:   1.5.0
│   Created:   2025-11-08 10:23:45
│   Info:      
╵

# Can verify: State is locked - ✅ Clear observation
# Can verify who locked it: alice@hsbc.com - ✅ Clear
# Can verify when: 3 hours ago - ✅ Clear
```

**Generation (Harder):**
```bash
# Now what? Why is it still locked?

# Hypothesis 1: Alice's apply is still running
$ slack alice "Is your terraform apply still running?"
# Response: "No, it failed hours ago"

# Hypothesis 2: Lock wasn't released due to error
# But which error? What happened?

# Investigation path:
$ aws dynamodb get-item --table-name terraform-locks \
    --key '{"LockID": {"S": "prod/terraform.tfstate"}}'
# Lock exists, but why wasn't it cleaned up?

# Check Jenkins logs for Alice's failed job:
$ jenkins console-output job/terraform-prod/build/1234
# Error: Connection timeout to AWS API
# Terraform was interrupted before it could release lock

# Solution generation requires understanding:
├── How Terraform locking works
├── What conditions prevent lock release
├── AWS DynamoDB lock table structure
├── Safe vs unsafe ways to break locks
└── Whether to force-unlock or wait

# Decision tree for generation:
Is the lock holder still running?
├── Yes → Wait
└── No → Is it safe to force-unlock?
    ├── Yes → terraform force-unlock abc-123-def
    └── No → Need to verify state consistency first
        └── Compare state file timestamps
            └── Check for partial applies
                └── Manually verify infrastructure state
                    └── Then force-unlock
```

**Time breakdown:**
- Observation: 2 minutes (see the error)
- Verification: 5 minutes (confirm lock exists and who/when)
- Generation: 45 minutes (understand why, determine safe action)

**The Gap:**
- **Verification:** "There's a lock" - O(1) observation
- **Generation:** "Here's why it's stuck and here's the safe fix" - Required:
  - Understanding Terraform internals
  - AWS DynamoDB knowledge
  - Risk assessment
  - State consistency verification
  - Decision-making under uncertainty

---

### Case Study 3: HashiCorp Vault Policy Debugging

**Context:** Application can't read secrets from Vault, getting "permission denied."

**Observation Phase:**
```bash
# Application error is clear:
Error: failed to read secret: Error making API request.
URL: GET https://vault.hsbc.internal/v1/secret/data/api-keys
Code: 403. Errors: * permission denied

# Verification steps (all fast):
$ vault token lookup
# ✅ Token is valid

$ vault token capabilities secret/data/api-keys
# Result: ["deny"]
# ✅ Confirmed: insufficient permissions

$ vault policy read app-policy
# ✅ Can see the policy

# Observation complete: We know WHAT is wrong (permission denied)
```

**Generation Phase:**
```bash
# Now: WHY is permission denied and HOW to fix it?

# The policy looks like:
path "secret/data/*" {
  capabilities = ["read"]
}

# Hypothesis 1: Path is wrong?
# Vault KV v2 uses secret/data/ prefix...
# Policy says secret/data/*
# Request is for secret/data/api-keys
# Should match... but doesn't? Why?

# Investigation reveals Vault v2 engine subtleties:
$ vault secrets list -detailed
# Path:        secret/
# Type:        kv
# Version:     2

# Ah! Need to check actual mount path:
$ vault policy read app-policy
path "secret/data/api-keys" {
  capabilities = ["read"]
}

# But application uses "secret/data/api-keys/production"
# Policy only allows exact path, not children!

# Solution generation requires understanding:
├── Vault KV v2 path structure
├── Policy wildcarding rules
│   ├── * matches a single path segment
│   └── + is greedy (rest of path)
├── Difference between secret/ and secret/data/
├── How policy precedence works
└── Security implications of wildcards

# Generated solution:
path "secret/data/api-keys/*" {
  capabilities = ["read"]
}

# But wait - security review needed:
├── Does /* give too much access?
├── Should we use +?
├── Do we need deny policies too?
└── What about list capability?

# Final generated solution after consideration:
path "secret/data/api-keys/production" {
  capabilities = ["read"]
}
path "secret/data/api-keys/staging" {
  capabilities = ["read"]
}
# Explicit is better than wildcard for security
```

**Complexity Analysis:**

| Task | Type | Time | Complexity |
|------|------|------|------------|
| See the error | Observation | 1 min | O(1) |
| Verify token valid | Verification | 30 sec | O(1) |
| Check capabilities | Verification | 30 sec | O(1) |
| Understand why denied | Generation | 20 min | NP-like (requires deep knowledge) |
| Design correct policy | Generation | 30 min | Requires security consideration, trade-off analysis |
| Verify fix works | Verification | 2 min | O(1) |

**The Learning Aspect:**

After solving this once:
```python
# Next time similar issue arises:
if "permission denied" in vault_error:
    # Pattern recognition from memory (fast!)
    check_kv_version()
    check_path_structure()
    check_wildcard_usage()
    # Much faster - maybe 5 minutes instead of 50
```

This demonstrates **how observation accumulates into generation capability over time**, but doesn't eliminate the complexity class - just makes it faster through heuristics.

---

## Infrastructure as Code

### Case Study 4: The Multi-Region Terraform Module

**Scenario:** Need to design Terraform module for deploying multi-region infrastructure.

**Requirement Observation (Easy):**
```hcl
# Requirements are clear:
# - Deploy to 3 regions: us-east-1, eu-west-1, ap-southeast-1
# - Load balancer with health checks
# - Auto-scaling groups
# - Shared database (primary in us-east-1, replicas elsewhere)
# - VPC peering between regions

# Verification: These requirements make sense - ✅
```

**Architecture Generation (Hard):**
```hcl
# Question 1: Module structure?
# Option A: Single module with region loop
# Option B: Separate module per region
# Option C: Base module + region-specific overrides

# Each has trade-offs:
├── Simplicity vs flexibility
├── State management complexity
├── Blast radius considerations
└── Team workflow implications

# Question 2: State organization?
# Option A: Single state file for all regions
#   ├── Pro: Atomic updates
#   └── Con: Higher blast radius, slower applies
# 
# Option B: Separate state per region
#   ├── Pro: Isolated failures
#   └── Con: Cross-region dependencies are harder

# Question 3: How to handle cross-region dependencies?
# - VPC peering requires VPC IDs from other regions
# - Load balancer needs instance IPs from all regions
# - Database replicas need primary endpoint

# Solution attempt 1:
module "us_east" {
  source = "./region"
  region = "us-east-1"
  # But how does it know about other regions?
}

# Solution attempt 2: Data sources
data "terraform_remote_state" "eu_west" {
  backend = "s3"
  config = {
    bucket = "terraform-state"
    key    = "eu-west-1/terraform.tfstate"
  }
}
# But creates tight coupling and ordering dependency

# Solution attempt 3: Two-phase approach
# Phase 1: Deploy base infrastructure
# Phase 2: Deploy cross-region connections
# More complex but cleaner dependencies

# After considering 6 different approaches:
# Generated solution:
```
```hcl
# Base module (creates resources in one region)
module "region_base" {
  for_each = var.regions
  
  source = "./modules/region-base"
  region = each.key
  
  # Base resources: VPC, subnets, security groups
  vpc_cidr = each.value.vpc_cidr
}

# Cross-region module (handles peering, load balancing)
module "cross_region" {
  source = "./modules/cross-region"
  
  depends_on = [module.region_base]
  
  # Access outputs from all regions
  vpcs = {
    for region, config in module.region_base :
    region => config.vpc_id
  }
  
  # Create peering connections
  # Set up global load balancer
  # Configure database replication
}
```

**Design decisions that required generation:**
1. State management strategy (tested 3 approaches)
2. Dependency handling (evaluated 4 patterns)
3. Module boundaries (considered 5 options)
4. Rollback strategy
5. Cost optimization placement
6. Security group design
7. Network topology
8. Disaster recovery approach

**Time investment:**
- Requirements gathering: 30 minutes (observation)
- Verifying feasibility: 1 hour
- Designing architecture: 8 hours (generation!)
- Implementing: 12 hours
- Testing: 4 hours

**The Generation Challenge:**

Each design decision required:
- Understanding Terraform limitations
- AWS networking knowledge
- Security best practices
- Cost considerations
- Team workflow implications
- Future scalability needs

**Verification is still easy:**
```bash
# Testing if it works:
$ terraform plan  # 2 minutes
$ terraform apply # 10 minutes
# Either it works or it doesn't - clear feedback
```

But generating the right design took days of thought.

---

## CI/CD Pipelines

### Case Study 5: Jenkins Pipeline Optimization

**Problem Observation:**
```groovy
// Current pipeline takes 45 minutes
// Stages:
// - Checkout: 2 min
// - Install deps: 8 min
// - Lint: 3 min
// - Test: 25 min (!)
// - Build: 5 min
// - Deploy: 2 min

// Observation: Tests are slow - ✅ Easy to see
```

**Root Cause Analysis (Generation):**
```groovy
// Why are tests slow?

// Hypothesis 1: Too many tests
$ find . -name "*test*" | wc -l
// Result: 2,341 test files
// But is that too many? Need context.

// Hypothesis 2: Tests are slow individually
$ pytest --durations=10
// Result: Top 10 tests take 45 seconds each
// But why?

// Hypothesis 3: No parallelization
// Current: Running serially
// Could run in parallel...

// Hypothesis 4: Unnecessary integration tests
// Analysis shows: 60% of tests spin up full environment
// Many could be unit tests instead

// Hypothesis 5: No test result caching
// Re-running all tests even for documentation changes

// Generation phase: Design solution
// Multiple possible approaches:
```

**Generated Solution 1: Parallel Execution**
```groovy
stage('Test') {
    parallel {
        stage('Unit Tests') {
            steps {
                sh 'pytest tests/unit -n 4'
            }
        }
        stage('Integration Tests') {
            steps {
                sh 'pytest tests/integration'
            }
        }
        stage('E2E Tests') {
            steps {
                sh 'pytest tests/e2e'
            }
        }
    }
}
// Time: Reduces to ~12 minutes
```

**Generated Solution 2: Intelligent Test Selection**
```groovy
stage('Test') {
    steps {
        script {
            // Only run tests affected by changes
            def changed_files = sh(
                script: 'git diff --name-only HEAD HEAD~1',
                returnStdout: true
            ).trim()
            
            def test_files = selectAffectedTests(changed_files)
            
            sh "pytest ${test_files.join(' ')}"
        }
    }
}
// Time: Reduces to ~5 minutes for typical PRs
```

**Generated Solution 3: Caching Strategy**
```groovy
stage('Install Dependencies') {
    steps {
        script {
            def cache_key = sh(
                script: 'sha256sum requirements.txt',
                returnStdout: true
            ).trim()
            
            if (cacheExists(cache_key)) {
                restoreCache(cache_key)
            } else {
                sh 'pip install -r requirements.txt'
                saveCache(cache_key)
            }
        }
    }
}
// Time: Reduces deps from 8 min to 30 seconds
```

**Complexity Analysis:**

Each solution required:
- Understanding Jenkins Pipeline DSL
- Knowledge of testing frameworks
- Git change detection
- Caching mechanisms
- Trade-offs between approaches
- Risk assessment (what if smart selection misses a test?)

**Final integrated solution** combined all three approaches and required:
- 2 days of design
- 3 days of implementation
- 1 day of testing
- But observation of the problem took 5 minutes

---

## Incident Response

### Case Study 6: Production Database Failover

**Incident:** Primary database becomes unresponsive.

**Observation Timeline:**
```bash
# 10:23 AM - Alerts fire
[ALERT] Database connection pool exhausted
[ALERT] API response time > 5000ms
[ALERT] Error rate > 50%

# 10:24 AM - Verification
$ gcloud sql instances describe prod-db
state: RUNNABLE
settings:
  tier: db-n1-standard-16
  
# Database is "running" but...
$ gcloud sql operations list --instance=prod-db --limit 5
[OPERATION] CPU utilization: 100%
[OPERATION] Memory utilization: 98%
[OPERATION] Disk I/O wait: High

# Verification complete: Database is overloaded - ✅ Clear
```

**Time to observe and verify:** 2 minutes

**Generation Phase: What to do?**
```bash
# Decision tree (this is the hard part):

1. Kill long-running queries?
   ├── Pro: Might free up resources
   ├── Con: Might be important transactions
   └── Risk: Medium

2. Scale up database instance?
   ├── Pro: More resources
   ├── Con: Takes 10-15 minutes, requires restart
   └── Risk: Downtime during failover

3. Fail over to read replica?
   ├── Pro: Immediate
   ├── Con: Read replica might be behind
   ├── Risk: Data loss if replica lags
   └── Need to verify replication lag first

4. Enable read-only mode?
   ├── Pro: Reduces write load
   ├── Con: Application functionality limited
   └── Risk: Low, but impacts users

5. Kill application connections and restart?
   ├── Pro: Fresh start
   ├── Con: Doesn't address root cause
   └── Risk: Problem might recur

# Each option requires deep knowledge of:
├── Database replication
├── Application behavior under failure
├── Business impact of each choice
├── Technical feasibility
├── Recovery time objectives
└── Risk tolerance

# 10:27 AM - Decision made after rapid assessment:
# Option 3: Failover to replica (after verifying lag)

$ gcloud sql instances describe prod-db-replica
currentDiskSize: 250GB
replicaConfiguration:
  mysqlReplicaConfiguration:
    replicationLag: "00:00:02"  # Only 2 seconds behind! ✅

# Safe to failover
$ gcloud sql instances promote-replica prod-db-replica

# 10:29 AM - Verify failover success
$ curl -I https://api.hsbc.internal/health
HTTP/1.1 200 OK

# 10:30 AM - Incident mitigated
```

**Total time breakdown:**
- Observation: 2 minutes (alerts + verification)
- Decision generation: 5 minutes (assess options, choose path)
- Execution: 3 minutes (promote replica)
- Total: 10 minutes

**The crucial 5 minutes:**

The generation phase (deciding what to do) required:
- Rapid risk assessment
- Knowledge of system architecture
- Understanding of business priorities
- Technical feasibility analysis
- Confidence in decision-making

**Post-incident: Root cause analysis (more generation):**
```bash
# Why did this happen?
# Hypothesis generation and testing:

1. Traffic spike?
   $ query monitoring for unusual traffic
   # No spike detected

2. Slow query introduced?
   $ analyze recent deployments
   # Deploy 3 hours ago added new reporting query

3. That query the problem?
   $ analyze query execution plan
   # Query doing full table scan on 10M row table!

# Root cause: Unoptimized query in recent deployment

# Solution generation:
├── Immediate: Kill the query
├── Short-term: Add index
└── Long-term: Better query review process
```

**Key Insight:**

Even with perfect monitoring (observation), the generation phase required:
- Experience-based decision trees
- Risk-benefit analysis
- System architecture knowledge
- Business context
- Technical expertise

Verification was fast; generation was where expertise mattered.

---

## Code Review and Learning

### Case Study 7: The Senior Engineer's Code Review

**Scenario:** Junior engineer submits PR for user authentication module.

**Observation (What Senior Engineer Sees - Fast):**
```python
# Junior's code:
class UserAuth:
    def authenticate(self, username, password):
        user = db.query(f"SELECT * FROM users WHERE username='{username}'")
        if user and user.password == password:
            return True
        return False
```

**Senior engineer's observations (immediate pattern recognition):**
1. ❌ SQL injection vulnerability (sees it instantly)
2. ❌ Plaintext password comparison (recognizes immediately)
3. ❌ No rate limiting (pattern recognition)
4. ❌ No logging (best practice check)
5. ❌ No error handling (obvious omission)

**Observation time:** 30 seconds - Senior can *verify* all these issues exist quickl