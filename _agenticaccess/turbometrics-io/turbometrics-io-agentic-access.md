---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 17
api_specs:
- filename: turbometrics-io-account-api-openapi.yml
  format: yaml
  label: Turbometrics Account API
  slug: turbometrics-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-account-api-openapi.yml
- filename: turbometrics-io-alerts-api-openapi.yml
  format: yaml
  label: Turbometrics Alerts API
  slug: turbometrics-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-alerts-api-openapi.yml
- filename: turbometrics-io-changes-api-openapi.yml
  format: yaml
  label: Turbometrics Changes API
  slug: turbometrics-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-changes-api-openapi.yml
- filename: turbometrics-io-domains-api-openapi.yml
  format: yaml
  label: Turbometrics Domains API
  slug: turbometrics-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-domains-api-openapi.yml
- filename: turbometrics-io-live-data-rum-api-openapi.yml
  format: yaml
  label: Turbometrics Live data (RUM) API
  slug: turbometrics-io-live-data-rum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-live-data-rum-api-openapi.yml
- filename: turbometrics-io-scans-api-openapi.yml
  format: yaml
  label: Turbometrics Scans API
  slug: turbometrics-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-scans-api-openapi.yml
consequence_counts:
  read: 17
  safety-critical: 2
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Turbometrics Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /scans/{id}/keep/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /scans/{id}/share/disable
operation_count: 25
overview: 'Turbometrics exposes 25 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 6 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Turbometrics
provider_slug: turbometrics-io
slug: turbometrics-io-agentic-access
source_filename: turbometrics-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/turbometrics-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 17\n    acting: 8\n  by_consequence:\n    read: 17\n    write: 6\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /me\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token-info\n  method: get\n  operationId: getTokenInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans\n  method: get\n\
  \  operationId: listScans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans\n  method: post\n  operationId: createScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scans/{id}\n  method: get\n  operationId: getScan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scans/{id}/share/enable\n  method: post\n  operationId: enableScanShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scans/{id}/share/disable\n  method: post\n  operationId: disableScanShare\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /scans/{id}/keep/enable\n  method: post\n  operationId: enableScanKeep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scans/{id}/keep/disable\n  method: post\n  operationId: disableScanKeep\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{id}/history\n  method: get\n  operationId: getDomainHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts\n  method: get\n  operationId: listAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/{id}\n  method: get\n  operationId: getAlert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts/mark-read\n  method: post\n  operationId: markAlertsRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rum/sites\n  method: get\n  operationId: listRumSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rum/sites/{id}\n  method: get\n  operationId: getRumSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rum/sites/{id}/summary\n  method: get\n  operationId: getRumSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rum/sites/{id}/history\n  method: get\n  operationId: getRumHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rum/sites/{id}/pages\n  method: get\n  operationId: getRumPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rum/sites/{id}/breakdown\n  method: get\n  operationId: getRumBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rum/sites/{id}/alerts\n  method: get\n  operationId: listRumAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  operationId:\
  \ listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: post\n  operationId: reportChanges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inventory\n  method: post\n  operationId: reportInventory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attributions\n  method: get\n  operationId: listAttributions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/turbometrics-io/agentic-access/turbometrics-io-agentic-access.yml
summary_line: 25 operations · 8 acting · 2 human-in-the-loop
tags:
- Company
- Performance
- Monitoring
- GDPR
- Analytics
---
