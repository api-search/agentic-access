---
acting_count: 310
action_class_counts:
  acting: 310
  connected: 1258
api_specs:
- filename: pubfi-ai-account-routes-api-openapi.yml
  format: yaml
  label: PubFi Account Routes API
  slug: pubfi-ai-account-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-account-routes-api-openapi.yml
- filename: pubfi-ai-capabilities-api-openapi.yml
  format: yaml
  label: PubFi Capabilities API
  slug: pubfi-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-capabilities-api-openapi.yml
- filename: pubfi-ai-credit-auto-reload-routes-api-openapi.yml
  format: yaml
  label: PubFi Credit Auto Reload Routes API
  slug: pubfi-ai-credit-auto-reload-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-credit-auto-reload-routes-api-openapi.yml
- filename: pubfi-ai-docs-api-openapi.yml
  format: yaml
  label: PubFi Docs API
  slug: pubfi-ai-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-docs-api-openapi.yml
- filename: pubfi-ai-health-api-openapi.yml
  format: yaml
  label: PubFi Health API
  slug: pubfi-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-health-api-openapi.yml
- filename: pubfi-ai-mcp-api-openapi.yml
  format: yaml
  label: PubFi MCP API
  slug: pubfi-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-mcp-api-openapi.yml
- filename: pubfi-ai-operation-pricing-inventory-api-openapi.yml
  format: yaml
  label: PubFi Operation Pricing Inventory API
  slug: pubfi-ai-operation-pricing-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-operation-pricing-inventory-api-openapi.yml
- filename: pubfi-ai-registry-v2-api-openapi.yml
  format: yaml
  label: PubFi Registry v2 API
  slug: pubfi-ai-registry-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-registry-v2-api-openapi.yml
- filename: pubfi-ai-status-routes-api-openapi.yml
  format: yaml
  label: PubFi Status::routes API
  slug: pubfi-ai-status-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-status-routes-api-openapi.yml
- filename: pubfi-ai-usage-corrections-api-openapi.yml
  format: yaml
  label: PubFi Usage Corrections API
  slug: pubfi-ai-usage-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-usage-corrections-api-openapi.yml
- filename: pubfi-ai-x402-offer-receipt-api-openapi.yml
  format: yaml
  label: PubFi X402 Offer Receipt API
  slug: pubfi-ai-x402-offer-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pubfi-ai/openapi/pubfi-ai-x402-offer-receipt-api-openapi.yml
