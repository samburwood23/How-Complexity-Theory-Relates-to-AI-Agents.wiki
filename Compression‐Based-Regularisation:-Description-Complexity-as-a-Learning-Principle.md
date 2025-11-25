# Compression-Based Regularisation: Description Complexity as a Learning Principle

This page provides a deep dive into using **description complexity** (rooted in Kolmogorov complexity and Minimum Description Length) as a regularisation principle for machine learning and agent design.

---

## The Core Intuition

Regularisation in machine learning serves to prevent overfitting—learning the noise in training data rather than the underlying pattern. The compression perspective offers a principled foundation for this:

> **A model that compresses the data well has captured genuine structure; a model that merely memorises has captured nothing.**

This intuition connects to several deep ideas:
- **Occam's Razor**: Prefer simpler explanations
- **Kolmogorov Complexity**: The shortest program generating data measures its true complexity
- **Minimum Description Length**: The best model minimises total description length
- **Generalisation**: Compressed representations transfer to unseen data

---

## Theoretical Foundations

### Kolmogorov Complexity and Learning

Recall that the Kolmogorov complexity K(x) of a string x is the length of the shortest program that outputs x on a universal Turing machine. While K(x) is uncomputable, it provides the theoretical ideal:

> The "true" complexity of data is the length of its minimal description.

For learning, this suggests: **the best model is the shortest program that generates the observed data**.

But we face two problems:
1. K(x) is uncomputable
2. We want models that generalise, not just reproduce training data

### Minimum Description Length (MDL)

MDL, developed by Jorma Rissanen, operationalises Kolmogorov complexity for statistical inference:

```
MDL Principle: Select the hypothesis H that minimises:
    L(H) + L(D|H)

Where:
    L(H)   = description length of the hypothesis/model
    L(D|H) = description length of data D given hypothesis H
```

This decomposes into:
- **Model complexity**: How many bits to specify the model?
- **Data fit**: How many bits to encode the data using the model?

The trade-off is explicit: a complex model (high L(H)) might fit data perfectly (low L(D|H)), but simpler models that fit reasonably well are preferred.

### Two-Part vs One-Part Codes

**Two-part MDL** (crude MDL):
- First transmit the model, then transmit data encoded using the model
- Requires explicit model class enumeration
- Simpler to implement but theoretically less elegant

**One-part MDL** (refined/prequential MDL):
- Use a universal code that doesn't require separating model from data
- Based on predictive distributions
- Closer to the Kolmogorov ideal

For practical regularisation, two-part MDL provides the clearer implementation path.

### The Bits-Back Argument

A beautiful result connecting compression and learning:

> If you can predict well, you can compress well (and vice versa).

Specifically, if a model assigns probability p to an outcome, that outcome can be encoded in -log₂(p) bits. A model with low cross-entropy loss is implicitly a good compressor.

This means:
- **Cross-entropy loss ≈ compression rate**
- **Minimising loss ≈ maximising compression**
- **Regularisation ≈ constraining the compressor**

---

## MDL as a Regularisation Framework

### The MDL Objective

For a parametric model with parameters θ:

```
MDL(θ) = L(θ) + L(D|θ)
       ≈ (description length of parameters) + (negative log-likelihood)
```

This is structurally identical to regularised empirical risk minimisation:

```
Loss(θ) = R(θ) + L(D|θ)
        = (regularisation term) + (data fit term)
```

**Key insight**: Standard regularisation terms can be interpreted as implicit description length penalties.

### Mapping Standard Regularisers to Description Length

| Regulariser | Form | MDL Interpretation |
|-------------|------|-------------------|
| L2 (Ridge) | λ‖θ‖² | Gaussian prior on parameters; bits ∝ squared magnitude |
| L1 (Lasso) | λ‖θ‖₁ | Laplace prior; encourages sparsity (fewer non-zero params to encode) |
| Elastic Net | λ₁‖θ‖₁ + λ₂‖θ‖² | Mixed prior; sparse but bounded |
| Dropout | Stochastic zeroing | Implicit ensemble; compressed representation must be robust |
| Weight decay | Gradual shrinkage | Continuous pressure toward simpler (smaller) parameters |
| Early stopping | Limit training iterations | Implicit complexity bound via optimisation trajectory |

### L1 Regularisation: Sparsity as Compression

L1 regularisation has a particularly clean compression interpretation:

**Sparse models are shorter to describe.**

If a model has n parameters but only k are non-zero (k << n):
- Naïve encoding: n × (bits per parameter)
- Sparse encoding: k × (bits per parameter) + overhead for positions

The L1 penalty directly encourages this sparsity, reducing effective description length.

