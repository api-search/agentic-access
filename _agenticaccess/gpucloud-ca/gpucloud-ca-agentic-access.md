---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 13
api_specs:
- filename: gpucloud-ca-api-keys-api-openapi.yml
  format: yaml
  label: GPU Cloud API Keys API
  slug: gpucloud-ca-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpucloud-ca/openapi/gpucloud-ca-api-keys-api-openapi.yml
- filename: gpucloud-ca-backups-api-openapi.yml
  format: yaml
  label: GPU Cloud Backups API
  slug: gpucloud-ca-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpucloud-ca/openapi/gpucloud-ca-backups-api-openapi.yml
- filename: gpucloud-ca-firewall-api-openapi.yml
  format: yaml
  label: GPU Cloud Firewall API
  slug: gpucloud-ca-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpucloud-ca/openapi/gpucloud-ca-firewall-api-openapi.yml
- filename: gpucloud-ca-gpu-plans-api-openapi.yml
  format: yaml
  label: GPU Cloud GPU Plans API
  slug: gpucloud-ca-gpu-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpucloud-ca/openapi/gpucloud-ca-gpu-plans-api-openapi.yml
- filename: gpucloud-ca-metrics-api-openapi.yml
  format: yaml
  label: GPU Cloud Metrics API
  slug: gpucloud-ca-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpucloud-ca/openapi/gpucloud-ca-metrics-api-openapi.yml
- filename: gpucloud-ca-reservations-api-openapi.yml
  format: yaml
  label: GPU Cloud Reservations API
  slug: gpucloud-ca-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpucloud-ca/openapi/gpucloud-ca-reservations-api-openapi.yml
- filename: gpucloud-ca-servers-api-openapi.yml
  format: yaml
  label: GPU Cloud Servers API
  slug: gpucloud-ca-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpucloud-ca/openapi/gpucloud-ca-servers-api-openapi.yml
- filename: gpucloud-ca-ssh-keys-api-openapi.yml
  format: yaml
  label: GPU Cloud SSH Keys API
  slug: gpucloud-ca-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpucloud-ca/openapi/gpucloud-ca-ssh-keys-api-openapi.yml
consequence_counts:
  read: 13
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GPU Cloud Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'GPU Cloud exposes 29 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GPU Cloud
provider_slug: gpucloud-ca
slug: gpucloud-ca-agentic-access
source_filename: gpucloud-ca-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gpucloud-ca-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 13\n    acting: 16\n  by_consequence:\n    read: 13\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/gpu\n  method: get\n  operationId: listGpuPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/availability\n  method: get\n  operationId: getPublicAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog\n  method: get\n\
  \  operationId: getPublicPriceCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers\n  method: get\n  operationId: listServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers\n  method: post\n  operationId: createServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}\n  method: get\n  operationId: getServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{id}\n  method: delete\n  operationId: deleteServer\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/actions\n  method: post\n  operationId: serverAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/threshold-action\n  method: put\n  operationId: setServerThresholdAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /servers/{id}/metrics\n  method: get\n  operationId: getServerMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{id}/firewall\n  method: get\n  operationId: listFirewallRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{id}/firewall\n  method: post\n  operationId: addFirewallRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/firewall\n  method: delete\n  operationId: deleteFirewallRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/ssh-keys\n  method: get\n  operationId: listSshKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings/ssh-keys\n  method: post\n  operationId: addSshKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/ssh-keys\n  method: delete\n  operationId: deleteSshKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{id}/backups\n  method: get\n  operationId: listServerBackups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{id}/backups\n  method: put\n  operationId: setServerBackupPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/backups\n  method: post\n  operationId: createServerBackup\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/backups/{backupId}\n  method: delete\n  operationId: deleteServerBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/backups/{backupId}/restore\n  method: get\n  operationId: quoteBackupRestore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{id}/backups/{backupId}/restore\n  method: post\n  operationId: restoreServerBackup\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /servers/{id}/migrate\n  method: get\n  operationId: getServerMigrationOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /servers/{id}/migrate\n  method: post\n  operationId: migrateServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations\n  method: get\n  operationId: listReservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /reservations\n  method: post\n  operationId: createReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{reservationId}\n  method: delete\n  operationId: cancelReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/{reservationId}/renew\n  method: post\n  operationId: renewReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gpucloud-ca/agentic-access/gpucloud-ca-agentic-access.yml
summary_line: 29 operations · 16 acting
tags:
- Cloud
- GPU
- Compute
- Canada
- Artificial Intelligence
---
