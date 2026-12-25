---
acting_count: 71
action_class_counts:
  acting: 71
  connected: 48
api_specs:
- filename: dinglebear-ai-admin-api-openapi.yml
  format: yaml
  label: dingleBEAR Admin API
  slug: dinglebear-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-admin-api-openapi.yml
- filename: dinglebear-ai-artifacts-api-openapi.yml
  format: yaml
  label: dingleBEAR Artifacts API
  slug: dinglebear-ai-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-artifacts-api-openapi.yml
- filename: dinglebear-ai-codex-control-api-openapi.yml
  format: yaml
  label: dingleBEAR Codex Control API
  slug: dinglebear-ai-codex-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-codex-control-api-openapi.yml
- filename: dinglebear-ai-discovery-api-openapi.yml
  format: yaml
  label: dingleBEAR Discovery API
  slug: dinglebear-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-discovery-api-openapi.yml
- filename: dinglebear-ai-exploration-api-openapi.yml
  format: yaml
  label: dingleBEAR Exploration API
  slug: dinglebear-ai-exploration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-exploration-api-openapi.yml
- filename: dinglebear-ai-graph-api-openapi.yml
  format: yaml
  label: dingleBEAR Graph API
  slug: dinglebear-ai-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-graph-api-openapi.yml
- filename: dinglebear-ai-jobs-api-openapi.yml
  format: yaml
  label: dingleBEAR Jobs API
  slug: dinglebear-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-jobs-api-openapi.yml
- filename: dinglebear-ai-memory-api-openapi.yml
  format: yaml
  label: dingleBEAR Memory API
  slug: dinglebear-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-memory-api-openapi.yml
- filename: dinglebear-ai-mobile-api-openapi.yml
  format: yaml
  label: dingleBEAR Mobile API
  slug: dinglebear-ai-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-mobile-api-openapi.yml
- filename: dinglebear-ai-projections-api-openapi.yml
  format: yaml
  label: dingleBEAR Projections API
  slug: dinglebear-ai-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-projections-api-openapi.yml
- filename: dinglebear-ai-providers-api-openapi.yml
  format: yaml
  label: dingleBEAR Providers API
  slug: dinglebear-ai-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-providers-api-openapi.yml
- filename: dinglebear-ai-rag-api-openapi.yml
  format: yaml
  label: dingleBEAR Rag API
  slug: dinglebear-ai-rag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-rag-api-openapi.yml
- filename: dinglebear-ai-sources-api-openapi.yml
  format: yaml
  label: dingleBEAR Sources API
  slug: dinglebear-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-sources-api-openapi.yml
- filename: dinglebear-ai-system-api-openapi.yml
  format: yaml
  label: dingleBEAR System API
  slug: dinglebear-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-system-api-openapi.yml
- filename: dinglebear-ai-uploads-api-openapi.yml
  format: yaml
  label: dingleBEAR Uploads API
  slug: dinglebear-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-uploads-api-openapi.yml
- filename: dinglebear-ai-watch-api-openapi.yml
  format: yaml
  label: dingleBEAR Watch API
  slug: dinglebear-ai-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dinglebear-ai/openapi/dinglebear-ai-watch-api-openapi.yml