**Connection to feature selection**: A sparse model implicitly selects which features matter, compressing the hypothesis by eliminating irrelevant dimensions.

### L2 Regularisation: Precision as Description Length

L2 regularisation penalises large parameter magnitudes. The MDL interpretation:

**Parameters with smaller magnitude require fewer bits to specify at fixed precision.**

If we encode parameters with finite precision:
- Large values need more bits (larger dynamic range)
- Small values cluster near zero, can be encoded more cheaply
- Very small values might as well be zero (quantisation)

L2 thus implicitly bounds the precision required to specify the model.

---

## Explicit Compression-Based Regularisation

Moving beyond the implicit connections, we can design regularisers that **directly measure or approximate description length**.

### 1. Parameter Quantisation

Instead of continuous parameters, constrain to discrete values:

```python
# Quantise weights to k bits
def quantise(weights, bits=8):
    levels = 2 ** bits
    min_val, max_val = weights.min(), weights.max()
    scale = (max_val - min_val) / (levels - 1)
    quantised = torch.round((weights - min_val) / scale)
    return quantised * scale + min_val
```

**Description length**: Each parameter needs exactly `bits` to encode.

**Regularisation effect**: Forces the model to work with limited precision, preventing overfitting to noise (which requires precise parameter tuning).

**Quantisation-aware training**: Train with quantisation in the forward pass, straight-through estimator for gradients.

### 2. Weight Sharing / Clustering

Reduce description length by constraining parameters to share values:

```python
# Cluster weights into k centroids
def weight_clustering(weights, k=16):
    flat = weights.flatten()
    centroids, assignments = kmeans(flat, k)
    return centroids[assignments].reshape(weights.shape)
```

**Description length**: 
- k centroid values (k × full precision)
- n assignments (n × log₂(k) bits)

For k << 2^(precision), this is much shorter than n × precision.

**Deep Compression** (Han et al., 2015) used this to achieve 35-49× compression on AlexNet/VGG with minimal accuracy loss.

### 3. Pruning as Description Length Minimisation

Pruning removes parameters entirely:

```python
def magnitude_pruning(weights, threshold):
    mask = torch.abs(weights) > threshold
    return weights * mask, mask
```

**Description length**: Only non-zero weights need encoding, plus a sparse index structure.

**Lottery Ticket Hypothesis**: The observation that sparse subnetworks can match dense network performance suggests that the "true" model complexity is much lower than the dense parameterisation implies.

### 4. Neural Network Compression Metrics

Direct compression of network weights as a regularisation signal:

```python
import zlib

def compression_ratio(weights):
    """Measure how compressible the weight tensor is."""
    weight_bytes = weights.numpy().tobytes()
    compressed = zlib.compress(weight_bytes)
    return len(compressed) / len(weight_bytes)

def compression_regulariser(model, lambda_c):
    """Add compression-based penalty to loss."""
    total_compression_loss = 0
    for param in model.parameters():
        ratio = compression_ratio(param.detach())
        total_compression_loss += ratio
    return lambda_c * total_compression_loss
```

**Interpretation**: Weights that compress well (low ratio) have structure; random/overfit weights don't compress.

**Caveat**: This is expensive to compute and not differentiable. Use as a monitoring metric or periodic regularisation signal rather than per-batch.

### 5. Entropy-Based Regularisation

Regularise the entropy of weight distributions:

```python
def weight_entropy(weights, bins=256):
    """Estimate entropy of weight distribution."""
    hist = torch.histc(weights.flatten(), bins=bins)
    probs = hist / hist.sum()
    probs = probs[probs > 0]  # Avoid log(0)
    entropy = -(probs * torch.log2(probs)).sum()
    return entropy

def entropy_regulariser(model, lambda_e):
    """Penalise high-entropy (random-looking) weight distributions."""
    total_entropy = 0
    for param in model.parameters():
        total_entropy += weight_entropy(param)
    return lambda_e * total_entropy
```

**Interpretation**: Low-entropy distributions are more compressible. Structured weights (e.g., many near zero, some at specific values) have low entropy.

---

## Architecture-Level Compression

Beyond parameter-level regularisation, we can apply compression principles to architecture selection.

### Neural Architecture Search with MDL

Traditional NAS optimises for accuracy. MDL-inspired NAS optimises:

```
NAS_MDL(A) = L(A) + L(θ*|A) + L(D|A,θ*)

Where:
    A = architecture (graph structure, layer types, etc.)
    θ* = optimal parameters for architecture A
    L(A) = bits to describe the architecture
    L(θ*|A) = bits to describe parameters given architecture
    L(D|A,θ*) = data fit (cross-entropy loss)
```

