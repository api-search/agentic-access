---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 5
api_specs:
- filename: neckrez-tech-catalogue-api-openapi.yml
  format: yaml
  label: Neckrez Catalogue API
  slug: neckrez-tech-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neckrez-tech/openapi/neckrez-tech-catalogue-api-openapi.yml
- filename: neckrez-tech-public-api-api-openapi.yml
  format: yaml
  label: Neckrez Public API
  slug: neckrez-tech-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neckrez-tech/openapi/neckrez-tech-public-api-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 2
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Neckrez Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/servers/{server_id}/reboot
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/servers/{server_id}/stop
operation_count: 15
overview: 'Neckrez exposes 15 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 8 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Neckrez
provider_slug: neckrez-tech
slug: neckrez-tech-agentic-access
source_filename: neckrez-tech-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/neckrez-tech-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 5\n    acting: 10\n  by_consequence:\n    read: 5\n    write: 8\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/servers\n  method: get\n  operationId: get_api_v1_servers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers\n  method: post\n  operationId: post_api_v1_servers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/bulk\n  method: post\n  operationId: post_api_v1_servers_bulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server_id}\n  method: get\n  operationId: get_api_v1_servers_server_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server_id}\n  method: delete\n  operationId: delete_api_v1_servers_server_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server_id}/reboot\n  method: post\n  operationId: post_api_v1_servers_server_id_reboot\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/servers/{server_id}/stop\n  method: post\n  operationId: post_api_v1_servers_server_id_stop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/servers/{server_id}/start\n\
  \  method: post\n  operationId: post_api_v1_servers_server_id_start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/{server_id}/swap-ip\n  method: post\n  operationId: post_api_v1_servers_server_id_swap_ip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/backups\n  method: get\n  operationId: get_api_v1_backups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/backups\n  method: post\n\
  \  operationId: post_api_v1_backups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/backups/{backup_id}/restore\n  method: post\n  operationId: post_api_v1_backups_backup_id_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/backups/{backup_id}\n  method: delete\n  operationId: delete_api_v1_backups_backup_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing\n  method: get\n  operationId: get_api_v1_billing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/meta\n  method: get\n  operationId: getCatalogue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/neckrez-tech/agentic-access/neckrez-tech-agentic-access.yml
summary_line: 15 operations · 10 acting · 2 human-in-the-loop
tags:
- Hosting
- VPS
- Crypto Payments
- Cloud
---
