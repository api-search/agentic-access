---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 13
api_specs:
- filename: awen-billing-api-openapi.yml
  format: yaml
  label: Awen Billing API
  slug: awen-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-billing-api-openapi.yml
- filename: awen-create-api-openapi.yml
  format: yaml
  label: Awen Create API
  slug: awen-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-create-api-openapi.yml
- filename: awen-key-api-openapi.yml
  format: yaml
  label: Awen Key API
  slug: awen-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-key-api-openapi.yml
- filename: awen-organise-api-openapi.yml
  format: yaml
  label: Awen Organise API
  slug: awen-organise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-organise-api-openapi.yml
- filename: awen-read-api-openapi.yml
  format: yaml
  label: Awen Read API
  slug: awen-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-read-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  safety-critical: 2
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Awen Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /cancel_turn
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /revoke_this_key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /purchase_top_up
operation_count: 37
overview: 'Awen exposes 37 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 21 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Awen
provider_slug: awen
slug: awen-agentic-access
source_filename: awen-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/awen-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    acting: 24\n    connected: 13\n  by_consequence:\n    write: 21\n    read: 13\n    safety-critical: 2\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /whoami\n  method: post\n  operationId: whoami\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /list_projects\n  method: post\n  operationId: list_projects\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - awen:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /list_folder\n  method: post\n  operationId: list_folder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - awen:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /list_files\n  method: post\n  operationId: list_files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - awen:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /list_conversations\n  method: post\n  operationId: list_conversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - awen:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /list_memories\n  method: post\n  operationId: list_memories\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - awen:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - awen:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fetch\n  method: post\n  operationId: fetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - awen:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_lineage\n  method: post\n  operationId: get_lineage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - awen:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download\n  method: post\n  operationId: download\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:read\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /create_project\n  method: post\n  operationId: create_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /start_conversation\n  method: post\n  operationId: start_conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /archive_conversation\n  method: post\n  operationId: archive_conversation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /restore_conversation\n  method: post\n  operationId: restore_conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /create_folder\n  method: post\n  operationId: create_folder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /move_file\n  method: post\n  operationId: move_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rename_file\n  method: post\n  operationId: rename_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trash_entries\n  method: post\n  operationId: trash_entries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    -\
  \ awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /restore_entries\n  method: post\n  operationId: restore_entries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /create_upload\n  method: post\n  operationId: create_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /import_file\n  method: post\n  operationId:\
  \ import_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /edit_text_file\n  method: post\n  operationId: edit_text_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /create_with_awen\n  method: post\n  operationId: create_with_awen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:create\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enhance\n  method: post\n  operationId: enhance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:create\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get_turn\n  method: post\n  operationId: get_turn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - awen:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_turns\n  method: post\n  operationId: get_turns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - awen:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cancel_turn\n  method: post\n  operationId:\
  \ cancel_turn\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - awen:create\n    - awen:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /list_plans\n  method: post\n  operationId: list_plans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - awen:billing\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_billing_status\n  method: post\n  operationId: get_billing_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - awen:billing\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview_plan_change\n  method: post\n  operationId: preview_plan_change\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - awen:billing\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /create_billing_handoff\n  method: post\n  operationId: create_billing_handoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:billing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /create_billing_portal_session\n  method: post\n  operationId: create_billing_portal_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:billing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apply_plan_change\n  method: post\n  operationId: apply_plan_change\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:billing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /purchase_top_up\n  method: post\n  operationId: purchase_top_up\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - awen:billing\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cancel_subscription\n  method: post\n  operationId: cancel_subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:billing\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /resume_subscription\n  method: post\n  operationId: resume_subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - awen:billing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /revoke_this_key\n  method: post\n  operationId: revoke_this_key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/awen/agentic-access/awen-agentic-access.yml
summary_line: 37 operations · 24 acting · 2 human-in-the-loop
tags:
- Artificial Intelligence
- Visual Creation
- Creative Tools
- Software-as-a-Service
- Y Combinator
---
