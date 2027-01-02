---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 4
api_specs:
- filename: interlink-create-api-openapi.yml
  format: yaml
  label: Interlink Create API
  slug: interlink-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-create-api-openapi.yml
- filename: interlink-createpodgroup-api-openapi.yml
  format: yaml
  label: Interlink Create Pod Group API
  slug: interlink-createpodgroup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-createpodgroup-api-openapi.yml
- filename: interlink-delete-api-openapi.yml
  format: yaml
  label: Interlink Delete API
  slug: interlink-delete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-delete-api-openapi.yml
- filename: interlink-getlogs-api-openapi.yml
  format: yaml
  label: Interlink Get Logs API
  slug: interlink-getlogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-getlogs-api-openapi.yml
- filename: interlink-pinglink-api-openapi.yml
  format: yaml
  label: Interlink Pinglink API
  slug: interlink-pinglink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-pinglink-api-openapi.yml
- filename: interlink-status-api-openapi.yml
  format: yaml
  label: Interlink Status API
  slug: interlink-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interlink/openapi/interlink-status-api-openapi.yml
consequence_counts:
  read: 4
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Interlink Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Interlink exposes 15 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Interlink
provider_slug: interlink
slug: interlink-agentic-access
source_filename: interlink-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/interlink-openapi.json, openapi/plugin-openapi.json, openapi/sdk-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 11\n    connected: 4\n  by_consequence:\n    write: 11\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /create\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /createPodGroup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /delete\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getLogs\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pinglink\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /create\n  method: post\n  operationId: create_pod_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /createPodGroup\n  method: post\n  operationId: create_pod_group_createPodGroup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /delete\n  method: post\n  operationId: delete_pod_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status\n  method: get\n  operationId: status_pod_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getLogs\n  method: get\n  operationId: get_logs_getLogs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /create\n  method: post\n  operationId:\
  \ create_pod_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /delete\n  method: post\n  operationId: delete_pod_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status\n  method: get\n  operationId: get_status_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getLogs\n  method: get\n  operationId: get_logs_getLogs_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/interlink/agentic-access/interlink-agentic-access.yml
summary_line: 15 operations · 11 acting
tags:
- HPC
- Kubernetes
- Multi-Cluster
- Networking
- Virtual Kubelet
---
