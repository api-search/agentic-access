---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 19
api_specs:
- filename: securitytrails-assets-api-openapi.yml
  format: yaml
  label: SecurityTrails Assets API
  slug: securitytrails-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-assets-api-openapi.yml
- filename: securitytrails-company-api-openapi.yml
  format: yaml
  label: SecurityTrails Company API
  slug: securitytrails-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-company-api-openapi.yml
- filename: securitytrails-downloads-api-openapi.yml
  format: yaml
  label: SecurityTrails Downloads API
  slug: securitytrails-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-downloads-api-openapi.yml
- filename: securitytrails-exposures-api-openapi.yml
  format: yaml
  label: SecurityTrails Exposures API
  slug: securitytrails-exposures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-exposures-api-openapi.yml
- filename: securitytrails-project-api-openapi.yml
  format: yaml
  label: SecurityTrails Project API
  slug: securitytrails-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-project-api-openapi.yml
- filename: securitytrails-reports-api-openapi.yml
  format: yaml
  label: SecurityTrails Reports API
  slug: securitytrails-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-reports-api-openapi.yml
- filename: securitytrails-reports-async-api-openapi.yml
  format: yaml
  label: SecurityTrails Reports Async API
  slug: securitytrails-reports-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-reports-async-api-openapi.yml
- filename: securitytrails-rules-api-openapi.yml
  format: yaml
  label: SecurityTrails Rules API
  slug: securitytrails-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-rules-api-openapi.yml
- filename: securitytrails-signatures-api-openapi.yml
  format: yaml
  label: SecurityTrails Signatures API
  slug: securitytrails-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-signatures-api-openapi.yml
- filename: securitytrails-tagging-api-openapi.yml
  format: yaml
  label: SecurityTrails Tagging API
  slug: securitytrails-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-tagging-api-openapi.yml
consequence_counts:
  read: 19
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SecurityTrails Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'SecurityTrails exposes 26 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SecurityTrails
provider_slug: securitytrails
slug: securitytrails-agentic-access
source_filename: securitytrails-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/securitytrails-action-center-api-openapi.yml, openapi/securitytrails-api-openapi.yml,\n  openapi/securitytrails-asi-project-api-openapi.yml, openapi/securitytrails-v2-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 19\n    acting: 7\n  by_consequence:\n    read: 19\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /reports/{project_id}/{report_type}\n  method: get\n  operationId: reports-report-type\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports_async/{project_id}/{report_type}\n  method: get\n\
  \  operationId: start-async-report-download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /downloads/status/{uuid}\n  method: get\n  operationId: get_downloads-status-uuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: Project-list_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/assets\n  method: get\n  operationId: Assets-find_assets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/assets/_search\n  method: post\n  operationId: Assets-search_assets\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/assets/{asset_id}\n  method: get\n  operationId: Assets-read_asset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/assets/{asset_id}/exposures\n  method: get\n  operationId: Assets-list_asset_exposures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/assets/{asset_id}/tags\n  method: post\n  operationId: Assets-bulk_add_remove_asset_tags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /projects/{project_id}/assets/{asset_id}/tags/{tag_name}\n  method: put\n  operationId: Assets-apply_tag_to_asset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/assets/{asset_id}/tags/{tag_name}\n  method: delete\n  operationId: Assets-remove_tag_from_asset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/exposures\n  method: get\n  operationId: Exposures-list_exposures\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/exposures/_bulk_get_evidence\n  method: post\n  operationId: Exposures-get_exposure_evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/exposures/{signature_id}\n  method: get\n  operationId: Exposures-get_exposure_assets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/filters\n  method: get\n  operationId: Assets-get_filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/filters\n  method: post\n  operationId: Assets-get_filters_with_filter\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/rules/_bulk_static_assets\n  method: post\n  operationId: Rules-manage_static_assets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/rules/static_assets\n  method: get\n  operationId: Rules-get_static_assets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/signatures\n  method: get\n  operationId: Signatures-list_signatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/signatures/{signature_id}\n\
  \  method: get\n  operationId: Signatures-get_signature\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/tags\n  method: get\n  operationId: Tagging-get_tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/tags/_bulk_tag_assets\n  method: post\n  operationId: Tagging-bulk_add_remove_assets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/tags/_bulk_tag_assets_by_filter\n  method: post\n  operationId: Tagging-bulk_tag_assets_by_filter\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/tags/_task_status/{task_id}\n  method: get\n  operationId: Tagging-get_custom_tag_task_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/tags/{tag_name}\n  method: post\n  operationId: Tagging-add_tag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company/{domain}/associated-ips\n  method: get\n  operationId: get-company-associated-ips\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/securitytrails/agentic-access/securitytrails-agentic-access.yml
summary_line: 26 operations · 7 acting
tags:
- Security
- Public APIs
- API
- Cyber Threat Intelligence
- Security Data
- Attack Surface Intelligence
- DNS
- WHOIS - Security - Public APIs
---
