---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 8
api_specs:
- filename: propswot-com-gpt-api-openapi.yml
  format: yaml
  label: PropSWOT Gpt API
  slug: propswot-com-gpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propswot-com/openapi/propswot-com-gpt-api-openapi.yml
consequence_counts:
  physical: 4
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PropSWOT Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/gpt/tools/assign_vendor
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/gpt/tools/create_work_order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/gpt/tools/sms_tenant
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/gpt/tools/update_work_order_status
operation_count: 16
overview: 'PropSWOT exposes 16 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 4 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PropSWOT
provider_slug: propswot-com
slug: propswot-com-agentic-access
source_filename: propswot-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/propswot-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 8\n    connected: 8\n  by_consequence:\n    write: 4\n    read: 8\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/gpt/tools/what_needs_attention\n  method: post\n  operationId: whatNeedsAttention\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gpt/tools/get_org_snapshot\n  method: post\n  operationId: getOrgSnapshot\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpt/tools/list_open_triages\n  method: post\n  operationId: listOpenTriages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpt/tools/get_work_order\n  method: post\n  operationId: getWorkOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpt/tools/get_troubleshooting_steps\n  method: post\n  operationId: getTroubleshootingSteps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpt/tools/check_self_help_eligibility\n  method: post\n  operationId: checkSelfHelpEligibility\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gpt/tools/generate_self_help_link\n  method: post\n  operationId: generateSelfHelpLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gpt/tools/lookup_appliance\n  method: post\n  operationId: lookupAppliance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpt/tools/get_asset_context\n  method: post\n  operationId: getAssetContext\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpt/tools/list_vendors\n  method: post\n  operationId: listVendors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpt/tools/get_vendor_suggestions\n  method: post\n  operationId: getVendorSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpt/tools/assign_vendor\n  method: post\n  operationId: assignVendor\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gpt/tools/create_work_order\n\
  \  method: post\n  operationId: createWorkOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gpt/tools/update_work_order_status\n  method: post\n  operationId: updateWorkOrderStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gpt/tools/sms_tenant\n  method: post\n  operationId: smsTenant\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gpt/tools/update_snapshot_preferences\n  method: post\n  operationId: updateSnapshotPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/propswot-com/agentic-access/propswot-com-agentic-access.yml
summary_line: 16 operations · 8 acting
tags:
- Property Management
- Artificial Intelligence
- Automation
- Maintenance
- Software-as-a-Service
---
