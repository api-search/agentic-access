---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 13
api_specs:
- filename: mailinapp-com-contacts-api-openapi.yml
  format: yaml
  label: MailInApp Contacts API
  slug: mailinapp-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailinapp-com/openapi/mailinapp-com-contacts-api-openapi.yml
- filename: mailinapp-com-courses-api-openapi.yml
  format: yaml
  label: MailInApp Courses API
  slug: mailinapp-com-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailinapp-com/openapi/mailinapp-com-courses-api-openapi.yml
- filename: mailinapp-com-deals-api-openapi.yml
  format: yaml
  label: MailInApp Deals API
  slug: mailinapp-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailinapp-com/openapi/mailinapp-com-deals-api-openapi.yml
- filename: mailinapp-com-experiments-api-openapi.yml
  format: yaml
  label: MailInApp Experiments API
  slug: mailinapp-com-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailinapp-com/openapi/mailinapp-com-experiments-api-openapi.yml
- filename: mailinapp-com-journeys-api-openapi.yml
  format: yaml
  label: MailInApp Journeys API
  slug: mailinapp-com-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailinapp-com/openapi/mailinapp-com-journeys-api-openapi.yml
- filename: mailinapp-com-live-view-api-openapi.yml
  format: yaml
  label: MailInApp Live view API
  slug: mailinapp-com-live-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailinapp-com/openapi/mailinapp-com-live-view-api-openapi.yml
- filename: mailinapp-com-send-api-openapi.yml
  format: yaml
  label: MailInApp Send API
  slug: mailinapp-com-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailinapp-com/openapi/mailinapp-com-send-api-openapi.yml
- filename: mailinapp-com-webhooks-api-openapi.yml
  format: yaml
  label: MailInApp Webhooks API
  slug: mailinapp-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailinapp-com/openapi/mailinapp-com-webhooks-api-openapi.yml
- filename: mailinapp-com-webinars-api-openapi.yml
  format: yaml
  label: MailInApp Webinars API
  slug: mailinapp-com-webinars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailinapp-com/openapi/mailinapp-com-webinars-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: MailInApp Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/courses/{id}/enroll
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/send
operation_count: 24
overview: 'MailInApp exposes 24 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 9 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MailInApp
provider_slug: mailinapp-com
slug: mailinapp-com-agentic-access
source_filename: mailinapp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/mailinapp-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 13\n    acting: 11\n  by_consequence:\n    read: 13\n    write: 9\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/contacts\n  method: get\n  operationId: findContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts\n  method: post\n  operationId: upsertContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lists\n  method: get\n  operationId: listContactLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipelines\n  method: get\n  operationId: listPipelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deals\n  method: get\n  operationId: listDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deals\n  method: post\n  operationId: createDeal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deals/{id}\n  method: patch\n  operationId: updateDeal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/experiments\n  method: get\n  operationId: listExperiments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiments/{id}\n  method: get\n  operationId: getExperiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiments/{id}/results\n  method: get\n  operationId: getExperimentResults\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/journeys\n  method: get\n  operationId: listJourneys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/journeys/{id}/trigger\n  method: post\n  operationId: triggerJourney\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: listWebhookSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId:\
  \ subscribeWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: unsubscribeWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events/sample\n  method: get\n  operationId: sampleEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/send\n  method: post\n  operationId: send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webinars\n  method: get\n  operationId: listWebinars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webinars\n  method: post\n  operationId: createWebinar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webinars/{id}/register\n  method: post\n  operationId: registerForWebinar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/courses/{id}/enroll\n  method: post\n  operationId: enrollInCourse\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/courses/{id}/embed-token\n  method: post\n  operationId: courseEmbedToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/liveview/{token}\n  method: get\n  operationId: liveView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mailinapp-com/agentic-access/mailinapp-com-agentic-access.yml
summary_line: 24 operations · 11 acting · 1 human-in-the-loop
tags:
- Email
- Marketing
- Interactive
- Software-as-a-Service
---
