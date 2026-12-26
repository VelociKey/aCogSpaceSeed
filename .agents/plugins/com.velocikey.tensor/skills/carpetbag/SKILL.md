---
name: carpetbag
description: Packages workspace files into an incremental content-addressed CARPETBAG-VERKLE-V1 .webnf delta bundle verified with a 48-byte VerkleRoot seal for upload to a Licensee-Exclusive Single-Tenant Ephemeral Spot Tensor Server.
user_invocable: true
arguments:
  - name: prompt
    description: The diagnostic, architectural, or verification prompt to evaluate
    required: true
  - name: model
    description: Target remote model ID (e.g. deepseek-r1, qwen-coder, gemma-4, vkalpaca)
    required: false
    default: "deepseek-r1"
  - name: worktrees
    description: Target workspace path or comma-separated list of workspace paths
    required: false
    default: "."
---

# Carpetbag Skill: Incremental Worktree Context Bundling

Use this skill via **`com.velocikey.tensor` v3.0.0** (thin client backed strictly by `00flow/tensor/client`) to bundle local workspace files into an incremental, content-addressed **`CARPETBAG-VERKLE-V1` `.webnf`** archive and send only changed chunks to your **Licensee-Exclusive Single-Tenant Ephemeral Spot Tensor Server** over encrypted **`TSV2` (PQ-KEM QUIC)**.

## Key Properties

- **Zero local weights or codec logic:** All model inference runs remotely on your dedicated single-tenant ephemeral Spot server.
- **Incremental delta uploads:** Subsequent runs compare chunk hashes and upload only modified files/chunks (`PackDelta` / `ApplyDelta`).
- **Cryptographic integrity:** Every bundle is verified with a **48-byte `VerkleRoot` seal** (White3-256 + Mersenne-31) plus BLAKE3-256 leaf digests.
- **Spot preemption safe:** Uploads and streaming responses resume automatically across Spot VM replacements with zero dropped tokens.

## Usage Patterns

- `tensor_carpetbag_pack`: Bundle one or more workspaces into a verified `.webnf` delta archive without running inference.
- `tensor_model_infer`: Evaluate a prompt against the uploaded Carpetbag bundle on a selected Spot tier (`spot-compact`, `spot-standard`, `spot-frontier`).
- `tensor_catalog_inspect`: Inspect active Spot server tier status, integrity receipts, and optional `00flow/tensor/profiling` metrics.
