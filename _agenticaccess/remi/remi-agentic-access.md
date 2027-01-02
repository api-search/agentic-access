---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 11
api_specs:
- filename: remi-bid-request-api-openapi.yml
  format: yaml
  label: Remi Bid Request API
  slug: remi-bid-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-bid-request-api-openapi.yml
- filename: remi-claim-api-openapi.yml
  format: yaml
  label: Remi Claim API
  slug: remi-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-claim-api-openapi.yml
- filename: remi-health-api-openapi.yml
  format: yaml
  label: Remi Health API
  slug: remi-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-health-api-openapi.yml
- filename: remi-hic-api-openapi.yml
  format: yaml
  label: Remi HIC API
  slug: remi-hic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-hic-api-openapi.yml
- filename: remi-ntp-api-openapi.yml
  format: yaml
  label: Remi NTP API
  slug: remi-ntp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-ntp-api-openapi.yml
- filename: remi-project-api-openapi.yml
  format: yaml
  label: Remi Project API
  slug: remi-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-project-api-openapi.yml
- filename: remi-quote-api-openapi.yml
  format: yaml
  label: Remi Quote API
  slug: remi-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-quote-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Remi Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/send-homeowner-contract
operation_count: 15
overview: 'Remi exposes 15 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Remi
provider_slug: remi
slug: remi-agentic-access
source_filename: remi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/remi-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 11\n    acting: 4\n  by_consequence:\n    read: 11\n    write: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v0/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/bid-request\n  method: get\n  operationId: getBidRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/bid-request\n  method: post\n\
  \  operationId: createBidRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/quotes/{quoteId}\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/quotes\n  method: get\n  operationId: getQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/quotes/{quoteId}/pdf\n  method: get\n  operationId: getQuotePdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/quotes/{quoteId}/image\n  method:\
  \ get\n  operationId: getQuoteImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/homeowner-contract/pdf\n  method: get\n  operationId: getHomeownerContractPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/homeowner-contract\n  method: get\n  operationId: getHicDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/send-homeowner-contract\n  method: post\n  operationId: sendHomeownerContract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v0/quotes/{quoteId}/approve\n  method: post\n  operationId: approveQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/projects/{projectId}/completion-of-work\n  method: get\n  operationId: getCompletionOfWorkFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/ntp\n  method: post\n  operationId: submitNtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v0/projects\n  method: get\n  operationId: getProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/claim-intro\n  method: get\n  operationId: getClaimIntro\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/remi/agentic-access/remi-agentic-access.yml
summary_line: 15 operations · 4 acting
tags:
- Company
- Roofing
- Home Improvement
- Construction
- Solar
- Insurance Claims
- Partner API
---
