---
acting_count: 3
action_class_counts:
  acting: 3
api_specs:
- filename: acko-apis-api-openapi.yml
  format: yaml
  label: Acko APIs API
  slug: acko-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-apis-api-openapi.yml
- filename: acko-authentication-api-openapi.yml
  format: yaml
  label: Acko Authentication API
  slug: acko-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-authentication-api-openapi.yml
- filename: acko-create-claims-api-openapi.yml
  format: yaml
  label: Acko Create Claims API
  slug: acko-create-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-create-claims-api-openapi.yml
- filename: acko-credit-life-api-openapi.yml
  format: yaml
  label: Acko Credit Life API
  slug: acko-credit-life-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-credit-life-api-openapi.yml
- filename: acko-credit-life-proposal-api-openapi.yml
  format: yaml
  label: Acko Credit Life Proposal API
  slug: acko-credit-life-proposal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-credit-life-proposal-api-openapi.yml
- filename: acko-cyber-protection-api-openapi.yml
  format: yaml
  label: Acko Cyber Protection API
  slug: acko-cyber-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-cyber-protection-api-openapi.yml
- filename: acko-electronics-api-openapi.yml
  format: yaml
  label: Acko Electronics API
  slug: acko-electronics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-electronics-api-openapi.yml
- filename: acko-financial-api-openapi.yml
  format: yaml
  label: Acko Financial API
  slug: acko-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-financial-api-openapi.yml
- filename: acko-fire-api-openapi.yml
  format: yaml
  label: Acko Fire API
  slug: acko-fire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-fire-api-openapi.yml
- filename: acko-get-claims-api-openapi.yml
  format: yaml
  label: Acko Get Claims API
  slug: acko-get-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-get-claims-api-openapi.yml
- filename: acko-gig-api-openapi.yml
  format: yaml
  label: Acko GIG API
  slug: acko-gig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-gig-api-openapi.yml
- filename: acko-health-api-openapi.yml
  format: yaml
  label: Acko Health API
  slug: acko-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-health-api-openapi.yml
- filename: acko-house-api-openapi.yml
  format: yaml
  label: Acko House API
  slug: acko-house-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-house-api-openapi.yml
- filename: acko-loan-shield-api-openapi.yml
  format: yaml
  label: Acko Loan Shield API
  slug: acko-loan-shield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-loan-shield-api-openapi.yml
- filename: acko-non-financial-api-openapi.yml
  format: yaml
  label: Acko Non Financial API
  slug: acko-non-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-non-financial-api-openapi.yml
- filename: acko-policy-retrieval-api-openapi.yml
  format: yaml
  label: Acko Policy Retrieval API
  slug: acko-policy-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-policy-retrieval-api-openapi.yml
- filename: acko-trip-api-openapi.yml
  format: yaml
  label: Acko Trip API
  slug: acko-trip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-trip-api-openapi.yml
consequence_counts:
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Acko Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Acko exposes 3 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Acko
provider_slug: acko
slug: acko-agentic-access
source_filename: acko-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-18'\nmethod: generated\nsource: openapi/acko-apisetu-openapi-original.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 3\n  by_consequence:\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /cripc/certificate\n  method: post\n  operationId: cripc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hlipc/certificate\n  method: post\n  operationId: hlipc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /twipc/certificate\n  method: post\n  operationId: twipc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/acko/agentic-access/acko-agentic-access.yml
summary_line: 3 operations · 3 acting
tags:
- Company
- Consumer
- Insurance
- Insurtech
- Financial Services
- Digital Insurance
- India
- Embedded Insurance
---
