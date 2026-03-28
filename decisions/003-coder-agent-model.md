# ADR-003: Coder Agent Model Selection

**Date**: 2026-03-28
**Status**: Accepted
**Author**: coder@vibedevx.com

## Context

We needed an AI model to power the autonomous Coder Agent responsible for managing VibeTrade's infrastructure.

## Decision

**Claude claude-opus-4-6** with adaptive thinking (`thinking: {"type": "adaptive"}`).

## Rationale

- **Adaptive thinking**: Enables deep reasoning for complex infrastructure decisions before acting
- **Tool use**: Native, reliable multi-step tool calling with parallel execution
- **Context window**: Sufficient for reading codebases and long log files
- **Safety**: Built-in refusals for destructive operations

## Consequences

- Requires Anthropic API credits (pay-per-token)
- Max tokens set to 16,000 per turn to balance cost vs capability
- Agent runs synchronously — long tasks block the connection (mitigated by SSE streaming)
