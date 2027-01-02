---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: clerkfield-com-account-api-openapi.yml
  format: yaml
  label: Clerkfield Account API
  slug: clerkfield-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-account-api-openapi.yml
- filename: clerkfield-com-business-verification-api-openapi.yml
  format: yaml
  label: Clerkfield Business verification API
  slug: clerkfield-com-business-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-business-verification-api-openapi.yml
- filename: clerkfield-com-coverage-api-openapi.yml
  format: yaml
  label: Clerkfield Coverage API
  slug: clerkfield-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-coverage-api-openapi.yml
- filename: clerkfield-com-ucc-liens-api-openapi.yml
  format: yaml
  label: Clerkfield UCC liens API
  slug: clerkfield-com-ucc-liens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-ucc-liens-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Clerkfield Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Clerkfield exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Clerkfield
provider_slug: clerkfield-com
slug: clerkfield-com-agentic-access
source_filename: clerkfield-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/clerkfield-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/business-check\n  method: get\n  operationId: verifyBusiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business-record\n  method: get\n  operationId: getBusinessRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/liens\n  method: get\n  operationId: searchLiens\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/liens/filing\n  method: get\n  operationId: getLienFiling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lender-search\n  method: get\n  operationId: searchLenderAcrossStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/me\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n"
source_yaml_url: https://artifacts.apis.io/clerkfield-com/agentic-access/clerkfield-com-agentic-access.yml
summary_line: 7 operations
tags:
- Business Verification
- UCC lien search
- MCA funding
- Compliance
- Underwriting
- State Records
- KYB
- MCP
---
