---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 12
api_specs:
- filename: usepakt-ai-api-keys-api-openapi.yml
  format: yaml
  label: Pakt Api Keys API
  slug: usepakt-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-api-keys-api-openapi.yml
- filename: usepakt-ai-execution-completions-api-openapi.yml
  format: yaml
  label: Pakt Execution Completions API
  slug: usepakt-ai-execution-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-execution-completions-api-openapi.yml
- filename: usepakt-ai-execution-context-api-openapi.yml
  format: yaml
  label: Pakt Execution Context API
  slug: usepakt-ai-execution-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-execution-context-api-openapi.yml
- filename: usepakt-ai-execution-proposals-api-openapi.yml
  format: yaml
  label: Pakt Execution Proposals API
  slug: usepakt-ai-execution-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-execution-proposals-api-openapi.yml
- filename: usepakt-ai-gateway-api-openapi.yml
  format: yaml
  label: Pakt Gateway API
  slug: usepakt-ai-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-gateway-api-openapi.yml
- filename: usepakt-ai-hyperliquid-api-openapi.yml
  format: yaml
  label: Pakt Hyperliquid API
  slug: usepakt-ai-hyperliquid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-hyperliquid-api-openapi.yml
- filename: usepakt-ai-pakt-drafts-api-openapi.yml
  format: yaml
  label: Pakt Pakt Drafts API
  slug: usepakt-ai-pakt-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-pakt-drafts-api-openapi.yml
- filename: usepakt-ai-pakt-templates-api-openapi.yml
  format: yaml
  label: Pakt Pakt Templates API
  slug: usepakt-ai-pakt-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-pakt-templates-api-openapi.yml
- filename: usepakt-ai-pakts-api-openapi.yml
  format: yaml
  label: Pakt Pakts API
  slug: usepakt-ai-pakts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-pakts-api-openapi.yml
- filename: usepakt-ai-polymarket-api-openapi.yml
  format: yaml
  label: Pakt Polymarket API
  slug: usepakt-ai-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-polymarket-api-openapi.yml
- filename: usepakt-ai-portfolio-api-openapi.yml
  format: yaml
  label: Pakt Portfolio API
  slug: usepakt-ai-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-portfolio-api-openapi.yml
- filename: usepakt-ai-service-budget-allowance-api-openapi.yml
  format: yaml
  label: Pakt Service Budget Allowance API
  slug: usepakt-ai-service-budget-allowance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-service-budget-allowance-api-openapi.yml
- filename: usepakt-ai-service-budget-claims-api-openapi.yml
  format: yaml
  label: Pakt Service Budget Claims API
  slug: usepakt-ai-service-budget-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-service-budget-claims-api-openapi.yml
- filename: usepakt-ai-service-budget-settlements-api-openapi.yml
  format: yaml
  label: Pakt Service Budget Settlements API
  slug: usepakt-ai-service-budget-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-service-budget-settlements-api-openapi.yml
- filename: usepakt-ai-yield-api-openapi.yml
  format: yaml
  label: Pakt Yield API
  slug: usepakt-ai-yield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-yield-api-openapi.yml
consequence_counts:
  read: 12
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Pakt Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/pakts/{pakt_root}/disable-requests
operation_count: 22
overview: 'Pakt exposes 22 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 9 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pakt
provider_slug: usepakt-ai
slug: usepakt-ai-agentic-access
source_filename: usepakt-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/usepakt-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 12\n    acting: 10\n  by_consequence:\n    read: 12\n    write: 9\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/api-keys\n  method: get\n  operationId: list_api_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys\n  method: post\n  operationId: create_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/api-keys/{key_id}\n  method: delete\n  operationId: delete_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/execution-completions\n  method: post\n  operationId: record_execution_completion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/execution-context\n  method: get\n  operationId: get_execution_context\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/execution-proposals\n  method: post\n  operationId: propose_execution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/gateway/routes\n  method: get\n  operationId: list_gateway_routes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hyperliquid/perp-markets\n  method: get\n  operationId: list_hyperliquid_perp_markets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pakt-drafts\n  method: post\n  operationId: draft_pakt\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pakt-templates\n  method: get\n  operationId: list_pakt_templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pakts\n  method: get\n  operationId: list_pakts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pakts/activation-requests\n  method: post\n  operationId: prepare_pakt_activation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pakts/{pakt_root}/disable-requests\n  method: post\n  operationId: prepare_pakt_disable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/pakts/{pakt_root}/receipts/{receipt_id}/verification\n  method: get\n  operationId: get_receipt_verification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/polymarket/markets\n  method: get\n  operationId: list_polymarket_markets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/polymarket/session-connection\n  method: get\n  operationId: get_polymarket_session_connection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/polymarket/session-connections\n  method: post\n  operationId: prepare_polymarket_session_connection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/portfolio\n  method: get\n  operationId: get_portfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/service-budget-allowance\n  method: get\n  operationId: get_service_budget_allowance\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/service-budget-claims\n  method: post\n  operationId: claim_service_budget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/service-budget-settlements\n  method: post\n  operationId: settle_service_budget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/yield/vaults\n  method: get\n  operationId: list_yield_vaults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/usepakt-ai/agentic-access/usepakt-ai-agentic-access.yml
summary_line: 22 operations · 10 acting · 1 human-in-the-loop
tags:
- Company
- AI Agents
- Agentic Finance
- Transaction Signing
- Spending Limits
- Cryptocurrency
- Trading
- Payments
- MCP
---
