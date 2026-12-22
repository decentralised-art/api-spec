# EVM contracts

The [OpenAPI document](openapi.yaml) describes an optional service for one EVM network per instance. It accepts ordinary Solidity ABI types and raw calldata. Existing PT endpoints and integer composition rules stay unchanged.

## Prepare a deployment locally

These examples use Node.js with top-level `await`, a local EIP-1559 development chain with ID 31337, and the companion service on loopback. Set `DCN_CONTRACTS_API_KEY` in the trusted client environment and `DEV_WALLET_ADDRESS` to a funded local test account's public address. Keep the service key out of browsers and wallet secrets out of requests.

```js
const base = "http://127.0.0.1:18787/chain/contracts"
const key = process.env.DCN_CONTRACTS_API_KEY
const from = process.env.DEV_WALLET_ADDRESS
if (!key || !from) throw Error("Set the service key and test account address")

async function request(path, body) {
  const response = await fetch(base + path, {
    redirect: "error",
    method: body === undefined ? "GET" : "POST",
    headers: {
      "X-DCN-Contracts-Key": key,
      "Content-Type": "application/json"
    },
    body: JSON.stringify(body)
  })
  const value = await response.json()
  if (!response.ok) throw Error(value.code + " " + value.message)
  return value
}

const { chain_id } = await request("/health")
if (chain_id !== 31337) throw Error("Unexpected development network")

// The following step assumes an explicitly enabled local compiler.
// A client build can supply the ABI and bytecode directly.
const { abi, bytecode, warnings } = await request("/compile", {
  entry: "Patch.sol",
  contract: "Patch",
  sources: {
    "Patch.sol": `
      // SPDX-License-Identifier: MIT
      pragma solidity ^0.8.26;
      contract Patch {
          address immutable owner;
          address public source;
          event SourceChanged(address indexed next);

          constructor(address first) {
              owner = msg.sender;
              source = first;
              emit SourceChanged(first);
          }

          function connect(address next) external {
              require(msg.sender == owner);
              source = next;
              emit SourceChanged(next);
          }
      }`
  }
})
console.log(warnings)
const first = "0x0000000000000000000000000000000000000011"
const prepared = await request("/prepare", {
  idempotency_key: "patch-demo-deployment-01",
  kind: "deploy", chain_id, from, name: "Patch", abi, bytecode,
  args: [first],
  dependencies: [{
    role: "source", getter: "source()",
    event: "SourceChanged(address)", field: "next"
  }]
})
console.log(prepared)
```

The example uses fixed keys for a single run and a placeholder target. Use new keys for distinct operations and persist each key before its first request. Replace it with a real development contract address to link two pieces. Provide all imported sources in the same compile request. You can also skip compilation and supply linked creation bytecode. To deploy complete initcode, pass `abi: []` and omit `args`.

## Sign and confirm

Review the code and independently verify the encoded transaction before signing. Check the chain, sender, recipient (absent for deployment), calldata, nonce, value, gas limit, both fee fields and `max_cost`. Use decimal strings for wei amounts and large integer arguments. The service reserves the lowest available nonce starting at the node's pending count for this sender and chain. The reservation is local to this service. Submit proposals in nonce order. An external wallet can still consume a reserved nonce. Expiry releases an unused reservation and does not invalidate a signature in someone else's hands.

A 409 `nonce_gap` from `/send` means this attempt was rejected before relay. Submit the lower nonce first, then explicitly retry the same proposal while it is valid. For 409 `nonce_used`, reconcile the wallet and prepare again if still needed. Treat connection failures as uncertain. Keep the transaction hash for recovery.

Sign the exact type-2 transaction in a local wallet with an empty access list. Save `prepared.id` and the signed transaction hash before broadcasting. Either broadcast through your wallet or submit the signed bytes to `POST /send` as `{ id: prepared.id, raw_tx }` before `expires_at`. If submission times out, check the hash before retrying.

