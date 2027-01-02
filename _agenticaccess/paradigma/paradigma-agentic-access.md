---
acting_count: 111
action_class_counts:
  acting: 111
  connected: 76
api_specs:
- filename: paradigma-admin-api-openapi.yml
  format: yaml
  label: Paradigma Admin API
  slug: paradigma-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-admin-api-openapi.yml
- filename: paradigma-auth-api-openapi.yml
  format: yaml
  label: Paradigma Auth API
  slug: paradigma-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-auth-api-openapi.yml
- filename: paradigma-author-links-api-openapi.yml
  format: yaml
  label: Paradigma Author Links API
  slug: paradigma-author-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-author-links-api-openapi.yml
- filename: paradigma-blobs-api-openapi.yml
  format: yaml
  label: Paradigma Blobs API
  slug: paradigma-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-blobs-api-openapi.yml
- filename: paradigma-credits-api-openapi.yml
  format: yaml
  label: Paradigma Credits API
  slug: paradigma-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-credits-api-openapi.yml
- filename: paradigma-feedback-api-openapi.yml
  format: yaml
  label: Paradigma Feedback API
  slug: paradigma-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-feedback-api-openapi.yml
- filename: paradigma-graphs-api-openapi.yml
  format: yaml
  label: Paradigma Graphs API
  slug: paradigma-graphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-graphs-api-openapi.yml
- filename: paradigma-mcp-api-keys-api-openapi.yml
  format: yaml
  label: Paradigma MCP API Keys API
  slug: paradigma-mcp-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-mcp-api-keys-api-openapi.yml
- filename: paradigma-mcp-api-openapi.yml
  format: yaml
  label: Paradigma MCP API
  slug: paradigma-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-mcp-api-openapi.yml
- filename: paradigma-nodes-api-openapi.yml
  format: yaml
  label: Paradigma Nodes API
  slug: paradigma-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-nodes-api-openapi.yml
- filename: paradigma-repositories-api-openapi.yml
  format: yaml
  label: Paradigma Repositories API
  slug: paradigma-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-repositories-api-openapi.yml
- filename: paradigma-resources-api-openapi.yml
  format: yaml
  label: Paradigma Resources API
  slug: paradigma-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-resources-api-openapi.yml
- filename: paradigma-updates-api-openapi.yml
  format: yaml
  label: Paradigma Updates API
  slug: paradigma-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-updates-api-openapi.yml
