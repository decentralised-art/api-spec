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
  kind: "deploy", chain_id, from, name: "Patch", abi, bytecode,
  args: [first],
  dependencies: [{
    role: "source", getter: "source()",
    event: "SourceChanged(address)", field: "next"
  }]
})
console.log(prepared)
```

The example uses a placeholder target. Replace it with a real development contract address to link two pieces. Provide all imported sources in the same compile request. You can also skip compilation and supply linked creation bytecode. To deploy complete initcode, pass `abi: []` and omit `args`.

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

Repeat the confirmation request while pending. A reverted transaction does not create a catalogue entry. Inspect catalogue_status, observation_status and warnings separately from the transaction outcome. The catalogue covers deployments confirmed through this service.

## Read, reconnect and inspect history

```js
const query = "?chain_id=" + chain_id
const details = await request("/deployments/" + to + query)
const current = await request("/call", { chain_id, to, method: "source()" })
console.log(current.result[0], current.block_number)

const change = await request("/prepare", {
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

## Recovery and evidence in 0.3.0

Check `GET /ready` before using a feature. The health endpoint only reports configuration. Operators can inspect `GET /metrics`.

Generate and persist a unique `idempotency_key` for each logical operation before preparing a transaction. Retry only with identical input and the original key. A recorded snapshot is available through `POST /status` with `chain_id` and exactly one of `id` or `idempotency_key`. Use `POST /confirm` to reconcile an external broadcast by ID and hash. An unknown outcome is not permission to spend again. Treat an artifact hash supplied by the deployer as a declaration.

For simulation of a prepared write or deployment, pass `chain_id`, `intent_id` (the preparation ID) and optionally `block` to `POST /simulate`. Review the assumptions and block identity. Explorer calls can have different sender, gas and fee context. The chain state may change before execution.

Read `GET /watch` for the role's `start_hash`. Send `chain_id`, `address`, `role`, `expected_hash` and `action` to `POST /watch`. Use `disable` or `reanchor` with a new `from_block` for reanchoring. Wait for the new coverage before drawing conclusions.

Use `GET /creations?chain_id=31337&strict=true` to find observed deployments, including contracts created outside this service. Optional filters include `creator`, `address` and outer `selector`. Inspect the frame and rollback status before attributing creation. The creator does not establish authorship. A write's `value` in a storage access is a word, not evidence that an address was called. Where a receipt exists but a trace is pending, request `GET /execution` with `receipt_only=true` to see the receipt without frames.

For a deliberate fee replacement of a pending transaction use a new idempotency key and set `replace_id` to the earlier preparation ID. Preserve the original transaction content. Review the new proposal, compare the nonce, data and caps, and authorize separately.
