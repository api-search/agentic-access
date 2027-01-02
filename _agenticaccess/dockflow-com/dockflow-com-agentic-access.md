---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: dockflow-com-documents-api-openapi.yml
  format: yaml
  label: Dockflow Documents API
  slug: dockflow-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-documents-api-openapi.yml
- filename: dockflow-com-tradeflows-api-openapi.yml
  format: yaml
  label: Dockflow Tradeflows API
  slug: dockflow-com-tradeflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-tradeflows-api-openapi.yml
- filename: dockflow-com-upstream-api-openapi.yml
  format: yaml
  label: Dockflow Upstream API
  slug: dockflow-com-upstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-upstream-api-openapi.yml
- filename: dockflow-com-widget-api-openapi.yml
  format: yaml
  label: Dockflow Widget API
  slug: dockflow-com-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-widget-api-openapi.yml
- filename: dockflow-com-authorize-api-openapi.yml
  format: yaml
  label: Dockflow Authorize API
  slug: dockflow-com-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-authorize-api-openapi.yml
- filename: dockflow-com-callback-api-openapi.yml
  format: yaml
  label: Dockflow Callback API
  slug: dockflow-com-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-callback-api-openapi.yml
- filename: dockflow-com-device-auth-api-openapi.yml
  format: yaml
  label: Dockflow Device Auth API
  slug: dockflow-com-device-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-device-auth-api-openapi.yml
- filename: dockflow-com-dockflow-mcp-proxy-api-openapi.yml
  format: yaml
  label: Dockflow Dockflow MCP Proxy API
  slug: dockflow-com-dockflow-mcp-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-dockflow-mcp-proxy-api-openapi.yml
- filename: dockflow-com-health-api-openapi.yml
  format: yaml
  label: Dockflow Health API
  slug: dockflow-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-health-api-openapi.yml
- filename: dockflow-com-logout-api-openapi.yml
  format: yaml
  label: Dockflow Logout API
  slug: dockflow-com-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-logout-api-openapi.yml
- filename: dockflow-com-public-api-openapi.yml
  format: yaml
  label: Dockflow Public API
  slug: dockflow-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-public-api-openapi.yml
- filename: dockflow-com-register-api-openapi.yml
  format: yaml
  label: Dockflow Register API
  slug: dockflow-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-register-api-openapi.yml
- filename: dockflow-com-token-api-openapi.yml
  format: yaml
  label: Dockflow Token API
  slug: dockflow-com-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-token-api-openapi.yml
- filename: dockflow-com-well-known-api-openapi.yml
  format: yaml
  label: Dockflow .well Known API
  slug: dockflow-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-well-known-api-openapi.yml
consequence_counts:
  read: 6
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dockflow Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Dockflow exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dockflow
provider_slug: dockflow-com
slug: dockflow-com-agentic-access
source_filename: dockflow-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/dockflow-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 6\n    acting: 6\n  by_consequence:\n    read: 6\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v3/downstream/documents/types\n  method: get\n  operationId: documents-types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/downstream/documents\n  method: post\n  operationId: v3-document-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/downstream/documents/upload-url\n  method: post\n  operationId: v3-document-upload-url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/downstream/documents/{reference}\n  method: get\n  operationId: v3-document-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/downstream/documents/{reference}\n  method: delete\n  operationId: v3-document-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/downstream/documents/{reference}\n  method: patch\n  operationId: v3-document-patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/downstream/documents/{reference}/download-url\n  method: get\n  operationId: v3-document-download-url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/downstream/documents/{reference}/content\n  method: get\n  operationId: v3-document-content\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/downstream/tradeflows\n\
  \  method: post\n  operationId: v3Downstream.post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/downstream/tradeflows/{tradeflow_reference}\n  method: delete\n  operationId: v3Downstream.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/upstream\n  method: get\n  operationId: v3Upstream.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/widget/search\n  method: get\n  operationId: widget-search\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dockflow-com/agentic-access/dockflow-com-agentic-access.yml
summary_line: 12 operations · 6 acting
tags:
- Shipping
- Logistics
- Container Tracking
- Freight Forwarding
- Supply Chain
---
