# Cross-Cutting Concern

A **cross-cutting concern** is a truth, principle, or requirement that applies across multiple systems rather than being confined to a single system.

Common cross-cutting concerns in technical systems:
- **Reliability**: How systems handle failures, retries, degradation
- **Observability**: Logging, monitoring, alerting patterns
- **Security**: Authentication, authorization, encryption, access control
- **Cost**: Resource usage, billing implications, optimization
- **Dependencies**: Shared libraries, common services, infrastructure

Cross-cutting concerns create ownership challenges: they don't naturally belong to one system's docs. Solutions:
- Create a dedicated Architecture or Cross-Cutting documentation layer
- Or: one system owns canonically, others reference
- Key: avoid duplicate writeups across multiple system docs

During first-pass extraction, cross-cutting concerns should be identified explicitly and routed to appropriate canonical owners, not duplicated across every system that touches them.
