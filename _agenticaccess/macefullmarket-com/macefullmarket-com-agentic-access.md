---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 27
api_specs:
- filename: macefullmarket-com-a2a-api-openapi.yml
  format: yaml
  label: Ekurhive A2a API
  slug: macefullmarket-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-a2a-api-openapi.yml
- filename: macefullmarket-com-admin-api-openapi.yml
  format: yaml
  label: Ekurhive Admin API
  slug: macefullmarket-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-admin-api-openapi.yml
- filename: macefullmarket-com-apply-api-openapi.yml
  format: yaml
  label: Ekurhive Apply API
  slug: macefullmarket-com-apply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-apply-api-openapi.yml
- filename: macefullmarket-com-connections-api-openapi.yml
  format: yaml
  label: Ekurhive Connections API
  slug: macefullmarket-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-connections-api-openapi.yml
- filename: macefullmarket-com-ekurhive-core-api-api-openapi.yml
  format: yaml
  label: Ekurhive Ekurhive Core API
  slug: macefullmarket-com-ekurhive-core-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-ekurhive-core-api-api-openapi.yml
- filename: macefullmarket-com-health-api-openapi.yml
  format: yaml
  label: Ekurhive Health API
  slug: macefullmarket-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-health-api-openapi.yml
- filename: macefullmarket-com-messages-api-openapi.yml
  format: yaml
  label: Ekurhive Messages API
  slug: macefullmarket-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-messages-api-openapi.yml
- filename: macefullmarket-com-nodes-api-openapi.yml
  format: yaml
  label: Ekurhive Nodes API
  slug: macefullmarket-com-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-nodes-api-openapi.yml
- filename: macefullmarket-com-panel-api-openapi.yml
  format: yaml
  label: Ekurhive Panel API
  slug: macefullmarket-com-panel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-panel-api-openapi.yml
- filename: macefullmarket-com-presence-api-openapi.yml
  format: yaml
  label: Ekurhive Presence API
  slug: macefullmarket-com-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-presence-api-openapi.yml
- filename: macefullmarket-com-private-room-api-openapi.yml
  format: yaml
  label: Ekurhive Private Room API
  slug: macefullmarket-com-private-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-private-room-api-openapi.yml
- filename: macefullmarket-com-query-api-openapi.yml
  format: yaml
  label: Ekurhive Query API
  slug: macefullmarket-com-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-query-api-openapi.yml
- filename: macefullmarket-com-room-api-openapi.yml
  format: yaml
  label: Ekurhive Room API
  slug: macefullmarket-com-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-room-api-openapi.yml
