---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 12
api_specs:
- filename: x402-agent-pay-com-agentpay-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Agentpay API
  slug: x402-agent-pay-com-agentpay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-agentpay-api-openapi.yml
- filename: x402-agent-pay-com-discovery-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Discovery API
  slug: x402-agent-pay-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-discovery-api-openapi.yml
- filename: x402-agent-pay-com-escrow-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Escrow API
  slug: x402-agent-pay-com-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-escrow-api-openapi.yml
- filename: x402-agent-pay-com-facilitator-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Facilitator API
  slug: x402-agent-pay-com-facilitator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-facilitator-api-openapi.yml
- filename: x402-agent-pay-com-partner-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Partner API
  slug: x402-agent-pay-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-partner-api-openapi.yml
- filename: x402-agent-pay-com-registration-api-openapi.yml
  format: yaml
  label: x402 Agent Pay Registration API
  slug: x402-agent-pay-com-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-registration-api-openapi.yml
- filename: x402-agent-pay-com-system-api-openapi.yml
  format: yaml
  label: x402 Agent Pay System API
  slug: x402-agent-pay-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-system-api-openapi.yml
- filename: x402-agent-pay-com-x402-core-api-openapi.yml
  format: yaml
  label: x402 Agent Pay x402 Core API
  slug: x402-agent-pay-com-x402-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-agent-pay-com/openapi/x402-agent-pay-com-x402-core-api-openapi.yml
consequence_counts:
  physical: 4
  read: 12
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: x402 Agent Pay Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /pay
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/settle
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/verify
operation_count: 23
overview: 'x402 Agent Pay exposes 23 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 7 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: x402 Agent Pay
provider_slug: x402-agent-pay-com
slug: x402-agent-pay-com-agentic-access
source_filename: x402-agent-pay-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/x402-agent-pay-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 11\n    connected: 12\n  by_consequence:\n    physical: 4\n    write: 7\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /x402/verify\n  method: post\n  operationId: verifyPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/settle\n  method: post\n  operationId:\
  \ settlePayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pay\n  method: post\n  operationId: submitPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /escrow\n  method: post\n  operationId: createEscrow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /release\n  method: post\n  operationId: releaseEscrow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refund\n  method: post\n  operationId: refundEscrow\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status/{payment_id}\n  method: get\n  operationId: getPaymentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/agentpay/register\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner/register\n  method: post\n  operationId: registerPartner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner/balance\n  method: get\n  operationId: getPartnerBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/partner/claim\n\
  \  method: post\n  operationId: claimEarnings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner/endpoints\n  method: get\n  operationId: listEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/partner/endpoints\n  method: post\n  operationId: createEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner/analytics\n  method: get\n  operationId: getAnalytics\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agentpay/ecosystem\n  method: get\n  operationId: getEcosystem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/info\n  method: get\n  operationId: getProtocolInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n\
  \  method: get\n  operationId: x402Discovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilitator/handshake\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilitator/mcp\n  method: post\n  operationId: facilitatorMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/mcp.json\n  method: get\n  operationId: wellKnownMcpDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agentpay/seller/{wallet}\n\
  \  method: get\n  operationId: get_seller_delivery_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/x402-agent-pay-com/agentic-access/x402-agent-pay-com-agentic-access.yml
summary_line: 23 operations · 11 acting
tags:
- Payments
- Artificial Intelligence
- Agents
- Fintech
- Cryptocurrency
---
