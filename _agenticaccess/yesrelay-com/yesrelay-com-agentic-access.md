---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 15
api_specs:
- filename: yesrelay-com-flow-schema-api-openapi.yml
  format: yaml
  label: Relay Flow Schema API
  slug: yesrelay-com-flow-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-flow-schema-api-openapi.yml
- filename: yesrelay-com-flows-api-openapi.yml
  format: yaml
  label: Relay Flows API
  slug: yesrelay-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-flows-api-openapi.yml
- filename: yesrelay-com-mcp-api-openapi.yml
  format: yaml
  label: Relay MCP API
  slug: yesrelay-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-mcp-api-openapi.yml
- filename: yesrelay-com-me-api-openapi.yml
  format: yaml
  label: Relay Me API
  slug: yesrelay-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-me-api-openapi.yml
- filename: yesrelay-com-members-api-openapi.yml
  format: yaml
  label: Relay Members API
  slug: yesrelay-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-members-api-openapi.yml
- filename: yesrelay-com-voices-api-openapi.yml
  format: yaml
  label: Relay Voices API
  slug: yesrelay-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-voices-api-openapi.yml
- filename: yesrelay-com-workspaces-api-openapi.yml
  format: yaml
  label: Relay Workspaces API
  slug: yesrelay-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-workspaces-api-openapi.yml
consequence_counts:
  physical: 1
  read: 15
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Relay Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/workspaces/{workspace_id}/messages
operation_count: 28
overview: 'Relay exposes 28 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 12 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Relay
provider_slug: yesrelay-com
slug: yesrelay-com-agentic-access
source_filename: yesrelay-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/yesrelay-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 15\n    acting: 13\n  by_consequence:\n    read: 15\n    physical: 1\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/me\n  method: get\n  operationId: v1_me_api_v1_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces\n  method: get\n  operationId: v1_workspaces_api_v1_workspaces_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/workspaces/{workspace_id}/calls\n  method: get\n  operationId: v1_calls_api_v1_workspaces__workspace_id__calls_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/{workspace_id}/calls/{call_id}\n  method: get\n  operationId: v1_call_api_v1_workspaces__workspace_id__calls__call_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/{workspace_id}/calls/{call_id}/transcript\n  method: get\n  operationId: v1_transcript_api_v1_workspaces__workspace_id__calls__call_id__transcript_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/voices\n  method: get\n  operationId: v1_voices_api_v1_voices_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/{workspace_id}/voicemail\n  method: get\n  operationId: v1_voicemail_api_v1_workspaces__workspace_id__voicemail_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/{workspace_id}/messages\n  method: get\n  operationId: v1_messages_api_v1_workspaces__workspace_id__messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/{workspace_id}/messages\n  method: post\n  operationId: v1_send_sms_api_v1_workspaces__workspace_id__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n    \
  \  exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/{workspace_id}/contacts\n  method: get\n  operationId: v1_contacts_api_v1_workspaces__workspace_id__contacts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspaces/{workspace_id}/contacts\n  method: post\n  operationId: v1_create_contact_api_v1_workspaces__workspace_id__contacts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/{workspace_id}/contacts/{contact_id}\n  method: patch\n  operationId: v1_update_contact_api_v1_workspaces__workspace_id__contacts__contact_id__patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/{workspace_id}/contacts/{contact_id}\n  method: delete\n  operationId: v1_delete_contact_api_v1_workspaces__workspace_id__contacts__contact_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/{workspace_id}/agenda\n  method: get\n  operationId: v1_list_agenda_api_v1_workspaces__workspace_id__agenda_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/workspaces/{workspace_id}/agenda\n  method: post\n  operationId: v1_create_agenda_item_api_v1_workspaces__workspace_id__agenda_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspaces/{workspace_id}/agenda/{item_id}\n  method: patch\n  operationId: v1_update_agenda_item_api_v1_workspaces__workspace_id__agenda__item_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: get\n  operationId: mcp_get_api_mcp_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcp_post_api_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: delete\n  operationId: mcp_delete_api_mcp_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/flows\n  method: get\n  operationId: v1_flows_api_v1_flows_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/flows\n  method: post\n  operationId: v1_create_flow_api_v1_flows_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/flow-schema\n  method: get\n  operationId: v1_flow_schema_api_v1_flow_schema_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/members\n  method: get\n  operationId: v1_members_api_v1_members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/flows/{flow_id}/draft\n  method: delete\n  operationId: v1_discard_draft_api_v1_flows__flow_id__draft_delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/flows/{flow_id}\n  method: get\n  operationId: v1_flow_api_v1_flows__flow_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/flows/{flow_id}\n  method: put\n  operationId: v1_update_flow_draft_api_v1_flows__flow_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/flows/{flow_id}\n  method: delete\n  operationId: v1_delete_flow_api_v1_flows__flow_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/flows/{flow_id}/check\n  method: post\n  operationId: v1_check_flow_api_v1_flows__flow_id__check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/yesrelay-com/agentic-access/yesrelay-com-agentic-access.yml
summary_line: 28 operations · 13 acting
tags:
- Business Phone
- Communications
- SMS
- Voice
- Team Collaboration
---
