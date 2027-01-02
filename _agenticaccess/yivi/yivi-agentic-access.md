---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 21
api_specs:
- filename: yivi-demo-issuance-api-openapi.yml
  format: yaml
  label: Yivi Demo Issuance API
  slug: yivi-demo-issuance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-demo-issuance-api-openapi.yml
- filename: yivi-environments-api-openapi.yml
  format: yaml
  label: Yivi Environments API
  slug: yivi-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-environments-api-openapi.yml
- filename: yivi-logout-api-openapi.yml
  format: yaml
  label: Yivi Logout API
  slug: yivi-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-logout-api-openapi.yml
- filename: yivi-organizations-api-openapi.yml
  format: yaml
  label: Yivi Organizations API
  slug: yivi-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-organizations-api-openapi.yml
- filename: yivi-profile-api-openapi.yml
  format: yaml
  label: Yivi Profile API
  slug: yivi-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-profile-api-openapi.yml
- filename: yivi-refreshtoken-api-openapi.yml
  format: yaml
  label: Yivi Refreshtoken API
  slug: yivi-refreshtoken-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-refreshtoken-api-openapi.yml
- filename: yivi-session-api-openapi.yml
  format: yaml
  label: Yivi Session API
  slug: yivi-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-session-api-openapi.yml
- filename: yivi-token-api-openapi.yml
  format: yaml
  label: Yivi Token API
  slug: yivi-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-token-api-openapi.yml
- filename: yivi-trust-models-api-openapi.yml
  format: yaml
  label: Yivi Trust Models API
  slug: yivi-trust-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-trust-models-api-openapi.yml
- filename: yivi-yivi-api-openapi.yml
  format: yaml
  label: Yivi Yivi API
  slug: yivi-yivi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-yivi-api-openapi.yml
consequence_counts:
  read: 21
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Yivi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 34
overview: 'Yivi exposes 34 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Yivi
provider_slug: yivi
slug: yivi-agentic-access
source_filename: yivi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/yivi-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    acting: 13\n    connected: 21\n  by_consequence:\n    write: 13\n    read: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/demo-issuance\n  method: post\n  operationId: v1_demo-issuance_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo-issuance/token/{yivi_token}\n  method: get\n  operationId: v1_demo-issuance_token_read\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/logout\n  method: post\n  operationId: v1_logout_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/\n  method: get\n  operationId: v1_organizations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/create/\n  method: post\n  operationId: v1_organizations_create_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{org_slug}/\n  method: get\n  operationId: v1_organizations_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{org_slug}/maintainers/\n  method: get\n  operationId: v1_organizations_maintainers_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{org_slug}/maintainers/\n  method: post\n  operationId: v1_organizations_maintainers_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{org_slug}/maintainers/{maintainer_id}/\n\
  \  method: delete\n  operationId: v1_organizations_maintainers_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{org_slug}/update/\n  method: patch\n  operationId: v1_organizations_update_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{org_slug}/usage-keys/\n  method: get\n  operationId: v1_organizations_usage-keys_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/organizations/{org_slug}/usage-keys/\n  method: post\n  operationId: v1_organizations_usage-keys_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{org_slug}/usage-keys/{key_id}/\n  method: delete\n  operationId: v1_organizations_usage-keys_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{org_slug}/usage/\n  method: get\n  operationId: v1_organizations_usage_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{org_slug}/usage/monthly/\n  method: get\n  operationId: v1_organizations_usage_monthly_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{org_slug}/usage/monthly/csv/\n  method: get\n  operationId: v1_organizations_usage_monthly_csv_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profile\n  method: get\n  operationId: v1_profile_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/refreshtoken\n  method: post\n  operationId: v1_refreshtoken_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/session/\n  method: post\n  operationId: v1_session_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/token/{yivi_token}\n  method: get\n  operationId: v1_token_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trust-models/\n  method: get\n  operationId: v1_trust-models_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trust-models/{name}/\n  method:\
  \ get\n  operationId: v1_trust-models_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yivi/all-credentials/\n  method: get\n  operationId: v1_yivi_all-credentials_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yivi/credentials/\n  method: get\n  operationId: v1_yivi_credentials_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yivi/organizations/{org_slug}/attestation-provider/\n  method: get\n  operationId: v1_yivi_organizations_attestation-provider_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yivi/organizations/{org_slug}/attestation-provider/{environment}/{ap_slug}/\n\
  \  method: get\n  operationId: v1_yivi_organizations_attestation-provider_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yivi/organizations/{org_slug}/attestation-provider/{environment}/{ap_slug}/credentials/\n  method: get\n  operationId: v1_yivi_organizations_attestation-provider_credentials_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yivi/organizations/{org_slug}/relying-party/\n  method: get\n  operationId: v1_yivi_organizations_relying-party_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yivi/organizations/{org_slug}/relying-party/create/\n  method: post\n  operationId: v1_yivi_organizations_relying-party_create_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/yivi/organizations/{org_slug}/relying-party/{environment}/{rp_slug}/\n  method: get\n  operationId: v1_yivi_organizations_relying-party_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yivi/organizations/{org_slug}/relying-party/{environment}/{rp_slug}/delete/\n  method: delete\n  operationId: v1_yivi_organizations_relying-party_delete_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/yivi/organizations/{org_slug}/relying-party/{environment}/{rp_slug}/dns-verification/\n  method: get\n  operationId: v1_yivi_organizations_relying-party_dns-verification_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yivi/organizations/{org_slug}/relying-party/{rp_slug}/\n  method: patch\n  operationId: v1_yivi_organizations_relying-party_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{trust_model_name}/environments/\n  method: get\n  operationId: v1_environments_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n"
source_yaml_url: https://artifacts.apis.io/yivi/agentic-access/yivi-agentic-access.yml
summary_line: 34 operations · 13 acting
tags:
- Company
- Digital Identity
- Identity Wallet
- Privacy
- Authentication
- Verifiable Credentials
- Self-Sovereign Identity
---
