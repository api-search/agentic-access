---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 14
api_specs:
- filename: pentonym-com-account-api-openapi.yml
  format: yaml
  label: Pentonym Account API
  slug: pentonym-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-account-api-openapi.yml
- filename: pentonym-com-billing-api-openapi.yml
  format: yaml
  label: Pentonym Billing API
  slug: pentonym-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-billing-api-openapi.yml
- filename: pentonym-com-classify-api-openapi.yml
  format: yaml
  label: Pentonym Classify API
  slug: pentonym-com-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-classify-api-openapi.yml
- filename: pentonym-com-connect-api-openapi.yml
  format: yaml
  label: Pentonym Connect API
  slug: pentonym-com-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-connect-api-openapi.yml
- filename: pentonym-com-health-api-openapi.yml
  format: yaml
  label: Pentonym Health API
  slug: pentonym-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-health-api-openapi.yml
- filename: pentonym-com-matters-api-openapi.yml
  format: yaml
  label: Pentonym Matters API
  slug: pentonym-com-matters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-matters-api-openapi.yml
- filename: pentonym-com-mcp-api-openapi.yml
  format: yaml
  label: Pentonym MCP API
  slug: pentonym-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-mcp-api-openapi.yml
- filename: pentonym-com-oauth-api-openapi.yml
  format: yaml
  label: Pentonym OAuth API
  slug: pentonym-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-oauth-api-openapi.yml
- filename: pentonym-com-screen-api-openapi.yml
  format: yaml
  label: Pentonym Screen API
  slug: pentonym-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-screen-api-openapi.yml
- filename: pentonym-com-v-api-openapi.yml
  format: yaml
  label: Pentonym V API
  slug: pentonym-com-v-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-v-api-openapi.yml
- filename: pentonym-com-watch-api-openapi.yml
  format: yaml
  label: Pentonym Watch API
  slug: pentonym-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-watch-api-openapi.yml
- filename: pentonym-com-well-known-api-openapi.yml
  format: yaml
  label: Pentonym .well Known API
  slug: pentonym-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pentonym-com/openapi/pentonym-com-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pentonym Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
operation_count: 26
overview: 'Pentonym exposes 26 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 11 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pentonym
provider_slug: pentonym-com
slug: pentonym-com-agentic-access
source_filename: pentonym-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pentonym-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 14\n    acting: 12\n  by_consequence:\n    read: 14\n    write: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: get\n  operationId: mcp_get_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp_post_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/info\n  method: get\n  operationId: mcp_info_mcp_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v/{verdict_id}\n  method: get\n  operationId: verify_receipt_view_v__verdict_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/classify\n  method: post\n  operationId: classify_endpoint_v1_classify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watch\n  method: post\n  operationId: register_watch_v1_watch_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watch/{watch_id}\n  method: get\n  operationId: check_watch_v1_watch__watch_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/checkout\n  method: post\n  operationId: create_checkout_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/webhook\n  method: post\n  operationId: stripe_webhook_v1_billing_webhook_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/matters\n  method: post\n  operationId: create_matter_v1_matters_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/matters/{matter_id}\n  method: get\n  operationId: get_matter_v1_matters__matter_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matters/{matter_id}/advance\n  method: post\n  operationId: advance_matter_v1_matters__matter_id__advance_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/matters/{matter_id}/deadlines\n  method: get\n  operationId: matter_deadlines_v1_matters__matter_id__deadlines_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: protected_resource_mcp__well_known_oauth_protected_resource_mcp_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: authorization_server_metadata__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openid-configuration\n  method: get\n  operationId: openid_configuration__well_known_openid_configuration_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  operationId: register_oauth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize\n  method: get\n  operationId: authorize_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: post\n  operationId: authorize_submit_oauth_authorize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: token_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/pentonym-signing-key\n  method: get\n  operationId: signing_key__well_known_pentonym_signing_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screen\n  method: post\n  operationId: screen_v1_screen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connect\n  method: post\n  operationId: connect_v1_connect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: account_v1_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pentonym-com/agentic-access/pentonym-com-agentic-access.yml
summary_line: 26 operations · 12 acting
tags:
- Company
- Trademarks
- Branding
- Clearance
---
