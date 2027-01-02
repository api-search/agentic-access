---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: strhosttools-com-airbnb-host-only-api-openapi.yml
  format: yaml
  label: STR Host Tools Airbnb Host Only API
  slug: strhosttools-com-airbnb-host-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-airbnb-host-only-api-openapi.yml
- filename: strhosttools-com-checkout-check-api-openapi.yml
  format: yaml
  label: STR Host Tools Checkout Check API
  slug: strhosttools-com-checkout-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-checkout-check-api-openapi.yml
- filename: strhosttools-com-claim-deadlines-api-openapi.yml
  format: yaml
  label: STR Host Tools Claim Deadlines API
  slug: strhosttools-com-claim-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-claim-deadlines-api-openapi.yml
- filename: strhosttools-com-lead-window-api-openapi.yml
  format: yaml
  label: STR Host Tools Lead Window API
  slug: strhosttools-com-lead-window-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-lead-window-api-openapi.yml
- filename: strhosttools-com-price-match-api-openapi.yml
  format: yaml
  label: STR Host Tools Price Match API
  slug: strhosttools-com-price-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-price-match-api-openapi.yml
- filename: strhosttools-com-vrbo-reprice-api-openapi.yml
  format: yaml
  label: STR Host Tools Vrbo Reprice API
  slug: strhosttools-com-vrbo-reprice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strhosttools-com/openapi/strhosttools-com-vrbo-reprice-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: STR Host Tools Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout-check
operation_count: 6
overview: 'STR Host Tools exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: STR Host Tools
provider_slug: strhosttools-com
slug: strhosttools-com-agentic-access
source_filename: strhosttools-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/strhosttools-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/vrbo-reprice\n  method: get\n  operationId: vrboReprice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/airbnb-host-only\n  method: get\n  operationId: airbnbHostOnly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/price-match\n\
  \  method: get\n  operationId: priceMatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-window\n  method: get\n  operationId: leadWindow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/claim-deadlines\n  method: get\n  operationId: claimDeadlines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checkout-check\n  method: post\n  operationId: checkoutCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n"
source_yaml_url: https://artifacts.apis.io/strhosttools-com/agentic-access/strhosttools-com-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Short-Term Rental
- Tools
- Calculators
- Airbnb
- Vrbo
---
