---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 25
api_specs:
- filename: brainhi-agent-api-openapi.yml
  format: yaml
  label: BrainHi Agent API
  slug: brainhi-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-agent-api-openapi.yml
- filename: brainhi-brainhi-support-api-openapi.yml
  format: yaml
  label: BrainHi BrainHi Support API
  slug: brainhi-brainhi-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-brainhi-support-api-openapi.yml
- filename: brainhi-favicon-ico-api-openapi.yml
  format: yaml
  label: BrainHi Favicon.ico API
  slug: brainhi-favicon-ico-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-favicon-ico-api-openapi.yml
- filename: brainhi-healthz-api-openapi.yml
  format: yaml
  label: BrainHi Healthz API
  slug: brainhi-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-healthz-api-openapi.yml
- filename: brainhi-help-center-api-openapi.yml
  format: yaml
  label: BrainHi help center API
  slug: brainhi-help-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-help-center-api-openapi.yml
- filename: brainhi-help-center-css-api-openapi.yml
  format: yaml
  label: BrainHi Help Center.css API
  slug: brainhi-help-center-css-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-help-center-css-api-openapi.yml
- filename: brainhi-widget-api-openapi.yml
  format: yaml
  label: BrainHi Widget API
  slug: brainhi-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-widget-api-openapi.yml
- filename: brainhi-widget-js-api-openapi.yml
  format: yaml
  label: BrainHi Widget.js API
  slug: brainhi-widget-js-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-widget-js-api-openapi.yml
consequence_counts:
  physical: 1
  read: 25
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BrainHi Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/widget/conversations/{conversation_id}/messages
operation_count: 44
overview: 'BrainHi exposes 44 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 18 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BrainHi
provider_slug: brainhi
slug: brainhi-agentic-access
source_filename: brainhi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/brainhi-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    acting: 19\n    connected: 25\n  by_consequence:\n    write: 18\n    read: 25\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/widget/identify\n  method: post\n  operationId: identify_api_widget_identify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/widget/conversations\n  method: get\n  operationId: list_conversations_api_widget_conversations_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/widget/conversations\n  method: post\n  operationId: start_conversation_api_widget_conversations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/widget/conversations/{conversation_id}\n  method: get\n  operationId: get_conversation_api_widget_conversations__conversation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/widget/conversations/{conversation_id}/messages\n  method: post\n  operationId: send_message_api_widget_conversations__conversation_id__messages_post\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/widget/conversations/{conversation_id}/attachments\n  method: post\n  operationId: upload_attachment_api_widget_conversations__conversation_id__attachments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/widget/attachments/{attachment_id}\n  method: get\n  operationId: get_attachment_api_widget_attachments__attachment_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/widget/conversations/{conversation_id}/forms/{message_id}\n  method: post\n  operationId: submit_form_api_widget_conversations__conversation_id__forms__message_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/widget/conversations/{conversation_id}/rating\n  method: put\n  operationId: rate_conversation_api_widget_conversations__conversation_id__rating_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/widget/help/collections\n\
  \  method: get\n  operationId: help_collections_api_widget_help_collections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/widget/help/search\n  method: get\n  operationId: help_search_api_widget_help_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/widget/config\n  method: get\n  operationId: widget_config_api_widget_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/widget/stream\n  method: get\n  operationId: stream_api_widget_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/me\n  method: get\n  operationId:\
  \ me_api_agent_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/conversations\n  method: get\n  operationId: list_conversations_api_agent_conversations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/conversations\n  method: post\n  operationId: start_conversation_api_agent_conversations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/contacts/{contact_id}/conversations\n  method: get\n  operationId: contact_conversations_api_agent_contacts__contact_id__conversations_get\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/conversations/{conversation_id}\n  method: get\n  operationId: get_conversation_api_agent_conversations__conversation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/conversations/{conversation_id}\n  method: patch\n  operationId: update_conversation_api_agent_conversations__conversation_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/conversations/{conversation_id}/messages\n  method: post\n  operationId: reply_api_agent_conversations__conversation_id__messages_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/directory/accounts\n  method: get\n  operationId: search_directory_accounts_api_agent_directory_accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/directory/accounts/{account_id}/members\n  method: get\n  operationId: list_directory_members_api_agent_directory_accounts__account_id__members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/conversations/{conversation_id}/attachments\n  method: post\n  operationId: upload_attachment_api_agent_conversations__conversation_id__attachments_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/attachments/{attachment_id}\n  method: get\n  operationId: get_attachment_api_agent_attachments__attachment_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/conversations/{conversation_id}/notes\n  method: post\n  operationId: add_note_api_agent_conversations__conversation_id__notes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/conversations/{conversation_id}/labels\n\
  \  method: put\n  operationId: set_conversation_labels_api_agent_conversations__conversation_id__labels_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/labels\n  method: get\n  operationId: list_labels_api_agent_labels_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/labels\n  method: post\n  operationId: create_label_api_agent_labels_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/agent/labels/{label_id}\n  method: patch\n  operationId: update_label_api_agent_labels__label_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/macros\n  method: get\n  operationId: list_macros_api_agent_macros_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/macros\n  method: post\n  operationId: create_macro_api_agent_macros_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/agent/macros/{macro_id}\n  method: put\n  operationId: update_macro_api_agent_macros__macro_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/macros/{macro_id}\n  method: delete\n  operationId: delete_macro_api_agent_macros__macro_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/analytics\n  method: get\n  operationId: get_analytics_api_agent_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/agent/stream-token\n  method: post\n  operationId: stream_token_api_agent_stream_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/stream\n  method: get\n  operationId: stream_api_agent_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/help/assistance\n  method: post\n  operationId: request_assistance_api_help_assistance_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /\n  method: get\n  operationId: home__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /favicon.ico\n  method: get\n  operationId: favicon_favicon_ico_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /widget.js\n  method: get\n  operationId: widget_loader_widget_js_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /widget/\n  method: get\n  operationId: widget_app_widget__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /widget/{asset}\n  method: get\n  operationId: widget_asset_widget__asset__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /help-center.css\n  method: get\n  operationId: help_center_css_help_center_css_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/brainhi/agentic-access/brainhi-agentic-access.yml
summary_line: 44 operations · 19 acting
tags:
- Artificial Intelligence
- Healthcare
- Government
- Enterprise
- Call Center
- Front Desk
- Patient Communication
- Compliance
---
