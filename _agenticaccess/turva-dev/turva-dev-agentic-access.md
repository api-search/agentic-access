---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 40
api_specs:
- filename: turva-dev-acp-api-openapi.yml
  format: yaml
  label: Turva.dev Acp API
  slug: turva-dev-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-acp-api-openapi.yml
- filename: turva-dev-agent-api-openapi.yml
  format: yaml
  label: Turva.dev Agent API
  slug: turva-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-agent-api-openapi.yml
- filename: turva-dev-auth-md-api-openapi.yml
  format: yaml
  label: Turva.dev Auth.md API
  slug: turva-dev-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-auth-md-api-openapi.yml
- filename: turva-dev-llms-full-txt-api-openapi.yml
  format: yaml
  label: Turva.dev Llms Full.txt API
  slug: turva-dev-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-llms-full-txt-api-openapi.yml
- filename: turva-dev-llms-txt-api-openapi.yml
  format: yaml
  label: Turva.dev Llms.txt API
  slug: turva-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-llms-txt-api-openapi.yml
- filename: turva-dev-llms-txt-validator-api-openapi.yml
  format: yaml
  label: Turva.dev Llms Txt Validator API
  slug: turva-dev-llms-txt-validator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-llms-txt-validator-api-openapi.yml
- filename: turva-dev-markdown-parity-check-api-openapi.yml
  format: yaml
  label: Turva.dev Markdown Parity Check API
  slug: turva-dev-markdown-parity-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-markdown-parity-check-api-openapi.yml
- filename: turva-dev-message-send-api-openapi.yml
  format: yaml
  label: Turva.dev Message:send API
  slug: turva-dev-message-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-message-send-api-openapi.yml
- filename: turva-dev-oauth-api-openapi.yml
  format: yaml
  label: Turva.dev OAuth API
  slug: turva-dev-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-oauth-api-openapi.yml
- filename: turva-dev-sitemap-xml-api-openapi.yml
  format: yaml
  label: Turva.dev Sitemap.xml API
  slug: turva-dev-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-sitemap-xml-api-openapi.yml
- filename: turva-dev-tasks-api-openapi.yml
  format: yaml
  label: Turva.dev Tasks API
  slug: turva-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-tasks-api-openapi.yml
- filename: turva-dev-turva-dev-agent-api-api-openapi.yml
  format: yaml
  label: Turva.dev Turva.dev Agent API
  slug: turva-dev-turva-dev-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-turva-dev-agent-api-api-openapi.yml
- filename: turva-dev-well-known-api-openapi.yml
  format: yaml
  label: Turva.dev .well Known API
  slug: turva-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-well-known-api-openapi.yml
- filename: turva-dev-x402-api-openapi.yml
  format: yaml
  label: Turva.dev X402 API
  slug: turva-dev-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turva-dev/openapi/turva-dev-x402-api-openapi.yml
consequence_counts:
  physical: 6
  read: 40
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Turva.dev Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /agent/auth/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/acp/checkout_sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/acp/checkout_sessions/{session_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/acp/checkout_sessions/{session_id}/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/advisory
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/audit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/message:send
operation_count: 54
overview: 'Turva.dev exposes 54 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 40 read, 7 write, 6 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Turva.dev
provider_slug: turva-dev
slug: turva-dev-agentic-access
source_filename: turva-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/turva-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 54\n  by_action_class:\n    connected: 40\n    acting: 14\n  by_consequence:\n    read: 40\n    physical: 6\n    write: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/agent/audit\n  method: get\n  operationId: getAuditPaymentDescription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/audit\n  method: post\n  operationId: orderAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/advisory\n  method: get\n  operationId: getAdvisoryPaymentDescription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/advisory\n  method: post\n  operationId: subscribeAdvisory\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/implementation\n  method: get\n  operationId: getImplementationPaymentDescription\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/implementation\n  method: post\n  operationId: bookImplementationDay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402\n  method: get\n  operationId: getX402Endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api\n  method: get\n  operationId: getApiChallenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/auth/register\n  method: get\n  operationId: getAgentAuthRegister\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/auth/register\n  method: post\n  operationId: postAgentAuthRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/auth/claim\n  method: get\n  operationId: getAgentAuthClaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/auth/claim\n  method: post\n  operationId: postAgentAuthClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /agent/auth/revoke\n  method: get\n  operationId: getAgentAuthRevoke\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/auth/revoke\n  method: post\n  operationId: postAgentAuthRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth/authorize\n  method: get\n  operationId: getOauthAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: post\n  operationId: postOauthAuthorize\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: get\n  operationId: getOauthToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: postOauthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /llms-full.txt\n  method: get\n  operationId: getLlmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth.md\n  method: get\n  operationId: getAuthMd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/search\n  method: get\n  operationId: searchSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai.txt\n  method: get\n  operationId: getAiPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: getMcpCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-skills/index.json\n  method: get\n  operationId: getSkillsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: get\n  operationId: getApiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ard.json\n  method: get\n  operationId: getArdManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-catalog.json\n\
  \  method: get\n  operationId: getAiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/message:send\n  method: post\n  operationId: a2aMessageSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n  method: get\n  operationId: getAgentJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-plugin.json\n  method: get\n  operationId: getAiPluginJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  operationId: getJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/signatures.json\n  method: get\n  operationId: getSignatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/security.txt\n  method: get\n  operationId: getSecurity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n \
  \ method: get\n  operationId: getOauthDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: getOauthProtectedResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ap2\n  method: get\n  operationId: getAp2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/poppy.json\n  method: get\n  operationId: getPoppy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/acp\n  method: get\n  operationId: getAcp\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId: getX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mpp\n  method: get\n  operationId: getMpp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ucp\n  method: get\n  operationId: getUcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/acp/checkout_sessions\n  method: post\n  operationId: acpCreateCheckoutSession\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/acp/checkout_sessions/{session_id}\n  method: get\n  operationId: acpGetCheckoutSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/acp/checkout_sessions/{session_id}/complete\n  method: post\n  operationId: acpCompleteCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/acp/checkout_sessions/{session_id}/cancel\n  method: post\n  operationId: acpCancelCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llms-txt-validator\n  method: get\n  operationId: validateLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markdown-parity-check\n  method: post\n  operationId: checkMarkdownParity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/acp\n  method: get\n  operationId: getAcpIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}\n  method: get\n  operationId: getA2aTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}:cancel\n  method: post\n  operationId: cancelA2aTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/turva-dev/agentic-access/turva-dev-agentic-access.yml
summary_line: 54 operations · 14 acting · 1 human-in-the-loop
tags:
- Audit
- AI Agent Readiness
- Security Testing
- Implementation
- Advisory
---
