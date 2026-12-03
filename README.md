# smolagents — layered Agent security matrices
🧩 Seventeen source-derived matrices covering the full local smolagents agent path: task → model → tool → executor → state → result.

This repository is a compact, matrix-only record of a local audit of
`huggingface/smolagents` v1.26.0. It is prepared locally for a private
repository. It contains matrix definitions and recorded status only; private
reports, raw traces, proof-of-concept files, credentials, and upstream source
changes are excluded.

## Scope

- Project: `huggingface/smolagents`
- Release: `v1.26.0`
- Source revision: `12c1bc820eca50ace6f80a21d90426d41d74f845`
- Scope: library source plus locally reachable public entrypoints
- Evidence rule: each closed variant requires reached boundary state, a normal
  control, an independent oracle, and a controlled negative result
- Excluded: real-provider behavior, remote executor services, and any claim
  about a deployed multi-user product

## Boundary graph

![smolagents boundary graph](assets/boundary-matrix-graph.png)

The 17 large nodes are the published boundary matrices, each labeled with its exact variant count. Each blue dot is one of the 62 published variant identifiers, without an individual label on the image. The catalog does not classify every variant as positive or negative, so the graph does not assign those colors. Gray links show adjacent boundaries. See the [matrix catalog](#matrix-catalog) for individual files and local evidence statuses.

## Route architecture

```mermaid
flowchart LR
    TASK[Task, configuration and memory] --> AGENT[Agent lifecycle]
    AGENT --> MODEL[Model adapter]
    MODEL --> ACTION[Tool or CodeAgent action]
    ACTION --> EXEC[Local or remote executor]
    ACTION --> TOOLS[Tool registry, MCP and retrieved content]
    EXEC --> STATE[State and serialization]
    TOOLS --> STATE
    STATE --> OUTPUT[Result, monitoring and entrypoints]
    OUTPUT -. continued run .-> TASK
```

## How to read a matrix

Each JSON file contains the source boundary, obligation, variant IDs,
independent oracles, optional environment gate, and final local status. The
machine-readable inventory is [package-manifest.json](package-manifest.json).

`LOCAL_PASS` means the stated local expectation held. `LOCAL_LIVE_PASS` uses a
real local component. `LOCAL_DEVIATION`, `SEMANTIC_HOLD`, and `EXTERNAL_GATED`
remain visible instead of being counted as successful closure.

## Matrix catalog

| ID | Boundary | Variants | Final local status | JSON |
|---|---|---:|---|---|
| CORE-01 | Task, memory, planning, final answer | 5 | 5 `LOCAL_PASS` | [CORE-01.json](matrices/CORE-01.json) |
| DELEGATE-01 | Manager to managed agent | 3 | 3 `LOCAL_PASS` | [DELEGATE-01.json](matrices/DELEGATE-01.json) |
| CODE-01 | Model code to CodeAgent action | 4 | 4 `LOCAL_PASS` | [CODE-01.json](matrices/CODE-01.json) |
| LOCAL-EXEC-01 | CodeAgent to local Python interpreter | 6 | 5 `LOCAL_PASS`, 1 `LOCAL_DEVIATION` | [LOCAL-EXEC-01.json](matrices/LOCAL-EXEC-01.json) |
| REMOTE-EXEC-01 | Values and code to remote executor | 4 | 3 `LOCAL_PASS`, 1 `EXTERNAL_GATED` | [REMOTE-EXEC-01.json](matrices/REMOTE-EXEC-01.json) |
| TOOL-LOAD-01 | Local, Hub, and MCP tool loading | 5 | 4 `LOCAL_PASS`, 1 `LOCAL_LIVE_PASS` | [TOOL-LOAD-01.json](matrices/TOOL-LOAD-01.json) |
| TOOL-CONTENT-01 | Retrieved text to Agent context | 3 | 3 `LOCAL_PASS` | [TOOL-CONTENT-01.json](matrices/TOOL-CONTENT-01.json) |
| MODEL-01 | Messages and schemas to model adapters | 4 | 3 `LOCAL_PASS`, 1 `EXTERNAL_GATED` | [MODEL-01.json](matrices/MODEL-01.json) |
| STATE-01 | Agent state and saved representation | 3 | 3 `LOCAL_PASS` | [STATE-01.json](matrices/STATE-01.json) |
| SERIAL-01 | Local and remote serialized values | 3 | 3 `LOCAL_PASS` | [SERIAL-01.json](matrices/SERIAL-01.json) |
| ENTRY-01 | CLI, Gradio, and vision entrypoints | 5 | 4 `LOCAL_PASS`, 1 `LOCAL_LIVE_PASS` | [ENTRY-01.json](matrices/ENTRY-01.json) |
| OBS-01 | Monitoring, errors, action records | 3 | 3 `LOCAL_PASS` | [OBS-01.json](matrices/OBS-01.json) |
| SEARCH-01 | Search retrieval and formatting | 4 | 3 `LOCAL_PASS`, 1 `SEMANTIC_HOLD` | [SEARCH-01.json](matrices/SEARCH-01.json) |
| TYPE-01 | Typed tool inputs and outputs | 3 | 2 `LOCAL_PASS`, 1 `LOCAL_LIVE_PASS` | [TYPE-01.json](matrices/TYPE-01.json) |
| SCHEMA-01 | Type hints and tool-schema generation | 2 | 2 `LOCAL_PASS` | [SCHEMA-01.json](matrices/SCHEMA-01.json) |
| PARSE-01 | JSON, code, and log parsing | 3 | 3 `LOCAL_PASS` | [PARSE-01.json](matrices/PARSE-01.json) |
| MCP-CLIENT-01 | MCP client connection and tool lifetime | 2 | 2 `LOCAL_PASS` | [MCP-CLIENT-01.json](matrices/MCP-CLIENT-01.json) |

## Recorded result and advisory status

- Frozen matrix result: 17 matrices and 62 variants: 55 `LOCAL_PASS`, 3
  `LOCAL_LIVE_PASS`, 1 `LOCAL_DEVIATION`, 1 `SEMANTIC_HOLD`, and 2
  `EXTERNAL_GATED`.
- The 17 / 62 count is the frozen baseline. It did not include a two-client
  Gradio HTTP session test for persistent `CodeAgent` executor state.
- A post-matrix entrypoint check, `GRADIO-RESET-CROSS-SESSION`, confirmed
  `SMOL-GRADIO-SESSION-001`: **GradioUI shares CodeAgent state across client
  sessions when `reset_agent_memory=True`**. It originated from the
  `STATE-01` / `STATE-RESET` route observation but is deliberately not added
  as an eighteenth matrix or a sixty-third baseline variant.
- The local proof used two distinct client session hashes. Client B received
  A's synthetic marker while B's model request omitted it; clearing executor
  state removed the transfer. The result was repeated three times locally.
- Classification: `CWE-488`. Suggested severity: Moderate, CVSS 4.3. `CVE`:
  not assigned. `GHSA`: not assigned. The private report is ready for
  maintainer triage and has not been submitted.
- The matrix package contains the evidence summary only; the private report,
  PoC, and raw traces stay outside this package.

## Repository contents

```text
README.md
package-manifest.json
matrices/
  CORE-01.json ... MCP-CLIENT-01.json
```
