# Aethos

Aethos is a prototype for outbound guardrails around AI agents, with a narrow focus on controlling where agents are allowed to connect and how noisy they are allowed to become.

## What It Is

The core job is straightforward:

- allow only approved outbound destinations,
- log every attempted outbound request,
- stop sessions that exceed a configured request threshold.

## Why This Exists

Coding agents and other tool-using agents can read useful internal context and then make arbitrary network calls. That creates obvious risk: code or secrets can leak, agents can wander into unapproved systems, and retry loops can burn quota or cost.

## Current Scope

This project is intentionally narrow. It is not trying to be a full security platform, identity broker, or compliance system.

- Config-driven outbound host allowlists
- Per-session request thresholds
- A small guard server that evaluates and forwards approved requests
- Demo agent workflows for research, worker tasks, and MCP-enabled coding flows

## Product Direction

The strongest practical direction is MCP-enabled coding agents running in controlled sandboxes. In that setup, MCP servers provide the useful capabilities, and Aethos constrains the network boundary around them.

The current prototype already includes guarded MCP-backed coding-agent workflows.

## Immediate Goals

- Create a minimal but credible README and open a pull request for the Aethos prototype.
- Add a README.md that explains the narrow outbound-guard focus.
- Describe MCP-enabled coding agents as the most practical product direction.
- Keep the copy honest about current scope and limitations.
- Open a pull request from a dedicated feature branch.
- Ensure the README branch is PR-ready without additional manual edits.

## Notes

Task used for this bootstrap: Create an initial README for the Aethos prototype and open a pull request with it.