```js
// Set tx_hash to the hash from the wallet or /send.
const receipt = await request("/confirm", { id: prepared.id, tx_hash })
if (receipt.status !== "mined") throw Error(receipt.status)
const to = receipt.contract_address
```

Repeat the confirmation request while pending. A reverted transaction does not create a catalogue entry. Inspect catalogue_status, observation_status and warnings separately from the transaction outcome. A confirmation can list individual roles in `dependency_conflicts`. The catalogue records deployments confirmed through this service. The execution index can also locate external creations.

## Read, reconnect and inspect history

```js
const query = "?chain_id=" + chain_id
const details = await request("/deployments/" + to + query)
const current = await request("/call", { chain_id, to, method: "source()" })
console.log(current.result[0], current.block_number)

const change = await request("/prepare", {
  idempotency_key: "patch-demo-connect-01",
  kind: "write", chain_id, from, to, abi: details.abi,
  method: "connect(address)", args: ["0x0000000000000000000000000000000000000022"]
})
console.log(change)
```

Review, sign, broadcast and confirm the write with `change.id` and its own hash. For calls to contracts outside the catalogue, supply the ABI. Both `/call` and `kind: "write"` accept raw `data` as an alternative to `abi`, `method` and `args`. Empty calldata is `"0x"`. A raw call returns `return_data` and an empty `result`.

```js
const links = "/dependencies/" + to + query
console.log(await request(links + "&depth=2"))
console.log(await request(links + "&at_block=" + receipt.block_number))
console.log(await request(links + "&history=true"))
console.log(await request("/dependencies/" + first + query + "&direction=in&history=true"))
console.log(await request("/watch" + query))
```

A role can use a fixed declaration, a zero-argument address getter, a named address field from an event, or a combination. A zero address clears a link. The graph records configured relationships only. A declared link alone gives no evidence that one contract called another.

Snapshots describe the indexed state at the end of the requested block. History covers direct links only. Check `complete` for coverage, `truncated` for pagination and `failed` for watcher problems. Use `strict=true` to require coverage and `cursor` to continue a page with the returned `next_cursor`. The reported `tip` is the highest synchronization target reached by the watcher. Individual roles can lag behind. A getter samples the end of each confirmed block even when the rule also has an event. Unlogged intermediate changes within a single block can still be missed.

## Follow an existing contract

For a `Patch` deployed outside the service, use the public address and a confirmed block where its code already existed. Monitoring starts at that block, inclusive. The request creates no transaction or ownership claim. Include the ABI fragments for each getter or event.

```js
const address = process.env.PATCH_ADDRESS
const from_block = Number(process.env.PATCH_START_BLOCK)
const status = await request("/follow", {
  chain_id, address, from_block, abi,
  dependencies: [{
    role: "source", getter: "source()",
    event: "SourceChanged(address)", field: "next"
  }]
})
console.log(status.roles)
console.log(await request("/watch?chain_id=" + chain_id + "&address=" + address))
console.log(await request("/dependencies/" + address + "?chain_id=" + chain_id))
```

Supply 1 to 32 unique roles. Each requires a getter or an event with its field. Fixed address declarations are excluded. Repeating an identical registration is safe. A conflicting role returns 409. With the address filter, `tracked` and `failed` count roles for this contract while `tip` remains global. Check each role's `indexed_through` before using historical results.

## Discover candidates and simulate a specific call

On the isolated Hardhat network (31337), `POST /discover` inspects runtime code, proxy configuration and a bounded set of address getters. Supply the ABI, use the catalogue by omitting it or supply `[]` to skip ABI-based checks. Compare the returned block and code hash when configuration changes. Address literals, getter results and proxy slots are candidates. A dynamic site can resolve to different addresses depending on the inputs. Check `unresolved` and `truncated` before using the findings.

```js
const inspection = await request("/discover", { chain_id, address: to, abi })
console.log(inspection.findings, inspection.dynamic_sites, inspection.unresolved)

const preview = await request("/simulate", {
  chain_id, to, from, abi, block: inspection.block_number,
  method: "connect(address)", args: [first]
})
if (preview.block_hash !== inspection.block_hash) throw Error("Block changed")
console.log(preview.success, preview.return_data, preview.frames, preview.accesses)
```

