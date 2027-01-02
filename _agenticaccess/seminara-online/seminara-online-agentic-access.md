---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 7
api_specs:
- filename: seminara-online-agent-api-openapi.yml
  format: yaml
  label: Seminara Agent API
  slug: seminara-online-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-agent-api-openapi.yml
- filename: seminara-online-ask-api-openapi.yml
  format: yaml
  label: Seminara Ask API
  slug: seminara-online-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-ask-api-openapi.yml
- filename: seminara-online-auth-api-openapi.yml
  format: yaml
  label: Seminara Auth API
  slug: seminara-online-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-auth-api-openapi.yml
- filename: seminara-online-jobs-api-openapi.yml
  format: yaml
  label: Seminara Jobs API
  slug: seminara-online-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-jobs-api-openapi.yml
- filename: seminara-online-pap-api-openapi.yml
  format: yaml
  label: Seminara Pap API
  slug: seminara-online-pap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-pap-api-openapi.yml
- filename: seminara-online-pricing-api-openapi.yml
  format: yaml
  label: Seminara Pricing API
  slug: seminara-online-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-pricing-api-openapi.yml
- filename: seminara-online-sandbox-api-openapi.yml
  format: yaml
  label: Seminara Sandbox API
  slug: seminara-online-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-sandbox-api-openapi.yml
- filename: seminara-online-webhooks-api-openapi.yml
  format: yaml
  label: Seminara Webhooks API
  slug: seminara-online-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Seminara Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/agent/checkout
operation_count: 17
overview: 'Seminara exposes 17 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Seminara
provider_slug: seminara-online
slug: seminara-online-agentic-access
source_filename: seminara-online-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/seminara-online-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 10\n    connected: 7\n  by_consequence:\n    write: 9\n    read: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/auth/register\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox\n  method: get\n  operationId: getSandboxDemo\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: askQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sessions:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/sessions\n  method: post\n  operationId: createSession\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sessions:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/sessions/batch\n  method: post\n  operationId: batchCreateSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sessions:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: getJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/checkout\n  method: post\n  operationId: agentCheckout\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - checkout:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pap/session\n  method: post\n  operationId: initPapSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pap/session\n  method: get\n  operationId: getPapCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/aura/dialogue\n  method: post\n  operationId: auraDialogue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/sessions/{id}/leads\n  method: post\n  operationId: submitAttendeeLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/sessions/{id}/leads\n  method: get\n  operationId: getSessionLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/seminara-online/agentic-access/seminara-online-agentic-access.yml
summary_line: 17 operations · 10 acting
tags:
- Company
- Artificial Intelligence
- Live Briefing
- B2B
- Software-as-a-Service
---
