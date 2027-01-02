---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: me-sh-activity-api-openapi.yml
  format: yaml
  label: Mesh Activity API
  slug: me-sh-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-activity-api-openapi.yml
- filename: me-sh-contacts-api-openapi.yml
  format: yaml
  label: Mesh Contacts API
  slug: me-sh-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-contacts-api-openapi.yml
- filename: me-sh-enrichment-api-openapi.yml
  format: yaml
  label: Mesh Enrichment API
  slug: me-sh-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-enrichment-api-openapi.yml
- filename: me-sh-groups-api-openapi.yml
  format: yaml
  label: Mesh Groups API
  slug: me-sh-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-groups-api-openapi.yml
- filename: me-sh-notes-api-openapi.yml
  format: yaml
  label: Mesh Notes API
  slug: me-sh-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-notes-api-openapi.yml
- filename: me-sh-reconnect-api-openapi.yml
  format: yaml
  label: Mesh Reconnect API
  slug: me-sh-reconnect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-reconnect-api-openapi.yml
- filename: me-sh-search-api-openapi.yml
  format: yaml
  label: Mesh Search API
  slug: me-sh-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-search-api-openapi.yml
- filename: me-sh-timeline-api-openapi.yml
  format: yaml
  label: Mesh Timeline API
  slug: me-sh-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/me-sh/openapi/me-sh-timeline-api-openapi.yml
consequence_counts:
  read: 7
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Mesh Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/network/contacts/{contact_id}/reconnect/
operation_count: 14
overview: 'Mesh exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 6 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mesh
provider_slug: me-sh
slug: me-sh-agentic-access
source_filename: me-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/me-sh-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 7\n    acting: 7\n  by_consequence:\n    read: 7\n    write: 6\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /activity\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/{contact_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/bulk/\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/contacts/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network/contacts/{contact_id}/form/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contact_id}/timeline\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/network/contacts/{contact_id}/notes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/groups/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/groups/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v2/groups/{group_id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network/contacts/{contact_id}/reconnect/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/network/contacts/{contact_id}/reconnect/\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/profile-lookup/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/me-sh/agentic-access/me-sh-agentic-access.yml
summary_line: 14 operations · 7 acting · 1 human-in-the-loop
tags:
- Company
- CRM
- Personal CRM
- Contacts
- Relationship Management
- Productivity
- Networking
---
