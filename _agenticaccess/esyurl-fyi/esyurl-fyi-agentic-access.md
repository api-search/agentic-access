---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 21
api_specs:
- filename: esyurl-fyi-auth-api-openapi.yml
  format: yaml
  label: esyURL Auth API
  slug: esyurl-fyi-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esyurl-fyi/openapi/esyurl-fyi-auth-api-openapi.yml
- filename: esyurl-fyi-domain-api-openapi.yml
  format: yaml
  label: esyURL Domain API
  slug: esyurl-fyi-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esyurl-fyi/openapi/esyurl-fyi-domain-api-openapi.yml
- filename: esyurl-fyi-groups-api-openapi.yml
  format: yaml
  label: esyURL Groups API
  slug: esyurl-fyi-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esyurl-fyi/openapi/esyurl-fyi-groups-api-openapi.yml
- filename: esyurl-fyi-links-api-openapi.yml
  format: yaml
  label: esyURL Links API
  slug: esyurl-fyi-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esyurl-fyi/openapi/esyurl-fyi-links-api-openapi.yml
- filename: esyurl-fyi-mcp-api-openapi.yml
  format: yaml
  label: esyURL MCP API
  slug: esyurl-fyi-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esyurl-fyi/openapi/esyurl-fyi-mcp-api-openapi.yml
- filename: esyurl-fyi-me-api-openapi.yml
  format: yaml
  label: esyURL Me API
  slug: esyurl-fyi-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esyurl-fyi/openapi/esyurl-fyi-me-api-openapi.yml
- filename: esyurl-fyi-public-api-openapi.yml
  format: yaml
  label: esyURL Public API
  slug: esyurl-fyi-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esyurl-fyi/openapi/esyurl-fyi-public-api-openapi.yml
- filename: esyurl-fyi-render-api-openapi.yml
  format: yaml
  label: esyURL Render API
  slug: esyurl-fyi-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esyurl-fyi/openapi/esyurl-fyi-render-api-openapi.yml
consequence_counts:
  read: 21
  safety-critical: 2
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: esyURL Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth2/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/links/{id}
operation_count: 42
overview: 'esyURL exposes 42 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 19 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: esyURL
provider_slug: esyurl-fyi
slug: esyurl-fyi-agentic-access
source_filename: esyurl-fyi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/esyurl-fyi-auth-api-openapi.yml, openapi/esyurl-fyi-domain-api-openapi.yml,\n  openapi/esyurl-fyi-groups-api-openapi.yml, openapi/esyurl-fyi-links-api-openapi.yml, openapi/esyurl-fyi-mcp-api-openapi.yml,\n  openapi/esyurl-fyi-me-api-openapi.yml, openapi/esyurl-fyi-public-api-openapi.yml, openapi/esyurl-fyi-render-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 21\n    acting: 21\n  by_consequence:\n    read: 21\n    write: 19\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /auth.md\n  method: get\n  operationId: getAuthMd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: getWellKnownOauthProtectedResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: getWellKnownOauthAuthorizationServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/identity\n  method: post\n  operationId: postAgentIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/identity/claim\n  method: post\n  operationId:\
  \ postAgentIdentityClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/token\n  method: post\n  operationId: postOauth2Token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/revoke\n  method: post\n  operationId: postOauth2Revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /v1/home\n  method: get\n  operationId: getV1Home\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/home\n  method: put\n  operationId: putV1Home\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/home\n  method: delete\n  operationId: deleteV1Home\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domain\n  method: get\n  operationId: getV1Domain\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domain\n  method: put\n  operationId: putV1Domain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domain\n  method: delete\n  operationId: deleteV1Domain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups\n  method: post\n  operationId: postV1Groups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups\n  method: get\n  operationId: getV1Groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups/{id}\n  method: get\n  operationId: getV1GroupsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups/{id}\n  method: patch\n  operationId: patchV1GroupsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{id}\n  method: delete\n  operationId: deleteV1GroupsById\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{id}/links\n  method: get\n  operationId: getV1GroupsByIdLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups/{id}/links\n  method: post\n  operationId: postV1GroupsByIdLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{id}/links/{linkId}\n  method: delete\n  operationId: deleteV1GroupsByIdLinksByLinkId\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{id}/visits\n  method: get\n  operationId: getV1GroupsByIdVisits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/links\n  method: post\n  operationId: postV1Links\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/links\n  method: get\n  operationId: getV1Links\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /v1/links/{id}\n  method: get\n  operationId: getV1LinksById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/links/{id}\n  method: patch\n  operationId: patchV1LinksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/links/{id}\n  method: delete\n  operationId: deleteV1LinksById\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/links/{id}/qr\n\
  \  method: get\n  operationId: getV1LinksByIdQr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/links/{id}/resolve\n  method: post\n  operationId: postV1LinksByIdResolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/links/{id}/page/preview\n  method: post\n  operationId: postV1LinksByIdPagePreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/links/{id}/visits\n  method: get\n  operationId: getV1LinksByIdVisits\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: postMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: getV1Me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{slug}\n  method: get\n  operationId: getBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{slug}/{itemId}\n  method: get\n  operationId: getBySlugByItemId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{slug}/i/{imageId}.png\n  method: get\n  operationId: getBySlugI{imageId}Png\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/{slug}\n  method: get\n  operationId: getRBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: getRobotsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/qr\n  method: post\n  operationId:\
  \ postX402Qr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/qr\n  method: get\n  operationId: getX402Qr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/render\n  method: post\n  operationId: postV1Render\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/esyurl-fyi/agentic-access/esyurl-fyi-agentic-access.yml
summary_line: 42 operations · 21 acting · 2 human-in-the-loop
tags:
- Company
- Short Links
- QR Codes
- AI Agents
- MCP
---
