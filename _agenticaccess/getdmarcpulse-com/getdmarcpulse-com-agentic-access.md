---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: getdmarcpulse-com-badge-api-openapi.yml
  format: yaml
  label: DMARCPulse Badge API
  slug: getdmarcpulse-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-badge-api-openapi.yml
- filename: getdmarcpulse-com-check-api-openapi.yml
  format: yaml
  label: DMARCPulse Check API
  slug: getdmarcpulse-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-check-api-openapi.yml
- filename: getdmarcpulse-com-compare-api-openapi.yml
  format: yaml
  label: DMARCPulse Compare API
  slug: getdmarcpulse-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-compare-api-openapi.yml
- filename: getdmarcpulse-com-live-audit-api-openapi.yml
  format: yaml
  label: DMARCPulse Live Audit API
  slug: getdmarcpulse-com-live-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-live-audit-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DMARCPulse Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'DMARCPulse exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DMARCPulse
provider_slug: getdmarcpulse-com
slug: getdmarcpulse-com-agentic-access
source_filename: getdmarcpulse-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/getdmarcpulse-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/check\n  method: get\n  operationId: checkDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/live-audit\n  method: get\n  operationId: liveAuditDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/compare\n  method: get\n  operationId: compareDomains\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{domain}.svg\n  method: get\n  operationId: getDomainBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getdmarcpulse-com/agentic-access/getdmarcpulse-com-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- DMARC
- SPF
- DKIM
- BIMI
- Email Security
- DNS
- Email Authentication
---
