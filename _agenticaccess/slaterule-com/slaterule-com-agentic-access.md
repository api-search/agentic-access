---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 19
api_specs:
- filename: slaterule-com-openapi.yml
  format: yaml
  label: SlateRule Public API
  slug: slaterule-com
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-openapi.yml
- filename: slaterule-com-verisbom-openapi.yml
  format: yaml
  label: VeriSBOM Public API
  slug: slaterule-com-verisbom
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-verisbom-openapi.yml
- filename: slaterule-com-dmarcpulse-openapi.yml
  format: yaml
  label: DMARCPulse Public API
  slug: slaterule-com-dmarcpulse
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-dmarcpulse-openapi.yml
- filename: slaterule-com-eaapulse-openapi.yml
  format: yaml
  label: EAAPulse Public API
  slug: slaterule-com-eaapulse
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-eaapulse-openapi.yml
- filename: slaterule-com-scriptvouch-openapi.yml
  format: yaml
  label: ScriptVouch Public API
  slug: slaterule-com-scriptvouch
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-scriptvouch-openapi.yml
- filename: slaterule-com-signetroom-openapi.yml
  format: yaml
  label: SignetRoom Public API
  slug: slaterule-com-signetroom
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-signetroom-openapi.yml
- filename: slaterule-com-breachrate-openapi.yml
  format: yaml
  label: BreachRate Public API
  slug: slaterule-com-breachrate
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slaterule-com/openapi/slaterule-com-breachrate-openapi.yml
consequence_counts:
  physical: 1
  read: 19
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SlateRule Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/scan
operation_count: 25
overview: 'SlateRule exposes 25 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SlateRule
provider_slug: slaterule-com
slug: slaterule-com-agentic-access
source_filename: slaterule-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/slaterule-com-breachrate-openapi.yml, openapi/slaterule-com-dmarcpulse-openapi.yml,\n  openapi/slaterule-com-eaapulse-openapi.yml, openapi/slaterule-com-openapi.yml, openapi/slaterule-com-scriptvouch-openapi.yml,\n  openapi/slaterule-com-signetroom-openapi.yml, openapi/slaterule-com-verisbom-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    acting: 6\n    connected: 19\n  by_consequence:\n    write: 5\n    read: 19\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/scan\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/compare\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{domain}.svg\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/live-audit\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/compare\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{domain}.svg\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scan\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{domain}.svg\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/suite-check\n  method: get\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/suite-check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stack-audit\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agency-audit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /badge/{domain}.svg\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scan\n  method: post\n  operationId: scanPaymentPage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/check\n  method: get\n  operationId: checkPaymentPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/diff\n  method: get\n  operationId: diffScriptInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{domain}.svg\n  method: get\n\
  \  operationId: getComplianceBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{domain}.svg\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analyze\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/passes/{slug}/export\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{slug}.svg\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/slaterule-com/agentic-access/slaterule-com-agentic-access.yml
summary_line: 25 operations · 6 acting
tags:
- Company
- Security
- Compliance
- Web Trust
- Security Ratings
- SBOM
- DMARC
- Accessibility
- PCI DSS
- Trust Center
- MCP
---
