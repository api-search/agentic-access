---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 18
api_specs:
- filename: url2md-io-authorize-api-openapi.yml
  format: yaml
  label: url2md Authorize API
  slug: url2md-io-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-authorize-api-openapi.yml
- filename: url2md-io-favicon-svg-api-openapi.yml
  format: yaml
  label: url2md Favicon.svg API
  slug: url2md-io-favicon-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-favicon-svg-api-openapi.yml
- filename: url2md-io-health-api-openapi.yml
  format: yaml
  label: url2md Health API
  slug: url2md-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-health-api-openapi.yml
- filename: url2md-io-icon-png-api-openapi.yml
  format: yaml
  label: url2md Icon.png API
  slug: url2md-io-icon-png-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-icon-png-api-openapi.yml
- filename: url2md-io-icon-svg-api-openapi.yml
  format: yaml
  label: url2md Icon.svg API
  slug: url2md-io-icon-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-icon-svg-api-openapi.yml
- filename: url2md-io-llms-txt-api-openapi.yml
  format: yaml
  label: url2md Llms.txt API
  slug: url2md-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-llms-txt-api-openapi.yml
- filename: url2md-io-mcp-api-openapi.yml
  format: yaml
  label: url2md MCP API
  slug: url2md-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-mcp-api-openapi.yml
- filename: url2md-io-md-api-openapi.yml
  format: yaml
  label: url2md Md API
  slug: url2md-io-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-md-api-openapi.yml
- filename: url2md-io-oauth-api-openapi.yml
  format: yaml
  label: url2md OAuth API
  slug: url2md-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-oauth-api-openapi.yml
- filename: url2md-io-og-png-api-openapi.yml
  format: yaml
  label: url2md Og.png API
  slug: url2md-io-og-png-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-og-png-api-openapi.yml
- filename: url2md-io-openapi-json-api-openapi.yml
  format: yaml
  label: url2md Openapi.json API
  slug: url2md-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-openapi-json-api-openapi.yml
- filename: url2md-io-privacy-api-openapi.yml
  format: yaml
  label: url2md Privacy API
  slug: url2md-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-privacy-api-openapi.yml
- filename: url2md-io-register-api-openapi.yml
  format: yaml
  label: url2md Register API
  slug: url2md-io-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-register-api-openapi.yml
- filename: url2md-io-stats-api-openapi.yml
  format: yaml
  label: url2md Stats API
  slug: url2md-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-stats-api-openapi.yml
- filename: url2md-io-token-api-openapi.yml
  format: yaml
  label: url2md Token API
  slug: url2md-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-token-api-openapi.yml
- filename: url2md-io-url2md-api-openapi.yml
  format: yaml
  label: url2md Url2md API
  slug: url2md-io-url2md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-url2md-api-openapi.yml
- filename: url2md-io-well-known-api-openapi.yml
  format: yaml
  label: url2md .well Known API
  slug: url2md-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 18
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: url2md Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /stats/test-page
operation_count: 24
overview: 'url2md exposes 24 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: url2md
provider_slug: url2md-io
slug: url2md-io-agentic-access
source_filename: url2md-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/url2md-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 18\n    acting: 6\n  by_consequence:\n    read: 18\n    physical: 1\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: describe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId:\
  \ wellKnownX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/security.txt\n  method: get\n  operationId: securityTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /privacy\n  method: get\n  operationId: privacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /og.png\n  method: get\n  operationId: ogImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /favicon.svg\n  method: get\n  operationId: favicon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /icon.svg\n  method: get\n  operationId: icon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /icon.png\n  method: get\n  operationId: iconPng\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /stats/test-page\n  method: post\n  operationId: statsTestPage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - url2md:fetch\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /authorize\n  method: get\n  operationId: oauthAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /authorize\n\
  \  method: post\n  operationId: oauthConsent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/github/callback\n  method: get\n  operationId: oauthGithubCallback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token\n  method: post\n  operationId: oauthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /register\n  method: post\n  operationId: oauthRegister\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: oauthAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: oauthProtectedResourceMetadataRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: oauthProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/md\n  method: get\n  operationId: convertGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/md\n  method: post\n  operationId: convertPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/url2md-io/agentic-access/url2md-io-agentic-access.yml
summary_line: 24 operations · 6 acting
tags:
- Company
- Markdown
- Conversion
- Web
---
