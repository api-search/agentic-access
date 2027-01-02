---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 25
api_specs:
- filename: snipara-com-admin-api-openapi.yml
  format: yaml
  label: Snipara Admin API
  slug: snipara-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-admin-api-openapi.yml
- filename: snipara-com-document-imports-api-openapi.yml
  format: yaml
  label: Snipara Document Imports API
  slug: snipara-com-document-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-document-imports-api-openapi.yml
- filename: snipara-com-graphify-adapter-api-openapi.yml
  format: yaml
  label: Snipara Graphify Adapter API
  slug: snipara-com-graphify-adapter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-graphify-adapter-api-openapi.yml
- filename: snipara-com-health-api-openapi.yml
  format: yaml
  label: Snipara Health API
  slug: snipara-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-health-api-openapi.yml
- filename: snipara-com-integrator-api-openapi.yml
  format: yaml
  label: Snipara Integrator API
  slug: snipara-com-integrator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-integrator-api-openapi.yml
- filename: snipara-com-knowledge-lifecycle-api-openapi.yml
  format: yaml
  label: Snipara Knowledge Lifecycle API
  slug: snipara-com-knowledge-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-knowledge-lifecycle-api-openapi.yml
- filename: snipara-com-mcp-api-openapi.yml
  format: yaml
  label: Snipara MCP API
  slug: snipara-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-mcp-api-openapi.yml
- filename: snipara-com-mcp-oauth-api-openapi.yml
  format: yaml
  label: Snipara MCP OAuth API
  slug: snipara-com-mcp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-mcp-oauth-api-openapi.yml
- filename: snipara-com-mcp-transport-api-openapi.yml
  format: yaml
  label: Snipara MCP Transport API
  slug: snipara-com-mcp-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-mcp-transport-api-openapi.yml
- filename: snipara-com-memories-api-openapi.yml
  format: yaml
  label: Snipara Memories API
  slug: snipara-com-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-memories-api-openapi.yml
- filename: snipara-com-sse-api-openapi.yml
  format: yaml
  label: Snipara SSE API
  slug: snipara-com-sse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-sse-api-openapi.yml
consequence_counts:
  read: 25
  safety-critical: 1
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Snipara Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/integrator/clients/{client_id}/api-keys/{key_id}
operation_count: 45
overview: 'Snipara exposes 45 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 19 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Snipara
provider_slug: snipara-com
slug: snipara-com-agentic-access
source_filename: snipara-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/snipara-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 25\n    acting: 20\n  by_consequence:\n    read: 25\n    write: 19\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: mcp_server_card__well_known_mcp_server_card_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource_metadata_root_mcp__well_known_oauth_protected_resource_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: protected_resource_metadata_root__well_known_oauth_protected_resource_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource_metadata_root__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp/{project_id}\n  method: get\n  operationId: protected_resource_metadata__well_known_oauth_protected_resource_mcp__project_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/{project_id}/.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource_metadata_compat_mcp__project_id___well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp_account_endpoint_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcp_account_sse_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/{owner}/{repo}\n  method: post\n \
  \ operationId: mcp_endpoint_repo_mcp__owner___repo__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/{project_id}\n  method: post\n  operationId: mcp_endpoint_mcp__project_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/{project_id}\n  method: get\n  operationId: mcp_sse_mcp__project_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrator/workspace\n  method: post\n  operationId:\
  \ create_workspace_v1_integrator_workspace_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrator/workspace\n  method: get\n  operationId: get_workspace_v1_integrator_workspace_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrator/workspace\n  method: patch\n  operationId: update_workspace_v1_integrator_workspace_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrator/clients\n\
  \  method: post\n  operationId: create_client_v1_integrator_clients_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrator/clients\n  method: get\n  operationId: list_clients_v1_integrator_clients_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrator/clients/{client_id}\n  method: get\n  operationId: get_client_v1_integrator_clients__client_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrator/clients/{client_id}\n  method: patch\n  operationId: update_client_v1_integrator_clients__client_id__patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrator/clients/{client_id}\n  method: delete\n  operationId: delete_client_v1_integrator_clients__client_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrator/clients/{client_id}/api-keys\n  method: post\n  operationId: create_api_key_v1_integrator_clients__client_id__api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrator/clients/{client_id}/api-keys\n  method: get\n  operationId: list_api_keys_v1_integrator_clients__client_id__api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrator/clients/{client_id}/api-keys/{key_id}\n  method: delete\n  operationId: revoke_api_key_v1_integrator_clients__client_id__api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/{project_id}/graphify/graph.json\n  method: get\n  operationId: export_graphify_graph_v1__project_id__graphify_graph_json_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{project_id}/knowledge-lifecycle/{job_id}\n  method: get\n  operationId: knowledge_lifecycle_status_v1__project_id__knowledge_lifecycle__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{project_id}/knowledge-lifecycle/{job_id}/review\n  method: get\n  operationId: knowledge_lifecycle_review_v1__project_id__knowledge_lifecycle__job_id__review_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{project_id}/document-imports/public-url\n  method: post\n  operationId: resolve_public_url_import_v1__project_id__document_imports_public_url_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: readiness_check_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{project_id}/mcp\n  method: post\n  operationId: mcp_endpoint_v1__project_id__mcp_post\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/{team_slug}/mcp\n  method: post\n  operationId: team_mcp_endpoint_v1_team__team_slug__mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/team/{team_id}\n  method: post\n  operationId: team_mcp_transport_endpoint_mcp_team__team_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/{project_id}/context\n  method: get\n  operationId: get_context_v1__project_id__context_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{project_id}/limits\n  method: get\n  operationId: get_limits_v1__project_id__limits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{project_id}/stats\n  method: get\n  operationId: get_stats_v1__project_id__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/demo-analytics\n  method: get\n  operationId: demo_analytics_v1_admin_demo_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /v1/admin/clear-rate-limit\n  method: post\n  operationId: admin_clear_rate_limit_v1_admin_clear_rate_limit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{project_id}/project-decisions/query-embedding\n  method: post\n  operationId: project_decision_query_embedding_v1__project_id__project_decisions_query_embedding_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{project_id}/project-decisions/embeddings/backfill\n  method: post\n  operationId: backfill_project_decision_embeddings_endpoint_v1__project_id__project_decisions_embeddings_backfill_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{project_id}/reindex\n  method: post\n  operationId: reindex_project_v1__project_id__reindex_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{project_id}/reindex/{job_id}\n  method: get\n  operationId: get_reindex_status_v1__project_id__reindex__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{project_id}/memories/recall\n  method: get\n\
  \  operationId: recall_memories_v1__project_id__memories_recall_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{project_id}/memories\n  method: post\n  operationId: create_memory_v1__project_id__memories_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{project_id}/mcp/sse\n  method: get\n  operationId: mcp_sse_endpoint_v1__project_id__mcp_sse_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{project_id}/mcp/sse\n  method: post\n  operationId: mcp_sse_endpoint_post_v1__project_id__mcp_sse_post\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/snipara-com/agentic-access/snipara-com-agentic-access.yml
summary_line: 45 operations · 20 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Developer Tools
- Project Management
- Memory
- Context
---
