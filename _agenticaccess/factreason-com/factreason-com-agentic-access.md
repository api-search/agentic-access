---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 16
api_specs:
- filename: factreason-com-apis-api-openapi.yml
  format: yaml
  label: FactReason APIs API
  slug: factreason-com-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-apis-api-openapi.yml
- filename: factreason-com-balance-api-openapi.yml
  format: yaml
  label: FactReason Balance API
  slug: factreason-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-balance-api-openapi.yml
- filename: factreason-com-components-api-openapi.yml
  format: yaml
  label: FactReason Components API
  slug: factreason-com-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-components-api-openapi.yml
- filename: factreason-com-discover-api-openapi.yml
  format: yaml
  label: FactReason Discover API
  slug: factreason-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-discover-api-openapi.yml
- filename: factreason-com-health-api-openapi.yml
  format: yaml
  label: FactReason Health API
  slug: factreason-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-health-api-openapi.yml
- filename: factreason-com-keys-api-openapi.yml
  format: yaml
  label: FactReason Keys API
  slug: factreason-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-keys-api-openapi.yml
- filename: factreason-com-mcp-api-openapi.yml
  format: yaml
  label: FactReason MCP API
  slug: factreason-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-mcp-api-openapi.yml
- filename: factreason-com-packages-api-openapi.yml
  format: yaml
  label: FactReason Packages API
  slug: factreason-com-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-packages-api-openapi.yml
- filename: factreason-com-pricing-api-openapi.yml
  format: yaml
  label: FactReason Pricing API
  slug: factreason-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-pricing-api-openapi.yml
- filename: factreason-com-report-error-api-openapi.yml
  format: yaml
  label: FactReason Report Error API
  slug: factreason-com-report-error-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-report-error-api-openapi.yml
- filename: factreason-com-search-api-openapi.yml
  format: yaml
  label: FactReason Search API
  slug: factreason-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-search-api-openapi.yml
- filename: factreason-com-stats-api-openapi.yml
  format: yaml
  label: FactReason Stats API
  slug: factreason-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factreason-com/openapi/factreason-com-stats-api-openapi.yml
consequence_counts:
  read: 16
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FactReason Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'FactReason exposes 20 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FactReason
provider_slug: factreason-com
slug: factreason-com-agentic-access
source_filename: factreason-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/factreason-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 16\n    acting: 4\n  by_consequence:\n    read: 16\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pricing\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys/create\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/packages/{registry}/{name}/advisory\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/report-error\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/packages/stats\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/balance\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/components\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/components/{partNumber}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/semantic\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apis\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apis/{service}/brief\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apis/{service}/deprecations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apis/deprecation-scan\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apis/auth-playbook\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/discover\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apis/{service}/breaking-changes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/apis/watches/subscribe\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/factreason-com/agentic-access/factreason-com-agentic-access.yml
summary_line: 20 operations · 4 acting
tags:
- Reference Data
- AI Agents
- Dependency Management
- API Catalog
- Upgrade Advisories
- Metered API
---
