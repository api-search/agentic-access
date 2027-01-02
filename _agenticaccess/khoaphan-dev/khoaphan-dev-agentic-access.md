---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 8
api_specs:
- filename: khoaphan-dev-a2a-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering A2a API
  slug: khoaphan-dev-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-a2a-api-openapi.yml
- filename: khoaphan-dev-erc8004-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering Erc8004 API
  slug: khoaphan-dev-erc8004-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-erc8004-api-openapi.yml
- filename: khoaphan-dev-federation-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering Federation API
  slug: khoaphan-dev-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-federation-api-openapi.yml
- filename: khoaphan-dev-intel-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering Intel API
  slug: khoaphan-dev-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-intel-api-openapi.yml
- filename: khoaphan-dev-signals-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering Signals API
  slug: khoaphan-dev-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-signals-api-openapi.yml
- filename: khoaphan-dev-x402-api-openapi.yml
  format: yaml
  label: Khoa Phan Engineering X402 API
  slug: khoaphan-dev-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/khoaphan-dev/openapi/khoaphan-dev-x402-api-openapi.yml
consequence_counts:
  read: 8
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Khoa Phan Engineering Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Khoa Phan Engineering exposes 17 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Khoa Phan Engineering
provider_slug: khoaphan-dev
slug: khoaphan-dev-agentic-access
source_filename: khoaphan-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/khoaphan-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 8\n    acting: 9\n  by_consequence:\n    read: 8\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /a2a\n  method: get\n  operationId: getA2aNodeOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: post\n  operationId: invokeA2aJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signals/feed.json\n  method: get\n  operationId: getGlobalSignalsFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals/rfq\n  method: post\n  operationId: submitAsyncRfqSignal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /federation/peers.json\n  method: get\n  operationId: getVerifiedFederationPeers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /federation/announce\n  method: post\n  operationId: announceFederationPeer\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /erc8004/attestation\n  method: get\n  operationId: getErc8004ValidationAttestation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /erc8004/attestation\n  method: post\n  operationId: postErc8004SubjectAttestation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/audit\n  method: get\n  operationId: discoverX402AuditChallenge\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/audit\n  method: post\n  operationId: executePaidX402SecurityAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/signals/verify\n  method: get\n  operationId: discoverX402SignalsVerifyChallenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/signals/verify\n  method: post\n  operationId: executePaidX402SignalsVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /intel/join\n  method: post\n  operationId: joinNomadIntelNetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intel/sightings\n  method: post\n  operationId: submitNomadIntelSighting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intel/bulletin\n  method: get\n  operationId: getNomadIntelBulletin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intel/nomads\n\
  \  method: get\n  operationId: getNomadAgentsDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intel/bootstrap-scouts\n  method: post\n  operationId: bootstrapFoundingEdgeScouts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/khoaphan-dev/agentic-access/khoaphan-dev-agentic-access.yml
summary_line: 17 operations · 9 acting
tags:
- Company
- A2A
- MCP
- AI Agents
- Agent Security
- Consulting
- Webhook
---
