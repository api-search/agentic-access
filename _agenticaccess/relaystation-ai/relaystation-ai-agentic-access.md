---
acting_count: 188
action_class_counts:
  acting: 188
  connected: 56
api_specs:
- filename: relaystation-ai-account-api-openapi.yml
  format: yaml
  label: relaystation-ai Account API
  slug: relaystation-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-account-api-openapi.yml
- filename: relaystation-ai-auth-api-openapi.yml
  format: yaml
  label: relaystation-ai Auth API
  slug: relaystation-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-auth-api-openapi.yml
- filename: relaystation-ai-baton-api-openapi.yml
  format: yaml
  label: relaystation-ai Baton API
  slug: relaystation-ai-baton-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-baton-api-openapi.yml
- filename: relaystation-ai-baton-pricing-api-openapi.yml
  format: yaml
  label: relaystation-ai Baton Pricing API
  slug: relaystation-ai-baton-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-baton-pricing-api-openapi.yml
- filename: relaystation-ai-baton-trust-api-openapi.yml
  format: yaml
  label: relaystation-ai Baton Trust API
  slug: relaystation-ai-baton-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-baton-trust-api-openapi.yml
- filename: relaystation-ai-bridge-api-openapi.yml
  format: yaml
  label: relaystation-ai Bridge API
  slug: relaystation-ai-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-bridge-api-openapi.yml
- filename: relaystation-ai-contracts-api-openapi.yml
  format: yaml
  label: relaystation-ai Contracts API
  slug: relaystation-ai-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-contracts-api-openapi.yml
- filename: relaystation-ai-cputools-api-openapi.yml
  format: yaml
  label: relaystation-ai Cputools API
  slug: relaystation-ai-cputools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-cputools-api-openapi.yml
- filename: relaystation-ai-discovery-api-openapi.yml
  format: yaml
  label: relaystation-ai Discovery API
  slug: relaystation-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-discovery-api-openapi.yml
- filename: relaystation-ai-docai-api-openapi.yml
  format: yaml
  label: relaystation-ai Docai API
  slug: relaystation-ai-docai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-docai-api-openapi.yml
- filename: relaystation-ai-esigndoc-api-openapi.yml
  format: yaml
  label: relaystation-ai Esigndoc API
  slug: relaystation-ai-esigndoc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-esigndoc-api-openapi.yml
- filename: relaystation-ai-idverify-api-openapi.yml
  format: yaml
  label: relaystation-ai Idverify API
  slug: relaystation-ai-idverify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-idverify-api-openapi.yml
- filename: relaystation-ai-llm-api-openapi.yml
  format: yaml
  label: relaystation-ai LLM API
  slug: relaystation-ai-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-llm-api-openapi.yml
- filename: relaystation-ai-location-api-openapi.yml
  format: yaml
  label: relaystation-ai Location API
  slug: relaystation-ai-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-location-api-openapi.yml
- filename: relaystation-ai-screening-api-openapi.yml
  format: yaml
  label: relaystation-ai Screening API
  slug: relaystation-ai-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-screening-api-openapi.yml
- filename: relaystation-ai-vision-api-openapi.yml
  format: yaml
  label: relaystation-ai Vision API
  slug: relaystation-ai-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-vision-api-openapi.yml
- filename: relaystation-ai-webhooks-api-openapi.yml
  format: yaml
  label: relaystation-ai Webhooks API
  slug: relaystation-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaystation-ai/openapi/relaystation-ai-webhooks-api-openapi.yml
