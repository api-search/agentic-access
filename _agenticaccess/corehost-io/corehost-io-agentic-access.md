---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 16
api_specs:
- filename: corehost-io-account-api-openapi.yml
  format: yaml
  label: CoreHost Account API
  slug: corehost-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-account-api-openapi.yml
- filename: corehost-io-apps-api-openapi.yml
  format: yaml
  label: CoreHost Apps API
  slug: corehost-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-apps-api-openapi.yml
- filename: corehost-io-backups-api-openapi.yml
  format: yaml
  label: CoreHost Backups API
  slug: corehost-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-backups-api-openapi.yml
- filename: corehost-io-billing-api-openapi.yml
  format: yaml
  label: CoreHost Billing API
  slug: corehost-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-billing-api-openapi.yml
- filename: corehost-io-public-api-openapi.yml
  format: yaml
  label: CoreHost Public API
  slug: corehost-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-public-api-openapi.yml
- filename: corehost-io-requests-api-openapi.yml
  format: yaml
  label: CoreHost Requests API
  slug: corehost-io-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-requests-api-openapi.yml
- filename: corehost-io-settings-api-openapi.yml
  format: yaml
  label: CoreHost Settings API
  slug: corehost-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-settings-api-openapi.yml
- filename: corehost-io-token-management-api-openapi.yml
  format: yaml
  label: CoreHost Token management API
  slug: corehost-io-token-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corehost-io/openapi/corehost-io-token-management-api-openapi.yml
consequence_counts:
  read: 16
  safety-critical: 2
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: CoreHost Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api_tokens
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /apps/{app_id}/power
operation_count: 25
overview: 'CoreHost exposes 25 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 7 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CoreHost
provider_slug: corehost-io
slug: corehost-io-agentic-access
source_filename: corehost-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/corehost-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 16\n    acting: 9\n  by_consequence:\n    read: 16\n    write: 7\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /catalog\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regions\n  method: get\n  operationId: listRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId:\
  \ getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps\n  method: get\n  operationId: listApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{app_id}\n  method: get\n  operationId: getApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{app_id}\n  method: delete\n  operationId: deleteApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{app_id}/rebuild\n  method: post\n  operationId: rebuildApp\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{app_id}/settings\n  method: get\n  operationId: getAppSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{app_id}/settings\n  method: patch\n  operationId: updateAppSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{app_id}/power\n  method: post\n  operationId: powerApp\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /apps/{app_id}/logs\n  method: get\n  operationId: getAppLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{app_id}/backups\n  method: get\n  operationId: listBackups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{app_id}/backups\n  method: post\n  operationId: createBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /apps/{app_id}/backups/{backup_id}\n  method: delete\n  operationId: deleteBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{app_id}/backups/{backup_id}/download\n  method: get\n  operationId: downloadBackup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{app_id}/backups/{backup_id}/restore\n  method: post\n  operationId: restoreBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /billing\n  method: get\n  operationId: getBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/ledger\n  method: get\n  operationId: listLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices/{number}\n  method: get\n  operationId: downloadInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requests\n  method: get\n  operationId: listRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /requests/{request_id}\n  method: get\n  operationId: getRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api_tokens\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api_tokens\n  method: post\n  operationId: createToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api_tokens\n  method: delete\n  operationId: revokeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/corehost-io/agentic-access/corehost-io-agentic-access.yml
summary_line: 25 operations · 9 acting · 2 human-in-the-loop
tags:
- Company
- Hosting
- Managed Hosting
- Open Source
- Self-Hosting
- Cloud
- MCP
- Backups
---
