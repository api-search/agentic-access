---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 14
api_specs:
- filename: upcall-answers-api-openapi.yml
  format: yaml
  label: Upcall Answers API
  slug: upcall-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-answers-api-openapi.yml
- filename: upcall-calls-api-openapi.yml
  format: yaml
  label: Upcall Calls API
  slug: upcall-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-calls-api-openapi.yml
- filename: upcall-campaigns-api-openapi.yml
  format: yaml
  label: Upcall Campaigns API
  slug: upcall-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-campaigns-api-openapi.yml
- filename: upcall-contacts-api-openapi.yml
  format: yaml
  label: Upcall Contacts API
  slug: upcall-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-contacts-api-openapi.yml
- filename: upcall-oauthauthorizedapplications-api-openapi.yml
  format: yaml
  label: Upcall OAUTH Authorized Applications API
  slug: upcall-oauthauthorizedapplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-oauthauthorizedapplications-api-openapi.yml
- filename: upcall-questions-api-openapi.yml
  format: yaml
  label: Upcall Questions API
  slug: upcall-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-questions-api-openapi.yml
- filename: upcall-webhooks-api-openapi.yml
  format: yaml
  label: Upcall Webhooks API
  slug: upcall-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-webhooks-api-openapi.yml
- filename: upcall-custom-fields-api-openapi.yml
  format: yaml
  label: Upcall Custom Fields API
  slug: upcall-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-custom-fields-api-openapi.yml
consequence_counts:
  read: 14
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Upcall Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /oauth/authorized_applications/{id}
operation_count: 21
overview: 'Upcall exposes 21 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 6 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Upcall
provider_slug: upcall
slug: upcall-agentic-access
source_filename: upcall-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/upcall-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 14\n    acting: 7\n  by_consequence:\n    read: 14\n    write: 6\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /campaigns\n  method: get\n  operationId: fetchCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}\n  method: get\n  operationId: fetchCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}/contacts\n\
  \  method: get\n  operationId: fetchContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}/contacts\n  method: post\n  operationId: createContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{id}\n  method: patch\n  operationId: updateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{id}\n  method: get\n  operationId: fetchSpecificContact\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}\n  method: delete\n  operationId: deleteContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calls\n  method: get\n  operationId: fetchCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls/{id}\n  method: get\n  operationId: fetchSpecificCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}/calls\n  method: get\n  operationId: fetchCallsForCampaign\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}/answers\n  method: get\n  operationId: fetchContactAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /questions/{id}/answers\n  method: get\n  operationId: fetchQuestionAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}/custom_fields\n  method: get\n  operationId: fetchCustomFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: fetchWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: get\n  operationId: fetchWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorized_applications\n  method: get\n  operationId: fetchOauthAuthorizedApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorized_applications/{id}\n  method: delete\n  operationId: revokeOauthAuthorizedApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /campaigns/{id}/questions\n  method: get\n  operationId: fetchCampaignQuestions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/upcall/agentic-access/upcall-agentic-access.yml
summary_line: 21 operations · 7 acting · 1 human-in-the-loop
tags:
- Company
- Outbound Calling
- Lead Qualification
- Call Center
- Sales
- Telemarketing
- Appointment-Setting
- MCP
---