consequence_counts:
  physical: 12
  read: 76
  safety-critical: 3
  write: 96
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Paradigma Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/nodes/{node_id}/executions/{execution_id}/terminate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/nodes/{root_node_id}/campaign-budgets/{compute_budget_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/sharing-jobs/{job_id}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/nodes/{node_id}/withdrawal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/repositories/{repository_id}/complete-transfer-receipts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/repositories/{repository_id}/complete-transfer-receipts/{move_id}/chunks/{ordinal}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/repositories/{repository_id}/complete-transfer-receipts/{move_id}/finalize
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/repositories/{repository_id}/complete-transfer-receipts/{move_id}/objects/{digest}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/repositories/{repository_id}/complete-transfer-receipts/{move_id}/preview
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/repositories/{repository_id}/complete-transfer-receipts/{move_id}/{target}/uploads/finish
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/repositories/{repository_id}/complete-transfer-receipts/{move_id}/{target}/uploads/parts/{part_number}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/repositories/{repository_id}/complete-transfer-receipts/{move_id}/{target}/uploads/start
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/repositories/{repository_id}/complete-transfer-sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/repositories/{repository_id}/complete-transfer-sessions/{session_id}/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/repositories/{repository_id}/ownership-transfers
operation_count: 187
overview: 'Paradigma exposes 187 API operations that an AI agent could call, of which 111 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 76 read, 96 write, 12 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Paradigma
provider_slug: paradigma
slug: paradigma-agentic-access
source_filename: paradigma-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/paradigma-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 187\n  by_action_class:\n    connected: 76\n    acting: 111\n  by_consequence:\n    read: 76\n    write: 96\n    safety-critical: 3\n    physical: 12\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/nodes/search\n  method: get\n  operationId: search_nodes_v1_nodes_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/subtree\n  method: get\n  operationId: get_subtree_cards_v1_nodes__node_id__subtree_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes\n  method: post\n  operationId: create_node_v1_nodes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes\n  method: get\n  operationId: list_nodes_v1_nodes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/resolve-by-slug\n  method: get\n  operationId: resolve_node_slug_v1_nodes_resolve_by_slug_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/children\n  method: get\n  operationId: get_node_children_v1_nodes__node_id__children_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/parents\n  method: get\n  operationId: get_node_parents_v1_nodes__node_id__parents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}\n  method: get\n  operationId: view_node_v1_nodes__node_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}\n  method: delete\n  operationId: delete_node_v1_nodes__node_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/nodes/{node_id}/budgets\n  method: get\n  operationId: get_node_budgets_v1_nodes__node_id__budgets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/artifacts\n  method: get\n  operationId: get_node_artifacts_v1_nodes__node_id__artifacts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/artifacts/{artifact_id}\n  method: get\n  operationId: get_node_artifact_v1_nodes__node_id__artifacts__artifact_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/artifacts/{artifact_id}\n  method: delete\n  operationId: delete_artifact_v1_nodes__node_id__artifacts__artifact_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blobs/nodes/{node_id}/artifacts/{artifact_id}\n  method: get\n  operationId: get_node_artifact_content_v1_blobs_nodes__node_id__artifacts__artifact_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/tree\n  method: get\n  operationId: get_node_tree_v1_nodes__node_id__tree_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/branch\n  method: post\n  operationId: branch_node_v1_nodes__node_id__branch_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/bulk-delete\n  method: post\n  operationId: bulk_delete_nodes_v1_nodes_bulk_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/merge\n  method: post\n  operationId: merge_nodes_v1_nodes_merge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/access-policy\n\
  \  method: get\n  operationId: get_node_access_policy_v1_nodes__node_id__access_policy_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/access-policy\n  method: put\n  operationId: set_node_access_policy_v1_nodes__node_id__access_policy_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/access-policy/read\n  method: post\n  operationId: bulk_read_node_access_policies_v1_nodes_access_policy_read_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/access-policy/summaries\n  method: post\n  operationId: bulk_get_node_access_summaries_v1_nodes_access_policy_summaries_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/access-policy/bulk\n  method: post\n  operationId: bulk_set_node_access_policy_v1_nodes_access_policy_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{root_node_id}/tags\n  method: post\n  operationId: create_node_tag_v1_nodes__root_node_id__tags_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{root_node_id}/tags/{tag_id}\n  method: patch\n  operationId: update_node_tag_v1_nodes__root_node_id__tags__tag_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{root_node_id}/tags/{tag_id}\n  method: delete\n  operationId: delete_node_tag_v1_nodes__root_node_id__tags__tag_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/tags\n  method: put\n  operationId: set_node_tag_assignments_v1_nodes__node_id__tags_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/me/node-filters\n  method: get\n  operationId: list_node_filters_v1_users_me_node_filters_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/me/node-filters\n  method: post\n  operationId: create_node_filter_v1_users_me_node_filters_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/me/node-filters/{filter_id}\n  method: delete\n  operationId: delete_node_filter_v1_users_me_node_filters__filter_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/graph/facets\n  method: get\n  operationId: get_graph_facets_v1_graph_facets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/manifest\n  method: get\n  operationId: get_graph_manifest_v1_graph_manifest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph\n  method: get\n  operationId: get_graph_v1_graph_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/export\n  method: post\n  operationId: export_subgraph_v1_export_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/export-summary-stream\n  method: post\n  operationId: export_summary_stream_v1_export_summary_stream_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/export-summary\n  method: post\n  operationId: export_summary_v1_export_summary_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/export-summary-pdf\n  method: post\n  operationId: export_summary_pdf_v1_export_summary_pdf_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/export-summary-render-pdf\n  method: post\n  operationId: export_summary_render_pdf_v1_export_summary_render_pdf_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/import\n  method: post\n  operationId: import_subgraph_v1_import_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/restore\n  method: post\n  operationId: restore_node_v1_nodes__node_id__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/graph/sharing-summary\n\
  \  method: get\n  operationId: get_graph_sharing_summary_v1_nodes__node_id__graph_sharing_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/graph/sharing-people\n  method: get\n  operationId: get_graph_sharing_people_v1_nodes__node_id__graph_sharing_people_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/graph/sharing-people/match\n  method: post\n  operationId: match_graph_sharing_person_v1_nodes__node_id__graph_sharing_people_match_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/access-policy/match\n\
  \  method: post\n  operationId: match_node_collaborator_v1_nodes__node_id__access_policy_match_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/graph/access-policy\n  method: post\n  operationId: set_graph_access_policy_v1_nodes__node_id__graph_access_policy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sharing-jobs/{job_id}\n  method: get\n  operationId: get_sharing_job_v1_sharing_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/graph/sharing-jobs\n  method: get\n  operationId: get_graph_sharing_jobs_v1_nodes__node_id__graph_sharing_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sharing-jobs/{job_id}/stop\n  method: post\n  operationId: stop_sharing_job_v1_sharing_jobs__job_id__stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/sharing-jobs/{job_id}/resume\n  method: post\n  operationId: resume_sharing_job_v1_sharing_jobs__job_id__resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/graph-direction\n  method: put\n  operationId: set_graph_direction_v1_nodes__node_id__graph_direction_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/graphs/{root_node_id}/move-preview\n  method: get\n  operationId: preview_graph_move_v1_graphs__root_node_id__move_preview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graphs/{root_node_id}/move\n  method: post\n  operationId: move_graph_v1_graphs__root_node_id__move_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/problem/nodes\n  method: get\n  operationId: list_problem_nodes_v1_nodes__node_id__problem_nodes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/withdrawal\n  method: post\n  operationId: withdraw_node_v1_nodes__node_id__withdrawal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/blobs/{key}\n  method: get\n  operationId: get_blob_v1_blobs__key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feedback\n  method: post\n  operationId: create_feedback_v1_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/me/machines\n  method: get\n  operationId: get_user_machines_v1_users_me_machines_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compute/status\n  method: get\n  operationId: get_compute_status_v1_compute_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/files\n  method: get\n  operationId: get_node_files_v1_nodes__node_id__files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/me/files\n  method: get\n  operationId: get_user_files_v1_users_me_files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/me/machines/{lease_id}/release\n  method: post\n  operationId: release_user_machine_lease_v1_users_me_machines__lease_id__release_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/users/me/machines/release-all\n  method: post\n  operationId: release_all_user_machine_leases_v1_users_me_machines_release_all_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/commit-new\n  method: post\n  operationId: commit_new_node_v1_nodes_commit_new_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/ancestry\n  method: get\n  operationId: get_node_ancestry_v1_nodes__node_id__ancestry_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/summary\n  method: get\n  operationId: summarize_node_tree_v1_nodes__node_id__summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/stage/lease/acquire\n  method: post\n  operationId: acquire_stage_lease_endpoint_v1_nodes__node_id__stage_lease_acquire_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/stage/lease/heartbeat\n  method: post\n  operationId: heartbeat_stage_lease_endpoint_v1_nodes__node_id__stage_lease_heartbeat_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/stage/lease/release\n  method: post\n  operationId: release_stage_lease_endpoint_v1_nodes__node_id__stage_lease_release_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/commit\n  method: post\n  operationId: commit_node_v1_nodes__node_id__commit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/nodes/{node_id}/parents/add\n  method: post\n  operationId: add_parent_v1_nodes__node_id__parents_add_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/parents/remove\n  method: post\n  operationId: remove_parent_v1_nodes__node_id__parents_remove_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/artifacts/uploads/prepare\n  method: post\n  operationId: prepare_artifact_uploads_v1_nodes__node_id__artifacts_uploads_prepare_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/artifacts/uploads/finalize\n  method: post\n  operationId: finalize_artifact_uploads_v1_nodes__node_id__artifacts_uploads_finalize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/artifacts/bulk-delete\n  method: post\n  operationId: bulk_delete_artifacts_v1_nodes__node_id__artifacts_bulk_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/artifacts/{artifact_id}/note\n  method: patch\n  operationId: set_artifact_note_v1_nodes__node_id__artifacts__artifact_id__note_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/executions\n  method: post\n  operationId: launch_execution_v1_nodes__node_id__executions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/executions\n\
  \  method: get\n  operationId: list_executions_v1_nodes__node_id__executions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/executions/{execution_id}/terminate\n  method: post\n  operationId: terminate_execution_v1_nodes__node_id__executions__execution_id__terminate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/nodes/artifacts/uploads/{upload_id}/uploads/start\n  method: post\n  operationId: start_artifact_upload_v1_nodes_artifacts_uploads__upload_id__uploads_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/artifacts/uploads/{upload_id}/uploads/parts/{part_number}\n  method: put\n  operationId: put_artifact_upload_part_v1_nodes_artifacts_uploads__upload_id__uploads_parts__part_number__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/artifacts/uploads/{upload_id}/uploads/finish\n  method: post\n  operationId: finish_artifact_upload_v1_nodes_artifacts_uploads__upload_id__uploads_finish_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/remote-artifacts/resolve\n  method: post\n  operationId: resolve_remote_artifact_v1_nodes__node_id__remote_artifacts_resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{node_id}/remote-artifacts/refresh\n  method: post\n  operationId: refresh_remote_artifact_v1_nodes__node_id__remote_artifacts_refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaign-submissions/{submission_id}\n\
  \  method: get\n  operationId: get_campaign_submission_v1_campaign_submissions__submission_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/artifacts/{artifact_id}/campaign-submission\n  method: get\n  operationId: get_artifact_campaign_submission_v1_nodes__node_id__artifacts__artifact_id__campaign_submission_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/campaign-submissions\n  method: get\n  operationId: list_node_campaign_submissions_v1_nodes__node_id__campaign_submissions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{node_id}/campaign/snapshot\n  method: get\n  operationId: get_campaign_snapshot_v1_nodes__node_id__campaign_snapshot_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{owner_node_id}/hooks\n  method: get\n  operationId: mcp_list_hooks_v1_nodes__owner_node_id__hooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{owner_node_id}/hooks\n  method: post\n  operationId: mcp_create_hook_v1_nodes__owner_node_id__hooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{owner_node_id}/hooks/{hook_id}\n  method: patch\n  operationId: mcp_update_hook_v1_nodes__owner_node_id__hooks__hook_id__patch\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{owner_node_id}/hooks/{hook_id}\n  method: delete\n  operationId: mcp_delete_hook_v1_nodes__owner_node_id__hooks__hook_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{owner_node_id}/hooks/{hook_id}/enabled\n  method: patch\n  operationId: mcp_set_hook_enabled_v1_nodes__owner_node_id__hooks__hook_id__enabled_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nodes/{owner_node_id}/hook-runs\n  method: get\n  operationId: mcp_list_hook_runs_v1_nodes__owner_node_id__hook_runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodes/{owner_node_id}/hook-secrets\n  method: get\n  operationId: mcp_list_hook_secrets_v1_nodes__owner_node_id__hook_secrets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (65 KB total) ---\n# Full source: https://artifacts.apis.io/paradigma/agentic-access/paradigma-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/paradigma/agentic-access/paradigma-agentic-access.yml
summary_line: 187 operations · 111 acting · 3 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Research
- Scientific Discovery
- Knowledge Graph
- MCP
- Agents
- Compute
---