consequence_counts:
  read: 48
  safety-critical: 11
  write: 60
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 11
kind: agentic-access
layout: agentic-access
method: generated
name: dingleBEAR Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/codex/operations
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/codex/operations/{id}/approve
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/codex/operations/{id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/codex/operations/{id}/execute
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/codex/operations/{id}/reconcile
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/codex/read
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/codex/server-requests/{id}/respond
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/reset/exec
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/reset/plan
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/synthesis/account/login
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/synthesis/account/login/cancel
operation_count: 119
overview: 'dingleBEAR exposes 119 API operations that an AI agent could call, of which 71 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 48 read, 60 write, and 11 safety-critical.


  11 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: dingleBEAR
provider_slug: dinglebear-ai
slug: dinglebear-ai-agentic-access
source_filename: dinglebear-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/dinglebear-ai-axon-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 119\n  by_action_class:\n    connected: 48\n    acting: 71\n  by_consequence:\n    read: 48\n    write: 60\n    safety-critical: 11\n  human_in_the_loop_required: 11\noperations:\n- path: /healthz\n  method: get\n  operationId: healthz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readyz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/turns/{id}\n\
  \  method: get\n  operationId: v1_agent_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/turns/{id}/cancel\n  method: post\n  operationId: v1_agent_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/turns/{id}/events\n  method: get\n  operationId: v1_agent_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/turns/{id}/resume\n  method: post\n  operationId: v1_agent_resume\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/artifacts\n  method: get\n  operationId: list_artifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/artifacts/{artifact_id}\n  method: get\n  operationId: get_artifact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/artifacts/{artifact_id}/content\n  method: get\n  operationId: artifact_content\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ask\n  method: post\n  operationId: v1_ask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ask/stream\n  method: post\n  operationId: v1_ask_stream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brand\n  method: post\n  operationId: brand\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capabilities\n  method: get\n  operationId: v1_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat\n  method: post\n  operationId: v1_chat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/stream\n  method: post\n  operationId:\
  \ v1_chat_stream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/code-search\n  method: post\n  operationId: codeSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/codex\n  method: get\n  operationId: snapshot_openapi_marker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/codex/events\n  method: get\n  operationId: events_openapi_marker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/codex/operations\n  method: get\n  operationId: list_operations_openapi_marker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/codex/operations\n  method: post\n  operationId: create_operation_openapi_marker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/codex/operations/{id}/approve\n\
  \  method: post\n  operationId: approve_operation_openapi_marker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/codex/operations/{id}/cancel\n  method: post\n  operationId: cancel_operation_openapi_marker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/codex/operations/{id}/execute\n  method: post\n  operationId: execute_operation_openapi_marker\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/codex/operations/{id}/reconcile\n  method: post\n  operationId: reconcile_operation_openapi_marker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/codex/read\n  method: post\n  operationId: read_action_openapi_marker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n  \
  \  audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/codex/server-requests/{id}/respond\n  method: post\n  operationId: respond_to_server_request_openapi_marker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/codex/{resource}\n  method: get\n  operationId: resource_openapi_marker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections\n  method: get\n  operationId:\
  \ collections_openapi_marker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crawl\n  method: post\n  operationId: crawlSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/diff\n  method: post\n  operationId: diff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/doctor\n\
  \  method: get\n  operationId: doctor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains\n  method: get\n  operationId: domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/embed\n  method: post\n  operationId: embedSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/endpoints\n  method: post\n  operationId: endpoints\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluate\n  method: post\n  operationId: evaluate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extract\n  method: post\n  operationId: start_extract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/graph/edges/{edge_id}\n  method: get\n  operationId: get_edge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/kinds\n  method: get\n  operationId: kinds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/nodes/{node_id}\n  method: get\n  operationId: get_node\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/nodes/{node_id}/edges\n  method: get\n  operationId: get_node_edges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/query\n  method: post\n  operationId: graph_query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/graph/resolve\n  method: post\n  operationId: resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/graph/sources/{source_id}\n  method: get\n  operationId: get_source_subgraph\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ingest\n  method: post\n  operationId: ingestSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n  operationId: list_unified_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: delete\n  operationId: clear_unified_jobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - axon:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/cleanup\n  method: post\n  operationId: cleanup_unified_jobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/recover\n  method: post\n  operationId: recover_unified_jobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}\n  method:\
  \ get\n  operationId: unified_job_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/artifacts\n  method: get\n  operationId: unified_job_artifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/cancel\n  method: post\n  operationId: cancel_unified_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}/events\n  method: get\n  operationId: unified_job_events\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/retry\n  method: post\n  operationId: retry_unified_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}/stream\n  method: get\n  operationId: unified_job_stream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/map\n  method: post\n  operationId: map\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories\n  method: get\n  operationId: list_memories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories\n  method: post\n  operationId: remember_memory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/compact\n  method: post\n  operationId: compact_memories\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/context\n  method: post\n  operationId: memory_context\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/export\n  method: post\n  operationId: export_memories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/import\n  method: post\n  operationId: import_memories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/review\n  method: post\n  operationId: review_memories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/search\n  method: post\n  operationId: search_memories\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories/{memory_id}\n  method: get\n  operationId: show_memory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memories/{memory_id}\n  method: delete\n  operationId: forget_memory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}/archive\n  method: post\n  operationId: archive_memory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}/compact\n  method: post\n  operationId: compact_one_memory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}/contradict\n  method: post\n  operationId: contradict_memory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}/link\n  method: post\n  operationId: link_memory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}/pin\n  method: post\n  operationId: pin_memory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}/reinforce\n  method: post\n  operationId: reinforce_memory\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories/{memory_id}/supersede\n  method: post\n  operationId: supersede_memory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mobile/sessions\n  method: get\n  operationId: list_mobile_sessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/mobile/sessions/{id}\n  method: get\n  operationId: get_mobile_session\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mobile/sessions/{id}\n  method: put\n  operationId: upsert_mobile_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mobile/sessions/{id}\n  method: delete\n  operationId: delete_mobile_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/providers\n  method: get\n  operationId: list_providers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers/{provider}\n  method: get\n  operationId: get_provider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prune/exec\n  method: post\n  operationId: prune_exec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v1/prune/plan\n  method: post\n  operationId: prune_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prune/plans/{plan_id}\n  method: get\n  operationId: prune_get_plan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/query\n  method: post\n  operationId: query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research\n  method: post\n  operationId: research\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/research/stream\n  method: post\n  operationId: research_stream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reset/exec\n  method: post\n  operationId: execute_reset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/reset/plan\n  method: post\n  operationId: plan_reset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - axon:admin\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/reset/plans/{plan_id}\n  method: get\n  operationId: reset_get_plan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resolve\n  method: post\n  operationId: resolve_source\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/retrieve\n  method: post\n  operationId: retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scrape\n  method: post\n  operationId: scrapeSources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/screenshot\n  method: post\n  operationId: screenshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: post\n  operationId: index_source\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sources/{source_id}\n  method: get\n  operationId: get_source\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - axon:read\n    - axon:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suggest\n  method: post\n  operationId: suggest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    -\
  \ axon:read\n    - axon:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (38 KB total) ---\n# Full source: https://artifacts.apis.io/dinglebear-ai/agentic-access/dinglebear-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/dinglebear-ai/agentic-access/dinglebear-ai-agentic-access.yml
summary_line: 119 operations · 71 acting · 11 human-in-the-loop
tags:
- Company
- MCP
- Model Context Protocol
- Notifications
- Apprise
- Rust
- CLI
- Homelab
- Open Source
---
