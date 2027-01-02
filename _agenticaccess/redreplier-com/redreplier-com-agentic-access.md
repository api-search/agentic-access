---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 9
api_specs:
- filename: redreplier-com-alerts-api-openapi.yml
  format: yaml
  label: RedReplier Alerts API
  slug: redreplier-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redreplier-com/openapi/redreplier-com-alerts-api-openapi.yml
- filename: redreplier-com-keywords-api-openapi.yml
  format: yaml
  label: RedReplier Keywords API
  slug: redreplier-com-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redreplier-com/openapi/redreplier-com-keywords-api-openapi.yml
- filename: redreplier-com-mentions-api-openapi.yml
  format: yaml
  label: RedReplier Mentions API
  slug: redreplier-com-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redreplier-com/openapi/redreplier-com-mentions-api-openapi.yml
- filename: redreplier-com-websites-api-openapi.yml
  format: yaml
  label: RedReplier Websites API
  slug: redreplier-com-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redreplier-com/openapi/redreplier-com-websites-api-openapi.yml
- filename: redreplier-com-workspaces-api-openapi.yml
  format: yaml
  label: RedReplier Workspaces API
  slug: redreplier-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redreplier-com/openapi/redreplier-com-workspaces-api-openapi.yml
consequence_counts:
  read: 9
  safety-critical: 2
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: RedReplier Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /keywords/{id}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /websites/{id}
operation_count: 22
overview: 'RedReplier exposes 22 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 11 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RedReplier
provider_slug: redreplier-com
slug: redreplier-com-agentic-access
source_filename: redreplier-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/redreplier-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 9\n    acting: 13\n  by_consequence:\n    read: 9\n    write: 11\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /websites\n  method: get\n  operationId: listWebsites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /websites\n\
  \  method: post\n  operationId: createWebsite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /websites/{id}\n  method: get\n  operationId: getWebsite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /websites/{id}\n  method: patch\n  operationId: updateWebsite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /websites/{id}\n  method: delete\n  operationId: deleteWebsite\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /websites/analyze-description\n  method: post\n  operationId: analyzeWebsiteDescription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /websites/{id}/keywords\n  method: post\n  operationId: addKeywords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /keywords/{id}\n  method: patch\n  operationId: editKeyword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keywords/{id}\n  method: delete\n  operationId: deleteKeyword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keywords/{id}/disable\n  method: post\n  operationId: disableKeyword\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /keywords/{id}/enable\n  method: post\n  operationId: enableKeyword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keywords/activate-pending\n  method: post\n  operationId: activatePendingKeywords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keywords/activate-pending/preview\n  method: get\n  operationId: previewActivatePendingKeywords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /keywords/billing-preview\n  method: get\n  operationId: previewKeywordBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keywords/change-usage\n  method: get\n  operationId: getKeywordChangeUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mentions\n  method: get\n  operationId: listMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mentions/count\n  method: get\n  operationId: countMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mentions/{id}/status\n  method: patch\n  operationId:\
  \ updateMentionStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mentions/{id}/explain\n  method: post\n  operationId: explainMention\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alert-settings\n  method: get\n  operationId: getAlertSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alert-settings\n  method: put\n  operationId: updateAlertSettings\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/redreplier-com/agentic-access/redreplier-com-agentic-access.yml
summary_line: 22 operations · 13 acting · 2 human-in-the-loop
tags:
- Reddit
- Lead Generation
- Artificial Intelligence
- Marketing
- Sales
---