**Architecture description length** might include:
- Number of layers
- Layer types (from a codebook)
- Connectivity pattern (skip connections, etc.)
- Hyperparameters (kernel sizes, channels, etc.)

This naturally penalises overly complex architectures.

### Knowledge Distillation as Compression

Knowledge distillation trains a smaller "student" model to mimic a larger "teacher":

```
Distillation_Loss = α × CE(student, hard_labels) + (1-α) × KL(student, teacher_soft)
```

**MDL interpretation**: The student is a compressed representation of the teacher's knowledge. If the student achieves similar performance with fewer parameters, the teacher's knowledge was "compressible."

**Implication**: Successful distillation suggests the original model was over-parameterised—its true description complexity was lower than its parameter count implied.

### Network Morphisms and Complexity

Network morphisms transform architectures while preserving function:
- Net2WiderNet: Add neurons without changing function
- Net2DeeperNet: Add layers (identity initialisation)

These show that **architecture size ≠ functional complexity**. A wider/deeper network might compute the same function as a smaller one.

**MDL perspective**: The functionally-equivalent smaller network has lower description length and should be preferred.

---

## Compression-Based Regularisation for Agents

Applying these principles to reinforcement learning and agent design.

### Policy Compression

An agent's policy π: S → A can be regularised via description complexity:

```python
def policy_compression_loss(policy_network, lambda_p):
    """Regularise policy toward compressibility."""
    
    # Option 1: Parameter-based (as above)
    param_complexity = sum(
        compression_ratio(p) for p in policy_network.parameters()
    )
    
    # Option 2: Behavioural compression
    # Sample state-action pairs and measure compressibility
    states = sample_states(environment)
    actions = policy_network(states)
    behaviour_bytes = torch.cat([states, actions], dim=-1).numpy().tobytes()
    behaviour_complexity = len(zlib.compress(behaviour_bytes)) / len(behaviour_bytes)
    
    return lambda_p * (param_complexity + behaviour_complexity)
```

**Rationale**: A policy that maps similar states to similar actions (smooth, structured) is more compressible than a chaotic policy. This smoothness often correlates with generalisation.

### State Representation Compression

For agents learning state representations:

```
InfoBottleneck_Loss = I(Z; Y) - β × I(Z; X)

Where:
    X = raw observations
    Z = learned representation
    Y = target (reward, next state, etc.)
    I(·;·) = mutual information
```

This is the **Information Bottleneck** principle: maximise information about the target while minimising information about the input.

**Compression interpretation**: Z is a compressed representation of X that preserves task-relevant information. β controls the compression rate.

### Minimum Description Length for Model-Based RL

In model-based RL, the agent learns a world model. MDL applies directly:

```
MDL_WorldModel = L(model) + L(transitions | model)
```

**Trade-off**:
- Simple model (low L(model)): might not capture environment dynamics
- Complex model (high L(model)): might overfit to observed transitions

**Practical implementation**:
```python
def world_model_mdl_loss(model, transitions, lambda_m):
    # Prediction loss (data fit)
    pred_loss = model.prediction_error(transitions)
    
    # Model complexity (description length proxy)
    model_complexity = sum(
        p.numel() * torch.log2(1 + torch.abs(p).mean())
        for p in model.parameters()
    )
    
    return pred_loss + lambda_m * model_complexity
```

### Hierarchical Policies and Description Length

Hierarchical RL decomposes policies:
- High-level: selects subgoals/options
- Low-level: executes primitives to achieve subgoals

**Compression benefit**: If the environment has hierarchical structure, a hierarchical policy has lower description length:

```
L(flat_policy) = L(full mapping from states to actions)
L(hierarchical) = L(high_level) + L(low_level) + L(interface)
```

For structured environments: L(hierarchical) << L(flat_policy)

This provides a principled reason to prefer hierarchical architectures in complex domains.

---

## Practical Implementation Strategies

### Strategy 1: Compression Monitoring

Even without direct regularisation, monitor compression metrics during training:

```python
class CompressionMonitor:
    def __init__(self, model):
        self.model = model
        self.history = []
    
    def compute_metrics(self):
        metrics = {}
        
        total_params = 0
        total_nonzero = 0
        total_compressed_size = 0
        total_raw_size = 0
        
        for name, param in self.model.named_parameters():
            data = param.detach().cpu().numpy()
            raw_bytes = data.tobytes()
            compressed_bytes = zlib.compress(raw_bytes)
            
            total_params += data.size
            total_nonzero += np.count_nonzero(data)
            total_raw_size += len(raw_bytes)
            total_compressed_size += len(compressed_bytes)
        
        metrics['sparsity'] = 1 - (total_nonzero / total_params)
        metrics['compression_ratio'] = total_compressed_size / total_raw_size
        metrics['effective_bits_per_param'] = (total_compressed_size * 8) / total_params
        
        self.history.append(metrics)
        return metrics
```

