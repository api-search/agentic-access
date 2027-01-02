---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 15
api_specs:
- filename: riskrouter-eu-evidence-api-openapi.yml
  format: yaml
  label: RiskRouter Evidence API
  slug: riskrouter-eu-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-evidence-api-openapi.yml
- filename: riskrouter-eu-keys-api-openapi.yml
  format: yaml
  label: RiskRouter Keys API
  slug: riskrouter-eu-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-keys-api-openapi.yml
- filename: riskrouter-eu-ledger-api-openapi.yml
  format: yaml
  label: RiskRouter Ledger API
  slug: riskrouter-eu-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-ledger-api-openapi.yml
- filename: riskrouter-eu-pricing-api-openapi.yml
  format: yaml
  label: RiskRouter Pricing API
  slug: riskrouter-eu-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-pricing-api-openapi.yml
- filename: riskrouter-eu-service-api-openapi.yml
  format: yaml
  label: RiskRouter Service API
  slug: riskrouter-eu-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-service-api-openapi.yml
consequence_counts:
  physical: 1
  read: 15
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RiskRouter Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/contact
operation_count: 22
overview: 'RiskRouter exposes 22 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RiskRouter
provider_slug: riskrouter-eu
slug: riskrouter-eu-agentic-access
source_filename: riskrouter-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/riskrouter-eu-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    acting: 7\n    connected: 15\n  by_consequence:\n    write: 6\n    read: 15\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/quote\n  method: post\n  operationId: priceQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sandbox/keys\n  method: post\n  operationId: issueSandboxKey\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verticals\n  method: get\n  operationId: listVerticals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ledger/attestation\n  method: get\n  operationId: getAttestation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ledger/export\n  method: get\n  operationId: exportLedger\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ledger/pubkey\n  method: get\n  operationId: getPublicKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contact\n  method: post\n  operationId: sendEnquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/landings\n  method: post\n  operationId: countLanding\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/evidence\n  method: post\n  operationId: recordEvidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/evidence/batch\n  method: post\n  operationId: recordEvidenceBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/evidence/key\n  method: get\n  operationId: evidenceKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/evidence/head\n  method: get\n  operationId: evidenceHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/evidence/proof\n  method: get\n  operationId: evidenceProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/evidence/consistency\n  method: get\n  operationId: evidenceConsistency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/evidence/chain\n  method: get\n  operationId: evidenceChain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/evidence/statement\n\
  \  method: post\n  operationId: registerStatement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/evidence/receipt\n  method: get\n  operationId: evidenceReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tlog/evidence-v2/checkpoint\n  method: get\n  operationId: evidenceCheckpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/evidence/keys\n  method: post\n  operationId: registerSignerKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/evidence/keys\n  method: get\n  operationId: getSignerKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/riskrouter-eu/agentic-access/riskrouter-eu-agentic-access.yml
summary_line: 22 operations · 7 acting
tags:
- Company
- Tamper-evident
- Compliance
- Finance
- Artificial Intelligence
---
