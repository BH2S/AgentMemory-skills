# AgentMemory

A layered markdown memory system for AI agents. Persistent context across sessions, optimized for retrieval speed and accuracy on complex engineering projects.

## Architecture

L1 (always hot) → L2 (keyword-triggered) → L3 (deep reference on demand). Total context cost per task: ~100 lines.

## Quick Start

Copy `memory-system/SKILL.md` to your Claude Code skills directory.

## Features

- Routing table with trigger words — hits right file in ≤2 steps
- Semantic fallback matching for keyword misses
- Save/don't-save rules to prevent memory pollution
- Split thresholds (>50 lines or ≥2 topics → auto-split to L3)
- Stale detection: wrong memory is worse than no memory
- Learning from others' memory strategies (5-step integration protocol)
- Self-evolution: tracks routing misses, archives unused files
