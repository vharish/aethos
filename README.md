# Aethos

Aethos is a prototype for outbound guardrails around AI agents, with an initial focus on coding agents that run in controlled sandboxes.

## What It Is

The core idea is simple:

- allow an agent to call only approved outbound destinations,
- log every outbound attempt,
- stop noisy or runaway sessions after a configured request threshold.

This repo is intentionally narrow. It is not trying to be a full security platform, identity layer, or compliance product.

## Why This Matters

Coding agents can read source code, logs, tokens, and internal notes. If they can also make arbitrary outbound network calls, the blast radius is obvious:

- code or secrets can be sent to unapproved endpoints,
- agents can wander across the public internet,
- retries or planning loops can burn API quota and cost.

Aethos puts a small policy boundary in front of that behavior.

## Current Prototype

The current prototype demonstrates:

- host allowlists for outbound destinations,
- per-session request budgets,
- forwarding of approved requests through a small guard service,
- realistic agent workloads for research, internal worker tasks, and MCP-enabled coding-agent flows.

## Product Direction

The strongest practical direction is:

- MCP-enabled coding agents,
- approved outbound hosts only,
- simple per-session request thresholds,
- readable operator logs,
- easy deployment in containerized or ephemeral runtimes.

In that model, MCP servers provide the useful capabilities, and Aethos constrains where the agent is allowed to connect and how noisy it is allowed to become.

## Near-Term Goals

- make the coding-agent workflow more write-capable,
- improve policy depth beyond host-only controls,
- add cleaner deployment patterns for sandboxed coding workers,
- strengthen end-to-end examples around GitHub and documentation workflows.
