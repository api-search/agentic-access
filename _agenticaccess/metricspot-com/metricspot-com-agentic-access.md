---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 7
api_specs:
- filename: metricspot-com-audits-api-openapi.yml
  format: yaml
  label: MetricSpot Audits API
  slug: metricspot-com-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metricspot-com/openapi/metricspot-com-audits-api-openapi.yml
- filename: metricspot-com-pdfs-api-openapi.yml
  format: yaml
  label: MetricSpot Pdfs API
  slug: metricspot-com-pdfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metricspot-com/openapi/metricspot-com-pdfs-api-openapi.yml
- filename: metricspot-com-public-api-openapi.yml
  format: yaml
  label: MetricSpot Public API
  slug: metricspot-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metricspot-com/openapi/metricspot-com-public-api-openapi.yml
consequence_counts:
  read: 7
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MetricSpot Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'MetricSpot exposes 12 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MetricSpot
provider_slug: metricspot-com
slug: metricspot-com-agentic-access
source_filename: metricspot-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/metricspot-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 5\n    connected: 7\n  by_consequence:\n    write: 5\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/audit\n  method: post\n  operationId: anonymousAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/audits\n  method: post\n  operationId: startAudit\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/audits\n  method: get\n  operationId: listAudits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audits/usage\n  method: get\n  operationId: getAuditUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audits/history\n  method: get\n  operationId: getAuditHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audits/reorder\n  method: patch\n  operationId: reorderAudits\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/audits/{id}\n  method: get\n  operationId: getAudit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audits/{id}\n  method: delete\n  operationId: deleteAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/audits/{id}/pdf\n  method: post\n  operationId: startPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/audits/{id}/report\n  method: get\n  operationId: previewReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pdfs/{id}\n  method: get\n  operationId: getPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pdfs/{id}/download\n  method: get\n  operationId: downloadPdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/metricspot-com/agentic-access/metricspot-com-agentic-access.yml
summary_line: 12 operations · 5 acting
tags:
- SEO
- AI‑readability
- Digital marketing agencies
- Freelancers
- In‑house teams
- Resellers
- Audit tool
---
