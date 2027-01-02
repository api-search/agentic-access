---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: powderfi-com-accounts-api-openapi.yml
  format: yaml
  label: Powder /accounts API
  slug: powderfi-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-accounts-api-openapi.yml
- filename: powderfi-com-configure-webhook-api-openapi.yml
  format: yaml
  label: Powder /configure Webhook API
  slug: powderfi-com-configure-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-configure-webhook-api-openapi.yml
- filename: powderfi-com-file-uploads-api-openapi.yml
  format: yaml
  label: Powder /file Uploads API
  slug: powderfi-com-file-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-file-uploads-api-openapi.yml
- filename: powderfi-com-file-uploads-id-api-openapi.yml
  format: yaml
  label: Powder /file Uploads/{id} API
  slug: powderfi-com-file-uploads-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-file-uploads-id-api-openapi.yml
- filename: powderfi-com-file-uploads-id-data-api-openapi.yml
  format: yaml
  label: Powder /file Uploads/{id}/data API
  slug: powderfi-com-file-uploads-id-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-file-uploads-id-data-api-openapi.yml
consequence_counts:
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Powder Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Powder exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Powder
provider_slug: powderfi-com
slug: powderfi-com-agentic-access
source_filename: powderfi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/powderfi-com-powder-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 3\n    acting: 2\n  by_consequence:\n    read: 3\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1.0/public/accounts/\n  method: get\n  operationId: get_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1.0/public/configure_webhook/\n  method: post\n  operationId: file_uploads_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1.0/public/file_uploads/\n  method: post\n  operationId: file_uploads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1.0/public/file_uploads/{id}\n  method: get\n  operationId: file_uploads_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1.0/public/file_uploads/{id}/data\n  method: get\n  operationId: file_uploads_data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/powderfi-com/agentic-access/powderfi-com-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Company
- Document AI
- Data Extraction
- Wealth Management
- Financial Services
- Fintech
- Compliance
- Artificial Intelligence
---
