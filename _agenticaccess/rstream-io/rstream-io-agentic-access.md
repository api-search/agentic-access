---
acting_count: 62
action_class_counts:
  acting: 62
  connected: 37
api_specs:
- filename: rstream-io-authentication-api-openapi.yml
  format: yaml
  label: rstream Authentication API
  slug: rstream-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-authentication-api-openapi.yml
- filename: rstream-io-credentials-api-openapi.yml
  format: yaml
  label: rstream Credentials API
  slug: rstream-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-credentials-api-openapi.yml
- filename: rstream-io-identity-api-openapi.yml
  format: yaml
  label: rstream Identity API
  slug: rstream-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-identity-api-openapi.yml
- filename: rstream-io-members-api-openapi.yml
  format: yaml
  label: rstream Members API
  slug: rstream-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-members-api-openapi.yml
- filename: rstream-io-observability-api-openapi.yml
  format: yaml
  label: rstream Observability API
  slug: rstream-io-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-observability-api-openapi.yml
- filename: rstream-io-packages-api-openapi.yml
  format: yaml
  label: rstream Packages API
  slug: rstream-io-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-packages-api-openapi.yml
- filename: rstream-io-plans-api-openapi.yml
  format: yaml
  label: rstream Plans API
  slug: rstream-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-plans-api-openapi.yml
- filename: rstream-io-projects-api-openapi.yml
  format: yaml
  label: rstream Projects API
  slug: rstream-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-projects-api-openapi.yml
- filename: rstream-io-status-api-openapi.yml
  format: yaml
  label: rstream Status API
  slug: rstream-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-status-api-openapi.yml
- filename: rstream-io-tokens-api-openapi.yml
  format: yaml
  label: rstream Tokens API
  slug: rstream-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-tokens-api-openapi.yml
- filename: rstream-io-turn-api-openapi.yml
  format: yaml
  label: rstream Turn API
  slug: rstream-io-turn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-turn-api-openapi.yml
- filename: rstream-io-usage-api-openapi.yml
  format: yaml
  label: rstream Usage API
  slug: rstream-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-usage-api-openapi.yml
- filename: rstream-io-webhooks-api-openapi.yml
  format: yaml
  label: rstream Webhooks API
  slug: rstream-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-webhooks-api-openapi.yml
- filename: rstream-io-workspaces-api-openapi.yml
  format: yaml
  label: rstream Workspaces API
  slug: rstream-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rstream-io/openapi/rstream-io-workspaces-api-openapi.yml