The simulation accepts the same typed and raw inputs as `/call`. Include `from` and `value` when needed. The default sender is the zero address. A revert can return `success: false` with raw revert data. A simulation spends no funds, leaves contract state unchanged and creates no historical execution record.

## Query indexed executions

The local execution index traces every transaction in each scanned block, including deployments and contracts without declarations. The timer advances from `DCN_CONTRACTS_INDEX_FROM` (default 0) through the confirmed tip. `POST /index` can also advance it by 1–128 blocks per request (default 16). A trace supports up to 4,096 frames and 16,384 accesses. Other RPC and response limits can apply first. Gaps remain visible even as the scanner moves on. Check `scanned_through`, `indexed_through`, `gap_count`, `gaps` and `stale`. An authorized operator can request a heavy trace retry with `retry_heavy: true`. Use a node that serves historical traces and state for the requested interval.

`verified_through` reports contiguous coverage for headers, receipts, frames and accesses. The scanner publishes frames and accesses together. Missing child steps require evidence of an inert target or a supported native call. A failed trace needs a terminal instruction or evidence of an exceptional halt. Unverifiable traces leave a gap. Upgrading a database without this evidence checkpoint requires automatic replay of populated blocks while retaining their receipts.

Normal traces allow 100,000 steps and a 32 MiB JSON response. A batch of up to four small executions (at most 35,000 gas used each) has an 8 MiB limit per response. Recovery processes one resource-limited block per pass, serially, with limits of 250,000 steps and 64 MiB per trace. Larger traces remain gaps. A transaction can require code checks at up to 128 distinct empty child targets. The profile assumes a trustworthy Cancun-compatible provider and checks internal consistency. It cannot prove the correctness of arbitrary provider data.

```js
const progress = await request("/index", { chain_id, max_blocks: 16 })
console.log(progress.indexed_through, progress.failed_block, progress.error)
const coverage = await request("/index" + query)
const height = receipt.block_number
if (coverage.indexed_through === null || coverage.indexed_through < height ||
    coverage.from_block > height) throw Error("Deployment block outside indexed history")

const execution = await request("/execution" + query + "&tx_hash=" + tx_hash)
console.log(execution.block_hash, execution.frames, execution.accesses)
console.log(execution.block_timestamp, execution.value, execution.gas_used)
console.log(execution.data, execution.return_data)

const page = await request("/observations/" + to + query +
  "&direction=in&kind=call&strict=true&from_block=" + height +
  "&to_block=" + coverage.indexed_through + "&limit=50&offset=0")
console.log(page.items, page.total, page.complete, page.truncated)
```

Where available, the transaction record includes `block_timestamp` in Unix seconds, top-level `data` (calldata or creation initcode), `value` in decimal wei, `gas_used` in decimal gas units and `return_data` from the trace. Check `success` to distinguish return bytes from revert bytes. An empty byte string is `0x`. Older records can omit these fields. Preserve missing values as unknown.

Block bounds are inclusive. `strict=true` returns 409 on incomplete coverage of the requested range. Without strict mode, a partial response can be empty even when matching activity exists. Check range-level `complete` separately from the global `coverage.complete`. For pagination, keep the same bounds, omit offset and pass `next_cursor` as `cursor` while more pages are available. Restart after a revision conflict. Recheck block hashes if the chain reorganizes.

`direction=out` selects the initiating context and `in` selects the target. Use `kind=call` for call frames, `access` for state accesses or `all` for both. The empty path denotes a root and a child extends its parent's path. Delegation can run code at `to` using storage at `context`. An attempted call may have no code steps. A successful child may still be rolled back by an ancestor. Inspect `entered`, `success` and `reverted`. The index cannot see off-chain reads by other clients or guarantee future call targets.

## Reliable demand jobs in 0.5.0

