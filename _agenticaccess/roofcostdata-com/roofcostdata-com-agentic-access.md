---
acting_count: 1
action_class_counts:
  acting: 1
api_specs:
- filename: roofcostdata-com-roof-quote-checker-openapi.yml
  format: yaml
  label: Roof Quote Checker Connector
  slug: roof-quote-checker
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roofcostdata-com/openapi/roofcostdata-com-roof-quote-checker-openapi.yml
consequence_counts:
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Roof Cost Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 1
overview: 'Roof Cost Data exposes 1 API operation that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Roof Cost Data
provider_slug: roofcostdata-com
slug: roofcostdata-com-agentic-access
source_filename: roofcostdata-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/roofcostdata-com-roof-quote-checker-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1\n  by_action_class:\n    acting: 1\n  by_consequence:\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/connector/roof-quote-check/v1\n  method: post\n  operationId: checkRoofReplacementQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/roofcostdata-com/agentic-access/roofcostdata-com-agentic-access.yml
summary_line: 1 operation · 1 acting
tags:
- Company
- Roofing
- Home Improvement
- Construction Costs
- Cost Estimation
- Real Estate
---
