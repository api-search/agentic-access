---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 21
api_specs:
- filename: talkpush-agents-api-api-openapi.yml
  format: yaml
  label: TalkPush Agents API
  slug: talkpush-agents-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-agents-api-api-openapi.yml
- filename: talkpush-calls-api-api-openapi.yml
  format: yaml
  label: TalkPush Calls API
  slug: talkpush-calls-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-calls-api-api-openapi.yml
- filename: talkpush-campaigns-api-api-openapi.yml
  format: yaml
  label: TalkPush Campaigns API
  slug: talkpush-campaigns-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-campaigns-api-api-openapi.yml
- filename: talkpush-candidate-attributes-api-api-openapi.yml
  format: yaml
  label: TalkPush Candidate Attributes API
  slug: talkpush-candidate-attributes-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-candidate-attributes-api-api-openapi.yml
- filename: talkpush-document-tags-api-api-openapi.yml
  format: yaml
  label: TalkPush Document Tags API
  slug: talkpush-document-tags-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-document-tags-api-api-openapi.yml
- filename: talkpush-folders-api-api-openapi.yml
  format: yaml
  label: TalkPush Folders API
  slug: talkpush-folders-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-folders-api-api-openapi.yml
- filename: talkpush-labels-api-api-openapi.yml
  format: yaml
  label: TalkPush Labels API
  slug: talkpush-labels-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-labels-api-api-openapi.yml
- filename: talkpush-leads-api-api-openapi.yml
  format: yaml
  label: TalkPush Leads API
  slug: talkpush-leads-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-leads-api-api-openapi.yml
- filename: talkpush-managers-api-api-openapi.yml
  format: yaml
  label: TalkPush Managers API
  slug: talkpush-managers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-managers-api-api-openapi.yml
- filename: talkpush-message-templates-api-api-openapi.yml
  format: yaml
  label: TalkPush Message Templates API
  slug: talkpush-message-templates-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-message-templates-api-api-openapi.yml
- filename: talkpush-messaging-api-api-openapi.yml
  format: yaml
  label: TalkPush Messaging API
  slug: talkpush-messaging-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-messaging-api-api-openapi.yml
- filename: talkpush-movement-reasons-api-api-openapi.yml
  format: yaml
  label: TalkPush Movement Reasons API
  slug: talkpush-movement-reasons-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-movement-reasons-api-api-openapi.yml
- filename: talkpush-requisition-management-system-api-openapi.yml
  format: yaml
  label: TalkPush Requisition Management System API
  slug: talkpush-requisition-management-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-requisition-management-system-api-openapi.yml
- filename: talkpush-tokens-api-api-openapi.yml
  format: yaml
  label: TalkPush Tokens API
  slug: talkpush-tokens-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-tokens-api-api-openapi.yml
- filename: talkpush-ai-interviews-api-openapi.yml
  format: yaml
  label: TalkPush AI interviews API
  slug: talkpush-ai-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-ai-interviews-api-openapi.yml
- filename: talkpush-interviews-api-openapi.yml
  format: yaml
  label: TalkPush Interviews API
  slug: talkpush-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-interviews-api-openapi.yml
- filename: talkpush-media-api-openapi.yml
  format: yaml
  label: TalkPush Media API
  slug: talkpush-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpush/openapi/talkpush-media-api-openapi.yml
consequence_counts:
  physical: 1
  read: 21
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TalkPush Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /messaging/messages
operation_count: 44
overview: 'TalkPush exposes 44 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 22 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TalkPush
provider_slug: talkpush
slug: talkpush-agentic-access
source_filename: talkpush-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-21'\nmethod: generated\nsource: openapi/talkpush-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 21\n    acting: 23\n  by_consequence:\n    read: 21\n    write: 22\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /campaign_invitations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaign_invitations/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}/campaign_invitations\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaign_invitations/{id}/interview\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaign_invitations/{id}/comments\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaign_invitations/{id}/{status}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaign_invitations/{id}/move\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaign_invitations/{id}/reassign\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaign_invitations/{id}/documents\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messaging/quick_replies\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messaging/messages\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /campaigns\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/archive\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/search/{criteria}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}/questions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}/folders\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}/archive\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}/activate\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign_id}/folders/{folder_id}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company/folders\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/folders\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /document_tags\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/candidate_attributes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/candidate_attributes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agent_id}/calls\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/changelog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/labels\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /company/labels\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messaging/templates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messaging/templates\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messaging/templates/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messaging/tokens\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /movement_reasons\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /managers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rms/callback\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/talkpush/agentic-access/talkpush-agentic-access.yml
summary_line: 44 operations · 23 acting
tags:
- Company
- Recruiting
- Recruitment Automation
- Human Resources
- Hiring
- Applicant Tracking
- Conversational AI
- Messaging
- CRM
---