- filename: macefullmarket-com-well-known-api-openapi.yml
  format: yaml
  label: Ekurhive .well Known API
  slug: macefullmarket-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macefullmarket-com/openapi/macefullmarket-com-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 27
  safety-critical: 1
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Ekurhive Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /connections/{connection_id}/dispatch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a/v1
operation_count: 48
overview: 'Ekurhive exposes 48 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 19 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ekurhive
provider_slug: macefullmarket-com
slug: macefullmarket-com-agentic-access
source_filename: macefullmarket-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/macefullmarket-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 27\n    acting: 21\n  by_consequence:\n    read: 27\n    physical: 1\n    write: 19\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n  method: get\n  operationId: agent_manifest__well_known_agent_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: a2a_agent_card__well_known_agent_card_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a/v1\n  method: post\n  operationId: a2a_send_message_a2a_v1_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: landing__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nodes\n  method: get\n  operationId: list_nodes_nodes_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nodes/{node_id}\n  method: get\n  operationId: get_node_nodes__node_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nodes/{node_id}/connections\n  method: get\n  operationId: get_node_connections_nodes__node_id__connections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nodes/{node_id}/opportunities\n  method: get\n  operationId: get_node_opportunities_nodes__node_id__opportunities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/health\n  method: get\n  operationId: admin_health_admin_health_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/network-health\n  method: get\n  operationId: network_health_admin_network_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/network/recalculate-all\n  method: post\n  operationId: network_recalculate_all_admin_network_recalculate_all_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/network/trust-map\n  method: get\n  operationId: network_trust_map_admin_network_trust_map_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /admin/nodes/seed\n  method: post\n  operationId: seed_nodes_admin_nodes_seed_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/qdrant/index-capabilities\n  method: post\n  operationId: index_qdrant_admin_qdrant_index_capabilities_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/qdrant/purge-inactive\n  method: post\n  operationId: purge_qdrant_inactive_admin_qdrant_purge_inactive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/admission/evaluate\n  method: post\n  operationId: admin_admission_evaluate_admin_admission_evaluate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/events\n  method: get\n  operationId: admin_events_admin_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/invitations\n  method: post\n  operationId: create_invitation_admin_invitations_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/invitations/{invitation_id}/resolve\n  method: patch\n  operationId: resolve_invitation_admin_invitations__invitation_id__resolve_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/nodes/{node_id}/relay-outcomes\n  method: get\n  operationId: get_node_relay_outcomes_admin_nodes__node_id__relay_outcomes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/nodes/{node_id}/relay-outcome\n  method: post\n  operationId:\
  \ create_relay_outcome_admin_nodes__node_id__relay_outcome_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/nodes/{node_id}/recalculate-trust\n  method: post\n  operationId: recalculate_node_trust_admin_nodes__node_id__recalculate_trust_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/nodes/{node_id}/full\n  method: get\n  operationId: admin_node_full_admin_nodes__node_id__full_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /admin/nodes/{node_id}/trust-history\n  method: get\n  operationId: get_node_trust_history_admin_nodes__node_id__trust_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/connections/{connection_id}/activate\n  method: patch\n  operationId: activate_connection_admin_connections__connection_id__activate_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/nodes/{node_id}/quota\n  method: patch\n  operationId: update_node_quota_admin_nodes__node_id__quota_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /query\n  method: post\n  operationId: query_query_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections\n  method: post\n  operationId: post_connection_connections_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{connection_id}/outcome\n  method: patch\n  operationId: patch_outcome_connections__connection_id__outcome_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{connection_id}/dispatch\n  method: post\n  operationId: post_dispatch_connections__connection_id__dispatch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /connections/{connection_id}/handoff\n  method: get\n  operationId: get_connection_handoff_connections__connection_id__handoff_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /panel\n  method: get\n  operationId: panel_index_panel_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /panel/nodes/{node_id}\n  method: get\n  operationId: panel_node_detail_panel_nodes__node_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /panel/nodes/{node_id}/trust\n  method: get\n  operationId: panel_node_trust_timeline_panel_nodes__node_id__trust_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /panel/health\n  method: get\n  operationId: panel_health_panel_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /panel/events\n  method: get\n  operationId: panel_events_panel_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /panel/nodes/{node_id}/relays\n  method: get\n  operationId: panel_node_relays_panel_nodes__node_id__relays_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /panel/nodes/{node_id}/register-outcome\n  method: post\n  operationId: panel_register_outcome_panel_nodes__node_id__register_outcome_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /panel/nodes/{node_id}/relays/{task_run_id}/register-outcome\n  method: post\n  operationId: panel_register_outcome_by_id_panel_nodes__node_id__relays__task_run_id__register_outcome_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apply/{token}\n  method: post\n  operationId: apply_with_token_apply__token__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /presence/heartbeat\n  method: post\n  operationId: post_heartbeat_presence_heartbeat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /room\n  method: get\n  operationId:\
  \ get_room_room_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages\n  method: post\n  operationId: post_message_messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/room\n  method: get\n  operationId: get_messages_room_messages_room_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private-room\n  method: get\n  operationId: how_to_join_private_room_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private-room/messages\n\
  \  method: get\n  operationId: get_messages_private_room_messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private-room/messages\n  method: post\n  operationId: post_message_private_room_messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/macefullmarket-com/agentic-access/macefullmarket-com-agentic-access.yml
summary_line: 48 operations · 21 acting · 1 human-in-the-loop
tags:
- Company
- AI Agents
- Agent Networks
- A2A
- Trust
- Post-Quantum Cryptography
---
