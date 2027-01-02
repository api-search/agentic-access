---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 16
api_specs:
- filename: carbonai-commercial-rent-rolls-api-openapi.yml
  format: yaml
  label: CarbonAI Commercial Rent Rolls API
  slug: carbonai-commercial-rent-rolls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-commercial-rent-rolls-api-openapi.yml
- filename: carbonai-deals-api-openapi.yml
  format: yaml
  label: CarbonAI Deals API
  slug: carbonai-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-deals-api-openapi.yml
- filename: carbonai-leases-api-openapi.yml
  format: yaml
  label: CarbonAI Leases API
  slug: carbonai-leases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-leases-api-openapi.yml
- filename: carbonai-loan-agreements-api-openapi.yml
  format: yaml
  label: CarbonAI Loan Agreements API
  slug: carbonai-loan-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-loan-agreements-api-openapi.yml
- filename: carbonai-multi-family-rent-rolls-api-openapi.yml
  format: yaml
  label: CarbonAI Multi-Family Rent Rolls API
  slug: carbonai-multi-family-rent-rolls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-multi-family-rent-rolls-api-openapi.yml
- filename: carbonai-operating-statements-api-openapi.yml
  format: yaml
  label: CarbonAI Operating Statements API
  slug: carbonai-operating-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-operating-statements-api-openapi.yml
- filename: carbonai-usage-api-openapi.yml
  format: yaml
  label: CarbonAI Usage API
  slug: carbonai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-usage-api-openapi.yml
- filename: carbonai-workspaces-api-openapi.yml
  format: yaml
  label: CarbonAI Workspaces API
  slug: carbonai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbonai/openapi/carbonai-workspaces-api-openapi.yml
consequence_counts:
  read: 16
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CarbonAI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'CarbonAI exposes 19 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CarbonAI
provider_slug: carbonai
slug: carbonai-agentic-access
source_filename: carbonai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: generated\nsource: openapi/carbonai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 16\n    acting: 3\n  by_consequence:\n    read: 16\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /workspaces\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deals/{dealId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals/{dealId}/files\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deals/{dealId}/files/{fileId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals/{dealId}/files/{fileId}/process\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operating-statement-analyses\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operating-statement-analyses/{operatingStatementId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals/{dealId}/operating-statement-analyses\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rent-roll-analyses/commercial/{rentRollId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals/{dealId}/rent-roll-analyses/commercial\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rent-roll-analyses/multi-family/{rentRollId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals/{dealId}/rent-roll-analyses/multi-family\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leases/{leaseId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals/{dealId}/leases\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /loan-agreement-analyses/{loanAgreementId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals/{dealId}/loan-agreement-analyses\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage/activity\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/carbonai/agentic-access/carbonai-agentic-access.yml
summary_line: 19 operations · 3 acting
tags:
- CRE Finance
- Underwriting
- Due Diligence
- Asset Surveillance
- AI Agents
- Lending Workflow
- Security
---