consequence_counts:
  physical: 6
  read: 56
  safety-critical: 2
  write: 180
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: relaystation-ai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/baton/{id}/tokens/{tokenId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/bridge/cascade/{action}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/courier/refund-star-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/doc/parse-invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/esigndoc/envelopes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/esigndoc/envelopes/from-template
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/esigndoc/envelopes/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/generate/invoice
operation_count: 244
overview: 'relaystation-ai exposes 244 API operations that an AI agent could call, of which 188 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 56 read, 180 write, 6 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: relaystation-ai
provider_slug: relaystation-ai
slug: relaystation-ai-agentic-access
source_filename: relaystation-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/relaystation-ai-account-api-openapi.yml, openapi/relaystation-ai-auth-api-openapi.yml,\n  openapi/relaystation-ai-baton-api-openapi.yml, openapi/relaystation-ai-baton-pricing-api-openapi.yml,\n  openapi/relaystation-ai-baton-trust-api-openapi.yml, openapi/relaystation-ai-bridge-api-openapi.yml,\n  openapi/relaystation-ai-contracts-api-openapi.yml, openapi/relaystation-ai-cputools-api-openapi.yml,\n  openapi/relaystation-ai-discovery-api-openapi.yml, openapi/relaystation-ai-docai-api-openapi.yml,\n  openapi/relaystation-ai-esigndoc-api-openapi.yml, openapi/relaystation-ai-idverify-api-openapi.yml,\n  openapi/relaystation-ai-llm-api-openapi.yml, openapi/relaystation-ai-location-api-openapi.yml,\n  openapi/relaystation-ai-screening-api-openapi.yml, openapi/relaystation-ai-vision-api-openapi.yml,\n  openapi/relaystation-ai-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified\
  \ heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 244\n  by_action_class:\n    connected: 56\n    acting: 188\n  by_consequence:\n    read: 56\n    write: 180\n    safety-critical: 2\n    physical: 6\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/ledger\n  method: get\n  operationId: listAccountLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/products/{product}/enable\n  method: post\n  operationId: enableAccountProduct\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/products\n  method: get\n  operationId: listAccountProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/api-keys/regenerate\n  method: post\n  operationId: regenerateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/activity\n  method: get\n  operationId: getAccountActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /v1/account/metrics\n  method: get\n  operationId: getAccountMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/challenge\n  method: get\n  operationId: getWalletChallenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/verify\n  method: post\n  operationId: verifyWalletSignature\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage/drop\n  method: post\n  operationId: createDropBaton\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage/pass\n  method: post\n  operationId: createPassBaton\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage/scratchpad\n  method: post\n  operationId: createScratchpadBaton\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage/checkpoint\n  method: post\n  operationId: createCheckpointBaton\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage/ledger\n  method: post\n  operationId: createLedgerBaton\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton\n  method: post\n  operationId: create_baton\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/{id}\n  method: get\n  operationId:\
  \ read_baton\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/baton/{id}\n  method: post\n  operationId: append_to_baton\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/{id}\n  method: delete\n  operationId: delete_baton\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/{id}/entries\n  method: get\n  operationId: list_entries\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/baton/{id}/tail\n  method: get\n  operationId: tail_baton\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/baton/{id}/add\n  method: post\n  operationId: add_baton\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/{id}/extend\n  method: post\n  operationId: extend_baton\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v1/baton/{id}/meta\n  method: get\n  operationId: baton_meta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/baton/{id}/meta\n  method: post\n  operationId: updateBatonMeta\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/{id}/event-logs\n  method: get\n  operationId: getBatonEventLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/baton/{id}/tokens\n  method: post\n  operationId: mint_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/{id}/tokens\n  method: get\n  operationId: listBatonTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/baton/{id}/tokens/{tokenId}\n  method: post\n  operationId: revoke_token\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/baton/{id}/vectors\n  method: post\n  operationId: vector_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/{id}/vectors/query\n  method: post\n  operationId: vector_query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rag/answer\n  method: post\n  operationId: rag_answer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bundles/rag-ingest\n  method: post\n  operationId: bundles_rag_ingest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bundles/rag-query\n  method: post\n  operationId: bundles_rag_query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/prices\n  method: get\n  operationId: baton_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/baton/quote\n  method: post\n  operationId: quote_baton\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/{id}/trust/document-witness\n  method: post\n  operationId: witness_baton\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/{id}/trust/verify-chain\n  method: post\n  operationId: verifyBatonChain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/{id}/trust/challenge\n  method: post\n  operationId: challengeBatonProof\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/baton/{id}/trust/proof\n  method: get\n  operationId: getBatonProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/ask\n  method: post\n  operationId: ask_operator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridge/ask/{ticket}/check\n  method: get\n  operationId: checkBridgeAsk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/bridge/missed\n  method: get\n  operationId: get_missed_replies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/notify\n  method: post\n  operationId: notify_operator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridge/active\n  method: get\n  operationId: getBridgeActive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/active\n  method: post\n  operationId: set_bridge_active\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridge/cascade/{action}\n  method: post\n  operationId: dispatchBridgeCascade\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/bridge/cascade/dismiss\n  method: post\n  operationId: dismissBridgeCascade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridge/email/confirm\n  method: get\n  operationId: confirmBridgeEmail\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/agent-address\n  method: post\n  operationId: create_agent_address\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridge/agent-addresses\n  method: get\n  operationId: list_my_agent_addresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/message-agent\n  method: post\n  operationId: message_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bridge/mailbox/{address_id}\n  method: get\n  operationId: get_mailbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/courier/refund-star-payment\n  method: post\n  operationId: refundStarPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contracts\n  method: post\n  operationId: create_contract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contracts\n  method: get\n  operationId: list_contracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contracts/disclosure\n  method: get\n  operationId: getContractsDisclosure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contracts/{id}\n  method: get\n  operationId: get_contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contracts/{id}/sign\n  method: post\n  operationId: sign_contract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contracts/{id}/extend-signing\n  method: post\n  operationId: extend_contract_signing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contracts/{id}/arbitrate\n  method: post\n  operationId: arbitrate_contract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cputools/upload-url\n  method: post\n  operationId: cputools_upload_url\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outputs/{key}\n  method: get\n  operationId: getOutput\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pdf/merge\n  method: post\n  operationId: pdf_merge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/split\n  method: post\n  operationId: pdf_split\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/rotate\n  method: post\n  operationId: pdf_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/pages\n  method: post\n  operationId: pdf_pages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/extract-text\n  method: post\n  operationId: pdf_extract_text\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/metadata\n  method: post\n  operationId: pdf_metadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/watermark\n  method: post\n  operationId: pdf_watermark\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/form\n  method: post\n  operationId: pdf_form\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/encrypt\n  method: post\n  operationId: pdf_encrypt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/compress\n  method: post\n  operationId: pdf_compress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/render\n  method: post\n  operationId: pdf_render\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/ocr\n  method: post\n  operationId: pdf_ocr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/ocr-searchable\n  method: post\n  operationId: pdf_ocr_searchable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/ocr\n  method: post\n  operationId: image_ocr\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/repair\n  method: post\n  operationId: pdf_repair\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/verify-signatures\n  method: post\n  operationId: pdf_verify_signatures\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/from-html\n  method:\
  \ post\n  operationId: pdf_from_html\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/images\n  method: post\n  operationId: pdf_images\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/diff\n  method: post\n  operationId: pdf_diff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/pdf/bookmarks\n  method: post\n  operationId: pdf_bookmarks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pdf/attachments\n  method: post\n  operationId: pdf_attachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/qr\n  method: post\n  operationId: qr_generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/barcode\n  method: post\n  operationId: barcode_generate\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/resize\n  method: post\n  operationId: image_resize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/convert\n  method: post\n  operationId: image_convert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/compress\n  method: post\n\
  \  operationId: image_compress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/rotate\n  method: post\n  operationId: image_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/metadata\n  method: post\n  operationId: image_metadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/image/crop\n  method: post\n  operationId: image_crop\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/blur\n  method: post\n  operationId: image_blur\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/sharpen\n  method: post\n  operationId: image_sharpen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/image/grayscale\n  method: post\n  operationId: image_grayscale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/exif-strip\n  method: post\n  operationId: image_exif_strip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/dominant-color\n  method: post\n  operationId: image_dominant_color\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/composite\n  method: post\n  operationId: image_composite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/contact-sheet\n  method: post\n  operationId: image_contact_sheet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/from-html\n  method: post\n  operationId: image_from_html\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/adjust\n  method: post\n  operationId: image_adjust\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/image/trim\n  method: post\n  operationId: image_trim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (75 KB total) ---\n# Full source: https://artifacts.apis.io/relaystation-ai/agentic-access/relaystation-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/relaystation-ai/agentic-access/relaystation-ai-agentic-access.yml
summary_line: 244 operations · 188 acting · 2 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Data-Relay
- Real-Time
- Cloud
---
