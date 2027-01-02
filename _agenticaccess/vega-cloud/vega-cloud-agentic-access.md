---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: vega-cloud-clients-api-openapi.yml
  format: yaml
  label: Vega Cloud Clients API
  slug: vega-cloud-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vega-cloud/openapi/vega-cloud-clients-api-openapi.yml
- filename: vega-cloud-expiration-api-openapi.yml
  format: yaml
  label: Vega Cloud Expiration API
  slug: vega-cloud-expiration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vega-cloud/openapi/vega-cloud-expiration-api-openapi.yml
consequence_counts:
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vega Cloud Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Vega Cloud exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vega Cloud
provider_slug: vega-cloud
slug: vega-cloud-agentic-access
source_filename: vega-cloud-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/vega-cloud-identity-client-registration-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    write: 3\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /clientregistration/clients\n  method: delete\n  operationId: expire-clients-list\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clientregistration/clients\n  method: post\n\
  \  operationId: post-client\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clientregistration/clients/{client_id}\n  method: delete\n  operationId: expire-client\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clientregistration/clients/{user_id}\n  method: get\n  operationId: get-clients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clientregistration/expiration-duration-mappings\n\
  \  method: get\n  operationId: get-expiration-duration-mappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - write\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vega-cloud/agentic-access/vega-cloud-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Company
- FinOps
- Cloud Cost Management
- Cloud Optimization
- Multi-Cloud
- Software-as-a-Service
---
