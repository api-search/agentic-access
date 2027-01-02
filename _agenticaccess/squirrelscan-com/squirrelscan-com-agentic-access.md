---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 13
api_specs:
- filename: squirrelscan-com-audits-api-openapi.yml
  format: yaml
  label: squirrelscan Audits API
  slug: squirrelscan-com-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-audits-api-openapi.yml
- filename: squirrelscan-com-credits-api-openapi.yml
  format: yaml
  label: squirrelscan Credits API
  slug: squirrelscan-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-credits-api-openapi.yml
- filename: squirrelscan-com-organizations-api-openapi.yml
  format: yaml
  label: squirrelscan Organizations API
  slug: squirrelscan-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-organizations-api-openapi.yml
- filename: squirrelscan-com-reports-api-openapi.yml
  format: yaml
  label: squirrelscan Reports API
  slug: squirrelscan-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-reports-api-openapi.yml
- filename: squirrelscan-com-rules-api-openapi.yml
  format: yaml
  label: squirrelscan Rules API
  slug: squirrelscan-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-rules-api-openapi.yml
consequence_counts:
  read: 13
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: squirrelscan Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'squirrelscan exposes 19 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: squirrelscan
provider_slug: squirrelscan-com
slug: squirrelscan-com-agentic-access
source_filename: squirrelscan-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/squirrelscan-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    acting: 6\n    connected: 13\n  by_consequence:\n    write: 6\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/agent-runs\n  method: post\n  operationId: createAuditRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-runs\n  method: get\n  operationId: listAuditRuns\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-runs/{id}\n  method: get\n  operationId: getAuditRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-runs/{id}/report\n  method: get\n  operationId: getAuditRunReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/websites/{websiteId}/audits/compare\n  method: get\n  operationId: compareWebsiteAudits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports\n  method: post\n  operationId: publishReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reports\n  method: get\n  operationId: listReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{id}\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{id}\n  method: patch\n  operationId: updateReportVisibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reports/{id}\n  method: delete\n  operationId: deleteReport\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reports/{id}/entities\n  method: get\n  operationId: getReportEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{id}/pages\n  method: get\n  operationId: getReportPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{id}/entities/{key}\n  method: get\n  operationId: getReportEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rules\n  method: get\n  operationId: listRules\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{id}\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{id}/logo\n  method: get\n  operationId: getOrganizationLogo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{id}/logo\n  method: post\n  operationId: uploadOrganizationLogo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{id}/logo\n  method: delete\n  operationId: deleteOrganizationLogo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/squirrelscan-com/agentic-access/squirrelscan-com-agentic-access.yml
summary_line: 19 operations · 6 acting
tags:
- Company
- QA
- SEO
- Performance
- Security
- Accessibility
---
