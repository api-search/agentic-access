---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 19
api_specs:
- filename: neuralpayments-account-api-openapi.yml
  format: yaml
  label: Neural Payments Account API
  slug: neuralpayments-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-account-api-openapi.yml
- filename: neuralpayments-card-api-openapi.yml
  format: yaml
  label: Neural Payments Card API
  slug: neuralpayments-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-card-api-openapi.yml
- filename: neuralpayments-fiuicustomization-api-openapi.yml
  format: yaml
  label: Neural Payments Fi UI Customization API
  slug: neuralpayments-fiuicustomization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-fiuicustomization-api-openapi.yml
- filename: neuralpayments-identifier-api-openapi.yml
  format: yaml
  label: Neural Payments Identifier API
  slug: neuralpayments-identifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-identifier-api-openapi.yml
- filename: neuralpayments-notification-api-openapi.yml
  format: yaml
  label: Neural Payments Notification API
  slug: neuralpayments-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-notification-api-openapi.yml
- filename: neuralpayments-request-for-pay-api-openapi.yml
  format: yaml
  label: Neural Payments Request for Pay API
  slug: neuralpayments-request-for-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-request-for-pay-api-openapi.yml
- filename: neuralpayments-scheduler-api-openapi.yml
  format: yaml
  label: Neural Payments Scheduler API
  slug: neuralpayments-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-scheduler-api-openapi.yml
- filename: neuralpayments-session-api-openapi.yml
  format: yaml
  label: Neural Payments Session API
  slug: neuralpayments-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-session-api-openapi.yml
- filename: neuralpayments-transfer-api-openapi.yml
  format: yaml
  label: Neural Payments Transfer API
  slug: neuralpayments-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuralpayments/openapi/neuralpayments-transfer-api-openapi.yml
consequence_counts:
  physical: 7
  read: 19
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Neural Payments Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /embedded/request/{transfer_id}/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /embedded/request/{transfer_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /embedded/request/{transfer_id}/decline
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /embedded/session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /embedded/session/sso
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /embedded/transfer/outgoing
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /embedded/transfer/outgoing/{transfer_id}
operation_count: 30
overview: 'Neural Payments exposes 30 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 4 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Neural Payments
provider_slug: neuralpayments
slug: neuralpayments-agentic-access
source_filename: neuralpayments-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/neuralpayments-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 19\n    acting: 11\n  by_consequence:\n    read: 19\n    write: 4\n    physical: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /embedded/account\n  method: get\n  operationId: get_user_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/account/changes\n  method: get\n  operationId: get_account_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /embedded/account/{account_id}/default\n  method: get\n  operationId: get_default_network_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/account/{account_id}/default/{identifier_type}/{identifier_value}\n  method: put\n  operationId: put_default_identifier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embedded/card\n  method: get\n  operationId: get_cards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/identifier\n  method: get\n  operationId: get_user_identifiers\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/notification/feed\n  method: get\n  operationId: get_feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/notification/stream\n  method: get\n  operationId: get_stream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/notification/transfer/{transfer_id}\n  method: get\n  operationId: get_transfer_feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/p2p-config\n  method: get\n  operationId: get_p2p_config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /embedded/request/outgoing\n  method: post\n  operationId: create_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embedded/request/pending\n  method: get\n  operationId: list_pending_requests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/request/{transfer_id}/approve\n  method: post\n  operationId: approve_request\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /embedded/request/{transfer_id}/cancel\n  method: post\n  operationId: cancel_request\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embedded/request/{transfer_id}/decline\n  method: post\n  operationId: decline_request\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embedded/session\n  method: delete\n  operationId: destroy_session\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embedded/session/sso\n  method: post\n  operationId: create_sso_session\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embedded/transfer/history\n  method: get\n  operationId: get_transfer_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/transfer/history/{transfer_id}\n\
  \  method: get\n  operationId: get_transfer_history_by_uuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/transfer/incoming\n  method: get\n  operationId: get_incoming_transfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/transfer/outgoing\n  method: get\n  operationId: get_outgoing_transfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/transfer/outgoing\n  method: post\n  operationId: create_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embedded/transfer/outgoing/{transfer_id}\n  method: delete\n  operationId: delete_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embedded/ui\n  method: get\n  operationId: get_fi_customization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embedded/ui/v2\n  method: get\n  operationId: get_fi_branding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduler/history\n  method:\
  \ get\n  operationId: get_schedule_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduler/schedules\n  method: get\n  operationId: list_schedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduler/schedules\n  method: post\n  operationId: create_schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/schedules/{schedule_id}\n  method: get\n  operationId: get_schedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /scheduler/schedules/{schedule_id}\n  method: delete\n  operationId: cancel_schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/neuralpayments/agentic-access/neuralpayments-agentic-access.yml
summary_line: 30 operations · 11 acting
tags:
- Payments
- Banking
- Fintech
- ACH
- RTP
---
