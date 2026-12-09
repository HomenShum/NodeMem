# NodeMem Agent Requirement Document

**Decision in one line:** Give a workspace user a useful opportunity to follow up on a detected entity without silently spawning research, spending tokens or mistaking an observed connection for evidence.

**Evidence and status:** Code and repository evidence at [source baseline](https://github.com/HomenShum/NodeMem/tree/9c020529ab01371c3b2721d0a863c145f1ab20a3). This is a design and verification document, not release acceptance or approval. Items under proposed gates are not outcomes.

## 1. Business problem, current workflow and alternatives

Without a suggestions layer users manually notice recurring entities; indiscriminate auto-research creates noise and consumes capacity. A simpler manual watchlist may be enough for small/dense rooms. Adoption should demonstrate useful suggestions per room, avoid duplicate/dismissed resurfacing, and compare review time to manual triage. No product baseline or adoption threshold has been measured.

## 2. Scope, triggers and platform

The public TypeScript surface takes activity rows and scans for rule-based noteworthy signals. A room policy gates when and what can be suggested; watchlist, deduplication, quota and dismissal prevent repeated or excessive suggestions. Persistence is behind a caller-provided `MemoryStore` port. The graph-rail demo uses a separate lightweight fixture implementation; it visualizes semantics but does not establish parity with every host integration.

### System context (current)

```mermaid
flowchart LR
  U["User activity in room"] --> H["Host application"]
  H --> S["NodeMem scan and policy"]
  S <--> DB[("Host MemoryStore")]
  S --> I["Noteworthy inbox"]
  I --> U
  U -->|Explicit approval| A["Host-owned action path"]
```

### Execution flow (current)

```mermaid
flowchart TD
  A["Activity event"] --> D["Optional debounce"]
  D --> C["Rule-based classification"]
  C --> G{"Room policy, signal, watchlist, dedup, quota and dismissal"}
  G -->|Suppressed| S["Record reason; no suggestion"]
  G -->|Admitted| N["Record noteworthy suggestion"]
  N -->|Dismiss| L["Learn dismissal"]
  N -->|Confirm| H["Host decides next authorized action"]
```

## 3. Guardrails, human review and governance

The package can write suggestion/status information through its host port, not execute research. Human confirmation is required for any promotion; in the graph demo it only adds a traversal edge. The host remains responsible for authenticating room owners/members, approval, external tool and spend boundaries, evidence verification, and retention across adapters. Signal scores do not certify factual truth.

```mermaid
flowchart LR
  N["Noticed entity"] --> U["Unmeasured node, no edge"]
  U --> S["Suggestion stays non-evidence"]
  S -->|User confirms fixture| T["Traversal edge only"]
  T --> X["No measured count or job launch"]
```

## 4. Evaluation and acceptance

| Gate | Expected observable evidence |
| --- | --- |
| Suggestion gates | Positive signal reaches inbox; disabled or disallowed signal, duplicate, quota and dismissed entity are suppressed with reason. |
| Authority | Exercise suggested action label and prove no research side effect; exercise host approval and cancellation separately. |
| Truth-preserving view | Before confirmation: zero edges and unmeasured entities. After one confirmation: one traversal edge, no measured assertion. Keyboard access and reload limits documented. |

Local replay/checks for reviewers (run in isolation):

```sh
npm run check
npm run demo
npm run capture
```

**Evidence limitations:** Existing fixed-fixture proof is local/demo evidence; the handoff records a UI candidate with caveats. It does not prove decisions survive reload or that external research has run. No test rerun is claimed by this ARD.

## 5. Ownership, rollout, risks and timeline

Package maintainer owns deterministic gates and graphs; integrating app owner owns authorization, job prevention, persistence, feedback and removal. Start passive in one representative host and log suppression reasons, acceptance and repeated suggestions without retaining unnecessary content. Revert by switching the room policy off; do not substitute an automatic action path.

## 6. Evidence map

- [Package exports](../src/index.ts)
- [Scan orchestrator](../src/core/scanOrchestrator.ts)
- [Runtime walkthrough](START_HERE.md)
- [Architecture and host boundaries](codebase/ARCHITECTURE.md)
- [Developer handoff and UI limits](../HANDOFF.md)
- [Before confirmation](../assets/graph-rail/before-confirm.png)
- [After confirmation](../assets/graph-rail/after-confirm.png)

Method reference: [Anthropic's agent delivery playbook](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents), adapted to the repository's actual role and evidence.