consequence_counts:
  physical: 19
  read: 1258
  safety-critical: 1
  write: 290
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: PubFi Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/billing-accounts/{billing_account_id}/api-keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing-accounts/{billing_account_id}/credit-auto-reload/payment-method-setups
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing-accounts/{billing_account_id}/purchases
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/koios/api/v1/credential_txs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/koios/api/v1/credential_utxos
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/orca/v2/solana/v2/solana/discover/vaults/history
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/api/scan/evm/token/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/api/scan/swork/member/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/api/scan/sxt/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/api/scan/tokengateway/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/api/scan/vector/daily
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/api/scan/vector/statistics
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/api/scan/vector/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/{network}/api/scan/evm/token/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/{network}/api/scan/swork/member/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/{network}/api/scan/sxt/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/{network}/api/scan/tokengateway/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/{network}/api/scan/vector/daily
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/{network}/api/scan/vector/statistics
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/gateway/subscan/{network}/api/scan/vector/transfer
operation_count: 1568
overview: 'PubFi exposes 1568 API operations that an AI agent could call, of which 310 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1258 read, 290 write, 19 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PubFi
provider_slug: pubfi-ai
slug: pubfi-ai-agentic-access
source_filename: pubfi-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/pubfi-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1568\n  by_action_class:\n    acting: 310\n    connected: 1258\n  by_consequence:\n    write: 290\n    read: 1258\n    safety-critical: 1\n    physical: 19\n  human_in_the_loop_required: 1\noperations:\n- path: /\n  method: post\n  operationId: mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/did.json\n  method: get\n  operationId: did_document\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/glama.json\n  method: get\n  operationId: glama_connector_ownership\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: mcp_manifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: oauth_protected_resource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /internal/v1/billing-accounts/{billing_account_id}/usage/{original_message_id}/corrections\n  method: post\n  operationId: create_usage_correction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: openapi_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readyz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference\n  method: get\n  operationId: reference\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/context\n  method: get\n  operationId: get_auth_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts\n  method: get\n  operationId: list_billing_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{billing_account_id}/api-keys\n  method: get\n  operationId: list_api_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{billing_account_id}/api-keys\n  method: post\n  operationId: create_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{billing_account_id}/api-keys/{id}\n  method: delete\n  operationId: delete_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/billing-accounts/{billing_account_id}/api-keys/{id}\n  method: patch\n  operationId: rename_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{billing_account_id}/billing\n\
  \  method: get\n  operationId: account_billing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{billing_account_id}/credit-auto-reload\n  method: get\n  operationId: get_credit_auto_reload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{billing_account_id}/credit-auto-reload\n  method: put\n  operationId: replace_credit_auto_reload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{billing_account_id}/credit-auto-reload/payment-method-setups\n  method: post\n  operationId: create_credit_auto_reload_payment_method_setup\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{billing_account_id}/credit-auto-reload/payment-method-setups/{setup_id}\n  method: get\n  operationId: get_credit_auto_reload_payment_method_setup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{billing_account_id}/credit-balance\n  method: get\n  operationId: account_credit_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{billing_account_id}/free-quotas\n  method: get\n\
  \  operationId: account_free_quotas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{billing_account_id}/purchase-offers\n  method: get\n  operationId: list_purchase_offers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{billing_account_id}/purchases\n  method: get\n  operationId: list_purchases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{billing_account_id}/purchases\n  method: post\n  operationId: create_purchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{billing_account_id}/purchases/{purchase_id}\n  method: get\n  operationId: get_purchase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{billing_account_id}/purchases/{purchase_id}/payment-documents/{document_action}\n  method: get\n  operationId: redirect_purchase_payment_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{billing_account_id}/usage\n  method: get\n  operationId: account_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capabilities\n\
  \  method: get\n  operationId: list_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capabilities/{capability_id}\n  method: get\n  operationId: get_capability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operation-pricing-inventory\n  method: get\n  operationId: get_operation_pricing_inventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: get_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status/gateway\n  method: get\n  operationId: get_gateway_status\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status/gateway/authority\n  method: get\n  operationId: get_gateway_status_authority\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status/probes/release-sweeps\n  method: post\n  operationId: begin_release_status_sweep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/status/probes/release-sweeps/{sweep_id}/complete\n  method: post\n  operationId: complete_release_status_sweep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /version\n  method: get\n  operationId: version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402\n  method: post\n  operationId: mcp_x402_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gateway/alternative-me/fng\n  method: get\n  operationId: registry_get_5b896532dec04c4ac4b2f3eb9413e457def69f6eaae95eec0091b023d8afc76d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/articles\n\
  \  method: get\n  operationId: registry_get_5cc383b58c3f135bf815d7848894e713a6cbed019d99d8e70abc7e3859633594\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/articles/latest\n  method: get\n  operationId: registry_get_4f09646ab94685bba411e08c0e2e7f1a53d0899402f07778aa52370c04a0e143\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/beefy-bridge/axelar/{sourceChainId}/{destChainId}\n  method: get\n  operationId: registry_get_01130fa025f37035aca6efa89c63a251882b728c5f729fe67062030ecaa1e084\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/boosts\n  method: get\n  operationId: registry_get_108c6cc8300e6e0e2d9669f5787d7c4b33e38423c3a9103bffeb8ca5dd2518ae\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/boosts/v2\n  method: get\n  operationId: registry_get_be3ae5b14f1ac2dd9e31fdcedb7c10a2bb5a18b46a52f1ed40918885459671f6\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/boosts/v2/{chainId}\n  method: get\n  operationId: registry_get_2ed97f5ad9ddd48d325fe2c48a058e142b0c19d430c5b500330455d1a75a622a\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/boosts/{chainId}\n  method: get\n  operationId: registry_get_efda1f8d7485a2fb53e55424a5c23e05526e7170f227b4866ed7e3cdb2c4469a\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/chains\n  method: get\n  operationId: registry_get_1cd5c898ddd831b97d32f5fc25a92498642028f4034d080102ff5b5a7aef6965\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/chains/{chainId}\n  method: get\n  operationId: registry_get_7ed1a5b652b097c74b6fb35196ce12e35145a5dd37e5046a5b3975320d7acd6f\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/clm-vaults\n  method: get\n  operationId: registry_get_6dc450b69d7b958a98bf0566efabe84b462d2c02751c8a3f8fbdd135caf5ec35\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/clm-vaults/{chainId}\n  method: get\n  operationId: registry_get_bea23697d97a325fdf9cfd1622bf56b1cc0f0756c8708883629019e88a74234e\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/config\n  method: get\n  operationId: registry_get_8dd8c496bc86f90f8436d2ce608fa4b723be929bee1d83908ba0be6ee7ae7732\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/config/{chainId}\n  method: get\n  operationId: registry_get_0c8ddc0707b86835899e5833c5b921675851b7311141897cf9094356905d172c\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/cow-dune-ltipp-merkl-campaigns\n  method: get\n  operationId: registry_get_7485e8229c76daf370af80040681ca42d97d7bb6b39ff9a5ace403a354ba0dac\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/cow-price-ranges\n  method: get\n  operationId: registry_get_af82f701bfc43fd85ae5d93654f79725189290decd1f00e767721b2e1b0f10ab\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/cow-vaults\n  method: get\n  operationId: registry_get_7df6c6943fe03ab2c679d087f596e2c1f1c8ed4ded7bb8a178d99ff75f2b379f\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/cow-vaults/id/{vaultId}\n  method: get\n  operationId: registry_get_79534390b00adf10c3cd1c313c2e6b8a6b831898913bc2e4d1c8c888e71f26c7\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/cow-vaults/{chainId}\n  method:\
  \ get\n  operationId: registry_get_66d2f68e6c17eca8239639ad4d98241827de1524e5c40cbe1595a76374ebb904\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/fees\n  method: get\n  operationId: registry_get_7690c5959628371216200ecc4c170e1cb03aa2252c71757fbdb5ba6c80e692cf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/geo/country\n  method: get\n  operationId: registry_get_d0793ceda99bf262d401c5fa144219ec77c8f4d7ca83c5455a70b144e7c6f91f\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/gov-vaults\n  method: get\n  operationId: registry_get_8e48a1252f9f020017c38be34c98c67eeb6543145b8002b87ff9b8106e9cd3bc\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/gov-vaults/id/{vaultId}\n  method: get\n  operationId: registry_get_4e83301084006e96b14aab82daedbea637682d3df7f6140272137735a0cba7c6\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/gov-vaults/{chainId}\n  method: get\n  operationId: registry_get_5f8493547024ea5877837fb8d69e0814bf59baea4c148f168a926b3c544de173\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/harvestable-vaults\n  method: get\n  operationId: registry_get_0d464ac9f3f914cf0688cb394c6ef5380bdda1236115fc0aef70499fb756d73b\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/harvestable-vaults/id/{vaultId}\n  method: get\n  operationId: registry_get_5025ac62338969c8b892f523c53817a8dca4d74ff2f58b1a9f0bfba1eac49b0b\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/harvestable-vaults/related\n  method: get\n  operationId: registry_get_c419d67a00de174fdd80de625a968a27e9d99ddd4b9a027da8aa77b220408143\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/harvestable-vaults/{chainId}\n  method: get\n  operationId: registry_get_aa7e3ff655024d1732b4568be35b9b18faf6ab417fcfb2932b2cb02bcb0f3fff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/harvestable-vaults/{chainId}/related\n\
  \  method: get\n  operationId: registry_get_f10b52d829e476a8eba2b7d7ad6cc976c00b0132c27fd58a595308e995b6f9e0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/lps\n  method: get\n  operationId: registry_get_7b122f9b8f2099e109dcf1f679822ecd79a6c4e8406a916766bd9529e2bbb515\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/lps/breakdown\n  method: get\n  operationId: registry_get_248b34bcb668a5d6f6298423a30ec98c44885ccad06074609b6e0ec0e84d8bdd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/mootokenprices\n  method: get\n  operationId: registry_get_21018a5137778b6be5e219e7e1f9f8086a737b9050bbe9ca087af5a1cb0c4fd5\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/offchain-rewards\n  method: get\n  operationId: registry_get_14ee61ff9a21373544edc6d132086cfb824e55581a31a896a04df497334c6a95\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/offchain-rewards/active\n  method: get\n  operationId: registry_get_d750ed527292e08c18abe84ddca41f7c673c57b87c8cf80bb26ca4494ec3d361\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/offchain-rewards/active/{chainId}\n  method: get\n  operationId: registry_get_d761b769d78f62478ebe0a251b7e32d426b70a6df20b03256bb439a51bf04516\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/offchain-rewards/{chainId}\n  method: get\n  operationId: registry_get_40eeef4f8734832c1790da4f6141bda5f8e51ed1d9bba1206a0d3824316b6158\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/points-structures\n  method: get\n  operationId: registry_get_0de1313c0361ac3bff73d7e84be7327a238d2190af9bbaff60314c2530f3541d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/prices\n  method: get\n  operationId: registry_get_7c7ae50405dc6b508e2e803111d7f93c464004cae91d692b5091e5a00f517bb6\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/raw/boosts\n  method: get\n\
  \  operationId: registry_get_2652680f5378edfc168032d182b156d7d438b388b67535afaa3b2ce632ad107b\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/raw/boosts/{chainId}\n  method: get\n  operationId: registry_get_fd809c29da325bd86a98e6d9659041a26be62cf000e4fdf45902b231316268e3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/raw/vaults\n  method: get\n  operationId: registry_get_29e0d0a075241b59e720ec3f55ee8a761d1ade85df5bb1873a908134194d86b5\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/raw/vaults/{chainId}\n  method: get\n  operationId: registry_get_557e9f73198a9e420b7aff7e8c4e3545ed4a67e14c6e063a90ab85c4365a7809\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/snapshot/active\n  method: get\n  operationId: registry_get_1e5885475a784ea8094921df272101324a76cd1ad871c121404edcb62aa75600\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/snapshot/latest\n  method: get\n  operationId: registry_get_ff07f296326fca6af7e76e8e8f8065331b76992e0eddfb65225cf913ede33b9c\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/supply\n  method: get\n  operationId: registry_get_7c10382f4c6f138f4a5386c2474dcbf8418d513d2583f4552f9f3c0037d49c1e\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/gateway/beefy/supply/circulating\n  method: get\n  operationId: registry_get_88d51dbf7e57dfbac5b927af126eb807f7a4f604d4a86820698411969116efaf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/supply/total\n  method: get\n  operationId: registry_get_27009b4b4fc512c08eb8ee73b918d5cf735058d2e2503123e37f590555588645\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/tokens\n  method: get\n  operationId: registry_get_9729f7b7ef20c63f5a3bafb0b971bccc816a53a161c4ac0d58993a48ecbbf7f0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/tokens/native\n  method: get\n  operationId: registry_get_413569c6a6f5ffd08e0ae81b1edfebe9315f36dd9b8cf52a6afc1a24f9fe26fc\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/tokens/{chainId}\n  method: get\n  operationId: registry_get_fd9d7db375a380eae4396f07cc8233baa90071fcd54276bb1e9f8453a4269fef\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/tokens/{chainId}/native\n  method: get\n  operationId: registry_get_0352a9b522acc4eda09cd5264fef888a988397a69a4df5554d6a0c9058c8e12f\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/tokens/{chainId}/{tokenId}\n  method: get\n  operationId: registry_get_90992ee7c6aaed4fd344989789be20f6b02a86d038185dbd5a813337776bf8cc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/treasury\n  method: get\n  operationId: registry_get_7d8f261420a9e1499f15faabcd04ad22cf915b05c783ab9fed4bcca514be1389\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/tvl\n  method: get\n  operationId: registry_get_657355108bffa690ef7023762de4b0ccfda141a8004366dd38ff455ecb6caafd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/vault/{vaultId}\n  method: get\n  operationId: registry_get_4413fb3f27363bf605d46d81e6a77d90dcc2621a58f6ff754e4a1c9bd85f3d11\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/vaults\n  method: get\n  operationId:\
  \ registry_get_ee500e37d6b0b854ee53b9630a015dd77150670c5855fc55e60a3783dd02b499\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/vaults/all\n  method: get\n  operationId: registry_get_acdaca1e89926e959ef1f8d1f25cf415fce00007a873efe99ac458d4dce38c55\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/vaults/all/{chainId}\n  method: get\n  operationId: registry_get_3740b1e3bf67068fa37c0f711d5c3d62967dcf744bb78b2ea290ff087d65c2c5\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/vaults/id/{vaultId}\n  method: get\n  operationId: registry_get_68a49321521b9e6b65fce4f315ab43c714efc1c7370b46d75aec87a252a41a1e\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/vaults/last-harvest\n  method: get\n  operationId: registry_get_5dea8a18959cb96dbf1769e21c5f95b4c531309134b04fb561cec126fc0a48c1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/vaults/{chainId}\n  method: get\n  operationId: registry_get_a1a3d229eca2f52ae8355fdfef3c9d1fff75489f9d8aa3d11157503dcf2041e2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/zap/providers/enso/{chainId}/quote\n  method: get\n  operationId: registry_get_757754811ffda9d9e4d29b5673e52e71d7e67b8e0df2bb332b14b42b8912b845\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/zap/providers/enso/{chainId}/swap\n  method: get\n  operationId: registry_get_e5be119f3790825eca6c8f113bf78fbb922b71eaf3364e99d55838541547defd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/zap/providers/kyber/{chainId}/quote\n  method: get\n  operationId: registry_get_bd103d41ac24a7c8a441a21558d0e4d39e0fcf4a2bebf1f8237b659ca9775f8d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/zap/providers/liquid-swap/{chainId}/quote\n  method: get\n  operationId: registry_get_d06ce121f831bf68819e6b9771055f599a0b6f6b186132b870da2cb4d01d9be3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/gateway/beefy/zap/providers/oneinch/{chainId}/quote\n  method: get\n  operationId: registry_get_77c1ff0aea7cd0ddb40066a1fcdeb069f6b2abede2f2cd210c5d8f4c06c7dc6f\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/zap/providers/oneinch/{chainId}/swap\n  method: get\n  operationId: registry_get_ee7201e281f459ef08d4519a0ba6d9e628c27a7c3486d453bda12c342d5255b2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/zap/swaps\n  method: get\n  operationId: registry_get_da300b14184ece7b46b45190aa78e751621f4724cb9e1cba73895150d2701144\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/zap/swaps/debug\n  method: get\n  operationId: registry_get_e9a4a77a69bebc5cce53f56dd68ba0546f6a43f7a59de0d5a0d2b7e4cf5ea42e\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/history/api/v1/beefy/investor-counts\n  method: get\n  operationId: registry_get_02fe558504cac0b31b8b864f8a6004030082d0949edffa839d901c64096c3394\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/history/api/v1/beefy/product/{chain}\n  method: get\n  operationId: registry_get_44b4a4500ca231ddf85d8d1df8791c9e61ae4e516f4c15d41e309f548aac98de\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/history/api/v1/beefy/product/{chain}/{contract_address}\n  method: get\n  operationId: registry_get_0b76cd6c8ee911002c6e78c7ce05df5023427b6697de165c4624bd7da590133e\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gateway/beefy/history/api/v1/beefy/product/{chain}/{contract_address}/tvl\n  method: get\n  operationId: registry_get_a24cccf49b5534c6464b65c7f0494c550c910bc41620ea9dd73f684b1c641cbf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (507 KB total) ---\n# Full source: https://artifacts.apis.io/pubfi-ai/agentic-access/pubfi-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/pubfi-ai/agentic-access/pubfi-ai-agentic-access.yml
summary_line: 1568 operations · 310 acting · 1 human-in-the-loop
tags:
- Cryptocurrency
- Data
- Artificial Intelligence
- Agent-Native
---
