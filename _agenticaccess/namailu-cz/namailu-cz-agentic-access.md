---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 10
api_specs:
- filename: namailu-cz-acp-api-openapi.yml
  format: yaml
  label: namailu.cz Acp API
  slug: namailu-cz-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namailu-cz/openapi/namailu-cz-acp-api-openapi.yml
- filename: namailu-cz-device-api-openapi.yml
  format: yaml
  label: namailu.cz Device API
  slug: namailu-cz-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namailu-cz/openapi/namailu-cz-device-api-openapi.yml
- filename: namailu-cz-health-api-openapi.yml
  format: yaml
  label: namailu.cz Health API
  slug: namailu-cz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namailu-cz/openapi/namailu-cz-health-api-openapi.yml
- filename: namailu-cz-inboxes-api-openapi.yml
  format: yaml
  label: namailu.cz Inboxes API
  slug: namailu-cz-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namailu-cz/openapi/namailu-cz-inboxes-api-openapi.yml
- filename: namailu-cz-key-rotation-api-openapi.yml
  format: yaml
  label: namailu.cz Key Rotation API
  slug: namailu-cz-key-rotation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namailu-cz/openapi/namailu-cz-key-rotation-api-openapi.yml
- filename: namailu-cz-messages-api-openapi.yml
  format: yaml
  label: namailu.cz Messages API
  slug: namailu-cz-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namailu-cz/openapi/namailu-cz-messages-api-openapi.yml
- filename: namailu-cz-metrics-api-openapi.yml
  format: yaml
  label: namailu.cz Metrics API
  slug: namailu-cz-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namailu-cz/openapi/namailu-cz-metrics-api-openapi.yml
consequence_counts:
  physical: 5
  read: 10
  safety-critical: 1
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: namailu.cz Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/inboxes/{inbox_id}/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /acp/checkout_sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /acp/checkout_sessions/{sid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /acp/checkout_sessions/{sid}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /acp/checkout_sessions/{sid}/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/inboxes/{inbox_id}/send
operation_count: 28
overview: 'namailu.cz exposes 28 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 12 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: namailu.cz
provider_slug: namailu-cz
slug: namailu-cz-agentic-access
source_filename: namailu-cz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/namailu-cz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    acting: 18\n    connected: 10\n  by_consequence:\n    write: 12\n    read: 10\n    physical: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/device/enroll\n  method: post\n  operationId: enroll_device_v1_device_enroll_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/key-rotation/activate\n  method: post\n \
  \ operationId: activate_key_rotation_v1_key_rotation_activate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes\n  method: get\n  operationId: list_inboxes_v1_inboxes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inboxes\n  method: post\n  operationId: create_inbox_v1_inboxes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{inbox_id}/keys\n  method: post\n  operationId: create_inbox_key_v1_inboxes__inbox_id__keys_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{inbox_id}\n  method: get\n  operationId: get_inbox_v1_inboxes__inbox_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inboxes/{inbox_id}/messages\n  method: get\n  operationId: list_messages_v1_inboxes__inbox_id__messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{message_id}\n  method: get\n  operationId: get_message_v1_messages__message_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{message_id}\n  method: delete\n  operationId: destroy_message_v1_messages__message_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{message_id}/attachments/{attachment_id}\n  method: get\n  operationId: download_attachment_v1_messages__message_id__attachments__attachment_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{message_id}/raw\n  method: get\n  operationId: download_raw_message_v1_messages__message_id__raw_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/messages/{message_id}/archive\n  method: post\n  operationId: archive_message_v1_messages__message_id__archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{message_id}/trash\n  method: post\n  operationId: trash_message_v1_messages__message_id__trash_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{message_id}/restore\n  method: post\n  operationId: restore_message_v1_messages__message_id__restore_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{inbox_id}/trash\n  method: delete\n  operationId: empty_trash_v1_inboxes__inbox_id__trash_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{inbox_id}/send\n  method: post\n  operationId: send_message_v1_inboxes__inbox_id__send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{inbox_id}/policy\n  method: get\n  operationId: get_policy_v1_inboxes__inbox_id__policy_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inboxes/{inbox_id}/policy\n  method: put\n  operationId: update_policy_v1_inboxes__inbox_id__policy_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{inbox_id}/webhook-secret/rotate\n  method: post\n  operationId: rotate_webhook_secret_v1_inboxes__inbox_id__webhook_secret_rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{inbox_id}/disable\n  method: post\n  operationId: disable_inbox_v1_inboxes__inbox_id__disable_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/inboxes/{inbox_id}/enable\n  method: post\n  operationId: enable_inbox_v1_inboxes__inbox_id__enable_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /acp/checkout_sessions\n  method: post\n  operationId: zaloz_session_acp_checkout_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /acp/checkout_sessions/{sid}\n  method: get\n  operationId: nacti_session_acp_checkout_sessions__sid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /acp/checkout_sessions/{sid}\n  method: post\n  operationId: uprav_session_acp_checkout_sessions__sid__post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /acp/checkout_sessions/{sid}/complete\n  method: post\n  operationId: dokonci_session_acp_checkout_sessions__sid__complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /acp/checkout_sessions/{sid}/cancel\n  method: post\n  operationId: zrus_session_acp_checkout_sessions__sid__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics\n  method: get\n  operationId: metrics_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/namailu-cz/agentic-access/namailu-cz-agentic-access.yml
summary_line: 28 operations · 18 acting · 1 human-in-the-loop
tags:
- Email Hosting
- AI Agents
- Webmail
- Organisations
---
