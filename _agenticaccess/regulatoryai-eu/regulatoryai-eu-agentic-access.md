---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 10
api_specs:
- filename: regulatoryai-eu-annex-api-openapi.yml
  format: yaml
  label: Regulatory AI Annex API
  slug: regulatoryai-eu-annex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-annex-api-openapi.yml
- filename: regulatoryai-eu-annex-iv-api-openapi.yml
  format: yaml
  label: Regulatory AI Annex Iv API
  slug: regulatoryai-eu-annex-iv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-annex-iv-api-openapi.yml
- filename: regulatoryai-eu-article-api-openapi.yml
  format: yaml
  label: Regulatory AI Article API
  slug: regulatoryai-eu-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-article-api-openapi.yml
- filename: regulatoryai-eu-article-search-api-openapi.yml
  format: yaml
  label: Regulatory AI Article Search API
  slug: regulatoryai-eu-article-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-article-search-api-openapi.yml
- filename: regulatoryai-eu-classify-api-openapi.yml
  format: yaml
  label: Regulatory AI Classify API
  slug: regulatoryai-eu-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-classify-api-openapi.yml
- filename: regulatoryai-eu-compliance-api-openapi.yml
  format: yaml
  label: Regulatory AI Compliance API
  slug: regulatoryai-eu-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-compliance-api-openapi.yml
- filename: regulatoryai-eu-estate-api-openapi.yml
  format: yaml
  label: Regulatory AI Estate API
  slug: regulatoryai-eu-estate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-estate-api-openapi.yml
- filename: regulatoryai-eu-health-api-openapi.yml
  format: yaml
  label: Regulatory AI Health API
  slug: regulatoryai-eu-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-health-api-openapi.yml
- filename: regulatoryai-eu-lead-api-openapi.yml
  format: yaml
  label: Regulatory AI Lead API
  slug: regulatoryai-eu-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-lead-api-openapi.yml
- filename: regulatoryai-eu-me-api-openapi.yml
  format: yaml
  label: Regulatory AI Me API
  slug: regulatoryai-eu-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-me-api-openapi.yml
- filename: regulatoryai-eu-recital-api-openapi.yml
  format: yaml
  label: Regulatory AI Recital API
  slug: regulatoryai-eu-recital-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-recital-api-openapi.yml
- filename: regulatoryai-eu-review-api-openapi.yml
  format: yaml
  label: Regulatory AI Review API
  slug: regulatoryai-eu-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-review-api-openapi.yml
- filename: regulatoryai-eu-verdict-card-api-openapi.yml
  format: yaml
  label: Regulatory AI Verdict Card API
  slug: regulatoryai-eu-verdict-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-verdict-card-api-openapi.yml
consequence_counts:
  read: 10
  safety-critical: 1
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Regulatory AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /review
operation_count: 19
overview: 'Regulatory AI exposes 19 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 8 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Regulatory AI
provider_slug: regulatoryai-eu
slug: regulatoryai-eu-agentic-access
source_filename: regulatoryai-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/regulatoryai-eu-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 10\n    acting: 9\n  by_consequence:\n    read: 10\n    write: 8\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /classify\n  method: post\n  operationId: classify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /review\n  method: post\n  operationId: reviewFeature\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /article/{num}\n  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recital/{num}\n  method: get\n  operationId: getRecital\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /annex/{roman}/{section}\n  method: get\n  operationId: getAnnex\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /article-search\n  method: get\n  operationId: articleSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verdict-card\n  method: get\n  operationId: verdictCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /annex-iv\n  method: post\n  operationId: draftAnnexIV\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /estate\n  method: get\n  operationId: listEstate\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estate\n  method: post\n  operationId: upsertEstate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /estate/{id}\n  method: delete\n  operationId: deleteEstate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /compliance/schema\n  method: get\n  operationId: complianceSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compliance/summary\n\
  \  method: get\n  operationId: complianceSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estate/{id}/compliance\n  method: patch\n  operationId: patchCompliance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /estate/{id}/audit\n  method: post\n  operationId: postAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /estate/{id}/incident\n  method: post\n  operationId: postIncident\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lead\n  method: post\n  operationId: postLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/regulatoryai-eu/agentic-access/regulatoryai-eu-agentic-access.yml
summary_line: 19 operations · 9 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Regulations
- Europe
- Open Source
- Compliance
---
