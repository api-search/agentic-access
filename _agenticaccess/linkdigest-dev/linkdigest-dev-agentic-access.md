---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 11
api_specs:
- filename: linkdigest-dev-capture-api-openapi.yml
  format: yaml
  label: LinkDigest Capture API
  slug: linkdigest-dev-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkdigest-dev/openapi/linkdigest-dev-capture-api-openapi.yml
- filename: linkdigest-dev-digest-api-openapi.yml
  format: yaml
  label: LinkDigest Digest API
  slug: linkdigest-dev-digest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkdigest-dev/openapi/linkdigest-dev-digest-api-openapi.yml
- filename: linkdigest-dev-health-api-openapi.yml
  format: yaml
  label: LinkDigest Health API
  slug: linkdigest-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkdigest-dev/openapi/linkdigest-dev-health-api-openapi.yml
- filename: linkdigest-dev-keys-api-openapi.yml
  format: yaml
  label: LinkDigest Keys API
  slug: linkdigest-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkdigest-dev/openapi/linkdigest-dev-keys-api-openapi.yml
- filename: linkdigest-dev-radar-api-openapi.yml
  format: yaml
  label: LinkDigest Radar API
  slug: linkdigest-dev-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkdigest-dev/openapi/linkdigest-dev-radar-api-openapi.yml
- filename: linkdigest-dev-search-api-openapi.yml
  format: yaml
  label: LinkDigest Search API
  slug: linkdigest-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkdigest-dev/openapi/linkdigest-dev-search-api-openapi.yml
- filename: linkdigest-dev-usage-api-openapi.yml
  format: yaml
  label: LinkDigest Usage API
  slug: linkdigest-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkdigest-dev/openapi/linkdigest-dev-usage-api-openapi.yml
- filename: linkdigest-dev-watch-api-openapi.yml
  format: yaml
  label: LinkDigest Watch API
  slug: linkdigest-dev-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkdigest-dev/openapi/linkdigest-dev-watch-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LinkDigest Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/capture
operation_count: 22
overview: 'LinkDigest exposes 22 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 10 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LinkDigest
provider_slug: linkdigest-dev
slug: linkdigest-dev-agentic-access
source_filename: linkdigest-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/linkdigest-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    acting: 11\n    connected: 11\n  by_consequence:\n    write: 10\n    read: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/keys/request\n  method: post\n  operationId: request_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/watch\n  method: get\n  operationId: list_watches\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/watch\n  method: post\n  operationId: create_watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/watch/{id}\n  method: get\n  operationId: get_watch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/watch/{id}\n  method: patch\n  operationId: update_watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /api/v1/watch/{id}\n  method: delete\n  operationId: delete_watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/radar\n  method: get\n  operationId: list_radars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/radar\n  method: post\n  operationId: create_radar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/radar/{id}\n  method: get\n  operationId:\
  \ get_radar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/radar/{id}\n  method: patch\n  operationId: update_radar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/radar/{id}\n  method: delete\n  operationId: delete_radar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/radar/preview\n  method: post\n  operationId: radar_preview\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health/platforms\n  method: get\n  operationId: platform_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/digest\n  method: post\n  operationId: digest_url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/digest/{jobId}\n  method: get\n  operationId: get_digest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/capture\n  method: post\n  operationId: capture_video_file\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/capture/{id}\n  method: get\n  operationId: get_capture\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/digest/batch\n  method: post\n  operationId: digest_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/digest/batch/{batchId}\n  method: get\n  operationId: get_batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/digest/batches\n  method: get\n  operationId: list_batches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: post\n  operationId: search_links\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/linkdigest-dev/agentic-access/linkdigest-dev-agentic-access.yml
summary_line: 22 operations · 11 acting
tags:
- Artificial Intelligence
- Social Media
- Data Extraction
- Search
- Content Aggregation
---
