---
acting_count: 1
action_class_counts:
  acting: 1
api_specs:
- filename: bijack-ir-loadboard-api-openapi.yml
  format: yaml
  label: Bijack Loadboard API
  slug: bijack-ir-loadboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-loadboard-api-openapi.yml
- filename: bijack-ir-blacklist-api-openapi.yml
  format: yaml
  label: Bijack Blacklist API
  slug: bijack-ir-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-blacklist-api-openapi.yml
- filename: bijack-ir-customers-api-openapi.yml
  format: yaml
  label: Bijack Customers API
  slug: bijack-ir-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-customers-api-openapi.yml
- filename: bijack-ir-detention-api-openapi.yml
  format: yaml
  label: Bijack Detention API
  slug: bijack-ir-detention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-detention-api-openapi.yml
- filename: bijack-ir-pricing-api-openapi.yml
  format: yaml
  label: Bijack Pricing API
  slug: bijack-ir-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-pricing-api-openapi.yml
- filename: bijack-ir-cargo-api-openapi.yml
  format: yaml
  label: Bijack Cargo API
  slug: bijack-ir-cargo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bijack-ir/openapi/bijack-ir-cargo-api-openapi.yml
consequence_counts:
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bijack Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 1
overview: 'Bijack exposes 1 API operation that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bijack
provider_slug: bijack-ir
slug: bijack-ir-agentic-access
source_filename: bijack-ir-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/bijack-ir-loadboard-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1\n  by_action_class:\n    acting: 1\n  by_consequence:\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /loadboard/public/api/shipper_leads.php\n  method: post\n  operationId: saveShipperLeads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/bijack-ir/agentic-access/bijack-ir-agentic-access.yml
summary_line: 1 operation · 1 acting
tags:
- Logistics
- Freight
- Transportation
- Marketplace
- Iran
---
