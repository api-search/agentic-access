---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: quantlix-com-a2a-api-openapi.yml
  format: yaml
  label: Quantlix A2a API
  slug: quantlix-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantlix-com/openapi/quantlix-com-a2a-api-openapi.yml
- filename: quantlix-com-ask-api-openapi.yml
  format: yaml
  label: Quantlix Ask API
  slug: quantlix-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantlix-com/openapi/quantlix-com-ask-api-openapi.yml
- filename: quantlix-com-contact-api-openapi.yml
  format: yaml
  label: Quantlix Contact API
  slug: quantlix-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantlix-com/openapi/quantlix-com-contact-api-openapi.yml
- filename: quantlix-com-content-api-openapi.yml
  format: yaml
  label: Quantlix Content API
  slug: quantlix-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantlix-com/openapi/quantlix-com-content-api-openapi.yml
- filename: quantlix-com-newsletter-api-openapi.yml
  format: yaml
  label: Quantlix Newsletter API
  slug: quantlix-com-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantlix-com/openapi/quantlix-com-newsletter-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Quantlix Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a/
operation_count: 7
overview: 'Quantlix exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Quantlix
provider_slug: quantlix-com
slug: quantlix-com-agentic-access
source_filename: quantlix-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/quantlix-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 4\n    connected: 3\n  by_consequence:\n    physical: 1\n    write: 3\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /a2a/\n  method: post\n  operationId: sendPublicContentAgentMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/content/batch/\n  method: post\n\
  \  operationId: readPublishedContentBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ask/\n  method: post\n  operationId: searchPublishedContentNlweb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask/\n  method: get\n  operationId: searchPublishedContentNlwebGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/content/\n  method: get\n  operationId: getPublishedContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contact/\n\
  \  method: post\n  operationId: submitInquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/newsletter/\n  method: post\n  operationId: subscribeNewsletter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/quantlix-com/agentic-access/quantlix-com-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Artificial Intelligence
- Industrial
- Software Engineering
- Cloud
- Data Analytics
---
