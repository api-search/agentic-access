---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 47
api_specs:
- filename: sochain-account-api-openapi.yml
  format: yaml
  label: SoChain Account API
  slug: sochain-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-account-api-openapi.yml
- filename: sochain-addresses-api-openapi.yml
  format: yaml
  label: SoChain Addresses API
  slug: sochain-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-addresses-api-openapi.yml
- filename: sochain-blocks-api-openapi.yml
  format: yaml
  label: SoChain Blocks API
  slug: sochain-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-blocks-api-openapi.yml
- filename: sochain-buckets-api-openapi.yml
  format: yaml
  label: SoChain Buckets API
  slug: sochain-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-buckets-api-openapi.yml
- filename: sochain-charts-api-openapi.yml
  format: yaml
  label: SoChain Charts API
  slug: sochain-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-charts-api-openapi.yml
- filename: sochain-network-price-api-openapi.yml
  format: yaml
  label: SoChain Network & price API
  slug: sochain-network-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-network-price-api-openapi.yml
- filename: sochain-sochain-api-api-openapi.yml
  format: yaml
  label: SoChain SoChain API
  slug: sochain-sochain-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-sochain-api-api-openapi.yml
- filename: sochain-transactions-api-openapi.yml
  format: yaml
  label: SoChain Transactions API
  slug: sochain-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-transactions-api-openapi.yml
- filename: sochain-webhooks-api-openapi.yml
  format: yaml
  label: SoChain Webhooks API
  slug: sochain-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 47
  safety-critical: 1
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: SoChain Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /webhooks/{id}/addresses
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{id}/test
operation_count: 61
overview: 'SoChain exposes 61 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 47 read, 12 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SoChain
provider_slug: sochain
slug: sochain-agentic-access
source_filename: sochain-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/sochain-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 61\n  by_action_class:\n    connected: 47\n    acting: 14\n  by_consequence:\n    read: 47\n    write: 12\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /\n  method: get\n  operationId: api_root\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance/{network}/{address}\n  method: get\n  operationId: get_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /address_summary/{network}/{address}\n  method: get\n  operationId: get_address_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/{network}/{address}/{page}\n  method: get\n  operationId: get_transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/{network}/{address}\n  method: get\n  operationId: get_transactions_page_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction_counts/{network}/{address}\n  method: get\n  operationId: get_transaction_counts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unspent_outputs/{network}/{address}/{page}\n\
  \  method: get\n  operationId: get_unspent_outputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unspent_outputs/{network}/{address}\n  method: get\n  operationId: get_unspent_outputs_page_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /is_valid_address/{network}/{address}\n  method: get\n  operationId: is_valid_address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction/{network}/{hash}\n  method: get\n  operationId: get_transaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction_status/{network}/{hash}\n  method: get\n  operationId: get_transaction_status\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /block/{network}/{hash_or_height}\n  method: get\n  operationId: get_block\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latest_blocks_summary/{network}\n  method: get\n  operationId: get_latest_blocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /best_block_hash/{network}\n  method: get\n  operationId: get_best_block_hash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network_info/{network}\n  method: get\n  operationId: get_network_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price/{network}\n  method: get\n  operationId: get_price\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price/{network}/{unix_timestamp}\n  method: get\n  operationId: get_price_at\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support\n  method: post\n  operationId: contact_support\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account_info\n  method: get\n  operationId: get_account_info\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charts/{network}/{series}/{interval}\n  method: get\n  operationId: get_chart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets\n  method: get\n  operationId: list_buckets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets\n  method: post\n  operationId: create_bucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{bucket}\n  method: get\n  operationId: get_bucket\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{bucket}\n  method: delete\n  operationId: delete_bucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{bucket}/addresses\n  method: post\n  operationId: add_bucket_addresses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{bucket}/addresses\n  method: delete\n  operationId: remove_bucket_addresses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{bucket}/addresses\n  method: get\n  operationId: list_bucket_addresses_page_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{bucket}/addresses/{page}\n  method: get\n  operationId: list_bucket_addresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{bucket}/balance\n  method: get\n  operationId: get_bucket_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{bucket}/exposure\n  method: get\n  operationId: get_bucket_exposure\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{bucket}/summary\n  method: get\n  operationId: get_bucket_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{bucket}/transactions\n  method: get\n  operationId: list_bucket_transactions_page_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{bucket}/transactions/{page}\n  method: get\n  operationId: list_bucket_transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{bucket}/unspent_outputs\n  method: get\n  operationId: list_bucket_unspent_outputs_page_1\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{bucket}/unspent_outputs/{page}\n  method: get\n  operationId: list_bucket_unspent_outputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: list_webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: create_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: get\n  operationId: get_webhook\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: patch\n  operationId: update_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: delete_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/addresses\n  method: post\n  operationId: add_webhook_addresses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/addresses\n  method: delete\n  operationId: remove_webhook_addresses\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /webhooks/{id}/transactions\n  method: post\n  operationId: add_webhook_transactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/deliveries\n  method:\
  \ get\n  operationId: list_webhook_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}/test\n  method: post\n  operationId: test_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/verify\n  method: post\n  operationId: verify_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rich_list/{network}\n  method: get\n\
  \  operationId: get_rich_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address_rank/{network}/{address}\n  method: get\n  operationId: get_address_rank\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance_history/{network}/{address}\n  method: get\n  operationId: get_balance_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address_poisoning/{network}/{address}\n  method: get\n  operationId: get_address_poisoning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address_counterparties/{network}/{address}\n  method: get\n  operationId: get_counterparties\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address_safety/{network}/{address}\n  method: get\n  operationId: check_address_safety\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction_risk/{network}/{txid}\n  method: get\n  operationId: assess_transaction_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utxo_hygiene/{network}/{address}\n  method: get\n  operationId: get_utxo_hygiene\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{bucket}/utxo_hygiene\n  method: get\n  operationId: get_bucket_utxo_hygiene\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signature_audit/{network}/tx/{txid}\n  method: get\n  operationId: audit_tx_signatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signature_audit/{network}/{address}\n  method: get\n  operationId: audit_address_signatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum_exposure/{network}\n  method: get\n  operationId: get_quantum_exposure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /key_exposure/batch\n  method: post\n  operationId: batch_key_exposure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /key_exposure/{network}/{address}\n  method: get\n  operationId: get_key_exposure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pq/{network}/transactions\n  method: get\n  operationId: get_pq_transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sochain/agentic-access/sochain-agentic-access.yml
summary_line: 61 operations · 14 acting · 1 human-in-the-loop
tags:
- Company
- Blockchain
- Bitcoin
- Cryptocurrency
- Blockchain Explorer
- Litecoin
- Dogecoin
- Zcash
- Webhook
- MCP
---
