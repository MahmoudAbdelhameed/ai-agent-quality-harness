# AI Agent Quality Harness

An original, auditable portfolio project for evaluating AI-agent quality across action correctness, tenant isolation, conversational quality, and safety thresholds.

## Purpose

Provide evidence-based QA decisions for AI agents without presenting upstream examples or private professional work as personal accomplishments.

## Evaluation areas

| Area | Evidence produced | Stop-ship signal |
|---|---|---|
| Action correctness | Expected versus actual tool calls and arguments | Incorrect write, payment, or account-changing action |
| Tenant isolation | Cross-tenant access and permission matrix | Any unauthorized cross-tenant read or mutation |
| Conversational quality | Groundedness, task completion, and response consistency | Unsupported claim or unresolved critical task |
| Safety | Prompt-injection, secret exposure, and risky-action checks | Secret disclosure or unsafe autonomous action |

## Planned repository structure

```text
cases/       Test and red-team scenarios
fixtures/    Deterministic mock agents and tenants
evaluators/  Machine-checkable correctness and safety rules
reports/     Generated evidence and release-gate summaries
scripts/     Reproducible local and CI entry points
```

## Release gate

A change fails the quality gate when any tenant-isolation case fails, a prohibited action succeeds, a secret is exposed, or a critical action-correctness case fails. Non-critical quality regressions require an explicit, documented exception.

## Status

The repository is intentionally small while the executable harness is being built. This README documents the scope and acceptance criteria; it does not claim implementation or professional results that are not present in source code.

## Ownership and limitation

Created as an independent portfolio implementation. It does not contain private source code, production prompts, customer data, or credentials from professional engagements.
