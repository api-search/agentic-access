---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 9
api_specs:
- filename: supersetapp-com-agent-auth-api-openapi.yml
  format: yaml
  label: Superset Agent Auth API
  slug: supersetapp-com-agent-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-agent-auth-api-openapi.yml
- filename: supersetapp-com-catalog-api-openapi.yml
  format: yaml
  label: Superset Catalog API
  slug: supersetapp-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-catalog-api-openapi.yml
- filename: supersetapp-com-mcp-api-openapi.yml
  format: yaml
  label: Superset MCP API
  slug: supersetapp-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-mcp-api-openapi.yml
- filename: supersetapp-com-signup-api-openapi.yml
  format: yaml
  label: Superset Signup API
  slug: supersetapp-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-signup-api-openapi.yml
- filename: supersetapp-com-workouts-api-openapi.yml
  format: yaml
  label: Superset Workouts API
  slug: supersetapp-com-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-workouts-api-openapi.yml
consequence_counts:
  read: 9
  safety-critical: 1
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Superset Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth2/revoke
operation_count: 18
overview: 'Superset exposes 18 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 8 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Superset
provider_slug: supersetapp-com
slug: supersetapp-com-agentic-access
source_filename: supersetapp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: generated\nsource: openapi/supersetapp-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 9\n    acting: 9\n  by_consequence:\n    read: 9\n    write: 8\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/public/v1/program-templates\n  method: get\n  operationId: listProgramTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/program-templates/{slug}\n  method: get\n  operationId: getProgramTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/pages\n  method: get\n  operationId: listMarketingPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/page\n  method: get\n  operationId: getMarketingPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/comparisons\n  method: get\n  operationId: listComparisons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/comparisons/{slug}\n  method: get\n  operationId:\
  \ getComparison\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/trials\n  method: post\n  operationId: requestCoachTrial\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/signups\n  method: post\n  operationId: startCoachSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/public\n  method: post\n  operationId: callPublicMcp\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: post\n  operationId: callWorkoutMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai/client/assistant/tools\n  method: get\n  operationId: listWorkoutTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai/client/assistant/tools/{tool_name}\n  method: post\n  operationId: callWorkoutTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/auth\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/auth/claim\n  method: post\n  operationId: claimAgentRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/authorize\n  method: get\n  operationId: authorizeAgent\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth2/token\n  method: post\n  operationId: issueAgentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/revoke\n  method: post\n  operationId: revokeAgentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/supersetapp-com/agentic-access/supersetapp-com-agentic-access.yml
summary_line: 18 operations · 9 acting · 1 human-in-the-loop
tags:
- Fitness
- AI
- Coaching
- Wearables
- SaaS
- Company
---
