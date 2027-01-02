---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 31
api_specs:
- filename: hopmoen-com-analytics-api-openapi.yml
  format: yaml
  label: Hopmoen Analytics API
  slug: hopmoen-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-analytics-api-openapi.yml
- filename: hopmoen-com-auth-api-openapi.yml
  format: yaml
  label: Hopmoen Auth API
  slug: hopmoen-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-auth-api-openapi.yml
- filename: hopmoen-com-brand-api-openapi.yml
  format: yaml
  label: Hopmoen Brand API
  slug: hopmoen-com-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-brand-api-openapi.yml
- filename: hopmoen-com-facets-api-openapi.yml
  format: yaml
  label: Hopmoen Facets API
  slug: hopmoen-com-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-facets-api-openapi.yml
- filename: hopmoen-com-favicon-ico-api-openapi.yml
  format: yaml
  label: Hopmoen Favicon.ico API
  slug: hopmoen-com-favicon-ico-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-favicon-ico-api-openapi.yml
- filename: hopmoen-com-filters-api-openapi.yml
  format: yaml
  label: Hopmoen Filters API
  slug: hopmoen-com-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-filters-api-openapi.yml
- filename: hopmoen-com-health-api-openapi.yml
  format: yaml
  label: Hopmoen Health API
  slug: hopmoen-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-health-api-openapi.yml
- filename: hopmoen-com-hopmoen-api-openapi.yml
  format: yaml
  label: Hopmoen Hopmoen API
  slug: hopmoen-com-hopmoen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-hopmoen-api-openapi.yml
- filename: hopmoen-com-keys-api-openapi.yml
  format: yaml
  label: Hopmoen Keys API
  slug: hopmoen-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-keys-api-openapi.yml
- filename: hopmoen-com-mcp-api-openapi.yml
  format: yaml
  label: Hopmoen MCP API
  slug: hopmoen-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-mcp-api-openapi.yml
- filename: hopmoen-com-me-api-openapi.yml
  format: yaml
  label: Hopmoen Me API
  slug: hopmoen-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-me-api-openapi.yml
- filename: hopmoen-com-openapi-json-api-openapi.yml
  format: yaml
  label: Hopmoen Openapi.json API
  slug: hopmoen-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-openapi-json-api-openapi.yml
- filename: hopmoen-com-privacy-api-openapi.yml
  format: yaml
  label: Hopmoen Privacy API
  slug: hopmoen-com-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-privacy-api-openapi.yml
- filename: hopmoen-com-providers-api-openapi.yml
  format: yaml
  label: Hopmoen Providers API
  slug: hopmoen-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-providers-api-openapi.yml
- filename: hopmoen-com-stats-api-openapi.yml
  format: yaml
  label: Hopmoen Stats API
  slug: hopmoen-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-stats-api-openapi.yml
- filename: hopmoen-com-well-known-api-openapi.yml
  format: yaml
  label: Hopmoen .well Known API
  slug: hopmoen-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopmoen-com/openapi/hopmoen-com-well-known-api-openapi.yml
consequence_counts:
  read: 31
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Hopmoen Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/keys/{key_id}/revoke
operation_count: 35
overview: 'Hopmoen exposes 35 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hopmoen
provider_slug: hopmoen-com
slug: hopmoen-com-agentic-access
source_filename: hopmoen-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/app-openapi.json, openapi/docs-openapi.json, openapi/openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 31\n    acting: 4\n  by_consequence:\n    read: 31\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /auth/login\n  method: get\n  operationId: auth_login_auth_login_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/callback\n  method: get\n  operationId: auth_callback_auth_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/logout\n  method: get\n  operationId: auth_logout_auth_logout_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me\n  method: get\n  operationId: api_me_api_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: health_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/filters\n  method: get\n  operationId: get_filters_api_filters_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics\n  method: get\n  operationId: get_analytics_api_analytics_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers/export\n  method: get\n  operationId: export_providers_api_providers_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers/{npi}\n  method: get\n  operationId: get_provider_api_providers__npi__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers\n  method: get\n  operationId: list_providers_api_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /privacy\n  method: get\n  operationId: privacy_privacy_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: index__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand/{name}\n  method: get\n  operationId: brand_file_brand__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /favicon.ico\n  method: get\n  operationId: favicon_favicon_ico_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys\n  method: get\n  operationId: list_keys_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys\n  method: post\n  operationId:\
  \ create_key_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys/{key_id}/revoke\n  method: post\n  operationId: revoke_key_api_keys__key_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/providers\n  method: get\n  operationId: v1_providers_v1_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{npi}\n  method: get\n\
  \  operationId: v1_provider_v1_providers__npi__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/facets\n  method: get\n  operationId: v1_facets_v1_facets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: v1_stats_v1_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: v1_openapi_v1_openapi_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: mcp_get_not_allowed_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp_post_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: delete\n  operationId: mcp_delete_not_allowed_mcp_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: options\n  operationId: mcp_options_mcp_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /.well-known/mcp-registry-auth\n  method: get\n  operationId: mcp_registry_auth__well_known_mcp_registry_auth_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers\n  method: get\n  operationId: v1_providers_v1_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{npi}\n  method: get\n  operationId: v1_provider_v1_providers__npi__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/facets\n  method: get\n  operationId: v1_facets_v1_facets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId:\
  \ v1_stats_v1_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers\n  method: get\n  operationId: v1_providers_v1_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{npi}\n  method: get\n  operationId: v1_provider_v1_providers__npi__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/facets\n  method: get\n  operationId: v1_facets_v1_facets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: v1_stats_v1_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hopmoen-com/agentic-access/hopmoen-com-agentic-access.yml
summary_line: 35 operations · 4 acting · 1 human-in-the-loop
tags:
- Company
- Healthcare
- Data
- MCP
---
