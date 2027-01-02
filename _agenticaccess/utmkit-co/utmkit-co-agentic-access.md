---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 10
api_specs:
- filename: utmkit-co-analytics-api-openapi.yml
  format: yaml
  label: UTMKit Analytics API
  slug: utmkit-co-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-analytics-api-openapi.yml
- filename: utmkit-co-campaigns-api-openapi.yml
  format: yaml
  label: UTMKit Campaigns API
  slug: utmkit-co-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-campaigns-api-openapi.yml
- filename: utmkit-co-conversions-api-openapi.yml
  format: yaml
  label: UTMKit Conversions API
  slug: utmkit-co-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-conversions-api-openapi.yml
- filename: utmkit-co-links-api-openapi.yml
  format: yaml
  label: UTMKit Links API
  slug: utmkit-co-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-links-api-openapi.yml
- filename: utmkit-co-reports-api-openapi.yml
  format: yaml
  label: UTMKit Reports API
  slug: utmkit-co-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-reports-api-openapi.yml
- filename: utmkit-co-rules-api-openapi.yml
  format: yaml
  label: UTMKit Rules API
  slug: utmkit-co-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-rules-api-openapi.yml
- filename: utmkit-co-tags-api-openapi.yml
  format: yaml
  label: UTMKit Tags API
  slug: utmkit-co-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-tags-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: UTMKit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/report-links/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/links/{id}
operation_count: 25
overview: 'UTMKit exposes 25 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 13 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: UTMKit
provider_slug: utmkit-co
slug: utmkit-co-agentic-access
source_filename: utmkit-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/utmkit-co-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 10\n    acting: 15\n  by_consequence:\n    read: 10\n    write: 13\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/analytics/report\n  method: get\n  operationId: UtmBuilderWeb.API.V1.AnalyticsController.report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns\n  method: get\n  operationId: UtmBuilderWeb.API.V1.CampaignController.index\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns\n  method: post\n  operationId: UtmBuilderWeb.API.V1.CampaignController.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{id}\n  method: delete\n  operationId: UtmBuilderWeb.API.V1.CampaignController.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{id}\n  method: get\n  operationId: UtmBuilderWeb.API.V1.CampaignController.show\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{id}\n  method: patch\n  operationId: UtmBuilderWeb.API.V1.CampaignController.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversions\n  method: post\n  operationId: UtmBuilderWeb.API.V1.ConversionController.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/links\n  method: get\n  operationId: UtmBuilderWeb.API.V1.LinkController.index\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/links\n  method: post\n  operationId: UtmBuilderWeb.API.V1.LinkController.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/links/{id}\n  method: delete\n  operationId: UtmBuilderWeb.API.V1.LinkController.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/links/{id}\n  method: get\n  operationId: UtmBuilderWeb.API.V1.LinkController.show\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/links/{id}\n  method: patch\n  operationId: UtmBuilderWeb.API.V1.LinkController.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/report-links\n  method: get\n  operationId: UtmBuilderWeb.API.V1.ReportLinkController.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/report-links\n  method: post\n  operationId: UtmBuilderWeb.API.V1.ReportLinkController.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/report-links/{id}\n  method: delete\n  operationId: UtmBuilderWeb.API.V1.ReportLinkController.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/rules/convention\n  method: get\n  operationId: UtmBuilderWeb.API.V1.RulesController.convention\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rules/convention\n  method: put\n  operationId: UtmBuilderWeb.API.V1.RulesController.put_convention\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rules/dependencies\n  method: get\n  operationId: UtmBuilderWeb.API.V1.RulesController.dependencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rules/dependencies\n  method: post\n  operationId: UtmBuilderWeb.API.V1.RulesController.add_dependency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rules/dependencies/{id}\n  method: delete\n  operationId: UtmBuilderWeb.API.V1.RulesController.remove_dependency\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rules/values\n  method: get\n  operationId: UtmBuilderWeb.API.V1.RulesController.values\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rules/values\n  method: post\n  operationId: UtmBuilderWeb.API.V1.RulesController.approve_values\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rules/values/{id}\n  method: delete\n  operationId: UtmBuilderWeb.API.V1.RulesController.retire_value\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tags\n  method: get\n  operationId: UtmBuilderWeb.API.V1.TagController.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tags\n  method: post\n  operationId: UtmBuilderWeb.API.V1.TagController.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/utmkit-co/agentic-access/utmkit-co-agentic-access.yml
summary_line: 25 operations · 15 acting · 1 human-in-the-loop
tags:
- Company
- UTM
- URL Shorteners
- Artificial Intelligence
- Analytics
---
