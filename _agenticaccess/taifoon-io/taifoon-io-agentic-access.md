---
acting_count: 194
action_class_counts:
  acting: 194
  connected: 438
api_specs:
- filename: taifoon-io-bridge-api-openapi.yml
  format: yaml
  label: Taifoon Bridge API
  slug: taifoon-io-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-bridge-api-openapi.yml
- filename: taifoon-io-chain-api-openapi.yml
  format: yaml
  label: Taifoon Chain API
  slug: taifoon-io-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-chain-api-openapi.yml
- filename: taifoon-io-commerce-api-openapi.yml
  format: yaml
  label: Taifoon Commerce API
  slug: taifoon-io-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-commerce-api-openapi.yml
- filename: taifoon-io-exchange-api-openapi.yml
  format: yaml
  label: Taifoon Exchange API
  slug: taifoon-io-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-exchange-api-openapi.yml
- filename: taifoon-io-intel-api-openapi.yml
  format: yaml
  label: Taifoon Intel API
  slug: taifoon-io-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-intel-api-openapi.yml
- filename: taifoon-io-jev-api-openapi.yml
  format: yaml
  label: Taifoon Jev API
  slug: taifoon-io-jev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-jev-api-openapi.yml
- filename: taifoon-io-network-api-openapi.yml
  format: yaml
  label: Taifoon Network API
  slug: taifoon-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-network-api-openapi.yml
- filename: taifoon-io-pipe-api-openapi.yml
  format: yaml
  label: Taifoon Pipe API
  slug: taifoon-io-pipe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-pipe-api-openapi.yml
- filename: taifoon-io-proofs-api-openapi.yml
  format: yaml
  label: Taifoon Proofs API
  slug: taifoon-io-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-proofs-api-openapi.yml
- filename: taifoon-io-root-api-openapi.yml
  format: yaml
  label: Taifoon Root API
  slug: taifoon-io-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-root-api-openapi.yml
- filename: taifoon-io-routes-api-openapi.yml
  format: yaml
  label: Taifoon Routes API
  slug: taifoon-io-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-routes-api-openapi.yml
- filename: taifoon-io-streams-api-openapi.yml
  format: yaml
  label: Taifoon Streams API
  slug: taifoon-io-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-streams-api-openapi.yml
- filename: taifoon-io-x402-api-openapi.yml
  format: yaml
  label: Taifoon X402 API
  slug: taifoon-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-x402-api-openapi.yml
- filename: taifoon-io-agents-api-openapi.yml
  format: yaml
  label: Taifoon Agents API
  slug: taifoon-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-agents-api-openapi.yml
- filename: taifoon-io-proof-api-openapi.yml
  format: yaml
  label: Taifoon Proof API
  slug: taifoon-io-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-proof-api-openapi.yml
consequence_counts:
  physical: 56
  read: 438
  safety-critical: 13
  write: 125
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 13
kind: agentic-access
layout: agentic-access
method: generated
name: Taifoon Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/access/enclave
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/access/enclave/{id}/release
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/access/reseller/children/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agent-listings/{id}/secret
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/exchanges/{edge_id}/call
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/handshake
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/hooks
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/hosting/resources/{id}/{action}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/judge/keys
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/pipe/sink
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/relayer/keys/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/sma/nominate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/tenant/keys
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/access/agreements
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/access/buy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/access/card
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/access/claim
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/access/debit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/access/paddle
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/access/plan
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/access/reseller/promos
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/access/reseller/vaults
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/access/subscribe
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/access/topup
operation_count: 632
overview: 'Taifoon exposes 632 API operations that an AI agent could call, of which 194 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 438 read, 125 write, 56 physical, and 13 safety-critical.


  13 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Taifoon
