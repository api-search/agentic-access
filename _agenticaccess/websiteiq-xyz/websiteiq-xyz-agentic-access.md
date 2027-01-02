---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 8
api_specs:
- filename: websiteiq-xyz-checks-api-openapi.yml
  format: yaml
  label: WebsiteIQ Checks API
  slug: websiteiq-xyz-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-checks-api-openapi.yml
- filename: websiteiq-xyz-contact-api-openapi.yml
  format: yaml
  label: WebsiteIQ Contact API
  slug: websiteiq-xyz-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-contact-api-openapi.yml
- filename: websiteiq-xyz-estimate-api-openapi.yml
  format: yaml
  label: WebsiteIQ Estimate API
  slug: websiteiq-xyz-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-estimate-api-openapi.yml
- filename: websiteiq-xyz-health-api-openapi.yml
  format: yaml
  label: WebsiteIQ Health API
  slug: websiteiq-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-health-api-openapi.yml
- filename: websiteiq-xyz-intake-api-openapi.yml
  format: yaml
  label: WebsiteIQ Intake API
  slug: websiteiq-xyz-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-intake-api-openapi.yml
- filename: websiteiq-xyz-paid-audits-api-openapi.yml
  format: yaml
  label: WebsiteIQ Paid Audits API
  slug: websiteiq-xyz-paid-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-paid-audits-api-openapi.yml
- filename: websiteiq-xyz-report-api-openapi.yml
  format: yaml
  label: WebsiteIQ Report API
  slug: websiteiq-xyz-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-report-api-openapi.yml
- filename: websiteiq-xyz-stats-api-openapi.yml
  format: yaml
  label: WebsiteIQ Stats API
  slug: websiteiq-xyz-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-stats-api-openapi.yml
- filename: websiteiq-xyz-status-api-openapi.yml
  format: yaml
  label: WebsiteIQ Status API
  slug: websiteiq-xyz-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-status-api-openapi.yml
- filename: websiteiq-xyz-websiteiq-audit-api-api-openapi.yml
  format: yaml
  label: WebsiteIQ WebsiteIQ Audit API
  slug: websiteiq-xyz-websiteiq-audit-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-websiteiq-audit-api-api-openapi.yml
- filename: websiteiq-xyz-x402-api-openapi.yml
  format: yaml
  label: WebsiteIQ X402 API
  slug: websiteiq-xyz-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-x402-api-openapi.yml
consequence_counts:
  read: 8
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WebsiteIQ Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'WebsiteIQ exposes 13 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WebsiteIQ
provider_slug: websiteiq-xyz
slug: websiteiq-xyz-agentic-access
source_filename: websiteiq-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/websiteiq-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 8\n    acting: 5\n  by_consequence:\n    read: 8\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api\n  method: get\n  operationId: startCanonicalX402Audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId:\
  \ getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checks/catalog\n  method: get\n  operationId: listChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/status\n  method: get\n  operationId: getX402Status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/estimate\n  method: post\n  operationId: estimateAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/paid-audits/{quoteId}\n  method: post\n  operationId: startPaidAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/paid-audits\n  method: post\n  operationId: startPaidAuditStable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intake\n  method: post\n  operationId: startAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/contact\n  method: post\n  operationId: submitContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/status/{id}\n  method: get\n  operationId: getAuditStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status/{id}\n  method: delete\n  operationId: deleteAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/report/{id}\n  method: get\n  operationId: getAuditReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/websiteiq-xyz/agentic-access/websiteiq-xyz-agentic-access.yml
summary_line: 13 operations · 5 acting
tags:
- Company
- SEO
- Auditing
- Technical
- Machine-Discovery
---
