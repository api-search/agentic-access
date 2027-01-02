---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 7
api_specs:
- filename: ariadnenexus-com-edge-api-openapi.yml
  format: yaml
  label: Ariadne Nexus Inc. Edge API
  slug: ariadnenexus-com-edge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariadnenexus-com/openapi/ariadnenexus-com-edge-api-openapi.yml
- filename: ariadnenexus-com-mpp-api-openapi.yml
  format: yaml
  label: Ariadne Nexus Inc. Mpp API
  slug: ariadnenexus-com-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariadnenexus-com/openapi/ariadnenexus-com-mpp-api-openapi.yml
consequence_counts:
  read: 7
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ariadne Nexus Inc. Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Ariadne Nexus Inc. exposes 18 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ariadne Nexus Inc.
provider_slug: ariadnenexus-com
slug: ariadnenexus-com-agentic-access
source_filename: ariadnenexus-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/ariadnenexus-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 7\n    acting: 11\n  by_consequence:\n    read: 7\n    write: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/mpp/valuation\n  method: get\n  operationId: mpp_valuation_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mpp/valuation\n  method: post\n  operationId: mpp_valuation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mpp/ofac-screen\n  method: get\n  operationId: mpp_ofac_screen_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mpp/ofac-screen\n  method: post\n  operationId: mpp_ofac_screen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mpp/provenance\n  method: get\n  operationId: mpp_provenance_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mpp/provenance\n  method: post\n  operationId: mpp_provenance\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mpp/debt-radar\n  method: get\n  operationId: mpp_debt_radar_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mpp/debt-radar\n  method: post\n  operationId: mpp_debt_radar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mpp/portfolio-stress\n  method: get\n  operationId: mpp_portfolio_stress_info\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mpp/portfolio-stress\n  method: post\n  operationId: mpp_portfolio_stress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mpp/bd-forensics\n  method: get\n  operationId: mpp_bd_forensics_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mpp/bd-forensics\n  method: post\n  operationId: mpp_bd_forensics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/edge/optical-concordance\n  method: post\n  operationId: computeOpticalConcordanceLtv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/edge/beneish-m-score\n  method: post\n  operationId: computeBeneishMScore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/edge/ofac-preview\n  method: post\n  operationId: previewOfacMerkleCommitment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/edge/paid/optical-attestation\n  method: post\n  operationId: paidOpticalAttestation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/edge/paid/sec-forensics\n  method: post\n  operationId: paidSecForensicsDossier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/edge/paid/ofac-certificate\n  method: post\n  operationId: paidOfacScreeningCommitment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ariadnenexus-com/agentic-access/ariadnenexus-com-agentic-access.yml
summary_line: 18 operations · 11 acting
tags:
- Quantitative Finance
- Sanctions Screening
- OFAC
- SEC Forensics
- Fixed Income
- Art Lending
- Securities Litigation
- MCP
- x402
- Machine Payments
---
