---
acting_count: 0
action_class_counts:
  connected: 23
api_specs:
- filename: scribe-mail-com-analytics-api-openapi.yml
  format: yaml
  label: Scribe Mail Analytics API
  slug: scribe-mail-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-analytics-api-openapi.yml
- filename: scribe-mail-com-anchors-api-openapi.yml
  format: yaml
  label: Scribe Mail Anchors API
  slug: scribe-mail-com-anchors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-anchors-api-openapi.yml
- filename: scribe-mail-com-billing-api-openapi.yml
  format: yaml
  label: Scribe Mail Billing API
  slug: scribe-mail-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-billing-api-openapi.yml
- filename: scribe-mail-com-campaigns-api-openapi.yml
  format: yaml
  label: Scribe Mail Campaigns API
  slug: scribe-mail-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-campaigns-api-openapi.yml
- filename: scribe-mail-com-integration-entities-api-openapi.yml
  format: yaml
  label: Scribe Mail Integration Entities API
  slug: scribe-mail-com-integration-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-integration-entities-api-openapi.yml
- filename: scribe-mail-com-signature-templates-api-openapi.yml
  format: yaml
  label: Scribe Mail Signature Templates API
  slug: scribe-mail-com-signature-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-signature-templates-api-openapi.yml
- filename: scribe-mail-com-smart-fields-api-openapi.yml
  format: yaml
  label: Scribe Mail Smart Fields API
  slug: scribe-mail-com-smart-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-smart-fields-api-openapi.yml
- filename: scribe-mail-com-teammates-api-openapi.yml
  format: yaml
  label: Scribe Mail Teammates API
  slug: scribe-mail-com-teammates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-teammates-api-openapi.yml
- filename: scribe-mail-com-workspace-api-openapi.yml
  format: yaml
  label: Scribe Mail Workspace API
  slug: scribe-mail-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribe-mail-com/openapi/scribe-mail-com-workspace-api-openapi.yml
consequence_counts:
  read: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Scribe Mail Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Scribe Mail exposes 23 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scribe Mail
provider_slug: scribe-mail-com
slug: scribe-mail-com-agentic-access
source_filename: scribe-mail-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scribe-mail-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 23\n  by_consequence:\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/analytics/campaigns\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/countries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/overview\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/signatures\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/teammates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/anchors/{anchor_uuid}/analytics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/anchors\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_uuid}/analytics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{uuid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integration_entities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integration_entities/{uuid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/invoices/{uuid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signature_templates/{signature_template_uuid}/installations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signature_templates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signature_templates/{uuid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart_fields\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/smart_fields/{uuid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscription\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teammates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teammates/{uuid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspace\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scribe-mail-com/agentic-access/scribe-mail-com-agentic-access.yml
summary_line: 23 operations
tags:
- Company
- Email Signature
- Software-as-a-Service
- Enterprise
- Artificial Intelligence
---
