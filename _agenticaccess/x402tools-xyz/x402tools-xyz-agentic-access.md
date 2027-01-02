---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 2
api_specs:
- filename: x402tools-xyz-dns-lookup-api-openapi.yml
  format: yaml
  label: x402tools DNS Lookup API
  slug: x402tools-xyz-dns-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402tools-xyz/openapi/x402tools-xyz-dns-lookup-api-openapi.yml
- filename: x402tools-xyz-docparse-api-openapi.yml
  format: yaml
  label: x402tools Doc Parse API
  slug: x402tools-xyz-docparse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402tools-xyz/openapi/x402tools-xyz-docparse-api-openapi.yml
- filename: x402tools-xyz-guardex-api-openapi.yml
  format: yaml
  label: x402tools Guardex API
  slug: x402tools-xyz-guardex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402tools-xyz/openapi/x402tools-xyz-guardex-api-openapi.yml
- filename: x402tools-xyz-mailcheck-api-openapi.yml
  format: yaml
  label: x402tools Mailcheck API
  slug: x402tools-xyz-mailcheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402tools-xyz/openapi/x402tools-xyz-mailcheck-api-openapi.yml
- filename: x402tools-xyz-qr-code-generator-api-openapi.yml
  format: yaml
  label: x402tools QR Code Generator API
  slug: x402tools-xyz-qr-code-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402tools-xyz/openapi/x402tools-xyz-qr-code-generator-api-openapi.yml
- filename: x402tools-xyz-rendex-api-openapi.yml
  format: yaml
  label: x402tools Rendex API
  slug: x402tools-xyz-rendex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402tools-xyz/openapi/x402tools-xyz-rendex-api-openapi.yml
- filename: x402tools-xyz-screenshot-capture-api-openapi.yml
  format: yaml
  label: x402tools Screenshot Capture API
  slug: x402tools-xyz-screenshot-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402tools-xyz/openapi/x402tools-xyz-screenshot-capture-api-openapi.yml
- filename: x402tools-xyz-visionex-api-openapi.yml
  format: yaml
  label: x402tools Visionex API
  slug: x402tools-xyz-visionex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402tools-xyz/openapi/x402tools-xyz-visionex-api-openapi.yml
consequence_counts:
  read: 2
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: x402tools Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'x402tools exposes 9 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: x402tools
provider_slug: x402tools-xyz
slug: x402tools-xyz-agentic-access
source_filename: x402tools-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/x402tools-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 7\n    connected: 2\n  by_consequence:\n    write: 7\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/generate\n  method: post\n  operationId: generateQrCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generate/styled\n  method: post\n  operationId: generateStyledQrCode\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capture\n  method: post\n  operationId: captureScreenshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lookup\n  method: get\n  operationId: dnsLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parse\n  method: post\n  operationId: parseDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /screen\n  method: post\n  operationId: screenPromptInjection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate\n  method: post\n  operationId: validateEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/render\n  method: post\n  operationId: renderPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/extract\n  method: post\n  operationId: extractTextOcr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/x402tools-xyz/agentic-access/x402tools-xyz-agentic-access.yml
summary_line: 9 operations · 7 acting
tags:
- Artificial Intelligence
- Payments
- Microservices
- Blockchain
- Utilities
---
