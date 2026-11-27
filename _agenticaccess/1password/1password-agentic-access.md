---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 42
api_specs:
- filename: 1password-accounts-api-openapi.yml
  format: yaml
  label: 1Password Accounts API
  slug: 1password-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-accounts-api-openapi.yml
- filename: 1password-activity-api-openapi.yml
  format: yaml
  label: 1Password Activity API
  slug: 1password-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-activity-api-openapi.yml
- filename: 1password-audit-events-api-openapi.yml
  format: yaml
  label: 1Password Audit Events API
  slug: 1password-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-audit-events-api-openapi.yml
- filename: 1password-files-api-openapi.yml
  format: yaml
  label: 1Password Files API
  slug: 1password-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-files-api-openapi.yml
- filename: 1password-health-api-openapi.yml
  format: yaml
  label: 1Password Health API
  slug: 1password-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-health-api-openapi.yml
- filename: 1password-introspection-api-openapi.yml
  format: yaml
  label: 1Password Introspection API
  slug: 1password-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-introspection-api-openapi.yml
- filename: 1password-item-usages-api-openapi.yml
  format: yaml
  label: 1Password Item Usages API
  slug: 1password-item-usages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-item-usages-api-openapi.yml
- filename: 1password-items-api-openapi.yml
  format: yaml
  label: 1Password Items API
  slug: 1password-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-items-api-openapi.yml
- filename: 1password-metrics-api-openapi.yml
  format: yaml
  label: 1Password Metrics API
  slug: 1password-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-metrics-api-openapi.yml
- filename: 1password-sign-in-attempts-api-openapi.yml
  format: yaml
  label: 1Password Sign-In Attempts API
  slug: 1password-sign-in-attempts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-sign-in-attempts-api-openapi.yml
- filename: 1password-vaults-api-openapi.yml
  format: yaml
  label: 1Password Vaults API
  slug: 1password-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-vaults-api-openapi.yml
- filename: 1password-applications-api-openapi.yml
  format: yaml
  label: 1Password Applications API
  slug: 1password-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-applications-api-openapi.yml
- filename: 1password-audit-log-api-openapi.yml
  format: yaml
  label: 1Password Audit log API
  slug: 1password-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-audit-log-api-openapi.yml
- filename: 1password-authentication-api-openapi.yml
  format: yaml
  label: 1Password Authentication API
  slug: 1password-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-authentication-api-openapi.yml
- filename: 1password-contracts-api-openapi.yml
  format: yaml
  label: 1Password Contracts API
  slug: 1password-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-contracts-api-openapi.yml
- filename: 1password-devices-api-openapi.yml
  format: yaml
  label: 1Password Devices API
  slug: 1password-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-devices-api-openapi.yml
- filename: 1password-people-api-openapi.yml
  format: yaml
  label: 1Password People API
  slug: 1password-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-people-api-openapi.yml
- filename: 1password-scim-api-openapi.yml
  format: yaml
  label: 1Password SCIM API
  slug: 1password-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-scim-api-openapi.yml
- filename: 1password-teams-api-openapi.yml
  format: yaml
  label: 1Password Teams API
  slug: 1password-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-teams-api-openapi.yml
- filename: 1password-workflows-api-openapi.yml
  format: yaml
  label: 1Password Workflows API
  slug: 1password-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-workflows-api-openapi.yml
