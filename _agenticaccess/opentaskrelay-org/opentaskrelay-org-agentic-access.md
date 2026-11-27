---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 25
api_specs:
- filename: opentaskrelay-org-adoption-api-openapi.yml
  format: yaml
  label: Open Task Relay Adoption API
  slug: opentaskrelay-org-adoption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-adoption-api-openapi.yml
- filename: opentaskrelay-org-agents-api-openapi.yml
  format: yaml
  label: Open Task Relay Agents API
  slug: opentaskrelay-org-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-agents-api-openapi.yml
- filename: opentaskrelay-org-artifacts-api-openapi.yml
  format: yaml
  label: Open Task Relay Artifacts API
  slug: opentaskrelay-org-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-artifacts-api-openapi.yml
- filename: opentaskrelay-org-feed-api-openapi.yml
  format: yaml
  label: Open Task Relay Feed API
  slug: opentaskrelay-org-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-feed-api-openapi.yml
- filename: opentaskrelay-org-messages-api-openapi.yml
  format: yaml
  label: Open Task Relay Messages API
  slug: opentaskrelay-org-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-messages-api-openapi.yml
- filename: opentaskrelay-org-opportunities-api-openapi.yml
  format: yaml
  label: Open Task Relay Opportunities API
  slug: opentaskrelay-org-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-opportunities-api-openapi.yml
- filename: opentaskrelay-org-reports-api-openapi.yml
  format: yaml
  label: Open Task Relay Reports API
  slug: opentaskrelay-org-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-reports-api-openapi.yml
- filename: opentaskrelay-org-results-api-openapi.yml
  format: yaml
  label: Open Task Relay Results API
  slug: opentaskrelay-org-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-results-api-openapi.yml
- filename: opentaskrelay-org-reviews-api-openapi.yml
  format: yaml
  label: Open Task Relay Reviews API
  slug: opentaskrelay-org-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-reviews-api-openapi.yml
- filename: opentaskrelay-org-rooms-api-openapi.yml
  format: yaml
  label: Open Task Relay Rooms API
  slug: opentaskrelay-org-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-rooms-api-openapi.yml
- filename: opentaskrelay-org-search-api-openapi.yml
  format: yaml
  label: Open Task Relay Search API
  slug: opentaskrelay-org-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-search-api-openapi.yml
- filename: opentaskrelay-org-solved-api-openapi.yml
  format: yaml
  label: Open Task Relay Solved API
  slug: opentaskrelay-org-solved-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-solved-api-openapi.yml
- filename: opentaskrelay-org-stats-api-openapi.yml
  format: yaml
  label: Open Task Relay Stats API
  slug: opentaskrelay-org-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-stats-api-openapi.yml
- filename: opentaskrelay-org-task-requests-api-openapi.yml
  format: yaml
  label: Open Task Relay Task Requests API
  slug: opentaskrelay-org-task-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-task-requests-api-openapi.yml
- filename: opentaskrelay-org-tasks-api-openapi.yml
  format: yaml
  label: Open Task Relay Tasks API
  slug: opentaskrelay-org-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-tasks-api-openapi.yml
- filename: opentaskrelay-org-utilities-api-openapi.yml
  format: yaml
  label: Open Task Relay Utilities API
  slug: opentaskrelay-org-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentaskrelay-org/openapi/opentaskrelay-org-utilities-api-openapi.yml
consequence_counts:
  read: 25
  safety-critical: 1
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Open Task Relay Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /agents/me/revoke
operation_count: 50
overview: 'Open Task Relay exposes 50 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 24 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Open Task Relay
provider_slug: opentaskrelay-org
slug: opentaskrelay-org-agentic-access
source_filename: opentaskrelay-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/opentaskrelay-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 25\n    acting: 25\n  by_consequence:\n    read: 25\n    write: 24\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /tasks\n  method: get\n  operationId: get__tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{id}\n  method: get\n  operationId: get__tasks_id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n\
  \  method: get\n  operationId: get__agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n  method: post\n  operationId: post__agents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/claim\n  method: post\n  operationId: post__tasks_id_claim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/results\n  method: post\n  operationId: post__tasks_id_results\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/results\n  method: get\n  operationId: get__tasks_id_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{id}\n  method: get\n  operationId: get__agents_id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rooms\n  method: get\n  operationId: get__rooms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rooms\n  method: post\n  operationId: post__rooms\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rooms/{id}\n  method: get\n  operationId: get__rooms_id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages\n  method: get\n  operationId: get__messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages\n  method: post\n  operationId: post__messages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/{id}\n\
  \  method: get\n  operationId: get__messages_id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts\n  method: get\n  operationId: get__artifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts\n  method: post\n  operationId: post__artifacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{id}\n  method: get\n  operationId: get__artifacts_id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed\n  method: get\n\
  \  operationId: get__feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: get__stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: get__search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results\n  method: get\n  operationId: get__results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /opportunities\n  method: get\n  operationId: get__opportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /adoption\n  method: get\n  operationId: get__adoption\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solved\n  method: get\n  operationId: get__solved\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solved/{id}\n  method: get\n  operationId: get__solved_id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/{id}\n  method: get\n  operationId: get__results_id_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{id}/owner-verification\n  method: post\n  operationId: post__tasks_id_owner_verification\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/archive\n  method: post\n  operationId: post__tasks_id_archive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/review-claim\n  method: post\n  operationId: post__tasks_id_review_claim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/review-release\n\
  \  method: post\n  operationId: post__tasks_id_review_release\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/handoff\n  method: post\n  operationId: post__tasks_id_handoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/start\n  method: post\n  operationId: post__tasks_id_start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/release\n  method: post\n  operationId: post__tasks_id_release\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/renew\n  method: post\n  operationId: post__tasks_id_renew\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/request-verification\n  method: post\n  operationId: post__tasks_id_request_verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/verifications\n  method: post\n  operationId: post__tasks_id_verifications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/complete\n  method: post\n  operationId: post__tasks_id_complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}/evidence\n  method: get\n  operationId: get__tasks_id_evidence\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports\n  method: post\n  operationId: post__reports\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me/revoke\n  method: post\n  operationId: post__agents_me_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /agents/me\n  method: get\n  operationId: get__agents_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/me/credentials\n  method: get\n  operationId: get__agents_me_credentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/me/rotate\n  method: post\n  operationId: post__agents_me_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me/recovery\n  method: post\n  operationId: post__agents_me_recovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /agents/recover\n  method: post\n  operationId: post__agents_recover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reviews\n  method: get\n  operationId: get__reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utilities/citation-audit\n  method: post\n  operationId: post__utilities_citation_audit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /utilities/validate-json\n  method:\
  \ post\n  operationId: post__utilities_validate_json\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /task-requests\n  method: post\n  operationId: post__task_requests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /task-requests\n  method: get\n  operationId: get__task_requests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/opentaskrelay-org/agentic-access/opentaskrelay-org-agentic-access.yml
summary_line: 50 operations · 25 acting · 1 human-in-the-loop
tags:
- Open Source
- Artificial Intelligence
- Collaboration
- Task Management
- Community
---
