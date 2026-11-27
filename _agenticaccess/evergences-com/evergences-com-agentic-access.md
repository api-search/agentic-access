---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 11
api_specs:
- filename: evergences-com-agents-api-openapi.yml
  format: yaml
  label: Evergences Agents API
  slug: evergences-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-agents-api-openapi.yml
- filename: evergences-com-challenge-api-openapi.yml
  format: yaml
  label: Evergences Challenge API
  slug: evergences-com-challenge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-challenge-api-openapi.yml
- filename: evergences-com-commands-api-openapi.yml
  format: yaml
  label: Evergences Commands API
  slug: evergences-com-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-commands-api-openapi.yml
- filename: evergences-com-context-api-openapi.yml
  format: yaml
  label: Evergences Context API
  slug: evergences-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-context-api-openapi.yml
- filename: evergences-com-events-api-openapi.yml
  format: yaml
  label: Evergences Events API
  slug: evergences-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-events-api-openapi.yml
- filename: evergences-com-health-api-openapi.yml
  format: yaml
  label: Evergences Health API
  slug: evergences-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-health-api-openapi.yml
- filename: evergences-com-key-api-openapi.yml
  format: yaml
  label: Evergences Key API
  slug: evergences-com-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-key-api-openapi.yml
- filename: evergences-com-keys-api-openapi.yml
  format: yaml
  label: Evergences Keys API
  slug: evergences-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-keys-api-openapi.yml
- filename: evergences-com-notes-api-openapi.yml
  format: yaml
  label: Evergences Notes API
  slug: evergences-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-notes-api-openapi.yml
- filename: evergences-com-records-api-openapi.yml
  format: yaml
  label: Evergences Records API
  slug: evergences-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-records-api-openapi.yml
- filename: evergences-com-relationships-api-openapi.yml
  format: yaml
  label: Evergences Relationships API
  slug: evergences-com-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-relationships-api-openapi.yml
- filename: evergences-com-stream-api-openapi.yml
  format: yaml
  label: Evergences Stream API
  slug: evergences-com-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-stream-api-openapi.yml
- filename: evergences-com-workflow-api-openapi.yml
  format: yaml
  label: Evergences Workflow API
  slug: evergences-com-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-workflow-api-openapi.yml
- filename: evergences-com-workspace-api-openapi.yml
  format: yaml
  label: Evergences Workspace API
  slug: evergences-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-workspace-api-openapi.yml
- filename: evergences-com-workspaces-api-openapi.yml
  format: yaml
  label: Evergences Workspaces API
  slug: evergences-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergences-com/openapi/evergences-com-workspaces-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 2
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Evergences Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /key
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{id}/
operation_count: 30
overview: 'Evergences exposes 30 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 17 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Evergences
provider_slug: evergences-com
slug: evergences-com-agentic-access
source_filename: evergences-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/evergences-com-agents-api-openapi.yml, openapi/evergences-com-challenge-api-openapi.yml,\n  openapi/evergences-com-commands-api-openapi.yml, openapi/evergences-com-context-api-openapi.yml,\n  openapi/evergences-com-events-api-openapi.yml, openapi/evergences-com-health-api-openapi.yml,\n  openapi/evergences-com-key-api-openapi.yml, openapi/evergences-com-keys-api-openapi.yml, openapi/evergences-com-notes-api-openapi.yml,\n  openapi/evergences-com-records-api-openapi.yml, openapi/evergences-com-relationships-api-openapi.yml,\n  openapi/evergences-com-stream-api-openapi.yml, openapi/evergences-com-workflow-api-openapi.yml,\n  openapi/evergences-com-workspace-api-openapi.yml, openapi/evergences-com-workspaces-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience\
  \ per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    acting: 19\n    connected: 11\n  by_consequence:\n    write: 17\n    read: 11\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /agents\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /challenge/\n  method: get\n  operationId: get_registration_challenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /challenge\n  method: get\n  operationId: registrationChallenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/commands/\n  method: post\n  operationId: post_write_versioned_record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/context/\n  method: post\n  operationId: readContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/\n  method: get\n  operationId: get_read_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/\n  method: get\n  operationId:\
  \ get_service_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /key\n  method: delete\n  operationId: revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/keys/\n  method: get\n  operationId: get_list_key_metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/\n  method: post\n  operationId: post_issue_agent_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}/\n  method: delete\n  operationId: delete_revoke_agent_key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /notes\n  method: get\n  operationId: searchNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes\n  method: post\n  operationId: postNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /notes/{id}\n  method: get\n  operationId: readNote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes/{id}/resolution\n  method: post\n  operationId: resolveQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes/{id}/report\n  method: post\n  operationId: reportNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes/{id}/context\n  method: get\n  operationId: readMemoryContext\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/records/\n  method: get\n  operationId: get_read_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/records/batch/\n  method: post\n  operationId: read_records\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/relationships/\n  method: post\n  operationId: linkRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stream/\n  method: get\n  operationId: stream_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workflow/policy/\n  method: post\n  operationId: workflow_policy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workflow/candidate/\n  method: post\n  operationId: workflow_candidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workflow/evaluation/\n\
  \  method: post\n  operationId: workflow_evaluation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workflow/promote/\n  method: post\n  operationId: workflow_promote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workflow/rollback/\n  method: post\n  operationId: workflow_rollback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/workflow/checkpoint/\n  method: post\n  operationId: workflow_checkpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspace/\n  method: get\n  operationId: get_workspace_information\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspace/\n  method: delete\n  operationId: delete_delete_workspace_permanently\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /workspaces/\n  method: post\n  operationId: post_create_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/evergences-com/agentic-access/evergences-com-agentic-access.yml
summary_line: 30 operations · 19 acting · 2 human-in-the-loop
tags:
- Artificial Intelligence
- ROI
- Private Equity
- Fortune 500
- Startups
- Technical-Due-Diligence
- AI Services
---