Check `GET /capabilities` with the service key that will submit the work. The response describes its scopes, limits and configured cost units. Check `GET /ready` separately for provider availability. The optional `X-DCN-Project` header must match the configured project.

For one confirmed block, use the helper above, `chain_id` and a confirmed `height`. Save a unique key and the whole request durably **before the first POST**. The fixed key and caps below illustrate one local run. A key with `follow` or `admin` is required. The server counts primary and reference attempts together, including retries, failed calls and anchor checks on cache hits. Keep both caps within your budget.

```js
const capabilities = await request("/capabilities")
if (!capabilities.demand.submit) throw Error("Demand submission unavailable")
const job = {
  chain_id, height, method: "trace_block", async: true,
  idempotency_key: "local-trace-run-001", max_rpc_calls: 12, max_rpc_cu: 1000
}
let page = await request("/demand", job)
while (page.job_id) {
  await new Promise(resolve => setTimeout(resolve, page.retry_after_seconds * 1000))
  page = await request("/demand?job_id=" + encodeURIComponent(page.job_id))
}
console.log(page.checked, page.anchor_hash, page.items)
```

New jobs return 202 immediately with `async: true`. Omit `async` to wait up to 20 seconds, or use `false` to wait until completion. A 202 includes `Retry-After` in seconds. On a lost response, repeat the saved POST with the same credential and key during retention. A replay returns the active job, original result or terminal error without issuing more RPC calls. Changing `async` is safe. Changing the normalized query or either cap returns 409 `idempotency_conflict`. Different keys create separate jobs. Without a key, identical active requests can share work, and later submissions can run again.

Log `response.headers.get("X-Request-Id")` and `response.headers.get("X-DCN-Job-Id")` in the HTTP helper before handling errors. The service generates a fresh request ID for each attempt. A recognized demand job keeps its ID. To investigate a lost reply, look up an accepted submit, join, replay or cancel request ID, or list the submitting credential’s recent jobs. Poll requests create no receipts.

```js
const recent = await request("/jobs?limit=10")
if (recent.next_before !== null) {
  console.log(await request("/jobs?limit=10&before=" + recent.next_before))
}
async function inspectJob(requestId) {
  const match = await request("/jobs?request_id=" + encodeURIComponent(requestId))
  return request("/jobs?job_id=" + encodeURIComponent(match.job_id))
}
async function cancelJob(jobId) {
  return request("/cancel", { job_id: jobId })
}
```

`GET /jobs` returns HTTP 200 for a known job, even if its `http_status` records a failure. The detail shows up to 100 recent receipts. The journal holds 50,000 jobs and the latest 100,000 receipts across credentials. The original submit ID remains searchable until expiry. Jobs and key bindings expire 24 hours after completion. Successful first pages share 64 MiB. If the oldest page was evicted, polling or replay returns 409 `job_result_evicted` and the summary remains available. A 404 `job_not_found` can indicate expiry, an unknown ID or a different credential.

Each job debit is recorded before dispatch. A crash may therefore leave a debit for an attempt the provider never received. Treat the counters as conservative consumption estimates. On restart, only jobs with no recorded debit, a matching owner and no recovery hold can resume. Admission and budget checks apply again. Check `rpc_calls`, `reference_calls`, `rpc_cu` and `code` before deciding whether to start a new job after 409 `job_interrupted` or 429 `job_budget_exceeded`. A new key authorizes fresh work.

Cancellation stops further debits for everyone sharing the job. A previously authorized call may finish. Prior debits and writes remain. Repeating cancellation preserves the terminal state. Polling a cancelled job returns 409 `job_cancelled`.

For additional pages, use `read` and `GET /demand` with the original scope, `chain_id` and the returned cursor. This reads the local cache with `checked=false`. Provider-reported traces always have `complete=false`.

## Monitoring

