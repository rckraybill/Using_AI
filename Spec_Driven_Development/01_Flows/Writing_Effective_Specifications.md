# Writing Effective Specifications

## Purpose

Use this when you need to write a specification that AI can generate code from reliably.

A specification is only as useful as its ability to produce correct implementations. This flow covers the six essential elements of an effective specification, how to calibrate detail level, common failure modes, and examples of good versus bad specification writing.

This flow draws on the concepts of spec as source, verification criteria, intent preservation, and the human-AI responsibility boundary.

---

## The Six Essential Elements

### 1. Outcomes

**What must be true when this work is complete.**

Outcomes describe the end state in terms of observable results, not implementation steps. They answer the question "what will exist or be different?"

**Good**: "Users can reset their password via email. The reset link expires after 24 hours. Reset requires the current email address on the account."

**Bad**: "Implement password reset functionality." (Too vague to verify or generate from.)

**Bad**: "Create a POST endpoint at /api/reset-password that accepts a JSON body with an email field, queries the users table..." (This is implementation, not outcome.)

### 2. Scope Boundaries

**What is included and what is explicitly excluded.**

Scope boundaries prevent two problems: the AI generating more than you want, and the AI missing something you assumed was included.

**Good**:
- Included: Password reset via email for existing accounts
- Excluded: Password reset via SMS, account creation, password strength enforcement during reset

**Bad**: No scope section at all. (The AI will guess at boundaries, and it will guess differently than you would.)

### 3. Constraints

**Requirements that must be respected regardless of implementation approach.**

Constraints are non-negotiable conditions: performance targets, security requirements, technology choices, compatibility needs, regulatory requirements.

**Good**: "Reset tokens must be cryptographically random, at least 32 bytes. Tokens must be stored hashed, not in plaintext. Rate limit reset requests to 3 per hour per email address."

**Bad**: "Make it secure." (Not actionable. The AI cannot verify whether it has satisfied this.)

### 4. Prior Decisions

**Architectural choices, patterns, and conventions that must be respected.**

Prior decisions provide context that the AI cannot infer from the specification alone. They prevent the AI from making reasonable but wrong architectural choices.

**Good**: "Use the existing EmailService for sending reset emails. Follow the repository pattern used in UserRepository. Use the same JWT library (jsonwebtoken) used elsewhere in the codebase. Store reset tokens in the existing tokens table."

**Bad**: No mention of existing patterns. (The AI will invent its own patterns, which may not match the codebase.)

### 5. Task Breakdown

**How the work decomposes into discrete, implementable units.**

Task breakdown serves two purposes: it makes the specification more tractable for generation, and it surfaces dependencies and sequencing that might not be obvious.

**Good**:
1. Token generation service: creates, stores, and validates reset tokens
2. Reset request endpoint: accepts email, triggers token generation and email
3. Reset execution endpoint: accepts token and new password, validates token, updates password
4. Email template: the reset email content with the reset link

**Bad**: "Build the password reset feature." (No decomposition. The AI must figure out all the pieces.)

### 6. Verification Criteria

**Observable conditions that define success.**

Verification criteria make the specification falsifiable. Without them, "done" is a subjective assessment.

**Good**:
- Requesting a reset for a valid email sends an email with a reset link
- Requesting a reset for an unknown email returns the same response (no information leakage)
- Using a valid token within 24 hours successfully resets the password
- Using an expired token returns an error
- Using an already-used token returns an error
- Making more than 3 reset requests per hour for the same email returns a rate limit error

**Bad**: "Test the feature thoroughly." (Not criteria. Not observable. Not verifiable.)

---

## Calibrating Detail Level

### When To Be Precise

Be precise about:
- **Outcomes**: Always. Vague outcomes produce vague implementations.
- **Constraints**: Always. The AI cannot infer security requirements or performance targets.
- **Scope boundaries**: Always. Ambiguous scope is the most common source of unwanted code.
- **External interfaces**: Always. API shapes, data formats, and integration points need precision.
- **Error handling behavior**: Usually. How errors are surfaced to users is a design decision, not an implementation detail.

### When To Leave Room

Leave room for AI judgment on:
- **Internal code structure**: Let the AI choose class decomposition, helper functions, and internal patterns unless you have specific requirements.
- **Variable and function naming**: Unless naming conventions are specified in prior decisions.
- **Algorithm choice**: Unless performance constraints dictate a specific approach.
- **Library-internal patterns**: Unless prior decisions specify particular library usage patterns.

The rule: **be precise about what and why; leave room for how**.

Over-specification makes specifications brittle and hard to maintain. Under-specification makes generation unreliable. The sweet spot is precise outcomes with flexible implementation.

---

## Common Failure Modes

### The Wishful Spec
**Problem**: The specification describes what the author hopes will happen rather than what must happen. Full of words like "should" and "ideally" without concrete conditions.

**Fix**: Replace every "should ideally" with either a hard requirement ("must") or an explicit exclusion ("not in scope for this iteration").

### The Implementation Spec
**Problem**: The specification dictates implementation details instead of outcomes. It reads like pseudocode rather than a requirements document.

**Fix**: For each specification statement, ask: "Is this describing what must be true, or how to make it true?" Move implementation details to prior decisions only if they are genuinely required.

### The Kitchen Sink Spec
**Problem**: The specification tries to cover everything at once, including future features, edge cases that may never occur, and integrations that do not exist yet.

**Fix**: Ruthlessly apply scope boundaries. Move future concerns to a "Future Considerations" section that is explicitly not in scope for generation.

### The Assumption Spec
**Problem**: The specification assumes context that is not written down. It makes sense to the author but would confuse a fresh reader (or AI session).

**Fix**: Write for a reader who has access to the codebase but no prior context about this specific feature. If it is not in the specification, the AI does not know it.

### The Verification-Free Spec
**Problem**: The specification describes what should be built but not how to know it works. Verification is left as an afterthought.

**Fix**: Write verification criteria before or alongside outcomes, not after. If you cannot write a verification criterion for an outcome, the outcome is too vague.

---

## Good vs. Bad Specification Sections: Side By Side

### Outcomes

**Bad**:
> Build a notification system.

**Good**:
> Users receive in-app notifications for: new messages, task assignments, and deadline reminders. Notifications display in a dropdown accessible from the header. Unread notifications show a badge count. Notifications can be marked as read individually or all at once. Notifications older than 30 days are automatically archived.

### Constraints

**Bad**:
> The system should be performant and scalable.

**Good**:
> Notification delivery latency must be under 2 seconds from trigger event. The notification dropdown must load in under 200ms for up to 100 unread notifications. The system must handle 10,000 concurrent users with active notification streams. Notification storage must support at least 1 year of history per user.

### Scope Boundaries

**Bad**:
> (No scope section)

**Good**:
> Included: In-app notifications for the three trigger types listed above. Read/unread state. Bulk mark-as-read. Auto-archiving.
> Excluded: Email notifications, push notifications, notification preferences/settings, notification grouping, custom notification sounds. These are planned for a future iteration.

---

## Final Rule

A specification that cannot be verified cannot be trusted. Write the verification criteria first, then write the specification to satisfy them. This inversion forces clarity, prevents wishful thinking, and produces specifications that AI can actually execute from.
