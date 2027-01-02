---
acting_count: 208
action_class_counts:
  acting: 208
  connected: 174
api_specs:
- filename: wavehouse-cloud-api-keys-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud API Keys API
  slug: wavehouse-cloud-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-api-keys-api-openapi.yml
- filename: wavehouse-cloud-auth-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Auth API
  slug: wavehouse-cloud-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-auth-api-openapi.yml
- filename: wavehouse-cloud-billing-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Billing API
  slug: wavehouse-cloud-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-billing-api-openapi.yml
- filename: wavehouse-cloud-engine-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Engine API
  slug: wavehouse-cloud-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-engine-api-openapi.yml
- filename: wavehouse-cloud-exports-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Exports API
  slug: wavehouse-cloud-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-exports-api-openapi.yml
- filename: wavehouse-cloud-imports-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Imports API
  slug: wavehouse-cloud-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-imports-api-openapi.yml
- filename: wavehouse-cloud-invites-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Invites API
  slug: wavehouse-cloud-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-invites-api-openapi.yml
- filename: wavehouse-cloud-me-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Me API
  slug: wavehouse-cloud-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-me-api-openapi.yml
- filename: wavehouse-cloud-members-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Members API
  slug: wavehouse-cloud-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-members-api-openapi.yml
- filename: wavehouse-cloud-orgs-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Orgs API
  slug: wavehouse-cloud-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-orgs-api-openapi.yml
- filename: wavehouse-cloud-plans-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Plans API
  slug: wavehouse-cloud-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-plans-api-openapi.yml
- filename: wavehouse-cloud-projects-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Projects API
  slug: wavehouse-cloud-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-projects-api-openapi.yml
- filename: wavehouse-cloud-public-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Public API
  slug: wavehouse-cloud-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-public-api-openapi.yml
- filename: wavehouse-cloud-settings-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Settings API
  slug: wavehouse-cloud-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-settings-api-openapi.yml
- filename: wavehouse-cloud-telemetry-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Telemetry API
  slug: wavehouse-cloud-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-telemetry-api-openapi.yml
- filename: wavehouse-cloud-tickets-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Tickets API
  slug: wavehouse-cloud-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-tickets-api-openapi.yml
- filename: wavehouse-cloud-transfers-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Transfers API
  slug: wavehouse-cloud-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-transfers-api-openapi.yml
- filename: wavehouse-cloud-udp-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Udp API
  slug: wavehouse-cloud-udp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-udp-api-openapi.yml
- filename: wavehouse-cloud-webhooks-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Webhooks API
  slug: wavehouse-cloud-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-webhooks-api-openapi.yml
