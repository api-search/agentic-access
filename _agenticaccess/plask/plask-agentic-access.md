---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 9
api_specs:
- filename: plask-health-api-openapi.yml
  format: yaml
  label: Plask Health API
  slug: plask-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-health-api-openapi.yml
- filename: plask-internal-api-openapi.yml
  format: yaml
  label: Plask Internal API
  slug: plask-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-internal-api-openapi.yml
- filename: plask-jobs-api-openapi.yml
  format: yaml
  label: Plask Jobs API
  slug: plask-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-jobs-api-openapi.yml
- filename: plask-keys-api-openapi.yml
  format: yaml
  label: Plask Keys API
  slug: plask-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-keys-api-openapi.yml
- filename: plask-me-api-openapi.yml
  format: yaml
  label: Plask Me API
  slug: plask-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-me-api-openapi.yml
- filename: plask-realtime-api-openapi.yml
  format: yaml
  label: Plask Realtime API
  slug: plask-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-realtime-api-openapi.yml
- filename: plask-uploads-api-openapi.yml
  format: yaml
  label: Plask Uploads API
  slug: plask-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-uploads-api-openapi.yml
- filename: plask-usage-api-openapi.yml
  format: yaml
  label: Plask Usage API
  slug: plask-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plask/openapi/plask-usage-api-openapi.yml
consequence_counts:
  read: 9
  safety-critical: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Plask Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{key_id}
operation_count: 25
overview: 'Plask exposes 25 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 15 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Plask
provider_slug: plask
slug: plask-agentic-access
source_filename: plask-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/pose-api-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 9\n    acting: 16\n  by_consequence:\n    read: 9\n    write: 15\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /internal/realtime/{session_id}/provider\n  method: get\n  operationId: provider_active_internal_realtime__session_id__provider_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/realtime/{session_id}/provider\n  method: post\n  operationId: provider_call_internal_realtime__session_id__provider_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: create_key_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: get\n  operationId: keys_v1_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /v1/keys/{key_id}\n  method: delete\n  operationId: revoke_key_v1_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: me_v1_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: get\n  operationId: jobs_v1_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: post\n  operationId: submit_v1_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads\n  method: post\n  operationId: upload_v1_uploads_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{upload_id}/complete\n  method: post\n  operationId: seal_v1_uploads__upload_id__complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_job_v1_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/cancel\n  method: post\n  operationId: cancel_v1_jobs__job_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}/result\n  method: get\n  operationId: result_v1_jobs__job_id__result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/jobs/{job_id}/events\n  method: get\n  operationId: events_v1_jobs__job_id__events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/realtime/sessions\n  method: post\n  operationId: session_v1_realtime_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/realtime/sessions/{session_id}/token\n  method: post\n  operationId: stream_token_v1_realtime_sessions__session_id__token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /v1/realtime/sessions/{session_id}/close\n  method: post\n  operationId: close_session_v1_realtime_sessions__session_id__close_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/jobs/claim\n  method: post\n  operationId: claim_internal_jobs_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/jobs/{job_id}/heartbeat\n  method: post\n  operationId: heartbeat_internal_jobs__job_id__heartbeat_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/jobs/{job_id}/progress\n  method: post\n  operationId: progress_internal_jobs__job_id__progress_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/jobs/{job_id}/artifact\n  method: post\n  operationId: artifact_internal_jobs__job_id__artifact_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /internal/jobs/{job_id}/complete\n  method: post\n  operationId: complete_internal_jobs__job_id__complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/jobs/{job_id}/fail\n  method: post\n  operationId: fail_internal_jobs__job_id__fail_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/plask/agentic-access/plask-agentic-access.yml
summary_line: 25 operations · 16 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Motion Capture
- 3DAnimation
- Video Processing
---
