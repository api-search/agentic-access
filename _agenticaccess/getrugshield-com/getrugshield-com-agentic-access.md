---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: getrugshield-com-advisors-api-openapi.yml
  format: yaml
  label: RugShield Advisors API
  slug: getrugshield-com-advisors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrugshield-com/openapi/getrugshield-com-advisors-api-openapi.yml
- filename: getrugshield-com-docs-api-openapi.yml
  format: yaml
  label: RugShield Docs API
  slug: getrugshield-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrugshield-com/openapi/getrugshield-com-docs-api-openapi.yml
- filename: getrugshield-com-health-api-openapi.yml
  format: yaml
  label: RugShield Health API
  slug: getrugshield-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrugshield-com/openapi/getrugshield-com-health-api-openapi.yml
- filename: getrugshield-com-jobs-api-openapi.yml
  format: yaml
  label: RugShield Jobs API
  slug: getrugshield-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrugshield-com/openapi/getrugshield-com-jobs-api-openapi.yml
- filename: getrugshield-com-llms-txt-api-openapi.yml
  format: yaml
  label: RugShield Llms.txt API
  slug: getrugshield-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrugshield-com/openapi/getrugshield-com-llms-txt-api-openapi.yml
- filename: getrugshield-com-risk-panel-api-openapi.yml
  format: yaml
  label: RugShield Risk Panel API
  slug: getrugshield-com-risk-panel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrugshield-com/openapi/getrugshield-com-risk-panel-api-openapi.yml
- filename: getrugshield-com-token-risk-api-openapi.yml
  format: yaml
  label: RugShield Token Risk API
  slug: getrugshield-com-token-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrugshield-com/openapi/getrugshield-com-token-risk-api-openapi.yml
- filename: getrugshield-com-trial-api-openapi.yml
  format: yaml
  label: RugShield Trial API
  slug: getrugshield-com-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrugshield-com/openapi/getrugshield-com-trial-api-openapi.yml
- filename: getrugshield-com-tx-guard-api-openapi.yml
  format: yaml
  label: RugShield Tx Guard API
  slug: getrugshield-com-tx-guard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrugshield-com/openapi/getrugshield-com-tx-guard-api-openapi.yml
consequence_counts:
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RugShield Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'RugShield exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RugShield
provider_slug: getrugshield-com
slug: getrugshield-com-agentic-access
source_filename: getrugshield-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/getrugshield-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs/payment-client-guide\n  method: get\n  operationId: readPaymentClientGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n\
  \  method: get\n  operationId: llms_txt_llms_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/advisors\n  method: get\n  operationId: listRiskAdvisors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trial/token-risk/{mint}\n  method: get\n  operationId: getFreeSolanaTokenRiskTrial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token-risk/{address}\n  method: get\n  operationId: getSolanaTokenRugRisk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: getJobResult\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/retry\n  method: post\n  operationId: retryJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk-panel/{mint}\n  method: get\n  operationId: getSolanaTokenRiskPanel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tx-guard\n  method: post\n  operationId: checkSolanaTransactionBeforeSigning\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getrugshield-com/agentic-access/getrugshield-com-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Fintech
- Blockchain
- Solana
- Risk Assessment
---
