---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 16
api_specs:
- filename: georgiacommons-org-bulk-api-openapi.yml
  format: yaml
  label: Georgia Commons Bulk API
  slug: georgiacommons-org-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacommons-org/openapi/georgiacommons-org-bulk-api-openapi.yml
- filename: georgiacommons-org-chat-api-openapi.yml
  format: yaml
  label: Georgia Commons Chat API
  slug: georgiacommons-org-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacommons-org/openapi/georgiacommons-org-chat-api-openapi.yml
- filename: georgiacommons-org-coverage-api-openapi.yml
  format: yaml
  label: Georgia Commons Coverage API
  slug: georgiacommons-org-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacommons-org/openapi/georgiacommons-org-coverage-api-openapi.yml
- filename: georgiacommons-org-documents-api-openapi.yml
  format: yaml
  label: Georgia Commons Documents API
  slug: georgiacommons-org-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacommons-org/openapi/georgiacommons-org-documents-api-openapi.yml
- filename: georgiacommons-org-georgia-commons-api-api-openapi.yml
  format: yaml
  label: Georgia Commons Georgia Commons API
  slug: georgiacommons-org-georgia-commons-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacommons-org/openapi/georgiacommons-org-georgia-commons-api-api-openapi.yml
- filename: georgiacommons-org-health-api-openapi.yml
  format: yaml
  label: Georgia Commons Health API
  slug: georgiacommons-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacommons-org/openapi/georgiacommons-org-health-api-openapi.yml
- filename: georgiacommons-org-search-api-openapi.yml
  format: yaml
  label: Georgia Commons Search API
  slug: georgiacommons-org-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacommons-org/openapi/georgiacommons-org-search-api-openapi.yml
- filename: georgiacommons-org-sitemap-api-openapi.yml
  format: yaml
  label: Georgia Commons Sitemap API
  slug: georgiacommons-org-sitemap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacommons-org/openapi/georgiacommons-org-sitemap-api-openapi.yml
- filename: georgiacommons-org-status-api-openapi.yml
  format: yaml
  label: Georgia Commons Status API
  slug: georgiacommons-org-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacommons-org/openapi/georgiacommons-org-status-api-openapi.yml
- filename: georgiacommons-org-usage-api-openapi.yml
  format: yaml
  label: Georgia Commons Usage API
  slug: georgiacommons-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacommons-org/openapi/georgiacommons-org-usage-api-openapi.yml
- filename: georgiacommons-org-verify-api-openapi.yml
  format: yaml
  label: Georgia Commons Verify API
  slug: georgiacommons-org-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacommons-org/openapi/georgiacommons-org-verify-api-openapi.yml
consequence_counts:
  read: 16
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Georgia Commons Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Georgia Commons exposes 19 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Georgia Commons
provider_slug: georgiacommons-org
slug: georgiacommons-org-agentic-access
source_filename: georgiacommons-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/georgiacommons-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 16\n    acting: 3\n  by_consequence:\n    read: 16\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/search\n  method: get\n  operationId: search_route_api_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/markdown\n  method: get\n  operationId: search_markdown_api_search_markdown_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /api/resolve\n  method: get\n  operationId: resolve_route_api_resolve_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/documents\n  method: get\n  operationId: documents_batch_api_documents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/documents/{ident}\n  method: get\n  operationId: document_api_documents__ident__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/verify\n  method: post\n  operationId: verify_api_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/coverage\n  method: get\n  operationId: coverage_route_api_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/coverage/markdown\n  method: get\n  operationId: coverage_markdown_route_api_coverage_markdown_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/describe\n  method: get\n  operationId: describe_route_api_describe_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/describe/markdown\n  method: get\n  operationId: describe_markdown_api_describe_markdown_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sitemap-entries\n  method: get\n  operationId: sitemap_entries_api_sitemap_entries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pages\n  method: get\n  operationId: page_api_pages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/beacon\n  method: post\n  operationId: beacon_api_beacon_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/status/nightly\n  method: get\n  operationId: nightly_status_api_status_nightly_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bulk\n  method: get\n  operationId: bulk_api_bulk_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bulk/{collection}/{filename}\n  method: get\n  operationId: bulk_file_api_bulk__collection___filename__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ask\n  method: post\n  operationId: ask_route_api_ask_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: index__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/georgiacommons-org/agentic-access/georgiacommons-org-agentic-access.yml
summary_line: 19 operations · 3 acting
tags:
- Bills
- Court Opinions
- Code
- Meetings
- Public Data
- Government Documents
- AI Assistant
---
