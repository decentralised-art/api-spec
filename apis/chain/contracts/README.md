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

Review the code and independently verify the encoded transaction before signing. Check the chain, sender, recipient (absent for deployment), calldata, nonce, value, gas limit, both fee fields and `max_cost`. Use decimal strings for wei amounts and large integer arguments. A preparation reserves no nonce.

Sign the exact type-2 transaction in a local wallet with an empty access list. Save `prepared.id` and the signed transaction hash before broadcasting. Either broadcast through your wallet or submit the signed bytes to `POST /send` as `{ id: prepared.id, raw_tx }` before `expires_at`. If submission times out, check the hash before retrying.

```js
// Set tx_hash to the hash from the wallet or /send.
const receipt = await request("/confirm", { id: prepared.id, tx_hash })
if (receipt.status !== "mined") throw Error(receipt.status)
const to = receipt.contract_address
```

Repeat the confirmation request while pending. A reverted transaction does not create a catalogue entry. A successful confirmation records the deployment and its dependency rules. The catalogue covers deployments confirmed through this service.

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

Snapshots describe the indexed state at the end of the requested block. History covers direct links only. Check `truncated` for the 500-edge limit and `failed` for watcher problems. The reported `tip` is the highest synchronization target reached by the watcher. Individual roles can lag behind.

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
