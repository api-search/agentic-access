---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 11
api_specs:
- filename: iterant-ai-public-brands-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Brands API'
  slug: iterant-ai-public-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-brands-api-openapi.yml
- filename: iterant-ai-public-linking-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Linking API'
  slug: iterant-ai-public-linking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-linking-api-openapi.yml
- filename: iterant-ai-public-opportunities-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Opportunities API'
  slug: iterant-ai-public-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-opportunities-api-openapi.yml
- filename: iterant-ai-public-pages-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Pages API'
  slug: iterant-ai-public-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-pages-api-openapi.yml
- filename: iterant-ai-public-reports-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Reports API'
  slug: iterant-ai-public-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-reports-api-openapi.yml
- filename: iterant-ai-public-tasks-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Tasks API'
  slug: iterant-ai-public-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-tasks-api-openapi.yml
- filename: iterant-ai-public-visibility-api-openapi.yml
  format: yaml
  label: 'Iterant Public: Visibility API'
  slug: iterant-ai-public-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterant-ai/openapi/iterant-ai-public-visibility-api-openapi.yml
consequence_counts:
  read: 11
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Iterant Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Iterant exposes 12 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Iterant
provider_slug: iterant-ai
slug: iterant-ai-agentic-access
source_filename: iterant-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/iterant-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 11\n    acting: 1\n  by_consequence:\n    read: 11\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/public/brands/\n  method: get\n  operationId: publicBrandsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/brands/{brandSlug}/linking/advisory/\n  method: get\n  operationId: publicLinkingAdvisory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/public/brands/{brandSlug}/overview/\n  method: get\n  operationId: publicBrandOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/brands/{brandSlug}/page-opportunities/\n  method: get\n  operationId: publicPageOpportunitiesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/brands/{brandSlug}/page-opportunities/{opportunityRef}/\n  method: get\n  operationId: publicPageOpportunityDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/brands/{brandSlug}/pages/\n  method: get\n  operationId: publicPagesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/brands/{brandSlug}/pages/by-path/\n  method: get\n  operationId: publicPagesByPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/brands/{brandSlug}/reports/pages/\n  method: get\n  operationId: publicPageReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/brands/{brandSlug}/tasks/\n  method: get\n  operationId: publicAgentTasksList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/brands/{brandSlug}/tasks/\n  method: post\n  operationId: publicAgentTaskCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/brands/{brandSlug}/tasks/{taskId}/\n  method: get\n  operationId: publicAgentTaskDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/brands/{brandSlug}/visibility/overview/\n  method: get\n  operationId: publicVisibilityOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/iterant-ai/agentic-access/iterant-ai-agentic-access.yml
summary_line: 12 operations · 1 acting
tags:
- Artificial Intelligence
- SEO
- Marketing
- Automation
- Amsterdam
- Company
---
