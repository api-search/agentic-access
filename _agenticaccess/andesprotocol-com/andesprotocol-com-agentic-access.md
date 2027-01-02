---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 19
api_specs:
- filename: andesprotocol-com-agents-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Agents API
  slug: andesprotocol-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-agents-api-openapi.yml
- filename: andesprotocol-com-health-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Health API
  slug: andesprotocol-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-health-api-openapi.yml
- filename: andesprotocol-com-mandates-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Mandates API
  slug: andesprotocol-com-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-mandates-api-openapi.yml
- filename: andesprotocol-com-oauth-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) OAuth API
  slug: andesprotocol-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-oauth-api-openapi.yml
- filename: andesprotocol-com-organizations-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Organizations API
  slug: andesprotocol-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-organizations-api-openapi.yml
- filename: andesprotocol-com-receipts-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Receipts API
  slug: andesprotocol-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-receipts-api-openapi.yml
- filename: andesprotocol-com-review-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Review API
  slug: andesprotocol-com-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-review-api-openapi.yml
- filename: andesprotocol-com-verify-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Verify API
  slug: andesprotocol-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-verify-api-openapi.yml
- filename: andesprotocol-com-well-known-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) .well Known API
  slug: andesprotocol-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-well-known-api-openapi.yml
consequence_counts:
  read: 19
  safety-critical: 6
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Andes Protocol - Chilean issuers (CMF) Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/mandate/manage/{token}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/me/mandates/{mandate_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/me/organization/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/me/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/organizations/revoke
operation_count: 42
overview: 'Andes Protocol - Chilean issuers (CMF) exposes 42 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 17 write, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Andes Protocol - Chilean issuers (CMF)
provider_slug: andesprotocol-com
slug: andesprotocol-com-agentic-access
source_filename: andesprotocol-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/andesprotocol-com-andespass-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 19\n    acting: 23\n  by_consequence:\n    read: 19\n    write: 17\n    safety-critical: 6\n  human_in_the_loop_required: 6\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/andespass.json\n  method: get\n  operationId: discovery__well_known_andespass_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: post\n  operationId: register_v1_agents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/me\n  method: get\n  operationId: me_v1_agents_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/me/mandates\n  method: get\n  operationId: my_mandates_v1_agents_me_mandates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/me/mandates\n  method: post\n  operationId: request_mandate_v1_agents_me_mandates_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/me/mandates/{mandate_id}/revoke\n  method: post\n  operationId: revoke_my_mandate_v1_agents_me_mandates__mandate_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agents/me/organization\n  method: get\n  operationId: my_organization_v1_agents_me_organization_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/me/organization\n \
  \ method: post\n  operationId: request_organization_v1_agents_me_organization_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/me/organization/verify\n  method: post\n  operationId: verify_organization_v1_agents_me_organization_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/me/organization/revoke\n  method: post\n  operationId: revoke_organization_v1_agents_me_organization_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/organizations\n  method: get\n  operationId: organization_of_agent_v1_organizations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations\n  method: post\n  operationId: request_organization_for_agent_v1_organizations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/verify\n  method: post\n  operationId: verify_organization_for_agent_v1_organizations_verify_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/revoke\n  method: post\n  operationId: revoke_organization_for_agent_v1_organizations_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agents/me/receipts\n  method: get\n  operationId: my_receipts_v1_agents_me_receipts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mandates\n  method: get\n  operationId: mandates_of_agent_v1_mandates_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mandates\n  method: post\n  operationId: request_mandate_for_agent_v1_mandates_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mandates/{mandate_id}\n  method: get\n  operationId: get_mandate_v1_mandates__mandate_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mandates/{mandate_id}/deliveries\n  method: post\n  operationId: deliver_to_principal_v1_mandates__mandate_id__deliveries_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/receipts\n  method: post\n  operationId: record_receipt_v1_receipts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/receipts/{receipt_id}\n  method: get\n  operationId: get_receipt_v1_receipts__receipt_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/me/rotate\n  method: post\n  operationId: rotate_v1_agents_me_rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/me/revoke\n  method: post\n  operationId: revoke_v1_agents_me_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/verify\n  method: post\n  operationId: verify_v1_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId:\
  \ as_metadata__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  operationId: jwks__well_known_jwks_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: get\n  operationId: authorize_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/login/{provider}\n  method: get\n  operationId: login_oauth_login__provider__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/review\n  method: get\n  operationId: review_form_oauth_review_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/review\n  method: post\n  operationId: review_submit_oauth_review_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /review\n  method: get\n  operationId: review_check_form_review_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /review\n  method: post\n  operationId: review_check_review_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/callback/{provider}\n  method: get\n  operationId: callback_oauth_callback__provider__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/consent\n  method: post\n  operationId: consent_oauth_consent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: token_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /oauth/register\n  method: post\n  operationId: register_oauth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: revoke_oauth_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth/mandate/manage/{token}\n  method: get\n  operationId: manage_oauth_mandate_manage__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/mandate/manage/{token}/revoke\n  method: post\n  operationId: revoke_mandate_oauth_mandate_manage__token__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth/mandate/decide\n  method: post\n  operationId: decide_oauth_mandate_decide_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/mandate/{code}\n  method: get\n  operationId: open_request_oauth_mandate__code__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/andesprotocol-com/agentic-access/andesprotocol-com-agentic-access.yml
summary_line: 42 operations · 23 acting · 6 human-in-the-loop
tags:
- Company
- MCP
- Financial Regulators
- Chile
- Securities Issuers
- Public Procurement
- Corporate Data
- AI Agents
- OAuth
---
