# Skills Transferability Guide

## The Core Principle

Hiring managers know that specific tools change, but fundamental skills transfer. Someone who has built production systems on AWS can learn GCP. Someone who mastered React can work with Vue.

**The skill matters more than the brand.**

When reviewing resumes, identify the underlying capability, not just the specific technology.

## High Transferability Categories

### Cloud Platforms

| Your Experience | Transfers To | Why |
|-----------------|--------------|-----|
| AWS (EC2, S3, RDS) | GCP (Compute, GCS, Cloud SQL) | Same concepts, different names |
| AWS (EC2, S3, RDS) | Azure (VMs, Blob, SQL Database) | Same concepts, different names |
| GCP | AWS/Azure | Same concepts |
| Any major cloud | Any major cloud | Core cloud concepts are universal |

**What transfers:** IAM, networking, compute, storage, databases, serverless concepts

**What might need learning:** Specific CLI/SDK, console navigation, service-specific features

### Frontend Frameworks

| Your Experience | Transfers To | Why |
|-----------------|--------------|-----|
| React | Vue | Component-based, similar patterns |
| React | Angular | Component-based (steeper learning) |
| Vue | React | Component-based, similar patterns |
| Any modern framework | Any modern framework | Core concepts: components, state, lifecycle |

**What transfers:** Component thinking, state management concepts, build tooling familiarity

**What might need learning:** Framework-specific syntax, ecosystem tools

### Backend Languages

| Your Experience | Transfers To | Why |
|-----------------|--------------|-----|
| Python | Any scripting language | Syntax varies, concepts same |
| Java | C#, Kotlin | OOP, similar patterns |
| Go | Rust | Systems thinking (steeper curve) |
| Node.js | Python/Go for APIs | API design, async patterns |

**What transfers:** Programming fundamentals, design patterns, debugging skills

**What might need learning:** Language-specific idioms, ecosystem/tooling

### Databases

| Your Experience | Transfers To | Why |
|-----------------|--------------|-----|
| PostgreSQL | MySQL | Both relational SQL |
| MySQL | PostgreSQL | Both relational SQL |
| MongoDB | DynamoDB | Both NoSQL document stores |
| Redis | Memcached | Both in-memory caches |
| Any SQL DB | Any SQL DB | SQL is SQL |

**What transfers:** Query optimization, schema design, indexing strategies

**What might need learning:** Specific syntax differences, vendor features

### Message Queues / Event Streaming

| Your Experience | Transfers To | Why |
|-----------------|--------------|-----|
| Kafka | Kinesis | Event streaming concepts |
| Kafka | Pub/Sub | Event streaming concepts |
| RabbitMQ | SQS | Message queue concepts |
| Any queue | Any queue | Async patterns, delivery guarantees |

**What transfers:** Async patterns, at-least-once/exactly-once semantics, consumer groups

**What might need learning:** Configuration, operational patterns

### Container Orchestration

| Your Experience | Transfers To | Why |
|-----------------|--------------|-----|
| Kubernetes | ECS | Container orchestration concepts |
| Kubernetes | Docker Swarm | Container orchestration |
| Docker | Any containerization | Container fundamentals |

**What transfers:** Container concepts, orchestration patterns, deployment strategies

**What might need learning:** Platform-specific configuration, tooling

### Data Processing

| Your Experience | Transfers To | Why |
|-----------------|--------------|-----|
| Spark | Flink | Distributed processing concepts |
| Hadoop | Spark | Big data concepts |
| Airflow | Dagster, Prefect | Workflow orchestration |
| Any ETL tool | Any ETL tool | Data pipeline patterns |

**What transfers:** Distributed computing concepts, data transformation patterns

**What might need learning:** Specific APIs, optimization techniques

## Medium Transferability

These require more learning but share foundational concepts:

### ML Frameworks
- PyTorch ↔ TensorFlow: Different APIs, same ML concepts
- scikit-learn → PyTorch: Statistics to deep learning (learning curve)

### Infrastructure as Code
- Terraform ↔ Pulumi: Different syntax, same concepts
- CloudFormation → Terraform: AWS-specific to cloud-agnostic

### CI/CD Tools
- GitHub Actions ↔ GitLab CI ↔ Jenkins: Pipeline concepts transfer
- Different syntax, same patterns

## Lower Transferability

These require significant learning:

- Mobile (iOS ↔ Android): Platform-specific, though concepts help
- Systems programming (C++) ↔ Web development: Very different domains
- Frontend ↔ Backend: Related but distinct skill sets
- Data Science ↔ Data Engineering: Different focus areas

## How to Present Transferable Skills

### In Resume Bullets

**Option 1: Focus on the underlying skill**
> "Built distributed data pipelines processing 10M+ events daily with sub-second latency"

The specific tool matters less than demonstrating you can build this type of system.

**Option 2: Show the pattern**
> "Implemented cloud-native architecture on AWS (S3, Lambda, DynamoDB) — concepts transfer directly to GCP/Azure equivalents"

Explicitly acknowledge the transferability.

**Option 3: Highlight the learning ability**
> "Rapidly learned Kubernetes in 2 weeks to deploy ML models, demonstrating quick technology adoption"

If you've picked up new tools quickly before, that's a transferable skill itself.

### In Interviews

Be prepared to say:
- "I haven't used GCP specifically, but I've done extensive work on AWS. The core concepts—networking, IAM, compute, storage—are the same. I'd expect to be productive within [timeframe]."

This shows self-awareness and realistic expectations.

## Skills Mapping Template

When reviewing a resume against a JD, create a mapping:

| JD Requirement | Candidate Has | Transferability | Gap |
|----------------|---------------|-----------------|-----|
| GCP experience | AWS experience | High | Minor onboarding |
| React expertise | Vue expertise | High | Syntax learning |
| Kafka knowledge | RabbitMQ exp | Medium | Streaming concepts |
| Rust experience | Python only | Low | Significant learning |

This helps evaluate true fit vs. superficial mismatches.

## Red Flags in Skill Claims

### Transferability Doesn't Mean Everything Transfers

**Overreach:**
- "I know React so I can do mobile development" (iOS/Android are different)
- "I do Python so I can do systems programming" (C++/Rust are different)
- "I'm a backend engineer so I can do ML" (ML requires specialized skills)

### Listing Without Depth

If someone lists 15 technologies, they probably:
- Have surface-level knowledge of most
- Are inflating their skills
- Don't understand what depth looks like

Better: List 5 technologies you can discuss deeply than 15 you've "touched."

## The Bottom Line

When evaluating:
1. **Identify the core skill** behind each technology claim
2. **Map to JD requirements** - what actually transfers?
3. **Assess the gap** - how much learning is needed?
4. **Consider learning ability** - have they picked up new things quickly before?

Don't reject candidates for brand mismatches. But do assess whether the underlying capability matches what you need.
