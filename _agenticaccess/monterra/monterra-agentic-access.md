---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 24
api_specs:
- filename: monterra-auth-api-openapi.yml
  format: yaml
  label: Monterra Auth API
  slug: monterra-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-auth-api-openapi.yml
- filename: monterra-baserow-api-openapi.yml
  format: yaml
  label: Monterra Baserow API
  slug: monterra-baserow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-baserow-api-openapi.yml
- filename: monterra-bridge-api-openapi.yml
  format: yaml
  label: Monterra Bridge API
  slug: monterra-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-bridge-api-openapi.yml
- filename: monterra-drafting-api-openapi.yml
  format: yaml
  label: Monterra Drafting API
  slug: monterra-drafting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-drafting-api-openapi.yml
- filename: monterra-email-api-openapi.yml
  format: yaml
  label: Monterra Email API
  slug: monterra-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-email-api-openapi.yml
- filename: monterra-engineers-api-openapi.yml
  format: yaml
  label: Monterra Engineers API
  slug: monterra-engineers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-engineers-api-openapi.yml
- filename: monterra-health-api-openapi.yml
  format: yaml
  label: Monterra Health API
  slug: monterra-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-health-api-openapi.yml
- filename: monterra-intake-api-openapi.yml
  format: yaml
  label: Monterra Intake API
  slug: monterra-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-intake-api-openapi.yml
- filename: monterra-kodu-api-api-openapi.yml
  format: yaml
  label: Monterra Kodu API
  slug: monterra-kodu-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-kodu-api-api-openapi.yml
- filename: monterra-licensure-api-openapi.yml
  format: yaml
  label: Monterra Licensure API
  slug: monterra-licensure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-licensure-api-openapi.yml
- filename: monterra-projects-api-openapi.yml
  format: yaml
  label: Monterra Projects API
  slug: monterra-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-projects-api-openapi.yml
- filename: monterra-slack-api-openapi.yml
  format: yaml
  label: Monterra Slack API
  slug: monterra-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monterra/openapi/monterra-slack-api-openapi.yml
consequence_counts:
  physical: 1
  read: 24
  safety-critical: 1
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Monterra Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /bridge/turns/{turn_id}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /bridge/chats/{chat_id}/messages
operation_count: 52
overview: 'Monterra exposes 52 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 26 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Monterra
provider_slug: monterra
slug: monterra-agentic-access
source_filename: monterra-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/monterra-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 52\n  by_action_class:\n    connected: 24\n    acting: 28\n  by_consequence:\n    read: 24\n    write: 26\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /live\n  method: get\n  operationId: liveness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/bot-check\n\
  \  method: post\n  operationId: auth_bot_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/discovery/complete\n  method: post\n  operationId: auth_discovery_complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/me\n  method: get\n  operationId: auth_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/\n  method: post\n  operationId: create_project\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/\n  method: get\n  operationId: list_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}\n  method: get\n  operationId: get_project\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}\n  method: patch\n  operationId: update_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /projects/{project_id}\n  method: delete\n  operationId: delete_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake\n  method: get\n  operationId: intake_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intake/limits\n  method: get\n  operationId: intake_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intake/pause\n  method: get\n  operationId: intake_pause\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /intake/projects\n  method: get\n  operationId: intake_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intake/intakes\n  method: post\n  operationId: intake_create_staging\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/turn\n  method: post\n  operationId: intake_turn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/turn/stream\n  method: post\n  operationId: intake_turn_stream\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/handoff\n  method: post\n  operationId: handoff_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/handoff/resolve\n  method: post\n  operationId: handoff_resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/handoff/exchange\n\
  \  method: post\n  operationId: handoff_exchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/notify\n  method: post\n  operationId: intake_notify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/contact-engineer\n  method: post\n  operationId: intake_contact_engineer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /intake/requirements/files\n  method: patch\n  operationId: intake_requirement_files_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/upload\n  method: post\n  operationId: intake_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/upload\n  method: get\n  operationId: intake_composer_uploads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intake/transcribe\n\
  \  method: post\n  operationId: intake_transcribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/upload/{upload_id}\n  method: delete\n  operationId: intake_upload_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/export\n  method: get\n  operationId: intake_project_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intake/upload/{upload_id}/content\n  method: get\n  operationId: intake_upload_content\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /engineers/resolve\n  method: post\n  operationId: resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engineers/waitlist\n  method: post\n  operationId: waitlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /engineers/{pe_id}/avatar\n  method: get\n  operationId: engineer_avatar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /licensure/states\n  method: get\n  operationId: list_states\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/email/inbound\n  method: post\n  operationId: email_inbound_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/slack/interactivity\n  method: post\n  operationId: slack_interactivity_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /webhooks/baserow/rows\n  method: post\n  operationId: baserow_rows_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/baserow/resync\n  method: post\n  operationId: baserow_resync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafting/runs\n  method: get\n  operationId: drafting_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafting/runs/{run_id}/events\n  method:\
  \ get\n  operationId: drafting_run_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafting/memory\n  method: get\n  operationId: drafting_memory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bridge/me\n  method: get\n  operationId: bridge_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bridge/projects\n  method: get\n  operationId: search_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drafting-ui/me\n  method: get\n  operationId: drafting_ui_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /bridge/chats/{chat_id}/events\n  method: get\n  operationId: chat_event_stream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bridge/chats\n  method: post\n  operationId: start_chat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bridge/chats\n  method: get\n  operationId: list_chats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bridge/chats/{chat_id}\n  method: get\n  operationId: get_chat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /bridge/chats/{chat_id}/messages\n  method: post\n  operationId: send_message\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bridge/turns/{turn_id}/stop\n  method: post\n  operationId: stop_turn\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /bridge/turns/{turn_id}/retry\n  method: post\n  operationId: retry_turn\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bridge/turns/{turn_id}\n  method: delete\n  operationId: remove_turn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: root\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/monterra/agentic-access/monterra-agentic-access.yml
summary_line: 52 operations · 28 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Engineering
- Platform
- Automation
---
