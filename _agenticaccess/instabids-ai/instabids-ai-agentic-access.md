---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 6
api_specs:
- filename: instabids-ai-drafts-api-openapi.yml
  format: yaml
  label: InstaBids Drafts API
  slug: instabids-ai-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabids-ai/openapi/instabids-ai-drafts-api-openapi.yml
- filename: instabids-ai-jobs-api-openapi.yml
  format: yaml
  label: InstaBids Jobs API
  slug: instabids-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instabids-ai/openapi/instabids-ai-jobs-api-openapi.yml
consequence_counts:
  physical: 2
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: InstaBids Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/jobs/{bidCardId}/prepare-publish
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/jobs/{bidCardId}/prepare-publish
operation_count: 11
overview: 'InstaBids exposes 11 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: InstaBids
provider_slug: instabids-ai
slug: instabids-ai-agentic-access
source_filename: instabids-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/instabids-ai-dev-openapi.json, openapi/instabids-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 6\n    acting: 5\n  by_consequence:\n    read: 6\n    physical: 2\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/jobs/{bidCardId}\n  method: get\n  operationId: get_job_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{bidCardId}/bids\n  method: get\n  operationId: list_bids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{bidCardId}/prepare-publish\n  method: post\n  operationId: prepare_publish\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n  operationId: list_my_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{bidCardId}\n  method: get\n  operationId: get_job_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{bidCardId}/bids\n  method: get\n  operationId: list_bids\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{bidCardId}/prepare-publish\n  method: post\n  operationId: prepare_publish\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n  operationId: list_my_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/drafts\n  method: post\n  operationId: start_anonymous_draft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drafts/status\n  method: post\n  operationId: job_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drafts/reissue\n  method: post\n  operationId: reissue_claim_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/instabids-ai/agentic-access/instabids-ai-agentic-access.yml
summary_line: 11 operations · 5 acting
tags:
- Homeowners
- Contractors
- Artificial Intelligence
- Bidding
- Construction
---
