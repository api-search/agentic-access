---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 8
api_specs:
- filename: sendforme-account-api-openapi.yml
  format: yaml
  label: SendForMe Account API
  slug: sendforme-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-account-api-openapi.yml
- filename: sendforme-addresses-api-openapi.yml
  format: yaml
  label: SendForMe Addresses API
  slug: sendforme-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-addresses-api-openapi.yml
- filename: sendforme-guides-api-openapi.yml
  format: yaml
  label: SendForMe Guides API
  slug: sendforme-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-guides-api-openapi.yml
- filename: sendforme-letters-api-openapi.yml
  format: yaml
  label: SendForMe Letters API
  slug: sendforme-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-letters-api-openapi.yml
- filename: sendforme-pricing-api-openapi.yml
  format: yaml
  label: SendForMe Pricing API
  slug: sendforme-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-pricing-api-openapi.yml
- filename: sendforme-setups-api-openapi.yml
  format: yaml
  label: SendForMe Setups API
  slug: sendforme-setups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-setups-api-openapi.yml
- filename: sendforme-u-api-openapi.yml
  format: yaml
  label: SendForMe U API
  slug: sendforme-u-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-u-api-openapi.yml
- filename: sendforme-uploads-api-openapi.yml
  format: yaml
  label: SendForMe Uploads API
  slug: sendforme-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendforme/openapi/sendforme-uploads-api-openapi.yml
consequence_counts:
  physical: 2
  read: 8
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SendForMe Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/letters
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/letters/{letter_id}/send
operation_count: 16
overview: 'SendForMe exposes 16 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 6 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SendForMe
provider_slug: sendforme
slug: sendforme-agentic-access
source_filename: sendforme-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/sendforme-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 8\n    acting: 8\n  by_consequence:\n    read: 8\n    physical: 2\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/letters/preview\n  method: post\n  operationId: previewLetter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/letters\n  method: post\n  operationId: sendLetter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/letters\n  method: get\n  operationId: listLetters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/letters/{letter_id}\n  method: get\n  operationId: getLetter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/letters/{letter_id}\n  method: delete\n  operationId: cancelLetter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/letters/{letter_id}/send\n  method: post\n\
  \  operationId: sendPreviewedLetter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/letters/{letter_id}/cancel\n  method: post\n  operationId: cancelLetterPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/setups/{setup_code}\n  method: get\n  operationId: waitForSetup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads\n  method: post\n  operationId:\
  \ createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /u/{token}\n  method: put\n  operationId: uploadBytes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/addresses/check\n  method: post\n  operationId: checkAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/guides\n\
  \  method: get\n  operationId: listGuides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guides/{kind}\n  method: get\n  operationId: letterGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: post\n  operationId: updateAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pricing\n  method: get\n  operationId:\
  \ getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sendforme/agentic-access/sendforme-agentic-access.yml
summary_line: 16 operations · 8 acting
tags:
- Company
- Artificial Intelligence
- Mail
- Automation
- Legal
---
