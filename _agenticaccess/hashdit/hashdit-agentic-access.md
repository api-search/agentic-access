---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 2
api_specs:
- filename: hashdit-address-intelligence-api-openapi.yml
  format: yaml
  label: HashDit Address Intelligence API
  slug: hashdit-address-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-address-intelligence-api-openapi.yml
- filename: hashdit-domain-security-api-openapi.yml
  format: yaml
  label: HashDit Domain Security API
  slug: hashdit-domain-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-domain-security-api-openapi.yml
- filename: hashdit-signature-security-api-openapi.yml
  format: yaml
  label: HashDit Signature Security API
  slug: hashdit-signature-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-signature-security-api-openapi.yml
- filename: hashdit-simulation-api-openapi.yml
  format: yaml
  label: HashDit Simulation API
  slug: hashdit-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-simulation-api-openapi.yml
- filename: hashdit-token-security-api-openapi.yml
  format: yaml
  label: HashDit Token Security API
  slug: hashdit-token-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-token-security-api-openapi.yml
- filename: hashdit-transaction-security-api-openapi.yml
  format: yaml
  label: HashDit Transaction Security API
  slug: hashdit-transaction-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-transaction-security-api-openapi.yml
consequence_counts:
  read: 2
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HashDit Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'HashDit exposes 12 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HashDit
provider_slug: hashdit
slug: hashdit-agentic-access
source_filename: hashdit-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/hashdit-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 10\n    connected: 2\n  by_consequence:\n    write: 10\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/hashdit/domain-security\n  method: post\n  operationId: domainSecurity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/hashdit/address-classify\n  method: post\n  operationId: addressClassify\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/hashdit/address-classify\n  method: get\n  operationId: addressClassifyGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/hashdit/address-poisoning\n  method: post\n  operationId: addressPoisoning\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/hashdit/address-poisoning\n  method: get\n  operationId: addressPoisoningGet\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/hashdit/address-security-v2\n  method: post\n  operationId: addressSecurityV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/hashdit/solana-emulate\n  method: post\n  operationId: solanaEmulate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/hashdit/token-approval-security\n  method: post\n  operationId: tokenApprovalSecurity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/hashdit/eip712-security\n  method: post\n  operationId: eip712Security\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/hashdit/solana-token-security\n  method: post\n  operationId: solanaTokenSecurity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/hashdit/token-security\n  method: post\n  operationId: tokenSecurity\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/hashdit/transaction-security\n  method: post\n  operationId: transactionSecurity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hashdit/agentic-access/hashdit-agentic-access.yml
summary_line: 12 operations · 10 acting
tags:
- Crypto Security
- Scam Protection
- Token Scanner
- Web3 Tools
- Monitoring Platform
---