The `monitor` scope grants access to `GET /health`, `GET /ready`, `GET /metrics` and `GET /capabilities`. Use health for frequent local checks. An event-only follower checks the event index independently of execution-history coverage. On-demand probes validate a known block with both methods. A temporary provider limit exposes `retry_after_seconds` when available. Resolve `rpc_access_denied` and `rpc_quota_exceeded` before retrying. Readiness consumes RPC allowances and may return HTTP 200 with `ready=false`. Inspect `reason`, `alerts` and, in on-demand mode, `trace_methods`. Metrics reads local state, including `queue.demand`, the last trace timestamps and the indexed block age when events are enabled.

Check `queue.demand.durable` for journal support and `queue.demand.store_healthy` for persistence failures. When the journal needs recovery, readiness returns 503 `job_store_unavailable`. Inspect `queue.cache_reads` for cached requests rejected at capacity or after waiting too long.

When split budgets are configured, inspect each entry in `rpc_budget.providers` separately. The account totals include usage from other projects sharing the same ledger. The client list covers this project. Active reservations consume available headroom. Check the provider and client limits before resubmitting work after a quota refusal.

## Recovery and evidence in 0.4.0

Check the project, capabilities and probes in `GET /ready` before using a feature. An unavailable trace provider can leave ordinary reads available. Inspect `catalogue_anchor` for the verified catalogue height and hash. An absent anchor gives no such assurance. The health endpoint only reports configuration. Operators can inspect `queue` and `rpc_total` in `GET /metrics`. Counts include the primary and control connections and index worker.

Generate and persist a unique `idempotency_key` for each logical operation before preparing a transaction. Only the development chain 31337 permits omitting this key. Retry preparation with identical input and the original key. Spell overloaded methods with their canonical ABI signatures, such as `set(uint256)`. A recorded snapshot is available through `POST /status` with `chain_id` and exactly one of `id` or `idempotency_key`. Use `POST /confirm` to reconcile an external broadcast by ID and hash. If the hash remains unknown, reconcile it with the wallet. For a deliberate retry, pass the identical signed bytes and ID to `POST /send` with `retry_unknown` equal to the latest `attempts` count. This acknowledges one unresolved attempt and can re-submit a previously signed transaction after proposal expiry. A stale attempt count can produce `retry_conflict`. Do not prepare another transaction to resolve an uncertain response. Treat an artifact hash supplied by the deployer as a declaration.

Before signing, send `POST /status` with `chain_id`, preparation `id` and `preflight: true`. Check the returned proposal against the original, including every transaction field. A successful check confirms the observed balance, nonce, eligibility and relay setting at that moment. The service rechecks when sending. A pending attempt requires reconciliation.

History and simulations report `evidence_source`. With a control node, the service compares both executions for the same block. In single-node development the evidence comes from the primary alone. `oldest_gap_seconds` measures the time since an outstanding gap was recorded.

For simulation of a prepared write or deployment, pass `chain_id`, `intent_id` (the preparation ID) and optionally `block` to `POST /simulate`. Review the assumptions and block identity. The selected sender balance must cover the value and gas limit at the maximum fee, otherwise the service returns HTTP 409 `insufficient_funds`. The response reports `assumptions.balance` and `assumptions.max_total_cost` as decimal strings in wei. Explorer calls can have different sender, gas and fee context. The chain state may change before execution.

Read `GET /watch` for the role's `start_hash` and `version`. Send both as `expected_hash` and `expected_version` alongside `chain_id`, `address`, `role` and `action` to `POST /watch`. With `disable`, omit any start block and rule. With `reanchor`, supply `from_block`. With `replace`, supply `from_block`, `abi` and one `dependency` whose role matches the request. Re-read the version after each decision, including changes at the same hash. Wait for coverage and inspect `anchor` on graph and watch responses. Each edge carries the role version that recorded it.

Use `GET /creations?chain_id=31337&strict=true` to find observed deployments, including contracts created outside this service. Filter by `creator`, `address`, `used` or `selector`. For example, `GET /creations?chain_id=31337&selector=0x12345678&selector_scope=usage&strict=true` finds successful later direct transactions with that calldata prefix. Use `selector_scope=creation` for the outer transaction that created a contract. The default `any` includes either match. The item’s `selector` always describes creation and `matched_usage` refers to a later direct call matching the filter. A prefix cannot establish a unique ABI signature. The broader `used` flag includes successful inner calls with no available selector. Rolled back calls do not count. A false value on an incomplete index leaves open the possibility of unobserved usage.

