---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: adaguard-io-badges-api-openapi.yml
  format: yaml
  label: ADAGuard Badges API
  slug: adaguard-io-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaguard-io/openapi/adaguard-io-badges-api-openapi.yml
- filename: adaguard-io-public-api-v1-api-openapi.yml
  format: yaml
  label: ADAGuard Public API v1 API
  slug: adaguard-io-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaguard-io/openapi/adaguard-io-public-api-v1-api-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ADAGuard Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'ADAGuard exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ADAGuard
provider_slug: adaguard-io
slug: adaguard-io-agentic-access
source_filename: adaguard-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/adaguard-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 3\n    connected: 8\n  by_consequence:\n    write: 3\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /scan\n  method: post\n  operationId: create_scan_v1_scan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /standards\n  method: get\n  operationId: list_standards_standards_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scan/{scan_id}/status\n  method: get\n  operationId: get_scan_status_v1_scan__scan_id__status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scan/{scan_id}/report\n  method: get\n  operationId: get_scan_report_v1_scan__scan_id__report_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scan/{scan_id}\n  method: get\n  operationId: get_scan_v1_scan__scan_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scan/{scan_id}\n  method: delete\n  operationId: delete_scan_v1_scan__scan_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth-sessions\n  method: get\n  operationId: list_auth_sessions_v1_auth_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth-sessions/{session_id}\n  method: delete\n  operationId: delete_auth_session_v1_auth_sessions__session_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scans\n  method: get\n  operationId: list_scans_v1_scans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans/stats\n  method: get\n  operationId: get_scan_stats_v1_scans_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{domain}.svg\n  method: get\n  operationId: get_score_badge_badge__domain__svg_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/adaguard-io/agentic-access/adaguard-io-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Accessibility
- Compliance
- Web Accessibility Testing
- ADA
- WCAG
- Software-as-a-Service
- E-Commerce
- Developer Tools
- MCP
---
