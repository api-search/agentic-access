---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: kitsdeals-com-feedback-api-openapi.yml
  format: yaml
  label: Kit’s Deals Feedback API
  slug: kitsdeals-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kitsdeals-com/openapi/kitsdeals-com-feedback-api-openapi.yml
- filename: kitsdeals-com-search-api-openapi.yml
  format: yaml
  label: Kit’s Deals Search API
  slug: kitsdeals-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kitsdeals-com/openapi/kitsdeals-com-search-api-openapi.yml
- filename: kitsdeals-com-watches-api-openapi.yml
  format: yaml
  label: Kit’s Deals Watches API
  slug: kitsdeals-com-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kitsdeals-com/openapi/kitsdeals-com-watches-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kit’s Deals Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Kit’s Deals exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kit’s Deals
provider_slug: kitsdeals-com
slug: kitsdeals-com-agentic-access
source_filename: kitsdeals-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kitsdeals-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/picks\n  method: get\n  operationId: getPicks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deals\n  method: get\n  operationId: searchDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deals/{deal_id}\n  method: get\n  operationId:\
  \ getDeal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watches\n  method: post\n  operationId: registerWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watches/{watch_id}\n  method: get\n  operationId: checkWatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watches/{watch_id}\n  method: delete\n  operationId: cancelWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback\n  method: post\n  operationId: reportOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kitsdeals-com/agentic-access/kitsdeals-com-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Company
- Deals
- Artificial Intelligence
- Free
- Affiliates
- Monitoring
---
