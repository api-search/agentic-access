---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 25
api_specs:
- filename: neomorphic-io-protocol-doctor-api-openapi.yml
  format: yaml
  label: Neomorphic Protocol doctor API
  slug: neomorphic-io-protocol-doctor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomorphic-io/openapi/neomorphic-io-protocol-doctor-api-openapi.yml
- filename: neomorphic-io-public-records-api-openapi.yml
  format: yaml
  label: Neomorphic Public records API
  slug: neomorphic-io-public-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomorphic-io/openapi/neomorphic-io-public-records-api-openapi.yml
consequence_counts:
  read: 25
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Neomorphic Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Neomorphic exposes 26 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Neomorphic
provider_slug: neomorphic-io
slug: neomorphic-io-agentic-access
source_filename: neomorphic-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/neomorphic-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 25\n    acting: 1\n  by_consequence:\n    read: 25\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/organization\n  method: get\n  operationId: readPublishedOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/services\n  method: get\n  operationId: listPublishedServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/instruments\n  method: get\n  operationId: listPublishedInstruments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/registry\n  method: get\n  operationId: listPublicEvidenceRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify\n  method: get\n  operationId: describeLocalVerification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bounties.json\n  method: get\n  operationId: listPublicBounties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/receipts/{id}.json\n  method: get\n  operationId: readPublicLabReceipt\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trial-request.json\n  method: get\n  operationId: readPrivateTrialRequestSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/skills/index.json\n  method: get\n  operationId: readPublicSkillIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/maintained-operations.json\n  method: get\n  operationId: readMaintainedOperationsEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/labs/customer-retained-operations.json\n  method: get\n  operationId: readCustomerRetainedOperationsEntry\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/labs/funded-task-consumer.json\n  method: get\n  operationId: readFundedTaskConsumerEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/labs/caller-composition-delivery.json\n  method: get\n  operationId: readCallerCompositionDeliveryEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/labs/compatibility-envelope.json\n  method: get\n  operationId: readCompatibilityEnvelopeEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/labs/buyer-mandate.json\n  method: get\n  operationId: readBuyerMandateEntry\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/labs/contribution-reuse-consumer.json\n  method: get\n  operationId: readContributionReuseConsumerEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/labs/maintained-useful-delivery.json\n  method: get\n  operationId: readMaintainedUsefulDeliveryEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/labs/task-economics-delivery.json\n  method: get\n  operationId: readTaskEconomicsDeliveryEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/labs/task-distribution.json\n  method: get\n  operationId: readTaskDistributionEntry\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/labs/evidence-referral.json\n  method: get\n  operationId: readEvidenceReferralEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lab/doctor/\n  method: get\n  operationId: readProtocolDoctorPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lab/shims/x402-doctor.py\n  method: get\n  operationId: downloadProtocolDoctorShim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lab/v1/doctor\n  method: post\n  operationId: diagnoseProtocolSurface\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lab/v1/doctor/mcp.json\n  method: get\n  operationId: readProtocolDoctorMcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lab/badge.svg\n  method: get\n  operationId: readLabBadgeSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lab/telemetry/summary\n  method: get\n  operationId: readLabTelemetrySummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/neomorphic-io/agentic-access/neomorphic-io-agentic-access.yml
summary_line: 26 operations · 1 acting
tags:
- Agentic Commerce
- MCP
- A2A
- x402
- Payments
- Protocol Diagnostics
- Developer Tools
- AI Agents
---
