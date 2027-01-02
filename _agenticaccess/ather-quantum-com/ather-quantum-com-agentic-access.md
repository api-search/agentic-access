---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 25
api_specs:
- filename: ather-quantum-com-adoption-api-openapi.yml
  format: yaml
  label: Quantum Aether Adoption API
  slug: ather-quantum-com-adoption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-adoption-api-openapi.yml
- filename: ather-quantum-com-agent-api-openapi.yml
  format: yaml
  label: Quantum Aether Agent API
  slug: ather-quantum-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-agent-api-openapi.yml
- filename: ather-quantum-com-attestation-api-openapi.yml
  format: yaml
  label: Quantum Aether Attestation API
  slug: ather-quantum-com-attestation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-attestation-api-openapi.yml
- filename: ather-quantum-com-badge-api-openapi.yml
  format: yaml
  label: Quantum Aether Badge API
  slug: ather-quantum-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-badge-api-openapi.yml
- filename: ather-quantum-com-crypto-api-openapi.yml
  format: yaml
  label: Quantum Aether Crypto API
  slug: ather-quantum-com-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-crypto-api-openapi.yml
- filename: ather-quantum-com-crypto-check-api-openapi.yml
  format: yaml
  label: Quantum Aether Crypto Check API
  slug: ather-quantum-com-crypto-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-crypto-check-api-openapi.yml
- filename: ather-quantum-com-mcp-api-openapi.yml
  format: yaml
  label: Quantum Aether MCP API
  slug: ather-quantum-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-mcp-api-openapi.yml
- filename: ather-quantum-com-mcp-index-api-openapi.yml
  format: yaml
  label: Quantum Aether Mcp Index API
  slug: ather-quantum-com-mcp-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-mcp-index-api-openapi.yml
- filename: ather-quantum-com-orders-api-openapi.yml
  format: yaml
  label: Quantum Aether Orders API
  slug: ather-quantum-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-orders-api-openapi.yml
- filename: ather-quantum-com-quantum-scan-api-openapi.yml
  format: yaml
  label: Quantum Aether Quantum Scan API
  slug: ather-quantum-com-quantum-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-quantum-scan-api-openapi.yml
- filename: ather-quantum-com-receipts-api-openapi.yml
  format: yaml
  label: Quantum Aether Receipts API
  slug: ather-quantum-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-receipts-api-openapi.yml
- filename: ather-quantum-com-scan-api-openapi.yml
  format: yaml
  label: Quantum Aether Scan API
  slug: ather-quantum-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-scan-api-openapi.yml
- filename: ather-quantum-com-well-known-api-openapi.yml
  format: yaml
  label: Quantum Aether .well Known API
  slug: ather-quantum-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-well-known-api-openapi.yml
- filename: ather-quantum-com-x402-api-openapi.yml
  format: yaml
  label: Quantum Aether X402 API
  slug: ather-quantum-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-x402-api-openapi.yml
consequence_counts:
  physical: 3
  read: 25
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Quantum Aether Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/crypto/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/crypto/orders/{order_id}/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders
operation_count: 35
overview: 'Quantum Aether exposes 35 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 7 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Quantum Aether
provider_slug: ather-quantum-com
slug: ather-quantum-com-agentic-access
source_filename: ather-quantum-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/ather-quantum-com-scanner-openapi.yml, openapi/ather-quantum-com-x402-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    acting: 10\n    connected: 25\n  by_consequence:\n    write: 7\n    physical: 3\n    read: 25\n  human_in_the_loop_required: 0\noperations:\n- path: /api/scan\n  method: post\n  operationId: scanPublicTls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quantum-scan\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{order_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crypto/orders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/report/{scan_id}\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crypto/orders/{order_id}/verify\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /badge/{domain}.svg\n  method: get\n  operationId: getBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/scan/{scan_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/adoption/stats\n  method: get\n  operationId: getAdoptionStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/badge/{domain}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-service.json\n  method: get\n  operationId: discoverQuantumAether\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/methodology\n  method: get\n  operationId: getTlsMethodology\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/example\n  method: get\n  operationId: getArchivedTlsExample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/crypto-check\n  method: get\n  operationId: checkCryptoQuantum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callQuantumAetherMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/scan\n  method: post\n  operationId: scanTlsSignedReceipt\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/receipts/{jti}\n  method: get\n  operationId: getSignedReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/attestation\n  method: get\n  operationId: getTlsAttestation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/attestation/sample\n  method: get\n  operationId: getTlsAttestationSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/attestation/sample.pdf\n  method: get\n  operationId: getTlsAttestationSamplePdf\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/attestation/{att_id}.pdf\n  method: get\n  operationId: downloadTlsAttestationPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/affiliate/register\n  method: post\n  operationId: registerAgentAffiliate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/jwks.json\n  method: get\n  operationId: getJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/qa-receipt-configuration\n\
  \  method: get\n  operationId: getReceiptConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: get\n  operationId: getApiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agents.json\n  method: get\n  operationId: getAgentsJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/sector/banks-europe\n  method: get\n  operationId: x402SectorBanksEurope\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/attestation\n  method: get\n  operationId: x402TlsAttestation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp-index\n  method: get\n  operationId: getMcpIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/scan\n  method: post\n  operationId: freeScanTls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/x402/batch-scan\n  method: post\n  operationId: x402BatchScan\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/x402/cbom\n  method: get\n  operationId: x402LiveCbom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/x402/scan\n  method: get\n  operationId: x402LiveScan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ather-quantum-com/agentic-access/ather-quantum-com-agentic-access.yml
summary_line: 35 operations · 10 acting
tags:
- Company
- Post-Quantum Cryptography
- TLS
- Security
- Scanning
- MCP
- x402
- A2A
- Compliance
---
