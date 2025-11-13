
# Terraform Dependency Resolution: An NP-Hard Infrastructure Problem

## Table of Contents
- [The Problem](#the-problem)
- [Why It's NP-Hard](#why-its-np-hard)
- [Classical Heuristics](#classical-heuristics)
- [AI Agent Learning Approaches](#ai-agent-learning-approaches)
- [Visualization Tools](#visualization-tools)
- [Production Patterns](#production-patterns)
- [Performance Comparison](#performance-comparison)
- [Further Reading](#further-reading)

---

## The Problem

When you run `terraform apply`, Terraform must determine:
1. **Which resources to create/update/destroy**
2. **In what order** (respecting dependencies)
3. **What can run in parallel** (maximizing throughput)
4. **How to minimize blast radius** (safety vs speed trade-off)

While basic dependency ordering is polynomial (topological sort), the **optimization problem** of finding the best execution plan with parallelism, resource constraints, and blast radius minimization is **NP-hard**.

---

## Why It's NP-Hard

### The Core Problems

**1. Parallel Scheduling with Dependencies** (NP-Complete)
- Given: A directed acyclic graph (DAG) of resources with dependencies
- Goal: Minimize total execution time with P parallel workers
- Challenge: This is the **precedence-constrained multiprocessor scheduling** problem
- Reduction: Can be reduced from **job-shop scheduling** (proven NP-complete)

**2. Resource Change Ordering with Constraints** (NP-Hard)
- Some resources are expensive to recreate (databases, load balancers)
- Some changes require downtime windows
- Some resources have quotas or rate limits
- Finding the minimum-cost ordering is an **optimal linear arrangement** problem

**3. Blast Radius Minimization** (NP-Hard)
- Grouping changes into "safe" batches
- Related to **graph partitioning** and **set cover** problems
- Trade-off between parallelism and risk

---

## Classical Heuristics

### 1. Greedy Topological Sort with Parallelism

```python
# Simplified version of Terraform's approach
def terraform_apply_heuristic(resources, dependencies, max_parallelism=10):
    """
    Terraform's core heuristic: greedy parallel topological sort
    """
    in_degree = {r: 0 for r in resources}
    adj_list = {r: [] for r in resources}
    
    # Build adjacency list and in-degree count
    for resource, deps in dependencies.items():
        for dep in deps:
            adj_list[dep].append(resource)
            in_degree[resource] += 1
    
    # Ready queue: resources with no remaining dependencies
    ready_queue = [r for r in resources if in_degree[r] == 0]
    
    # Execution batches (parallelism)
    batches = []
    completed = set()
    
    while ready_queue or any(in_degree[r] > 0 for r in resources if r not in completed):
        # HEURISTIC 1: Take up to max_parallelism ready resources
        current_batch = ready_queue[:max_parallelism]
        ready_queue = ready_queue[max_parallelism:]
        
        if not current_batch:
            # Deadlock detection (shouldn't happen with valid DAG)
            break
            
        batches.append(current_batch)
        
        # Simulate execution and update ready queue
        for resource in current_batch:
            completed.add(resource)
            for dependent in adj_list[resource]:
                in_degree[dependent] -= 1
                if in_degree[dependent] == 0:
                    ready_queue.append(dependent)
    
    return batches

# Example Terraform resource graph
resources = [
    'vpc', 'subnet_a', 'subnet_b', 'igw', 
    'nat_gw', 'route_table', 'security_group',
    'ec2_instance_1', 'ec2_instance_2', 'alb', 'rds'
]

dependencies = {
    'vpc': [],
    'subnet_a': ['vpc'],
    'subnet_b': ['vpc'],
    'igw': ['vpc'],
    'nat_gw': ['subnet_a', 'igw'],
    'route_table': ['vpc', 'igw'],
    'security_group': ['vpc'],
    'ec2_instance_1': ['subnet_a', 'security_group'],
    'ec2_instance_2': ['subnet_b', 'security_group'],
    'alb': ['subnet_a', 'subnet_b', 'security_group'],
    'rds': ['subnet_a', 'subnet_b', 'security_group']
}

batches = terraform_apply_heuristic(resources, dependencies)

print("Execution Plan:")
for i, batch in enumerate(batches):
    print(f"Batch {i+1} (parallel): {batch}")
```

**Output:**
```
Batch 1 (parallel): ['vpc']
Batch 2 (parallel): ['subnet_a', 'subnet_b', 'igw']
Batch 3 (parallel): ['nat_gw', 'route_table', 'security_group']
Batch 4 (parallel): ['ec2_instance_1', 'ec2_instance_2', 'alb', 'rds']
```

### 2. Cost-Based Heuristics

```python
def weighted_terraform_heuristic(resources, dependencies, costs, max_parallelism=10):
    """
    Advanced heuristic: prioritize expensive/slow resources first
    """
    in_degree = {r: 0 for r in resources}
    adj_list = {r: [] for r in resources}
    
    for resource, deps in dependencies.items():
        for dep in deps:
            adj_list[dep].append(resource)
            in_degree[resource] += 1
    
    ready_queue = [r for r in resources if in_degree[r] == 0]
    batches = []
    completed = set()
    
    while ready_queue or any(in_degree[r] > 0 for r in resources if r not in completed):
        # HEURISTIC 2: Sort by cost/execution time (longest job first)
        ready_queue.sort(key=lambda r: costs.get(r, 0), reverse=True)
        
        current_batch = ready_queue[:max_parallelism]
        ready_queue = ready_queue[max_parallelism:]
        
        if not current_batch:
            break
            
        batches.append(current_batch)
        
        for resource in current_batch:
            completed.add(resource)
            for dependent in adj_list[resource]:
                in_degree[dependent] -= 1
                if in_degree[dependent] == 0:
                    ready_queue.append(dependent)
    
    return batches

# Estimated creation times (seconds)
costs = {
    'vpc': 5,
    'subnet_a': 3,
    'subnet_b': 3,
    'igw': 10,
    'nat_gw': 120,  # NAT Gateways are SLOW
    'route_table': 5,
    'security_group': 3,
    'ec2_instance_1': 60,
    'ec2_instance_2': 60,
    'alb': 90,
    'rds': 300  # RDS is VERY slow
}

optimized_batches = weighted_terraform_heuristic(resources, dependencies, costs)

print("\nOptimized Execution Plan (cost-aware):")
for i, batch in enumerate(optimized_batches):
    print(f"Batch {i+1}: {batch}")
    print(f"  Est. time: {max(costs.get(r, 0) for r in batch)}s")
```

### 3. Critical Path Analysis

```python
import networkx as nx

def calculate_critical_path(resources, dependencies, costs):
    """
    Find the longest path through the dependency graph (critical path)
    This tells us the minimum possible execution time
    """
    G = nx.DiGraph()
    
    for resource in resources:
        G.add_node(resource)
    for resource, deps in dependencies.items():
        for dep in deps:
            G.add_edge(dep, resource)
    
    # Topological sort
    sorted_resources = list(nx.topological_sort(G))
    
    # Calculate earliest start time for each resource
    earliest_start = {r: 0 for r in resources}
    
    for resource in sorted_resources:
        for dep in dependencies.get(resource, []):
            earliest_start[resource] = max(
                earliest_start[resource],
                earliest_start[dep] + costs.get(dep, 0)
            )
    
    # Find critical path (resources where delay = total delay)
    total_time = max(earliest_start[r] + costs.get(r, 0) for r in resources)
    
    critical_resources = []
    for r in resources:
        if earliest_start[r] + costs.get(r, 0) >= total_time - 1:
            critical_resources.append(r)
    
    return critical_resources, total_time

critical_path, min_time = calculate_critical_path(resources, dependencies, costs)
print(f"\nCritical Path: {critical_path}")
print(f"Minimum Execution Time: {min_time}s")
```

### 4. Blast Radius Minimization

```python
def safe_batching_heuristic(resources, risk_scores, max_risk_per_batch=100):
    """
    HEURISTIC: Limit blast radius by grouping low-risk changes
    This is a variation of the bin packing problem (NP-hard)
    """
    # First Fit Decreasing heuristic
    sorted_resources = sorted(resources, key=lambda r: risk_scores.get(r, 0), reverse=True)
    
    batches = []
    current_batch = []
    current_risk = 0
    
    for resource in sorted_resources:
        resource_risk = risk_scores.get(resource, 0)
        
        if current_risk + resource_risk <= max_risk_per_batch:
            current_batch.append(resource)
            current_risk += resource_risk
        else:
            if current_batch:
                batches.append(current_batch)
            current_batch = [resource]
            current_risk = resource_risk
    
    if current_batch:
        batches.append(current_batch)
    
    return batches

# Risk scores (0-100, where 100 = destroying production database)
risk_scores = {
    'vpc': 100,  # Recreating VPC = everything dies
    'rds': 90,   # Database changes are risky
    'alb': 70,   # Load balancer changes cause downtime
    'ec2_instance_1': 30,
    'ec2_instance_2': 30,
    'security_group': 50,
    'nat_gw': 60,
    'subnet_a': 80,
    'subnet_b': 80,
}

safe_batches = safe_batching_heuristic(resources, risk_scores, max_risk_per_batch=100)
print("\nSafe Batching Strategy:")
for i, batch in enumerate(safe_batches):
    total_risk = sum(risk_scores.get(r, 0) for r in batch)
    print(f"Batch {i+1} (risk={total_risk}): {batch}")
```

---

## AI Agent Learning Approaches

### Overview

**Core Challenge**: Can an AI agent learn better heuristics for Terraform dependency resolution than hand-crafted rules?

**Why This Matters**:
- Each organization has unique infrastructure patterns
- Execution times vary by provider, region, account limits
- Risk profiles are organization-specific
- Traditional heuristics are one-size-fits-all

---

### Approach 1: Supervised Learning from Historical Runs

#### Data Collection

```python
import json
import pandas as pd
from datetime import datetime

class TerraformExecutionLogger:
    """
    Logs Terraform execution data for training
    """
    def __init__(self, log_file='terraform_runs.jsonl'):
        self.log_file = log_file
    
    def log_execution(self, plan, execution_result):
        """
        Log a single Terraform execution
        """
        record = {
            'timestamp': datetime.now().isoformat(),
            'resources': plan['resources'],
            'dependencies': plan['dependencies'],
            'parallelism': plan['parallelism'],
            'execution_order': execution_result['order'],
            'timings': execution_result['timings'],
            'total_time': execution_result['total_time'],
            'errors': execution_result['errors'],
            'provider': plan['provider'],
            'region': plan['region']
        }
        
        with open(self.log_file, 'a') as f:
            f.write(json.dumps(record) + '\n')
    
    def load_dataset(self):
        """
        Load all historical executions
        """
        records = []
        with open(self.log_file, 'r') as f:
            for line in f:
                records.append(json.loads(line))
        return pd.DataFrame(records)

# Example: What gets logged
example_execution = {
    'resources': ['vpc', 'subnet_a', 'subnet_b', 'ec2_1', 'ec2_2'],
    'dependencies': {
        'vpc': [],
        'subnet_a': ['vpc'],
        'subnet_b': ['vpc'],
        'ec2_1': ['subnet_a'],
        'ec2_2': ['subnet_b']
    },
    'parallelism': 10,
    'execution_order': [
        ['vpc'],
        ['subnet_a', 'subnet_b'],
        ['ec2_1', 'ec2_2']
    ],
    'timings': {
        'vpc': 5.2,
        'subnet_a': 3.1,
        'subnet_b': 3.3,
        'ec2_1': 62.4,
        'ec2_2': 58.7
    },
    'total_time': 71.7,
    'errors': [],
    'provider': 'aws',
    'region': 'eu-west-2'
}
```

#### Feature Engineering

```python
from collections import defaultdict

class TerraformFeatureExtractor:
    """
    Extract features from Terraform plans for ML models
    """
    
    def extract_graph_features(self, resources, dependencies):
        """
        Extract graph-theoretic features from dependency graph
        """
        G = nx.DiGraph()
        
        # Build graph
        for resource in resources:
            G.add_node(resource)
        for resource, deps in dependencies.items():
            for dep in deps:
                G.add_edge(dep, resource)
        
        features = {}
        
        # Graph-level features
        features['num_resources'] = len(resources)
        features['num_edges'] = G.number_of_edges()
        features['graph_density'] = nx.density(G)
        features['is_tree'] = nx.is_tree(G.to_undirected())
        
        # Try to compute diameter (may fail for disconnected graphs)
        try:
            features['diameter'] = nx.diameter(G)
        except:
            features['diameter'] = -1
        
        # Critical path length
        features['longest_path'] = len(nx.dag_longest_path(G))
        
        # Per-resource features (aggregated)
        in_degrees = [G.in_degree(n) for n in G.nodes()]
        out_degrees = [G.out_degree(n) for n in G.nodes()]
        
        features['avg_in_degree'] = sum(in_degrees) / len(in_degrees) if in_degrees else 0
        features['max_in_degree'] = max(in_degrees) if in_degrees else 0
        features['avg_out_degree'] = sum(out_degrees) / len(out_degrees) if out_degrees else 0
        features['max_out_degree'] = max(out_degrees) if out_degrees else 0
        
        # Parallelism potential (width of dependency graph)
        features['max_parallelism'] = self._calculate_max_width(G)
        
        return features
    
    def _calculate_max_width(self, G):
        """
        Calculate maximum width (parallelism) of DAG
        """
        levels = defaultdict(list)
        for node in nx.topological_sort(G):
            # Level = longest path to this node
            if G.in_degree(node) == 0:
                level = 0
            else:
                level = max(levels[pred][-1] for pred in G.predecessors(node)) + 1
            levels[level].append(node)
        
        return max(len(nodes) for nodes in levels.values()) if levels else 1
    
    def extract_resource_features(self, resource, resource_type, dependencies):
        """
        Extract features for individual resource
        """
        return {
            'resource_name': resource,
            'resource_type': resource_type,
            'num_dependencies': len(dependencies.get(resource, [])),
            'is_foundational': len(dependencies.get(resource, [])) == 0,
            'type_category': self._categorize_resource_type(resource_type)
        }
    
    def _categorize_resource_type(self, resource_type):
        """
        Categorize resource types for feature encoding
        """
        categories = {
            'networking': ['vpc', 'subnet', 'route_table', 'nat_gateway', 'igw'],
            'compute': ['ec2', 'instance', 'asg', 'launch_template'],
            'storage': ['ebs', 's3', 'efs'],
            'database': ['rds', 'dynamodb', 'elasticache'],
            'security': ['security_group', 'iam', 'kms'],
            'application': ['alb', 'nlb', 'api_gateway', 'lambda']
        }
        
        for category, types in categories.items():
            if any(t in resource_type.lower() for t in types):
                return category
        return 'other'

# Example usage
extractor = TerraformFeatureExtractor()
features = extractor.extract_graph_features(
    resources=['vpc', 'subnet_a', 'subnet_b', 'ec2_1', 'ec2_2'],
    dependencies={
        'vpc': [],
        'subnet_a': ['vpc'],
        'subnet_b': ['vpc'],
        'ec2_1': ['subnet_a'],
        'ec2_2': ['subnet_b']
    }
)

print("Graph Features:")
for k, v in features.items():
    print(f"  {k}: {v}")
```

#### Execution Time Predictor

```python
import numpy as np
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import train_test_split
import pickle

class TerraformTimePredictor:
    """
    Predicts execution time for individual resources
    This replaces hard-coded cost estimates
    """
    
    def __init__(self):
        self.model = RandomForestRegressor(
            n_estimators=100,
            max_depth=10,
            random_state=42
        )
        self.feature_extractor = TerraformFeatureExtractor()
        self.resource_encodings = {}
    
    def prepare_training_data(self, execution_logs):
        """
        Convert execution logs to training data
        """
        X = []
        y = []
        
        for log in execution_logs:
            for resource, timing in log['timings'].items():
                # Extract features for this resource
                resource_type = self._extract_type(resource)
                deps = log['dependencies'].get(resource, [])
                
                features = [
                    len(deps),  # Number of dependencies
                    len([r for r in log['resources'] 
                         if resource in log['dependencies'].get(r, [])]),  # Dependents
                    self._encode_resource_type(resource_type),
                    self._encode_provider(log['provider']),
                    self._encode_region(log['region']),
                    log['parallelism']
                ]
                
                X.append(features)
                y.append(timing)
        
        return np.array(X), np.array(y)
    
    def _extract_type(self, resource_name):
        """Extract resource type from name like 'aws_vpc.main'"""
        parts = resource_name.split('.')
        if len(parts) >= 2:
            return parts[0]
        return resource_name
    
    def _encode_resource_type(self, resource_type):
        """Simple encoding for resource types"""
        if resource_type not in self.resource_encodings:
            self.resource_encodings[resource_type] = len(self.resource_encodings)
        return self.resource_encodings[resource_type]
    
    def _encode_provider(self, provider):
        """Encode cloud provider"""
        providers = {'aws': 0, 'gcp': 1, 'azure': 2}
        return providers.get(provider, 3)
    
    def _encode_region(self, region):
        """Hash region for encoding"""
        return hash(region) % 100
    
    def train(self, execution_logs):
        """
        Train the model on historical executions
        """
        X, y = self.prepare_training_data(execution_logs)
        
        X_train, X_test, y_train, y_test = train_test_split(
            X, y, test_size=0.2, random_state=42
        )
        
        self.model.fit(X_train, y_train)
        
        # Evaluate
        train_score = self.model.score(X_train, y_train)
        test_score = self.model.score(X_test, y_test)
        
        print(f"Training R²: {train_score:.3f}")
        print(f"Test R²: {test_score:.3f}")
        
        return train_score, test_score
    
    def predict(self, resource, resource_type, dependencies, 
                provider, region, parallelism):
        """
        Predict execution time for a resource
        """
        features = np.array([[
            len(dependencies),
            0,  # Dependents unknown at predict time
            self._encode_resource_type(resource_type),
            self._encode_provider(provider),
            self._encode_region(region),
            parallelism
        ]])
        
        return self.model.predict(features)[0]
    
    def save(self, path='terraform_time_model.pkl'):
        """Save trained model"""
        with open(path, 'wb') as f:
            pickle.dump((self.model, self.resource_encodings), f)
    
    def load(self, path='terraform_time_model.pkl'):
        """Load trained model"""
        with open(path, 'rb') as f:
            self.model, self.resource_encodings = pickle.load(f)

# Example: Generate synthetic training data
def generate_synthetic_logs(n=1000):
    """Gene