**Interpretation**:
- Decreasing compression ratio during training → model finding structure
- Increasing compression ratio → possible overfitting (weights becoming random-looking)
- Sparsity trends reveal implicit regularisation effects

### Strategy 2: Lottery Ticket-Style Iterative Pruning

Combine training with progressive compression:

```python
def iterative_magnitude_pruning(model, train_fn, prune_percent=20, iterations=5):
    """Train, prune, retrain cycle."""
    
    for i in range(iterations):
        # Train to convergence
        train_fn(model)
        
        # Compute threshold for pruning
        all_weights = torch.cat([p.flatten() for p in model.parameters()])
        threshold = torch.quantile(torch.abs(all_weights), prune_percent / 100)
        
        # Create and apply mask
        masks = {}
        for name, param in model.named_parameters():
            mask = torch.abs(param) > threshold
            masks[name] = mask
            param.data *= mask
        
        # Reset surviving weights (lottery ticket)
        # Or continue from current values (gradual pruning)
        
        print(f"Iteration {i+1}: {(all_weights.abs() > threshold).float().mean():.2%} weights remaining")
    
    return model, masks
```

### Strategy 3: Differentiable Compression Proxies

For end-to-end training, use differentiable proxies:

```python
class DifferentiableCompressionLoss(nn.Module):
    """Differentiable proxy for compression-based regularisation."""
    
    def __init__(self, temperature=1.0):
        super().__init__()
        self.temperature = temperature
    
    def forward(self, weights):
        # Proxy 1: Soft sparsity (approximate L0)
        # Sigmoid of absolute value → soft count of "significant" weights
        soft_count = torch.sigmoid(
            (torch.abs(weights) - 0.01) / self.temperature
        ).sum()
        
        # Proxy 2: Weight distribution entropy
        # Use softmax over binned weights as probability distribution
        hist = torch.histc(weights.flatten(), bins=64, min=-2, max=2)
        probs = F.softmax(hist / self.temperature, dim=0)
        entropy = -(probs * torch.log(probs + 1e-10)).sum()
        
        # Proxy 3: Local smoothness (neighbouring weights should be similar)
        if weights.dim() >= 2:
            smoothness = F.mse_loss(weights[:-1], weights[1:])
        else:
            smoothness = torch.tensor(0.0)
        
        return soft_count + entropy - smoothness  # Minimise count/entropy, maximise smoothness
```

### Strategy 4: Two-Stage Training

Separate structure learning from parameter optimisation:

```
Stage 1: Train with strong compression regularisation
    - Discover minimal sufficient architecture
    - Identify important features/connections
    - Accept some accuracy loss

Stage 2: Fine-tune with reduced regularisation  
    - Fix architecture/sparsity pattern
    - Optimise remaining parameters for accuracy
    - Recover performance within compressed structure
```

This mirrors MDL's two-part code: first describe the model (Stage 1), then encode data given model (Stage 2).

---

## Connections to Other Frameworks

### Bayesian Model Selection

MDL and Bayesian model selection are closely related:

```
MDL: minimise L(H) + L(D|H)
Bayesian: maximise P(H|D) ∝ P(D|H) × P(H)
```

Taking negative logs:

```
-log P(H|D) = -log P(D|H) - log P(H) + const
            = L(D|H) + L(H) + const
```

**MDL ≈ MAP estimation** with description length as the prior.

**Implication**: Compression-based regularisation is implicitly Bayesian, with the "prior" favouring shorter descriptions.

### PAC-Bayes and Generalisation Bounds

PAC-Bayes bounds relate generalisation to the "distance" between learned and prior distributions:

```
Generalisation_Gap ≤ sqrt(KL(posterior || prior) / n)
```

If the prior favours simple/compressible models, KL divergence measures "complexity above baseline."

**Connection**: Compression regularisation keeps the model close to the "simple" prior, bounding generalisation gap.

### Rate-Distortion Theory

From information theory, rate-distortion characterises the trade-off:

```
R(D) = minimum bits to encode X with distortion ≤ D
```

For learning:
- X = data
- Encoding = model
- Distortion = prediction error

**Insight**: There's a fundamental trade-off curve between model complexity (rate) and accuracy (distortion). Regularisation navigates this curve.

---

## Case Study: Compressing a Reinforcement Learning Agent

Consider training an agent for a navigation task:

### Setup

```python
# Environment: GridWorld navigation
# State: (x, y, goal_x, goal_y)
