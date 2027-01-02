---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: scalelist-com-agent-api-openapi.yml
  format: yaml
  label: Scalelist Agent API
  slug: scalelist-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalelist-com/openapi/scalelist-com-agent-api-openapi.yml
- filename: scalelist-com-zeroclick-api-openapi.yml
  format: yaml
  label: Scalelist Zeroclick API
  slug: scalelist-com-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalelist-com/openapi/scalelist-com-zeroclick-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Scalelist Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /zeroclick/agent/quote
operation_count: 7
overview: 'Scalelist exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scalelist
provider_slug: scalelist-com
slug: scalelist-com-agentic-access
source_filename: scalelist-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/scalelist-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /agent/email/domain\n  method: post\n  operationId: findEmailsByDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/email/find\n  method: post\n  operationId: findEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/people/count\n\
  \  method: post\n  operationId: findPeopleCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/people/industries\n  method: post\n  operationId: lookupIndustries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/people/search\n  method: post\n  operationId: searchPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/phone/find\n  method: post\n  operationId: findPhone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zeroclick/agent/quote\n  method: post\n  operationId: sellerAgentQuote\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/scalelist-com/agentic-access/scalelist-com-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Lead Generation
- Artificial Intelligence
- B2B Data
- Email Verification
- Software-as-a-Service
---