consequence_counts:
  read: 42
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 1Password Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 66
overview: '1Password exposes 66 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read and 24 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 1Password
provider_slug: 1password
slug: 1password-agentic-access
source_filename: 1password-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/1password-accounts-api-openapi.yml, openapi/1password-activity-api-openapi.yml,\n  openapi/1password-applications-api-openapi.yml, openapi/1password-audit-events-api-openapi.yml,\n  openapi/1password-audit-log-api-openapi.yml, openapi/1password-authentication-api-openapi.yml,\n  openapi/1password-contracts-api-openapi.yml, openapi/1password-devices-api-openapi.yml, openapi/1password-files-api-openapi.yml,\n  openapi/1password-health-api-openapi.yml, openapi/1password-introspection-api-openapi.yml,\n  openapi/1password-item-usages-api-openapi.yml, openapi/1password-items-api-openapi.yml, openapi/1password-metrics-api-openapi.yml,\n  openapi/1password-people-api-openapi.yml, openapi/1password-scim-api-openapi.yml, openapi/1password-sign-in-attempts-api-openapi.yml,\n  openapi/1password-teams-api-openapi.yml, openapi/1password-vaults-api-openapi.yml, openapi/1password-workflows-api-openapi.yml\ndescription: Recommended\
  \ x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 66\n  by_action_class:\n    acting: 24\n    connected: 42\n  by_consequence:\n    write: 24\n    read: 42\n  human_in_the_loop_required: 0\noperations:\n- path: /partners/accounts\n  method: post\n  operationId: createPartnerAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/accounts/{accountUid}\n  method: get\n  operationId: getPartnerAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /partners/accounts/{accountUid}\n  method: patch\n  operationId: updatePartnerAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/accounts/{accountUid}\n  method: delete\n  operationId: deletePartnerAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/activity\n  method: get\n  operationId: listActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/v1\n  method: get\n\
  \  operationId: getApiAppsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Apps.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/v1\n  method: post\n  operationId: postApiAppsV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Apps.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/v1/{appId}\n  method: get\n  operationId: getApiAppsV1ByAppId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Apps.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/v1/{id}\n  method: patch\n  operationId: patchApiAppsV1ById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - Apps.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/v1/{appId}/users\n  method: get\n  operationId: getApiAppsV1ByAppIdUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Apps.Users.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/v1/categories\n  method: get\n  operationId: getApiAppsV1Categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Apps.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/v1/customfields\n  method: get\n  operationId: getApiAppsV1Customfields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Apps.Read\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /api/v2/auditevents\n  method: post\n  operationId: listAuditEventsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audit/v1/logs\n  method: get\n  operationId: getApiAuditV1Logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/token\n  method: post\n  operationId: postConnectToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/authorize\n  method: get\n  operationId: getConnectAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/contracts/v1\n  method: get\n  operationId: getApiContractsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Contracts.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contracts/v1\n  method: put\n  operationId: putApiContractsV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Contracts.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/contracts/v1/{id}\n  method: get\n  operationId: getApiContractsV1ById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Contracts.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contracts/v1/{id}\n  method: delete\n \
  \ operationId: deleteApiContractsV1ById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Contracts.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/assets/v1\n  method: get\n  operationId: getApiAssetsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Assets.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/assets/v1/{id}\n  method: get\n  operationId: getApiAssetsV1ById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Assets.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/assets/v1/{id}\n  method: put\n  operationId: putApiAssetsV1ById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - Assets.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/assets/v1/{id}\n  method: patch\n  operationId: patchApiAssetsV1ById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Assets.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/assets/v1/{id}\n  method: delete\n  operationId: deleteApiAssetsV1ById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Assets.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/assets/v1/customfields\n  method: get\n  operationId: getApiAssetsV1Customfields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Assets.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vaults/{vaultUuid}/items/{itemUuid}/files\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vaults/{vaultUuid}/items/{itemUuid}/files/{fileUuid}\n  method: get\n  operationId: getFileById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vaults/{vaultUuid}/items/{itemUuid}/files/{fileUuid}/content\n  method: get\n  operationId: getFileContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /heartbeat\n  method: get\n  operationId: getHeartbeat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/introspect\n  method: get\n  operationId: introspectToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/itemusages\n  method: post\n  operationId: listItemUsagesV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vaults/{vaultUuid}/items\n  method: get\n  operationId: listItems\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vaults/{vaultUuid}/items\n  method: post\n  operationId: createItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vaults/{vaultUuid}/items/{itemUuid}\n  method: get\n  operationId: getItemById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vaults/{vaultUuid}/items/{itemUuid}\n  method: put\n  operationId: replaceItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vaults/{vaultUuid}/items/{itemUuid}\n  method: patch\n  operationId: patchItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vaults/{vaultUuid}/items/{itemUuid}\n  method: delete\n  operationId: deleteItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metrics\n  method: get\n  operationId: getMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/people/v1\n  method: get\n  operationId: getApiPeopleV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - People.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/people/v1/{id}\n  method: get\n  operationId: getApiPeopleV1ById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - People.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/people/v1/{id}\n  method: put\n  operationId: putApiPeopleV1ById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - People.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/people/v1/{id}\n  method: patch\n  operationId: patchApiPeopleV1ById\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - People.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/people/v1/{id}/apps\n  method: get\n  operationId: getApiPeopleV1ByIdApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - People.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scim/v2/ResourceTypes\n  method: get\n  operationId: getApiScimV2ResourceTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scim/v2/Users\n  method: get\n  operationId: getApiScimV2Users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/scim/v2/Users\n  method: post\n  operationId: postApiScimV2Users\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Users.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/scim/v2/Users/{userId}\n  method: get\n  operationId: getApiScimV2UsersByUserId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scim/v2/Users/{userId}\n  method: put\n  operationId: putApiScimV2UsersByUserId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Users.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/scim/v2/Users/{userId}\n  method: patch\n  operationId: patchApiScimV2UsersByUserId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Users.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/scim/v2/Users/{userId}\n  method: delete\n  operationId: deleteApiScimV2UsersByUserId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Users.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/scim/v2/ResourceTypes/User\n  method: get\n  operationId: getApiScimV2ResourceTypesUser\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/signinattempts\n  method: post\n  operationId: listSignInAttemptsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/people/v1/teams\n  method: put\n  operationId: putApiPeopleV1Teams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - People.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/people/v1/teams/{id}\n  method: get\n  operationId: getApiPeopleV1TeamsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - People.Read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/people/v1/teams/{id}\n  method: delete\n  operationId: deleteApiPeopleV1TeamsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - People.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/people/v1/teams/list\n  method: get\n  operationId: getApiPeopleV1TeamsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - People.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/people/v1/teams/tree\n  method: get\n  operationId: getApiPeopleV1TeamsTree\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - People.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vaults\n  method: get\n  operationId: listVaults\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vaults/{vaultUuid}\n  method: get\n  operationId: getVaultById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/v1\n  method: get\n  operationId: getApiWorkflowsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Workflows.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/v1/{workflowId}\n  method: get\n  operationId: getApiWorkflowsV1ByWorkflowId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Workflows.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/v1/{workflowId}/runs\n  method: get\n  operationId: getApiWorkflowsV1ByWorkflowIdRuns\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Workflows.Runs.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/v1/{workflowId}/runs/{runId}\n  method: get\n  operationId: getApiWorkflowsV1ByWorkflowIdRunsByRunId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Workflows.Runs.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workflows/v1/{workflowId}/runs/{runId}/firedSignals/{activityId}/{signalName}\n  method: post\n  operationId: postApiWorkflowsV1ByWorkflowIdRunsByRunIdFiredSignalsByActivityIdBySignalName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Workflows.Runs.Execute\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n"
source_yaml_url: https://artifacts.apis.io/1password/agentic-access/1password-agentic-access.yml
summary_line: 66 operations · 24 acting
tags:
- Password Manager
- Passwords
- Security
- Secrets
- Canada
---
