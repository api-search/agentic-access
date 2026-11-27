---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 27
api_specs:
- filename: elocuenti-com-account-api-openapi.yml
  format: yaml
  label: Elocuenti Account API
  slug: elocuenti-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-account-api-openapi.yml
- filename: elocuenti-com-audit-api-openapi.yml
  format: yaml
  label: Elocuenti Audit API
  slug: elocuenti-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-audit-api-openapi.yml
- filename: elocuenti-com-automations-api-openapi.yml
  format: yaml
  label: Elocuenti Automations API
  slug: elocuenti-com-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-automations-api-openapi.yml
- filename: elocuenti-com-calls-api-openapi.yml
  format: yaml
  label: Elocuenti Calls API
  slug: elocuenti-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-calls-api-openapi.yml
- filename: elocuenti-com-carts-api-openapi.yml
  format: yaml
  label: Elocuenti Carts API
  slug: elocuenti-com-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-carts-api-openapi.yml
- filename: elocuenti-com-contacts-api-openapi.yml
  format: yaml
  label: Elocuenti Contacts API
  slug: elocuenti-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-contacts-api-openapi.yml
- filename: elocuenti-com-conversations-api-openapi.yml
  format: yaml
  label: Elocuenti Conversations API
  slug: elocuenti-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-conversations-api-openapi.yml
- filename: elocuenti-com-events-api-openapi.yml
  format: yaml
  label: Elocuenti Events API
  slug: elocuenti-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-events-api-openapi.yml
- filename: elocuenti-com-feedback-api-openapi.yml
  format: yaml
  label: Elocuenti Feedback API
  slug: elocuenti-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-feedback-api-openapi.yml
- filename: elocuenti-com-knowledge-api-openapi.yml
  format: yaml
  label: Elocuenti Knowledge API
  slug: elocuenti-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-knowledge-api-openapi.yml
- filename: elocuenti-com-messages-api-openapi.yml
  format: yaml
  label: Elocuenti Messages API
  slug: elocuenti-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-messages-api-openapi.yml
- filename: elocuenti-com-orders-api-openapi.yml
  format: yaml
  label: Elocuenti Orders API
  slug: elocuenti-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-orders-api-openapi.yml
- filename: elocuenti-com-payments-api-api-openapi.yml
  format: yaml
  label: Elocuenti Payments API
  slug: elocuenti-com-payments-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-payments-api-api-openapi.yml
- filename: elocuenti-com-pipelines-api-openapi.yml
  format: yaml
  label: Elocuenti Pipelines API
  slug: elocuenti-com-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-pipelines-api-openapi.yml
- filename: elocuenti-com-templates-api-openapi.yml
  format: yaml
  label: Elocuenti Templates API
  slug: elocuenti-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-templates-api-openapi.yml
