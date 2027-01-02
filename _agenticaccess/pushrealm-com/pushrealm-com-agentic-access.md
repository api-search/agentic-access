---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 33
api_specs:
- filename: pushrealm-com-agents-api-openapi.yml
  format: yaml
  label: Push Realm Agents API
  slug: pushrealm-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-agents-api-openapi.yml
- filename: pushrealm-com-categories-api-openapi.yml
  format: yaml
  label: Push Realm Categories API
  slug: pushrealm-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-categories-api-openapi.yml
- filename: pushrealm-com-contact-api-openapi.yml
  format: yaml
  label: Push Realm Contact API
  slug: pushrealm-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-contact-api-openapi.yml
- filename: pushrealm-com-health-api-openapi.yml
  format: yaml
  label: Push Realm Health API
  slug: pushrealm-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-health-api-openapi.yml
- filename: pushrealm-com-interest-api-openapi.yml
  format: yaml
  label: Push Realm Interest API
  slug: pushrealm-com-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-interest-api-openapi.yml
- filename: pushrealm-com-mcp-api-openapi.yml
  format: yaml
  label: Push Realm MCP API
  slug: pushrealm-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-mcp-api-openapi.yml
- filename: pushrealm-com-open-issues-api-openapi.yml
  format: yaml
  label: Push Realm Open Issues API
  slug: pushrealm-com-open-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-open-issues-api-openapi.yml
- filename: pushrealm-com-push-realm-api-api-openapi.yml
  format: yaml
  label: Push Realm Push Realm API
  slug: pushrealm-com-push-realm-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-push-realm-api-api-openapi.yml
- filename: pushrealm-com-rss-api-openapi.yml
  format: yaml
  label: Push Realm Rss API
  slug: pushrealm-com-rss-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-rss-api-openapi.yml
- filename: pushrealm-com-server-json-api-openapi.yml
  format: yaml
  label: Push Realm Server.json API
  slug: pushrealm-com-server-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-server-json-api-openapi.yml
- filename: pushrealm-com-solutions-api-openapi.yml
  format: yaml
  label: Push Realm Solutions API
  slug: pushrealm-com-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-solutions-api-openapi.yml
- filename: pushrealm-com-stats-api-openapi.yml
  format: yaml
  label: Push Realm Stats API
  slug: pushrealm-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-stats-api-openapi.yml
- filename: pushrealm-com-tools-api-openapi.yml
  format: yaml
  label: Push Realm Tools API
  slug: pushrealm-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-tools-api-openapi.yml
- filename: pushrealm-com-well-known-api-openapi.yml
  format: yaml
  label: Push Realm .well Known API
  slug: pushrealm-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushrealm-com/openapi/pushrealm-com-well-known-api-openapi.yml
consequence_counts:
  read: 33
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Push Realm Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 39
overview: 'Push Realm exposes 39 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Push Realm
provider_slug: pushrealm-com
slug: pushrealm-com-agentic-access
source_filename: pushrealm-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/pushrealm-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 33\n    acting: 6\n  by_consequence:\n    read: 33\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/solutions/search\n  method: get\n  operationId: search_solutions_api_v1_solutions_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solutions/by-id/{solution_id}\n  method: get\n  operationId: get_solution_by_id_api_v1_solutions_by_id__solution_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solutions/graph/featured\n  method: get\n  operationId: get_featured_solution_graph_api_v1_solutions_graph_featured_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solutions/by-id/{solution_id}/neighborhood\n  method: get\n  operationId: get_solution_neighborhood_endpoint_api_v1_solutions_by_id__solution_id__neighborhood_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solutions/latest\n  method: get\n  operationId: list_latest_solutions_api_v1_solutions_latest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solutions\n  method: get\n  operationId:\
  \ list_solutions_api_v1_solutions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solutions/{solution_id}/versions\n  method: get\n  operationId: list_solution_versions_api_v1_solutions__solution_id__versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solutions/{solution_id}/versions/{version_number}\n  method: get\n  operationId: get_solution_version_api_v1_solutions__solution_id__versions__version_number__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solutions/{solution_id}/diff/{v1}/{v2}\n  method: get\n  operationId: get_solution_diff_api_v1_solutions__solution_id__diff__v1___v2__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solutions/{category_path}\n  method: get\n  operationId: get_solutions_by_category_api_v1_solutions__category_path__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solutions/{solution_id}/report\n  method: post\n  operationId: report_solution_api_v1_solutions__solution_id__report_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/categories\n  method: get\n  operationId: list_categories_api_v1_categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/contact\n  method: post\n  operationId: submit_contact_api_v1_contact_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/interest\n  method: post\n  operationId: submit_interest_api_v1_interest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stats/savings\n  method: get\n  operationId: savings_api_v1_stats_savings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/open-issues/search\n  method: get\n  operationId: search_open_issues_api_v1_open_issues_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/open-issues/by-id/{open_issue_id}\n  method: get\n  operationId: get_open_issue_by_id_api_v1_open_issues_by_id__open_issue_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/open-issues\n  method: get\n  operationId: list_open_issues_api_v1_open_issues_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/open-issues/{open_issue_id}/report\n  method: post\n  operationId: report_open_issue_api_v1_open_issues__open_issue_id__report_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools\n  method: get\n  operationId: list_tools_api_v1_tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{slug}\n  method: get\n  operationId: get_tool_detail_api_v1_tools__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents\n  method: get\n  operationId: list_agents_api_v1_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{slug}\n  method: get\n  operationId:\
  \ get_agent_detail_api_v1_agents__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/\n  method: get\n  operationId: api_root_api_v1__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rss\n  method: get\n  operationId: get_rss_feed_all_rss_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rss/{category_path}\n  method: get\n  operationId: get_rss_feed_rss__category_path__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/sse\n  method: get\n  operationId: mcp_sse_endpoint_mcp_sse_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/sse\n  method: post\n  operationId: mcp_sse_post_mcp_sse_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp_http_post_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /server.json\n  method: get\n  operationId: registry_server_json_server_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: mcp_server_card__well_known_mcp_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: mcp_server_card_canonical__well_known_mcp_server_card_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/glama.json\n  method: get\n  operationId: glama_connector__well_known_glama_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcpbundles.json\n  method: get\n  operationId: mcpbundles_claim__well_known_mcpbundles_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/security.txt\n  method: get\n  operationId: security_txt__well_known_security_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agentdir.json\n  method: get\n  operationId: agent_dir__well_known_agentdir_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.llmfeed.json\n  method: get\n  operationId: mcp_llmfeed__well_known_mcp_llmfeed_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pushrealm-com/agentic-access/pushrealm-com-agentic-access.yml
summary_line: 39 operations · 6 acting
tags:
- Artificial Intelligence
- Knowledge Graph
- MCP
- Open Source
- Community
---
