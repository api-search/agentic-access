---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 10
api_specs:
- filename: getcourier-dev-accounts-api-openapi.yml
  format: yaml
  label: Nuvidian AI, LLC Accounts API
  slug: getcourier-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcourier-dev/openapi/getcourier-dev-accounts-api-openapi.yml
- filename: getcourier-dev-deposits-api-openapi.yml
  format: yaml
  label: Nuvidian AI, LLC Deposits API
  slug: getcourier-dev-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcourier-dev/openapi/getcourier-dev-deposits-api-openapi.yml
- filename: getcourier-dev-inboxes-api-openapi.yml
  format: yaml
  label: Nuvidian AI, LLC Inboxes API
  slug: getcourier-dev-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcourier-dev/openapi/getcourier-dev-inboxes-api-openapi.yml
- filename: getcourier-dev-meta-api-openapi.yml
  format: yaml
  label: Nuvidian AI, LLC Meta API
  slug: getcourier-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcourier-dev/openapi/getcourier-dev-meta-api-openapi.yml
- filename: getcourier-dev-sandbox-api-openapi.yml
  format: yaml
  label: Nuvidian AI, LLC Sandbox API
  slug: getcourier-dev-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcourier-dev/openapi/getcourier-dev-sandbox-api-openapi.yml
consequence_counts:
  physical: 3
  read: 10
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nuvidian AI, LLC Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deposits
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sandbox/domains
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sandbox/inboxes/{alias}/send
operation_count: 20
overview: 'Nuvidian AI, LLC exposes 20 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 7 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nuvidian AI, LLC
provider_slug: getcourier-dev
slug: getcourier-dev-agentic-access
source_filename: getcourier-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/getcourier-dev-accounts-api-openapi.yml, openapi/getcourier-dev-deposits-api-openapi.yml,\n  openapi/getcourier-dev-inboxes-api-openapi.yml, openapi/getcourier-dev-meta-api-openapi.yml,\n  openapi/getcourier-dev-sandbox-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 10\n    connected: 10\n  by_consequence:\n    write: 7\n    read: 10\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/accounts\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/me\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deposits\n  method: post\n  operationId: createDeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deposits/{id}\n  method: get\n  operationId: getDeposit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alias\n  method: post\n  operationId: createInbox\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandbox/inboxes\n  method: post\n  operationId: createSandboxInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inbox/{inbox_id}/messages\n  method: get\n  operationId: listInboxMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandbox/inboxes/{alias}/messages\n  method: get\n  operationId: listSandboxMessages\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandbox/inboxes/{alias}/messages/{id}\n  method: get\n  operationId: getSandboxMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandbox/inboxes/{alias}/wait\n  method: get\n  operationId: waitForCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandbox/inboxes/{alias}\n  method: delete\n  operationId: deleteSandboxInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandbox/status\n  method: get\n  operationId: getSandboxStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandbox/inboxes/{alias}/send\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandbox/owner/verify\n  method: post\n  operationId: verifyOwner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandbox/domains\n  method: post\n  operationId: addDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandbox/domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandbox/domains/{domain}\n  method: get\n  operationId: domainStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandbox/domains/{domain}\n\
  \  method: delete\n  operationId: removeDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sandbox/domains/{domain}/inboxes\n  method: post\n  operationId: createDomainInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getcourier-dev/agentic-access/getcourier-dev-agentic-access.yml
summary_line: 20 operations · 10 acting
tags:
- Email
- Artificial Intelligence
- Agents
- Automation
- Services
---