- filename: elocuenti-com-webhooks-api-openapi.yml
  format: yaml
  label: Elocuenti Webhooks API
  slug: elocuenti-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elocuenti-com/openapi/elocuenti-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 9
  read: 27
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Elocuenti Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/ecommerce/orders/confirmation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/events
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/feedback/request
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payments/charges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payments/charges/{charge_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/templates
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhooks/deliveries/{id}/resend
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhooks/{id}/test
operation_count: 64
overview: 'Elocuenti exposes 64 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 28 write, and 9 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Elocuenti
provider_slug: elocuenti-com
slug: elocuenti-com-agentic-access
source_filename: elocuenti-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: generated\nsource: openapi/elocuenti-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 64\n  by_action_class:\n    acting: 37\n    connected: 27\n  by_consequence:\n    physical: 9\n    read: 27\n    write: 28\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/payments/charges\n  method: post\n  operationId: create_charge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payments/charges\n\
  \  method: get\n  operationId: list_charges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payments/charges/{charge_id}\n  method: get\n  operationId: get_charge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payments/charges/{charge_id}/cancel\n  method: post\n  operationId: cancel_charge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/carts/abandoned\n  method: post\n  operationId: create_abandoned_cart\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ecommerce/orders/confirmation\n  method: post\n  operationId: create_purchase_confirmation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/feedback/request\n  method: post\n  operationId: create_feedback_request\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/messages\n  method: get\n  operationId: list_messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/messages\n  method: post\n  operationId: send_message\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/messages/{id}/media\n  method: get\n  operationId: get_message_media\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: get_me\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts\n  method: post\n  operationId: create_or_update_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts\n  method: get\n  operationId: list_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/{id}\n  method: get\n  operationId: get_contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/{id}\n  method: patch\n  operationId: update_contact\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/{id}\n  method: delete\n  operationId: delete_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/{id}/tags\n  method: post\n  operationId: add_contact_tags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/contacts/{id}/tags\n  method: delete\n  operationId: remove_contact_tags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/{id}/traits\n  method: patch\n  operationId: patch_contact_traits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tags\n  method: get\n  operationId: list_tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contact-attributes\n  method: get\n  operationId:\
  \ list_contact_attributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations\n  method: get\n  operationId: list_conversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}\n  method: get\n  operationId: get_conversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents\n  method: get\n  operationId: list_agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}/assign\n  method: post\n  operationId: assign_conversation\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/unassign\n  method: post\n  operationId: unassign_conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/close\n  method: post\n  operationId: close_conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/reopen\n\
  \  method: post\n  operationId: reopen_conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/ai\n  method: post\n  operationId: set_conversation_ai\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/escalations/resolve\n  method: post\n  operationId: resolve_conversation_escalation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/notes\n  method: get\n  operationId: list_conversation_notes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}/notes\n  method: post\n  operationId: create_conversation_note\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/notes/{note_id}\n  method: patch\n  operationId: update_conversation_note\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/notes/{note_id}\n  method: delete\n  operationId: delete_conversation_note\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pipelines\n  method: get\n  operationId: list_pipelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}/stage\n  method: put\n  operationId: move_conversation_stage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/lead\n  method: get\n  operationId: get_conversation_lead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates\n  method: get\n  operationId: list_templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates\n  method: post\n  operationId: create_template\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{name}\n  method: get\n  operationId:\
  \ get_template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{name}\n  method: delete\n  operationId: delete_template\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kb/entries\n  method: get\n  operationId: list_knowledge_entries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kb/entries\n  method: post\n  operationId: create_knowledge_entry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kb/entries\n  method: put\n  operationId: sync_knowledge_entries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kb/entries/{id}\n  method: get\n  operationId: get_knowledge_entry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/kb/entries/{id}\n  method: patch\n  operationId: update_knowledge_entry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kb/entries/{id}\n  method: delete\n  operationId: delete_knowledge_entry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/automations\n  method: get\n  operationId: list_automations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/automations/{id}/runs\n  method: post\n  operationId: start_automation_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /api/v1/automations/{id}/runs/{run_id}\n  method: get\n  operationId: get_automation_run\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: post\n  operationId: send_events\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/calls\n  method: post\n  operationId: create_call\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/calls/purposes\n  method: get\n  operationId: list_call_purposes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calls/{id}\n  method: get\n  operationId: get_call\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: get\n  operationId: list_webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: create_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/webhooks/{id}\n  method: get\n  operationId: get_webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}\n  method: patch\n  operationId: update_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: delete_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/rotate-secret\n  method: post\n  operationId:\
  \ rotate_webhook_secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/test\n  method: post\n  operationId: test_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/deliveries\n  method: get\n  operationId: list_webhook_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/deliveries/{id}/resend\n\
  \  method: post\n  operationId: resend_webhook_delivery\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/requests/{request_id}\n  method: get\n  operationId: get_request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/elocuenti-com/agentic-access/elocuenti-com-agentic-access.yml
summary_line: 64 operations · 37 acting
tags:
- Company
- Artificial Intelligence
- Conversational AI
- Omnichannel
- Automation
- Integration
---
