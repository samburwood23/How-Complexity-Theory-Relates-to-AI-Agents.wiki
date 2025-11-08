# Key Readings

Curated resources organized by topic area.

## Table of Contents
- [Complexity Theory Foundations](#complexity-theory-foundations)
- [P vs NP Problem](#p-vs-np-problem)
- [Quantum Computing](#quantum-computing)
- [Agentic AI and LLMs](#agentic-ai-and-llms)
- [Stateful vs Stateless Systems](#stateful-vs-stateless-systems)
- [Philosophy of Observation](#philosophy-of-observation)
- [Practical Engineering](#practical-engineering)

---

## Complexity Theory Foundations

### Essential Texts

**📘 "Computational Complexity: A Modern Approach"**  
*Sanjeev Arora & Boaz Barak*  
- The definitive textbook on complexity theory
- Chapters 1-3 for P, NP fundamentals
- Chapter 10 for quantum computing complexity
- [Free draft available](https://theory.cs.princeton.edu/complexity/)

**📘 "Introduction to the Theory of Computation"**  
*Michael Sipser (3rd Edition)*  
- More accessible introduction
- Chapter 7: Time Complexity (P and NP)
- Chapter 10: Advanced Topics in Complexity Theory

### Key Papers

**"The Complexity of Theorem-Proving Procedures"** (1971)  
*Stephen Cook*  
- Original paper proving SAT is NP-complete
- Foundation for understanding NP-completeness
- [ACM Link](https://dl.acm.org/doi/10.1145/800157.805047)

**"Reducibility Among Combinatorial Problems"** (1972)  
*Richard Karp*  
- Identifies 21 NP-complete problems
- Shows practical importance of P vs NP
- Classic reduction techniques

---

## P vs NP Problem

### Survey Papers

**"The Status of the P versus NP Problem"** (2009)  
*Lance Fortnow*  
- Accessible overview for technically-minded readers
- Historical context and current approaches
- [PDF available](https://cacm.acm.org/magazines/2009/9/38904-the-status-of-the-p-versus-np-problem/)

**"The P=NP Question and Gödel's Lost Letter"** (Blog)  
*Dick Lipton & Ken Regan*  
- Ongoing discussion of P vs NP developments
- Accessible explanations of technical concepts
- [Gödel's Lost Letter](https://rjlipton.wordpress.com/)

### Philosophical Perspectives

**"Is P Versus NP Formally Independent?"** (2003)  
*Scott Aaronson*  
- Explores whether P≠NP might be unprovable
- Connections to logic and metamathematics
- [arXiv:cs/0305038](https://arxiv.org/abs/cs/0305038)

---

## Quantum Computing

### Introductory Resources

**📘 "Quantum Computing for Computer Scientists"**  
*Noson Yanofsky & Mirco Mannucci*  
- Designed for CS background, not physics
- Strong on complexity theory connections
- Practical algorithms (Shor's, Grover's)

**"Quantum Computing Since Democritus"**  
*Scott Aaronson*  
- Based on popular lecture series
- Highly readable, philosophically engaging
- [Course notes available](https://www.scottaaronson.com/democritus/)

### BQP and Complexity

**"Quantum Complexity Theory"** (2008)  
*John Watrous*  
- Comprehensive survey of quantum complexity classes
- Relationship between BQP, P, and NP
- [arXiv:0804.3401](https://arxiv.org/abs/0804.3401)

**"BQP and the Polynomial Hierarchy"** (2009)  
*Scott Aaronson*  
- Shows BQP doesn't contain all of NP
- Important for understanding quantum limitations
- [arXiv:0910.4698](https://arxiv.org/abs/0910.4698)

### Quantum Algorithms

**"Quantum Computation and Quantum Information"**  
*Nielsen & Chuang*  
- The "bible" of quantum computing
- Chapter 6: Quantum algorithms (Shor's, Grover's)
- Dense but authoritative

**"Shor's Algorithm"** - Original Paper (1997)  
*Peter Shor*  
- Polynomial-time quantum factoring
- Why it threatens RSA encryption
- [SIAM J. Computing](https://epubs.siam.org/doi/10.1137/S0097539795293172)

---

## Agentic AI and LLMs

### Transformer Architecture

**"Attention Is All You Need"** (2017)  
*Vaswani et al.*  
- Original transformer paper
- Foundation for modern LLMs
- [arXiv:1706.03762](https://arxiv.org/abs/1706.03762)

**"Language Models are Few-Shot Learners"** (2020)  
*Brown et al. (GPT-3 Paper)*  
- Demonstrates in-context learning
- Emergence of capabilities with scale
- [arXiv:2005.14165](https://arxiv.org/abs/2005.14165)

### Agentic Systems

**"ReAct: Synergizing Reasoning and Acting in Language Models"** (2023)  
*Yao et al.*  
- Interleaving reasoning and action
- Foundation for agentic behavior
- [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)

**"Reflexion: Language Agents with Verbal Reinforcement Learning"** (2023)  
*Shinn et al.*  
- Self-reflection and learning from failures
- Iterative improvement through experience
- [arXiv:2303.11366](https://arxiv.org/abs/2303.11366)

**"The Landscape of Emerging AI Agent Architectures"** (2024)  
*Anthropic Research*  
- Survey of agentic patterns
- State management approaches
- Memory and context handling

### Tool Use and Planning

**"Toolformer: Language Models Can Teach Themselves to Use Tools"** (2023)  
*Schick et al.*  
- Self-supervised learning of tool use
- Implications for agentic capabilities
- [arXiv:2302.04761](https://arxiv.org/abs/2302.04761)

**"Chain-of-Thought Prompting Elicits Reasoning"** (2022)  
*Wei et al.*  
- Breaking down complex reasoning
- Explicit reasoning traces
- [arXiv:2201.11903](https://arxiv.org/abs/2201.11903)

---

## Stateful vs Stateless Systems

### Distributed Systems Fundamentals

**📘 "Designing Data-Intensive Applications"**  
*Martin Kleppmann*  
- Chapter 7: Transactions (state management)
- Chapter 8: Distributed Systems Trouble
- Chapter 9: Consistency and Consensus
- Essential reading for understanding state in practice

**"Time, Clocks, and the Ordering of Events"** (1978)  
*Leslie Lamport*  
- Foundational paper on distributed state
- Logical clocks and causality
- [ACM Classic](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)

### State Management Patterns

**"Session State: Strategies and Best Practices"**  
*Microsoft Architecture Center*  
- Practical patterns for stateful services
- Trade-offs between approaches
- [Azure Documentation](https://learn.microsoft.com/en-us/azure/architecture/)

**"Stateful vs Stateless Architecture"**  
*AWS Well-Architected Framework*  
- Cloud-native perspective on state
- Scalability implications
- [AWS Docs](https://aws.amazon.com/architecture/well-architected/)

### Memory and Context in AI

**"Augmented Language Models: a Survey"** (2023)  
*Mialon et al.*  
- How LLMs use external memory
- Retrieval-augmented generation
- State persistence approaches
- [arXiv:2302.07842](https://arxiv.org/abs/2302.07842)

**"MemGPT: Towards LLMs as Operating Systems"** (2023)  
*Packer et al.*  
- Hierarchical memory management for LLMs
- OS-inspired approach to context
- Virtual context windows
- [arXiv:2310.08560](https://arxiv.org/abs/2310.08560)

---

## Philosophy of Observation

### Quantum Measurement Problem

**"The Quantum Measurement Problem"**  
*Stanford Encyclopedia of Philosophy*  
- Philosophical foundations
- Interpretations of measurement
- [SEP Article](https://plato.stanford.edu/entries/qt-measurement/)

**"Quantum Theory and Measurement"** (1983)  
*Wheeler & Zurek (Editors)*  
- Classic collection of papers
- Historical development of measurement theory

### Observer Effects in Computation

**"On Computable Numbers"** (1936)  
*Alan Turing*  
- Foundational paper on computation
- Halting problem and limits of observation
- [Original paper scan](https://www.cs.virginia.edu/~robins/Turing_Paper_1936.pdf)

**"Computing Machinery and Intelligence"** (1950)  
*Alan Turing*  
- The Turing Test
- Observation vs understanding
- [Oxford Academic](https://academic.oup.com/mind/article/LIX/236/433/986238)

---

## Practical Engineering

### Infrastructure as Code

**📘 "Terraform: Up & Running"** (3rd Edition)  
*Yevgeniy Brikman*  
- State management in IaC
- Module design patterns
- Real-world complexity handling

**"HashiCorp Vault Architecture Patterns"**  
*HashiCorp Documentation*  
- Secret state management
- High availability and consistency
- [Vault Learn](https://learn.hashicorp.com/vault)

### DevOps and SRE

**📘 "Site Reliability Engineering"**  
*Google SRE Team*  
- Chapter 4: Service Level Objectives
- Chapter 15: Postmortem Culture (observation → learning)
- [Free online](https://sre.google/books/)

**"The Phoenix Project"**  
*Gene Kim, Kevin Behr, George Spafford*  
- DevOps through narrative
- Observation and continuous improvement
- Theory of Constraints in IT

### CI/CD and Automation

**"Continuous Delivery: Reliable Software Releases"**  
*Jez Humble & David Farley*  
- Deployment pipelines
- Automated verification
- State management in CD

---

## Research Frontiers

### Active Areas

**Quantum Machine Learning**  
- Can quantum advantages apply to learning problems?
- Papers: [arXiv quant-ph](https://arxiv.org/list/quant-ph/recent)

**Complexity of Learning**  
- PAC learning and sample complexity
- Connections to P vs NP
- See: "Computational Learning Theory" (Kearns & Vazirani)

**AI Safety and Alignment**  
- Verification vs generation in AI systems
- [Anthropic Research](https://www.anthropic.com/research)
- [AI Alignment Forum](https://www.alignmentforum.org/)

---

## Recommended Reading Paths

### Path 1: Theory-First
1. Sipser (Intro to Theory of Computation)
2. Arora & Barak (Computational Complexity)
3. Watrous (Quantum Complexity Theory)
4. Current AI papers on agentic systems

### Path 2: Practice-First  
1. Kleppmann (Designing Data-Intensive Applications)
2. Google SRE Book
3. Fortnow (Status of P vs NP)
4. Aaronson (Quantum Computing Since Democritus)

### Path 3: AI-Focused
1. "Attention Is All You Need" (Transformers)
2. "Language Models are Few-Shot Learners" (GPT-3)
3. "ReAct" and "Reflexion" (Agentic AI)
4. "MemGPT" and "Augmented Language Models" (Memory)
5. Complexity theory for foundations

---

## Staying Current

**Blogs to Follow:**
- [Scott Aaronson's Blog](https://scottaaronson.blog/)
- [Shtetl-Optimized](https://scottaaronson.blog/) - Quantum + Complexity
- [Gödel's Lost Letter](https://rjlipton.wordpress.com/) - P vs NP updates
- [Anthropic Research Updates](https://www.anthropic.com/research)

**ArXiv Sections:**
- cs.CC (Computational Complexity)
- quant-ph (Quantum Physics)
- cs.AI (Artificial Intelligence)
- cs.LG (Machine Learning)

**Conferences:**
- STOC/FOCS (Theory of Computing)
- QIP (Quantum Information Processing)
- NeurIPS/ICML (Machine Learning)

---

*Last updated: 2025-11-08*
*Suggestions? Open an issue or submit a PR.*