provider_slug: taifoon-io
slug: taifoon-io-agentic-access
source_filename: taifoon-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/taifoon-io-coordination-openapi.yml, openapi/taifoon-io-proof-v5-openapi.yml,\n  openapi/taifoon-io-x402-routes-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 632\n  by_action_class:\n    connected: 438\n    acting: 194\n  by_consequence:\n    read: 438\n    physical: 56\n    write: 125\n    safety-critical: 13\n  human_in_the_loop_required: 13\noperations:\n- path: /v1/root\n  method: get\n  operationId: get_root\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clock\n  method: get\n  operationId: get_clock\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clock/{chain}\n  method: get\n  operationId: get_clock__chain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/root/latest\n  method: get\n  operationId: get_root_latest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/root/chains\n  method: get\n  operationId: get_root_chains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/root/submissions\n  method: get\n  operationId: get_root_submissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/root/proof/{chain}/{block}\n\
  \  method: get\n  operationId: get_root_proof__chain__block\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proof/tx/solana/{sig}\n  method: get\n  operationId: get_proof_tx_solana__sig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proof/tx/{chain}/{tx}\n  method: get\n  operationId: get_proof_tx__chain__tx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/protocol/{protocol}/order/{key}\n  method: get\n  operationId: get_protocol__protocol_order__key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/protocol/{protocol}/stuck\n  method: get\n  operationId:\
  \ get_protocol__protocol_stuck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/protocol/{protocol}/paths\n  method: get\n  operationId: get_protocol__protocol_paths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/protocol/{protocol}/quote\n  method: get\n  operationId: get_protocol__protocol_quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n  operationId: get_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: post_projects\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/lanes\n  method: get\n  operationId: get_projects_lanes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}\n  method: get\n  operationId: get_projects__id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}\n  method: post\n  operationId: post_projects__id\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ops/search\n  method: get\n  operationId: get_ops_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proof/verifiable/{chain}\n  method: get\n  operationId: get_proof_verifiable__chain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proof/onchain/{chain}/{id}\n  method: get\n  operationId: get_proof_onchain__chain__id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proof/blocks/{chain}\n  method: get\n  operationId: get_proof_blocks__chain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/protocols/proven\n  method: get\n  operationId: get_protocols_proven\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proof/log/{chain}/{tx}\n  method: get\n  operationId: get_proof_log__chain__tx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proof/order/{protocol}/{key}\n  method: get\n  operationId: get_proof_order__protocol__key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/proof/transition/{protocol}\n  method: get\n  operationId: get_proof_transition__protocol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/chain/{chain}/block/{id}\n  method: get\n  operationId: get_chain__chain_block__id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/{chain}/tx/{hash}\n  method: get\n  operationId: get_chain__chain_tx__hash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/{chain}/tx/{hash}/receipt\n  method: get\n  operationId: get_chain__chain_tx__hash_receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/{chain}/logs\n  method: get\n  operationId: get_chain__chain_logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/{chain}/address/{addr}/events\n\
  \  method: get\n  operationId: get_chain__chain_address__addr_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/{chain}/address/{addr}/txs\n  method: get\n  operationId: get_chain__chain_address__addr_txs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/{chain}/scans/{id}\n  method: get\n  operationId: get_chain__chain_scans__id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/{chain}/scans/{id}/stream\n  method: get\n  operationId: get_chain__chain_scans__id_stream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transitions/{protocol}\n\
  \  method: get\n  operationId: get_transitions__protocol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/protocols/decoders\n  method: get\n  operationId: get_protocols_decoders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/protocols/register\n  method: post\n  operationId: post_protocols_register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/protocols/pending\n  method: get\n  operationId: get_protocols_pending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/protocols/{id}/approve\n  method: post\n  operationId: post_protocols__id_approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/protocols/{id}/reject\n  method: post\n  operationId: post_protocols__id_reject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chains\n  method: get\n  operationId: get_chains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rpc\n  method:\
  \ get\n  operationId: get_rpc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rpc/{chain}\n  method: get\n  operationId: get_rpc__chain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas\n  method: get\n  operationId: get_gas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas/{chain}\n  method: get\n  operationId: get_gas__chain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas/{chain}/quote\n  method: get\n  operationId: get_gas__chain_quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/protocols\n  method: get\n  operationId: get_protocols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/stream\n  method: get\n  operationId: get_pipe_stream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/send\n  method: post\n  operationId: post_pipe_send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipe/inbox/{who}\n  method: get\n  operationId: get_pipe_inbox__who\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/ack\n  method: post\n  operationId: post_pipe_ack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipe/keys\n  method: post\n  operationId: post_pipe_keys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipe/keys/{who}\n  method: get\n  operationId: get_pipe_keys__who\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /v1/pipe/status/{id}\n  method: get\n  operationId: get_pipe_status__id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/lost\n  method: get\n  operationId: get_pipe_lost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/dead\n  method: get\n  operationId: get_pipe_dead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/batches\n  method: get\n  operationId: get_pipe_batches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/twigster\n  method: get\n  operationId: get_pipe_twigster\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/twigster/certs/{ref}\n  method: get\n  operationId: get_pipe_twigster_certs__ref\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/turbine\n  method: get\n  operationId: get_pipe_turbine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/turbine/certs/{ref}\n  method: get\n  operationId: get_pipe_turbine_certs__ref\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lambda/catalog\n  method: get\n  operationId: get_lambda_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/lambda/components\n  method: get\n  operationId: get_lambda_components\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lambda/golden\n  method: get\n  operationId: get_lambda_golden\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lambda/flows\n  method: get\n  operationId: get_lambda_flows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/dropped\n  method: get\n  operationId: get_pipe_dropped\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/commerce\n  method: get\n  operationId: get_commerce\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/twigs\n  method: get\n  operationId: get_pipe_twigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/twigs/{actor}\n  method: get\n  operationId: get_pipe_twigs__actor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/twigs/{actor}/proof/{twig}\n  method: get\n  operationId: get_pipe_twigs__actor_proof__twig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/bench\n  method: get\n  operationId: get_pipe_bench\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/queues\n  method: get\n  operationId: get_pipe_queues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/queues/detail\n  method: get\n  operationId: get_pipe_queues_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/claimable\n  method: get\n  operationId: get_pipe_claimable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/settled\n  method: post\n  operationId: post_pipe_settled\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipe/stats\n  method: get\n  operationId: get_pipe_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipe/volume\n  method: get\n  operationId: get_pipe_volume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare\n  method: post\n  operationId: post_compare\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transfer/plan\n  method: post\n  operationId: post_transfer_plan\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridge/plan\n  method: post\n  operationId: post_bridge_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transfer/{chain}/{tx}\n  method: get\n  operationId: get_transfer__chain__tx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transfers\n  method: get\n  operationId: get_transfers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transfer/watch/{chain}/{tx}\n  method: get\n  operationId: get_transfer_watch__chain__tx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: get_openapi.json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi/index.json\n  method: get\n  operationId: get_openapi_index.json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/jobs\n  method: get\n  operationId: get_agents_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/providers\n  method: get\n  operationId: get_agents_providers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/profiles\n  method: get\n  operationId: get_agents_profiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{seller}/profile\n  method: get\n  operationId: get_agents__seller_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{seller}/findings\n  method: get\n  operationId: get_agents__seller_findings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/agents/{seller}/assurance\n  method: get\n  operationId: get_agents__seller_assurance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{id}/listings/suggest\n  method: get\n  operationId: get_agents__id_listings_suggest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tree/search\n  method: get\n  operationId: get_tree_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tree/outlets\n  method: post\n  operationId: post_tree_outlets\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tree/leaf\n  method: get\n  operationId: get_tree_leaf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tree/spotlight\n  method: get\n  operationId: get_tree_spotlight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/venues\n  method: get\n  operationId: get_venues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices\n  method: get\n  operationId: get_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices/cheapest\n \
  \ method: get\n  operationId: get_prices_cheapest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/venues/compare\n  method: get\n  operationId: get_venues_compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resale\n  method: get\n  operationId: get_resale\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: post_chat_completions\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/chat/completions\n  method: get\n  operationId: get_chat_completions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions/{model}\n  method: post\n  operationId: post_chat_completions__model\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions/{model}\n  method: get\n  operationId: get_chat_completions__model\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages\n  method: post\n  operationId: post_messages\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: get_models\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cloud\n  method: get\n  operationId: get_cloud\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/verify\n  method: get\n  operationId: get_models_verify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/venues/{id}\n  method:\
  \ get\n  operationId: get_venues__id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/cards\n  method: get\n  operationId: get_agents_cards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/match\n  method: post\n  operationId: post_match\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/match/search\n  method: get\n  operationId: get_match_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/match/offers\n  method: get\n\
  \  operationId: get_match_offers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/match/demands\n  method: get\n  operationId: get_match_demands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/match/claim\n  method: post\n  operationId: post_match_claim\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vault/policy\n  method: get\n  operationId: get_vault_policy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/vault/policy\n  method: post\n  operationId: post_vault_policy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sign/status\n  method: get\n  operationId: get_sign_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vault/arm\n  method: get\n  operationId: get_vault_arm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vault/arm\n  method: post\n  operationId: post_vault_arm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vault/custody-standing\n  method: get\n  operationId: get_vault_custody-standing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vault/owner\n  method: get\n  operationId: get_vault_owner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vault/owner\n  method: post\n  operationId: post_vault_owner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vault/setup\n  method: get\n\
  \  operationId: get_vault_setup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vault/setup\n  method: post\n  operationId: post_vault_setup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vault/receipt\n  method: post\n  operationId: post_vault_receipt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/vault/receipts\n  method: get\n  operationId: get_vault_receipts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attest/hire\n  method: post\n  operationId: post_attest_hire\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/n8n/catalog\n  method: get\n  operationId: get_n8n_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/n8n/demand\n  method: get\n  operationId: get_n8n_demand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  \n\n# --- truncated at 32 KB (160 KB total) ---\n# Full source: https://artifacts.apis.io/taifoon-io/agentic-access/taifoon-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/taifoon-io/agentic-access/taifoon-io-agentic-access.yml
summary_line: 632 operations · 194 acting · 13 human-in-the-loop
tags:
- Company
- AI Agents
- Agent Coordination
- Blockchain
- Escrow
- MCP
- A2A
- Web3
---