consequence_counts:
  physical: 32
  read: 174
  safety-critical: 30
  write: 146
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 30
kind: agentic-access
layout: agentic-access
method: generated
name: WaveHouse Cloud Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/logout
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/logout
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/me/connections/{connection_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/me/connections/{connection_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/connections/{connection_id}/restore
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/me/connections/{connection_id}/restore
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/orgs/{org_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/orgs/{org_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/orgs/{org_id}/api-keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/orgs/{org_id}/api-keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/orgs/{org_id}/invites/{invite_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/orgs/{org_id}/invites/{invite_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{project_id}/addons/{addon_id}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{project_id}/addons/{addon_id}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{project_id}/exports/{job_id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{project_id}/exports/{job_id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{project_id}/imports/{job_id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{project_id}/imports/{job_id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/projects/{project_id}/table-configs/{table}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/projects/{project_id}/table-configs/{table}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/projects/{project_id}/table-configs/{table}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/projects/{project_id}/table-configs/{table}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/projects/{project_id}/table-configs/{table}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/projects/{project_id}/table-configs/{table}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/projects/{project_id}/udp/devices/{device_id}
operation_count: 382
overview: 'WaveHouse Cloud exposes 382 API operations that an AI agent could call, of which 208 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 174 read, 146 write, 32 physical, and 30 safety-critical.


  30 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WaveHouse Cloud
provider_slug: wavehouse-cloud
slug: wavehouse-cloud-agentic-access
source_filename: wavehouse-cloud-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/openapi.json, openapi/wavehouse-cloud-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 382\n  by_action_class:\n    connected: 174\n    acting: 208\n  by_consequence:\n    read: 174\n    safety-critical: 30\n    physical: 32\n    write: 146\n  human_in_the_loop_required: 30\noperations:\n- path: /healthz\n  method: get\n  operationId: get-health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/callback\n  method: get\n  operationId: complete-login\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /v1/auth/login\n  method: get\n  operationId: start-login\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/logout\n  method: post\n  operationId: logout-session\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me\n  method: delete\n  operationId: delete-me\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/me\n  method: get\n  operationId: get-me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/connections\n  method: get\n  operationId: list-connections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/connections/{connection_id}\n  method: delete\n  operationId: revoke-connection\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me/connections/{connection_id}/restore\n  method: post\n  operationId: restore-connection\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/me/profile\n  method: patch\n  operationId: update-profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/transfers/{token}\n  method: get\n  operationId: get-transfer-offer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/transfers/{token}/accept\n  method: post\n  operationId: accept-transfer-offer\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/transfers/{token}/decline\n  method: post\n  operationId: decline-transfer-offer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me/widget-token\n  method: post\n  operationId: create-widget-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /v1/newsletter\n  method: post\n  operationId: subscribe-newsletter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/newsletter/confirm\n  method: post\n  operationId: confirm-newsletter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs\n  method: post\n  operationId: create-org\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}\n  method: delete\n  operationId: delete-org\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/orgs/{org_id}\n  method: get\n  operationId: get-org\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}\n  method: patch\n  operationId: update-org\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/admin-portal-link\n  method: post\n  operationId: create-admin-portal-link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/agents\n  method: get\n  operationId: list-org-agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/agents/{connection_id}/block\n  method: post\n  operationId: block-org-agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/agents/{connection_id}/unblock\n  method: post\n  operationId: unblock-org-agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/api-keys\n  method: get\n  operationId: list-api-keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/api-keys\n  method: post\n  operationId: create-api-key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/api-keys/{key_id}\n  method: delete\n  operationId: delete-api-key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/orgs/{org_id}/api-keys/{key_id}\n  method: patch\n  operationId: update-api-key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/auth-policy\n  method: put\n  operationId: set-org-auth-policy\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/billing/account\n  method: get\n  operationId: get-billing-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/billing/address\n  method: put\n  operationId: set-billing-address\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/billing/checkout\n  method: post\n  operationId: create-checkout-session\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/billing/contacts\n  method: get\n  operationId: get-billing-contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/billing/contacts\n  method: put\n  operationId: set-billing-contacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/billing/invoices\n  method: get\n  operationId: list-invoices\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/billing/next-invoice\n  method: get\n  operationId: get-next-invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/billing/payment-method\n  method: post\n  operationId: create-payment-method-session\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/billing/portal\n  method: post\n  operationId: create-billing-portal-session\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/cancel-deletion\n  method: post\n  operationId: cancel-org-deletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/icon\n  method: put\n  operationId: set-org-icon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/orgs/{org_id}/invites\n  method: get\n  operationId: list-invites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/invites\n  method: post\n  operationId: create-invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/invites/{invite_id}\n  method: delete\n  operationId: revoke-invite\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/orgs/{org_id}/leave\n\
  \  method: post\n  operationId: leave-org\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/members\n  method: get\n  operationId: list-members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/members/{user_id}\n  method: delete\n  operationId: remove-member\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/members/{user_id}/role\n\
  \  method: put\n  operationId: set-member-role\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/projects\n  method: get\n  operationId: list-projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/projects\n  method: post\n  operationId: create-project\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/orgs/{org_id}/subscription\n  method: get\n  operationId: get-subscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/subscription\n  method: post\n  operationId: change-subscription-plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/telemetry-token\n  method: post\n  operationId: create-telemetry-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/orgs/{org_id}/telemetry/pipes\n  method: get\n  operationId: list-telemetry-pipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/telemetry/pipes/{name}\n  method: get\n  operationId: get-telemetry-pipe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/telemetry/query\n  method: post\n  operationId: query-telemetry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/telemetry/tables\n  method: get\n  operationId: list-telemetry-tables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/telemetry/tables/{table}/definition\n\
  \  method: get\n  operationId: get-telemetry-table-definition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/transfer-ownership\n  method: post\n  operationId: transfer-org-ownership\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orgs/{org_id}/udp/devices\n  method: get\n  operationId: list-org-udp-devices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/udp/devices/traffic\n  method: get\n  operationId: list-org-udp-devices-traffic\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/usage/days\n  method: get\n  operationId: get-org-usage-days\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orgs/{org_id}/usage/summary\n  method: get\n  operationId: get-org-usage-summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans\n  method: get\n  operationId: list-plans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}\n  method: delete\n  operationId: delete-project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}\n  method: get\n  operationId: get-project\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}\n  method: patch\n  operationId: update-project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/access\n  method: get\n  operationId: get-access\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/access\n\
  \  method: patch\n  operationId: update-access\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/access\n  method: put\n  operationId: put-access\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/addons\n  method: get\n  operationId: list-project-addons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/addons/{addon_id}/disable\n  method: post\n\
  \  operationId: disable-project-addon\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/projects/{project_id}/addons/{addon_id}/enable\n  method: post\n  operationId: enable-project-addon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/audit\n  method: get\n  operationId: list-project-audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/cancel-deletion\n\
  \  method: post\n  operationId: cancel-project-deletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config\n  method: get\n  operationId: get-config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/config/auth\n  method: get\n  operationId: get-auth-config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/config/auth\n  method: patch\n  operationId: update-auth-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/auth\n  method: put\n  operationId: put-auth-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/auth/hmac-secret\n  method: get\n  operationId: get-hmac-secret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/config/auth/hmac-secret\n  method: put\n  operationId: put-hmac-secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/auth/hmac-secret/generate\n  method: post\n  operationId: generate-hmac-secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/clickhouse\n  method: get\n  operationId: get-clickhouse-config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/config/clickhouse\n  method: patch\n  operationId: update-clickhouse-config\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/clickhouse\n  method: put\n  operationId: put-clickhouse-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/clickhouse/switch\n  method: post\n  operationId: switch-clickhouse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/cors\n\
  \  method: get\n  operationId: get-cors-config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/config/cors\n  method: patch\n  operationId: update-cors-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/cors\n  method: put\n  operationId: put-cors-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/dedupe\n  method:\
  \ get\n  operationId: get-dedupe-config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/config/dedupe\n  method: patch\n  operationId: update-dedupe-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/dedupe\n  method: put\n  operationId: put-dedupe-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/dlq\n  method: get\n\
  \  operationId: get-dlq-config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/config/dlq\n  method: patch\n  operationId: update-dlq-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/dlq\n  method: put\n  operationId: put-dlq-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/mq\n  method: get\n  operationId: get-mq-config\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/config/mq\n  method: patch\n  operationId: update-mq-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/mq\n  method: put\n  operationId: put-mq-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/query\n  method: get\n  operationId: get-query-config\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/config/query\n  method: patch\n  operationId: update-query-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/query\n  method: put\n  operationId: put-query-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/schema\n  method: get\n  operationId: get-schema-config\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/config/schema\n  method: patch\n  operationId: update-schema-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/config/schema\n  method: put\n  operationId: put-schema-config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (115 KB total) ---\n# Full source: https://artifacts.apis.io/wavehouse-cloud/agentic-access/wavehouse-cloud-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/wavehouse-cloud/agentic-access/wavehouse-cloud-agentic-access.yml
summary_line: 382 operations · 208 acting · 30 human-in-the-loop
tags:
- Cloud
- Analytics
- ClickHouse
- Managed Service
- Real-Time
---