Creation evidence carries `source=execution_index`. Optional `metadata` comes from the operator's declaration for that exact address, block and hash. It has its own source, revision, version and digest. Inspect the frame and rollback status before attributing creation. The creator does not establish authorship. A write's `value` in a storage access is a word, not evidence that an address was called. Where a receipt exists but a trace is pending, request `GET /execution` with `receipt_only=true` to see the receipt without frames.

For a deliberate fee replacement of a pending transaction use a new idempotency key and set `replace_id` to the earlier preparation ID. Preserve the original transaction content. Review the new proposal, compare the nonce, data and caps, and authorize separately.

### Local trace graph

After obtaining a demand page, request the same evidence in either direction with
`GET /dependencies/{address}?chain_id=1&scope=demand&direction=in&from_block=26679958&to_block=26679958&depth=1`.
The corresponding `GET /observations/{address}` accepts the same parameters except depth.
Both queries read only the local database. Use the same query and the returned cursor to continue.
After HTTP 409 with `stale_cursor`, restart pagination. For the registered roles or execution index,
omit scope and use the original endpoint parameters.

Match `evidence_id` across a frame, its observation and the edge pointing from caller to target.
Each ID names a chain, block hash, transaction hash and trace path. A rollback remains visible.
A null rollback flag means a filtered report lacked the complete parent path. An edge at depth
two may come from another transaction. Its `parent_evidence_id` identifies the preceding hop.
Use the block, transaction and trace path to reason about execution order.

The cache can contain incidental matches from other addresses. `cache_coverage` reports the
portion of the requested root interval explicitly cached for that direction. Even a covered
range has `complete=false`. Missing declarations, zero reported calls, missing snapshots and
expired cursors are distinct outcomes. An observed address may be an externally owned account.

## Managed access (optional Services profile)

Authenticate with a wallet session at the Services API and create a project and a key under
`/services/developer/projects`. Send its ID in `X-DCN-Project` and the one-time key in
`X-DCN-Contracts-Key`. A bearer session does not grant Chain access. The HTTPS team proxy
accepts only this restricted subset. Operator keys remain on the internal listener.

- `read` allows GET capabilities, cached demand reads and dependencies or observations
  with `scope=demand`. The Ethereum cache is shared. Job history is private.
- `read` plus `follow` also allows demand POST, demand polling, jobs and cancellation.
  Only the same logical key can replay an idempotency key or inspect its job.
  Rotation retains that key ID and spend. Work pinned to an old version cannot start a new RPC.
- Each authorized RPC attempt records its CU and simulated price at dispatch, even if a
  provider fails. A cache hit or replay without an RPC adds no usage. Check account,
  project and key limits for `team_budget_exceeded` (429). Limits renew on UTC boundaries.
  A 403 `team_key_inactive` stops prior work. A 503 `team_unavailable` means the meter
  cannot authorize the operation. Query the stored job before submitting new work.

## Evidence and quality

Submit a normal job with `verify_traces: true` to require two matching reports.
The configured reference must use an independent upstream. Matching reports
cannot prove global completeness. A single-source cache entry cannot satisfy
this option. Keep both new inputs stable when retrying with an idempotency key.
For an implementation timeline include `proxy_address` with each desired
confirmed end height. State reads are metered on the primary. A gap does
not establish that an implementation was unchanged.

Read `dependencies/{address}?chain_id=1&scope=demand&direction=out&from_block=10&to_block=13&quality=true`.
Use `edges` for executions, `quality.static_edges` for direct configured and
sampled links, and `quality.proxy_history` for point observations. Merge
on chain and address, preserving each evidence kind. Trace coverage is
root-specific. Times are local capture times in Unix seconds. Zero results
never establish non-use. License strings come from the compiler metadata
of locally bound artifacts. Null means unknown.
