---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 10
api_specs:
- filename: serp-agent-com-accounts-api-openapi.yml
  format: yaml
  label: SERP Agent Accounts API
  slug: serp-agent-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-accounts-api-openapi.yml
- filename: serp-agent-com-api-keys-api-openapi.yml
  format: yaml
  label: SERP Agent API keys API
  slug: serp-agent-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-api-keys-api-openapi.yml
- filename: serp-agent-com-articles-api-openapi.yml
  format: yaml
  label: SERP Agent Articles API
  slug: serp-agent-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-articles-api-openapi.yml
- filename: serp-agent-com-audits-api-openapi.yml
  format: yaml
  label: SERP Agent Audits API
  slug: serp-agent-com-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-audits-api-openapi.yml
- filename: serp-agent-com-billing-api-openapi.yml
  format: yaml
  label: SERP Agent Billing API
  slug: serp-agent-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-billing-api-openapi.yml
- filename: serp-agent-com-conversions-api-openapi.yml
  format: yaml
  label: SERP Agent Conversions API
  slug: serp-agent-com-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-conversions-api-openapi.yml
- filename: serp-agent-com-plans-api-openapi.yml
  format: yaml
  label: SERP Agent Plans API
  slug: serp-agent-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-plans-api-openapi.yml
- filename: serp-agent-com-projects-api-openapi.yml
  format: yaml
  label: SERP Agent Projects API
  slug: serp-agent-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-projects-api-openapi.yml
- filename: serp-agent-com-webhooks-api-openapi.yml
  format: yaml
  label: SERP Agent Webhooks API
  slug: serp-agent-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serp-agent-com/openapi/serp-agent-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: SERP Agent Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/api-keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/credits/purchases
operation_count: 21
overview: 'SERP Agent exposes 21 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 9 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SERP Agent
provider_slug: serp-agent-com
slug: serp-agent-com-agentic-access
source_filename: serp-agent-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/serp-agent-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    acting: 11\n    connected: 10\n  by_consequence:\n    write: 9\n    read: 10\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/accounts\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys/{id}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n   \
  \ escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/audits\n  method: post\n  operationId: runAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audits/{auditId}\n  method: get\n  operationId: getAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/articles\n  method: post\n  operationId: generateArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/conversions\n  method: post\n  operationId: recordConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/articles/{articleId}\n  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans\n  method: get\n  operationId: getPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions\n  method: post\n  operationId: createSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscription\n  method: get\n  operationId:\
  \ getSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits/purchases\n  method: post\n  operationId: purchaseCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/serp-agent-com/agentic-access/serp-agent-com-agentic-access.yml
summary_line: 21 operations · 11 acting · 1 human-in-the-loop
tags:
- SEO
- Automation
- Marketing
- Artificial Intelligence
- Software-as-a-Service
---
