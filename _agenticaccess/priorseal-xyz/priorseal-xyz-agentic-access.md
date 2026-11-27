---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 21
api_specs:
- filename: priorseal-xyz-agent-credit-packs-api-openapi.yml
  format: yaml
  label: PriorSeal Agent Credit Packs API
  slug: priorseal-xyz-agent-credit-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-agent-credit-packs-api-openapi.yml
- filename: priorseal-xyz-archive-api-openapi.yml
  format: yaml
  label: PriorSeal Archive API
  slug: priorseal-xyz-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-archive-api-openapi.yml
- filename: priorseal-xyz-authorizations-api-openapi.yml
  format: yaml
  label: PriorSeal Authorizations API
  slug: priorseal-xyz-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-authorizations-api-openapi.yml
- filename: priorseal-xyz-capabilities-api-openapi.yml
  format: yaml
  label: PriorSeal Capabilities API
  slug: priorseal-xyz-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-capabilities-api-openapi.yml
- filename: priorseal-xyz-evidence-api-openapi.yml
  format: yaml
  label: PriorSeal Evidence API
  slug: priorseal-xyz-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-evidence-api-openapi.yml
- filename: priorseal-xyz-executions-api-openapi.yml
  format: yaml
  label: PriorSeal Executions API
  slug: priorseal-xyz-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-executions-api-openapi.yml
- filename: priorseal-xyz-health-api-openapi.yml
  format: yaml
  label: PriorSeal Health API
  slug: priorseal-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-health-api-openapi.yml
- filename: priorseal-xyz-integration-readiness-api-openapi.yml
  format: yaml
  label: PriorSeal Integration Readiness API
  slug: priorseal-xyz-integration-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-integration-readiness-api-openapi.yml
- filename: priorseal-xyz-intents-api-openapi.yml
  format: yaml
  label: PriorSeal Intents API
  slug: priorseal-xyz-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-intents-api-openapi.yml
- filename: priorseal-xyz-observation-jobs-api-openapi.yml
  format: yaml
  label: PriorSeal Observation Jobs API
  slug: priorseal-xyz-observation-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-observation-jobs-api-openapi.yml
- filename: priorseal-xyz-receipts-api-openapi.yml
  format: yaml
  label: PriorSeal Receipts API
  slug: priorseal-xyz-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-receipts-api-openapi.yml
- filename: priorseal-xyz-version-api-openapi.yml
  format: yaml
  label: PriorSeal Version API
  slug: priorseal-xyz-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-version-api-openapi.yml
- filename: priorseal-xyz-well-known-api-openapi.yml
  format: yaml
  label: PriorSeal .well Known API
  slug: priorseal-xyz-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priorseal-xyz/openapi/priorseal-xyz-well-known-api-openapi.yml
consequence_counts:
  read: 21
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PriorSeal Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'PriorSeal exposes 27 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PriorSeal
provider_slug: priorseal-xyz
slug: priorseal-xyz-agentic-access
source_filename: priorseal-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/priorseal-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 21\n    acting: 6\n  by_consequence:\n    read: 21\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/capabilities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integration-readiness\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-credit-packs/{packId}/checkout\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-credit-packs/purchases/{purchaseId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/archive\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/archive\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/archive/export\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/archive/{entryId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intents\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/authorizations/prepare\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/authorizations\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/authorizations/{authorizationId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/authorizations/{authorizationId}/transparency\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/executions/observe\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/observation-jobs/{jobId}\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/{receiptId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/{receiptId}/bundle\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evidence/receipts/{receiptId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evidence/receipts/{receiptId}/check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/verify\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/priorseal-keys.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent8004.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/priorseal-agent.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /health/live\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/ready\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integration-readiness/smoke\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/priorseal-xyz/agentic-access/priorseal-xyz-agentic-access.yml
summary_line: 27 operations · 6 acting
tags:
- Company
- Blockchain
- Security
- Verification
- Decentralized
---
