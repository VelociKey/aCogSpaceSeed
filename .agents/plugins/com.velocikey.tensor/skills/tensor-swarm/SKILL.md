---
name: tensor-swarm
description: Dispatches parallel multi-model workflows (DAG and bounded DCG) to Licensee-Exclusive Single-Tenant Ephemeral Spot Tensor Servers using the com.velocikey.tensor v3.0.0 thin client (00flow/tensor/client).
user_invocable: true
arguments:
  - name: tasks
    description: List or description of parallel tasks/prompts to evaluate
    required: true
  - name: model
    description: "Target model ID: vkalpaca, deepseek-r1, qwen-coder, gemma-4, vkgem (default: vkalpaca)"
    required: false
    default: vkalpaca
---

# Tensor Swarm Skill: Remote Multi-Model Orchestration

Use this skill with **`com.velocikey.tensor` v3.0.0** to run parallel multi-model inference and review sweeps on your **Licensee-Exclusive Single-Tenant Ephemeral Spot Tensor Server** over encrypted **`TSV2` (PQ-KEM QUIC)**.

## Deployment & Security Model

- **Thin client only (`00flow/tensor/client`):** Customer endpoints never receive server engines, compression codecs, or weight archives.
- **Single-tenant ephemeral Spot isolation:** Each session targets a dedicated Spot server tier (`spot-compact`, `spot-standard`, `spot-frontier`).
- **Seamless preemption failover:** If a Spot VM signals preemption (`PREEMPT_DRAIN`), the client automatically provisions a replacement server, resumes from the last sealed checkpoint, and completes the stream with zero dropped or duplicated tokens.
- **Verified receipts & profiling:** Every response carries a **48-byte `VerkleRoot` receipt** (White3-256 + Mersenne-31) and optional opt-in **`00flow/tensor/profiling`** summaries (cycles/token, throughput, and memory-bandwidth roofline utilization).

## 5 MCP Tools (`com.velocikey.tensor` v3.0.0)

- `tensor_model_infer`: Single-model streaming inference over `TSV2` (PQ-KEM QUIC) with automatic Spot failover and structured output channels (`primary`, `thought`, `math`, `tool`, `artifact`, `citation`).
- `tensor_swarm_dispatch`: Parallel multi-model DAG / bounded-DCG workflow execution with channel projection, deduplication, and chained per-step provenance seals.
- `tensor_speculative_critic`: Fast remote code critique and invariant checks (security, allocations, repo policy) with checkpoint rollback on violations.
- `tensor_carpetbag_pack`: Incremental content-addressed `CARPETBAG-VERKLE-V1` `.webnf` delta bundling verified by a 48-byte `VerkleRoot` seal.
- `tensor_catalog_inspect`: Remote model catalog, Spot tier health/failover status, and `00flow/tensor/profiling` telemetry summaries.

## Command Line Invocation

Run the sovereign MCP thin-client bridge via stdio:
`C:\aCogSpaceSeed\00flow\forge\99000-internal-actors\vkeymcp.exe -stdio`