consequence_counts:
  physical: 5
  read: 37
  safety-critical: 4
  write: 53
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: rstream Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/projects/tunnels/{projectId}/settings
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/workspaces/{workspaceId}/credentials/{id}/devices/{deviceKeyId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/workspaces/{workspaceId}/enterprise/devices/{deviceKeyId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/workspaces/{workspaceId}/members/{memberId}/invite/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/projects/tunnels/{projectId}/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/workspaces/{workspaceId}/projects/tunnels/payment-checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/workspaces/{workspaceId}/projects/tunnels/payment-checkout/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/workspaces/{workspaceId}/projects/tunnels/payment-checkout/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/workspaces/{workspaceId}/transfer-ownership
operation_count: 99
overview: 'rstream exposes 99 API operations that an AI agent could call, of which 62 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read, 53 write, 5 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: rstream
provider_slug: rstream-io
slug: rstream-io-agentic-access
source_filename: rstream-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/rstream-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 99\n  by_action_class:\n    connected: 37\n    acting: 62\n  by_consequence:\n    read: 37\n    write: 53\n    safety-critical: 4\n    physical: 5\n  human_in_the_loop_required: 4\noperations:\n- path: /api/credentials\n  method: get\n  operationId: get_credentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credentials\n  method: post\n  operationId: post_credentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/credentials/{id}\n  method: get\n  operationId: get_credentials_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credentials/{id}\n  method: put\n  operationId: put_credentials_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/credentials/{id}\n  method: delete\n  operationId: delete_credentials_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/credentials/{id}/rotate\n  method: put\n  operationId: put_credentials_id_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/packages\n  method: get\n  operationId: get_packages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packages\n  method: put\n  operationId: put_packages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/packages/{id}\n  method: get\n  operationId: get_packages_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packages/{id}\n  method: delete\n  operationId: delete_packages_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels\n  method: get\n  operationId: get_projects_tunnels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}\n  method: get\n  operationId: get_projects_tunnels_projectId\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}\n  method: put\n  operationId: put_projects_tunnels_projectId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}\n  method: delete\n  operationId: delete_projects_tunnels_projectId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/addresses\n  method: get\n  operationId: get_projects_tunnels_projectId_addresses\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/addresses\n  method: post\n  operationId: post_projects_tunnels_projectId_addresses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/addresses/{addressId}\n  method: delete\n  operationId: delete_projects_tunnels_projectId_addresses_addressId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/domains\n\
  \  method: get\n  operationId: get_projects_tunnels_projectId_domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/domains\n  method: post\n  operationId: post_projects_tunnels_projectId_domains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/domains/{domainId}\n  method: get\n  operationId: get_projects_tunnels_projectId_domains_domainId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/domains/{domainId}\n  method: patch\n  operationId: patch_projects_tunnels_projectId_domains_domainId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/domains/{domainId}\n  method: delete\n  operationId: delete_projects_tunnels_projectId_domains_domainId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/domains/{domainId}/domain-connect\n  method: get\n  operationId: get_projects_tunnels_projectId_domains_domainId_domain_connect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/projects/tunnels/{projectId}/domains/{domainId}/verify\n  method: post\n  operationId: post_projects_tunnels_projectId_domains_domainId_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/events\n  method: get\n  operationId: get_projects_tunnels_projectId_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/logs\n  method: get\n  operationId: get_projects_tunnels_projectId_logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/plan\n\
  \  method: get\n  operationId: get_projects_tunnels_projectId_plan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/settings\n  method: get\n  operationId: get_projects_tunnels_projectId_settings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/settings\n  method: put\n  operationId: put_projects_tunnels_projectId_settings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/settings\n  method: patch\n  operationId: patch_projects_tunnels_projectId_settings\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/settings\n  method: delete\n  operationId: delete_projects_tunnels_projectId_settings\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/projects/tunnels/{projectId}/transfer\n  method: post\n  operationId: post_projects_tunnels_projectId_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n    \
  \  exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/turn-server/credentials\n  method: post\n  operationId: post_projects_tunnels_projectId_turn_server_credentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/turn/usage\n  method: get\n  operationId: get_projects_tunnels_projectId_turn_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/usage\n  method: get\n  operationId: get_projects_tunnels_projectId_usage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/webhooks\n  method: get\n  operationId: get_projects_tunnels_projectId_webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/webhooks\n  method: post\n  operationId: post_projects_tunnels_projectId_webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/webhooks/{webhookId}\n  method: get\n  operationId: get_projects_tunnels_projectId_webhooks_webhookId\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/webhooks/{webhookId}\n  method: patch\n  operationId: patch_projects_tunnels_projectId_webhooks_webhookId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/webhooks/{webhookId}\n  method: delete\n  operationId: delete_projects_tunnels_projectId_webhooks_webhookId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/{projectId}/webhooks/{webhookId}/deliveries\n\
  \  method: get\n  operationId: get_projects_tunnels_projectId_webhooks_webhookId_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/webhooks/{webhookId}/deliveries/{deliveryId}\n  method: get\n  operationId: get_projects_tunnels_projectId_webhooks_webhookId_deliveries_deliveryId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/webhooks/{webhookId}/metrics\n  method: get\n  operationId: get_projects_tunnels_projectId_webhooks_webhookId_metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/{projectId}/webhooks/{webhookId}/secret/rotate\n  method: post\n  operationId: post_projects_tunnels_projectId_webhooks_webhookId_secret_rotate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/tunnels/resolve/{projectEndpoint}\n  method: get\n  operationId: get_projects_tunnels_resolve_projectEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/tunnels/resolve/{projectEndpoint}/turn-server/credentials\n  method: post\n  operationId: post_projects_tunnels_resolve_projectEndpoint_turn_server_credentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /api/rstream/login/requests\n  method: post\n  operationId: post_rstream_login_requests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/status\n  method: get\n  operationId: get_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tokens\n  method: post\n  operationId: post_tokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/user\n  method: get\n  operationId: get_user\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/user\n  method: post\n  operationId: post_user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/user\n  method: delete\n  operationId: delete_user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/whoami\n  method: get\n  operationId: get_whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/workspaces\n  method: get\n  operationId: get_workspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces\n  method: post\n  operationId: post_workspaces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}\n  method: get\n  operationId: get_workspaces_workspaceId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{workspaceId}\n  method: put\n  operationId: put_workspaces_workspaceId\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}\n  method: delete\n  operationId: delete_workspaces_workspaceId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/convert-to-organization\n  method: post\n  operationId: post_workspaces_workspaceId_convert_to_organization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /api/workspaces/{workspaceId}/credentials\n  method: get\n  operationId: get_workspaces_workspaceId_credentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{workspaceId}/credentials\n  method: post\n  operationId: post_workspaces_workspaceId_credentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/credentials/{id}\n  method: get\n  operationId: get_workspaces_workspaceId_credentials_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{workspaceId}/credentials/{id}\n\
  \  method: put\n  operationId: put_workspaces_workspaceId_credentials_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/credentials/{id}\n  method: delete\n  operationId: delete_workspaces_workspaceId_credentials_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/credentials/{id}/devices\n  method: post\n  operationId: post_workspaces_workspaceId_credentials_id_devices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/credentials/{id}/devices/{deviceKeyId}/revoke\n  method: post\n  operationId: post_workspaces_workspaceId_credentials_id_devices_deviceKeyId_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/workspaces/{workspaceId}/credentials/{id}/devices/lookup\n  method: post\n  operationId: post_workspaces_workspaceId_credentials_id_devices_lookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/credentials/{id}/rotate\n  method: put\n  operationId: put_workspaces_workspaceId_credentials_id_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/enterprise\n  method: get\n  operationId: get_workspaces_workspaceId_enterprise\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{workspaceId}/enterprise/devices\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_devices\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/enterprise/devices/{deviceKeyId}/approve\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_devices_deviceKeyId_approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/enterprise/devices/{deviceKeyId}/revoke\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_devices_deviceKeyId_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n\
  \      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/workspaces/{workspaceId}/enterprise/devices/{deviceKeyId}/webtty-key\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_devices_deviceKeyId_webtty_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/enterprise/devices/lookup\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_devices_lookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/enterprise/keys\n  method: get\n  operationId: get_workspaces_workspaceId_enterprise_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{workspaceId}/enterprise/keys\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_keys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/enterprise/keys/trusted-details\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_keys_trusted_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{workspaceId}/enterprise/protected-access\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_protected_access\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/enterprise/protected-access/accounts\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_protected_access_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{workspaceId}/enterprise/protected-access/accounts/{userId}\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_protected_access_accounts_userId\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{workspaceId}/enterprise/recovery-kits\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_recovery_kits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/enterprise/recovery-kits/bootstrap\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_recovery_kits_bootstrap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/workspaces/{workspaceId}/enterprise/recovery-kits/use\n  method: post\n  operationId: post_workspaces_workspaceId_enterprise_recovery_kits_use\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/invite/accept\n  method: post\n  operationId: post_workspaces_workspaceId_invite_accept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/invite/decline\n  method: post\n  operationId: post_workspaces_workspaceId_invite_decline\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/leave\n  method: post\n  operationId: post_workspaces_workspaceId_leave\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/members\n  method: get\n  operationId: get_workspaces_workspaceId_members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{workspaceId}/members/{memberId}\n  method: put\n  operationId: put_workspaces_workspaceId_members_memberId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/members/{memberId}\n  method: delete\n  operationId: delete_workspaces_workspaceId_members_memberId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/members/{memberId}/invite/resend\n  method: post\n  operationId: post_workspaces_workspaceId_members_memberId_invite_resend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{workspaceId}/members/{memberId}/invite/revoke\n  method: post\n  operationId: post_workspaces_workspaceId_members_memberId_invite_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/workspaces/{workspaceId}/members/invite\n  method: post\n  operationId: post_workspaces_workspaceId_members_invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/workspaces/{workspaceId}/projects/tunnels\n  method: get\n  operationId: get_workspaces_workspaceId_projects_tunnels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{workspaceId}/projects/tunnels\n  method: post\n  operationId: post_workspaces_workspaceId_projects_tunnels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (34 KB total) ---\n# Full source: https://artifacts.apis.io/rstream-io/agentic-access/rstream-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/rstream-io/agentic-access/rstream-io-agentic-access.yml
summary_line: 99 operations · 62 acting · 4 human-in-the-loop
tags:
- Company
- Connectivity
- ZeroTrust
- Tunneling
- EdgeSecurity
---
