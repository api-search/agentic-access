---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 14
api_specs:
- filename: satledger-org-agents-api-openapi.yml
  format: yaml
  label: Satledger Agents API
  slug: satledger-org-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-agents-api-openapi.yml
- filename: satledger-org-commerce-api-openapi.yml
  format: yaml
  label: Satledger Commerce API
  slug: satledger-org-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-commerce-api-openapi.yml
- filename: satledger-org-discovery-api-openapi.yml
  format: yaml
  label: Satledger Discovery API
  slug: satledger-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-discovery-api-openapi.yml
- filename: satledger-org-health-api-openapi.yml
  format: yaml
  label: Satledger Health API
  slug: satledger-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-health-api-openapi.yml
- filename: satledger-org-tenants-api-openapi.yml
  format: yaml
  label: Satledger Tenants API
  slug: satledger-org-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-tenants-api-openapi.yml
- filename: satledger-org-usage-api-openapi.yml
  format: yaml
  label: Satledger Usage API
  slug: satledger-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-usage-api-openapi.yml
- filename: satledger-org-well-known-api-openapi.yml
  format: yaml
  label: Satledger .well Known API
  slug: satledger-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-well-known-api-openapi.yml
- filename: satledger-org-workspace-api-openapi.yml
  format: yaml
  label: Satledger Workspace API
  slug: satledger-org-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-workspace-api-openapi.yml
- filename: satledger-org-x402-api-openapi.yml
  format: yaml
  label: Satledger X402 API
  slug: satledger-org-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-x402-api-openapi.yml
consequence_counts:
  physical: 3
  read: 14
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Satledger Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/provision
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/receipt
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/topup
operation_count: 27
overview: 'Satledger exposes 27 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 10 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Satledger
provider_slug: satledger-org
slug: satledger-org-agentic-access
source_filename: satledger-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/satledger-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 14\n    acting: 13\n  by_consequence:\n    read: 14\n    write: 10\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenants\n  method: get\n  operationId: list_tenants_tenants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenants\n\
  \  method: post\n  operationId: create_tenant_tenants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage/balance\n  method: get\n  operationId: usage_balance_usage_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/rotate-key\n  method: post\n  operationId: rotate_workspace_key_workspace_rotate_key_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenants/{tenant_id}/rotate-key\n \
  \ method: post\n  operationId: admin_rotate_key_tenants__tenant_id__rotate_key_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /discovery/resources\n  method: get\n  operationId: discovery_resources_discovery_resources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: mcp_server_card__well_known_mcp_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/satledger.json\n  method: get\n  operationId: capability_document__well_known_satledger_json_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commerce/grants\n  method: post\n  operationId: commerce_grant_commerce_grants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/provision\n  method: get\n  operationId: x402_provision_terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/provision\n  method: post\n  operationId: x402_provision_purchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/receipt\n  method: get\n  operationId: x402_receipt_terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/receipt\n  method: post\n  operationId: x402_receipt_purchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents\n  method: get\n  operationId: list_agents_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n  method:\
  \ post\n  operationId: create_agent_agents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/topup\n  method: get\n  operationId: x402_topup_terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/topup\n  method: post\n  operationId: x402_topup_purchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}\n  method: get\n  operationId:\
  \ describe_agent_agents__agent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/grants\n  method: post\n  operationId: grant_credits_agents__agent_id__grants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/usage\n  method: post\n  operationId: record_usage_agents__agent_id__usage_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/actions\n  method:\
  \ post\n  operationId: record_action_agents__agent_id__actions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/actions\n  method: get\n  operationId: list_actions_agents__agent_id__actions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/anchor\n  method: post\n  operationId: build_anchor_agents__agent_id__anchor_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/anchors\n\
  \  method: get\n  operationId: list_anchors_agents__agent_id__anchors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/export\n  method: post\n  operationId: export_bundle_agents__agent_id__export_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/export.zip\n  method: get\n  operationId: export_bundle_zip_agents__agent_id__export_zip_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/satledger-org/agentic-access/satledger-org-agentic-access.yml
summary_line: 27 operations · 13 acting
tags:
- Artificial Intelligence
- Ledger
- Usage
- Verification
- Open Source
---
