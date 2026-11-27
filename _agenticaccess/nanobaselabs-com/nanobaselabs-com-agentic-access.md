---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: nanobaselabs-com-account-api-openapi.yml
  format: yaml
  label: NanoBase™ Account API
  slug: nanobaselabs-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-account-api-openapi.yml
- filename: nanobaselabs-com-ai-api-openapi.yml
  format: yaml
  label: NanoBase™ AI API
  slug: nanobaselabs-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-ai-api-openapi.yml
- filename: nanobaselabs-com-changelog-api-openapi.yml
  format: yaml
  label: NanoBase™ Changelog API
  slug: nanobaselabs-com-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-changelog-api-openapi.yml
- filename: nanobaselabs-com-check-api-openapi.yml
  format: yaml
  label: NanoBase™ Check API
  slug: nanobaselabs-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-check-api-openapi.yml
- filename: nanobaselabs-com-inci-api-openapi.yml
  format: yaml
  label: NanoBase™ Inci API
  slug: nanobaselabs-com-inci-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-inci-api-openapi.yml
- filename: nanobaselabs-com-ingredients-api-openapi.yml
  format: yaml
  label: NanoBase™ Ingredients API
  slug: nanobaselabs-com-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-ingredients-api-openapi.yml
- filename: nanobaselabs-com-lib-api-openapi.yml
  format: yaml
  label: NanoBase™ Lib API
  slug: nanobaselabs-com-lib-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-lib-api-openapi.yml
- filename: nanobaselabs-com-terms-api-openapi.yml
  format: yaml
  label: NanoBase™ Terms API
  slug: nanobaselabs-com-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanobaselabs-com/openapi/nanobaselabs-com-terms-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NanoBase™ Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /inci/label
operation_count: 10
overview: 'NanoBase™ exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NanoBase™
provider_slug: nanobaselabs-com
slug: nanobaselabs-com-agentic-access
source_filename: nanobaselabs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nanobaselabs-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 6\n    acting: 4\n  by_consequence:\n    read: 6\n    write: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /ai/primer\n  method: get\n  operationId: getPrimer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/knowledge\n  method: get\n  operationId: getLogicPack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lib/search\n  method:\
  \ get\n  operationId: searchIngredients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check\n  method: post\n  operationId: checkFormula\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai/preservation\n  method: post\n  operationId: preservationCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inci/label\n  method: post\n  operationId: inciLabel\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms\n  method: get\n  operationId: getTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingredients/submit\n  method: post\n  operationId: submitIngredient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /changelog\n  method: get\n  operationId: getChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nanobaselabs-com/agentic-access/nanobaselabs-com-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Cosmetics
- Nanoscience
- Research
- Manufacturing
- Beauty
---
