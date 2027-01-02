---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: swyfft-address-api-openapi.yml
  format: yaml
  label: Swyfft Address API
  slug: swyfft-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-address-api-openapi.yml
- filename: swyfft-addresses-api-openapi.yml
  format: yaml
  label: Swyfft Addresses API
  slug: swyfft-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-addresses-api-openapi.yml
- filename: swyfft-partnerapi-api-openapi.yml
  format: yaml
  label: Swyfft Partnerapi API
  slug: swyfft-partnerapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapi-api-openapi.yml
- filename: swyfft-partnerapiv2capabilities-api-openapi.yml
  format: yaml
  label: Swyfft Partner API V2Capabilities API
  slug: swyfft-partnerapiv2capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapiv2capabilities-api-openapi.yml
- filename: swyfft-partnerapiv2quotegroups-api-openapi.yml
  format: yaml
  label: Swyfft Partner API V2Quote Groups API
  slug: swyfft-partnerapiv2quotegroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapiv2quotegroups-api-openapi.yml
- filename: swyfft-partnerapiv2status-api-openapi.yml
  format: yaml
  label: Swyfft Partner API V2Status API
  slug: swyfft-partnerapiv2status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-partnerapiv2status-api-openapi.yml
- filename: swyfft-quote-api-openapi.yml
  format: yaml
  label: Swyfft Quote API
  slug: swyfft-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swyfft/openapi/swyfft-quote-api-openapi.yml
consequence_counts:
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Swyfft Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Swyfft exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Swyfft
provider_slug: swyfft
slug: swyfft-agentic-access
source_filename: swyfft-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/swyfft-partner-api-v2-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 3\n    acting: 2\n  by_consequence:\n    read: 3\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /partnerapi/v2/capabilities/{productLine}/{state}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partnerapi/v2/quote-groups\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partnerapi/v2/quote-groups/{quoteGroupId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partnerapi/v2/quote-groups/{quoteGroupId}/quotes/{quoteId}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partnerapi/v2/ping\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/swyfft/agentic-access/swyfft-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Insurance
- Homeowners
- Big Data
- Analytics
- Platform
- Company
- Insurtech
- Quotes
---
