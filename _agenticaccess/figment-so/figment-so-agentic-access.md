---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 6
api_specs:
- filename: figment-so-account-api-openapi.yml
  format: yaml
  label: Figment Account API
  slug: figment-so-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-account-api-openapi.yml
- filename: figment-so-accounts-api-openapi.yml
  format: yaml
  label: Figment Accounts API
  slug: figment-so-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-accounts-api-openapi.yml
- filename: figment-so-credit-api-openapi.yml
  format: yaml
  label: Figment Credit API
  slug: figment-so-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-credit-api-openapi.yml
- filename: figment-so-feedback-api-openapi.yml
  format: yaml
  label: Figment Feedback API
  slug: figment-so-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-feedback-api-openapi.yml
- filename: figment-so-macs-api-openapi.yml
  format: yaml
  label: Figment Macs API
  slug: figment-so-macs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-macs-api-openapi.yml
- filename: figment-so-offer-api-openapi.yml
  format: yaml
  label: Figment Offer API
  slug: figment-so-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-offer-api-openapi.yml
- filename: figment-so-ssh-keys-api-openapi.yml
  format: yaml
  label: Figment Ssh Keys API
  slug: figment-so-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-ssh-keys-api-openapi.yml
consequence_counts:
  physical: 3
  read: 6
  safety-critical: 3
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Figment Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /macs/{id}/auto-stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /macs/{id}/start
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /macs/{id}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /credit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /feedback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /macs
operation_count: 18
overview: 'Figment exposes 18 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 6 write, 3 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Figment
provider_slug: figment-so
slug: figment-so-agentic-access
source_filename: figment-so-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/figment-so-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 6\n    acting: 12\n  by_consequence:\n    read: 6\n    write: 6\n    physical: 3\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /offer\n  method: get\n  operationId: getOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: delete\n  operationId: closeAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credit\n  method: post\n  operationId: buyCredit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /account/auto-top-up\n  method: post\n  operationId: setAutoTopUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /macs\n  method: post\n  operationId: startMac\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /macs/{id}\n  method: get\n  operationId: getMac\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /macs/{id}/start\n  method: post\n  operationId: resumeMac\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /macs/{id}/access\n  method: post\n  operationId: getMacAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /macs/{id}/stop\n  method: post\n  operationId: stopMac\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /ssh-keys\n \
  \ method: get\n  operationId: listSshKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ssh-keys\n  method: post\n  operationId: addSshKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ssh-keys/{key_id}\n  method: delete\n  operationId: removeSshKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /macs/{id}/ssh-keys\n  method: post\n  operationId: installSshKeys\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /macs/{id}/auto-stop\n  method: post\n  operationId: setAutoStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /feedback\n  method: post\n  operationId: sendFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /feedback/{id}\n  method: get\n  operationId: getFeedbackReply\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/figment-so/agentic-access/figment-so-agentic-access.yml
summary_line: 18 operations · 12 acting · 3 human-in-the-loop
tags:
- Cloud
- macOS
- Virtual Machines
- iOS CI
- AI Agents
---
